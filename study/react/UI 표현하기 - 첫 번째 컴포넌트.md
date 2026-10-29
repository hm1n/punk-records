---
source: https://ko.react.dev/learn/your-first-component
tags: [react]
---
## 학습 내용

- 컴<!--c:5zn4e-->포넌트가 무엇인지<!--/c:5zn4e-->
- React 애플리케이션에서 컴포넌트의 역할
- 첫 번째 React 컴포넌트를 작성하는 방법
<!--co:5zn4e by:me at:2026-10-29T07:44:53.123Z status:resolved quote:"포넌트가 무엇인지"
me (2026-10-29T07:44:53.123Z): asdf
me (2026-10-29T07:45:00.025Z): asdf
-->

## 컴포넌트: UI 구성 요소

웹에서는 HTML 태그로 문서 구조를 만들고, CSS로 스타일을, JavaScript로 상호작용을 더해 사이드바, 아바<!--c:wewsr-->타, 모달, 드롭다운 같은 UI를 만든다.<!--/c:wewsr-->
<!--co:wewsr by:me at:2026-10-29T07:47:24.068Z status:resolved quote:"타, 모달, 드롭다운 같은 UI를 만든다."
me (2026-10-29T07:47:24.068Z): asdf
-->

```html
<article>
  <h1>My First Component</h1>
  <ol>
    <li>Components: UI Building Blocks</li>
    <li>Defining a Component</li>
    <li>Using a Component</li>
  </ol>
</article>
```

React는 마크업, CSS, JavaScript를 묶어 재사용 가능한 UI 요소인 **컴포넌트**로 만든다. 위 목차 코드는 `<TableOfContents />` 컴포넌트로 바꿔 어느 페이지에서나 렌더링할 수 있고, 내부적으로는 여전히 `<article>`, `<h1>` 같은 HTML 태그를 사용한다.

## 컴포넌트 정의하기

**React 컴포넌트는 마크업을 뿌릴 수 있는 JavaScript 함수다.**

예전에는 콘텐츠를 마크업한 뒤 JavaScript로 상호작용을 덧붙였지만, 지금은 대부분의 사이트와 앱이 상호작용을 기본으로 기대한다. React는 같은 기술을 쓰면서 상호작용을 우선시한다.

```javascript
export default function Profile() {
  return (
    <img
      src="https://react.dev/images/docs/scientists/MK3eW3Am.jpg"
      alt="Katherine Johnson"
    />
  )
}
```

### 1단계: 컴포넌트 내보내기

`export default`는 React 전용이 아닌 표준 JavaScript 문법이다. 파일의 주요 함수를 표시해 다른 파일에서 가져올 수 있게 한다.

> [!question]- ❓ 모듈 import, export와 번들러
> **1. 자바스크립트 모듈**
>
> - 모듈 = 파일 하나
> - 일반 js: 모든 파일이 공용 공간을 같이 씀 → 이름 충돌 위험
> - 모듈 js: 파일마다 자기만의 공간 → 공유하려면 `export`, `import` 필요
> - 모듈은 자동으로 엄격 모드
>
> **2. 모듈 인식 방법**
>
> - 브라우저: `<script type="module">`
> - Node.js: `.mjs`는 ES 모듈, `.cjs`는 CommonJS, `.js`는 `package.json`의 `"type"`으로 판단
>
> **3. CommonJS와 ES 모듈**
>
> - CommonJS: `require`, `module.exports` / 2009년쯤 Node.js가 만든 방식 / Node.js의 함수
> - ES 모듈: `import`, `export` / 2015년 ES6에서 표준 문법으로 추가
>
> **4. ES와 ECMAScript**
>
> - ES = ECMAScript = 자바스크립트의 표준 규칙서
> - Ecma International이라는 표준 단체가 관리
> - ES2015부터 매년 새 버전, 최신은 ES2026
> - ES6가 큰 변화의 기준점: `let`, `const`, 화살표 함수, `class`, 모듈
>
> **5. 모듈 이전의 웹 개발**
>
> - script 태그를 순서대로 나열
> - 큰 객체 하나에 모으기, 즉시 실행 함수로 공간 흉내
> - CommonJS, RequireJS 같은 모듈 도구 등장
>
> **6. webpack과 Vite**
>
> - 모듈로 인해 웹 페이지의 파일이 여러 개로 쪼개지면서 파일 개수가 많아지고 파일을 모두 내려받는 데 시간이 소요됨 → 여러 파일을 하나로 합쳐서 작고 빠르게 브라우저에 전달하기 위해 번들러 등장
> - webpack: 브라우저가 ES 모듈을 몰랐던 시절, 모든 파일을 미리 하나로 묶어서 보냄
> - 브라우저가 ES 모듈을 이해하게 됨 → 파일을 따로 보내도 `import`로 연결 가능
> - Vite: 개발 중에는 묶지 않고 요청 올 때마다 파일 하나씩 처리해서 보냄
> - 차이의 핵심은 받는 양이 아니라 **미리 다 묶느냐, 요청마다 하나씩 처리하느냐**
> - 브라우저는 묶지 않고 연결만 함
> - 배포할 때는 Vite도 묶음 → 인터넷에서는 요청 수가 많으면 느리기 때문
>
> **7. 브라우저에서의 import**
>
> - `import`는 공유 문법이면서 "이 파일 받아와" 요청 역할도 함
> - 첫 파일부터 `import`를 따라가며 받아옴
> - 동적 import `import()`: 실제로 필요할 때만 불러옴

