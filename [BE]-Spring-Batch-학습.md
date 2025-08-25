# 🌱 Spring Batch에 대해서 공부해보자. 

## 📌 Spring Bathc란?

- 배치 애플리케이션
    1. 일정 주기로 어떤 일련의 작업을 수행해야 할 때
    2. 실시간 처리가 어려운 대량의 데이터를 처리할 때 
    
    배치 처리란 컴퓨터에서 **사람과 상호작용 없이** 이어지는 작업의 실행이다. 보통 대규모 작업을 처리하는데 용이하게 사용된다. Batch는 **대용량 데이터 처리가 절대적인 요구 사항**이고, 그것을 지원하기 위한 프레임워크이다. 
    
    ex) 배달의 민족에서 한달 동안의 매출 데이터를 이용한 월 매출 집계, 정해진 시간에 구독을 신청한 회원들에게 메일을 일괄 전송
    
    그냥 클래스 메서드로 구현해서 호출해서 실행하면 안돼? 왜 굳이 Batch application 으로 구현해야 하는데? 특정 시간에 수행하도록 하는 스케쥴러 프레임워크 많잖아? 수행할 작업의 단위가 작다면 이렇게 구현해도 된다. 하지만 작업의 단위가 대규모라면 ~~억개의 데이터를 처리해야 한다면? Batch application 은 대용량 처리를 위한 규격화된 방법을 제공해줌으로써 대규모 데이터 처리를 지원한다. 
    
    보통 특정 시간에 어떤 일련의 작업을 수행하기 위해서 Batch를 사용하는데 그건 대용량 작업을(= 컴퓨터 자원을 많이 요구하는 작업) 트래픽이 상대적으로 적을 때 수행하기 위해 스케쥴러를 사용하는 것 뿐이지 특정 시간에 작업을 수행하는 것이 Batch 의 메인 topic은 아니다.

- 웹 애플리케이션 vs 배치 애플리케이션

<img width="521" height="295" alt="image" src="https://github.com/user-attachments/assets/00a2b052-26b1-49cb-ba75-40fe43f05d42" />

Web appliction 에서는 사용자와 계속 interaction이 이루어지고 그게 주력인데 Batch application 은 외부에서 요청이 한 번 딱 오면 정해진 작업을 알아서 수행하고 알아서 결과를 DB 에 저장하든 뭘하든 내부에서 처리를 끝내버린다. 

Web은 실시간 처리 Batch는 후속 처리, Web은 QA 가 편하지만 Batch는 펀하지 못하다. —> 그래서 test code를 더욱 잘짜야 한다고 한다. (향로님 피셜)


- Batch vs Quartz

<img width="472" height="286" alt="image" src="https://github.com/user-attachments/assets/d9a169ec-8362-478b-99c7-fa550ffd60ce" />

Quartz는 스케줄링 프레임워크이다. Quartz는 spring Batch 의 보완재일 뿐이지 대체제가 아니다. 앞서 이야기 했듯이 Quzrtz와 같은 스케쥴러는 Batch가 일련의 작업을 수행할 수 있도록 해주는 trigger의 역할이지 Batch와는 엄연히 다른 프레임워크이다. 

- 동작 방식
    
    데이터의 용량이 어마무시하기 때문에 처리하고자 하는 모든 데이터를 메모리에 올리기엔 메모리 용량이 부족하다. 그래서 Batch의 기본 동작은 특정 단위 (PageSize) 만 읽어와서 작업한 뒤 특정 단위 (chunkSize) 만큼만 DB에 commit 하는 것이다.   JPArepository.findALL() —> 이런 메소드는 Batch에서 지양한다. 
    
    ex) 배민 주문 정보를 10000건 씩 기준으로만  끊어서 가져오고 처리한다. 
    
- Spring Batch의 내부 아키텍쳐

<img width="419" height="299" alt="image" src="https://github.com/user-attachments/assets/51aecbee-6e0a-4c93-ad9e-09da5bf2b17a" />

