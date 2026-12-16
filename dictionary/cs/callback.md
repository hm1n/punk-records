---
aliases:
  - 콜백
  - Callback
tags:
  - cs
  - javascript
---
> 다른 함수에 넘겨 두었다가, 어떤 작업이 끝났을 때 대신 불러 달라고 맡기는 함수예요.

## 더 알아보기

카페의 진동벨과 같아요. 주문할 때 벨을 받아 두면, 커피가 나왔을 때 벨이 울려서 알려 줘요. 비동기 작업이 끝났을 때 결과를 처리하는 대표적인 방법이에요.

```js
setTimeout(() => {
  console.log('1초 뒤에 실행돼요');
}, 1000);
```

### 주의할 점

콜백 안에 콜백이 계속 들어가면 코드가 오른쪽으로 깊어지고 흐름을 따라가기 어려워져요. 이걸 콜백 지옥이라고 불러요. 그래서 Promise와 async/await가 나왔어요.

## 관련 개념

1. [[asynchronous|비동기]]
2. [[event-loop|이벤트 루프]]
3. [[동기와 비동기]]

## 자료

1. [개발자 개념 장착 3강 동기와 비동기](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%B0%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EA%B0%9C%EB%B0%9C%EC%97%90/dashboard?cid=340490)
