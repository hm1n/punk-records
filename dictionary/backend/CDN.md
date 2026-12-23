---
aliases:
  - CDN
  - Content Delivery Network
  - 콘텐츠 전송 네트워크
tags:
  - backend
  - network
  - performance
---
> 사용자와 가까운 곳에 캐시 서버를 여러 개 두고, 콘텐츠를 가까운 서버에서 빠르게 전달하는 네트워크예요.

## 더 알아보기

서울 사용자가 미국에 있는 서버에서 이미지를 받으면 거리가 멀어서 느려요. CDN은 서울 근처의 캐시 서버에 이미지를 미리 저장해 두고 거기서 바로 보내 줘요. 원래 서버까지 가는 요청도 줄어서 서버 부담도 덜어져요.

### 무엇을 캐싱하나요

- 이미지, JS, CSS 같은 정적 리소스
- 영상 같은 미디어
- 요즘은 동적 API 응답도 캐싱하는 경우가 많아요.

### 대표 서비스

AWS CloudFront, Cloudflare, Akamai 등이 있어요. CloudFront는 AWS가 제공하는 CDN 서비스예요.

## 관련 개념

1. [[읽기 성능과 쓰기 성능]]

## 자료

1. [개발자 개념 장착 5강 읽기 성능과 쓰기 성능](https://www.inflearn.com/course/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EA%B0%9C%EB%85%90-%EC%9E%A5%EC%B0%A9-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EA%B0%9C%EB%B0%9C%EC%97%90/dashboard?cid=340490)
