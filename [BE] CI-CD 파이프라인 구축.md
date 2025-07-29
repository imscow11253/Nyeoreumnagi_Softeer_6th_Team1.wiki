# 📌 CI (Continuous Integration) 과정

```mermaid
flowchart TD
    A["PR 생성 (backend 브랜치 대상)"] --> B[CI 시작]
    B --> C["Checkout 코드 (actions/checkout)"]
    C --> D["Set up JDK 17 (Temurin)"]
    D --> E[Set up properties]
    E --> F[application.properties 생성 및 값 삽입]
    F --> G[gradlew 실행 권한 부여]
    G --> H[Gradle 테스트 및 커버리지 리포트 실행]
    H --> I[jacoco-report 사용하여 PR에 커버리지 코멘트 작성]
```