### 2단계: 함수 정의하기

`function Profile() { }`으로 `Profile`이라는 JavaScript 함수를 정의한다.

> [!warning]
> React 컴포넌트는 일반 JavaScript 함수지만 이름이 반드시 **대문자**로 시작해야 한다. 그렇지 않으면 동작하지 않는다.
>
> > [!question]- ❓ 컴포넌트 이름이 대문자인 이유, 그리고 React가 이를 구분하는 방법
> > **1. 컴포넌트 이름이 대문자인 이유**
> >
> > - 그냥 관례가 아니라 **리액트가 실제로 대소문자로 구분**함
> > - 소문자는 HTML 기본 태그, 대문자는 컴포넌트 함수
> > - `<profile />`처럼 소문자로 쓰면 HTML 태그로 만들려고 해서 작동하지 않음
> >
> > **2. 대소문자 구분 방법**
> >
> > - 브라우저는 JSX를 모름 → 실행 전에 함수 호출로 변환해야 함
> >   - 소문자 `<div />` → `jsx('div')`, **문자열**로 바뀜
> >   - 대문자 `<Profile />` → `jsx(Profile)`, **변수**로 바뀜
> > - 리액트는 문자열이 오면 HTML 태그를 만들고, 함수가 오면 그 함수를 호출함
> >
> > **3. 트랜스파일러와 번들러**
> >
> > - **트랜스파일러**: 코드를 바꾸는 도구 / 예: 바벨
> > - **번들러**: 여러 파일을 묶는 도구 / 예: webpack
> > - JSX 변환은 트랜스파일러의 역할
> > - webpack은 바벨을 불러서 변환을 맡김
> > - Vite는 둘을 합친 **빌드 도구**
> >
> > **4. Vite 이전의 JSX 처리**
> >
> > - Babel과 webpack 조합, Create React App
> > - JSX 없이 `React.createElement`로 직접 작성도 가능, 이게 리액트의 원래 형태
> >
> > **5. 바벨의 역사**
> >
> > - 2013년 리액트 공개, 처음부터 JSX와 자체 변환 도구 JSXTransformer 제공
> > - 2014년 바벨 등장, 원래 이름은 6to5, ES6 변환용으로 만들어짐
> > - 2015년 리액트 팀이 바벨 사용을 안내하며 통일
> >
> > **6. 실행 순서**
> >
> > - 트랜스파일러가 **실행 전에** 변환을 다 끝냄
> > - 리액트는 JSX를 한 번도 보지 못하고 변환된 코드만 실행
> >
> > **7. 리액트가 실행되는 곳**
> >
> > - 변환은 브라우저 **밖**(빌드할 때), 리액트 실행은 브라우저 **안**
> > - 리액트도 자바스크립트 파일이라 내 코드와 함께 브라우저로 다운로드됨
> > - Next.js처럼 서버에서 리액트를 먼저 실행하는 방식도 있음
> >
> > **8. 빌드와 배포**
> >
> > - 개발: `npm run dev`, 내 컴퓨터가 서버가 되어 변환 후 전송
> > - 배포: `npm run build`, 내 컴퓨터나 GitHub Actions에서 변환하고 묶음
> > - 결과는 `dist` 폴더에 저장, JSX 없이 변환된 코드만 들어 있음
> > - AWS는 `dist` 파일을 **보관하고 나눠주기만** 함
> > - 비유: 빌드는 주방, AWS는 완성된 음식을 내주는 홀

### 3단계: 마크업 추가하기

`<img />`는 HTML처럼 보이지만 실제로는 JavaScript다. 이 문법을 **JSX**라고 하며, JavaScript 안에 마크업을 넣을 수 있게 해 준다. 아래처럼 한 줄로 작성할 수 있다.

