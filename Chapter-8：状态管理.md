很长时间以来，前端的开发都是在处理不同组件间的状态同步。两个搜索框（一个在页面顶部一个在底部）中的关键字，标签栏的激活，URL 的路由与哈希，“展示更多”按钮等等。所有的状态管理混杂在一起。哪怕是 MVVM 架构框架如 Backbone 或者数据双向绑定（一种分享数据的方式，监听事件中值的变化，自动更新父子组件中的该值）框架如 Angular 出现，不同组件间（如果有组件的形式的话——比如在 jQuery 中就不存在组件形式，有的只是 DOM 片段）的状态管理仍然具有挑战。

不过如今，前端开发已经进入了新的阶段。再一个典型的 web 页面，交互与数据移动变得更复杂了。处理这些复杂变化的手段也更新了。

## 一个典型的 UI 场景

一起来看一下下图的简单页面：

![](images/chapter8/1.png)

图中右下方可以看到一个树形组件，图片中间是一个图表组件。当我们点击树中的一个节点，节点会根据之前展开合拢的状态重设展开或合拢，同时这一状态的变化也将同步给图表。

如果你不想使用任何外部库，只使用 DOM API 提供的事件来实现，可能就会进入某种死循环——那时候你必须在图表组件中注册监听器来监听书组件中的变化，同时也要在树组件中做相同的工作。一个事件触发一次，它就会在两个组件间来回传递，反复横跳。这种情况下如果有不止一个组件，那事情就更糟了。

一个更可靠的方法是，提取基础数据，使用总线模式：树组件和图表组件都监听数据变化；一旦数据变化，两个组件仅对自身做出重绘。

这种实现模式在今天非常普遍，几乎任何一个网页都有。你可以实现自己的总线模式库；虽然但是，你可能很快就会发现库变得很难维护并且变得无聊。幸运的是，还可以用现成的。

无论基础数据何时变化——或者是浏览器中用户事件触发，或者是定时器，或者是一个异步服务调用——我们需要做的只是管理好这些变化，确保组件中的数据保持着最新状态。

## Redux 简介

Redux 是一个流行的 JavaScript 状态管理工具。

Redux 文档定义：Redux 是一个 JavaScript 应用的可预测的状态容器。

通过使用它，测试与 debug 应用变得直接，很容易跟踪状态变化。它独立于任何库与框架，也就是说你不用非得在 React 应用中使用它，它是广泛通用的库。

### Redux 的三原则

- 单一来源
- 状态只读
- 由纯函数修改值

在 Redux 中，所有状态都被存储在一个单一全局源内部。任何时间下，这个源都会被映射到视图中。当发生变化时——例如，一个用户点击按钮，一个定时器执行，或是后端异步请求返回——会创建一个 action，通过对象的格式描述发生了什么。

Actions 以 JavaScript 对象的形式携带了信息，信息从应用传递到状态中。

一旦 action 创建，它会经过一个名叫 `reducer` 的纯函数。`reducer` 限定了应用状态变化的方式然后给 action 回应，触发另一个视图的重绘。它获取 action 和上一次的状态，返回一个新状态。执行逻辑与过程如下所示：

![](images/chapter8/2.png)

由于 React 提供了虚拟 DOM 机制，UI 重绘的代价会很小。

## 解耦数据与视图

如果深入研究一下 `useRemoteService` 钩子，你会注意到它里面同时做了很多事情：

```js
export const useRemoteService = (initialUrl, initialData) => {
  const [data, setData] = useState(initialData)
  const [url, setUrl] = useState(initialUrl)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState(false)
  
  useEffect(() => {
    const fetchBooks = async () => {
      setError(false)
      setLoading(true)
      try {
        const res = await axios.get(url)
        setData(res.data)
      } catch (e) {
        setError(true)
      } finally {
        setLoading(false)
      }
    }
  }, [url])
  return {data, loading, error, setUrl}
}
```

1. 向外部服务器请求了数据
2. 要关注 URL 变化
3. 管理许多状态，包括 `loading` 和 `error`

它管理的所有状态中，有一些总是会一起变化，例如：

```text
{
    data: [],
    loading: false,
    error: false
}

or

{
    error: true
}
```

