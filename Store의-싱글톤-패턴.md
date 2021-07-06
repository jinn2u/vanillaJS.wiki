싱글톤 패턴

```js
class Store{
  #storage
  constructor(storage){
    if(!storage) throw "no storage"
    // console.log(tag, "constructor")
    this.#storage = storage
    ...
    
    
const store = new Store(storage)

export default store
```

storage를 받아와서 storage에 해당하는 하나의 객체만을 생성하였다.

그 객체를 export하기 때문에 외부에서는 참조할 수 없다.

js는 클래스를 private로 만들 수 없다.(완벽한 싱글톤은 아님)<br/>
![image](https://user-images.githubusercontent.com/70435257/124565941-89da5e80-de7d-11eb-8cf2-bce63f8a6cf3.png)
