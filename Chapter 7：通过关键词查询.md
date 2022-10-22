第三个功能是允许用户通过书名查找。这个功能在书籍列表特别长的时候很有用——对于书籍列表远远大于一页展示的内容时。

## 验收测试

首先还是决定验收测试：

```js
it('Searches for a title', () => {
  cy.visit('http://localhost:3000/')
  cy.get('div.book-item').should('have.length', 4)
  cy.get('[data-test="search"] input').type('design')
  cy.get('div.book-item').should('have.length', 1)
  cy.get('div.book-item').eq(0).contains('Domain-driven design')
})
```

这个测试模拟输入 design，然后期望查找到书籍 *Domain-driven design* 并展示在列表中。

最简单的实现方式就是在 `BookListContainer` 组件中添加 Material-UI 的 `TextField` 组件：

```jsx
return (<>
  <TextField
    label='Search'
    value={term}
    data-test='search'
    onChange={(e) => setTerm(e.target.value)}
    margin='normal'
    variant='outlined'
  />
  <BookList books={data} loading={loading} error={error} />
  </>)
```

别忘了先引入再使用组件，也别忘了加变量声明 `const [term, setTerm] = useState('')'`。

当 `term` 发生变化，就触发一次查询。我们可以使用 `useEffect` 钩子实现：

```jsx
useEffect(() => {
  performSearch(`http://localhost:8080/books?q={term}`)
}, [term])
```

我们可以再写一遍 `axios.get` 以及加载中和错误状态的处理，但是同样可以复用 `useRemoteService`。不过还需要做一些小修改：

```jsx
export const useRemoteService = (initialUrl, initialData) => {
  const [data, setData] = useState(initialData)
  const [url, setUrl] = useState(initialUrl)
  const [loading, setLoading] = useState(false)
  const [error, setError] = useState(false)
  
  useEffect(() => {
    // ......

    fetchBooks()
  }, [url])
  
  return {data, loading, error, setUrl}
}
```

通过暴露出 `setUrl`，钩子就有了在外部修改内部变量的能力。改变之后获取数据就会被触发，因为 `useEffect` 的依赖中定义了 `[url]`。

这意味着只要在 `BookListContainer` 中调用 `setUrl`，钩子就会自动去请求数据：

```jsx
const [term, setTerm] = useState('')
const {data, loading, error, setUrl} = useRemoteService('http://localhost:8080/books', [])

useEffect(() => {
  setUrl(`http://localhost:8080/books?q=${term}`)
}, [term])
```

![](images/chapter7/1.png)

需要注意的是 URL 中使用的 `books?q=${e.target.value}`。这是由 json-server 提供的全文本搜索 API；你可以发送 `books?q=domain` 来获取返回，返回值是所有包含 `domain` 的内容。可以在命令行试一试这个 API：`curl http://localhost:8080/books?q=domain`

现在所有的测试都通过了。可以进行下一步了：重构。

### 更进一步

可以去告诉需求方搜索框做完了吧！但是回头想想，我们可以复用它么？很困难，因为搜索框的代码与 `BookListContainer` 耦合的很深，我们可以试着把它提取到一个单独的组件中，命名为 `SearchBox`：

```jsx
import React from 'react'
import TextField from '@material-ui/core/TextField/TextField'

const SearchBox = ({term, onSearch}) => {
  return (<TextField
    label='Search'
    value={term}
    data-test='search'
    onChange={onSearch}
    margin='normal'
    variant='outlined'
  />)
}

export default SearchBox
```

提取后 `BookListContainer` 组件如下：

```jsx
const onSearch = (event) => setTerm(event.target.value)

// ......
  return (
    <SearchBox term={term} onSearch={onSearch} />
    <BookList books={data} loading={loading} error={error}/>
  )
}
```

添加单元测试：

```jsx
import React from 'react'
import {render} from '@testing-library/react'
import userEvent from '@testing-library/user-event'

import SearchBox from './SearchBox'

describe('SearchBox', () => {
  it('renders input', () => {
    const props = {
      term: '',
      onSearch: jest.fn()
    }

    const {container} = render(<SearchBox {...props} />)
    const input = container.querySelector('input[type="text"]')
    userEvent.type(input, 'domain')

    expect(props.onSearch).toHaveBeenCalled()
  })
})
```

我们引入了一个新的包，需要安装一下 `npm install --save-dev @testing-library/user-event`。

而且我们使用了 `jest.fn()` 创建了一个间谍对象，用来追踪调用记录。另外使用了 `userEvent.type` API 来模拟输入 `domain` 触发 `change` 事件。然后期望 `onChange` 被触发。

再多加一个需求：输入搜索时，希望能过滤掉空格。这样的话，可以对发送给服务器的字符串做 `trim` 操作。照例先写测试：

```jsx
it('trim empty strings', () => {
  const props = {
    term: '',
    onSearch: jest.fn()
  }
  
  const {container} = render(<SearchBox {...props} />)
  const input = container.querySelector('input[type="text"]')
  userEvent.type(input, '  ')

  expect(props.onSearch).not.toHaveBeenCalled()
})
```

