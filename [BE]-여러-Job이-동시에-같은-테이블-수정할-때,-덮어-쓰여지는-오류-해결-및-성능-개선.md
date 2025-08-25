# 🌱 여러 Job이 동시에 같은 테이블 수정할 때, 덮어 쓰여지는 오류 해결 및 성능 개선

## 📌 상황

<img width="607" height="421" alt="image" src="https://github.com/user-attachments/assets/0fdf403f-06b3-462f-9bdf-33721fbdf467" />

batch를 돌렸고 모든 Job이 잘 동작했는데 DashboardTodayWeather 테이블의 특정 테이블이 update이 되지 않는 오류가 발생했다. 

<img width="636" height="119" alt="image" src="https://github.com/user-attachments/assets/08e0859d-88f4-4fe4-af75-7059fd338af7" />

모든 Job은 정상 종료되었다. 

## 📌 원인
원인은 각 Job의 writer에서 사용하는 JPA의 방식 때문이다. 

현재 자외선, 일출몰, 일일 최고값을 계산하는 job들의 writer는 다음과 같이 구현되어 있습니다.

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class UVWriter implements ItemWriter<UVProcessorResponseDto> {

    private final DashboardTodayWeatherRepository dashboardTodayWeatherRepository;

    public void write(Chunk<? extends UVProcessorResponseDto> chunk) throws Exception {
        log.info("Writing UV started");

        List<? extends UVProcessorResponseDto> items = chunk.getItems();
        List<Integer> nxList = items.stream()
                .map(i -> i.nx())
                .toList();
        List<Integer> nyList = items.stream()
                .map(i -> i.ny())
                .toList();

        Map<NxNy, DashboardTodayWeather> existingMap = dashboardTodayWeatherRepository
                .findByNxInAndNyIn(nxList, nyList).stream()
                .collect(Collectors.toMap(
                        e -> new NxNy(e.getNx(), e.getNy()),
                        e -> e
                ));

        List<DashboardTodayWeather> entitiesToSave = new ArrayList<>();

        for (UVProcessorResponseDto item : items) {
            NxNy key = new NxNy(item.nx(), item.ny());
            DashboardTodayWeather entity = existingMap.getOrDefault(key,
                    DashboardTodayWeather.builder()
                            .nx(item.nx())
                            .ny(item.ny())
                            .build()
            );

            entity.setMaxUVIndex(item.maxUVIndex());
            entity.setMaxUVStart(item.maxUVStartTime());
            entity.setMaxUVEnd(item.maxUVEndTime());
            entitiesToSave.add(entity);
        }

        dashboardTodayWeatherRepository.saveAll(entitiesToSave);
    }
}

```

흐름을 정리해보면 다음과 같다. 

1. chunk에 들어있는 nx, ny에 해당하는 DashboardTodayWeather를 전부 List로 가져온다. 
2. List의 각 엔티티의 특정 필드들을 setter로 값을 update한다. 
3. List의 각 엔티티를 save하는 쿼리를 각각 날린다. 

문제가 발생한 원인은 다음과 같다.

<img width="629" height="487" alt="image" src="https://github.com/user-attachments/assets/9ad621e5-9e6a-40af-b739-c2b2d6ea1724" />


각 Writer가 쓰기 작업하는 것이 atomic 하지 않아서 발생하는 문제였다.
각 Writer가 쓰려고 하는 엔티티를 동시에 읽어왔다고 하면 각 Writer는 version 1의 엔티티 정보를 가지고 있다. 

이때 Job A가 먼저 특정 컬럼을 update하고 save를 하면 DB에는 Job A에 의해 특정 컬럼이 update된 version 2의 엔티티가 저장되게 된다. 그 후 Job B가 특정 컬럼을 update하고 save를 하게 되면 DB에 저장되는 엔티티는 Job A가 update한 정보가 이전의 값으로 덮어 씌여진다는 것이다. update하는 연산이 atomic 하지 못해서 생긴 문제였다.

## 📌 그런 구조를 선택한 이유

```java
@Modifying(clearAutomatically = true)
@Query("UPDATE DashboardTodayWeather dw SET dw.pm10Value = :pm10Value, dw.pm10Grade = :pm10Grade, " +
        "dw.pm25Value = :pm25Value, dw.pm25Grade = :pm25Grade " +
        "WHERE dw.nx = :nx AND dw.ny = :ny")
int updateAirQuality(
        @Param("nx") int nx,
        @Param("ny") int ny,
        @Param("pm10Value") Integer pm10Value,
        @Param("pm25Value") Integer pm25Value,
        @Param("pm10Grade") Integer pm10Grade,
        @Param("pm25Grade") Integer pm25Grade
);
```

```java
List<UniqueNxNy> nxNyList = uniqueNxNyRepository.findByStationName(item.stationName());
for(UniqueNxNy uniqueNxNy : nxNyList) {
    dashboardTodayWeatherRepository.updateAirQuality(
            uniqueNxNy.getId().getNx(),
            uniqueNxNy.getId().getNy(),
            pm10Value,
            pm25Value,
            pm10Grade,
            pm25Grade
    );
}
```

이건 세연님이 작성하신 코드이다. 이건 각 DashboardTodayWeather의 엔티티 개수만큼 update 쿼리가 발생해서 총 1631번의 쿼리가 발생한다. 

난 처음에 이렇게 쿼리를 많이 날리는 것이 성능에 이슈가 있을 것 같다고 생각해서 한 번에 읽어오고 한 번에 쓰도록 (saveAll 메서드는 각각 쿼리를 따로 날리는 구조이긴 하지만) 하려고 했다가 발생한 문제였다.

## 📌 개선

두가지 방법의 장단점이 각각 존재한다. 두가지 장점을 합칠 수는 없을까?
bulk update는 없을까? 다행히 MySQL에서는 Bulk update 쿼리를 지원한다고 한다. 역시 갓 MySQL

근데 JPA에서는 해당 연산을 지원하지 않는다고 해서 native query를 사용하기 위해 JdbcTemplate을 사용해야만 할 것 같다.

```java
@Autowired
private JdbcTemplate jdbcTemplate;

public void batchUpsertSunrise(List<SunRiseSetProcessorResponseDto> items) {
    if (items.isEmpty()) return;

    StringBuilder sql = new StringBuilder();
    sql.append("INSERT INTO dashboard_today_weather (nx, ny, sunrise_time, sunset_time) VALUES ");

    List<Object> params = new ArrayList<>();
    for (int i = 0; i < items.size(); i++) {
        sql.append("(?, ?, ?, ?)");
        if (i < items.size() - 1) sql.append(", ");
        SunRiseSetProcessorResponseDto item = items.get(i);
        params.add(item.nx());
        params.add(item.ny());
        params.add(item.sunRise());
        params.add(item.sunSet());
    }

    sql.append(" ON DUPLICATE KEY UPDATE ")
       .append("sunrise_time=VALUES(sunrise_time), sunset_time=VALUES(sunset_time)");

    jdbcTemplate.update(sql.toString(), params.toArray());
}
```

## 📌 성능 비교 

첫번째는 내가 사용한 방식이었던 한번에 읽어오고 한번에 쓰는 방식이다. 

- 평균 시간 : **`11.198ms`**
- 총 시간 : **`190.372ms`**

두번째는 세연님이 사용한 방식이었던 하나씩 update 쿼리를 보내는 방식이다. 

- 평균 시간 : **`30.8ms`** 
- 총 시간 : **`523.063ms`**

세번째는 MySQL에서 지원하는 bulk update를 사용하는 방식이다. 

- 평균 시간 : **`2.58 ms`**
- 총 시간 : **`43.789 ms`**



