# 구성

- [IFrame 연동](./IFrame-연동-관련#iframe-연동)

---

# IFrame 연동

- 화면을 구성하는 react 컴포넌트에서 다음과 같은 이유들로 `<iframe>` 태그를 사용하는 경우 하나의 세션으로 트래킹 방법을 설명합니다.
  - HTML 마크업 최적화([Excessive DOM](https://developer.chrome.com/docs/lighthouse/performance/dom-size?hl=ko))
  - 완전 독립된 컨텐츠
- react 환경에서 `<iframe>` 사용방법 2가지로 나누어 연동방법을 설명합니다.
  - [외부 컨텐츠 삽입, <iframe src='...'></iframe>](./외부-컨텐츠-삽입)
  - [React portal, \<CustomIframe\>...\</CustomIframe\>](./react-portal)
