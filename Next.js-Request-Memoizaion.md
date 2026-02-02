[해당 궁금증이 시작된 PR](https://github.com/boostcampwm2025/web11-MMH/pull/298)

## Request Memoization 이란?

동일한 렌더 트리 내에서 동일한 URL과 옵션을 가진 fetch 요청을 자동으로 기억하고 재사용하는 기능이다.

그래서 여러 곳에서 같은 조건으로 불러도 실제로는 네트워크 요청을 한 번만 보낸다.

- 서버에서 HTML을 그리는 단 한 번의 과정 동안만 유효하다.
- 페이지 렌더링이 끝나고 사용자에게 전달되면 메모리에서 즉시 삭제된다.
- Data Cache랑은 다른 캐시다.

[Next.js request-memoization](https://nextjs.org/docs/app/guides/caching#request-memoization)

## 왜 만들어졌는가?

### Props Drilling

Props drilling을 해결하고 컴포넌트가 데이터를 부르도록 한다. 

- 컴포넌트 중심 설계 가능

과거: 부모가 데이터를 가져와서 자식들에게 props로 전달하는 구조 → props drilling 발생, 자식 트리 재렌더링 문제
<br/>현재: request memoization

### Suspense

만약에 이 메모이제이션이 없다면 suspense는 어떻게 될까?

suspense는 데이터를 기다릴 때 렌더링을 잠시 멈추고 버린 다음 나중에 다시 시도 하는 방식으로 동작한다.
<br/>** 이때 버린다는 의미는 말 그대로 컴포넌트를 그리다가 데이터가 아직 준비되지 않았으면 해당 컴포넌트를 화면에 반영하지 않고 버린다는 것이다.

suspense 동작 흐름

- 시도: 컴포넌트가 렌더링 되다가 데이터가 없으면 suspense 상태에 진입
- 재시도: 데이터 준비되면 동일한 컴포넌트를 처음부터 다시 렌더링

이때 재시도에서 fetch를 호출하면 동일한 렌더링 요청 범위 안에서는 메모리에 저장된 값을 반환한다. 그런데 만약 이게 없으면 서버는 재시도마다 똑같은 API를 무한히 호출하게 된다.

⇒ suspense는 동일한 렌더링 요청 내에서 fetch 결과를 재사용할 수 있다는 전제 위에서 성립한다.

** 잠깐 옆길로 새서 상태 보존에 대해 짚고 넘어가겠다. (많이 옆길이다…)

<br/>서버 컴포넌트에서 Suspense가 동작할 때 fetch 결과는 서버 메모리에 저장되어 렌더링 재시도 시 재사용된다. 
<br/>반면 클라이언트 컴포넌트의 state는 Fiber에 저장되고 리렌더링이 발생하더라도 동일한 Fiber를 기준으로 상태가 유지된다.
<br/>그리고 결국 서버 컴포넌트가 HTML로 만들어져서 RSC payload 형태로 클라이언트에게 전달되면 그게 결국은 클라이언트의 state나 props로 저장되는 것이 아닌가?
<br/>→ 이건 아니다. 결과는 RSC payload 형태로 클라이언트에 전달되지만, 클라이언트의 state로 복원되는 것이 아니라 초기 렌더에 필요한 props로 사용된다.

<br/>⇒ 서버 컴포넌트에서 fetch 결과를 재사용하는 것은 상태 보존이라기보다는 동일한 렌더링 요청 안에서의 계산 결과 재사용이다. RSC payload로 전달되지만, 클라이언트의 state로 전환되지는 않는다.

## React Component tree에만 적용된다?

- Memoization only applies to the React Component tree, this means:
    - It applies to `fetch` requests in `generateMetadata`, `generateStaticParams`, Layouts, Pages, and other Server Components.
    - It doesn't apply to `fetch` requests in Route Handlers as they are not a part of the React component tree.

리액트가 중복 요청을 메모이제이션 할 수 있는 이유는 하나의 페이지 요청이 하나의 서버 렌더링 작업 단위로 처리되기 때문이다.

이 하나의 작업 단위 안에서는 리액트가 fetch를 가로채서 저장해 두었다가 똑같은 요청이 오면 재사용하는 방식이다.

클라이언트 컴포넌트에서는 불가능하다. 브라우저에서는 네트워크 엔진이 fetch를 직접 처리한다. 그리고 서버 컴포넌트는 서버에서 한 번에 트리를 그리면서 HTML을 만드니까 리액트가 통제 가능한 반면에 클라이언트 컴포넌트는 실행 시점이 다 다르다. (사용자가 버튼을 누를 때, 스크롤 내릴 때 등등) 그래서 통제하기 어렵다. 

→ 그래서 클라이언트에서 react query 같은 라이브러리를 쓴다. 

## 결론

- GET 메서드에만 적용된다.
- fetch API만 자동 지원 된다.
- 서버 클라이언트의 렌더 트리 내에서만 유효하다.
- 요청할 때 URL, 헤더, 옵션 등 모든 설정이 동일해야 한다.

위 조건을 만족한다면 중복 호출 걱정 없이 UI의 논리적 단위에 따라 마음껏 컴포넌트를 분리할 수 있다!!!