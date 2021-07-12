리엑트에서의 데이터의 흐름은 부모에서 자식으로 가는 것이다. <br />
하지만 form에서 submit이 일어났을 때 App컴포넌트가 submit이 발생했다는것을 알아야 한다.<br />
props에서 콜백함수를 전달한다면 이러한 흐름을 역전시킬 수 있다.<br /><br />
[🔖예시](https://github.com/jinn2u/vanillaJS/commit/e0b9ca23f65071134ac60fd6ae77c6c1bedc08d4)