# 구성

- [네이티브 SDK 연동](./네이티브앱-연동-관련#네이티브-sdk-연동)
- [API 가이드](./네이티브앱-연동-관련#api-가이드)
  - [getKey()](./네이티브앱-연동-관련#getKey)
  - [getDevice()](./네이티브앱-연동-관련#getDevice)
  - [getTS()](./네이티브앱-연동-관련#getTS)

---

# 네이티브 SDK 연동

- 네이티브 모바일 앱에 설치된 `네이티브 ACE COUNTER SDK` 와 하나의 세션으로 트래킹 방법을 설명합니다.
  - [iOS 네이티브 SDK 설치 가이드](https://github.com/nhn/acecounter.sdk.ios/wiki/SDK-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C)
  - [Android 네이티브 SDK 설치 가이드](https://github.com/nhn/acecounter.sdk.android/wiki/SDK-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C)
- ACE COUNTER 분석 시스템은 `네이티브 SDK -> (트래킹 코드) -> react SDK`로 트래킹 코드를 연결해 하나의 세션으로 판단합니다.
  - 연동에 필요한 네이티브 환경이 되어 있지 않거나, 트래킹 코드를 react SDK가 전달받지 못할 경우 새로운 세션으로 데이터 전송을 유지합니다.
- react SDK [초기화](./API-초기화#sdk-초기화-하기) 후 다음 조건이 만족할때 네이티브 SDK와 연동을 시도합니다.
  - [초기화](./API-초기화#sdk-초기화-하기)하는 위치가 최상단 window 인 경우
  - 네이티브 웹뷰 핸들러가 존재하는 경우
    - iOS: `window.webkit.messageHandlers.ace_message_handler`
    - Android: `window.ace_and_interface`, [(관련 가이드)](https://github.com/nhn/acecounter.sdk.android/wiki/%EC%9B%B9%EC%95%B1-%EA%B4%80%EB%A0%A8#%EC%98%88%EC%A0%9C%EC%BD%94%EB%93%9C)
- 네이티브 앱에서 Webview를 이용해 react SDK와 연동하기 위해서는 추가로 네이티브 설정이 필요합니다.
  - [iOS](./네이티브앱-ios-연동)
  - [Android](./네이티브앱-android-연동)
- [ACE WEB SDK](https://github.com/nhn/acecounter.sdk.web/wiki/하이브리드-연동-스크립트-설치#1-공통-함수) 초기화에 필요한 몇가지 정보들은 SDK가 제공하는 API를 사용해 얻을 수 있습니다.
- 다음은 네이티브 코드에서 필요한 정보를 SDK로 얻어 [ACE WEB SDK](https://github.com/nhn/acecounter.sdk.web/wiki/하이브리드-연동-스크립트-설치#1-공통-함수) 를 초기화하는 예제입니다.

```js
import ReactNativeIdfaAaid, {
  AdvertisingInfoResponse,
} from '@sparkfabrik/react-native-idfa-aaid'
import { ACS } from 'acecounter.sdk.react-native'

type WebViewProps = {
  uri: string
  method?: string
}

export default function WebviewForAPI() {
  const defaultWebviewURL = useMemo(() => {
    return { uri: 'https://www.acecounter.com', method: 'get' }
  }, [])
  const [url, setUrl] = useState<WebViewProps>(defaultWebviewURL)
  const [isAdTrackingEnabled, setIsAdTrackingEnabled] = useState<boolean>(false)
  const [idfa, setIdfa] = useState<string | null>()
  const refForWebview = useRef<WebView | null>(null)

  useEffect(() => {
    ReactNativeIdfaAaid.getAdvertisingInfo()
      .then((res: AdvertisingInfoResponse) => {
        setIsAdTrackingEnabled(!res.isAdTrackingLimited)
        return !res.isAdTrackingLimited ? setIdfa(res.id) : setIdfa(null)
      })
      .catch((err) => {
        console.log(err)
        setIsAdTrackingEnabled(false)
        return setIdfa(null)
      })
  }, [])

  const injectionJavascriptToWebview = useCallback(() => {
    refForWebview.current?.injectJavaScript(
      `_AceAPP('${ACS.getKey()}', '${ACS.getDevice()}', '${ACS.getTS()}', '${idfa}', ${isAdTrackingEnabled});`
    )
  }, [idfa])

  return (
    <SafeAreaView>
      <View>
        <View>
          <TouchableView notification onPress={injectionJavascriptToWebview}>
            <Text>Injection javascript to webview</Text>
          </TouchableView>
        </View>
        <WebView ref={refForWebview} originWhitelist={['*']} source={url} />
      </View>
    </SafeAreaView>
  )
}
```

## 중요

- `_AceAPP` 자바스크립트 함수에 대한 상세한 설명은 [WEB SDK 가이드](https://github.com/nhn/acecounter.sdk.web/wiki/%ED%95%98%EC%9D%B4%EB%B8%8C%EB%A6%AC%EB%93%9C-%EC%97%B0%EB%8F%99-%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%84%A4%EC%B9%98#1-%EA%B3%B5%ED%86%B5-%ED%95%A8%EC%88%98)를 참조하세요.
- **광고 식별자 또는 앱 추적이 비활성화/제한 되더라도 로그 수집에 영향은 없습니다.**
  - 사용자 거부시 광고 식별자에 대해 `00000000-0000-0000-0000-000000000000` 으로 대체 됩니다.
- 사용하시는 오픈소스 도구의 광고 추적 허용 여부 API 문서 확인바랍니다.
  - 활성화 true/false 또는 제한 true/false 와 같이 알려줄 수도 있습니다.
  - `_AceAPP` 의 파라미터 `isAdTrackingEnabled` 는 **광고 추적 허용 true/false** 입니다.
- 웹뷰에서 사용하는 `도메인 주소`를 `서비스 정보수정으로 추가하셔야합니다.`
  - 에이스카운터 통계 화면 > 서비스관리(오른쪽 상단) > 서비스정보수정 > 웹뷰에서 접속할 도메인주소를 애플리케이션 ID에 추가
  - http, https 를 뺀 도메인 주소만 입력합니다.
    - 예시
      - `www.acecounter.com`
      - `vklog.loginside.co.kr`
  - 도메인 주소가 여러개인경우 공백 없이 `,`로 구분해 추가합니다.
    - 예시
      - `www.acecounter.com,vklog.loginside.co.kr`
  - 에이스카운터 WEB SDK 가 해당 웹사이트에 설치가 되어 있어야만 합니다.

![webview_add_domain_aos](./assets/webview_add_domain_aos.png)

![webview_add_domain_ios](./assets/webview_add_domain_ios.png)

---

# API 가이드

## getKey

- SDK 초기화시 사용자가 입력한 GCODE

### 메서드

```js
public static getKey(): string;
```

## getDevice

- 단말기 명

### 메서드

```js
public static getDevice(): string;
```

## getTS

- SDK 내부 설정값

### 메서드

```js
public static getTS(): string;
```
