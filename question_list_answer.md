

## A 기업 (비대면)

### 일반

* 자기소개를 해주세요

  * 이름, 경력 요약, 핵심 기술 스택, 강점

* 왜 프론트엔드 개발자가 되기로 마음 먹었나요?

  * UI/UX 가시성, 즉각 피드백, 사용자 경험에 몰입

* 어떤 식으로 공부를 하고 있나요

  * 공식 문서, 스터디·동아리, 블로그 기록, 프로젝트 적용

### CS

* 동기와 비동기의 차이점 ✅

  * 동기: 순차 실행, 블로킹
  * 비동기: 병렬 처리, 논블로킹, 이벤트 루프

* DB와 전역 관리 reducer를 쓸 수 없는 상황에서 웹 API 단에서 데이터를 저장하려면 어떻게 해야 할까요? ❎

  * 브라우저 스토리지(localStorage, sessionStorage, IndexedDB)
  * 캐싱 레이어, SWR/React Query 활용

* 타입스크립트를 쓰는 이유? ✅

  * 정적 타입, 에러 사전 방지, 가독성·유지보수성 강화

### 포폴 관련

* MVP 필수 기능은? ❎

  * 코어 가치 기능만, 로그인/회원가입 최소화, 핵심 화면만

---

## B 기업 (대면)

### 일반

* 자기소개

  * 위와 동일: 경력·기술·강점 요약

* 본인이 다녔던 학원은 어떤 곳인가요?

  * 커리큘럼 특징, 프로젝트 경험 강조

* 본인의 장점은?

  * 빠른 학습, 문제 해결, 협업 성향

* 다른 지원자와 비교해 강점?

  * 실무 경험+사이드 프로젝트, 블로그 기록 습관

### CS

* 브라우저 렌더링 과정 ✅

  * HTML 파싱→DOM, CSS 파싱→CSSOM, Render Tree, Layout, Paint

* 브라우저 JS 동작 과정 ❎

  * 파싱→AST→바이트코드→실행 컨텍스트, 이벤트 루프

* 동기/비동기 ✅

  * 위와 동일

* 실행 컨텍스트 ✅

  * 실행 환경 정보 묶음, Variable/Scope/This 관리

* 이벤트 루프 ✅

  * 콜스택 비우고 태스크 큐→마이크로태스크 우선

### 포폴

* 시스템 고도화 경험 ❎

  * 성능 최적화, 구조 리팩터링, 자동화 경험 강조

* Next.js 도입 이유 ✅

  * SSR/SSG 지원, SEO, 라우팅 단순화

* 하이드레이션(hydration) ❎

  * 서버 렌더 HTML + 클라이언트 JS 결합

* 타입/인터페이스 차이 ✅

  * interface: 확장 용이, 객체 전용
  * type: union/tuple, 유연

* 언제 타입 vs 인터페이스 ❎

  * 객체 중심 → interface
  * 복잡 조합/union → type

---

## C 기업 (비대면)

### CS

* 변수 선언 방법 ✅

  * var, let, const

* 차이 ✅

  * var: 함수 스코프, 재선언 가능
  * let/const: 블록 스코프, TDZ

* 호이스팅 ✅

  * 선언이 스코프 최상단으로 끌어올려짐

* 스코프 ✅

  * 변수 접근 가능 범위 (전역/함수/블록)

* 실행 컨텍스트 ✅

  * 실행 환경(스코프, 변수, this) 저장

* 클로저 ✅

  * 외부 스코프 변수 참조하는 함수

* 클로저 & GC ❎

  * 참조 유지 시 GC 불가, 메모리 누수 유의

* 이벤트 루프 ✅

  * 위와 동일

* 태스크 큐 vs 마이크로태스크 ✅

  * 마이크로태스크(프로미스)가 우선 처리

* 이벤트 위임 ✅

  * 상위 요소에 핸들러 등록, 버블링 활용

* this 동작 ✅

  * 호출 방식에 따라 결정 (전역, 객체, bind/call/apply)

* 콜백 ❎

  * 함수 인자로 전달, 비동기 흐름 제어

* 프로미스 ✅

  * 비동기 처리, then/catch/finally

* async/await ✅

  * 프로미스 문법 설탕, 동기적 표현

* async/await 장단점 ❎

  * 장점: 가독성, 에러 핸들링 쉬움
  * 단점: 직렬화, 병렬처리 어려움

* XMLHttpRequest vs fetch ❎

  * fetch: Promise 기반, 간결, modern API

* REST API status ✅

  * 1xx: 정보, 2xx: 성공, 3xx: 리다이렉트, 4xx: 클라이언트, 5xx: 서버

