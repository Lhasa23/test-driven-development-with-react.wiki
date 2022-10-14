我们想让书籍列表中的每一本书的书名展示为超链接，用户点击就可以跳转对应详情页。详情页需要包含每本书的特定信息，例如书名，封面，描述，评论等等。

## 验收测试

我们可以把以上需求转换为验收测试，写在 *bookish.spec.js* 中：

```js
```

### 跳转详情页

我们暂时还没有 `/books` 的路由，甚至也没有超链接。为了让测试通过，我们在 `BookList` 组件中写死一个超链接：

```jsx
{
  books.map(book => (<div className='book-item' key={book.id}>
    <h2 className='title'>{book.name}</h2>
    <a href={`/books/${book.id}`}>View Details</a>
  </div>))
}
```

### 在详情页验证书名

接下来确保导航之后页面展示期望的内容，那么多加一个断言：

```js
it('Goes to the detail page', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div.book-item').contains('View Details').eq(0).click();
  cy.url().should('include', '/books/1');
  cy.get('h2.book-title').contains('Refactoring');
})
```

检查页面含有 `.book-title` 的元素，内容为 `Refactoring`。当然现在测试依然失败；需要在代码中加入真实的跳转才会成功。

如你所见，这里需要一个用户点击之后能跳转到详情页的按钮。我们需要一种机制来实现路由。

### 前端路由

我们安装对应的工具库 `react-router` 和 `react-router-dom`，用以下命令安装：

`npm install react-router react-router-dom`

在 *index.js* 中引入 `BrowserRouter` 并用它包裹 `<App />`。这意味着整个应用共用全局 Router 配置。

```jsx
import { BrowserRouter as Router } from 'react-router-dom'

ReactDOM.render(<Router>
  <App />
</Router>, document.getElementById('root'))
```

我们在 *App.js* 中定义两个路由：

```jsx
import {Route, Switch} from 'react-router-dom';
import BookListContainer from './BookListContainer';
import BookDetailContainer from './BookDetailContainer';

const App = () => {
  return (
    <div>
      <Typography variant='h2' component='h2' data-test='heading'>
        Bookish
      </Typography>
      <Switch>
        <Route exact path='/' component={BookListContainer} />
        <Route path='/books/:id' component={BookDetailContainer} />
      </Switch>
    </div>
  )
}
```

这些路由的作用是，当用户访问根路径 `/` 会渲染 `BookListContainer` 组件。访问 `/books/123` 时会渲染 `BookDetailContainer` 组件。

#### `BookDetailContainer` 组件

最后，新建一个 *BookDetailContainer.js* 文件。它的代码很像第一版的 *BookListContainer.js*，而组件中的 `id` 会由 react-router 通过 `match.params.id` 传入。我们通过书籍 ID 请求对应书籍的详情数据：

```jsx
// BookDetailContainer.js

import React, {useEffect, useState} from 'react'
import axios from 'axios'

const BookDetailContainer = ({match}) => { 
  const [id, _] = useState(match.params.id);
  const [book, setBook] = useState({});
  useEffect(() => {
    const fetchBook = async () => {
      const book = await axios.get(`http://localhost:8080/books/${id}`)
      setBook(book.data)
    }
      fetchBook();
    }, [id])
  
  return (
    <h2 className='book-title'>{book.name}</h2>
  )
}

export default BookDetailContainer
```

现在测试全部通过了：

![](images/chapter6/1.png)

#### 整理 `useRemoteService` 钩子

我们发现请求数据的逻辑还可以改进。现在也是时候重构 `useRemoteService` 使其适应新需求。因为现在测试覆盖全面，我们可以放心的重构代码：

```js
export const useRemoteService = (url, initialData) => {
  const [data, setData] = useState(initialData);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(false);

  setLoading(true);
  try {
    const res = await axios.get(url);
    setData(res.data)
  } catch (e) {
    setError(true)
  } finally {
     setLoading(false)
  }
}
```

在使用的地方，我们可以动态传递请求地址：

`const { data, loading, error } = useRemoteService('http://localhost:8080/books', [])`

#### 用新钩子简化 `BookDetailContainer`

然后用钩子简化 `BookDetailContainer` 组件的逻辑：

```jsx
import React from 'react'
import {useRemoteService} from './hooks'

const BookDetailContainer = ({match}) => {
  const {data} = useRemoteService(`http://localhost:8080/books/${match.params.id}`, {})
  return (<div className='detail'>
    <h2 className='book-title'>{data.name}</h2>
  </div>)
}

export default BookDetailContainer
```

## 单元测试

## 测试数据

## 完善 UI

## 处理默认值

## 最后的变化

## 总结
