# 🌱 Batch와 api server의 동시접근 분석

## 📌 상황
<img width="532" height="256" alt="image" src="https://github.com/user-attachments/assets/4e8d778d-b3ea-4ebd-9255-3823d9bdf2fd" />

현재 우리 RDS의 격리수준은 `Reqeatable-Read`이다. 

트랜잭션의 격리수준에 대한 정보는 망나니 개발자 블로그를 참고했다.

[[[MySQL] 트랜잭션의 격리 수준(Isolation Level)에 대해 쉽고 완벽하게 이해하기](https://mangkyu.tistory.com/299)](https://mangkyu.tistory.com/299)

현재 API 서버에서 날씨 테이블을 사용하는 API는 다음과 같다.

---

## 📌 ShortTermWeatherForecast 테이블

해당 테이블을 사용하는 API는 다음과 같습니다. 
1. `병해충 피해 카드 조회 API` : ShortTermWeatherForecast에서 nx, ny에 해당하는 24시간 정보 조회
2. `기상 그래프 조회 API` : ShortTermWeatherForecast에서 nx, ny에 해당하는 24시간 정보 조회
3. `기상 요약 조회 API` : ShortTermWeatherForecast에서 nx, ny에 해당하는 24시간 정보 조회
4. `추천 농작업 조회 API` : ShortTermWeatherForecast에서 nx, ny에 해당하는 24시간 정보 조회

```java
List<ShortTermWeatherForecast> findAllByNxAndNy(int nx, int ny);
```

```sql
[Hibernate] 
    select
        stwf1_0.fcst_time,
        stwf1_0.nx,
        stwf1_0.ny,
        stwf1_0.humidity,
        stwf1_0.precipitation,
        stwf1_0.sky_status,
        stwf1_0.snow,
        stwf1_0.temperature,
        stwf1_0.update_at,
        stwf1_0.wind_speed,
        stwf1_0.wind_direction 
    from
        short_term_weather_forecast stwf1_0 
    where
        stwf1_0.nx=? 
        and stwf1_0.ny=?
```

```sql
Explain
    select
        fcst_time,
        nx,
        ny,
		    humidity,
			  precipitation,
				sky_status,
				snow,
        temperature,
		    update_at,
			  wind_speed,
			  wind_direction
    from
        short_term_weather_forecast
    where
			  nx=46
        and ny=58
```

<img width="404" height="329" alt="image" src="https://github.com/user-attachments/assets/2a0d73a8-47b2-4392-bab7-d9c64e597d9f" />

5. `모바일 기상 상황 조회 API` : ShortTermWeatherForecast에서 nx, ny에 해당하면서 현재 시각보다 작거나 같은 시간 중 가장 큰 엔티티 조회

```java
Optional<ShortTermWeatherForecast> findTopByNxAndNyAndFcstTimeLessThanEqualOrderByFcstTimeDesc(
        int nx, int ny, int fcstTime
);
```

```sql
[Hibernate] 
    select
        stwf1_0.fcst_time,
        stwf1_0.nx,
        stwf1_0.ny,
        stwf1_0.humidity,
        stwf1_0.precipitation,
        stwf1_0.sky_status,
        stwf1_0.snow,
        stwf1_0.temperature,
        stwf1_0.update_at,
        stwf1_0.wind_speed,
        stwf1_0.wind_direction 
    from
        short_term_weather_forecast stwf1_0 
    where
        stwf1_0.nx=? 
        and stwf1_0.ny=? 
        and stwf1_0.fcst_time<=? 
    order by
        stwf1_0.fcst_time desc 
    fetch
        first ? rows only

```

```sql
SELECT
    fcst_time,
    nx,
    ny,
    humidity,
    precipitation,
    sky_status,
    snow,
    temperature,
    update_at,
    wind_speed,
    wind_direction
FROM
    short_term_weather_forecast
WHERE
    nx = 46
    AND ny = 58
    AND fcst_time <= 15
ORDER BY
    fcst_time DESC
LIMIT 1
```

<img width="411" height="350" alt="image" src="https://github.com/user-attachments/assets/c8ac91cf-8244-43d6-a84e-69fd4fcd38f3" />

---

## 📌 WeatherRisk 테이블 

해당 테이블을 사용하는 API는 다음과 같습니다. 
1. `기상 피해 카드 조회 API` : WeatherRisk에서 nx,ny에 해당하며 JobExecutionId가 최신인 정보 조회
2. `기상 리스크 조회 API` :  WeatherRisk에서 nx,ny에 해당하며 JobExecutionId가 최신인 정보 조회
3. `기상 브리핑 조회 API` :  WeatherRisk에서 nx,ny에 해당하며 JobExecutionId가 최신인 정보 조회

```java
@Query("""
    SELECT wr
    FROM WeatherRisk wr
    WHERE wr.nx = :nx
      AND wr.ny = :ny
      AND wr.jobExecutionId = (
        SELECT MAX(swr.jobExecutionId)
        FROM WeatherRisk swr
        WHERE swr.nx = :nx AND swr.ny = :ny
      )
""")
List<WeatherRisk> findByNxAndNyWithMaxJobExecutionId(@Param("nx") int nx, @Param("ny") int ny);
```

```sql
[Hibernate] 
    select
        wr1_0.weather_risk_id,
        wr1_0.end_time,
        wr1_0.fcst_date,
        wr1_0.job_execution_id,
        wr1_0.name,
        wr1_0.nx,
        wr1_0.ny,
        wr1_0.start_time 
    from
        weather_risk wr1_0 
    where
        wr1_0.nx=? 
        and wr1_0.ny=? 
        and wr1_0.job_execution_id=(
            select
                max(wr2_0.job_execution_id) 
            from
                weather_risk wr2_0 
            where
                wr2_0.nx=? 
                and wr2_0.ny=?
        )

```

```sql
SELECT
    weather_risk_id,
    end_time,
    fcst_date,
    job_execution_id,
    name,
    nx,
    ny,
    start_time
FROM
    weather_risk
WHERE
    nx = 46
    AND ny = 58
    AND job_execution_id = (
        SELECT
            MAX(job_execution_id)
        FROM
            weather_risk
        WHERE
            nx = 46
            AND ny = 58
    )
```

<img width="455" height="359" alt="image" src="https://github.com/user-attachments/assets/375a5c9d-7373-4ff4-862d-b44a61b537ab" />

---

## 📌 DashboardTodayWeather 테이블

해당 테이블을 사용하는 API는 다음과 같습니다. 

1. `기상 요약 조회 API` : DashboardTodayWeather에서 nx,ny에 해당하는 일출몰 정보 조회
2. `일출몰 조회 API`  : DashboardTodayWeather에서 nx,ny에 해당하는 일출몰 정보 조회
3. `최대 자외선 조회 API` : DashboardTodayWeather에서 nx,ny에 해당하는 자외선 정보 조회
4. `최대 풍속 조회 API` : DashboardTodayWeather에서 nx,ny에 해당하는 풍향 정보 조회
5. `최대 습도 조회 API` : DashboardTodayWeather에서 nx,ny에 해당하는 습도 정보 조회
6. `최대 강수량 조회 API` : DashboardTodayWeather에서 nx,ny에 해당하는 강수량 정보 조회
7. `미세먼지 조회 API` : DashboardTodayWeather에서 nx,ny에 해당하는 미세먼지 정보 조회

```java
Optional<SunriseSunSetTime> findSunRiseSetByNxAndNy(int nx, int ny);
```

```sql
[Hibernate] 
    select
        dtw1_0.sunrise_time,
        dtw1_0.sunset_time 
    from
        dashboard_today_weather dtw1_0 
    where
        dtw1_0.nx=? 
        and dtw1_0.ny=?
```

```sql
  explain
    select
        dtw.sunrise_time,
        dtw.sunset_time
    from
        dashboard_today_weather dtw
    where
        dtw.nx=60
        and dtw.ny=120
```

<img width="305" height="358" alt="image" src="https://github.com/user-attachments/assets/3a2472b8-3731-409e-8676-397943e181e4" />

---

## 🤔 분석

각 조회 메소드에서 DB 엔티티에 어떤 식으로 접근하고 있을까? 

SELECT for UPDATE/SHARE 아니니까 Lock을 걸지 않고 그냥 기본 transaction 격리 전략인 Repeatable Read를 대로 동작한다. 

SELECT 트랜잭션이 실행되는 순간의 시점의 데이터를 읽게 된다.
근데 ShortTermWeatherForecast를 Shadow Table 전략을 쓰게 되면 Read transaction 중에 table rename 연산이 될까? 

rename 연산은 select transaction이 있으면 기다린다고 한다. 
그냥 단순 Select은 lock이 없는데 어떻게 기다리지?

<aside>
💡

- MySQL(InnoDB)은 DDL(테이블 구조 변경) 연산→ 즉, RENAME, ALTER, DROP, CREATE 등수행 시 반드시 “Metadata Lock(MDL)”을 획득해야 합니다.
- 진행 중인 모든 SELECT/INSERT/UPDATE/DELETE가 끝나기 전까지, RENAME TABLE은 기다립니다.
- SELECT 쿼리는 평소에는 락이 전혀 없지만, 스키마(테이블의 "정의")를 바꾸는 쪽(DML과 DDL) 에서는 동시에 실행될 수 없도록 하기 위해 lock을 겁니다.
</aside>

근데 select 연산이 매우 느리면 Rename 연산이 lock을 갖지 못해 timeout이 나서 rename 연산이 실패할 수 있다고 한다. 

timeout default 시간은 50초라서 우리 서비스에서 그런 일이 일어날 것 같지는 않다.