- Job
    
    Batch의 실행단위, 우리가 처리해야 할 일괄적인 작업을 말한다. ex - 배민에서 한 달간 주문을 집계해서 통계를 낸다. 
    
- Step
    
    Job의 작업을 세분화한 것, job 을 수행하기 위한 단계이다. job은 여러 단계의 step으로 이루어진다. 
    
    ex 
    
    1. 한 달 간 주문 데이터를 조회한다. 
    2. 주문자의 나이 별로 나눈다. 
    3. 메뉴의 카테고리 별로 나눈다. 
    
    …
    
    최종. 분석한 결과를 DB에 저장한다. 
    
    이뿐만 아니라 실패했을 때의 step 도 존재하여서 상황에 따라 step의 분기처리가 가능하다. 
    
- ItemReader, ItemProcessor, ItemWriter
    
    step은 또 내부적으로 Reader, Processor, Writer가 구현되어있다. 이건 step에서 수행할 작업의 성격에 따라 필요한 것을 구현해서 사용하면 된다. Reader는 DB에서 작업처리에 필요한 데이터를 읽어오는 역할을 하고, Processor는 Reader에서 가져온 데이터를 작업하는 과정이 구현된다. Writer에서는 작업이 끝난 데이터를 다시 DB에 넣는 작업을 수행한다. 각 Step에서 수행하는 작업의 성격에 맞게 필요한 것을 구현하면 된다. 
    
- JobLauncher
    
    위에서 언급한 Job과 Step 들은 모두 Bean으로 등록되어서 Spring container에 의해 관리되는데 이렇게 Bean으로 등록된 Job 과 Step들을 실행시키는 것이 JobLauncher이다. 이것도 개발자가 구현해야 한다.  
    
- JobRepository
    
    Batch 에서 Job과 Step들이 호출되고 실행되는 과정에 대한 기록이 저장되는 곳이 JobRepository이다. 그래서 Batch 작업을 수행하다가 오류가 생기거나, 실행이 되지 않았을 경우, JobRepository에 log를 확인해본다면 디버깅이 쉬워진다.

---

## 📌 내부 동작 원리 

우리가 reader, processor, writer를 선언하고 넣으면 내부적으로 이렇게 동작한다. 

```java
while (더 읽을 데이터 남음) {
    List<I> items = new ArrayList<>();

    // 2-1. chunk 크기까지 반복해서 read & process
    for (int i = 0; i < chunkSize; ++i) {
        I input = reader.read();
        if (input == null) break; // 데이터 끝

        O output = processor.process(input); // (processor 없으면 그대로)
        if(output != null) {
            items.add(output);
        }
    }

    // 2-2. 읽은/가공한 아이템을 writer로 전달 (items가 비었으면 종료)
    if (!items.isEmpty()) {
        writer.write(items);                                                           
    }
}
```

즉 우리가 사이즈가 5인 List에 대헤서 chunksize를 2로 지정하면 작업 흐름은 다음과 같다. 

`=============== transaction 시작 ===============`

1. Reader가 index 0 읽음
2. Processor가 index 0에 대해서 가공
3. Reader가 index 1 읽음
4. Processsor가 index 1에 대해서 가공
5. chunkSize 2에 도달
6. Writer가 index 0, 1에 대해서 쓰기 작업 수행

`=============== transaction 커밋 ===============`

`=============== transaction 시작 ===============`

1. Reader가 index 2 읽음
2. Processor가 index 2에 대해서 가공
3. Reader가 index 3 읽음
4. Processsor가 index 3에 대해서 가공
5. chunkSize 2에 도달
6. Writer가 index 2, 3에 대해서 쓰기 작업 수행

`=============== transaction 커밋 ===============`

`=============== transaction 시작 ===============`

1. Reader가 index 4 읽음
2. Processor가 index 4에 대해서 가공
3. 더이상 읽을 데이터가 없음
4. Writer가 index 4에 대해서 쓰기 작업 수행

`=============== transaction 커밋 ===============`

---