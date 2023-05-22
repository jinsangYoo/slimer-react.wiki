# 구성

- [SDK 설치방법](./SDK-설치-가이드#sdk-설치방법)
- [SDK 초기화 하기](./SDK-설치-가이드#sdk-초기화-하기)

---

## SDK 설치방법

- npm 을 이용한 설치:

```bash
npm install --save @jinsang/slimer-react
```

- yarn 을 이용한 설치:

```bash
yarn add @jinsang/slimer-react
```

- package.json 에 추가하여 설치:

```json
 "dependencies": {
    ...(중략)...
    "@jinsang/slimer-react": "^1.0.48",
    ...(중략)...
  }
```

- package.json 추가 후 터미널을 이용해 앱 프로젝트 root 폴더위치에서 `npm install` 실행

---

## src/index.js 설정 (React.js 환경에서)

- 프로젝트 생성시 기본적으로 `src/index.js`는 아래와 같습니다.
- `strict mode` 활성화로 인해 웹사이트 request시 클라이언트 사이드 코드가 **2번** 불려지는 경우가 있습니다.
- `<React.StrictMode>` 를 제거하시면 정상적으로 **1회만 호출됩니다.**

```js
const root = ReactDOM.createRoot(document.getElementById('root'))
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)
```

## next.config.js 설정 (Next.js 환경에서)

- 프로젝트 생성시 기본적으로 `next.config.js`는 아래와 같습니다.
- `strict mode` 활성화로 인해 웹사이트 request시 클라이언트 사이드 코드가 **2번** 불려지는 경우가 있습니다.
- `reactStrictMode: false` 로 변경하시면 정상적으로 **1회만 호출됩니다.**

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
}

module.exports = nextConfig
```

---

## `Failed to parse source map from '...'  file: Error: ENOENT: no such file or directory, open '...'`

- `GENERATE_SOURCEMAP=false` 명령어를 package.json 의 scripts 에 추가 합니다.

```json
{
  "scripts": {
    "start": "GENERATE_SOURCEMAP=false react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
}
```

---

## SDK 초기화 하기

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

- **루트 컴포넌트**에서 `초기화`하기:
  - React.js 의 경우 `src/App.tsx` 또는 `src/App.js`
  - Next.js 의 경우 `pages/_app.tsx` 또는 `pages/_app.js`
- `YOUR_ACECOUNTER_GCODE` 는 [에이스카운터](https://www.acecounter.com)에서 **웹 서비스로 할당 받은 GCODE를** `string` 타입으로 입력하시면 됩니다.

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
        console.log(err)
      })
  }, [])

  return <Component {...pageProps} />
}
```
