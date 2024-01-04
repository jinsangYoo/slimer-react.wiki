# 구성

- [IFrame 연동](./react-portal#iframe-연동)
- [중요](./네이티브-앱-연동-관련#중요)

---

# IFrame 연동

- react 플랫폼에서 iframe 를 구현하는 방법중 하나인 portal 방식에 대해서 설명합니다.
  - `ReactDOM.createPortal(child, container)`
- 아래 예시는 `<iframe>` 태그를 랩핑하는 `CustomIframe.js`와 포함되는 `MyComponent.js` 입니다.
- `<iframe>` 태그 내부에서 별도 초기화 과정이 필요하지 않습니다.
  - 아래 예시 와 같이 react SDK API를 `MyComponent.js` 내부에서 사용할 수 있습니다.

```js
// App.js

import './App.css'
import CustomIframe from './CustomIframe'
import MyComponent from './MyComponent'
function App() {
  return (
    <CustomIframe title='A custom made iframe'>
      <MyComponent />
    </CustomIframe>
  )
}

export default App
```

```js
// CustomIframe.js

import React, { useState } from 'react'
import { createPortal } from 'react-dom'

const CustomIframe = ({ children, ...props }) => {
  const [contentRef, setContentRef] = useState(null)

  const mountNode = contentRef?.contentWindow?.document?.body

  return (
    <iframe {...props} ref={setContentRef}>
      {mountNode && createPortal(children, mountNode)}
    </iframe>
  )
}

export default CustomIframe
```

```js
// MyComponent.js

import React, { useEffect } from 'react'
import {
  AceConfiguration,
  ACParams,
  ACS,
  ACEResponseToCaller,
  ACProduct,
  ACEGender,
  ACEMaritalStatus,
  ACSForMessage,
  MessageForIFrame
} from '@jinsang/slimer-react'

function MyComponent() {
  useEffect(() => {
    const params = ACParams.init(ACParams.TYPE.EVENT, 'in MyComponent')
    ACS.send(params)
      .then((response) => {
        if (response) {
          console.log('response: ' + JSON.stringify(response))
        }
        console.log(`success sdk send ${params.name}`)
      })
      .catch((err) => {
        if (err) {
          console.log('error: ' + (error as Error).message)
        }
      })
  }, [])
  return (
    <div>
      <p style={{ color: 'red' }}>Testing to see if my component renders!</p>
    </div>
  )
}

export default MyComponent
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