不过想看出这些依赖需要下点功夫。

理想状态下，我们可以重写容器对象在其中触发数据请求，例如 `BookDetailContainer`：

```jsx
const BookDetailContainer = ({match}) => {
  const book = fetchBookById(match.params.id)
  return (<BookDetail book={book} />)
}
```

`fetchBookById` 可以是一个同步函数，也可以是同步的远程调用；但是对于 `BookDetailContainer` 来说这两种都没有区别。我们先前提到过，状态存储可以维护全局的所有组件中的状态。无论 UI 在什么时候触发 action，产生了一些变化，相应的数据更新就会被发送到对应的组件中触发重绘。

这就是为什么状态管理容器可以帮助我们。容器帮我们处理了具体细节，包括监听变化，触发 actions，更新状态，广播变化。

## View = f(state)

在 React 社区（有趣的是，这个公式在很久以前还是桌面应用主流场景的时候，已经被广泛的讨论了，更多内容可以在最后的 *延伸阅读* 小节看到）中有一个很知名的公式：`view = f(state)`。它的意思是视图层只是关于状态的函数。这里的状态 `state` 代表应用状态的快照。例如，当用户打开 Bookish 首页时，数据快照可能如下：

```js
const state = {
  books: [
    {'name': 'Refactoring', 'id': 1, 'description': 'Refactoring'},
    {'name': 'Domain-driven design', 'id': 2, 'description': 'Domain-driven design'},
    {'name': 'Building Microservices', 'id': 3, 'description': 'Building Microservices'}
  ],
  term: ''
}
```

当用户在搜索框中输入 Domain，快照可能如下：

```js
const state = {
  books: [
    {'name': 'Domain-driven design', 'id': 2, 'description': 'Domain-driven design'}
  ],
  term: 'Domain'
}
```

这两种数据状态分别可以代表应用在某一时刻的状态。根据 `view = f(state)`，对于给定的 `state`，`view` 的表现都是可以预测的。因此应用开发者唯一要关心的就是如何处理数据，而 UI 则会自动渲染。

我知道这听起来很简单，但公式只表示相对关系（Redux 首次发布于 2015 年），现实应用会复杂许多。

## 实现状态管理

使用 Redux 作为状态管理，我们需要处理好相应的三部分：action，reducer 以及全局 store。首先准备环境。

### 环境设置

首先，我们需要安装 Redux 相关的包：

`npm install --save redux redux-thunk history react-router-redux reselect`

### 从 Action 开始

Redux 的 action 是一种承载应用的信息，发送数据到 store 的函数。类似于其他 GUI 应用中的事件。发送数据到 store 的过程，被称作 dispatch。

action 是一个很好的切入点——它会让我们仔细思考组件间的交互，以及组件与外界的交互。

以 `BookListContainer` 为例。我们期望它可以设置查询关键字。

创建一个 *redux* 文件夹，并在其中创建一个子文件夹 *actions*，在其中添加测试 *action.test.js*：

```js
import { setSearchTerm } from './actions'

describe('BookListContainer related actions', () => {
  it('Sets the search keyword', () => {
    const term = ''
    const expected = {
      type: 'SET_SEARCH_TERM',
      term
    }
    const action = setSearchTerm(term)
    expect(action).toEqual(expected)
  })
})
```

这个测试做出了一些断言：当搜索关键字传入给定的 `setSearchTerm` action 生成器时，action 会被创建。

action 生成器，意如其名，会创建一个 action 并且通常会与用户交互事件（鼠标点击，键盘）绑定。

不过现在 `setSearchTerm` 还只是一个空函数，在 *actions.js* 中定义一下，然后做一个简单的实现：

```js
// actions.js

export const setSearchTerm = (term) => {
  return { type: 'SET_SEARCH_TERM', term }
}
```

actions 有一个 `type` 属性，标志着传递的通道（由哪个监听器监听该 `type` 的事件），至于其他属性都可以由我们自定义。

`setSearchTerm` 接受任何字符串作为搜索关键字，返回一个 `type` 为 `SET_SEARCH_TERM` 的 action。

小菜一碟！

