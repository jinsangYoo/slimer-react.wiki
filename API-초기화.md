# 구성

- [SDK 초기화 하기](./API-초기화#sdk-초기화-하기)
- API 가이드
  - [configure](./API-초기화#configure)

---

# SDK 초기화 하기

- App.tsx 에서 `초기화`하기:
- `YOUR_ACECOUNTER_GCODE` 는 [에이스카운터](https://www.acecounter.com)에서 **안드로이드/아이폰 모바일 앱 서비스로 할당 받은 GCODE를** `string` 타입으로 입력하시면 됩니다.
  - `Platform.OS` 에 따라 GCODE를 선택할 수 있도록 합니다.

### App.tsx 또는 App root components에 **SDK 초기화 함수 삽입**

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

---

# API 가이드

### configure

- AceConfiguration 클래스를 이용해 SDK를 초기화(필수)
- SDK 초기화 결과 및 초기화 후 실행할 callback 명령문을 사용자가 작성할수 있습니다.

### 메서드

```typescript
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

1. 정상적으로 ACE 서버와 통신 완료한 경우

| key                       | value                                       | type       | remark                                                      |
| ------------------------- | ------------------------------------------- | ---------- | ----------------------------------------------------------- |
| taskHash                  | 13833916638345                              | String     | SDK debug를 위한 값                                         |
| code                      | 200                                         | int        | 결과코드                                                    |
| message                   | done                                        | String     | 결과 메세지                                                 |
| apiName                   | Policy                                      | String     | api 명                                                      |
| response                  |                                             | object     | config 서브 key 들의 상위                                   |
| config                    | {}                                          | object     | 추후 공개                                                   |

</details>

<details><summary>

##### 초기화 실패

</summary>

1. 이미 초기화 된 경우

- 대처법: 앱 실행시 SDK 초기화를 2회 이상하고 있지 않은지 확인합니다.

| key      | value                                      | type   | remark              |
| -------- | ------------------------------------------ | ------ | ------------------- |
| taskHash | 0000                                       | String | SDK debug를 위한 값 |
| code     | 1000                                       | int    | 결과코드            |
| result   | fail                                       | String | 결과 성공 여부      |
| message  | Already init SDK.                          | String | 결과 메세지         |
| apiName  | init                                       | String | api 명              |

2. SDK 초기화 파라미터 유효성 검사 통과 실패

- 대처법
  - `AceConfiguration.init(...)` 에 전달한 파라미터 값을 확인바랍니다.

| key      | value                                      | type   | remark              |
| -------- | ------------------------------------------ | ------ | ------------------- |
| taskHash | 0000                                       | String | SDK debug를 위한 값 |
| code     | 1010                                       | int    | 결과코드            |
| result   | fail                                       | String | 결과 성공 여부      |
| message  | Please check the configuration.            | String | 결과 메세지         |
| apiName  | init                                       | String | api 명              |

3. SDK 작동 과정중 오류 발생

- 대처법
  - 앱 재실행 바랍니다.
  - 진행하신 SDK 초기화 과정과 문제발생 재현경로를 함께 문의 바랍니다.

| key      | value                                     | type   | remark              |
| -------- | ----------------------------------------- | ------ | ------------------- |
| taskHash | 0001                                      | String | SDK debug를 위한 값 |
| code     | 1025                                      | int    | 결과코드            |
| result   | fail                                      | String | 결과 성공 여부      |
| message  | Can not request policy.                   | String | 결과 메세지         |

4. SDK 가 비활성화 된 경우

- 대처법
  - 정책 정보를 얻는 과정에서 SDK 비활성화가 확인된 경우
  - 아직 초기화를 안했거나, 초기화 중일 경우 비활성화 결과를 확인 할 수 있습니다.
    - 초기화 중인 경우 초기화가 정상적으로 완료된 경우 API 사용 순서에 따라 실행되며, 추가로 결과를 회신해주지 않습니다.
  - 반복적으로 실패하는 경우 앱 재실행 바랍니다.

| key      | value                                      | type   | remark              |
| -------- | ------------------------------------------ | ------ | ------------------- |
| taskHash | 1000::0006                                 | String | SDK debug를 위한 값 |
| code     | 1031                                       | int    | 결과코드            |
| result   | fail                                       | String | 결과 성공 여부      |
| message  | Not found policy information.              | String | 결과 메세지          |

5. ACE 서버와 통신시 네트워크 오류

- 대처법
  - 초기화 과정에 인터넷이 안되는 경우 SDK는 비활성화 됩니다.
  - 단말기가 인터넷 또는 외부 네트워크와 연결이 가능한 상태인지 확인 바랍니다.
  - 앱 재실행 바랍니다.

| key      | value                | type   | remark              |
| -------- | -------------------- | ------ | ------------------- |
| taskHash | 1000                 | String | SDK debug를 위한 값 |
| code     | 1005                 | int    | 결과코드            |
| result   | fail                 | String | 결과 성공 여부      |
| message  | 네트워크 실패 메세지 | String | 결과 메세지         |
| apiName  | Policy               | String | api 명              |

</details>

</details>

### 예제코드

```typescript
ACS.configure(
      _config,
      (error?: object, innerResult?: ACEResponseToCaller) => {
        if (error) {
          console.log('SDK CB 초기화::in error!!')
          console.log(`error: ${error}`)
          console.log('innerResult: ' + JSON.stringify(innerResult))
        } else if (innerResult) {
          console.log('SDK CB 초기화::in innerResult!!')
          console.log('innerResult: ' + JSON.stringify(innerResult))
          console.log(
            'ACS.getDetail(): ' + JSON.stringify(ACS.getDetail()),
          )
        } else {
          console.log('SDK CB 초기화::finally!!')
          console.log('error and innerResult is undefined.')
        }
      },
    )
```
