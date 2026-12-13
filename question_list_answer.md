# 받은 질문 모음 + 답변

> 질문을 먼저 보고 답을 떠올린 뒤, 펼쳐서 확인하기
>
> ✅ 답변했다 · ❎ 못했거나 애매했다

## A 기업 (비대면)

### 일반

<details>
<summary>자기소개를 해주세요</summary>

- 이름, 경력 요약, 핵심 기술 스택, 강점

</details>

<details>
<summary>왜 프론트엔드 개발자가 되기로 마음 먹었나요?</summary>

- UI/UX 가시성, 즉각 피드백, 사용자 경험에 몰입

</details>

<details>
<summary>어떤 식으로 공부를 하고 있나요</summary>

- 공식 문서, 스터디·동아리, 블로그 기록, 프로젝트 적용

</details>

### CS

<details>
<summary>동기와 비동기의 차이점 ✅</summary>

- 동기: 순차 실행, 블로킹 : 특정 작업이 끝나야 다음 작업이 실행되는 것
- 비동기: 병렬 처리, 논블로킹, 이벤트 루프 : 특정 작업이 끝나기 전에 다음 작업이 실행될 수 있는 것

</details>

<details>
<summary>DB와 전역 관리 reducer를 쓸 수 없는 상황에서 웹 API 단에서 데이터를 저장하려면 어떻게 해야 할까요? ❎</summary>

- 브라우저 스토리지(localStorage, sessionStorage, IndexedDB)
- 캐싱 레이어, SWR/React Query 활용

</details>

<details>
<summary>타입스크립트를 쓰는 이유? ✅</summary>

- 정적 타입, 에러 사전 방지, 가독성·유지보수성 강화

</details>

### 포폴 관련

<details>
<summary>MVP 필수 기능은? ❎</summary>

- 코어 가치 기능만, 로그인/회원가입 최소화, 핵심 화면만

</details>

---

## B 기업 (대면)

### 일반

<details>
<summary>자기소개</summary>

- 위와 동일: 경력·기술·강점 요약

</details>

<details>
<summary>본인이 다녔던 학원은 어떤 곳인가요?</summary>

- 경력직에선 거의 안 나옴. 나오면 배운 것 + 지금 실무에 어떻게 이어졌는지 한 문장

</details>

<details>
<summary>본인의 장점은?</summary>

- 빠른 학습, 문제 해결, 협업 성향

</details>

<details>
<summary>다른 지원자와 비교해 강점?</summary>

- 실무 경험+사이드 프로젝트, 블로그 기록 습관

</details>

### CS

<details>
<summary>브라우저 렌더링 과정 ✅</summary>

- HTML 파싱→DOM, CSS 파싱→CSSOM, Render Tree, Layout, Paint

</details>

<details>
<summary>브라우저 JS 동작 과정 ❎</summary>

- 파싱→AST→바이트코드→실행 컨텍스트, -> 콜스택 구조로 컨텍스트가 쌓임, 이벤트 루프
- 실행 컨텍스트는 변수의 스코프, this 연결관계, 함수호출 정보등을 저장

</details>

<details>
<summary>동기/비동기 ✅</summary>

- 동기: 순차 실행, 블로킹 : 특정 작업이 끝나야 다음 작업이 실행되는 것
- 비동기: 병렬 처리, 논블로킹, 이벤트 루프 : 특정 작업이 끝나기 전에 다음 작업이 실행될 수 있는 것

</details>

<details>
<summary>실행 컨텍스트 ✅</summary>

- 실행 환경 정보 묶음, Variable/Scope/This 관리

</details>

<details>
<summary>이벤트 루프 ✅</summary>

- 콜스택에서 비동기 만나면 web api 로 넘겨서 진행 후 되면  태스크 큐→마이크로태스크(마이크로테스크 큐 로 이동) 해서 콜스텍 비워지면 콜스텍에 넣음

</details>

### 포폴

<details>
<summary>시스템 고도화 경험 ❎</summary>

- 성능 최적화, 구조 리팩터링, 자동화 경험 강조

</details>

<details>
<summary>후기</summary>

첫 대면 면접이였지만 사전 코딩 테스트에 대한 실력 미흡으로 아쉬움을 많이 샀다. 나에게 흥미를 느끼셔서 면접 제안까지 들어왔다고 생각하는데,

알고리즘 문제풀이에 대해 제대로 준비되지 않은 상태에서 코딩테스트를 보다 보니, 건들지도 못한 문제들이 있었다. 어쩌면 당연한 결과라고 생각한다.

그래도 면접을 볼 때 노션을 바탕으로 질문을 해주시는 것을 보고, 포트폴리오를 아예 보지 않는 것은 아니라고 생각해서 다행이였다.

진심어린 조언을 많이 해주시고 회사에 대한 비전을 설명해주셔서 흥미로웠다.

