# 1. 문제 상황

```jsx
const fetchWeather = async () => {
 try {
  const res = await getWeatherNow();
   if (res.data) {
    const weatherConditionFromApi = res.data.weatherCondition; // weatherCondition이 유효한 값인지 확인
     if ( weatherConditionFromApi &&
      Object.values(WEATHER_CONDITIONS).includes(
       weatherConditionFromApi as WeatherConditionsType
      )
     ) {
	      setWeatherCondition(
	       weatherConditionFromApi as WeatherConditionsType
        );
       }
      }
     }
	catch (error) {
	 console.error('Error fetching weather data:', error);
	}
};

useEffect(() => {
 fetchWeather();
}, []);
```

위 useEffect의 의존성 배열 부분에서 아래와 같은 Warning 발생

```
React Hook useEffect has a missing dependency: 'fetchWeather'.
Either include it or remove the dependency array.
```

---

# 2. 해결 방안

## 1) `useEffect` 안으로 함수 이동 (채택✅)

```jsx
useEffect(() => {
  const fetchWeather = async () => {
    try {
      const res = await getWeatherNow();
      if (res.data) {
        const weatherConditionFromApi = res.data.weatherCondition;
        if (
          weatherConditionFromApi &&
          Object.values(WEATHER_CONDITIONS).includes(
            weatherConditionFromApi as WeatherConditionsType
          )
        ) {
          setWeatherCondition(weatherConditionFromApi as WeatherConditionsType);
        }
      }
    } catch (error) {
      console.error("Error fetching weather data:", error);
    }
  };
  fetchWeather();
}, []);

```

## 2) **useCallback으로 안정화**

```tsx
const fetchWeather = useCallback(async () => {
  ...
}, []); // fetchWeather 내부에서 외부값이 변하지 않는다면 빈 배열도 가능

useEffect(() => {
  fetchWeather();
}, [fetchWeather]);
```

## 3) **외부 상수를 인자로 넘겨서 "캡처" 피하기**

```tsx
const fetchWeather = async (conditions: typeof WEATHER_CONDITIONS) => {
  const res = await getWeatherNow();
  ...
  Object.values(conditions).includes(weatherConditionFromApi);
};

useEffect(() => {
  fetchWeather(WEATHER_CONDITIONS);
}, []);

```

→ 함수가 외부 스코프를 안 쓰게 되므로 dependency warning도 안 뜸.

---

# 3. 근데 왜 이런 문제가 발생하나?

## 나는 궁금하다. 저런 경고가 뜨지 않는 경우도 있던데?

```jsx
const fetchSunsetData = async () => {
  try {
    const res = await getWeatherSunset();
    if (res.data) {
      setSunsetData(res.data);
    }
  } catch (error) {
    console.error('Error fetching sunset data:', error);
  }
};

useEffect(() => {
  fetchSunsetData();
}, []);
```

위 코드도 같은 구조인데 왜 저 경우에서는 경고가 뜨지 않는 걸까?

### GPT 왈

React ESLint 규칙(`react-hooks/exhaustive-deps`)은 단순히 useEffect 안에서 사용하는 값이 **"안정적이냐"**를 검사합니다.

- `fetchWeather` → **외부 함수** (컴포넌트 내부에서 정의됨).
- `fetchSunsetData` → 똑같이 외부 함수인데… 이상하게 얘는 경고가 안 뜸.

이 차이는 **함수 내부에서 "외부 스코프 값"을 캡처했는지 여부** 때문이에요.

### 🔍 App.tsx (`fetchWeather`)

```tsx
const fetchWeather = async () => {
  const res = await getWeatherNow();   // ✅ 외부 함수 (안정적)
  setWeatherCondition(...);            // ✅ state setter (안정적)
  Object.values(WEATHER_CONDITIONS)... // ⛔ 외부 상수 캡처
};
```

여기서 문제는

`WEATHER_CONDITIONS` 라는 **외부 변수**를 참조하고 있어서, ESLint 입장에서는

> "fetchWeather가 매 렌더마다 새로 만들어지고, WEATHER_CONDITIONS 같은 외부 값도 잡아먹고 있으니 의존성에 넣어라"
> 

라고 경고를 띄우는 거예요.

### 🔍 다른 컴포넌트 (`fetchSunsetData`)

```tsx
const fetchSunsetData = async () => {
  const res = await getWeatherSunset(); // ✅ 외부 함수
  setSunsetData(res.data);              // ✅ state setter
};

```

이 경우는 외부 상수나 props 같은 걸 캡처하지 않고, 단순히 API → setState만 하는 구조라 ESLint가

> "fetchSunsetData가 사실상 안정적인 함수라 괜찮음"
> 
> 
이라고 판단해서 경고가 안 뜨는 거예요. 

## 🔑 정리

- `App.tsx`에서만 warning이 뜨는 이유는 `fetchWeather`가 **외부 상수(WEATHER_CONDITIONS)** 를 캡처했기 때문.
- 다른 컴포넌트의 함수는 단순히 API + setState만 해서 ESLint가 "안정적"이라 판단한 것.
- 해결책은
    - (권장) `useEffect` 내부에서 함수 정의
    - (대안) `useCallback` + deps 지정
    - (옵션) 외부 상수를 인자로 넘기기

# 2. 또 다른 문제 상황

```tsx
const fetchWeatherRiskData = async () => {
    try {
      const res = await getWeatherRisk();
      if (res.data) setWeatherRiskData(res.data.items ?? []);
    } catch (error) {
      console.error('Error fetching weather risk data:', error);
    }
  };

  useEffect(() => {
    fetchWeatherRiskData();
  }, []);

  // currentTime이 정각이 될 때마다 실행
  useEffect(() => {
    if (currentTime.minute() === 0) {
      fetchWeatherRiskData();
    }
  }, [currentTime, fetchWeatherRiskData]);
```

The 'fetchWeatherRiskData' function makes the dependencies of useEffect Hook (at line 31) change on every render. To fix this, wrap the definition of 'fetchWeatherRiskData' in its own useCallback() Hook. eslint([[react-hooks/exhaustive-deps](https://github.com/facebook/react/issues/14920)](https://github.com/facebook/react/issues/14920))

### 코파일럿 왈

현재 코드에서 useEffect의 deps에 `fetchWeatherRiskData`가 들어가 있어서, React가 `fetchWeatherRiskData` 함수의 참조가 바뀔 때마다 useEffect를 다시 실행합니다.

**왜 이런 문제가 생기나요?**

- 함수형 컴포넌트에서 함수(여기서는 `fetchWeatherRiskData`)를 선언하면, 렌더링마다 새로운 함수가 만들어집니다.
- useEffect의 deps에 함수가 있으면, 함수가 새로 만들어질 때마다 useEffect가 재실행됩니다.

**해결 방법**

- `fetchWeatherRiskData`를 useCallback으로 감싸서, deps가 바뀔 때만 함수가 새로 만들어지도록 합니다.