需要注意的是，不是一定需要把搜索关键字存在 store 中。这取决于开发者决定吧这些状态放在哪里。一个比较好的做法是尽可能保持 store 扁平且简单。可以由其他地方计算得出的任何数据都不应该存在 store 中，大多数情况下，组件内部不涉及外部交互的状态就应该放在组件内部维护。

#### 异步 Actions

不过异步 actions 就变得有点复杂了。为了让它可以运行，我们需要配置 redux-thunk 并且创建一个 mock store（为测试用）。

redux-thunk 是一个中间件（中间件会拦截发送给 store 的所有 action，然后根据某些条件操作它们，例如，做统计或打印），允许 action 生成器返回一个函数而非一个 action。这意味着我们可以延迟分发 action，或者是基于某种条件分发，这就为异步 actions 提供了可能。

先安装 redux-mock-store 的依赖：

`npm install redux-mock-store --save-dev`

写测试前，先在 *actions.test.js* 中创建一个 `mockStore`：

```js
import configureMockStore from 'redux-mock-store'
import thunk from 'redux-thunk'

const middlewares = [thunk]
const mockStore = configureMockStore(middlewares)
```

然后定义正常逻辑测试（happy path），假设网络已经准备好，可以获取到服务器数据（记得要 `import` axios）：

```js
it('Fetches data successfully', () => {
  const books = [
    { id: 1, name: 'Refactoring' },
    { id: 2, name: 'Domain-driven design' },
  ]
  axios.get = jest
    .fn()
    .mockImplementation(() => Promise.resolve({ data: books }))
  
  const expectedActions = [
    { type: 'FETCH_BOOKS_PENDING' },
    { type: 'FETCH_BOOKS_SUCCESS', books }
  ]
  
  const store = mockStore({ books: [] })
  
  return store.dispatch(fetchBooks('')).then(() => {
    expect(store.getActions()).toEqual(expectedActions)
  })
})
```

上面的测试中，我们期望 `fetchBooks` 将会创建两个 actions：一个表示请求被发送了，另一个表示接收到回应。

请求的过程使用 axios 来支持，所以可以使用 `jest.fn().mockImplementation()` 来模拟。它会截获对 `axios.get` 的调用，然后调用我们在其中定义的函数，因此测试中并没有发送一个真实的 HTTP 请求。

```js
axios.get = jest.fn().mockImplementation(
  () => Promise.resolve({ data: books })
)
```

下面是在 *actions.js* 中的具体实现：

```js
import axios from 'axios'

export const fetchBooks = () => {
  return (dispatch) => {
    dispatch({ type: 'FETCH_BOOKS_PENDING' })
    return axios.get(`http://localhost:8080/books`).then((res) => {
      dispatch({ type: 'FETCH_BOOKS_SUCCESS', books: res.data })
    })
  }
}
```

首先，我们触发了 `FETCH_BOOKS_PENDING` action 并且调用了 `axios.get`。当 Promise 正常解决时，我们就可以触发 `FETCH_BOOKS_SUCCESS` action 并发送返回值作为数据。

#### 失败的场景

对于网络连接失败的测试，我们同样可以使用 `jest.fn().mockImplementation()` 来模拟：

```js
axios.get = jest.fn().mockImplementation(
  () => Promise.reject({ message: 'Something went wrong' })
)
```

然后期望请求失败的 action 被触发：

```js
it('Fetch data with error', () => {
  axios.get = jest.fn().mockImplementation(
    () => Promise.reject({ message: 'Something went wrong' })
  ) 
  
  const expectedActions = [
    { type: 'FETCH_BOOKS_PENDING' },
    { type: 'FETCH_BOOKS_FAILED', err: 'Something went wrong' }
  ]
  const store = mockStore({ books: [] })
  
  return store.dispatch(fetchBooks('')).then(() => {
    expect(store.getActions()).toEqual(expectedActions)
  })
})
```

具体实现中我们用 `catch` 来捕获 Promise 的错误状态：

```js
export const fetchBooks = () => {
  return (dispatch) => {
    dispatch({ type: 'FETCH_BOOKS_PENDING' })
    return axios.get(`http://localhost:8080/books`).then((res) => {
      dispatch({ type: 'FETCH_BOOKS_SUCCESS', books: res.data })
    }).catch((err) => {
      dispatch({ type: 'FETCH_BOOKS_FAILED', err: err.message })
    })
  }
}
```

#### 搜索的 Action

我们期望 `fetchBooks` 可以使用搜索关键字 `term`，来实现按需搜索的功能。

需要注意我们在测试中的 `mockStore` 的关键字 `term` 设置为 `domain`，然后更新 `fetchBooks` 使其支持一个查询参数：

```js
it('Search data with term', () => {
  const books = [
    { id: 1, name: 'Refactoring' },
    { id: 2, name: 'Domain-driven design' },
  ]

  axios.get = jest.fn().mockImplementation(
    () => Promise.resolve({ data: books })
  )
  const store = mockStore({ books: [] })
  
  return store.dispatch(fetchBooks()).then(() => {
    expect(axios.get).toHaveBeenCalledWith('http://localhost:8080/books?q=domain')
  })
})
```

#### 重构

现在 actions 的测试与实现里还有许多写死的代码，神秘的字符串。我们可以把他们提取到一个公用的地方，使用者引入使用。创建一个 *types.js* 文件：

```js
export const SET_SEARCH_TERM = 'SET_SEARCH_TERM'
export const FETCH_BOOKS_PENDING = 'FETCH_BOOKS_PENDING'
export const FETCH_BOOKS_SUCCESS = 'FETCH_BOOKS_SUCCESS'
export const FETCH_BOOKS_FAILED = 'FETCH_BOOKS_FAILED'
```

在使用的地方换成引入：

```js
import * as types from './types'

