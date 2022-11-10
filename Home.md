- ACE Counter 분석시스템으로 로그 전송을 목적으로 하는 SDK 입니다.
- [npm](https://www.npmjs.com/) 에서 MIT 라이센스로 제공하는 패키지를 활용해 typescript 로 제작된 library 입니다.
  - 이후 가이드에서는 library 를 SDK 로 통칭합니다.

## 사용 가능 환경

- react-native
- **네트워크 연결 필수**(오프라인 사용 불가)

## SDK 내부에서 사용하는 패키지(dependencies)
- "[@react-native-async-storage/async-storage](https://www.npmjs.com/package/@react-native-async-storage/async-storage)": "^1.17.5"
- "[@react-native-community/netinfo](https://www.npmjs.com/package/@react-native-community/netinfo)": "^6.0.0",
- "[axios](https://www.npmjs.com/package/axios)": "^0.21.1"
- "[events](https://www.npmjs.com/package/events)": "^3.3.0"
- "[react-native-device-info](https://www.npmjs.com/package/react-native-device-info)": "^8.1.7"

## 방화벽 설정(필수)

- 다음 도메인에 대해 양방향 통신이 가능해야 합니다.
  - https://policy.acecounter.com
  - https://gmb.acecounter.com/mac
  - https://cr.acecounter.com/Mobile
