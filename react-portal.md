# 구성

- [IFrame 연동](./react-portal#iframe-연동)

---

# IFrame 연동

- react 플랫폼에서 iframe 구현 방법인 portal을 이용하는 경우 연동하는 방법을 설명합니다.
  - `ReactDOM.createPortal(child, container)`
- 아래 예시는 `<iframe>` 태그를 랩핑하는 `CustomIframe.js`와 포함되는 `MyComponent.js` 입니다.
- [외부 컨텐츠 삽입](./외부-컨텐츠-삽입)과 달리 `<iframe>` 태그 내부에서 별도 초기화 과정이 필요하지 않습니다.
  - 아래 예시 와 같이 react SDK API를 `MyComponent.js` 내부에서 사용할 수 있습니다.

```js
// App.js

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
import { ACS, ACParams } from '@jinsang/slimer-react'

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
