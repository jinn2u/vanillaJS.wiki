- 값을 직접 변경하게 되면 리엑트 컴포넌트는 값이 변경되었는지 확인하지 못한다. 
- 따라서 핸들러에서 this.forceUpdate()를 수행해서 값이 변경되었을때 렌더링을 강제로 시켜준다. 
- 이는 데이터가 변경되었을때 직접 뷰도 렌더링시켜줘야하기 때문에 mvc패턴의 연장선이다.
<br />
setState 프로퍼티를 사용한다면 리엑트 컴포넌트는 값이 변경되었는지 확인할수 있어서 자동으로 렌더링을 할 수 있다.<br />
React.Component 클래스의 프로토타입 프로퍼티에 setState를 확인할 수 있다.<br />
이러한 방식으로 엘리먼트 자체의 상태관리를 사용하지 않고 리엑트 컴포넌트에게 상태관리를 위임한다.
<br /><br />

![image](https://user-images.githubusercontent.com/70435257/124535002-5df4b400-de50-11eb-9d2d-a92c4adc9e21.png)

---
### setState의 비동기 처리
```js
    this.setState({searchKeyword: ""})
    console.log("handleReset", this.state.searchKeyword)
```
setState를 하였을 때 로그에서는 초기화된 값이 나타나지 않는다. 이는 setState가 비동기로 처리되기 때문이다.

React에서는 렌더링을 최소화하기 위해 한번에 리렌더링을 한다. 때문에 아래와 같이 setState의 콜백함수로 로그를 찍는다면, 업데이트 된 이후의 searchKeyword값인 ""를 받아올 수 있다.

```js
 this.setState(()=> {
      return {searchKeyword: ""}
    }, () => {
      console.log("handleReset", this.state.searchKeyword)
    })
```


