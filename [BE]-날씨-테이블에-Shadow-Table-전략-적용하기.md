# 🌱 ShortTermWeatherForecast와 WeatherRisk 테이블에 Shadow Table 전략 적용하기

## 📌 문제

단기예보 Batch가 ShortTermWeatherForecast 테이블을 udpate 하고 있을 때 유저가 조회를 하면 큰일이다. 

또 ShortTermWeatherForecast를 src로 하는 Batch Job이 하나 더 있는데 이것도 단기예보 Batch와 시간이 겹치면 update가 완료되지 못했는데 Batch Job이 돌아갈 수 있다. 그러면 데이터 consistency가 꺠질 수 있다. 

---

## 📌 해결과정

어떤 방식을 적용할지 비교 분석한 내용은 다음 글에 있다. 
[날씨 관련 Table 동시성 및 정합성 이슈를 해결해보자..!!](https://github.com/softeerbootcamp-6th/Team1-ImSnacks/wiki/%5BBE%5D-%EB%82%A0%EC%94%A8-%EA%B4%80%EB%A0%A8-Table-%EB%8F%99%EC%8B%9C%EC%84%B1-%EB%B0%8F-%EC%A0%95%ED%95%A9%EC%84%B1-%EC%9D%B4%EC%8A%88%EB%A5%BC-%ED%95%B4%EA%B2%B0%ED%95%B4%EB%B3%B4%EC%9E%90..!!)

shadow table을 사용할 엔티티는 2개이다. ShortTermWeatherForecast, WeatherRisk이다. 
shadow table을 위한 Entity 클래스와 Repository 인터페이스를 각각 만들었다. 

그리고 기존에 local에서 h2를 사용했는데 rename하는 native 쿼리가 배포 DB인 mysql과 달라서 local도 mysql로 수정했다. docker에 mysql을 띄웠다. 

1. 단기예보 batch가 시작하기 전에 start step으로 shadow table이 없으면 create하고 truncate하는 step을 정의했다. 
2. Writer 에서 shadow repository에 update한다. 
3. after step으로 rename 연산 적용

---

## 📌 속도

Rename SQL이 DDL 문법이라서 시간이 오래걸릴까 우려했는데, 다행히 실행시간이 50ms 에서 오차범위 (+-)20ms 정도라서 다행이라고 판단했다. 

<img width="648" height="221" alt="image" src="https://github.com/user-attachments/assets/94885ebf-7e67-4bce-af77-c95957719db5" />
