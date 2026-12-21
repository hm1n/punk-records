---
source: https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%B0%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EA%B0%9C%EB%B0%9C%EC%97%90/dashboard?cid=340490
tags: [cs, os, deadlock, livelock, transaction]
---
## 학습 내용

1. 멀티 스레드 환경에서 생기는 두 가지 문제, Deadlock과 Livelock
2. 상태와 자원 관점에서 본 두 문제의 차이
3. 트랜잭션 코드로 보는 발생 상황
4. 해결 방법과 면접에서 쓸 수 있는 모범 답안

## 이렇게 답하면 탈락이에요

> Deadlock은... 프로그램이 죽는 거고요... Livelock은... 살아는 있는데 락이 걸린 거...?

틀린 말은 아니지만 기술 면접에서는 **상태와 자원의 관점**으로 설명해야 해요.

## 비유로 이해하기

| 구분 | 비유 | 의미 |
| --- | --- | --- |
| Deadlock | 골목길 정면 충돌 | 서로 마주 보고 멈춘 채 아무도 움직이지 않아요. 누군가 양보하지 않으면 시간이 아무리 지나도 이 상태를 벗어날 수 없어요. |
| Livelock | 복도에서 추는 춤 | 서로 비켜 주려다 같은 방향으로 움직여서 계속 부딪혀요. 계속 움직이지만 전혀 앞으로 나아가지 못해요. |

## 기술적 차이

| 구분 | Deadlock | Livelock |
| --- | --- | --- |
| 스레드 상태 | Blocked, Waiting | Running |
| CPU 사용률 | 거의 없어요 | 높아요 |
| 무슨 일이 일어나나요 | 자원을 얻지 못해 대기 상태에서 영원히 깨어나지 못해요. | 실패한 작업을 계속 재시도하거나 상태를 바꾸느라 바쁘지만 진전이 없어요. |

## 트랜잭션 코드로 보기

계좌 이체를 예로 들어요. 트랜잭션 A는 1번 계좌에서 2번 계좌로, 트랜잭션 B는 2번 계좌에서 1번 계좌로 돈을 보내요.

### Deadlock: 서로의 락을 끝없이 기다려요

```sql
-- 트랜잭션 A: 1번 → 2번 이체
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1; -- 1번 행 락 획득
UPDATE accounts SET balance = balance + 100 WHERE id = 2; -- 2번 행은 B가 잡고 있어서 대기
COMMIT;

-- 트랜잭션 B: 2번 → 1번 이체
BEGIN;
UPDATE accounts SET balance = balance - 50 WHERE id = 2;  -- 2번 행 락 획득
UPDATE accounts SET balance = balance + 50 WHERE id = 1;  -- 1번 행은 A가 잡고 있어서 대기
COMMIT;
```

두 트랜잭션이 거의 동시에 첫 번째 UPDATE를 실행하면 이렇게 돼요.

```mermaid
flowchart LR
    A["트랜잭션 A"] -->|"1번 행 잡고 있음"| R1[("1번 계좌")]
    B["트랜잭션 B"] -->|"2번 행 잡고 있음"| R2[("2번 계좌")]
    A -.->|"2번 행 기다림"| R2
    B -.->|"1번 행 기다림"| R1
```

A는 B가 2번을 놓기를, B는 A가 1번을 놓기를 기다려요. 둘 다 대기 상태라서 CPU는 거의 쓰지 않지만 영원히 끝나지 않아요. 그래서 요즘 DBMS는 Deadlock을 감지하면 둘 중 하나를 강제로 롤백해요.

### Livelock: 놓았다가 다시 잡기를 무한 반복해요

Deadlock을 피하려고 "락이 이미 걸려 있으면 기다리지 말고, 잡고 있던 락도 놓고 다시 시도하자"라고 짰다고 해 볼게요.

