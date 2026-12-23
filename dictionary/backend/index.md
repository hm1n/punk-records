---
aliases:
  - 인덱스
  - Index
  - 인덱싱
tags:
  - backend
  - database
---
> 데이터베이스에서 원하는 데이터를 빠르게 찾을 수 있게 만든 색인이에요.

## 더 알아보기

책 뒤쪽의 색인과 같아요. 색인이 없으면 처음부터 끝까지 다 넘겨 봐야 하지만, 색인이 있으면 바로 해당 쪽으로 갈 수 있어요. 인덱스가 없으면 데이터베이스도 테이블 전체를 훑어야 해요.

```sql
CREATE INDEX idx_users_email ON users (email);

-- 이제 email로 찾을 때 테이블 전체를 훑지 않아요
SELECT * FROM users WHERE email = 'a@b.com';
```

### 트레이드오프

인덱스는 읽기를 빠르게 하지만 쓰기는 느리게 만들어요. 데이터를 넣거나 바꿀 때마다 인덱스도 함께 갱신하고 정렬해야 하기 때문이에요. 그래서 필요 없는 인덱스는 줄이는 게 좋아요.

## 관련 개념

1. [[partitioning|파티셔닝]]
2. [[읽기 성능과 쓰기 성능]]

## 자료

1. [개발자 개념 장착 5강 읽기 성능과 쓰기 성능](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%B0%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EA%B0%9C%EB%B0%9C%EC%97%90/dashboard?cid=340490)