기업에 대한 이해도 또한 중요하지만, 그전에 내가 온전히 준비가 되었는지 대면 면접을 통해 확실히 느끼게 되었다.

기업의 입장에서도 알고리즘의 천재를 원하는 것이 아니라고 말씀해주셨다. 최소한 프로그래머스 코테 2단계까지 전부 풀고 이해한 상태에서 지원을 해야 겠다고 마음 먹었다.

</details>

<details>
<summary>Next.js 도입 이유 ✅</summary>

- SSR/SSG 지원, SEO, 라우팅 단순화(라우팅 내장)

</details>

<details>
<summary>하이드레이션(hydration) ❎</summary>

- 서버 렌더 HTML + 클라이언트 JS 결합

</details>

<details>
<summary>타입/인터페이스 차이 ✅</summary>

- interface: 확장 용이, 객체 전용
- type: union/tuple 타입 지정 가능, 유연

</details>

<details>
<summary>언제 타입 vs 인터페이스 ❎</summary>

- 객체 중심 → interface
- 복잡 조합/union → type

</details>

---

## C 기업 (비대면)

### 일반

<details>
<summary>자기소개를 해주세요</summary>

- [about_me.md](./about_me.md) 1분 자기소개

</details>

<details>
<summary>다른 동종 업계 직군들이 있는데 우리 회사를 지원하게 된 이유는</summary>

- 그 회사 제품·도메인 + 내 경험이 겹치는 지점 1개 + 하고 싶은 일 ([about_me.md](./about_me.md) 지원 동기)

</details>

<details>
<summary>어떤 식으로 공부하는지</summary>

- 공식 문서 → 실무 적용 → 측정 결과를 블로그에 기록하는 흐름 (기록 습관을 구체 사례로)

</details>

<details>
<summary>일적으로 싫은 사람</summary>

- 사람 비난 X, 행동으로 답하기: 근거 없이 결정을 바꾸거나 공유 없이 진행하는 경우
- 그럴 때 나는 어떻게 맞춰가는지(문서화, 먼저 공유)로 마무리

</details>

<details>
<summary>일 외적으로 싫은 사람</summary>

- 가볍게, 짧게. 약속을 지키지 않는 사람 등 + 나는 그래서 약속을 지키려 한다

</details>

### CS

<details>
<summary>변수 선언 방법 ✅</summary>

- var, let, const

</details>

<details>
<summary>차이 ✅</summary>

- var: 함수 스코프, 재선언 가능 , 호이스팅 된 것 처럼 동작
- let/const: 블록 스코프, TDZ // 둘의 차이점은 상수냐 변수냐

</details>

<details>
<summary>호이스팅 ✅</summary>

- 선언이 스코프 최상단으로 끌어올려진것 처럼 동작하는 것

</details>

<details>
<summary>스코프 ✅</summary>

- 변수 접근 가능 범위 (전역/함수/블록)

</details>

<details>
<summary>실행 컨텍스트 ✅</summary>

- 실행 환경(스코프, 변수, this) 저장

</details>

<details>
<summary>클로저 ✅</summary>

- 외부 스코프 변수 참조하는 함수

</details>

<details>
<summary>클로저</summary>

- 클로저란 함수가 자신이 선언된 스코프를 기억하는 특성을 이용한 기법으로 알고있고 함수가 함수를 반환하며 구현된다고 알고있습니다. 은닉화와 캡슐화에 도움이 된다고 알고 있습니다.
- useState에서 내부적으로 사용되는 것으로 알고 있습니다.

</details>

<details>
<summary>클로저 & GC ❎</summary>

- 참조 유지 시 GC 불가, 메모리 누수 유의

</details>

<details>
<summary>이벤트 루프 ✅</summary>

- 콜스택에서 비동기 만나면 web api 로 넘겨서 진행 후 되면  태스크 큐→마이크로태스크(마이크로테스크 큐 로 이동) 해서 콜스텍 비워지면 콜스텍에 넣음

</details>

<details>
<summary>태스크 큐 vs 마이크로태스크 ✅</summary>

- 마이크로태스크(프로미스)가 우선 처리

</details>

<details>
<summary>이벤트 위임 ✅</summary>

- 상위 요소에 핸들러 등록, 버블링 활용

</details>

<details>
<summary>this 동작 ✅</summary>

- 호출 방식에 따라 결정 (전역, 객체, bind/call/apply)
- 생성자 함수면 만들어질 인스턴스 가리킴
- 객체 내부면 객체를 가리킴
- 이너함수 등 나머지 경우는 전역객체를 가리킴

</details>

<details>
<summary>콜백 ❎</summary>

- 함수 인자로 전달, 비동기 흐름 제어

</details>

<details>
<summary>프로미스 ✅</summary>

- 비동기 처리, then/catch/finally

</details>

<details>
<summary>async/await ✅</summary>

