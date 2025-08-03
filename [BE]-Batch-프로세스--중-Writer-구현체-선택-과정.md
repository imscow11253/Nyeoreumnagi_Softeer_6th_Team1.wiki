# 📌 Batch 프로세스  중 Writer 구현체 선택 과정

## 🧭 목표

- 날씨 배치 과정에서 **Writer** 구현체를 어떤걸 써야할지 결정해야 함.

---

## ✅ 작업 내역

### 선택지

1. **JpaItemWriter**
- JPA의 Entity 기반으로 데이터를 처리함
- Bulk 처리가 불가능하므로 chunk 크기만큼 insert query가 나가서 성능이 떨어질 수 있음
- JPA 형식이기 때문에 받는 Item이 Entity 클래스 타입이어야 함

2. **JdbcBatchItemWriter**
- DataSource 기반 JDBC로 직접 DB에 **bulk insert** 수행함 → **성능이 뛰어남**
- 복잡한 객체 변환이나 관계 매핑 불편함 - DTO → Entity → SQL 매핑까지 수작업

---

## 🧩 선택 결과

### 현재 상황

- Processor에서 Writer로 전달하는 DTO 하나에 여러 개 엔티티가 함께 존재함 (`ShortTermWeatherForecast`, `WeatherRisk`)
    - 엔티티 클래스타입이 아니므로 `JpaItemWriter`는 사용 불가능함.
    - `JdbcBatchItemWriter`는 여러 테이블에 걸친 복합로직을 구성하고 enum 을 변환하는 로직도 직접 구성해야하므로 번거로울 수 있음.

### 결정

- **커스텀 ItemWriter** 를 구성하여 내부에서 DTO를 두 개의 엔티티로 쪼개서 JPA로 저장할 수 있도록 함.