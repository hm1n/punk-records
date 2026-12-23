---
aliases:
  - 복제
  - Replication
  - 레플리케이션
tags:
  - backend
  - database
---
> 같은 데이터를 여러 데이터베이스 서버에 복사해 두는 방법이에요.

## 더 알아보기

보통 쓰기는 원본 서버 한 대가 받고, 바뀐 내용을 복제 서버 여러 대로 전달해요. 읽기 요청은 복제 서버들이 나눠 받아서 읽기 성능이 좋아져요. 서버 한 대가 고장 나도 다른 서버가 데이터를 갖고 있어서 안전해요.

```mermaid
flowchart LR
    write["쓰기 요청"] --> primary[("원본 서버")]
    primary -->|"복제"| r1[("복제 서버 1")]
    primary -->|"복제"| r2[("복제 서버 2")]
    read["읽기 요청"] --> r1
    read --> r2
```

### 주의할 점

원본에서 복제 서버로 데이터가 전달되는 데 시간이 걸려요. 이걸 Replication Lag, 즉 복제 지연이라고 해요. 방금 쓴 데이터를 복제 서버에서 읽으면 아직 반영되지 않았을 수 있어요.

## 관련 개념

1. [[eventual-consistency|최종 일관성]]
2. [[sharding|샤딩]]
3. [[읽기 성능과 쓰기 성능]]

## 자료

1. [개발자 개념 장착 5강 읽기 성능과 쓰기 성능](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%B0%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EA%B0%9C%EB%B0%9C%EC%97%90/dashboard?cid=340490)
