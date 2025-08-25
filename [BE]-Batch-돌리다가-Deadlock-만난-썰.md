# 🌱 Batch 돌리다가 DeadLock 만난 썰

## 📌 상황

DashboardTodayWeather 테이블에 여러 batch job 들이 동시 접근할 때 발생하는 데이터 덮이는 경우를 테스트 해보고 싶었다. 

4개의 Batch job을 동시에 돌렸더니 `CannotAcquireLockException` 이 발생했다. 

```java
2025-08-20T20:43:00.046+09:00 ERROR 68861 --- [NyeoreumnagiBatch] [taskScheduler-3] o.s.s.s.TaskUtils$LoggingErrorHandler    : Unexpected error occurred in scheduled task

org.springframework.dao.CannotAcquireLockException: PreparedStatementCallback; SQL [INSERT INTO BATCH_JOB_INSTANCE(JOB_INSTANCE_ID, JOB_NAME, JOB_KEY, VERSION)
	VALUES (?, ?, ?, ?)
]; Deadlock found when trying to get lock; try restarting transaction
...
```

Batch Job들이 launch될 떄 여러 transaction 들이 BATCH_JOB_INSTANCE 테이블에 INSERT를 시도하다가 Lock을 서로 기다리다가 DeadLock이 발생했고, MySQL이 특정 Transaction을 강제 Rollback을 시켰고, Spring에서는 CannotAcquireLockException 이 발생한 것이다. 

---

## 📌 분석

원인을 분석해보고자 docker MySQL에 접속해서 mysql 엔진인 innoDB의 status 로그를 찍어 보았다. 

```SQL
mysql> SHOW ENGINE INNODB STATUS\G
```

`TRANSACTION 7260` 이랑 `TRANSACTION 7263`  트랜잭션이 nyeoreumnagi_database.BATCH_JOB_INSTANCE 테이블의 ‎JOB_INST_UN 인덱스에서 특정 record에 대해 각각 공유락인 S를 가지고 있고, Insert 를 하기 위해 베타락인 X를 가지려고 서로의 공유락 S를 기다리면서 deadlock이 발생했다는 뜻이다.

---

## 📌 동작과정

1. Job은 Job Name + Job Key 조합으로 서로 식별한다. 
2. Spring Batch는 DB에 default로 `BATCH_JOB_INSTANCE`라는 테이블을 생성하고, 새로운 Job을 실행할 때 기존에 있던 Job인지 판단하기 위해 Job name, Job key에 대해 unique index인 `JOB_INST_UN` 을 생성해둔다. 
3. 새로운 Job이 실행되면 `JOB_INST_UN` 를 통해 중복된 index 값이 있는지 판단한다. 
4. 없으면 해당 테이블에 새로운 record를 생성해야 한다. 근데 index이기 때문에 정렬된 상태로 insert 된다. 
5. 먼저 `Shared Gap Lock`을 가진다. 그리고나서 `Insert-Intention Lock`을 얻어낸 후 insert 연산을 수행한다. 
    1. `Shared Gap Lock` : 나 이제 insert 할거니까 끼어들지마 (공유락 S)
    2. `Insert-Intention Lock` : 이제 insert 실제로 할게 (베타락 X)

---

## 📌 우리의 상황

난 uvJob, sunriseSetJob, DailyHighJob, airQualityJob 총 4개를 동시실행한다. 근데 그중에서  DailyHighJob 이랑 AirQualityJob은 동일한 Job parameter를 사용한다. 

그래서 Job parameter가 같으니까 Job key는 같은 값을 가지게 된다. 그래서 unique index에 insert 할 때 같은 위치에 삽입되게 된다. 그래서 서로 Lock을 걸어야 하는 위치가 같은 것이다. 그래서 서로 S 락을 가지고 있고 X 락을 기다리는 상태라서 deadlock이 발생하는 것이다. 

이때 MySQL의 특성이 나오는데, MySQL은 특정 record에 insert/delete 연산을 수행할 때 해당 record에만 lock을 거는 것이 아니라 앞뒤로 특정 범위만큼 Lock을 걸고 진행한다. 이는 Repeatable Read 트랜잭션 격리 수준에서 팬텀 읽기를 방지하기 위해 사용되는 MySQL의 특성이다. 

그래서 SunRiseSetJob record에 대한 lock을 airQualityJob, DailyHigh가 서로 요청해서 생기는 문제인 것이다.


---

## 📌 해결

처음엔 그냥 Job parameter를 아예 다르게 해서 insert 되는 곳을 다르게 할까 생각했다. 근데 이 방법은 근본적인 해결책이 아닐수 있는게 Job Parameter를 다르게 한다고 해서 Gap 락을 걸어야 하는 범위가 겹치지 않는다는 보장이 없다. 

그러면 Batch Job의 실행 스케줄링을 다르게 해야하나? 해당 batch Job들은 하루에 한번만 실행되면 되고, 해결법도 쉬워서 매력적으로 보인다. 근데 뭔가 문제를 해결하는게 아니라 회피하는 느낌을 피할 수가 없었다. 

해결방법을 다룬 블로그 글들이 있어서 참고했다. 

[Spring batch job 동시 등록 Deadlock 문제 직면](https://velog.io/@12onetwo12/Spring-batch-job-%EB%8F%99%EC%8B%9C-%EB%93%B1%EB%A1%9D-Deadlock-%EB%AC%B8%EC%A0%9C-%EC%A7%81%EB%A9%B4-Deadlock-accessing-creating-a-job-on-sqlserver-when-multiple)

[Spring Batch Job Instance 추가시, 데드락 문제 해결](https://seongmok.com/90)

해결 방법들을 정리해보면 다음과 같다. 

1. `스케쥴링을 다르게 하기`
각 job에 대한 transaction이 동시에 접근하지 못하도록 스케쥴링 시간을 다르게 하는 것이다. 근데 이건 근본적인 해결책이 아니기도 하고 데이터 update 시점의 차이가 커질 수 있다는 점에서 별로라고 판단했다. 
2. `Batch 관련 설정 정보 Bean 등록`
JobRepository의 격리수준을 Repeatable Read에서 Read Commited로 바꾸어서 deadlock을 방지하는 것이다. 
3. `관련 Class Override`
이건 좀 복잡한 방법처럼 보였다. 이해를 포기하고 그냥 패스
4. `Version Up` 
Spring batch 5.0.0에서 해당 버그에 대한 patch가 되었다고 한다. 근데 이 문제를 발견한 시점이 4주차 스프린트이기 때문에 버전업에 대한 추가 버그 fix는 리소스가 많이 들 것 같다고 판단했다. 

위와 같은 이유들로 인해서 내가 선택한 방법은 2번이다.