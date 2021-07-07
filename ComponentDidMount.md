```js
  componentDidMount(){
    const keywordList = store.getKeywordList()
    const historyList = store.getHistoryList()
    this.setState({keywordList, historyList})
  }
```

componentDidMount 다음 setState를 호출하는것은 바람직하지 않다.

componentDidMount가 호출되는 시점은 렌더링이 끝난 직후이기 때문이다. 따라서 렌더링이 진행된 다음 바뀐 부분만 다시 렌더링을 한다.(성능이 저하될 수 있다.)

따라서 componentDidMount에 setState를 하기 전에는 mount되기 전에는 값을 지정할 수 없는 생각해야 한다.

위의 프로젝트에서는 생성자안에서 초기화를 진행하여도 stored의 data값으로 초기화하여도 상관이 없다.