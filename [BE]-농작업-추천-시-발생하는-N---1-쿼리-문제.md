# 🌱 농작업 추천 시 발생하는 N+1 쿼리 문제

> 특정 생육단계(Life Cycle) ID를 기준으로 연관된 추천 농작업(Recommended Work) 목록을 조회하는 API에서 **N+1 쿼리 문제**가 발생했습니다. 이로 인해 불필요한 DB 조회가 반복되어 애플리케이션의 성능이 저하되었습니다.
> 

---

## 📌  상세

추천 농작업 목록을 조회할 때  Hibernate 로그를 분석한 결과 아래와 같은 패턴이 확인되었습니다.

- **첫 번째 쿼리**: `life_cycle_and_recommended_work` 테이블에서 특정 `life_cycle_id`에 해당하는 모든 연관 관계를 조회합니다. (1번의 쿼리)
- **이후 쿼리**: 첫 번째 쿼리 결과로 나온 연관 데이터(추천 농작업)의 개수만큼, `recommended_work` 테이블에서 ID를 기준으로 상세 정보를 조회하는 쿼리가 **반복적으로 실행**되었습니다. (N번의 쿼리)

---
<img width="700"  alt="스크린샷 2025-08-25 오후 5 01 31" src="https://github.com/user-attachments/assets/9882ccce-82cf-4e66-b45c-4252b789a447" />

`life_cycle` 과 `recommended_work` 를 연결하는 `life_cycle_and_recommended_work` 테이블이 `recommended_work` 와 **1 대 다** 관계를 가지고 있습니다.

## 📌  해결방안

JPQL의 `FETCH JOIN`을 사용하여 N+1 문제를 해결했습니다.

`FETCH JOIN`은 해당 JPQL 쿼리에 한해 연관된 엔티티까지 즉시 한 번의 `JOIN` 쿼리로 가져오도록 하기 때문에 쿼리를 한 번만 날릴 수 있습니다.

### 개선 전 쿼리

```sql
[Hibernate] 
    select
        lcarw1_0.life_cycle_id,
        lcarw1_0.recommended_work_id 
    from
        life_cycle_and_recommended_work lcarw1_0 
    join
        recommended_work rw1_0 
            on lcarw1_0.recommended_work_id=rw1_0.id
[Hibernate] 
    select
        rw1_0.id,
        rw1_0.high_humidity,
        rw1_0.high_temperature,
        rw1_0.low_humidity,
        rw1_0.low_temperature,
        rw1_0.name,
        rw1_0.rain,
        rw1_0.recommendation,
        rw1_0.snow,
        rw1_0.strong_wind 
    from
        recommended_work rw1_0 
    where
        rw1_0.id=?
[Hibernate] 
    select
        rw1_0.id,
        rw1_0.high_humidity,
        rw1_0.high_temperature,
        rw1_0.low_humidity,
        rw1_0.low_temperature,
        rw1_0.name,
        rw1_0.rain,
        rw1_0.recommendation,
        rw1_0.snow,
        rw1_0.strong_wind 
    from
        recommended_work rw1_0 
    where
        rw1_0.id=?

```

### 개선 후

```sql
 select
        lcarw1_0.life_cycle_id,
        lcarw1_0.recommended_work_id,
        rw1_0.id,
        rw1_0.high_humidity,
        rw1_0.high_temperature,
        rw1_0.low_humidity,
        rw1_0.low_temperature,
        rw1_0.name,
        rw1_0.rain,
        rw1_0.recommendation,
        rw1_0.snow,
        rw1_0.strong_wind
    from
        life_cycle_and_recommended_work lcarw1_0
    join
        recommended_work rw1_0
            on rw1_0.id=lcarw1_0.recommended_work_id
    where
        lcarw1_0.life_cycle_id=?

```