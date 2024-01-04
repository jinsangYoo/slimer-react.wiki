# 구성

- [SDK 초기화 하기](./API-초기화#sdk-초기화-하기)
- API 가이드
  - [AceConfiguration](./API-초기화#aceconfiguration)
  - [configure](./API-초기화#configure)

---

# SDK 초기화 하기

- **루트 컴포넌트**에서 `초기화`하기:
  - React.js 의 경우 `src/App.tsx` 또는 `src/App.js`
  - Next.js 의 경우 `pages/_app.tsx` 또는 `pages/_app.js`
- `YOUR_ACECOUNTER_GCODE` 는 [에이스카운터](https://www.acecounter.com)에서 **웹 서비스로 할당 받은 GCODE를** `string` 타입으로 입력하시면 됩니다.

```js
import {
  AceConfiguration,
  ACParams,
  ACS,
  ACEResponseToCaller,
  ACProduct,
  ACEGender,
  ACEMaritalStatus,
} from '@jinsang/slimer-react'
```

### 루트 컴포넌트에 **SDK 초기화 함수 삽입**

```ts
export default function App({ Component, pageProps }: AppProps) {
  useEffect(() => {
    const _config = AceConfiguration.init('YOUR_ACECOUNTER_GCODE')
    ACS.configure(_config)
      .then((response) => {
        console.log('SDK Promise 초기화::in then!!')
        console.log('response: ' + JSON.stringify(response))
        console.log('ACS.getDetail(): ' + JSON.stringify(ACS.getDetail()))
      })
      .catch((err) => {
        console.log('SDK Promise 초기화::in reject!!')
        console.log('error: ' + (error as Error).message)
      })
  }, [])

  return <Component {...pageProps} />
}
```

---

# API 가이드

### AceConfiguration

- SDK 초기화시 필수, 선택 기능 설정

### 메서드

```js
export type AceConfiguration = {
  key: string
  platform?: ACEPlatform
  debug?: boolean
  enablePrivacyPolicy?: boolean
}

init: (
  key: string,
  type?: ACEPlatform,
  debug?: boolean,
  enablePrivacyPolicy?: boolean,
) => AceConfiguration
```

### 매개변수

- key: NHN DATA 에이스카운터에서 서비스 추가 후 발급받은 GCODE (필수)
- platform: default 로 `ACONE` 입니다. (선택)
  - 에이스카운터 제품 이용을 의미합니다.
- debug: default 로 `true` 입니다. (선택)
  - `true` 일 경우, SDK API 를 사용하면서 debug 목적의 NHN DATA 에이스카운터 서버로 전송하는 URL 등의 로그를 브라우져의 console 에 표시합니다.
  - `false` 일 경우, SDK API 를 사용하면서 최소한의 로그를 브라우져의 console 에 표시합니다.
- enablePrivacyPolicy: default 로 `false` 입니다. (선택)
  - `true` 일 경우, [로그인/회원가입/탈퇴](./로그인-관련) API 이용시 USER ID를 `undefined_member` 문구로 대체해 NHN DATA 에이스카운터 서버로 전송합니다.
  - `false` 일 경우, `ACParams` 객체의 `userId` 프로퍼티에 대입한 문자열을 NHN DATA 에이스카운터 서버로 전송합니다.
  - 참고: [회원 ID별 분석 신청](https://github.com/nhn/acecounter.sdk.web/wiki/%ED%9A%8C%EC%9B%90-%EB%B6%84%EC%84%9D-%ED%99%98%EA%B2%BD-%EB%B3%80%EC%88%98-%EC%84%A4%EC%B9%98#4-%ED%9A%8C%EC%9B%90-id%EB%B3%84-%EB%B6%84%EC%84%9D-%EC%8B%A0%EC%B2%AD)

### 예제코드

```js
const App = () => {
  useEffect(() => {
    const _config = AceConfiguration.init('YOUR_ACECOUNTER_GCODE')
    _config.debug = true
    _config.enablePrivacyPolicy = false
    ACS.configure(
      _config,
      (error?: object, innerResult?: ACEResponseToCaller) => {
        if (error) {
          console.log('SDK CB 초기화::in error!!')
          console.log('error: ' + (error as Error).message)
        } else if (innerResult) {
          console.log('SDK CB 초기화::in innerResult!!')
          console.log('innerResult: ' + JSON.stringify(innerResult))
          console.log('ACS.getDetail(): ' + JSON.stringify(ACS.getDetail()))
        } else {
          console.log('SDK CB 초기화::finally!!')
          console.log('error and innerResult is undefined.')
        }
      }
    )
  }, [])
}
```

### configure

- AceConfiguration 클래스를 이용해 SDK를 초기화(필수)
- SDK 초기화 결과 및 초기화 후 실행할 callback 명령문을 사용자가 작성할수 있습니다.

### 메서드

```js
static configure(value: AceConfiguration, callback: (error?: Error, result?: ACEResponseToCaller) => void): void;
static configure(value: AceConfiguration): Promise<ACEResponseToCaller>;
```

### 매개변수

- value: AceConfiguration.init() 로 생성된 AceConfiguration 객체(필수)
- Error: SDK 초기화 실패시, error 파라미터에 간략한 실패 정보 포함 (선택, undefined 가능)
- ACEResponseToCaller: SDK 초기화 성공/실패시, results 파라미터에 API 사용 결과와 관련된 정보 포함 (선택, undefined 가능)

<details><summary>

### callback 파라미터 result 정보

</summary>

<details><summary>

##### 초기화 성공

</summary>

1. 정상적으로 ACE COUNTER 서버와 통신 완료한 경우

| key      | value          | type   | remark                    |
| -------- | -------------- | ------ | ------------------------- |
| taskHash | 13833916638345 | String | SDK debug를 위한 값       |
| code     | 200            | int    | 결과코드                  |
| message  | done           | String | 결과 메세지               |
| apiName  | Policy         | String | api 명                    |
| response |                | object | config 서브 key 들의 상위 |
| config   | {}             | object | 추후 공개                 |

</details>

<details><summary>

##### 초기화 실패

</summary>

1. 이미 초기화 된 경우

- 대처법: 앱 실행시 SDK 초기화를 2회 이상하고 있지 않은지 확인합니다.

| key      | value             | type   | remark              |
| -------- | ----------------- | ------ | ------------------- |
| taskHash | 0000              | String | SDK debug를 위한 값 |
| code     | 1000              | int    | 결과코드            |
| result   | fail              | String | 결과 성공 여부      |
| message  | Already init SDK. | String | 결과 메세지         |
| apiName  | init              | String | api 명              |

2. SDK 초기화 파라미터 유효성 검사 통과 실패

- 대처법
  - `AceConfiguration.init(...)` 에 전달한 파라미터 값을 확인바랍니다.

| key      | value                           | type   | remark              |
| -------- | ------------------------------- | ------ | ------------------- |
| taskHash | 0000                            | String | SDK debug를 위한 값 |
| code     | 1010                            | int    | 결과코드            |
| result   | fail                            | String | 결과 성공 여부      |
| message  | Please check the configuration. | String | 결과 메세지         |
| apiName  | init                            | String | api 명              |

3. SDK 작동 과정중 오류 발생

- 대처법
  - 앱 재실행 바랍니다.
  - 진행하신 SDK 초기화 과정과 문제발생 재현경로를 함께 문의 바랍니다.

| key      | value                   | type   | remark              |
| -------- | ----------------------- | ------ | ------------------- |
| taskHash | 0001                    | String | SDK debug를 위한 값 |
| code     | 1025                    | int    | 결과코드            |
| result   | fail                    | String | 결과 성공 여부      |
| message  | Can not request policy. | String | 결과 메세지         |

4. SDK 가 아직 초기화 되지 않았거나 정책 정보를 수신하지 못한 경우

- 대처법
  - 앱 재실행 바랍니다.
  - 진행하신 SDK 초기화 과정과 문제발생 재현경로를 함께 문의 바랍니다.

| key      | value                                                 | type   | remark              |
| -------- | ----------------------------------------------------- | ------ | ------------------- |
| taskHash | 0001::0405                                            | String | SDK debug를 위한 값 |
| code     | 1028                                                  | int    | 결과코드            |
| result   | fail                                                  | String | 결과 성공 여부      |
| message  | Not receive policy for SDK. It will send after init.. | String | 결과 메세지         |

5. SDK 가 비활성화 된 경우 (1)

- 대처법
  - 정책 정보를 얻는 과정에서 SDK 비활성화가 확인된 경우
  - 아직 초기화를 안했거나, 초기화 중일 경우 비활성화 결과를 확인 할 수 있습니다.
    - 초기화 중인 경우 초기화가 정상적으로 완료된 경우 API 사용 순서에 따라 실행되며, 추가로 결과를 회신해주지 않습니다.
  - 반복적으로 실패하는 경우 앱 재실행 바랍니다.

| key      | value                         | type   | remark              |
| -------- | ----------------------------- | ------ | ------------------- |
| taskHash | 1000::0006                    | String | SDK debug를 위한 값 |
| code     | 1031                          | int    | 결과코드            |
| result   | fail                          | String | 결과 성공 여부      |
| message  | Not found policy information. | String | 결과 메세지         |

6. SDK 가 비활성화 된 경우 (2)

- 대처법
  - 정책 정보를 얻는 과정에서 SDK 비활성화가 확인된 경우
  - 아직 초기화를 안했거나, 초기화 중일 경우 비활성화 결과를 확인 할 수 있습니다.
    - 초기화 중인 경우 초기화가 정상적으로 완료된 경우 API 사용 순서에 따라 실행되며, 추가로 결과를 회신해주지 않습니다.
  - 반복적으로 실패하는 경우 앱 재실행 바랍니다.

| key      | value                                               | type   | remark              |
| -------- | --------------------------------------------------- | ------ | ------------------- |
| taskHash | 1000::0406                                          | String | SDK debug를 위한 값 |
| code     | 1030                                                | int    | 결과코드            |
| result   | fail                                                | String | 결과 성공 여부      |
| message  | Disabled by policy of SDK. It will send after init. | String | 결과 메세지         |

7. ACE COUNTER 서버와 통신시 네트워크 오류

- 대처법
  - 초기화 과정에 인터넷이 안되는 경우 SDK는 비활성화 됩니다.
  - 단말기가 인터넷 또는 외부 네트워크와 연결이 가능한 상태인지 확인 바랍니다.
  - 앱 재실행 바랍니다.

| key      | value                                        | type   | remark              |
| -------- | -------------------------------------------- | ------ | ------------------- |
| taskHash | 1000                                         | String | SDK debug를 위한 값 |
| code     | 1005                                         | int    | 결과코드            |
| result   | fail                                         | String | 결과 성공 여부      |
| message  | SDK init step one fail, 네트워크 실패 메세지 | String | 결과 메세지         |
| apiName  | init, 기타 API 네트워크 실패                 | String | api 명              |

8. SDK가 앞서 사용된 API의 처리중인 경우

- 대처법
  - 현재 SDK가 전송중이어서 새롭게 전달된 API 작업을 대기큐에 저장하고 순차 전송될 예정입니다.
  - API 사용 정보를 대기큐에 저장하고 아직 성공과 실패를 알수 없기에 fail callback 호출합니다.
  - 반복적으로 실패하는 경우 앱 재실행 바랍니다.

| key      | value                              | type   | remark              |
| -------- | ---------------------------------- | ------ | ------------------- |
| taskHash | 1000:0409                          | String | SDK debug를 위한 값 |
| code     | 1033                               | int    | 결과코드            |
| result   | fail                               | String | 결과 성공 여부      |
| message  | Too busy. It will send after done. | String | 결과 메세지         |
| apiName  | API 구분값                         | String | api 명              |

</details>

</details>

### 예제코드

```js
ACS.configure(_config, (error?: object, innerResult?: ACEResponseToCaller) => {
  if (error) {
    console.log('error: ' + (error as Error).message)
  } else if (innerResult) {
    console.log('innerResult: ' + JSON.stringify(innerResult))
    console.log('ACS.getDetail(): ' + JSON.stringify(ACS.getDetail()))
  } else {
    console.log('error and innerResult is undefined.')
  }
})
```
