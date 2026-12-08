---
source: [https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS, https://developer.mozilla.org/en-US/docs/Glossary/Preflight_request, https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch]
tags: [javascript, browser, cors, http]
---

## 학습 내용

1. CORS가 필요한 이유
2. 서버와 브라우저가 맡는 역할
3. 단순 요청과 사전 요청의 차이

## CORS란

CORS는 Cross Origin Resource Sharing의 줄임말이에요. 서로 다른 출처 사이에서 자원을 공유하는 방법이라는 뜻이에요.

브라우저는 동일 출처 정책에 따라 한 출처의 자바스크립트가 다른 출처의 응답을 마음대로 읽지 못하게 막아요. CORS는 서버가 허용한 출처에 한해서 이 제한을 풀어 주는 HTTP 헤더 기반 방식이에요.

### 출처를 구분하는 기준

출처는 스킴과 호스트, 포트의 조합이에요. 셋 중 하나라도 다르면 서로 다른 출처예요.

```text
https://www.example.com
https://api.example.com
```

두 주소는 호스트가 다르므로 서로 다른 출처예요. 같은 회사가 운영하는지는 관계없어요.

동일 출처 정책이 없다면 악성 사이트의 자바스크립트가 사용자가 로그인한 다른 서비스의 응답을 읽을 수 있어요. 브라우저는 이를 기본적으로 막고, 공개 API처럼 공유가 필요한 자원만 서버의 CORS 설정을 통해 허용해요.

## 어떤 주체가 무엇을 제어하는가

### 클라이언트

클라이언트는 `fetch`나 `XMLHttpRequest`로 요청할 뿐, 자신에게 CORS 권한을 줄 수는 없어요. `Access-Control-Allow-Origin`은 클라이언트가 요청에 넣는 헤더가 아니라 서버가 응답에 넣는 헤더예요.

### 서버

서버는 요청의 `Origin`을 확인하고 어떤 출처에 응답을 공개할지 정해요. 허용할 출처와 요청 방식, 요청 헤더 등을 CORS 응답 헤더로 알려 줘요.

```http
Access-Control-Allow-Origin: https://www.example.com
```

서버는 허용하지 않는 출처의 응답에서 CORS 허용 헤더를 빼거나 요청 자체를 거절할 수 있어요.

### 브라우저

브라우저는 CORS 규칙을 실제로 적용하는 주체예요.

1. 다른 출처로 보내는 요청에 `Origin` 헤더를 붙여요.
2. 필요한 경우 실제 요청 전에 사전 요청을 보내요.
3. 서버의 CORS 응답 헤더를 확인해요.
4. 조건이 맞으면 응답을 자바스크립트에 전달하고, 맞지 않으면 읽지 못하게 막아요.

정리하면 **허용 범위는 서버가 알리고 실제 제한은 브라우저가 적용해요.**

### 브라우저가 아닌 HTTP 클라이언트

CORS는 브라우저가 적용하는 규칙이에요. `curl`이나 Postman, 다른 서버에는 브라우저의 동일 출처 정책이 없어서 같은 요청이 성공할 수 있어요.

## 단순 요청과 사전 요청

### 단순 요청

일부 `GET`, `HEAD`, `POST` 요청은 허용 여부를 먼저 묻지 않고 서버에 바로 보내요.

브라우저가 요청에 `Origin` 헤더를 붙이면 서버는 실제 요청을 처리하고 CORS 응답 헤더를 보내요. 브라우저는 두 출처를 비교해 자바스크립트에 응답을 전달할지 결정해요.

CORS 오류가 발생해도 실제 요청은 이미 서버에서 처리됐을 수 있어요. 단순 요청은 응답을 받은 뒤 브라우저가 응답 공개 여부를 판단하기 때문이에요.

### 사전 요청

다음과 같은 요청은 브라우저가 실제 요청 전에 `OPTIONS` 요청으로 허용 여부를 확인해요.

1. `PUT`, `PATCH`, `DELETE` 같은 요청 방식 사용
2. `Authorization` 같은 별도 요청 헤더 사용
3. `Content-Type`을 `application/json`으로 지정

```http
OPTIONS /users
Origin: https://www.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: content-type
```

서버는 허용할 조건을 응답 헤더로 알려 줘요.

```http
Access-Control-Allow-Origin: https://www.example.com
Access-Control-Allow-Methods: POST
Access-Control-Allow-Headers: Content-Type
```

브라우저는 조건이 모두 맞으면 실제 요청을 보내요. 하나라도 맞지 않으면 실제 요청을 보내지 않고 CORS 오류를 발생시켜요.

## 자주 하는 오해

### CORS는 서버가 요청을 막는 기능이다?

정확하지 않아요. 서버는 허용 조건을 알려 주고 브라우저가 응답을 자바스크립트에 공개할지 결정해요. 단순 요청은 서버에 전송된 뒤 응답 읽기만 막힐 수도 있어요.

### 프론트엔드에서 CORS를 허용할 수 있다?

할 수 없어요. 프론트엔드는 요청을 만들 뿐이에요. 허용 범위는 서버가 응답 헤더로 알려 줘요.

### CORS는 인증이나 권한 확인을 대신한다?

대신하지 않아요. CORS는 브라우저의 자바스크립트가 응답을 읽을 수 있는지만 제어해요. 서버는 인증과 권한 확인, CSRF 방어를 별도로 적용해야 해요.

## 핵심 정리

1. CORS는 서버가 허용한 출처에 다른 출처의 응답을 공개하는 방식이에요.
2. 서버는 CORS 응답 헤더로 허용 범위를 알리고 브라우저가 제한을 적용해요.
3. 단순 요청은 서버에 먼저 전송될 수 있지만 사전 요청은 허용 여부를 확인한 뒤 실제 요청을 보내요.
4. CORS는 인증과 권한 확인을 대신하지 않아요.

## 관련 개념

1. [[CORS]]
