- 값을 직접 변경하게 되면 리엑트 컴포넌트는 값이 변경되었는지 확인하지 못한다. 
- 따라서 핸들러에서 this.forceUpdate()를 수행해서 값이 변경되었을때 렌더링을 강제로 시켜준다. 
- 이는 데이터가 변경되었을때 직접 뷰도 렌더링시켜줘야하기 때문에 mvc패턴의 연장선이다.
<hr />
setState 프로퍼티를 사용한다면 리엑트 컴포넌트는 값이 변경되었는지 확인할수 있어서 자동으로 렌더링을 할 수 있다.

React.Component 클래스의 프로토타입 프로퍼티에 setState를 확인할 수 있다.
<br />
![image](https://user-images.githubusercontent.com/70435257/124535002-5df4b400-de50-11eb-9d2d-a92c4adc9e21.png)