- 프로미스 문법 설탕, 동기적 표현

</details>

<details>
<summary>async/await 장단점 ❎</summary>

- 장점: 가독성, 에러 핸들링 쉬움
- 단점: 직렬화, 병렬처리 어려움

</details>

<details>
<summary>XMLHttpRequest vs fetch ❎</summary>

- fetch: Promise 기반, 간결, modern API

</details>

<details>
<summary>REST API status ✅</summary>

- 1xx: 정보, 2xx: 성공, 3xx: 리다이렉트, 4xx: 클라이언트, 5xx: 서버

</details>

---

## D 기업 (대면)

노션 포트폴리오 기반의 동작 가능한 서비스를 바탕으로 한 발표 및 질의 응답 (1 시간)

기술 질문 및 의견 공유 (1 시간)

### 의견 질문

팀 리드 개발자이신 백엔드 개발자님과 다른 팀 리드 개발자이신 유니티 개발자님이 포괄적인 질문을 해주셔서 웹 프론트엔드 관련 질문은 상대적으로 적었다.

전체적으로 딱 떨어지는 정답이 요구되는 경우도 있었지만, 대부분 나의 경험과 생각을 바탕으로 문제를 직면했을 때 `어떻게 풀어나갈 지`와 같은 해결 방안 또는 과정에 대해서 많이 여쭤보셨다.

<details>
<summary>솔직함과 무례함의 차이가 있다면?</summary>

- 솔직함: 사실과 근거, 상대가 개선할 수 있는 방향까지 함께 전달
- 무례함: 사람을 평가하거나 감정만 전달, 듣는 사람의 상황을 고려하지 않음
- 차이는 "무엇을 말하냐"보다 "왜, 어떻게 말하냐". 코드 리뷰도 사람이 아닌 코드에 대해, 이유와 대안을 함께 남김

</details>

<details>
<summary>사수 유무 선호</summary>

- 사수 無: 스스로 학습, 성장 빠름
- 사수 有: 방향·가이드, 안정 학습

</details>

<details>
<summary>WebGL</summary>

- 웹 그래픽 API, GPU 렌더링

</details>

<details>
<summary>Next.js 수명</summary>

- 당분간 표준, 서버 컴포넌트·Edge 대응

</details>

<details>
<summary>크롬/사파리 CSS 차이</summary>

- 렌더링 엔진 차이(Blink vs WebKit), 표준화 미흡

</details>

### CS

<details>
<summary>쿠키 vs 세션 ✅</summary>

- 쿠키: 클라 저장, 노출 위험
  - 클라이언트 상태 저장, 세션 id 전달, 브라우저가자동으로 서버에 전송해주기떄문에 인증 추적에 용이,
- 세션: 서버 저장, 안전, 서버 부하

</details>

<details>
<summary>HTML5 특징 ❎</summary>

- 시맨틱 태그, 멀티미디어, 오프라인 저장소

</details>

<details>
<summary>JS vs TS ✅</summary>

- JS: 동적 타입
- TS: 정적 타입, 안정성 ,타입유틸리티 등 (파티셜 :옵져널로)

</details>

<details>
<summary>브라우저 렌더링 결과 차이 ❎</summary>

- 브라우저 엔진 차이에 CSS 구현 차이

</details>

<details>
<summary>동기/비동기 ✅</summary>

- 동기: 순차 실행, 블로킹 : 특정 작업이 끝나야 다음 작업이 실행되는 것
- 비동기: 병렬 처리, 논블로킹, 이벤트 루프 : 특정 작업이 끝나기 전에 다음 작업이 실행될 수 있는 것

</details>

<details>
<summary>SPA vs SSR ✅</summary>

- SPA: CSR, 빠른 전환, 초기 느림, SEO 약함 // 초기에 빈 html을 서버로부터 받아서 자스를 이용해 필요한부분을 업데이트하고 랜더링 하는 방식
- SSR: 초기 빠름, SEO 강점, 서버 부하 // 서버로부터 완성된 페이지를 받는 방식

</details>

### 내가 한 질문 (역질문 참고용)

-   개발 팀 구성원이 어떻게 되나요?
-   팀의 기술 스택은 어떻게 되나요?
-   한 프로젝트를 기준으로 개발 프로세스가 어떻게 진행되나요?
-   예시 프로젝트에서 웹 프론트엔드 개발자로 어떤 기여를 할 수 있나요?
-   입사 시에 맡게 되는 업무가 무엇인가요?
-   신입 웹 프론트엔드 개발자를 뽑아본 경험이 있나요?
-   만약 합격한다면 추후 프로세스는 어떻게 되나요?
-   근무 환경이 어떻게 되나요 (주 당 근무 시간 / 출 퇴근 시간)
-   주어지는 장비 또는 복지에 대한 내용을 알 수 있을까요?
-   궁극적으로 나아가고자 하는 방향에 대해서 이야기해줄 수 있나요?

