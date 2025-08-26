# 🌱 프론트엔드 CI 구축

## 📌 상황

CI 과정이 없으니 코드 품질이 보장되지 않고, 배포 시 빌드 에러가 발생하는 경우가 잦았다.
이를 해결하기 위해 github action을 이용해 pr이 open될 시 빌드 테스트를 하고, 빌드 성공 여부를 코멘트로 남기는 워크플로우를 작성하였다.

netlify, amplify, vercel 등 ci/cd 워크플로우를 지원해주는 배포 플랫폼이 많지만, ci/cd 과정을 직접 경험해보고 싶어 github action을 사용하였다.


**ci workflow**는 **프론트엔드 빌드 테스트** 를 자동으로 실행하고, 결과를 **PR**에 코멘트로 남긴다.
이를 통해 PR 생성자 및 리뷰어가 빌드 성공 여부를 빠르게 확인할 수 있다.

---


## 📌 동작 과정
### **1. 동작 트리거**

```yaml
on:
  pull_request:
    types: [opened, synchronize, reopened]
    branches: [fe]

```

트리거 | 설명
-- | --
opened | 새로운 PR 생성 시
synchronize | PR에 새로운 커밋이 푸시될 때
reopened | 닫혔던 PR을 다시 열 때


> 조건부 실행:
> 
> 
> 아래 브랜치 규칙에 해당하는 경우에만 빌드 테스트가 실행된다.
> 

```yaml
if: ${{ startsWith(github.head_ref, 'feat/fe') || startsWith(github.head_ref, 'fix/fe') || startsWith(github.head_ref, 'refactor/fe') }}
```
**브랜치 이름이 다음 중 하나로 시작하는 경우만 실행된다.**

- `feat/fe-...`
- `fix/fe-...`
- `refactor/fe-...`

---

## **2. 실행 환경**

```yaml
runs-on: ubuntu-latest
```

- GitHub Actions에서 제공하는 **Ubuntu 최신 버전** 환경에서 실행
- 프론트엔드 빌드에 필요한 Node.js, pnpm 등을 자동 설치

---

### **3. 주요 동작 단계**

#### **1) 코드 체크아웃**

```yaml
- name: Checkout code
  uses: actions/checkout@v4
  with:
    ref: refs/pull/${{ github.event.pull_request.number }}/merge

```

- PR에서 **머지 대상 브랜치와 합쳐진 상태의 코드**를 체크아웃합니다.
- PR 리뷰 시 실제 머지 이후의 빌드 가능성을 미리 테스트할 수 있습니다.

---

#### **2) Node.js 설치**

```yaml
- name: Setup Node.js
  uses: actions/setup-node@v4
  with:
    node-version: 22

```

- Node.js 22 버전을 설치합니다.
- `pnpm` 사용을 위해 Node.js가 반드시 필요합니다.

---

#### **3) PNPM 설치**

```yaml
- name: Install PNPM
  uses: pnpm/action-setup@v2
  with:
    version: latest

```

- 최신 버전의 **pnpm**을 설치

---

#### **4) 프로젝트 의존성 설치**

```yaml
- name: Install dependencies
  working-directory: ./frontend
  run: pnpm install
```

- **frontend** 디렉토리에서 `pnpm install`을 실행
- `package.json` 및 `pnpm-lock.yaml` 기반으로 의존성을 설치합

---

#### **5) 프론트엔드 빌드 테스트**

```yaml
- name: Build FE
  id: build
  working-directory: ./frontend
  run: |
    set +e
    pnpm run build
    echo "status=$?" >> $GITHUB_OUTPUT
    set -e
```

- `pnpm run build` 명령어를 실행하여 빌드를 테스트합
- 빌드 성공 여부에 따라 출력 변수(status)에 값을 저장
    - `status=0` → 빌드 성공
    - `status=1` → 빌드 실패 등 에러 발생

---

#### **6) 빌드 결과를 PR에 코멘트**

```yaml
- name: Comment build result on PR
  uses: actions/github-script@v7
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    script: |
      const status = "${{ steps.build.outputs.status }}";
      const comment = status === "0"
        ? "✅ 빌드 테스트 성공!"
        : "❌ 빌드 테스트 실패 😭";

      await github.rest.issues.createComment({
        ...context.repo,
        issue_number: context.payload.pull_request.number,
        body: comment
      });
```

- 빌드 성공 여부에 따라 PR에 자동으로 코멘트를 남긴다.
- 예시 코멘트:
    - **빌드 성공**: ✅ 빌드 테스트 성공!
    - **빌드 실패**: ❌ 빌드 테스트 실패 😭

## 📌 추가적으로 보완하고 싶었던 점
###  git push 전에 검사를 해볼 수 없을까? 

초기에 빌드 세팅을 잘 해두면, 이후의 대부분의 빌드 에러는 lint 검사를 통과하지 못하는 경우가 많았다.
따라서 git push 전에 lint 검사를 강제하기 위해 husky를 도입하였고, Push 전에 lint 검사를 진행하는 플로우를 추가하였다.

```
#!/usr/bin/env sh

cd frontend && pnpm lint

```

추가 이후로 빌드 에러가 발생하는 확률이 크게 낮아졌다.
