---
aliases:
  - 타임 슬라이싱
  - Time Slicing
tags:
  - cs
  - os
---
> CPU 시간을 아주 짧은 조각으로 나눠 여러 작업에 번갈아 나눠 주는 방식이에요.

## 더 알아보기

운영체제는 작업마다 아주 짧은 실행 시간을 정해 두고, 그 시간이 지나면 다음 작업으로 CPU를 넘겨요. 이 조각이 사람이 느끼지 못할 만큼 짧아서, 코어가 하나여도 여러 프로그램이 동시에 도는 것처럼 보여요.

싱글 코어에서 [[concurrency|동시성]]을 만드는 핵심 방법이에요. 작업을 넘길 때마다 [[context-switching|컨텍스트 스위칭]]이 일어나기 때문에, 조각을 너무 잘게 나누면 전환 비용 때문에 오히려 느려질 수 있어요.

## 관련 개념

1. [[concurrency|동시성]]
2. [[context-switching|컨텍스트 스위칭]]
3. [[동시성과 병렬성]]

## 자료

1. [개발자 개념 장착 2강 동시성과 병렬성](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%B0%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EA%B0%9C%EB%B0%9C%EC%97%90/dashboard?cid=340490)