---

## E 기업 (대면)

내가 뽑힌다면 들어가게 될 팀의 프론트엔드 개발자 분과 백엔드 개발자 분과 기술면접을 진행했다.

가벼운 알고리즘 문제를 바탕으로, 코드를 작성하는 것보다는 문제를 어떻게 접근할 것인지, 어떻게 해결할 것인지에 대한 인터뷰를 우선 진행했다.

이후 JS, React, 기타 팀문화에 대한 내용을 나눴으며 총 90분 정도 진행됐다.

### JS

<details>
<summary>ES6 가장 많이 쓰는 기능 ✅</summary>

- 화살표 함수, let/const, 구조 분해, async/await

</details>

<details>
<summary>변수 선언 ✅</summary>

- var, let, const
- var: 함수 스코프, 재선언 가능 , 호이스팅 된 것 처럼 동작
- let/const: 블록 스코프, TDZ // 둘의 차이점은 상수냐 변수냐

</details>

<details>
<summary>이벤트 루프 ✅</summary>

- 콜스택에서 비동기 만나면 web api 로 넘겨서 진행 후 되면  태스크 큐→마이크로태스크(마이크로테스크 큐 로 이동) 해서 콜스텍 비워지면 콜스텍에 넣음

</details>

<details>
<summary>큐 종류 ✅</summary>

- 태스크 큐 vs 마이크로태스크 큐

</details>

<details>
<summary>mutable vs immutable ✅</summary>

- mutable: 참조 변경 가능 (객체, 배열)
- immutable: 값 불변 (원시값)

</details>

<details>
<summary>var vs let/const ✅</summary>

- var: 함수 스코프, 호이스팅, 재선언
- let/const: 블록 스코프, TDZ

</details>

<details>
<summary>호이스팅 차이 ✅</summary>

- var: undefined 초기화
- let/const: TDZ, 선언 전 접근 불가

</details>

### React

<details>
<summary>리액트를 왜 사용하나요? ✅</summary>

- 컴포넌트 기반: 유지보수 재사용성, Virtual DOM: 대규모 환경에서 속도가 빠르고, 생태계 풍부

</details>

<details>
<summary>Virtual DOM ✅</summary>

- 메모리에서 diff → 실제 DOM 최소 변경

</details>

<details>
<summary>setState 동기/비동기 ✅</summary>

- 비동기(batch 처리), 상황 따라 다름

</details>

<details>
<summary>useMemo vs useCallback ✅</summary>

- useMemo: 값 메모, useCallback: 함수 메모

</details>

<details>
<summary>리듀서 불변성 ❎</summary>

- 얕은 복사로 state 변경 감지

</details>

<details>
<summary>리덕스 원칙 ✅</summary>

- 단일 스토어, 읽기 전용, 순수 리듀서

</details>

<details>
<summary>Flux 패턴 ❎</summary>

- 단방향 데이터 흐름 (Action→Dispatcher→Store→View)

</details>

<details>
<summary>Thunk vs Saga ✅</summary>

- Thunk: 함수 반환, 단순 비동기
- Saga: Generator 기반, 복잡 흐름 제어

</details>

<details>
<summary>Redux Toolkit 미사용 이유 ✅</summary>

- 팀 표준/호환성 고려, 직접 제어

</details>

### 기타

<details>
<summary>위에서 A를 하라 하면?</summary>

- 근거 설명, 대안 제시, 그래도 지시 따르면 리스크 공유

</details>

<details>
<summary>백엔드 협업 경험?</summary>

- Swagger, Postman, Notion, Slack

</details>

<details>
<summary>디자이너 협업 경험?</summary>

- Figma, Storybook, 시안 차이 조율

</details>

<details>
<summary>후기</summary>

메일로 온 공지를 바탕으로 CS와 JS, 그리고 포트폴리오 중심으로 기술 면접을 진행한다고 안내 받았었는데, 팀 내부적인 이유로 반영이 되지 않았던 구술 코딩 테스트가 진행 되었다.

사전에 인지하지 못한 내용이라, 구술 코딩 테스트 이후 진행했던 기술 질문에서 일정 부분 꼬이는 부분이 있었다. 나름 머리에 세겼다고 생각했는데, 리듀서 내부의 불변성을 유지하기 위해 `얕은 복사`라고 대답하였다가 `얕은 복사`가 아닌 `깊은 복사`를 한다고 말해버렸다.

사실 조금만 더 생각했으면 `얕은 복사` 였다는 것을 확신할 수 있었는데, 계속되는 질문에 머리가 생각을 멈춘듯 했다. (ㅋㅋㅋㅋㅋ ㅜㅜ)

그러다 보니 자연스럽게 리액트 질문에서 js 질문으로 내려오게 되었고 `얕은 복사`, `깊은 복사`에 대한 질문을 답변한 후에야 내 기존 대답이 잘못되었음을 깨달았다.

