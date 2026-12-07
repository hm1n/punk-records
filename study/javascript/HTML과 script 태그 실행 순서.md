---
source: [https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script, https://developer.mozilla.org/en-US/docs/Web/API/Document/DOMContentLoaded_event]
tags: [html, javascript, script]
---

## 학습 내용

1. 브라우저가 HTML을 읽고 DOM을 만드는 순서
2. 일반 `script` 태그가 실행되는 시점
3. `async`와 `defer`의 내려받기와 실행 순서
4. `DOMContentLoaded` 이벤트와의 관계
5. 모듈 스크립트의 기본 동작

## HTML을 읽는 순서

브라우저는 HTML을 위에서 아래로 읽으면서 DOM을 만들어요. 이 과정을 HTML 파싱이라고 해요.

HTML을 읽다가 `script` 태그를 만나면 자바스크립트 파일을 내려받고 실행해야 해요. 이때 `async`와 `defer` 속성이 있는지에 따라 HTML 파싱을 멈추는 시점과 스크립트 실행 순서가 달라져요.

여기서는 `type="module"`을 사용하지 않는 외부 일반 스크립트를 먼저 살펴봐요.

## 일반 script 태그

```html
<head>
  <script src="app.js"></script>
</head>
<body>
  <button id="button">버튼</button>
</body>
```

`async`와 `defer`가 없는 일반 `script` 태그를 만나면 다음 순서로 처리해요.

1. HTML 파싱을 멈춰요.
2. `app.js`를 내려받아요.
3. `app.js`를 실행해요.
4. 스크립트 실행이 끝나면 HTML 파싱을 다시 시작해요.

위 예제에서 `app.js`가 실행될 때는 브라우저가 아직 `body`를 읽지 않았어요. 이 시점에는 `button` 요소가 DOM에 없어서 가져올 수 없어요.

인라인 스크립트도 만난 즉시 실행해요. 파일을 내려받는 과정만 없을 뿐, 실행이 끝날 때까지 HTML 파싱은 멈춰요.

```html
<script>
  console.log("바로 실행해요")
</script>
```

그래서 예전에는 스크립트가 DOM을 모두 사용할 수 있도록 `script` 태그를 `body`의 마지막에 두기도 했어요.

```html
<body>
  <button id="button">버튼</button>
  <script src="app.js"></script>
</body>
```

## async 속성

```html
<script async src="analytics.js"></script>
```

`async`를 사용하면 HTML 파싱과 스크립트 내려받기가 함께 진행돼요. 파일을 모두 내려받으면 HTML 파싱을 잠시 멈추고 바로 스크립트를 실행해요. 실행이 끝나면 HTML 파싱을 이어가요.

여러 `async` 스크립트는 문서에 적힌 순서가 아니라 먼저 내려받은 파일부터 실행돼요.

```html
<script async src="first.js"></script>
<script async src="second.js"></script>
```

`second.js`가 먼저 내려받아지면 `second.js`가 먼저 실행될 수 있어요. 다른 스크립트나 아직 만들어지지 않은 DOM에 기대지 않는 독립적인 코드에 알맞아요. 방문 통계 수집 코드가 대표적인 예예요.

`async`는 `DOMContentLoaded` 이벤트가 발생할 때까지 실행을 마친다고 보장하지 않아요. 파일을 내려받는 시점에 따라 이벤트 전이나 후에 실행될 수 있어요.

`src`가 없는 인라인 일반 스크립트에 `async`를 붙이면 아무 효과가 없어요.

## defer 속성

```html
<script defer src="first.js"></script>
<script defer src="second.js"></script>
```

`defer`를 사용해도 HTML 파싱과 스크립트 내려받기가 함께 진행돼요. 다만 파일을 먼저 내려받더라도 HTML 파싱이 끝날 때까지 실행하지 않아요.

HTML 파싱이 끝나면 문서에 적힌 순서대로 실행해요. 위 예제에서는 `first.js`가 먼저 실행되고 `second.js`가 실행돼요. 두 스크립트가 모두 끝난 뒤 `DOMContentLoaded` 이벤트가 발생해요.

`defer`는 DOM 전체가 필요하거나 여러 스크립트 사이의 실행 순서를 지켜야 할 때 알맞아요.

`defer`도 `src`로 불러오는 외부 일반 스크립트에서만 의미가 있어요. 인라인 스크립트에 붙이면 아무 효과가 없어요.

## 세 방식 비교

### 일반 script

1. HTML 파싱을 멈춰요.
2. 파일을 내려받고 실행해요.
3. 실행이 끝나면 HTML 파싱을 이어가요.
4. 여러 스크립트는 문서에 적힌 순서대로 실행돼요.

### async

1. HTML 파싱과 함께 파일을 내려받아요.
2. 내려받기가 끝나는 즉시 HTML 파싱을 멈추고 실행해요.
3. 여러 스크립트의 실행 순서를 보장하지 않아요.
4. 서로 의존하지 않는 독립적인 스크립트에 알맞아요.

### defer

1. HTML 파싱과 함께 파일을 내려받아요.
2. HTML 파싱이 끝난 뒤 실행해요.
3. 여러 스크립트는 문서에 적힌 순서대로 실행돼요.
4. DOM이나 다른 스크립트에 의존하는 코드에 알맞아요.

## 모듈 스크립트

`type="module"`을 사용한 스크립트는 기본적으로 `defer`와 비슷하게 동작해요. HTML 파싱과 함께 파일과 필요한 모듈을 내려받고, HTML 파싱이 끝난 뒤 실행해요.

```html
<script type="module" src="app.js"></script>
```

모듈 스크립트에서는 `defer`를 따로 붙여도 효과가 없어요.

모듈 스크립트에 `async`를 붙이면 파일과 필요한 모듈이 모두 준비된 뒤 바로 실행해요. 이때는 HTML 파싱이 끝날 때까지 기다리지 않아요.

```html
<script type="module" async src="app.js"></script>
```

## 핵심 정리

1. 일반 `script`는 파일을 내려받고 실행하는 동안 HTML 파싱을 멈춰요.
2. `async`와 `defer`는 파일을 내려받는 동안 HTML 파싱을 이어가요.
3. `async`는 파일이 준비되는 즉시 실행하므로 여러 스크립트의 순서를 보장하지 않아요.
4. `defer`는 HTML 파싱이 끝난 뒤 문서에 적힌 순서대로 실행해요.
5. DOM 전체가 필요하거나 실행 순서가 중요하면 `defer`가 알맞아요.
6. 다른 코드와 독립적이고 가능한 한 빨리 실행해야 한다면 `async`가 알맞아요.
