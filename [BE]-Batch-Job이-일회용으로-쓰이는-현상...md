# 🌱 Batch Job이 첫 실행만 잘 동작하고 이후부터는 안된다..?

## 📌 상황
Shadow table을 적용한 Batch 프로젝트를 배포나서부터 자꾸 ShortTermWeatherForecast와 WeatherRisk 테이블이 비워지는 현상이 발견되었다. 

처음엔 단순하게 기상청 서버의 에러라고 생각했다. 기상청에서 응답을 못주게 되거나 timeout이 나서 job이 실패하게 되고, afterStep이 실행되어서 데이터가 없는 shadow table이 rename되어서 초기화 되는 것이라고 생각했다. 

그래서 job이 정상종료될 때만 afterStep이 실행되도록 정의했는데도 자꾸 ShortTermWeatherForecast와 WeatherRisk 테이블이 비워지는 것이다. 이유가 뭘까?

<img width="645" height="104" alt="image" src="https://github.com/user-attachments/assets/e47f7f8f-ca66-4942-93d1-c1dcadcae996" />

batch 서버가 배포된 인스턴스에 들어가서 로그를 보니,
batch 서버가 띄워지고 처음 실행되는 job에 대해서는 잘 동작하는데 그 이후에 실행되는 job에 대해서는 Reader가 한 번만 호출되고 바로 job이 COMPLETED 상태로 종료되는 것이다. 그래서 afterStep이 돌고, 데이터가 하나도 들어가지 않은 shadow table이 rename되면서 데이터들이 날라가는 것이다. 

---

## 📌 분석

처음에는 단순하게 기상청 open api 서버의 변덕인줄 알고 afterStep에서 shadow table의 record 개수가 임계값 이하면 rename을 시키지 않으려고 했다. 

근데 Batch를 개발하면서 알게된 사실 중 하나는 Reader에서 null을 반환하면 Job이 정상종료 처리 된다는 것이다. 그래서 Reader의 어느부분에서 null이 반환되는지 확인하니 다음 부분에 있었다.

```java
if (index >= locations.size()) {
    return null;
}
```

그럼 여기서 항상 조건문에 들어간다는 소리인데 새로운 job이 실행될 때마다 index가 초기화가 되지 않거나 location.size()가 새로운 job일때마다 0이라는 뜻이다.

근데 후자는 말이 안된다. DB에 unique_nx_ny는 항상 존재하기 때문이다. 
그래서 전자를 의심했고 결론은 맞았다. 

index 필드가 static으로 선언되어 있었어서 job마다 따로 생성되는 것이 아니라 전역적으로 하나만 생성되는 것이다. 그래서 첫 번째 job에서 location의 size 만큼 크기가 채워지고 초기화가 안되니까 다음 job부터 바로 조건문이 true가 되는 것이다.

---

## 📌 해결

static 선언을 철회하고 모든 batch job마다 StepScope 어노테이션을 붙여서 해당 reader 빈 생성 시점을 새로운 Job이 실행될 때마다로 제한해두었다. 