const expectedActions = [
  { type: types.FETCH_BOOKS_PENDING },
  { type: types.FETCH_BOOKS_SUCCESS, books }
]
```

## Reducer

Redux 中的 `reducer` 是一个纯函数——输入不变时输出永远相同。`reducer` 负责管理由回应触发的 action 发送至 store 的应用状态的变动。

实现 `reducer` 很简单。例如，在 *reducers/reducer.test.js* 中测试 `FETCH_BOOKS_PENDING` 和 `FETCH_BOOK_SUCCESS`：

```js
import reducer from './reducer'
import * as types from '../types'

describe('Reducer', () => {
  it('Show loading when request is sent', () => {
    const initState = { loading: false }
    
    const action = { type: types.FETCH_BOOKS_PENDING }
    const state = reducer(initState, action)
    
    expect(state.loading).toBeTruthy()
  })
  
  it('Add books to state when request successful', () => {
    const books = [
      { id: 1, name: 'Refactoring' },
      { id: 2, name: 'Domain-driven design' },
    ]
    const action = {
      type: types.FETCH_BOOKS_SUCCESS,
      books
    }
    
    const  state = reducer([], action)
    expect(state.books).toBe(books)
  })
})
```

我们期望 `reducer` 接收到 `FETCH_BOOKS_PENDING` 的 action 时 `loading` 为 `true`；接收到 `FETCH_BOOKS_SUCCESS` 的 action 时请求成功，获取到书籍列表数据。

```js
import * as types from '../types'

const reducer = (state = [], action) => {
  switch (action.type) {
    case types.FETCH_BOOKS_PENDING:
      return { ...state, loading: true }
    case types.FETCH_BOOKS_SUCCESS:
      return { books: action.books }
    default:
      return state
  }
}

export default reducer
```

action 生成器的测试有点像是 Java 中[值-对象](https://martinfowler.com/bliki/ValueObject.html)测试，`reducer` 的测试可以跟静态 `util` 类的测试对比来看。在 React 社区，开发者更倾向于把 action + reducer + store 整合为集成测试。对我个人来说，我不会直接测试这些代码。而他们甚至会在配置中使用 `modulePathIgnorePatterns` 来精确忽略对应的测试。我们下一节再深入学习它们吧。

## Redux Store 的集成测试

在 *src* 文件夹下创建 *store.test.js*：

```js
import axios from 'axios'

import * as actions from './redux/actions/actions'
import store from './store'

