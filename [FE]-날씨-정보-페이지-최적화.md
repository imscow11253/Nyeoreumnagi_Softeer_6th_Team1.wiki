# 목표 1. 데이터 fetch하기 전에 초기값 상태가 잠시 보이는 걸 막을 수 없을까

## 현재 문제(상황)

API를 호출하고 데이터를 불러올 때까지 기존의 초기 화면이 잠깐 보였다가 사라지는 아쉬움이 있다.

https://github.com/user-attachments/assets/731b8dae-6768-46cb-b23c-e180afef06e0


## 방법 1. 단순히 isLoading 값으로 처리

제일 단순하고 쉬운 방법이다.

하지만,

`isLoading`은 “처음만” 로딩. 이후 필터/파라미터 변경 시는 `isFetching`이라 놓치기 쉽다.

→ 로딩 UI/상태 불일치.

다른 좋은 방법이 없을까?

## 방법 2. Suspense 적용

`CircularSpinner` 컴포넌트 제작 후 fallback 으로 담았다.

```jsx
const WeatherBoardPrecipitation = () => {
  return (
    <div css={S.WeatherBoardPrecipitation}>
        <Suspense
          fallback={
            <CircularSpinner minHeight={200} color={ColorPrimary.B700} />
          }
        >
          <PrecipitationContent />
        </Suspense>
    </div>
  );
};
```

# 목표 2. 각 컴포넌트에서 API 호출하는 방법을 최적화할 수 없을까

## 현재 문제(상황)

딱히 없음.

병렬적으로 잘 호출되고 있는 것 같음.

그렇게 느리지도 않고..

## 계획

굳이 최적화할 필요까지는 없을듯..

날씨 정보 페이지는 백엔드에서 **무조건 하루에 한번만** 업데이트 하기 때문에 API를 한번 호출하고 그날 자정까지는 프론트에서 캐시해도 되지 않을까

## 해결: useSuspenseQuery를 통한 캐싱

```jsx
import {
  useSuspenseQuery,
  type UseSuspenseQueryOptions,
} from '@tanstack/react-query';

export const useWeatherQuery = <TData = unknown>(
  queryKey: readonly string[],
  queryFn: () => Promise<TData>,
  options?: Partial<UseSuspenseQueryOptions<TData>>
) => {
  return useSuspenseQuery({
    queryKey,
    queryFn,
    staleTime: 24 * 60 * 60 * 1000, // 24시간
    ...options,
  });
};

```

```jsx
const { data: maxPrecipitation } = useWeatherQuery(
    ['weather', 'precipitation'],
    async (): Promise<GetDailyMaxPrecipitationResponse> => {
      const res = await getWeatherPrecipitation();
      return res.data;
    }
  );
```

# 목표 3. 각 API 마다 에러 발생 시 어떻게 처리할까

## 현재 상황

하나의 컴포넌트에서라도 에러가 발생하게 되면 아예 페이지가 날라가버린다..

## 해결 방법: ErrorBoundary 적용

`ErrorBoundary`를 **섹션(카드) 단위**로 두면 “그 섹션에서 난 오류만” 잡아서 대체 UI로 바꾸고, **대시보드 나머지 영역은 그대로 유지**

```jsx
class WeatherErrorBoundary extends React.Component<
  React.PropsWithChildren<WeatherErrorBoundaryProps>,
  WeatherErrorBoundaryState
> {
  constructor(props: React.PropsWithChildren<WeatherErrorBoundaryProps>) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(): WeatherErrorBoundaryState {
    return { hasError: true };
  }

  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    console.error('Weather component error:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      const { title = '날씨' } = this.props;

      return (
        <div>
          <h3>{title} 정보를 불러오는데 실패했습니다</h3>
          <p>잠시 후 다시 시도해주세요.</p>
        </div>
      );
    }

    return this.props.children;
  }
}

export default WeatherErrorBoundary;

```

```jsx
const WeatherBoardPrecipitation = () => {
  return (
    <div css={S.WeatherBoardPrecipitation}>
      <WeatherErrorBoundary title="습도">
        <Suspense
          fallback={
            <CircularSpinner minHeight={200} color={ColorPrimary.B700} />
          }
        >
          <PrecipitationContent />
        </Suspense>
      </WeatherErrorBoundary>
    </div>
  );
};
```

실제 사용할 때에는 가장 부모의 자식으로 넣어서 로딩이나 에러 상황에서도 컨테이너의 영역은 보이도록 했다.