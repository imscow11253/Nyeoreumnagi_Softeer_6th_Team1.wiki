# 🌱 날씨 관련 Table 동시성 및 정합성 이슈 해결 방안 탐구

## 📌 ShortTermWeatherForecast 테이블 동시성 정리 

<img width="628" height="276" alt="image" src="https://github.com/user-attachments/assets/c5087ab3-9400-42de-8ab3-79350ac49e62" />

일단 동시성을 해결함과 동시에 논리적 오류를 해결할 방법을 찾았다. 

기존 방식은 정각 시각을 int로 가지고 있다가 batch가 돌때마다 덮어씌우는 형식으로 했다. 그러면 발생하는 문제는 
14시에 batch가 업데이트 되어서 다음날 13시까지의 날씨 정보를 업데이트 했다. 근데 사용자가 15시에 조회하면 15시부터 다음날 14시까지의 정보를 보여줘야하는데 현재 DB에 있는 14시 데이터는 다음날 14시가 아니라 오늘 14시이다. 

이를 해결하려면 Batch가 돌 때 정각 시각에 덮어띄우는 것이 아니라 LocalDateTime으로 새로운 다음날 정보를 더 받아와야 하는 것이다. 

여기서 우리는 2가지 선택지가 있다. 

1. 기존 table에 insert/update 했다가 지난 날짜는 삭제하기
2. Shadow 테이블 전략

결론은 2번 Shadow 테이블 전략을 사용하기로 했다. 

1. 일단 최신 update된 날씨 데이터 정보를 atomic하게 제공할 수 있다. nx, ny 별로 분리되어서 최신 update 정보를 atomic하게 제공할 필요가 없다고 할 수 있지만 우리는 이 ShortTermWeatherForecast 테이블을 source로 계산하는 Batch가 별도로 따로 존재하기 때문에 atomic할 필요가 있다.
2. 롤백이 좋다 —> 날씨 데이터는 consistency와 availabilty가 중요하다고 생각하는데 이를 만족할 수 있다.
3. 디스크 용량이 2배로 필요하다는 단점이 있지만 우린 RDS를 쓰고 4만개 정도는 괜찮다고 판단했다. 
4. table rename 연산에서 DDL Lock이 생긴다는 단점이 있지만 rename이 timeout 나려면 default 50초를 넘어야 하는데 우리 api 중에서 ShortTermWeatherForecast 테이블을 50초 동안 select하는 경우는 없다고 생각했다. 다음 링크에 각 api가 날씨 테이블에 어떤 쿼리를 날리는지 분석한 것이 있다. 
 
[Batch가 update 중일 때 api server에서 read 하면 DB에서 어떻게 동작할?](https://github.com/softeerbootcamp-6th/Team1-ImSnacks/wiki/%5BBE%5D-Batch%EA%B0%80-update-%EC%A4%91%EC%9D%BC-%EB%95%8C-api-server%EC%97%90%EC%84%9C-read-%ED%95%98%EB%A9%B4-DB%EC%97%90%EC%84%9C-%EC%96%B4%EB%96%BB%EA%B2%8C-%EB%8F%99%EC%9E%91%ED%95%A0%EA%B9%8C%3F)

---

## 📌 WeatherRisk 테이블 동시성 정리 

현재 Batch에서의 Writer는 saveAll 메서드를 사용하기 떄문에 각 WeatherRisk가 각각의 쿼리로 날아간다. 이 각각의 쿼리가 날아가는 순간에 조회가 일어나면 해당 지역의 모든 WeatherRisk가 전부 다 반영이 안된채로 조회가 될 수 있고, 이런 상황에서 사용자가 농작업을 추천받으면 기상 리스크가 있는 순간에 농작업을 하게 되는 대형사고가 발생할 수 있다. 

즉 JobExecutionId가 최신인 것만 보여주는데, JobExecutionId가 최신인게 업데이트 중에 read가 되면 안된다는 것이다. 

그럼 이것도 shadow Table 전략을 사용하면 되지 않나? 하나의 WeatherRisk만 빠뜨리는 경우가 없잖아. `Shadow Table을 써야하는 이유 +1`

---

## 📌 DashboardTodayWeather 테이블 동시성 정리

이건 현재는 여러 Batch Job이 각각의 컬럼을 수정하는 형태다. API들이 조회할 때도 projection을 사용한다. 

현재 Writer 코드를 보면 해당 chunk 속 nx, ny에 해당하는 DashboardTodayWeather 엔티티 객체들을 전부 가져와서 반복문을 통해 수정하고, saveAll 메소드를 활용해 각각 쿼리를 날리게 된다.

```java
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
```

문제점은 다음에서 발생할 수 있다. DashboardTodayWeather 엔티티에 A 필드와 B 필드가 있고, 각각 update 전의 정보인 a1, b1을 가지고 있다고 하자. 그리고 각 필드를 업데이트하는 Batch Job을 각각 JobA, JobB 라고 한다.

이때 JobA와 JobB의 Writer가 동시에 실행되고 각각의 chunk가 동일한 nx, ny를 가지고 있다면, 둘 다 컨텍스트에 엔티티 객체를 들고 온다. 이때 JobA의 Writer가 먼저 끝나서 a1을 a2로 업데이트 하고 DB에 쿼리를 날렸는데, 두번 째 JobB의 Writer에는 a1인 상태로 있고, b1을 b2로만 update하고 쓰기 때문에 DB에는 최종적으로 a1이 저장되는 것이다. 

이를 해결하는 방안은 다음과 같다. 

1. Job 별로 테이블 분리 해서 관리 —> 그럼 API 서버를 ‘많이’ 아주 많이 수정해야 함. —> 해당 테이블을 또 하나로 합치면 되잖아? 
2.  ****Optimistic Lock(버전 필드) 사용
3. DB update 쿼리를 "필드별로" 따로 날릴 것 —> Modifying 어노테이션을 쓰거나 native 쿼리 사용

---