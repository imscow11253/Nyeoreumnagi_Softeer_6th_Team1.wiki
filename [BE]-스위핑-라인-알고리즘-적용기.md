# 🌱 겹치는 구간 판단할 때 스위핑 알고리즘을 적용해보자~!

## 📌 상황

사용자의 위치 (nx, ny)에 해당하고 오늘 날짜 기준으로 WeatherRisk를 DB에서 가져온다. 

근데 WeatherRisk를 계산해서 저장하는 batch 서버에서는 시간대가 겹치는 것을 고려하지 않았다. 이게 2개 겹쳐진다고 하면 그냥 보여줘도 무관할 수 있는데, 3개, 4개까지 겹쳐지게 되면 홈페이지에서 글씨가 겹친다든지 UI가 이쁘게 보이지 않을 것이라는 우려가 있었다.

그래서 프론트와 논의 끝에 겹치는 구간에 대해서는 특보의 우선순위가 높은 것을 우선으로 보여주는 것으로 결정했다. 

그런데 구현이 만만치 않았다.

---

## 📌 고민

단순하게 생각하면 쉽다. 

특보에는 해당 기상 특보가 언제부터 시작해서 언제까지 유지되는지를 나타내는 StartTime, EndTime 정보를 가지고 있다.

WeatherRisk를 startTime 기준으로 정렬한 다음, 이중 for문으로 자신보다 뒤에 있는 WeatherRisk의 startTime이 자신의 endTime보다 앞에 있으면 겹치는 것으로 판단하고 우선순위를 적용하면 된다. 

근데 그러면 시간 복잡도가 `O(n^2)`이 나오게 된다. 
마음에 들지 않았다. 

다행히 우리팀에는 알고리즘 고인물(?)인 규현님이 계셨고, 상황을 설명드리니 스위핑 라인 알고리즘을 추천해주셨다.

---

## 📌 리서치 

기본적으로 스위핑 알고리즘이란 한 번의 순회만으로 문제를 해결하는 알고리즘을 뜻한다. 

관련 백준 문제는 다음과 같다. 