기존에 안내받은 면접 시간은 5-60 분 정도였는데, 이야기를 하다보니 자연스럽게 90분 가량 진행하게 되었다.

어찌 보면 나에게 더 관심이 생기셨다고 스스로를 위로해 본다.

`flux` 패턴에 대한 질문이 첫 대면 질문에 들었던 내용인데, 그때 당시 아예 단어조차 처음 들어봐서 나중에 질문 회고를 작성할 때 추가조차 하지 못했다.

이번에는 `정확히 대답 못한` 부분이라 버스에 타자마자 검색을 하고 내용을 찾아봤다.

`flux` 패턴은 `MVC` 패턴과 같은 디자인 패턴의 일종이라고 볼 수 있지만, 리액트 라이브러리를 사용하면서 생기는 문제점을 보완하기 위해 적용한 패턴이다.

이 부분에 대해서는 추가적으로 문서를 더 읽어보고 명확히 정리를 해야겠다고 느꼈다.

</details>

---

## F 기업 (대면)

풀 스택 리드 개발자 분과 기술 면접을 90분 가량 진행했다.

가볍게 포트폴리오 관련 질문과 학과 관련 질문으로 10- 15분 가량 대화를 나누고 JS / React / CSS 와 관련된 면접을 진행했다.

### JS

<details>
<summary>호이스팅</summary>

- 선언이 스코프 최상단으로

</details>

<details>
<summary>변수/함수 호이스팅 차이</summary>

- 함수 선언 전체 호이스팅
- 변수는 선언만, 초기화 X

</details>

<details>
<summary>var vs let/const 호이스팅</summary>

- var: 함수 스코프, 재선언 가능 , 호이스팅 된 것 처럼 동작
- let/const: 블록 스코프, TDZ // 둘의 차이점은 상수냐 변수냐
- var: undefined
- let/const: TDZ :레퍼런스 에러

</details>

<details>
<summary>Deep vs Shallow Copy</summary>

- Shallow: 1레벨 복사, 참조 공유
- Deep: 중첩까지 복사

</details>

<details>
<summary>클로저</summary>

- 클로저란 함수가 자신이 선언된 스코프를 기억하는 특성을 이용한 기법으로 알고있고 함수가 함수를 반환하며 구현된다고 알고있습니다. 은닉화와 캡슐화에 도움이 된다고 알고 있습니다.
- useState에서 내부적으로 사용되는 것으로 알고 있습니다.

</details>

<details>
<summary>동기/비동기 ✅</summary>

- 동기: 순차 실행, 블로킹 : 특정 작업이 끝나야 다음 작업이 실행되는 것
- 비동기: 병렬 처리, 논블로킹, 이벤트 루프 : 특정 작업이 끝나기 전에 다음 작업이 실행될 수 있는 것

</details>

<details>
<summary>에러 처리 이유</summary>

- 서비스 중단 방지, 예외 흐름 제어

</details>

### CS

<details>
<summary>쿠키 vs 세션 ✅</summary>

- 쿠키: 클라 저장, 노출 위험
  - 클라이언트 상태 저장, 세션 id 전달, 브라우저가자동으로 서버에 전송해주기떄문에 인증 추적에 용이,
- 세션: 서버 저장, 안전, 서버 부하

</details>

### React

<details>
<summary>훅 함수 경험</summary>

- useState, useEffect, useMemo, useCallback, useRef

</details>

<details>
<summary>함수형 vs 클래스형</summary>

- 함수형: 훅 기반, 코드 간결
- 클래스형: 라이프사이클 메서드

</details>

<details>
<summary>라이프사이클 비교</summary>

- componentDidMount ↔ useEffect
- getSnapshotBeforeUpdate ↔ useLayoutEffect
- 클래스컴포넌트 기반에서는 컴포넌트 디드 마운트 , 디드 업데이트 , 윌언마운트로 나뉘는 것으로 알고 있습니다.

</details>

<details>
<summary>useLayoutEffect</summary>

- DOM 계산·동기 반영

</details>

<details>
<summary>useEffect vs useLayoutEffect</summary>

- useEffect: 비동기, 렌더 후
- useLayoutEffect: 동기, 페인트 전

</details>

### CSS

<details>
<summary>반응형 단위</summary>

- %, vw/vh, rem/em, media query

</details>

<details>
<summary>CSS 선택자</summary>

- 요소, 클래스, ID, 속성, 자식, 인접

</details>

<details>
<summary>CSS 우선 순위</summary>

- !important > 인라인 > ID > 클래스·속성·가상 클래스 > 태그·가상 요소 > 전체(\*) > 상속
- 명시도가 같으면 나중에 선언된 것이 이김

</details>

<details>
<summary>id vs class</summary>