describe('Store', () => {
  const books = [
    { id: 1, name: 'Refactoring' }
  ]
  
  it('Fetch books from remote', () => {
    axios.get = jest.fn().mockImplementation(
      () => Promise.resolve({ data: books })
    )
    
    return store.dispatch(actions.fetchBooks()).then(() => {
      const state = store.getState()
      expect(state.books.length).toEqual(1)
      expect(state.books).toEqual(books)
    })
  })
})
```

然后我们创建 *store.js* 文件。引入之前定义好的 `actions`，创建一个真实的 store，它会返回一个正确的响应。引入真实的 `reducers` 并且通过 redux 提供的 `createStore` 函数创建一个 store：

```js
import { applyMiddleware, createStore, compose } from 'redux'
import thunk from 'redux-thunk'

import reducer from './redux/reducers/reducer'

const initialState = {}
const middlewares = [thunk]
const composedEnhancers = compose(
  applyMiddleware(...middlewares)
)

const store = createStore(
  reducer,
  initialState,
  composedEnhancers
)

export default store
```

这就是我们的集成测试——囊括了 action + reducer + store。这类测试比单元测试更大更重，但它有一个独特的优点：它描述了其中的每一个单独的元素组合在一起工作可以获得正确的结果。

现在更新一下 `fetchBook` 的实现：

```js
export const fetchBooks = () => {
  return (dispatch, getState) => {
    dispatch({ type: types.FETCH_BOOKS_PENDING })
    const state = getState()
    return axios.get(`http://localhost:8080/books?q=${state.term || ''}`).then((res) => {
      dispatch({ type: types.FETCH_BOOKS_SUCCESS, books: res.data })
    }).catch((err) => {
      dispatch({type: types.FETCH_BOOKS_FAILED, err: err.message})
    })
  }
}
```

你也需要对 `mockStore` 关于 `term` 搜索数据的测试进行更新。

现在，我们可以为搜索功能添加另一个集成测试：

```js
it('Performs a search', () => {
  axios.get = jest.fn().mockImplementation(
    () => Promise.resolve({ data: books })
  )
  store.dispatch(actions.setSearchTerm('domain'))
  
  return store.dispatch(actions.fetchBooks()).then(() => {
    const state = store.getState()
    
    expect(state.term).toEqual('domain')
    expect(axios.get).toHaveBeenCalledWith('http://localhost:8080/books?q=domain')
  })
})
```

## 迁移应用

下一步是把应用数据迁移给 Redux 管理。因为我们有充足的验收测试，所以不用担心会破坏现有功能。

首先，我们需要安装 react-redux 依赖：

`npm install react-redux`

`Provider` 组件可用于传递 store。在 *index.js* 中写入 `Provider` 就可以在整个组件树上共享 store 状态：

```js
import { Provider } from 'react-redux'
import store from './store'

const root = <Provider store={store}>
  <Router>
    <App />
  </Router>
</Provider>

ReactDom.render(root, document.getElementById('root'))
```

展示性组件是无状态的（`BookList`），所以不用管它们——我们的迁移只需要顾及到容器组件。例如 `BookListContainer`，就会有很大的改动，数据获取会委托给 actions：

```jsx
const dispatch = useDispatch()

useEffect(() => {
  dispatch(actions.fetchBooks(term))
}, [term])
```

`useDispatch` 需要从 react-redux 中引入，可被用于触发一个 action——`fetchBooks`。

无论 `BookListContainer` 中的 `term` 状态何时变化，都会触发 `fetchBooks`。等到服务器返回数据后，我们可以使用一个 selector 从状态中派生出我们需要的数据。这么做是因为要尽量保证 store 的独立性，为了坚持 Redux 的良好原则而使用 selector。selector 函数接受 store 状态作为参数，返回基于传入状态而变化的数据。

我们可以用 Redux 提供的 `useSelector` 钩子：

`const books = useSelector(state => state.books)`

或者自定义一个函数来完成状态映射。我推荐后者，通过使用 reselect 库，它提供了一个可组合的 `selector` 和可缓存的结果（这意味着它会在内部保存计算结果，直到计算依赖的变量变化并缓存新的计算结果）。这样会提升应用的性能，特别是那些有大型 store 的应用。先安装依赖库：

`npm install reselect`

创建 *redux/selector.js* 并在其中定义一个 selector：

```js
import { createSelector } from 'reselect'

