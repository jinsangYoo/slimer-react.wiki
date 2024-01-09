# 구성

- [SSR 가이드](./ssr-가이드#ssrserver-side-rendering-가이드)

---

## SSR(server-side rendering) 가이드

- 제공되는 SDK는 클라이언트 사이드(CSR, client-side rendering) 기반으로 제작됐습니다.
- document 와 window 같은 브라우저 전용 API가 필요합니다.
- `SSR 기반 환경의 웹사이트에서는 SDK 코드가 클라이언트에서 실행하도록 해야합니다.`

### Next.js 기반의 경우

- useEffect 훅을 리액트 하이드레이션 이후 브라우저에서 실행하도록 합니다.

```js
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

```js
const Cart: FC = () => {
  useEffect(() => {
    const params = ACParams.init(ACParams.TYPE.EVENT, '장바구니 화면')
    ACS.send(params)
      .then((response) => {
        if (response) {
          console.log('response: ' + JSON.stringify(response))
        }
        console.log(`success sdk send ${params.name}`)
      })
      .catch((err) => {
        if (err) {
          console.log('error: ' + (err as Error).message)
        }
      })
  }, [])

  return (
    <>
      <Head>
        <title>장바구니 화면</title>
      </Head>
      <div>...</div>
    </>
  )
}

export default Cart
```
