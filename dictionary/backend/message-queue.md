---
aliases:
  - 메시지 큐
  - Message Queue
tags:
  - backend
---
> 작업 요청을 바로 처리하지 않고 줄 세워 쌓아 두었다가, 처리하는 쪽이 꺼내 가서 처리하게 하는 중간 저장소예요.

## 더 알아보기

주문이 몰려도 주방이 한 번에 다 만들 수 없으니 주문서를 꽂아 두고 차례대로 만드는 것과 같아요. 요청을 받는 서버는 큐에 넣기만 하고 바로 응답할 수 있어서, 쓰기 요청이 몰려도 데이터베이스가 버틸 수 있어요. 실제 처리는 뒤에서 [[asynchronous|비동기]]로 해요.

대표적으로 Kafka, RabbitMQ, AWS SQS가 있어요.

### 주의할 점

요청을 받은 순간에는 아직 저장되지 않았을 수 있어요. 그래서 [[eventual-consistency|최종 일관성]]을 받아들일 수 있는 작업에 맞아요.

## 관련 개념

1. [[asynchronous|비동기]]
2. [[eventual-consistency|최종 일관성]]
3. [[읽기 성능과 쓰기 성능]]

## 자료

1. [개발자 개념 장착 5강 읽기 성능과 쓰기 성능](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%B0%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EA%B0%9C%EB%B0%9C%EC%97%90/dashboard?cid=340490)