const bookListSelector = createSelector([
  state => state.books,
  state => state.loading,
  state => state.error,
], (books, loading, error) => ({books, loading, error}))

export default bookListSelector
```

`createSelector` 接受两个参数，第一个是输入 `useSelector` 参数的数组，第二个参数是一个转换函数，返回值是一个被缓存的 selector。不过现在转换函数并没有定义转换，直接返回了状态的值。

最后，把上面的工作组合起来：

```jsx
import bookListSelector from '../../redux/selectors/selector'

const BookListContainer = () => {
  const [term, setTerm] = useState()
  const dispatch = useDispatch()
  
  useEffect(() => {
    dispatch(actions.fetchBooks())
  }, [term, dispatch])
  
  const onSearch = (event) => {
    dispatch(actions.setSearchTerm(event.target.value))
    dispatch(actions.fetchBooks())
  }
  
  const { books, loading, error } = useSelector(bookListSelector)
  
  return (
    <>
      <SearchBox term={term} onSearch={onSearch} />
      <BookList books={books} loading={loading} error={error} />
    </>
  )
}
```

### 测试容器

现在仔细看一下 `BookListContainer`，你会发现现在它的内容难以被单元测试测试。这是因为它有外部依赖如 actions 和网络请求。

我们不希望测试中使用真实网络，所以要找到一种方法模拟网络。幸运的是 axios-mock-adapter 正为此而生：

`npm install axios-mock-adapter --save-dev`

在 *BookListContainer.test.jsx* 中引入依赖并创建一个虚拟网络 `mock`，使用 `mock.onGet()` 模拟请求，在 `reply` 中提供期望结果。代码如下：

```jsx
it('renders', async () => {
  const mock = new MockAdapter(axios)
  mock.onGet('http://localhost:8080/books?q=').reply(200, [
    {'name': 'Refactoring', 'id': 1},
    {'name': 'Acceptance tests driven development with React', 'id': 2},
  ])
  const {findByText} = renderWithProvider(<BookListContainer/>)

  const book1 = await findByText('Refactoring')
  const book2 = await findByText('Acceptance tests driven development with React')

  expect(book1).toBeInTheDocument()
  expect(book2).toBeInTheDocument()
})
```

要注意的是我们使用另一个包围函数——`renderWithProvider`——来避免由 provider 外部调用 `useDispatch` 产生的错误。react-redux 期望这个钩子在 `<Provider>` 内被调用：

```jsx
const renderWithProvider = (component) => {
  return {...render(<Provider store={store}>
      <Router>
        {component}
      </Router>
    </Provider>
  )}
}
```

在这里，我们使用与项目中相同的 store。不过我们也可以定义专用于测试的静态 store。

另外我们用了 `toBeInTheDocument` 断言，是从 @testing-library/jest-dom 中引入的：

`npm install @testing-library/jest-dom --save-dev`

因为我们已经在 cypress 的测试中覆盖了这个功能，所以你可能会好奇这里又测一遍这个功能是为什么。这是因为这里可以写更多的测试而且执行更快。例如，如果我们想要确保网络连接失败时，页面上要展示相应的错误信息。导致网络连接失败的原因可能多种多样，用较慢的 cypress 来测试这么多种可能性并不是个明智的选择。相反，一个简单的集成测试就能满足我们的需求了：

```jsx
it('something went wrong', async () => {
  const mock = new MockAdapter(axios)
  mock.onGet('http://localhost:8080/books?q=').networkError()
  const { findByText } = renderWithProvider(<BookListContainer />)
  
  const error = await findByText('Error...')
  expect(error).toBeInTheDocument()
})
```

通过使用 axios-mock-adapter，你可以轻松地模拟不同的网络状态，或者甚至是测试数据结构发生变化时组件如何处理。

我们也需要为 reducer 的 `switch` 添加一种分支，来确保错误状态被加入状态中。

```js
//......
case types.FETCH_BOOKS_FAILED:
  return { ...state, loading: false, error: true}