- id: 유일, 높은 우선순위
- class: 다수 적용, 재사용

</details>

## D 기업

### CS/웹 전반

<details>
<summary>브라우저에 도메인 입력 → 무슨 일?</summary>

- DNS 조회 → IP 변환 → HTTP 요청 → 서버 응답 → 렌더링

> 도메인을 입력하면 DNS 조회가 일어나 도메인을 IP 주소로 변환합니다. 브라우저는 이 IP 주소로 HTTP 요청을 보내고, 서버는 이 요청에 대한 응답을 보냅니다. 이 응답은 HTML, CSS, JavaScript 파일을 포함할 수 있으며, 브라우저는 이 파일들을 다운로드하고 해석하여 웹 페이지로 렌더링합니다.

</details>

<details>
<summary>브라우저 렌더링 과정</summary>

- HTML → DOM, CSS → CSSOM, 결합 → Render Tree, Layout, Paint

> 브라우저의 렌더링 과정은 HTML을 파싱하여 DOM 트리를 생성, CSS를 파싱하여 CSSOM 트리를 생성, 이 두 트리를 결합하여 렌더 트리를 형성하는 단계를 포함합니다. 그 후, 렌더 트리의 노드들은 화면에 그려지는 위치와 크기를 계산하고, 마지막으로 화면에 픽셀을 그려서 사용자에게 보여줍니다.

</details>

<details>
<summary>OSI 7계층</summary>

- 물리, 데이터링크, 네트워크, 전송, 세션, 표현, 응용

> OSI 7계층은 통신 과정을 7단계로 나눈 모델입니다: 물리계층(하드웨어 전송 기술), 데이터 링크 계층(네트워크 접속), 네트워크 계층(주소 결정과 경로 선택), 전송 계층(신뢰성 있는 통신), 세션 계층(연결 설정 및 유지), 표현 계층(데이터 형식 변환), 응용 계층(최종 사용자에 가까운 서비스).

</details>

<details>
<summary>객체지향 특징 + 추상화</summary>

- 캡슐화, 상속, 다형성, 추상화 = 본질만 모델링

> 객체지향 프로그래밍은 캡슐화, 상속, 다형성과 같은 특징을 갖습니다. 추상화는 복잡한 실제 세계를 단순한 모델로 표현하는 것을 말합니다. 이는 필요한 정보만을 간추려 프로그램에 적용하는 과정입니다.

</details>

<details>
<summary>SOLID 원칙</summary>

- SRP, OCP, LSP, ISP, DIP

> SOLID는 객체지향 설계의 다섯 기본 원칙을 말합니다: 단일 책임 원칙(Single Responsibility), 개방-폐쇄 원칙(Open-Closed), 리스코프 치환 원칙(Liskov Substitution), 인터페이스 분리 원칙(Interface Segregation), 의존성 역전 원칙(Dependency Inversion).

</details>

<details>
<summary>DFS vs BFS</summary>

- DFS: 깊이 우선, 스택/재귀
- BFS: 너비 우선, 큐

> 깊이 우선 탐색(DFS)은 최대한 깊게 노드를 탐색한 후 되돌아가 다른 경로를 탐색합니다. 반면, 너비 우선 탐색(BFS)은 같은 레벨의 노드를 우선 탐색합니다. DFS는 스택이나 재귀를 사용하고, BFS는 큐를 사용합니다.

</details>

<details>
<summary>박스 모델</summary>

- 콘텐츠, 패딩, 보더, 마진

> CSS 박스 모델은 웹 페이지의 레이아웃을 결정하는 기본적인 개념으로, 각 HTML 요소는 마진, 보더, 패딩, 그리고 실제 콘텐츠로 구성된 박스로 표현됩니다. 이러한 속성들은 요소의 크기와 다른 요소들과의 공간을 결정합니다.

</details>

<details>
<summary>Cascading & 선택자 우선순위</summary>

- !important > 인라인 > ID > 클래스/속성/가상 클래스 > 요소/가상 요소 > 상속

> Cascading은 여러 스타일 규칙이 하나의 요소에 적용될 때 우선 순위에 따라 결정된다는 것을 의미합니다. !important가 가장 우선이고, 그다음 인라인 스타일, ID 선택자, 클래스·속성·가상 클래스 선택자, 요소·가상 요소 선택자 순으로 명시도가 높습니다. 명시도가 같으면 나중에 선언된 규칙이 적용되고, 상속받은 스타일은 가장 우선순위가 낮습니다.

</details>

<details>
<summary>Z-index & 쌓임맥락</summary>

- z-index는 **같은 쌓임 맥락 안에서만** 비교
- 새 맥락 생성: position relative/absolute + z-index 값, fixed·sticky, opacity < 1, transform·filter, isolation: isolate, flex/grid 자식 + z-index
- 그냥 div나 position만으로는 안 생김
- 자식은 부모 맥락을 못 벗어남 → 모달·드롭다운은 Portal로 body 아래에 렌더링