---

## D 기업 (대면)

### 의견 질문

* 솔직함 vs 무례함

  * 솔직: 사실 전달, 상대 존중
  * 무례: 감정 상하게, 공감 부족

* 사수 유무 선호

  * 사수 無: 스스로 학습, 성장 빠름
  * 사수 有: 방향·가이드, 안정 학습

* WebGL

  * 웹 그래픽 API, GPU 렌더링

* Next.js 수명

  * 당분간 표준, 서버 컴포넌트·Edge 대응

* 크롬/사파리 CSS 차이

  * 렌더링 엔진 차이(Blink vs WebKit), 표준화 미흡

### CS

* 쿠키 vs 세션 ✅

  * 쿠키: 클라 저장, 노출 위험
  * 세션: 서버 저장, 안전, 서버 부하

* HTML5 특징 ❎

  * 시맨틱 태그, 멀티미디어, 오프라인 저장소

* JS vs TS ✅

  * JS: 동적 타입
  * TS: 정적 타입, 안정성

* 브라우저 렌더링 결과 차이 ❎

  * 엔진 차이, CSS 구현 차이

* 동기/비동기 ✅

  * 위와 동일

* SPA vs SSR ✅

  * SPA: CSR, 빠른 전환, 초기 느림, SEO 약함
  * SSR: 초기 빠름, SEO 강점, 서버 부하

---

## E 기업 (대면)

### JS

* ES6 가장 많이 쓰는 기능 ✅

  * 화살표 함수, let/const, 구조 분해, async/await

* 변수 선언 ✅

  * var, let, const

* 이벤트 루프 ✅

  * 위와 동일

* 큐 종류 ✅

  * 태스크 큐 vs 마이크로태스크 큐

* mutable vs immutable ✅

  * mutable: 참조 변경 가능 (객체, 배열)
  * immutable: 값 불변 (원시값)

* var vs let/const ✅

  * var: 함수 스코프, 호이스팅, 재선언
  * let/const: 블록 스코프, TDZ

* 호이스팅 차이 ✅

  * var: undefined 초기화
  * let/const: TDZ, 선언 전 접근 불가

### React

* 리액트를 왜 사용하나요? ✅

  * 컴포넌트 기반, Virtual DOM, 생태계 풍부

* Virtual DOM ✅

  * 메모리에서 diff → 실제 DOM 최소 변경

* setState 동기/비동기 ✅

  * 비동기(batch 처리), 상황 따라 다름

* useMemo vs useCallback ✅

  * useMemo: 값 메모, useCallback: 함수 메모

* 리듀서 불변성 ❎

  * 얕은 복사로 state 변경 감지

* 리덕스 원칙 ✅

  * 단일 스토어, 읽기 전용, 순수 리듀서

* Flux 패턴 ❎

  * 단방향 데이터 흐름 (Action→Dispatcher→Store→View)

* Thunk vs Saga ✅

  * Thunk: 함수 반환, 단순 비동기
  * Saga: Generator 기반, 복잡 흐름 제어

* Redux Toolkit 미사용 이유 ✅

  * 팀 표준/호환성 고려, 직접 제어

### 기타

* 위에서 A를 하라 하면?

  * 근거 설명, 대안 제시, 그래도 지시 따르면 리스크 공유

* 백엔드 협업 경험?

  * Swagger, Postman, Notion, Slack

* 디자이너 협업 경험?

  * Figma, Storybook, 시안 차이 조율

---

## F 기업 (대면)

### JS

* 호이스팅

  * 선언이 스코프 최상단으로

* 변수/함수 호이스팅 차이

  * 함수 선언 전체 호이스팅
  * 변수는 선언만, 초기화 X

* var vs let/const 호이스팅

  * var: undefined
  * let/const: TDZ

* Deep vs Shallow Copy

  * Shallow: 1레벨 복사, 참조 공유
  * Deep: 중첩까지 복사

* 클로저

  * 외부 스코프 참조, 은닉·상태 유지

* 동기/비동기

  * 위와 동일

* 에러 처리 이유

  * 서비스 중단 방지, 예외 흐름 제어

### CS

* 쿠키 vs 세션

  * 위와 동일

### React

* 훅 함수 경험

  * useState, useEffect, useMemo, useCallback, useRef

* 함수형 vs 클래스형

  * 함수형: 훅 기반, 코드 간결
  * 클래스형: 라이프사이클 메서드

* 라이프사이클 비교

  * componentDidMount ↔ useEffect
  * getSnapshotBeforeUpdate ↔ useLayoutEffect

* useLayoutEffect

  * DOM 계산·동기 반영