现在的实现是向服务端发送任何输入，所以测试不能通过。我们可以在 `SearchBox` 中定义一个函数，用来拦截不符合规则的请求事件：

```jsx
const protect = (event) => {
  const value = clone(event.target.value)
  if(!isEmpty(value.trim())) {
    return onSearch(event)
  }
}
```

你可能注意到了第一次用到的函数 `clone` 与 `isEmpty`。这需要安装另一个库：`npm install --save lodash.isempty lodash.clone`。并引入对应函数。

接着使用上面的函数替换原本的 `onChange` 事件的回调函数 `onSearch`：

```jsx
const SearchBox = ({term, onSearch}) => {
  return (<TextField
    label='Search'
    value={term}
    data-test='search'
    onChange={protect}
    margin='normal'
    variant='outlined'
  />)
}
```

这样一来测试就能通过了：

![](images/chapter7/2.png)

### 我们做了什么？

很好，我们已经完成了所有的三个功能！让我们快速回顾一下：
- 三个纯组件（`BookList`, `BookDetail`, `SearchBox`）以及相应的单元测试
- 两个容器组件（`BookDetailContainer`, `BookListContainer`）
- 一个处理数据获取的自定义钩子
- 四个验收测试来覆盖大部分有价值的场景（列表、详情、搜索）

## 继续优化

你可能注意到在端到端测试中存在一些代码坏味道。我们用了一些很酷炫的特性，但是并没能很好地表达具体的商业价值：

```js
it('Shows a book list', () => {
  cy.visit('http://localhost:3000/')
  cy.get('div[data-test="book-list"]').should('exist')
  cy.get('div.book-item').should((books) => {
    expect(books).to.have.length(3)
    const titles = [...books].map(x => x.querySelector('h2').innerHTML)
    expect(titles).to.deep.equal(['Refactoring', 'Domain-driven design', 'Building Microservices'])
  })
})
```

我们可以提取几个函数来提高代码的可读性：

```js
const gotoApp = () => {
  cy.visit('http://localhost:3000/');
}

const checkAppTitle = () => {
  cy.get('h2[data-test="heading"]').contains('Bookish');
}
```

这样一来测试用例就变成这样：

```js
it('Visits the bookish', () => {
  gotoApp()
  checkAppTitle()
})
```

对于复杂函数，也可以做更进一步的抽象：

```js
const checkBookListWith = (expectation = []) => {
  cy.get('div[data-test="book-list"]').should('exist')
  cy.get('div.book-item').should((books) => {
    expect(books).to.have.length(expectation.length)

    const titles = [...books].map(x => x.querySelector('h2').innerHTML)
    expect(titles).to.deep.equal(expectation)
  })
}

const checkBookList = () => {
  checkBookListWith(['Refactoring', 'Domain-driven design', 'Building Microservices', 'Acceptance Test Driven Development with React'])
}
const checkSearchedResult = () => {
  checkBookListWith(['Domain-driven design'])
}
```

完成这些函数提取之后，就可以合并重复代码。重构结果大概如下：

```js
describe('Bookish application', () => {
  beforeEach(() => {
    feedStubBooks();
    gotoApp();
  })
  afterEach(() => {
    cleanUpStubBooks()
  })
  
  it('Visits the bookish', () => {
    checkAppTitle()
  })
  it('Shows a book list', () => {
    checkBookListWith(['Refactoring', 'Domain-driven design', 'Building Microservices'])
  })
  it('Goes to the detail page', () => {
    gotoNthBookInTheList(0)
    checkBookDetail()
  })
  it('Search for a title', () => {
    checkBookListWith(['Refactoring',
      'Domain-driven design',
      'Building Microservices',
      'Acceptance Test Driven Development with React'])
    performSearch('design')
    checkBookListWith(['Domain-driven design'])
  })
})
```

这样的代码更干净更可读。除了让代码结构更规整，我们还让应用的商业价值和细节更加直观，它会给未来的变化打好基础（例如，我们想换一种测试框架，或者是重写某些功能，未来的维护者都能直观的看出代码用途）。

## 总结

在最近的三章内容里，我们开发完了 Bookish 的三个主要功能，同样也学到了如何在真实的项目中应用 ATDD。我们学习了如何快速建立 react 环境，以及如何使用 mock-server。

我们引入了 Cypress 来编写验收测试。一旦有了测试，我们会编写简单的实现快速通过测试，接着才重构代码（不合理的结构和坏味道）。在整个过程中，我们坚持使用 红-绿-重构 循环的开发步骤。重构过程中，我们应用了以功能划分代码，提取函数，重命名类，重构文件结构等重构手段。目的是让代码更具备可读性与可维护性。

另外我们使用 json-server 的拓展功能，能让测试在执行前准备好数据，执行后清除数据。让测试部分减少依赖。

最后，我们学习了如何重构 cypress，让杂乱的断言语句变成有意义的函数，提高可读性。