> Z-index는 요소의 쌓임 순서를 제어하는 CSS 속성이고, 쌓임 맥락은 z-index가 비교되는 범위입니다. position이 relative나 absolute이면서 z-index를 지정하거나, fixed·sticky, opacity 1 미만, transform 같은 속성이 있으면 새 쌓임 맥락이 생깁니다. 자식의 z-index는 부모 맥락 안에서만 비교되기 때문에, 모달처럼 최상단에 떠야 하는 요소는 Portal로 body 아래에 렌더링해서 해결합니다.

</details>

<details>
<summary>리렌더링 조건 4가지</summary>

- state 변경, props 변경, 부모 리렌더, 강제 렌더

> 컴포넌트는 상태(state)가 변경될 때, 프로퍼티(props)가 변경될 때, 부모 컴포넌트가 리렌더링될 때, 강제로 리렌더링을 트리거할 때 리렌더링됩니다. 이는 컴포넌트가 새로운 데이터로 화면을 갱신해야 할 때 발생합니다.

</details>

---

## E 기업 (스타트업)

<details>
<summary>코플릭스 프로젝트 설명</summary>

- 추천 이력서 페이지(SSG), 유튜브 파싱·추천 배너(SSR), 로컬스토리지 상태 관리

</details>

<details>
<summary>왜 로컬스토리지?</summary>

- 간단 저장, 세션 간 유지, 서버 부하 X

</details>

<details>
<summary>항목 초과 시 대안?</summary>

- IndexedDB, 서버 DB, pagination, 캐싱 전략

</details>

---

## I 기업 (중견)

<details>
<summary>코드리뷰 경험</summary>

- 리뷰: 가독성, 컨벤션, 구조 개선
- 피드백: 불필요 복잡성, 성능 개선

</details>

<details>
<summary>RTL vs Jest</summary>

- Jest: 단위 테스트 러너, assertion
- RTL: DOM 중심 렌더링/유저 이벤트 시뮬레이션
- 같이: Jest 실행기 + RTL 렌더링

</details>

<details>
<summary>왜 이직을 하려 하시나요? 저희 제품에 대해 얼마나 알고 계신가요?</summary>

- 이직 사유: [about_me.md](./about_me.md) "이직하려는 이유" (현 회사 탓 X, 원하는 환경 + 지원 회사 연결)
- 제품: 면접 전 서비스 직접 써보고, 프론트 관점에서 인상 깊었던 점 1개 + 개선 아이디어 1개 준비

</details>

### CS/JS

<details>
<summary>동기/비동기 ✅</summary>

- 동기: 순차 실행, 블로킹 : 특정 작업이 끝나야 다음 작업이 실행되는 것
- 비동기: 병렬 처리, 논블로킹, 이벤트 루프 : 특정 작업이 끝나기 전에 다음 작업이 실행될 수 있는 것

</details>

<details>
<summary>await 반환</summary>

- 프로미스 결과를 반환(resolve 값), 예외 시 reject throw

</details>

<details>
<summary>preventDefault vs stopPropagation</summary>

- preventDefault: 기본 동작 방지
- stopPropagation: 이벤트 버블링 중단

</details>

<details>
<summary>비동기 동작 방식</summary>

- 이벤트 루프, 태스크 큐/마이크로태스크

</details>

---

## I 기업 (스타트업, 5인 미만)

<details>
<summary>가까운 마커 제거 시간복잡도</summary>

- 선형 탐색 O(n), 정렬 O(n log n), 공간분할 구조 적용 시 개선

</details>

<details>
<summary>단방향 vs 양방향 바인딩</summary>

- 단방향: 데이터 → UI, React 방식
- 양방향: MVC 아키텍쳐:  데이터 ↔ UI, Angular/ngModel

</details>

---

## I 기업 (20인)

<details>
<summary>비동기 동작 원리</summary>

- 이벤트 루프, 콜스택, 태스크 큐

</details>

<details>
<summary>이력서 프로젝트 질문</summary>

- [projects.md](./projects.md) 참고 (왜 → 어떻게 → 수치 → 다시 한다면)

</details>

---

## I 기업 (200인)

<details>
<summary>var/let/const</summary>

- var: 함수 스코프, 호이스팅
- let/const: 블록 스코프, TDZ
- var: 함수 스코프, 재선언 가능 , 호이스팅 된 것 처럼 동작
- let/const: 블록 스코프, TDZ // 둘의 차이점은 상수냐 변수냐

</details>

<details>
<summary>CSR vs SSR 차이/장단</summary>

- CSR: 초기 느림, 전환 빠름, SEO 약
- SSR: 초기 빠름, SEO 강, 서버 부하
- SPA: CSR, 빠른 전환, 초기 느림, SEO 약함 // 초기에 빈 html을 서버로부터 받아서 자스를 이용해 필요한부분을 업데이트하고 랜더링 하는 방식
- SSR: 초기 빠름, SEO 강점, 서버 부하 // 서버로부터 완성된 페이지를 받는 방식

