# 구성

- [IFrame 연동](./react-portal#iframe-연동)
- [중요](./네이티브-앱-연동-관련#중요)

---

# IFrame 연동

- 화면을 구성하는 react 컴포넌트에 다음과 같은 이유들로 인해 iframe tag 를 사용하는 경우 `react SDK` 와 하나의 세션으로 트래킹 방법을 설명합니다.
  - HTML 마크업 최적화([Excessive DOM](https://developer.chrome.com/docs/lighthouse/performance/dom-size?hl=ko))
  - 완전 독립된 컨텐츠
- ACE COUNTER 분석 시스템은 `react SDK in 부모 page <-> iframe <-> react SDK in iframe page`로 트래킹 코드를 연결해 하나의 세션으로 판단합니다.
  - 부모 페이지에서 연동에 필요한 준비가 되어 있지 않거나, iframe 내부의 react SDK가 트래킹 코드를 전달받지 못할 경우 새로운 세션으로 데이터 전송을 유지합니다.
- react 환경에서 IFrame 사용방법 2가지에 대해 설명합니다.
  - [외부 컨텐츠 삽입](./외부-컨텐츠-삽입)
  - React portal

```typescript
function App() {
  return (
    <div className='App'>
      <h3>Iframes in React</h3>
      <iframe src='https://platform.twitter.com/widgets/tweet_button.html'></iframe>
    </div>
  )
}

export default App
```

## 중요

- IFrame 에서 사용하는 `도메인 주소`가 부모 페이지와 다를 경우 `서비스 정보수정으로 추가하셔야합니다.`
  - **에이스카운터 통계 화면 > 서비스관리(오른쪽 상단) > 서비스정보수정** 에 도메인주소를 애플리케이션 ID에 추가
  - http, https 를 뺀 도메인 주소만 입력합니다.
    - 예시
      - `com.acecounter.aceappplus`
      - `vklog.loginside.co.kr`
  - 도메인 주소가 여러개인경우 공백 없이 `,`로 구분해 추가합니다.
    - 예시
      - `com.acecounter.aceappplus,www.acecounter.com,vklog.loginside.co.kr`
