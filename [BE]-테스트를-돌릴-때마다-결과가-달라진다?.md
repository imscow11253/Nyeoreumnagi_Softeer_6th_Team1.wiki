# 🌱 로컬에서 테스트 코드를 수행할 때마다 결과가 달라진다. 

## 📌 상황

Batch 서버에서 기상 데이터를 기반으로 기상 특보 (호우, 이상고온, 서리 등)를 판단할 수 있어야 했다. 각 기상 특보를 판단하는 로직을 filter로 만들었고 전략 패턴을 사용해서 새로운 기상 특보가 추가되거나 조건이 수정되었을 떄 filter 구현체만 수정하면 되도록 만들었다. 

기상 데이터 중 `기온` 데이터인 TMP 값으로 `서리`, `이상고온` 을 판단하는 필터를 만들고 테스트 코드를 작성했다.

근데 테스트를 돌릴 때마다 테스트가 통과할 때가 있고 실패할 때가 있다. 왜??? 이게 말이 되나?

---

## 📌 분석

로그를 찍어보면서 해당 테스트를 돌릴 떄 어떤 일이 발생하는지 알아보았다.
테스트 코드의 given에서 mock 데이터를 만들어서 filter의 인자로 넘겨준다.

```java
//given
Map<String, List<VilageFcstResponse.Item>> parameter = Map.of(
      "0100", List.of(
              createItem("PCP", "250805", "0000", "250804", "0100", "30.0~50.0mm")
      ),
      "0200", List.of(
              createItem("PCP", "250805", "0000", "250804", "0100", "30.0~50.0mm")
      ),
      "0300", List.of(
              createItem("PCP", "250805", "0000", "250804", "0100", "30.0~50.0mm")
      )
);
//when
List<ShortTermWeatherDto.WeatherRiskDto> response = filter.filtering(parameter);
```

filter의 내부에서는 전달받은 Map의 entry를 List로 바꾼다. 

```java
List<Map.Entry<String, List<VilageFcstResponse.Item>>> entryList = new ArrayList<>(metrics.entrySet());
```

이 List의 요소에 대해서 log를 찍어보니 test를 실행할 때마다 순서가 달라지는 것을 확인할 수 있었다.

---

## 📌 원인
이 문제가 생긴 이유는 Collection 자료구조를 생각없이 막 써서 그런 것이었다. 

Map.of 정적 메소드를 들어가서 확인해보면 ImmutableMap 이라는 불변 Map 자료구조를 반환한다. 
이 자료구조에 대한 공식 문서를 보면 내부 요소의 순서를 보장하지 않는다는 내용이 있다. 

[[Java Development Kit Version 17 API Specification](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Map.html#unmodifiable)](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Map.html#unmodifiable)

<img width="632" height="344" alt="image" src="https://github.com/user-attachments/assets/1dc0c8f4-44c4-4ffa-9bc8-11f88113ddfa" />

그래서 test코드의 given에서 Map.of로 데이터를 생성하면 순서가 보장이 되지 않고, List로 변환할 때마다 날씨 데이터 순서가 달라지는 것이다. 

그래서 test code를 돌릴 떄마다 결과가 달라진 것이다.

---

## 📌 해결

요소가 들어가는 순서를 보장하는 Collection이 필요했다. 

그래서 LinkedHashMap을 사용하기로 했다.

```java
//given
Map<String, List<VilageFcstResponse.Item>> parameter = new LinkedHashMap<>();
parameter.put("0100", List.of(
        createItem("TMP", "250805", "0000", "250805", "0100", "445")
));
parameter.put("0200", List.of(
        createItem("TMP", "250805", "0000", "250805", "0100", "43")
));
parameter.put("0400", List.of(
        createItem("TMP", "250805", "0000", "250805", "0300", "76")
));
parameter.put("0500", List.of(
        createItem("TMP", "250805", "0000", "250805", "0500", "53")
));
```

그리고 테스트 코드뿐만 아니라 Processor 메인 로직에서도 LinkedHashMap을 반환하도록 수정했다. 

```java
//필요한 metric만 뽑아서 시간별로 그룹핑
Map<String, List<VilageFcstResponse.Item>> map = within24HoursWeatherInfo.stream()
        .filter(item -> targetCategories.contains(item.getCategory()))
        .collect(Collectors.groupingBy(
                VilageFcstResponse.Item::getFcstTime,
                LinkedHashMap::new,
                Collectors.toList()
        ));
```