//......
```

### 获取书籍详情

现在对 `BookDetailContainer` 进行迁移，需要一个新的 action 来支持：

```jsx
it('Fetch book by id', () => {
  const book = { id: 1, name: 'Refactoring' }
  axios.get = jest.fn().mockImplementation(() => Promise.resolve({ data: book }))
  
  const store = mockStore({ list: { books: [], term: '' } })
  return store.dispatch(fetchBook(1)).then(() => {
    expect(axios.get).toHaveBeenCalledWith('http://localhost:8080/books/1')
  })
})
```

我们可以以 `fetchBooks` 的内容为基础，修改出现在需要的 `fetchABook`。它需要一个 `id` 作为参数：

```js
export const fetchABook = (id) => {
  return (dispatch) => {
    dispatch({ type: types.FETCH_BOOK_PENDING })
    return axios.get(`http://localhost:8080/books/${id}`).then((res) => {
      dispatch({ type: types.FETCH_BOOK_SUCCESS, book: res.data })
    }).catch((err) => {
      dispatch({ type: types.types.FETCH_BOOK_FAILED, err: err.message })
    })
  }
}
```

store 的集成测试也类似：

```js
it('Fetch a book from remote', () => {
  axios.get = jest.fn().mockImplementation(() => Promise.resolve({data: books[0]}))

  return store.dispatch(actions.fetchABook(1)).then(() => {
    const state = store.getState()
    expect(state.book).toEqual(books[0])
  })
})
```

`BookDetailContainer` 就可以被简化为：

```jsx
const BookDetailContainer = ({match}) => {
  const dispatch = useDispatch()
  
  useEffect(() => {
    dispatch(actions.fetchABook(match.params.id))
  }, [])
  
  const book = useSelector(state => state.detail)
  
  return (<BookDetail book={book} />)
}

export default BookDetailContainer
```

因为这部分代码已经由 Redux 的测试覆盖了，所以无需再测试它。我们的任务是要保证 `BookDetailContainer` 正常运行：

```jsx
describe('BookDetailContainer', () => {
  it('renders', async () => {
    const props = {
      match: {
        params: {
          id: 2
        }
      }
    }
    
    const mock = new MockAdapter(axios)
    mock.onGet('http://localhost:8080/books/2').reply(200, {
      name: 'Acceptance tests driven development with React', id: 2
    })
    
    const { findByText } = renderWithProvider(<BookDetailContainer {...props} />)
    const book = await findByText('Acceptance tests driven development with React')
    expect(book).toBeInTheDocument()
  })
})
```

到现在我们已经完成了 Redux 的全部迁移，测试覆盖率如下：

![](images/chapter8/3.png)

回顾一下我们在这一节做了什么：
- actions，reducers 的单元测试
- action + reducer + store 的集成测试
- 验收测试保持通过

非常棒的成果！

## 总结

本章介绍了状态管理库 Redux。通过 actions，reducers 的单元测试我们开发了必要的 Redux 组件。完成必要的重构后，把容器类 UI 组件迁移至 Redux 管理。

完成迁移后，容器类组件可以被直接测试了，于是为它们添加了一些单元测试。

对于从开头强调到现在的先写测试来说，后写测试可能会有点奇怪。不过你可以把这里看作是重构的一环。处理遗留代码的时候也会面临类似的问题。这些时候代码通常难以测试；需要做出大量改动来写测试。面对这种情况，首先要写最高级的测试（验收测试）来保证业务需求不被破坏。然后再拆分重构代码，修改实现，补齐单元测试。

这些单元测试不只是验证功能，而且还兼有文档的功能。别的团队的开发者可以根据测试来反推组件功能。

## 延伸阅读

虽然为自己的应用设计一套 store 的框架还挺难的，不过你可能会需要一些提示。下面的内容是关于如何以一种易拓展易操作的方式设计 store：[https://medium.com/javascript-scene/10-tips-for-better-redux-architecture-69250425af44](https://medium.com/javascript-scene/10-tips-for-better-redux-architecture-69250425af44)

下面的文章关于 GUI 架构，Martin Fowler 描述了同步观察者模式，已经非常接近现在的 web 应用架构了：[https://martinfowler.com/eaaDev/uiArchs.html](https://martinfowler.com/eaaDev/uiArchs.html)
