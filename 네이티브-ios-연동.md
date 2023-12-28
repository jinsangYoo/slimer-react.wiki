# 구성

- [네이티브 SDK 연동](./네이티브-앱-연동-관련#네이티브-sdk-연동)
- [API 가이드](./네이티브-앱-연동-관련#api-가이드)
  - [getKey()](./네이티브-앱-연동-관련#getKey)
  - [getDevice()](./네이티브-앱-연동-관련#getDevice)
  - [getTS()](./네이티브-앱-연동-관련#getTS)

---

# 네이티브 Webview 연동 설정

- iOS 에서는 다음 2가지 기술을 이용해서 react SDK 자바스크립트 코드와 연동합니다.
  - [WKUserContentController](https://developer.apple.com/documentation/webkit/wkusercontentcontroller?language=objc)
  - [Window.postMessage()](https://developer.mozilla.org/ko/docs/Web/API/Window/postMessage)
- WebView를 통해 react SDK와 소통하기 위해서 2가지 `상수`를 사용합니다.

  - `ace_message_handler`: react SDK 내부에서 `window.webkit.messageHandlers.ace_message_handler`와 같이 사용합니다.
  - `ACS.loaded`: react SDK 초기화 완료 후 `ace_message_handler.postMessage('ACS.loaded')`와 같이 사용합니다.

### 연동 순서

1. WebView 생성시 `WKUserContentController` 객체에 react SDK와 소통을 위한 `ace_message_handler` 스크립트 메세지 핸들러명을 추가합니다.
2. **스크립트 메세지 핸들러** 처리를 위한 `userContentController:didReceiveScriptMessage:` 딜리게이트 메서드를 구현합니다.

- `WKScriptMessageHandler` 프로토콜이 추가되어 있는지 확인바랍니다.

3. react SDK 는 네이티브 앱과 연동 준비가 됐을때 `ACS.loaded` 메세지를 받습니다.
4. `userContentController:didReceiveScriptMessage:` 딜리게이트 메서드에서 `ACS.loaded`가 message.body 로 전달됐을때 처리를 위한 메서드를 호출합니다.

- 아래 예제에서는 `runScriptForReact` 를 사용했습니다.

5. 4번을 통해 react SDK가 준비됐음을 알수 있습니다.
6. 네이티브 SDK로부터 연동에 필요한 정보를 얻어 react SDK 에 전달합니다.

- 아래 예제의 `_javaScript` 문자열 변수를 참고하세요.
  - `[NSString stringWithFormat:@"window.postMessage({type: 'ACS.injectToReact', payload: {key: '%@', device: '%@', ts: '%@', eventName: '%@'}}, window.location.origin.toString());"];`
    - [[ACSDK getKey]](https://github.com/nhn/acecounter.sdk.ios/wiki/%EC%9B%B9%EC%95%B1-%EA%B4%80%EB%A0%A8#-nsstring--_nonnullgetkey): (필수)
    - [[ACSDK getDevice]](https://github.com/nhn/acecounter.sdk.ios/wiki/%EC%9B%B9%EC%95%B1-%EA%B4%80%EB%A0%A8#-nsstring--_nonnullgetdevice): (필수)
    - [[ACSDK getTS]](https://github.com/nhn/acecounter.sdk.ios/wiki/%EC%9B%B9%EC%95%B1-%EA%B4%80%EB%A0%A8#-nsstring--_nonnullgetts): (필수)
    - eventName: (선택) 연동 후 페이지뷰 전송을 원하실 경우 분석시스템에서 확인할 title, 없을 경우 연동 후 페이지뷰를 전송하지 않습니다.

```objc
// in WKWebViewController.m

#import <WebKit/WebKit.h>
#import <ACE/ACSDK.h>

NSString * __strong ScriptMessageHandlerNameForReactSDK = @"ace_message_handler";
NSString * __strong ScriptMessageHandlerBodyLoadedForReactSDK = @"ACS.loaded";

@interface WKWebViewController () <WKScriptMessageHandler, WKNavigationDelegate>
@property (nonatomic, strong) WKWebView *webView;
@end

@implementation WKWebViewController
@synthesize webView;

- (void)viewDidLoad {
  [super viewDidLoad];

  NSURL *nsurl = [NSURL URLWithString:@"YOUR_WEBSITE_URL"];
  NSURLRequest *request = [[NSURLRequest alloc] initWithURL:nsurl];

  WKWebViewConfiguration *configuration = [[WKWebViewConfiguration alloc] init];
  WKUserContentController *contentController = [[WKUserContentController alloc] init];
  if ([contentController respondsToSelector:@selector(addScriptMessageHandler:name:)]) {
    [contentController addScriptMessageHandler:self name:ScriptMessageHandlerNameForReactSDK];
  }
  [configuration setUserContentController:contentController];

  webView = [[WKWebView alloc] initWithFrame:CGRectMake(0, 0,
                                                        self.view.frame.size.width,
                                                        self.view.frame.size.height)
                               configuration:configuration];
  [webView setUIDelegate:self];
  [webView setNavigationDelegate:self];
  [webView loadRequest:request];
  [self.view addSubview:webView];
}

- (void)userContentController:(WKUserContentController *)userContentController
      didReceiveScriptMessage:(WKScriptMessage *)message {
  if ([message.name caseInsensitiveCompare:ScriptMessageHandlerNameForReactSDK] == NSOrderedSame) {
    if ([message.body caseInsensitiveCompare:ScriptMessageHandlerBodyLoadedForReactSDK] == NSOrderedSame) {
      [self runScriptForReact];
    }
  }
}

- (void)runScriptForReact {
  if (webView != nil) {
    NSString * _Nonnull _javaScript = [NSString stringWithFormat:@"window.postMessage({type: 'ACS.injectToReact', payload: {key: '%@', device: '%@', ts: '%@', eventName: '%@'}}, window.location.origin.toString());", [ACSDK getKey], [ACSDK getDevice], [ACSDK getTS], @"네이티브 연동, Use window.postMessage injectToReact"];
    [webView evaluateJavaScript:_javaScript completionHandler:^(_Nullable id result, NSError * _Nullable error) {
      if (error == nil) {
        if (result != nil) {
          NSLog(@"result: %@", result);
        }
      } else {
        NSLog(@"evaluateJavaScript error : %@", error.localizedDescription);
      }
    }];
  }
  else {
    NSLog(@"webView is nil");
  }
}

@end
```

## 중요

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
