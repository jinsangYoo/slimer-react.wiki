# 구성

- [네이티브 WebView 연동 설정](./네이티브-android-연동#네이티브-webview-연동-설정)
- [연동 순서](./네이티브-android-연동#연동-순서)
- [중요](./네이티브-android-연동#중요)

---

# 네이티브 WebView 연동 설정

- **Android** 에서는 다음 기술을 이용해서 react SDK 자바스크립트 코드와 연동합니다.
  - [addJavascriptInterface()](https://developer.android.com/guide/webapps/webview?hl=ko#BindingJavaScript)
  - [Window.postMessage()](https://developer.mozilla.org/ko/docs/Web/API/Window/postMessage)
- WebView 를 통해 react SDK와 소통하기 위해서 아래 `상수`를 사용합니다.

  - `ace_and_interface`: react SDK 내부에서 `window.ace_and_interface.getKey()`와 같이 사용합니다.

### 연동 순서

1. [네이티브 Android SDK](https://github.com/nhn/acecounter.sdk.android/wiki/SDK-%EC%84%A4%EC%B9%98-%EA%B0%80%EC%9D%B4%EB%93%9C) 가 설치되어 있어야만 합니다.
2. WebView 생성시 `AceWebViewInterface` 인스턴스를 결합합니다.
3. 결합된 `AceWebViewInterface` 인스턴스는 자바스크립트가 클래스 액세스를 위해 호출할 수 있는 인터페이스 이름에 전달됩니다.

- `webView.addJavascriptInterface(new AceWebViewInterface(), ACEPublicStaticConfig.INTERFACE_ACSDK_NAME);` 와 같이 결합합니다.
- `webView` 에서 실행되는 자바스크립트에 `AceWebViewInterface` 클래스를 결합하고 인터페이스에 `ACEPublicStaticConfig.INTERFACE_ACSDK_NAME` 상수로 이름을 지정합니다.
  - ACEPublicStaticConfig.INTERFACE_ACSDK_NAME: `ace_and_interface`

4. 이제 react SDK가 포함된 웹 애플리케이션은 `AceWebViewInterface` 클래스에 액세스할 수 있습니다.
5. react SDK 초기화시 `AceWebViewInterface` 클래스에 액세스해 `window.postMessage(...)` 로 react SDK에 전달합니다.
6. `window.postMessage(...)`를 react SDK에서 수신하기 위해 react 웹 사이트의 루트 컴포넌트에서 [ACS.handleMessage](./외부-컨텐츠-삽입#acshandlemessage)를 추가합니다.

```java
// in HybridActivity.java

import com.acecounter.ace.common.config.ACEPublicStaticConfig;
import com.acecounter.ace.webview.AceWebViewInterface;

public class HybridActivity extends AppCompatActivity {
  @Override
  protected void onCreate(@Nullable Bundle savedInstanceState) {
      super.onCreate(savedInstanceState);
      setContentView(R.layout.activity_hybrid);

      WebView webView = findViewById(R.id.webView);
      webView.getSettings().setJavaScriptEnabled(true);

      webView.addJavascriptInterface(new AceWebViewInterface(),
                                      ACEPublicStaticConfig.INTERFACE_ACSDK_NAME);

      webView.setWebViewClient(new WebViewClient());
      webView.setWebChromeClient(new WebChromeClient());
      webView.loadUrl("YOUR_WEBSITE_URL");
  }
}
```

## 중요

- 위 예제는 react SDK 와 연동에 필요한 최소한의 코드만 작성했습니다.
- **네이티브 Android SDK 버전별 제약사항**
  - Android SDK `02.08.01` 이하에서는 iOS와 달리 react SDK 연동 후 페이지 뷰를 전송할 수 있는 기능이 없습니다.
    - Android SDK 차기 버전에서 지원 예정입니다.
- 연동실패시 WebView 안의 세션은 네이티브 SDK로부터 트래킹 경로가 이어지지 않습니다.
  - react SDK 초기화에서 사용한 `GCODE`로 새 세션이 유지됩니다.
- WebView 에서 사용하는 `도메인 주소`를 `서비스 정보수정으로 추가하셔야합니다.`
  - **에이스카운터 통계 화면 > 서비스관리(오른쪽 상단) > 서비스정보수정** 에 도메인주소를 애플리케이션 ID에 추가
  - http, https 를 뺀 도메인 주소만 입력합니다.
    - 예시
      - `com.acecounter.android.acetmtest`
      - `vklog.loginside.co.kr`
  - 도메인 주소가 여러개인경우 공백 없이 `,`로 구분해 추가합니다.
    - 예시
      - `com.acecounter.android.acetmtest,www.acecounter.com,vklog.loginside.co.kr`