* useEffect vs useLayoutEffect

  * useEffect: 비동기, 렌더 후
  * useLayoutEffect: 동기, 페인트 전

### CSS

* 반응형 단위

  * %, vw/vh, rem/em, media query

* CSS 선택자

  * 요소, 클래스, ID, 속성, 자식, 인접

* CSS 우선 순위

  * 인라인 > ID > 클래스 > 요소

* id vs class

  * id: 유일, 높은 우선순위
  * class: 다수 적용, 재사용


## D 기업

### CS/웹 전반

* 브라우저에 도메인 입력 → 무슨 일?

  * DNS 조회 → IP 변환 → HTTP 요청 → 서버 응답 → 렌더링

* 브라우저 렌더링 과정

  * HTML → DOM, CSS → CSSOM, 결합 → Render Tree, Layout, Paint

* OSI 7계층

  * 물리, 데이터링크, 네트워크, 전송, 세션, 표현, 응용

* 객체지향 특징 + 추상화

  * 캡슐화, 상속, 다형성, 추상화 = 본질만 모델링

* SOLID 원칙

  * SRP, OCP, LSP, ISP, DIP

* DFS vs BFS

  * DFS: 깊이 우선, 스택/재귀
  * BFS: 너비 우선, 큐

* 박스 모델

  * 콘텐츠, 패딩, 보더, 마진

* Cascading & 선택자 우선순위

  * 인라인 > ID > 클래스/속성 > 요소

* Z-index & 쌓임맥락

  * z-index 값 비교, position 속성 → 새로운 stacking context 생성

* 리렌더링 조건 4가지

  * state 변경, props 변경, 부모 리렌더, 강제 렌더

---

## E 기업 (스타트업)

* 코플릭스 프로젝트 설명

  * 추천 이력서 페이지(SSG), 유튜브 파싱·추천 배너(SSR), 로컬스토리지 상태 관리

* 왜 로컬스토리지?

  * 간단 저장, 세션 간 유지, 서버 부하 X

* 항목 초과 시 대안?

  * IndexedDB, 서버 DB, pagination, 캐싱 전략

---

## I 기업 (중견)

* 코드리뷰 경험

  * 리뷰: 가독성, 컨벤션, 구조 개선
  * 피드백: 불필요 복잡성, 성능 개선

* RTL vs Jest

  * Jest: 단위 테스트 러너, assertion
  * RTL: DOM 중심 렌더링/유저 이벤트 시뮬레이션
  * 같이: Jest 실행기 + RTL 렌더링

* 이직 이유 & 회사 이해도

  * 더 나은 성장/안정 환경, 제품 방향 조사

### CS/JS

* 비동기 vs 동기

  * 위와 동일

* await 반환

  * 프로미스 결과(resolve 값), 예외 시 reject throw

* preventDefault vs stopPropagation

  * preventDefault: 기본 동작 방지
  * stopPropagation: 이벤트 버블링 중단

* 비동기 동작 방식

  * 이벤트 루프, 태스크 큐/마이크로태스크

---

## I 기업 (스타트업, 5인 미만)

* 가까운 마커 제거 시간복잡도

  * 선형 탐색 O(n), 정렬 O(n log n), 공간분할 구조 적용 시 개선

* 단방향 vs 양방향 바인딩

  * 단방향: 데이터 → UI, React 방식
  * 양방향: 데이터 ↔ UI, Angular/ngModel

---

## I 기업 (20인)

* 비동기 동작 원리

  * 이벤트 루프, 콜스택, 태스크 큐

* 이력서 프로젝트 질문

  * (자신의 포폴 설명 준비)

---

## I 기업 (200인)

* var/let/const

  * var: 함수 스코프, 호이스팅
  * let/const: 블록 스코프, TDZ

* CSR vs SSR 차이/장단

  * CSR: 초기 느림, 전환 빠름, SEO 약
  * SSR: 초기 빠름, SEO 강, 서버 부하

* React를 왜 쓰는지, 어려웠던 점

  * 컴포넌트화, Virtual DOM, 생태계
  * 어려움: 상태 관리, 성능 최적화, 하이드레이션

* state vs props

  * state: 내부 관리, 변경 가능
  * props: 외부 전달, 읽기 전용

* 프로젝트 어려움

  * DICOM 업로드, Vite 번들 최적화, DDS 구축 등 구체 사례

---

## I 기업 (50인)

* CSR vs SSR 차이 및 장단

  * 위와 동일

* TypeScript 장점

  * 정적 타입, IDE 지원, 리팩터링 안정

* Interface vs Type

  * interface: 확장 용이, 객체 중심
  * type: 유니온/교차, 복잡 타입


