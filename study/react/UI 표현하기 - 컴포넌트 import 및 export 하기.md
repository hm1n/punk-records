---
source: https://ko.react.dev/learn/importing-and-exporting-components
tags: [react]
---
## 학습 내용

- Root 컴포넌트란
- 컴포넌트를 import, export 하는 방법
- default와 named import, export를 언제 쓸지
- 한 파일에서 여러 컴포넌트를 import, export 하는 방법
- 여러 컴포넌트를 여러 파일로 분리하는 방법

컴포넌트의 가장 큰 장점은 **재사용성**이다. 컴포넌트를 조합해 또 다른 컴포넌트를 만들 수 있고, 중첩이 많아지면 다른 파일로 분리해야 하는 시점이 온다. 분리해 두면 파일을 찾기 쉽고 재사용하기도 편하다.

## Root 컴포넌트란

첫 번째 컴포넌트에서 만든 `Profile`과 `Gallery`는 모두 `App.js`라는 **root 컴포넌트 파일**에 있다.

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

설정에 따라 root 컴포넌트는 다른 파일에 있을 수도 있다. Next.js처럼 파일 기반으로 라우팅하는 프레임워크에서는 **페이지마다 root 컴포넌트가 다를 수 있다.**

## 컴포넌트를 import, export 하는 방법

랜딩 화면이 바뀌거나 프로필 사진을 다른 곳에서도 써야 한다면, `Gallery`와 `Profile`을 root 파일이 아닌 다른 파일로 옮기는 게 좋다. 그러면 재사용성이 높아지고 컴포넌트를 **모듈**로 쓸 수 있다.

컴포넌트를 다른 파일로 옮기는 3단계

1. 컴포넌트를 넣을 JS 파일을 만든다.
2. 새 파일에서 함수 컴포넌트를 **export** 한다. default 또는 named 방식을 쓴다.
3. 컴포넌트를 사용할 파일에서 **import** 한다. export한 방식에 맞춰 default 또는 named로 가져온다.

```javascript
// Gallery.js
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

```javascript
// App.js
import Gallery from './Gallery.js';

export default function App() {
  return (
    <Gallery />
  );
}
```

- `Gallery.js`
  - `Profile`을 정의하지만 이 파일 안에서만 쓰므로 export 하지 않는다.
  - `Gallery`를 **default export** 한다.
- `App.js`
  - `Gallery.js`에서 `Gallery`를 **default import** 한다.
  - root 컴포넌트인 `App`을 **default export** 한다.

> [!tip]
> `import Gallery from './Gallery';`처럼 `.js` 확장자를 빼고 쓰기도 한다. React에서는 `'./Gallery.js'`와 `'./Gallery'` 모두 쓸 수 있지만, 확장자를 붙이는 쪽이 **native ES 모듈** 방식에 더 가깝다.

### 자세히 살펴보기: Default와 Named Exports

JavaScript에서 값을 export 하는 방법은 **default**와 **named** 두 가지다. 한 파일에서 둘 중 하나만 써도 되고 둘 다 써도 된다. 단, **default export는 한 파일에 하나만**, **named export는 여러 개** 둘 수 있다.

export한 방식에 따라 import 방식이 정해진다. default로 export한 값을 named import로 가져오면 에러가 난다.

| 방식 | Export 구문 | Import 구문 |
| --- | --- | --- |
| Default | `export default function Button() {}` | `import Button from './button.js';` |
| Named | `export function Button() {}` | `import { Button } from './button.js';` |

- **Default import**는 `import` 뒤에 원하는 이름을 붙일 수 있다. `import Banana from './button.js'`라고 써도 같은 default export 값을 가져온다.
- **Named import**는 양쪽 파일에서 이름이 같아야 한다. 그래서 named import라고 부른다.

보통 한 파일에서 컴포넌트를 **하나만** export 할 때는 default, **여러 개**를 export 할 때는 named 방식을 쓴다. 어떤 방식이든 컴포넌트와 파일 이름은 의미 있게 짓는 게 중요하다. `export default () => {}`처럼 이름 없는 컴포넌트는 디버깅이 어려워서 권장하지 않는다.

## 한 파일에서 여러 컴포넌트를 import, export 하는 방법

갤러리 전체가 아니라 `Profile` 하나만 쓰고 싶다면 `Profile`도 export 해야 한다. 그런데 `Gallery.js`에는 이미 default export가 있어서 **default export를 두 개 둘 수 없다.** 이럴 때는 새 파일을 만들어 default export를 하거나, `Profile`을 **named export** 하면 된다.

1. `Gallery.js`에서 `Profile`을 named export 한다. `default` 키워드를 쓰지 않는다.

```javascript
export function Profile() {
  // ...
}
```

2. `App.js`에서 `Profile`을 named import 한다. 중괄호를 쓴다.

```javascript
import { Profile } from './Gallery.js';
```

3. `App`에서 `<Profile />`을 렌더링한다.

```javascript
export default function App() {
  return <Profile />;
}
```

```javascript
// Gallery.js
export function Profile() {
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

```javascript
// App.js
import Gallery from './Gallery.js';
import { Profile } from './Gallery.js';

export default function App() {
  return (
    <Profile />
  );
}
```

- `Gallery.js`
  - `Profile`을 **named export** 한다.
  - `Gallery`를 **default export** 한다.
- `App.js`
  - `Gallery.js`에서 `Profile`을 **named import** 한다.
  - `Gallery.js`에서 `Gallery`를 **default import** 한다.
  - `App`을 **default export** 한다.

## 요약

- Root 컴포넌트란 무엇인지
- 컴포넌트를 import, export 하는 방법
- default와 named import, export를 언제 쓸지
- 한 파일에서 여러 컴포넌트를 export 하는 방법
