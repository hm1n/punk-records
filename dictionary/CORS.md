---
aliases:
  - Cross Origin Resource Sharing
  - 교차 출처 자원 공유
tags:
  - browser
  - cors
  - http
---

> 브라우저의 동일 출처 정책이 제한하는 다른 출처의 응답 읽기를 서버가 허용한 범위에서 풀어 주는 HTTP 헤더 기반 방식이에요.

## 더 알아보기

브라우저는 기본적으로 한 출처의 자바스크립트가 다른 출처의 응답을 읽지 못하게 막아요. CORS는 모든 제한을 없애는 기능이 아니에요. 서버가 허용한 출처에만 응답을 공개할 수 있도록 동일 출처 정책을 선택적으로 완화해요.

### 출처

출처는 스킴과 호스트, 포트의 조합이에요. 셋 중 하나라도 다르면 서로 다른 출처로 판단해요.

```text
https://www.example.com
https://api.example.com
```

두 주소는 호스트가 다르므로 서로 다른 출처예요. 같은 회사가 운영하는지와는 관계없어요.

### 제어하는 주체

서버는 요청의 `Origin`을 확인하고 허용할 출처와 요청 방식, 요청 헤더를 CORS 응답 헤더로 알려 줘요.

```http
Access-Control-Allow-Origin: https://www.example.com
```

브라우저는 서버의 응답 헤더를 확인해 응답을 자바스크립트에 전달할지 결정해요. 조건이 맞지 않으면 자바스크립트가 응답을 읽지 못하게 막아요.

정리하면 **허용 범위는 서버가 알리고 실제 제한은 브라우저가 적용해요.** 프론트엔드 코드가 `Access-Control-Allow-Origin`을 요청에 직접 넣어도 CORS 권한이 생기지 않아요.

### 단순 요청과 사전 요청

일부 `GET`, `HEAD`, `POST` 요청은 서버에 바로 전송돼요. 서버가 응답한 뒤 브라우저가 CORS 헤더를 확인하므로 CORS 오류가 발생해도 서버는 이미 요청을 처리했을 수 있어요.

`PUT`, `PATCH`, `DELETE`를 사용하거나 `Authorization`처럼 단순 요청에서 허용하지 않는 요청 헤더를 보내는 경우에는 브라우저가 먼저 `OPTIONS` 방식의 사전 요청을 보내요. 서버가 요청 방식과 헤더를 허용한 경우에만 실제 요청을 보내요.

```http
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Authorization, Content-Type
```

### 브라우저 밖에서는

CORS는 브라우저가 적용하는 보안 규칙이에요. `curl`이나 Postman, 다른 서버에는 브라우저의 동일 출처 정책이 없어요. 브라우저에서 실패한 요청이 Postman에서는 성공할 수 있는 이유예요.

### 주의할 점

CORS는 인증이나 권한 확인을 대신하지 않아요. 브라우저의 자바스크립트가 응답을 읽을 수 있는지만 제어해요. 서버는 보호해야 하는 요청에 인증과 권한 확인, CSRF 방어를 별도로 적용해야 해요.

`mode`를 `no-cors`로 설정하는 것도 일반적인 해결책이 아니에요. 이 방식으로 받은 응답은 자바스크립트에서 내용을 읽을 수 없어요.

자세한 요청 흐름과 예시는 [[CORS는 누가 어떻게 제어하는가]]에 정리했어요.

### 면접 답변

> CORS는 서버가 허용한 다른 출처에서 브라우저의 자바스크립트가 응답을 읽을 수 있도록 동일 출처 정책을 완화하는 방식이에요. 서버는 CORS 응답 헤더로 허용 범위를 알리고 브라우저가 이를 확인해 응답 공개 여부를 결정해요. 필요한 경우 브라우저는 실제 요청 전에 사전 요청을 보내 허용 여부를 확인해요.

## 관련 개념

1. [[동일 출처 정책]]
2. [[출처]]
3. [[사전 요청]]
4. [[CORS는 누가 어떻게 제어하는가]]

## 자료

1. [MDN CORS 문서](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
2. [MDN 사전 요청 문서](https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request)
