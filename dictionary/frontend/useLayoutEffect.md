---
aliases:
  - Layout Effect Hook
tags:
  - react
  - hook
---
> DOM이 바뀐 뒤 브라우저가 화면을 그리기 전에 코드를 실행하는 React Hook이에요.

## 더 알아보기

`useLayoutEffect`는 화면을 그리기 전에 요소의 크기나 위치를 확인하고 그 결과를 바로 반영할 때 사용해요. 실행하는 동안 브라우저가 화면을 그리지 않기 때문에 사용자는 중간 상태를 보지 않아요.

일반적인 부수 효과는 [[useEffect]]에서 처리하는 편이 좋아요. `useLayoutEffect`는 화면을 그리기 전에 꼭 처리해야 하는 작업에만 사용해요.

### 실행 시점

React가 렌더링 결과를 DOM에 반영하면 `useLayoutEffect`가 실행돼요. 그 안의 코드와 상태 변경이 모두 끝난 뒤 브라우저가 화면을 그려요.

실행 순서는 다음과 같아요.

1. React가 컴포넌트를 렌더링해요.
2. React가 변경된 내용을 DOM에 반영해요.
3. `useLayoutEffect`가 실행돼요.
4. 필요한 상태 변경이 있으면 다시 렌더링해요.
5. 브라우저가 화면을 그려요.
6. 일반적인 `useEffect`가 실행돼요.

Effect는 클라이언트에서만 실행돼요. 서버에는 화면의 크기와 위치 정보가 없으므로 서버 렌더링 중에는 `useLayoutEffect`가 실행되지 않아요.

### 사용하는 경우

툴팁처럼 실제 요소의 크기를 알아야 최종 위치를 정할 수 있는 화면에 사용할 수 있어요. 먼저 요소를 DOM에 반영하고 높이를 측정한 다음, 브라우저가 화면을 그리기 전에 위치를 다시 계산해요.

같은 작업을 `useEffect`에서 처리하면 위치가 정해지지 않은 중간 상태가 먼저 보인 뒤 요소가 이동할 수 있어요. `useLayoutEffect`는 화면을 그리기 전에 위치 계산과 다시 렌더링을 마쳐 사용자가 최종 상태만 보게 해요.

```tsx
import { useLayoutEffect, useRef, useState } from 'react';

function Tooltip() {
  const ref = useRef<HTMLDivElement>(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    const nextHeight = ref.current?.getBoundingClientRect().height ?? 0;
    setHeight(nextHeight);
  }, []);

  return <div ref={ref}>툴팁 높이는 {height}px이에요.</div>;
}
```

### 의존성 배열과 클린업 함수

의존성 배열과 클린업 함수의 동작은 `useEffect`와 같아요. 의존성 배열을 생략하면 렌더링 결과가 반영될 때마다 실행돼요. 빈 배열을 전달하면 컴포넌트가 처음 화면에 나타날 때 실행돼요. 값이 든 배열을 전달하면 해당 값이 바뀔 때 다시 실행돼요.

클린업 함수는 의존성이 바뀌어 Effect가 다시 실행되기 전과 컴포넌트가 화면에서 사라질 때 실행돼요.

### useEffect와 차이

| 구분 | useEffect | useLayoutEffect |
| --- | --- | --- |
| 실행 시점 | 보통 브라우저가 화면을 그린 뒤 실행해요 | 브라우저가 화면을 그리기 전에 실행해요 |
| 화면 그리기 | 막지 않아요 | 실행이 끝날 때까지 막아요 |
| 주된 용도 | 네트워크 연결, 이벤트 구독, 타이머를 처리해요 | 화면 크기와 위치를 측정하고 즉시 반영해요 |
| 사용 기준 | 일반적인 부수 효과에 사용해요 | 화면이 깜빡이는 문제를 막아야 할 때만 사용해요 |

`useLayoutEffect`에서 시간이 오래 걸리는 작업을 실행하면 사용자가 화면을 늦게 보게 돼요. 먼저 `useEffect`로 해결할 수 있는지 확인하는 편이 좋아요.

### 면접 답변

> `useLayoutEffect`는 DOM이 변경된 뒤 브라우저가 화면을 그리기 전에 실행되는 Hook이에요. 요소의 크기나 위치를 측정하고 그 결과를 화면에 바로 반영해야 할 때 사용해요. 실행이 끝날 때까지 화면 그리기를 막으므로 일반적인 부수 효과에는 `useEffect`를 사용하고 꼭 필요한 경우에만 `useLayoutEffect`를 사용해요.

## 관련 개념

- [[useEffect]]
- [[부수 효과]]
- [[브라우저 렌더링]]
- [[DOM]]

## 자료

- [useLayoutEffect 공식 문서](https://react.dev/reference/react/useLayoutEffect)
- [useEffect 공식 문서](https://react.dev/reference/react/useEffect)
- [FE 기술 면접 대비](https://app.notion.com/p/416e7e8fdd128022b3f3de36058238ca)
