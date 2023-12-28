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
