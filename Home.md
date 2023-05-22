- ACE COUNTER 서버로 로그 전송을 목적으로 하는 SDK 입니다.
- [npm](https://www.npmjs.com/) 에서 MIT 라이센스로 제공하는 패키지를 활용해 typescript 로 제작된 library 입니다.
  - 이후 가이드에서는 library 를 SDK 로 통칭합니다.

## 사용 가능 환경

- reactjs 를 CSR(client-side rendering)로 사용하는 웹사이트 또는 reactjs with nextjs
- **네트워크 연결 필수**(오프라인 사용 불가)
  - SDK 초기화와 API 사용시 NHN DATA 서버와 통신합니다.
- CJS(CommonJS), ESM(ECMAScript Modules) 모듈 시스템을 지원합니다.

## 네트워크 방화벽 설정(필수)

- 다음 도메인에 대해 양방향 통신이 가능해야 합니다.
  - https://policy.acecounter.com
  - https://gmb.acecounter.com/mac
  - https://cr.acecounter.com/Mobile
