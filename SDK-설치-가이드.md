# 구성

- [SDK 설치방법](./SDK-설치-가이드#sdk-설치방법)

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
    "@jinsang/slimer-react": "^1.0.214",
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
// linux, mac
{
  "scripts": {
    "start": "GENERATE_SOURCEMAP=false react-scripts start"
  }
}
// windows
{
  "scripts": {
    "start": "set \"GENERATE_SOURCEMAP=false\" && react-scripts start"
  }
}
```