[백준 문제 링크](https://www.acmicpc.net/problem/1689)

startTime-endTime으로 이루어진 구간을 시작점, 끝점으로 각각의 점으로 나눈뒤 List에 넣고 정렬한다. 

그런 다음 각 점을 순회하면서 룰 기반으로 판단하면 된다. 
이때 우선순위는 `Comparator` 클래스를 커스텀해서 enum 클래스의 ordinal() 대로 우선순위가 적용되도록 했다. 

그리고 List의 각 점들을 커스텀한 `Comparator`가 적용된 `TreeSet` (Red-Black Tree)에 넣으면서 해당 구간에서 보여질 가장 우선순위가 높은 WeatherRisk를 찾아내면 된다. 구간을 언제 끊고 추가할지는 해당 `TreeSet`을 사용하는 곳에서 결정하면 된다. 

처음 naive하게 구현한 코드는 다음과 같다.

```java
private List<GetFcstRiskResponse.WeatherRiskDto> getRemovedOverLappingDTO(List<WeatherRisk> weatherRisks){
      class LinePoint implements Comparable<LinePoint> {
          int time;
          boolean isStart;
          WeatherRisk risk;
          LinePoint(int time, boolean isStart, WeatherRisk risk) {
              this.time = time;
              this.isStart = isStart;
              this.risk = risk;
          }
          @Override
          public int compareTo(LinePoint o) {
              if (this.time != o.time) return Integer.compare(this.time, o.time);
              return Boolean.compare(!this.isStart, !o.isStart); // start(true) 우선
          }
      }

      //각 구간의 시작점, 끝점을 List로 저장
      List<LinePoint> linePoints = new ArrayList<>();
      for (WeatherRisk r : weatherRisks) {
          linePoints.add(new LinePoint(r.getStartTime(), true, r));
          linePoints.add(new LinePoint(r.getEndTime(), false, r));
      }
      Collections.sort(linePoints);

      //우선순위 Comparator (enum클래스의 ordinal이 높을수록 우선순위 높음)
      Comparator<WeatherRisk> prioComp = Comparator
              .comparingInt((WeatherRisk r) -> r.getType().ordinal())
              .reversed();
      TreeSet<WeatherRisk> actives = new TreeSet<>(prioComp.thenComparingLong(WeatherRisk::getWeatherRiskId));

      List<GetFcstRiskResponse.WeatherRiskDto> result = new ArrayList<>();
      int lastTime = -1;
      WeatherRisk currentShow = null;

      //TreeSet에 하나씩 넣으면서 우선순위에 따른 구간 계산
      for (LinePoint lp : linePoints) {
          if (lastTime != -1 && lastTime < lp.time && currentShow != null) {
              if (!result.isEmpty()) {
                  GetFcstRiskResponse.WeatherRiskDto prev = result.get(result.size() - 1);
                  // 위험 종류가 같고, 시간 끊김 없이 연속되면 합침
                  if (prev.category().equals(currentShow.getType().getDescription())
                          && prev.endTime().equals(String.valueOf(lastTime))) {
                      GetFcstRiskResponse.WeatherRiskDto merged =
                              new GetFcstRiskResponse.WeatherRiskDto(prev.category(), prev.startTime(), String.valueOf(lp.time));
                      result.set(result.size() - 1, merged);
                  } else {
                      result.add(new GetFcstRiskResponse.WeatherRiskDto(currentShow.getType().getDescription(),
                              String.valueOf(lastTime), String.valueOf(lp.time)));
                  }
              } else {
                  result.add(new GetFcstRiskResponse.WeatherRiskDto(currentShow.getType().getDescription(),
                          String.valueOf(lastTime), String.valueOf(lp.time)));
              }
          }
          if (lp.isStart) {
              actives.add(lp.risk);
          } else {
              actives.remove(lp.risk);
          }
          currentShow = actives.isEmpty() ? null : actives.first();
          lastTime = lp.time;
      }

      return result;
  }
```

굉장히 보기 싫다. 
SRP도 안지켜졌고, 인덱스도 엄청 들어갔다.

---

## 📌 리팩토링

해당 메서드를 유틸 클래스로 분리시켰다. 

```java
public class WeatherRiskIntervalMerger {

    public static List<GetFcstRiskResponse.WeatherRiskDto> merge(List<WeatherRisk> risks) {
        List<LinePoint> points = getLinePoints(risks);
        Collections.sort(points);

        TreeSet<WeatherRisk> actives = new TreeSet<>(getRiskComparator());
        List<GetFcstRiskResponse.WeatherRiskDto> merged = new ArrayList<>();

        int lastTime = -1;
        WeatherRisk showing = null;

        for (LinePoint p : points) {
            if (lastTime != -1 && lastTime < p.time() && showing != null) {
                addOrMergeInterval(merged, showing, lastTime, p.time());
            }
            if (p.isStart()) actives.add(p.risk());
            else actives.remove(p.risk());
            showing = actives.isEmpty() ? null : actives.first();
            lastTime = p.time();
        }
        return merged;
    }

    private static List<LinePoint> getLinePoints(List<WeatherRisk> risks) {
        List<LinePoint> points = new ArrayList<>();
        for (WeatherRisk r : risks) {
            points.add(new LinePoint(r.getStartTime(), true, r));
            points.add(new LinePoint(r.getEndTime(), false, r));
        }
        return points;
    }

    private static Comparator<WeatherRisk> getRiskComparator() {
        return Comparator.comparingInt((WeatherRisk r) -> r.getType().ordinal())
                .reversed()
                .thenComparingLong(WeatherRisk::getWeatherRiskId);
    }

    private static void addOrMergeInterval(List<GetFcstRiskResponse.WeatherRiskDto> merged, WeatherRisk risk, int start, int end) {
        String riskType = risk.getType().getDescription();
        String s = String.valueOf(start);
        String e = String.valueOf(end);
        if (!merged.isEmpty()) {
            GetFcstRiskResponse.WeatherRiskDto last = merged.get(merged.size() - 1);
            if (last.category().equals(riskType) && last.endTime().equals(s)) {
                merged.set(merged.size() - 1, new GetFcstRiskResponse.WeatherRiskDto(last.category(), last.startTime(), e));
                return;
            }
        }
        merged.add(new GetFcstRiskResponse.WeatherRiskDto(riskType, s, e));
    }
}
```