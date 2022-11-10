# 구성

- [SDK 설치방법](./SDK-설치-가이드#sdk-설치방법)
- [SDK 초기화 하기](./SDK-설치-가이드#sdk-초기화-하기)

---

## SDK 설치방법

- npm 을 이용한 설치:

```bash
npm install --save ace.sdk.react-native
```

- yarn 을 이용한 설치:

```bash
yarn add ace.sdk.react-native
```

- package.json 에 추가하여 설치:

```json
 "dependencies": {
    ...(중략)...
    "ace.sdk.react-native": "^0.0.1",
  }
```

* package.json 추가 후 터미널을 이용해 앱 프로젝트 root 폴더위치에서 `npm install` 실행

---

## SDK 의존성에 따른 함께 설치해야할 플러그인 목록

- 아래와 같은 오류발생시 SDK 내부에서 사용중인 플러그인을 함께 설치 해주세요
  - `Error: [@RNC/AsyncStorage]: NativeModule: AsyncStorage is null.`
  - `Error: react-native-device-info: NativeModule.RNDeviceInfo is null. To fix this issue try these steps:`
  - `@react-native-community/netinfo: NativeModule.RNCNetInfo is null. To fix this issue try these steps:`

```json
"@react-native-async-storage/async-storage": "^1.16.1",
"react-native-device-info": "^8.4.9",
"@react-native-community/netinfo": "^8.0.0"
```

---

## SDK 초기화 하기

```typescript
import {
  AceConfiguration,
  ACParams,
  ACS,
  ACEResponseToCaller,
  ACProduct,
  ACEGender,
  ACEMaritalStatus,
} from 'ace.sdk.react-native'
```

- App.tsx 에서 `초기화`하기:
- `YOUR_ACECOUNTER_GCODE` 는 [에이스카운터](https://www.acecounter.com)에서 **안드로이드/아이폰 모바일 앱 서비스로 할당 받은 GCODE를** `string` 타입으로 입력하시면 됩니다.
  - `Platform.OS` 에 따라 GCODE를 선택할 수 있도록 합니다.

```typescript
const App = () => {
  useLayoutEffect(() => {
    const _config = AceConfiguration.init('YOUR_ACECOUNTER_GCODE')
    ACS.configure(_config)
      .then(response => {
        console.log('SDK Promise 초기화::in then!!')
        console.log('response: ' + JSON.stringify(response))
        console.log(
          'ACS.getDetail(): ' + JSON.stringify(ACS.getDetail()),
        )
      })
      .catch(err => {
        console.log('SDK Promise 초기화::in reject!!')
        console.log('err: ' + JSON.stringify(err))
      })
  }, [])
```
