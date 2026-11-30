---
aliases:
  - Effect Hook
tags:
  - react
  - hook
---
> React 컴포넌트를 브라우저 API나 네트워크 같은 외부 시스템과 동기화할 때 사용하는 Hook이에요.

## 더 알아보기

렌더링 코드는 화면에 보여 줄 결과를 계산해요. 하지만 네트워크 연결, 이벤트 구독, 타이머처럼 컴포넌트 바깥의 시스템을 다루는 작업도 필요해요. 이런 부수 효과는 `useEffect`에서 처리해요.

외부 시스템과 동기화할 일이 없다면 `useEffect`가 필요하지 않을 수 있어요. 렌더링 중에 값을 계산하거나 사용자 이벤트를 처리하는 일은 렌더링 코드와 이벤트 처리 함수에 두는 편이 좋아요.

### 실행 시점

React는 렌더링 결과를 DOM에 반영한 뒤 Effect를 실행해요. 사용자 행동으로 시작하지 않은 Effect는 보통 브라우저가 화면을 그린 뒤 실행돼요. Effect는 클라이언트에서만 실행되며 서버 렌더링 중에는 실행되지 않아요.

💡 실행 시점이 달라지는 기준은 [useEffect 공식 문서의 주의 사항](https://react.dev/reference/react/useEffect#caveats)에서 더 알아볼 수 있어요.

### 의존성 배열

React는 의존성 배열의 값을 이전 값과 `Object.is`로 비교해요.

| 작성 방식 | 실행 시점 |
| --- | --- |
| 의존성 배열을 생략 | 렌더링 결과가 반영될 때마다 실행해요 |
| 빈 배열을 전달 | 컴포넌트가 처음 화면에 나타난 뒤 한 번 실행해요 |
| 값이 든 배열을 전달 | 처음 화면에 나타난 뒤 실행하고 해당 값이 바뀔 때 다시 실행해요 |

Effect 안에서 사용하는 props, state, 컴포넌트 내부의 변수와 함수는 의존성 배열에 넣어야 해요. 객체나 함수를 렌더링할 때마다 새로 만들면 참조가 달라져 Effect가 불필요하게 다시 실행될 수 있어요.

```tsx
import { useEffect } from 'react';

function ChatRoom({ roomId }: { roomId: string }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();

    return () => {
      connection.disconnect();
    };
  }, [roomId]);

  return <p>{roomId} 채팅방</p>;
}
```

### 클린업 함수

Effect에서 반환하는 함수가 클린업 함수예요. 이벤트 구독 해제, 타이머 해제, 네트워크 연결 종료처럼 Effect가 만든 작업을 되돌려요.

의존성이 바뀌면 이전 Effect의 클린업 함수를 먼저 실행한 뒤 새 Effect를 실행해요. 컴포넌트가 화면에서 사라질 때도 마지막 클린업 함수를 실행해요.

개발 환경의 Strict Mode에서는 클린업 로직이 올바른지 확인하려고 첫 실행 전에 설정과 클린업을 한 번 더 수행해요. 이 추가 실행은 운영 환경에서는 일어나지 않아요.

### useLayoutEffect와 차이

[[useLayoutEffect]]는 DOM이 바뀐 뒤 브라우저가 화면을 그리기 전에 실행돼요. 요소의 크기와 위치를 측정한 결과를 화면에 바로 반영해야 할 때 사용해요.

`useLayoutEffect`가 실행되는 동안에는 브라우저가 화면을 그리지 못해요. 화면을 그리기 전에 꼭 처리해야 하는 작업이 아니라면 `useEffect`를 사용하는 편이 좋아요.

### 면접 답변

> `useEffect`는 렌더링 결과가 DOM에 반영된 뒤 부수 효과를 처리하는 Hook이에요. 의존성 배열의 값이 바뀌면 다시 실행되며, 배열을 생략하면 매번 실행되고 빈 배열을 전달하면 처음 화면에 나타난 뒤 한 번 실행돼요. 클린업 함수는 다음 Effect가 실행되기 전과 컴포넌트가 화면에서 사라질 때 호출되어 구독과 타이머 같은 작업을 정리해요.

## 관련 개념

- [[부수 효과]]
- [[useLayoutEffect]]
- [[Strict Mode]]
- [[Object.is]]

## 자료

- [useEffect 공식 문서](https://react.dev/reference/react/useEffect)
- [Effect로 동기화하기](https://react.dev/learn/synchronizing-with-effects)
- [useLayoutEffect 공식 문서](https://react.dev/reference/react/useLayoutEffect)
- [FE 기술 면접 대비](https://app.notion.com/p/416e7e8fdd128022b3f3de36058238ca)
