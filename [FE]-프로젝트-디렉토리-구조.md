# 디렉토리 구조
```
frontend
├── public                    // 정적 파일 (font, favicon)
├── src
│   ├── apis                  // API 통신
│   ├── assets                // 정적 자산 파일 및 컴포넌트 (icons, images)
│   ├── components            // 재사용 UI 컴포넌트
│   ├── constants             // 상수값
│   ├── hooks                 // 커스텀 React 훅
│   ├── layouts               // 레이아웃 관련
│   ├── lib                   // 자체 모듈 패키지 (dnd)
│   ├── pages                 // 페이지별 패키지
│   ├── routes                // 라우팅 설정
│   ├── store                 // 전역 상태 관리
│   ├── styles                // 스타일 테마
│   ├── types                 // 타입 정의
│   ├── utils                 // 유틸리티 함수
│   └── App.tsx               // 메인
```

하나의 컴포넌트에 대해 

- view에 해당하는 `ComponentName.tsx`
- 해당 컴포넌트에서만 사용되는 스타일 모음의 `ComponentName.style.ts`

**구성을 기본**으로 한다.

(경우에 따라서는 스타일 분리를 하지 않거나 폴더화 하지 않음)

## / public

> Vite 프로젝트에서 빌드 시 그대로 복사되는 정적 파일들을 저장
<img width="528" height="143" alt="image" src="https://github.com/user-attachments/assets/659b2461-cc88-42e1-9f62-fe4735bdd53e" />


### / fonts

- 웹 폰트 파일들을 저장

### / icons

- 아이콘 파일들을 저장

---

## **/ src**

> top-level 디렉토리

<img width="528" height="663" alt="image" src="https://github.com/user-attachments/assets/3f808bb6-4121-4c53-a24a-ed5179c8db62" />


### / apis

- API 통신을 담당하는 함수들을 저장
    - `shared` 폴더: 공통 API 유틸리티 및 설정
    - 백엔드에서 정의한 도메인 별로 파일 분리

```
├── shared
│   ├── ApiError.ts
│   ├── HTTP.ts
│   ├── apiRes.type.ts
│   └── customFetch.ts
├── auth.api.ts
├── damage.api.ts
├── member.api.ts
├── myWork.api.ts
├── weather.api.ts
└── work.api.ts
```

### / assets

- 프로젝트에서 사용하는 정적 자산들을 저장
    - `iconComponents` 폴더: SVGR로 변환된 React 컴포넌트 형태의 아이콘들
    - `icons` 폴더: 단순 아이콘 svg 파일 카테고리별 저장
    - `images` 폴더: 좀 복잡한 일러스트/그래픽 이미지 스타일의 svg 파일

```
├── iconComponents
├── icons
│   ├── crop
│   ├── flat
│   └── glass
└── images
    ├── LogoText.svg
    ├── pestDemage
    └── weatherDemage
```

### / components

- 여러 곳에서 재사용 가능한 UI 컴포넌트들을 저장
    - `common` 폴더: 전역에서 어디서든 끼워 넣는 글로벌 베이스 UI
    - 그 외: 페이지/도메인 독립 범용 컴포넌트

```
├── common
│   └── CircularSpinner.tsx
├── iconCrossfade
│   └── IconCrossfade.tsx
├── portalToolTip
│   └── PortalToolTip.tsx
├── tab
│   ├── Tab.styles.ts
│   └── Tab.tsx
└── toolTip
    ├── ToolTip.style.ts
    └── ToolTip.tsx
```

### / constants

- 애플리케이션에서 사용하는 상수값들을 저장

```
├── iconElements
│   ├── cropIcons.ts
│   ├── damageGraphic.ts
│   ├── flatIcons.ts
│   ├── glassIcon.ts
│   └── glassMobileIcon.ts
├── cropName.ts
├── menuItems.ts
└── workTimeCoordinate.ts
```

### / hooks

- 여러 곳에서 재사용 가능한 훅들을 저장

```
├── useClickOutside.ts
├── useFadeTransition.ts
...
├── useVisibility.ts
└── useWeeklyCalendar.ts
```

### / layouts

- 전체 레이아웃과 관련된 컴포넌트들을 저장

```
├── navBar
│    ├── NavBar.styles.ts
│    └── NavBar.tsx
├── GlobalStyles.tsx
└── Layout.tsx
```

### / lib

- 자체 모듈 패키지들을 저장

```
└── dnd
    ├── components
    ├── hooks
    ├── types
    └── utils
```

### / pages

- 페이지별 패키지들을 저장
    - url 기준으로 페이지 분리
    - 각 페이지를 기능 패키지로 묶고, 내부 `components/hooks/utils`는 그 페이지 전용(외부 참조 금지)으로 캡슐화해 → 변경 책임을 화면 단위로 묶음

```
├── homePage
│   ├── HomePage.tsx
│   ├── components
│   ├── desktop
│   └── mobile
├── loginPage
│   ├── LoginPage.style.ts
│   ├── LoginPage.tsx
│   └── hooks
└── weatherBoardPage
    ├── WeatherBoardCommon.style.ts
    ├── WeatherBoardPage.style.ts
    ├── WeatherBoardPage.tsx
    ├── components
    ├── hooks
    └── utils
```

### / routes

- 라우팅 관련 설정과 가드를 저장

```
├── Router.tsx
└── guards
    └── ProtectedRoute.tsx
```

### / store

- 전역 상태 관리 스토어들을 저장

```
├── useIsMobileStore.ts
├── useMaxLayerStore.ts
├── useTimeStore.ts
├── useTokenStore.ts
├── useUserStore.ts
└── useWeatherConditionStore.ts
```

### / styles

- 스타일 관련 설정과 테마를 저장

```
├── borderRadius.ts
├── colors.ts
├── createThemeAssets.ts
├── customBorderGradientStyles.ts
├── effects.ts
├── flexStyles.ts
├── gradientMask.ts
├── gradientStyles.ts
├── spacing.ts
├── typography.ts
└── weatherTheme.ts
```

### / types

- 타입 정의들을 저장
    - `openapiGenerator` 폴더: openapi-generator를 활용한 자동 타입 생성

```
├── openapiGenerator
│   ├── index.ts
│   └── models
├── replaceTimesDateToString.type.ts
├── btnSelectChip.type.ts
├── crop.type.ts
├── damage.type.ts
├── theme.type.ts
├── tooltip.type.ts
├── weather.types.ts
├── workCard.type.ts
├── workCell.type.ts
└── workChip.type.ts
```

### / utils

- 여러 곳에서 재사용 가능한 유틸리티 함수들을 저장

```
├── converHexToRGBAUtil.ts
├── formatTimeUtil.ts
├── getWeatherUnitUtil.ts
├── groupDataRecordUtil.ts
└── koreanParticleUtil.ts
```