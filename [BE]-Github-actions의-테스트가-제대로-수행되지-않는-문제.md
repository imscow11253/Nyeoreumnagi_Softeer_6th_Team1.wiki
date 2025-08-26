# 🌱 Github actions의 테스트가 제대로 수행되지 않는 문제

## 📌 문제 상황

Github actions에 Pull request 시 테스트를 수행하도록 workflow를 등록해두었다. CI 테스트가 PR 코드가 아닌 base branch에 대해서 수행되는 문제가 있었다.

## 📌 해결 방법

```
pull_request_target: 
    branches: [ "be" ]
```

기존 트리거는 위와 같다.

`pull_request_target`
- 기본 실행 context: base branch

CI 테스트의 실행 대상이 pull request branch가 아닌 base branch로 되어 있어 발생하는 문제라고 판단했다.

```
pull_request:
  branches: [ "be" ]
```

`pull_request`
- 기본 실행 context: pull request branch (변경된 커밋)

 트리거를 변경하여 문제를 해결할 수 있었다. 새로 변경된 코드에 대한 테스트를 수행하고 싶을 때는 `pull_request` 트리거를 사용하는 것이 적합하다.

#### 참고 자료

https://runs-on.com/github-actions/pull-request-vs-pull-request-target/