```ts
async function transfer(from: number, to: number, amount: number) {
  while (true) {
    await db.query('BEGIN');
    await db.query('SELECT * FROM accounts WHERE id = $1 FOR UPDATE', [from]);

    try {
      // NOWAIT: 이미 잠겨 있으면 기다리지 않고 바로 에러를 던져요
      await db.query('SELECT * FROM accounts WHERE id = $1 FOR UPDATE NOWAIT', [to]);
    } catch {
      await db.query('ROLLBACK'); // 잡고 있던 락까지 모두 놓아요
      continue;                   // 곧바로 다시 시도해요
    }

    await db.query('UPDATE accounts SET balance = balance - $1 WHERE id = $2', [amount, from]);
    await db.query('UPDATE accounts SET balance = balance + $1 WHERE id = $2', [amount, to]);
    await db.query('COMMIT');
    return;
  }
}

// 트랜잭션 A
transfer(1, 2, 100);
// 트랜잭션 B
transfer(2, 1, 50);
```

1. A는 1번을, B는 2번을 먼저 잠가요.
2. A가 2번을 잠그려는데 이미 잠겨 있어서 바로 롤백하고 1번을 놓아요.
3. B도 1번을 잠그려는데 이미 잠겨 있어서 바로 롤백하고 2번을 놓아요.
4. 둘이 동시에 다시 시작해서 1번으로 돌아가요.

락을 잡고 놓는 타이밍이 완벽하게 겹쳐서, 둘 다 놓았다가 둘 다 다시 잡는 일을 끝없이 반복해요. 쉬지 않고 실행 중이라 CPU는 많이 쓰지만 이체는 하나도 끝나지 않아요.

## 해결 방법

### Deadlock

1. **자원 순서 정하기**: 모든 트랜잭션이 정해진 순서대로만 락을 잡게 해요. 서로 반대 순서로 잡는 일이 없어지니 Deadlock이 생기지 않아요.
2. **감지 후 강제 종료**: Deadlock을 감지하면 하나를 강제로 끝내거나 롤백해요.
3. **타임아웃**: 일정 시간이 지나도 락을 못 얻으면 포기해요.

```ts
// 이체 방향과 상관없이 항상 id가 작은 계좌부터 잠가요
const [first, second] = [from, to].sort((a, b) => a - b);
await db.query('SELECT * FROM accounts WHERE id = $1 FOR UPDATE', [first]);
await db.query('SELECT * FROM accounts WHERE id = $1 FOR UPDATE', [second]);
```

### Livelock

1. **[[random-backoff|랜덤 백오프]]**: 실패하면 바로 재시도하지 않고 임의의 시간만큼 기다렸다가 재시도해요. 기다리는 시간이 서로 달라지니 타이밍이 계속 겹치지 않아요. 이더넷 통신도 충돌이 나면 랜덤 백오프를 써요.
2. **재시도 횟수 제한**: 정해진 횟수만큼 실패하면 포기해요.

```ts
const MAX_RETRY = 5;

for (let retry = 0; retry < MAX_RETRY; retry++) {
  if (await tryTransfer(from, to, amount)) return;
  // 기다리는 시간을 매번 무작위로 정해서 상대와 타이밍이 겹치지 않게 해요
  await sleep(Math.random() * 100 * 2 ** retry);
}
throw new Error('이체에 실패했어요');
```

분산 환경에서는 네트워크 너머의 서버끼리 락을 잡는 순서를 맞출 수 없어요. 그래서 강의에서는 이런 경우 랜덤 백오프가 사실상 유일한 해결책이라고 했어요.

## 모범 답안

> Deadlock은 프로세스들이 자원을 점유한 채 서로가 가진 자원을 기다리며 대기 상태로 멈춰 있는 거예요. Livelock은 프로세스들이 서로 양보하거나 상태를 바꾸느라 계속 실행 중이지만 작업은 전혀 진행되지 않는 상태예요. Deadlock은 대기 상태라 CPU를 거의 쓰지 않지만, Livelock은 무한 재시도 때문에 CPU를 많이 쓸 수 있어요.

## 더 알아보기

1. Deadlock이 생기는 4가지 조건은 뭘까요?
2. 식사하는 철학자 문제란 뭘까요?
3. 실제 시스템에서 Livelock은 언제 생길까요?

## 관련 개념

1. [[deadlock|Deadlock]]
2. [[livelock|Livelock]]
3. [[random-backoff|랜덤 백오프]]
4. [[thread|스레드]]