```javascript
return <img src="https://react.dev/images/docs/scientists/MK3eW3As.jpg" alt="Katherine Johnson" />;
```

마크업이 `return`과 같은 줄에 있지 않으면 괄호로 감싸야 한다.

```javascript
return (
  <div>
    <img src="https://react.dev/images/docs/scientists/MK3eW3As.jpg" alt="Katherine Johnson" />
  </div>
);
```

> [!warning]
> 괄호가 없으면 `return` 다음 줄의 코드는 모두 무시된다.

## 컴포넌트 사용하기

정의한 `Profile`을 다른 컴포넌트 안에 중첩해 사용할 수 있다.

```javascript
function Profile() {
  return (
    <img
      src="https://react.dev/images/docs/scientists/MK3eW3As.jpg"
      alt="Katherine Johnson"
    />
  );
}

export default function Gallery() {
  return (
    <section>
      <h1>Amazing scientists</h1>
      <Profile />
      <Profile />
      <Profile />
    </section>
  );
}
```

### 브라우저에 표시되는 내용

- `<section>`은 소문자라서 React가 **HTML 태그**로 인식한다.
- `<Profile />`은 대문자 P로 시작해서 React가 **컴포넌트**로 인식한다.

```html
<section>
  <h1>Amazing scientists</h1>
  <img src="https://react.dev/images/docs/scientists/MK3eW3As.jpg" alt="Katherine Johnson" />
  <img src="https://react.dev/images/docs/scientists/MK3eW3As.jpg" alt="Katherine Johnson" />
  <img src="https://react.dev/images/docs/scientists/MK3eW3As.jpg" alt="Katherine Johnson" />
</section>
```

### 컴포넌트 중첩 및 구성

컴포넌트는 일반 함수이므로 한 파일에 여러 개를 둘 수 있다. 작거나 서로 밀접한 컴포넌트라면 편리하고, 파일이 복잡해지면 별도 파일로 옮기면 된다.

`Gallery` 안에서 `Profile`이 여러 번 렌더링되므로 `Gallery`는 **부모 컴포넌트**, 각 `Profile`은 **자식 컴포넌트**다. 한 번 정의해 원하는 곳에서 원하는 만큼 쓸 수 있다는 점이 React의 핵심이다.

> [!warning]
> 컴포넌트는 다른 컴포넌트를 렌더링할 수 있지만, **정의를 중첩하면 안 된다.** 매우 느려지고 버그가 생긴다.

```javascript
export default function Gallery() {
  // 🔴 컴포넌트 안에 다른 컴포넌트를 정의하면 안 된다
  function Profile() {
    // ...
  }
  // ...
}
```

```javascript
export default function Gallery() {
  // ...
}

// ✅ 최상위 레벨에서 컴포넌트를 선언한다
function Profile() {
  // ...
}
```

자식 컴포넌트에 부모의 데이터가 필요하면 정의를 중첩하지 말고 **props**로 전달한다.

## 요약

- React로 앱의 재사용 가능한 UI 요소인 컴포넌트를 만들 수 있다.
- React 앱에서 모든 UI는 컴포넌트다.
- React 컴포넌트는 다음 두 가지를 빼면 일반 JavaScript 함수다.
  - 이름이 항상 대문자로 시작한다.
  - JSX 마크업을 반환한다.

## 자세히 살펴보기: 컴포넌트의 모든 것

React 앱은 **root 컴포넌트**에서 시작한다. 보통 새 프로젝트를 만들 때 자동으로 생성되며, CodeSandbox나 Next.js에서는 `pages/index.js`에 정의된다.

대부분의 React 앱은 모든 부분에 컴포넌트를 사용한다. 버튼처럼 재사용하는 작은 요소뿐 아니라 사이드바, 목록, 나아가 페이지 전체 같은 큰 부분도 컴포넌트로 만든다. 한 번만 쓰더라도 UI 코드와 마크업을 정리하는 편리한 방법이다.

React 기반 프레임워크는 여기서 한 단계 더 나아간다. 빈 HTML 파일을 두고 JavaScript로 페이지를 다루는 대신, **React 컴포넌트에서 HTML을 자동으로 생성**한다. 덕분에 JavaScript 코드가 로드되기 전에도 일부 콘텐츠를 보여줄 수 있다.

반면 많은 웹사이트는 React를 약간의 상호작용을 더하는 용도로만 쓴다. 이런 사이트에는 페이지 전체에 root 컴포넌트가 하나가 아니라 **여러 개** 있다. React는 필요한 만큼 많이 또는 적게 사용할 수 있다.
