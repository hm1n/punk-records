---
aliases:
  - 랜덤 백오프
  - Random Backoff
tags:
  - cs
  - network
---
> 작업이 충돌해서 실패했을 때 바로 재시도하지 않고, 무작위로 정한 시간만큼 기다렸다가 재시도하는 방법이에요.

## 더 알아보기

여러 작업이 같은 타이밍에 실패하고 같은 타이밍에 재시도하면 또 부딪혀요. 기다리는 시간을 무작위로 정하면 서로 재시도하는 순간이 달라져서 충돌을 피할 수 있어요.

[[livelock|Livelock]]을 해결하는 대표적인 방법이에요. 네트워크 너머의 서버끼리는 순서를 맞추기 어려워서 분산 환경에서 특히 많이 써요. 이더넷 통신도 충돌이 나면 이 방법을 써요.

### 지수 백오프와 함께 쓰기

실패할 때마다 기다리는 시간의 최댓값을 두 배씩 늘리는 방법을 지수 백오프라고 해요. 여기에 무작위 시간을 섞으면 충돌이 계속될수록 더 넉넉하게 흩어져요.

```ts
for (let retry = 0; retry < MAX_RETRY; retry++) {
  if (await tryTask()) return;
  await sleep(Math.random() * 100 * 2 ** retry);
}
```

## 관련 개념

1. [[livelock|Livelock]]
2. [[deadlock|Deadlock]]
3. [[Deadlock과 Livelock]]

## 자료

1. [개발자 개념 장착 4강 Deadlock과 Livelock](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%B0%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EA%B0%9C%EB%B0%9C%EC%97%90/dashboard?cid=340490)
