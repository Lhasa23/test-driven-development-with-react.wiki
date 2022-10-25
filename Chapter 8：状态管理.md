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



#### 失败的场景

#### 搜索的 Action

#### 重构

## Reducer

## 整合 Redux 状态测试

## 迁移应用

### 测试容器

### 获取书籍详情

## 总结

## 延伸阅读