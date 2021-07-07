
- @babel/core 바벨의 핵심 기능들을 포함한다.

- Babel 자체로는 아무것도 하지 않기 떄문에 plugin을 설치하여 사용한다.

```js
  entry: {
    main: "./src/main.js",
  },
```

Main의 경로로 imoprt되어있는 모든 파일들을 찾아 하나의 파일로 합친다.

```js
module: {
    rules: [
      {
        test: /\.(js|jsx)$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
        },
    ],
  },

```

- 로더를 통해 js 가 아닌 파일들도 모듈로 관리할 수 있게 해준다.

- Test에는 가지고 올 파일에 대한 정규식을 작성한다.

- Loader에는 사용할 로더 이름을 작성한다.

- Webpack-dev-server
  -  디스크에 저장되지 않는 메모리 컴파일을 사용하기 때문에 컴파일 속도가 빨라진다.

- clean-webpack-plugin
  - 빌드 이전 결과물을 제거하는 플러그인이다. 빌드시 이전 빌드 내용이 삭제되지 않고 그대로남아있는 경우도 있기 때문에 설치하도록 한다.
  - https://webpack.js.org/configuration/devtool/