</details>

<details>
<summary>React를 왜 쓰는지, 어려웠던 점</summary>

- 컴포넌트화, Virtual DOM, 생태계
- 어려움: 상태 관리, 성능 최적화, 하이드레이션

</details>

<details>
<summary>state vs props</summary>

- state: 컴포넌트 내부 내부 관리, 변경 가능
- props: 외부(상위) 전달, 읽기 전용

</details>

<details>
<summary>프로젝트 어려움</summary>

- DICOM 업로드, Vite 번들 최적화, DDS 구축 등 구체 사례

</details>

---

## I 기업 (50인)

<details>
<summary>CSR vs SSR 차이 및 장단</summary>

- 위와 동일

</details>

<details>
<summary>TypeScript 장점</summary>

- 정적 타입, IDE 지원, 리팩터링 안정

</details>

<details>
<summary>Interface vs Type</summary>

- interface: 확장 용이, 객체 중심
- type: 유니온/교차형태에 씀, 복잡 타입 // 예 로딩 상태

</details>

---

## I 기업

<details>
<summary>styled(emotion)와 scss 차이</summary>

- scss: CSS 전처리기. 빌드 시점에 CSS로 변환, 런타임 비용 없음. 변수·중첩·mixin. 스타일과 컴포넌트가 파일로 분리
- styled/emotion: CSS-in-JS. JS 안에서 스타일 작성, props로 동적 스타일, 컴포넌트 단위 스코프(클래스명 충돌 없음)
- 단점: 런타임에 스타일 생성·주입 비용, SSR 설정 필요, React 서버 컴포넌트와 궁합이 안 좋음
- 내 경험: DeepBio에서 MUI(emotion 기반) 커스텀 한계 → 자체 DDS 구축

</details>

<details>
<summary>프로세스와 스레드</summary>

- 프로세스: 실행 중인 프로그램. OS로부터 독립된 메모리(코드·데이터·힙·스택)를 할당받음
- 스레드: 프로세스 안의 실행 흐름. 스택만 따로, 코드·데이터·힙은 공유
- 공유하니까 통신·생성 비용이 싸지만, 동시 접근 시 동기화 문제(경쟁 조건, 교착 상태)
- 프론트 연결: JS는 메인 스레드 하나라 무거운 연산은 Web Worker(별도 스레드)로 분리, 크롬은 탭마다 별도 프로세스

</details>

---

## I 기업

<details>
<summary>styled(emotion), scss 차이, 그 외 스타일링 방식 아는지</summary>

- 차이는 위와 동일
- 그 외
  - CSS Modules: 빌드 시 클래스명 자동 고유화, 런타임 비용 없음
  - Tailwind: 유틸리티 클래스 조합, 빌드 시 사용한 클래스만 추출, 디자인 토큰 일관성
  - PandaCSS·vanilla-extract: CSS-in-JS 문법이지만 빌드 시점에 CSS 생성(제로 런타임), 서버 컴포넌트 친화적
- 흐름: 런타임 CSS-in-JS → 제로 런타임 방식으로 이동 중

</details>

<details>
<summary>LCP, TTI 같은 성능 지표 아는지</summary>

- Core Web Vitals (구글 핵심 지표)
  - LCP: 가장 큰 콘텐츠가 그려지는 시간 (2.5초 이내 권장)
  - INP: 사용자 입력에 화면이 반응하기까지의 시간 (200ms 이내). 2024년부터 FID 대체
  - CLS: 레이아웃이 예기치 않게 밀리는 정도 (0.1 이하)
- 보조 지표: FCP(첫 콘텐츠 표시), TTFB(서버 첫 바이트 응답), TTI(완전히 상호작용 가능해지는 시점, 지금은 Lighthouse에서 제외)
- 측정: Lighthouse, Chrome DevTools Performance, web-vitals 라이브러리
- 내 경험: 메인 초기 JS 31%·폰트 74% 감소 → LCP 개선 (`TODO: 측정값`)

</details>

<details>
<summary>테스트할 때 뭐에 더 집중하는지</summary>

- 구현 세부사항이 아니라 **사용자 관점의 동작**에 집중 (클릭하면 무엇이 보이는지)
- 우선순위: 깨지면 비즈니스 손실이 큰 흐름(로그인, 결제, 폼 제출) → E2E, 폼 검증·상태 흐름 → 통합 테스트
- 기획서·백엔드 명세를 기준으로 테스트를 먼저 작성해 요구사항을 코드로 고정
- 내 경험: 통합 60건(Vitest·Testing Library) + E2E 9건(Playwright), CI에서 실패 시 배포 차단

</details>
