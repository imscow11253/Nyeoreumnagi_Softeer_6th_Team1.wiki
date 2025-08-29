# 🌱 MySQL 특징인 Gap Lock 부숴보자. 

## 📌 DB 트랜잭션 격리 수준

### Serializable
<img width="451" height="440" alt="image" src="https://github.com/user-attachments/assets/b326d4fb-0e6a-464e-9564-56f8f499b885" />

가장 높은 격리 수준으로, 각 트랜잭션이 순차적으로 실행된다. 이전 Transaction이 commit, rollback 되어야만 다음 Transaction이 동작할 수 있다. 

특징 
- 트랜잭션이 직렬적으로 동작하므로 Dirty Read, Non-repeatable Read, Phantom Read 모두 방지
- 단, 트랜잭션이 동시 실행이 되지 않으므로 동시성이나 성능이 매우 떨어진다. 
- 극단적으로 안전한 작업이 필요한 경우에만 사용해야 한다. 

### Repeatable Read
<img width="454" height="483" alt="image" src="https://github.com/user-attachments/assets/c2def082-dd6a-4724-b4b1-83ea37a248b1" />

두번째로 높은 격리 수준으로, begin 하는 시점의 데이터 버전을 해당 트랜잭션이 실행되는 동안 보장한다. 만약 특정 트랜잭션이 시작할 떄 id가 2인 사람의 이름이 '규현'이면, 그 트랜잭션이 살아았는 동안은 다른 트랜잭션이 id 2번인 사람의 이름을 바꾸어도 계속 '규현'으로 읽을 수 있다. 

이게 가능한 이유는 MVCC 때문이다. Multi-Version Concurrency Control 의 약자로, 특정 SQL 쿼리가 실행되어서 데이터가 변경될 때, 변경되기 이전의 데이터를 undo 공간에 남겨두고 이걸 참고하게 해서 Repeatable Read를 보장하는 것이다. 

근데 Repeatable Read에서 Phantom Read가 발생할 수 있다. 

<img width="482" height="381" alt="image" src="https://github.com/user-attachments/assets/d4a84946-1de3-4ec1-aa7f-90e8394da6b3" />

주로 select을 하는 중에 다른 트랜잭션에서 Insert/Delete 연산을 하면 발생한다. 이떄도 undo를 참고하면 해결할 수 있긴 한데.. SELECT FOR SHARE/UPDATE 같이 record에 lock을 걸어야 하는 경우는 undo를 참고할 수가 없다. undo는 only-read 라서 lock을 지원하지 않기 때문이다. 

MySQL은 이러한 Phantom Read를 방지하기 위해서 Gap Lock을 사용한다. 

## 📌 Gap Lock이 뭔데?

<img width="530" height="309" alt="image" src="https://github.com/user-attachments/assets/28f44997-dfbc-43d8-b8d0-f829f09f9ff8" />

Gap Lock을 한마디로 표현하면 '실제 존재하지 않는 레코드 공간(간격)을 잠그는 것'이다. 주목해야할 점은 record가 아니라 간격 자체를 잠근하다는 것이다. 

위의 Transaction 예제에서 2번 Transaction이 id > 50인 record에 대해서 select을 한다. 이때 id > 50인 모든 간격에 대해서 Gap Lock을 걸게 되면 1번 Transaction은 Gap Lock에 의해서 Insert를 할 수 없다. 그래서 Phantom Read를 방지하는 것이다. 


## 📌 Gap Lock의 목적

MySQL에서는 Repeatable Read를 보장하기 위함도 있지만 다양한 곳에서 Gap Lock이 사용된다. 

1. Repeatable Read 격리 수준 보장
2. Replication 일관성 보장 (Binary Log Format = Statement 또는 Mixed)
3. Foreign Key 일관성 보장

1번은 위의 Transaction 예시에서 설명을 했다. 

<img width="482" height="381" alt="image" src="https://github.com/user-attachments/assets/d4a84946-1de3-4ec1-aa7f-90e8394da6b3" />

위의 상태에서 id가 50 초과인 정보를 select 하는 경우에 id > 50인 구간에 대해서 Gap Lock을 걸게 된다. 이때 Gap Lock에 의해서 첫 번째 트랜잭션이 insert 연산을 할 수 없게 되고 Repeatable Read를 보장하게 되는 것이다. 

2번은 좀 재밌는데 처음 안 사실이 많다. MySQL은 availability를 위해서 데이터 Replication을 가지는데, 실제 데이터를 복제해서 저장하는 것이 아니라 실행된 SQL query를 저장해두거나 row 단위로 실행 작업을 저장한다. 이를 Binary Log 파일이라고 한다. 이때 binary log 파일을 어떤 형식으로 저장할지 설정할 수 있는데 STATEMENT, ROW, MIXED로 나뉜다. 

STATEMENT와 MIXED는 실행된 SQL 문장을 기록한다. 이떄 SQL 실행 순서와 실제 DB에 적용된 순서를 보장하기 위해서 Gap Lock이 사용된다. 

<img width="702" height="150" alt="image" src="https://github.com/user-attachments/assets/883ad2a0-3d7d-4abc-9e2a-2e05ce50c6b6" />

여기에서 Gap Lock이 없으면 실제 SQL 실행 순서는 Transaction 1 -> Transaction 2 로 binary 로그가 기록되지만, 실제 DB에 실행된 순서는 Transaction 1 begin -> Transaction 2 begin & commit -> Transaction 1 commit이 될 수 있다. 




