# 🌱 Batch Processor에서 전략 패턴으로 기상특보 판단하기 

## 📌 상황

Batch Server의 Processor에서 기상 데이터 (강수량, 풍속, 기온 등) 를 기준으로 기상 특보(호우, 이상고온, 서리 등)를 판단하는 로직이 필요했다. 

근데 기상 특보가 정해져 있는게 아니라 추가될 수도 있는 것이고 기상 특보의 조건도 변경될 수 있다. `ex) 이상고온은 31도 이상` 

그래서 변화에 유연하면서 수정은 적은 구조를 고민해야했다.

---

## 📌 해결

여러 대안이 있었다. 단순 룰 엔진 적용, DB에 룰 저장, 전략패턴, enum map…

결론은 `전략패턴`을 선정했다. 
왜? Why?

단순 룰 엔진은 if-else 범벅이 될 것 같았다. —> OCP 위반

DB에 룰 저장은 DB까지 조회를 해야한다는 점에서 processor가 DB를 조회한다는게 역할에 맞지 않다는 생각들었고, IO 리소스가 많이 든다고 생각했다. 

enum map은 map을 계속 수정해야 한다는 단점이 존재해서 별로다. 

전략 패턴은 전략에 따라 구현체를 나누기 떄문에 특정 수정사항이 생기면 해당 구현체만 수정하면 된다. 

그리고 새로운 기상 특보가 추가되어도 기존 구현체를 수정할 필요없이 새로운 구현체를 만들어서 추가하기만 하면 된다는 점에서 장점이 있다고 생각했다.

### **GoF 디자인패턴 책 직접 인용**

> "Define a family of algorithms, encapsulate each one, and make them interchangeable. Strategy lets the algorithm vary independently from clients that use it." “알고리즘 군을 정의하고, 각각을 캡슐화하며, 그것들을 서로 교환 가능하게 한다. 전략 패턴은 알고리즘을 사용하는 클라이언트와 독립적으로 알고리즘을 변경할 수 있게 해준다.”
> — GoF, Design Patterns, 1995


