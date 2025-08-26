# 라이브러리 선택 결정 과정

## 상태 관리

- 프로젝트에서 현재 시간을 기준으로 단기 날씨 데이터를 받아오고 시각화해야한다.

### Zustand vs Jotai

항목 | Zustand | Jotai
-- | -- | --
학습 난이도 | 낮음, Redux 경험자 친숙 | 낮음, atom 개념 이해 필요
전역 상태 관리 | 강점, store 단위로 관리 | 가능하지만 atom 단위로 흩어짐
부분 구독 최적화 | 선택적 구독 필요 | 기본적으로 atom 단위 최적화
React Suspense / Async 지원 | 미지원, middleware 필요 | 원자 단위로 자연스럽게 Suspense 지원
커뮤니티 / 생태계 | 크고 안정적, 미들웨어 많음 | 점점 성장 중, React 최신 기능 친화적


### zustand

- 프로젝트에서 날씨에 따라 테마 색상이 변화하고, 클라이언트의 시간에 따라 메인페이지의 기상그래프와 작업 일정이 한번에 업데이트 되어야 한다.
- 따라서 테마와 시간을 관리하며 프로젝트 전반적으로 사용할 수 있는 전역 변수 라이브러리가 필요하다고 느꼈고, **전역 변수를 중앙에서 관리할 수 있는** 라이브러리인 Zustand가 적합하다고 여겨 선택하였다.

### TanStack Query

- 프로젝트는 단기 날씨 정보를 기반으로 날씨 데이터를 시각화 하는 것이 중요하다. 날씨 데이터는 정각마다 변경되며, 정각이 지나기 전 까지는 데이터의 신선도가 크게 중요하지 않아, 데이터를 처음 fetch 시 1시간 동안은 캐싱을 하여 UX를 향상시키고 정각이 되면 refetch를 하여 데이터를 업데이트하기로 결정하였다.
- 따라서 서버 상태 관리, 캐싱 및 캐싱 무효화를 쉽게 할 수 있는 Tanstack Query를 도입하였다.

## 차트 라이브러리

- 날씨 정보 대시보드 구현을 위해 차트를 구현해야하는데, 어떤 라이브러리를 사용해야할 지 고민하였다.

### recharts vs chart.js
<img width="1375" height="889" alt="차트 라이브러리 비교분석" src="https://github.com/user-attachments/assets/e3784e31-527f-42cc-b8ba-198bcf451e22" />
- 코드 크기의 가벼움, 스타 수는 chart.js가 우세하지만 업데이트 추기와 최근 다운로드 수는 recharts가 우세하다,

---

항목 | Recharts | Chart.js
-- | -- | --
주 사용 대상 | React 전용 | React 포함 모든 JS 환경
기반 기술 | React + D3 기반 | Canvas 기반
렌더링 방식 | SVG | <canvas>
커스터마이징 | JSX 기반 구성으로 커스터마이징 쉬움 | 옵션 기반 커스터마이징. 고급 커스터마이징은 복잡함
퍼포먼스 | DOM이 많아지면 느릴 수 있음 | Canvas라 더 빠름 (대량 데이터에 유리)
애니메이션 | 기본 제공, React 애니메이션 친화적 | 기본 제공, 자연스러움
설치 용이성 | React 프로젝트에 바로 적용 가능 | React에서는 react-chartjs-2 추가 필요
타입스크립트 지원 | 우수 | 우수 (Chart.js v4에서 강화됨)

---

- chart.js는 캔버스 기반이고 recharts는 svg기반이라, 노드가 수천개 이상 될 경우 recharts를 사용하면 돔 조작을 많이하게 되어 성능 상 부담이 있을 수 있으나 우리 프로젝트에서는 데이터 양이 그치 않아 개발 생산성과 업데이트 주기, 최근 다운로드 수가 높은 recharts를 사용하는 것이 낫다는 판단 하에 recharts를 사용하기로 결정하였다.

## Date 라이브러리

- 작업 일정 어시스턴트 서비스인만큼, 시간의 정확성이 중요하며 시간을 계산하거나 시간 기반으로 작동하는 기능이 많다. 따라서 예외 처리가 내장되어 있고 쉽고 빠르게 코드를 작성할 수 있도록 Date 라이브러리를 사용해보기로 하였다.

### day.js vs date-fns

항목 | dayjs | date-fns
-- | -- | --
패키지 크기 | 작음 (~2KB gzipped) | 상대적으로 큼 (~12KB gzipped)
불변성 | 유지 | 유지
Tree-shaking | 전체 번들됨 (plugin 기반) | 모듈별 가져오기 가능
API 스타일 | 체이닝(메서드 체인) 기반 (moment.js 스타일) | 함수 기반 (lodash 스타일)
학습 곡선 | 간단 (moment.js 유사) | 약간 더 필요 (함수 모듈화)
로케일 | 기본 포함 (플러그인 추가 가능) | 많은 언어 지원 (모듈별 로딩 가능)
타임존/UTC 지원 | 플러그인 필요 (utc, timezone) | utcToZonedTime, formatInTimeZone 등으로 지원
타입 지원 | 보통 (TS 지원하지만 추론 약함) | 우수 (TS 추론 잘됨)
커뮤니티/유지보수 | 활발 | 매우 활발 (Slack, GitHub 활동 많음)

### 코드 예시

### dayjs

```tsx
import dayjs from 'dayjs';
import 'dayjs/locale/ko';

dayjs.locale('ko');
const result = dayjs().format('YYYY년 M월 D일 dddd'); // "2025년 8월 5일 화요일"
```

### date-fns

```tsx
import { format } from 'date-fns';
import { ko } from 'date-fns/locale';

const result = format(new Date(), 'yyyy년 M월 d일 EEEE', { locale: ko });
```

- dayjs는 옵셔널 체이닝으로 코드를 깔끔하게 작성할 수 있고, 패키지 크기가 더 작다.
- 따라서 dayjs를 사용하기로 결정하였다.