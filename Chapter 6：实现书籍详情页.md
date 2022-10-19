我们想让书籍列表中的每一本书的书名展示为超链接，用户点击就可以跳转对应详情页。详情页需要包含每本书的特定信息，例如书名，封面，描述，评论等等。

## 验收测试

我们可以把以上需求转换为验收测试，写在 *bookish.spec.js* 中：

```js
it('Goes to the detail page', () => {
  cy.visit('http://localhost:3000/')
  cy.get('div.book-item').contains('View Details').eq(0).click()
  cy.url().should('include', '/books/1')
})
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

在端到端测试中，我们只需要确保详情页有书名。如果我们加入了更多内容（书籍详情和封面），我们就在第一级的测试——单元测试——中验证它们。单元测试在验证特定的内容时比端到端测试运行速度快，基于开发者快速反馈。

### 重构

#### 提取信息类组件

即使 `BookDetailContainer` 中的渲染内容只有一行代码，但把它提取成独立组件也是一个好主意——并命名为 `BookDetail`：

```jsx
// BookDetail.jsx
import React from 'react'

const BookDetail = ({book}) => {
  return (<div className='detail'>
    <h2 className='book-title'>{book.name}</h2>
  </div>)
}

export default BookDetail
```

```jsx
// BookDetailContainer.jsx
const BookDetailContainer = ({match}) => {
  const {data} = useRemoteService(`http://localhost:8080/books/${match.params.id}`, {})
  return (<BookDetail book={data} />)
}
```

运行所有测试，功能测试通过了，但是单元测试可能会因为依赖了 react-router 和 react-testing-library 的原因，而报出下面的错误信息：

```text
● BookList › render books

Invariant failed: You should not use <Link> outside a <Router>
```

#### 测试 `MemoryRouter`

为了解决上面的问题，我们需要修改 *BookList.test.js* 来支持 `<MemoryRouter>`：

```jsx
import BookList from './BookList';

import {MemoryRouter as Router} from 'react-router-dom';

const renderWithRouter = (component) => {
  return {...render(<Router>
      {component}
    </Router>)}
}
```

我们给 `render` 代码中加入了包裹组件。这样无论渲染什么组件，都会被传入到 `MemoryRouter` 中。然后我们把原来使用 `render` 的地方替换为 `renderWithRouter`：

```jsx
it('render books', () => {
  const props = {
    books: [
      { 'name': 'Refactoring', 'id': 1 },
      { 'name': 'Domain-driven design', 'id': 2 },
    ]
  }
  const { container } = renderWithRouter(<BookList {...props} />)
  const titles = [...container.querySelectorAll('h2')].map(x => x.innerHTML)
  expect(titles).toEqual(['Refactoring', 'Domain-driven design'])
})
```

### 书籍详情页

#### 书名

现在快速加上 *BookDetail.test.js* 中的单元测试内容来驱动实现：

```jsx
describe('BookDetail', () => {
  it('renders title', () => {
    const props = {
      book: {
        name: 'Refactoring'
      }
    }
    const {container} = render(<BookDetail {...props} />)
    const title = container.querySelector('.book-title')
    expect(title.innerHTML).toEqual(props.book.name)
  })
})
```

这个测试会通过，因为我们已经渲染了 `name` 字段。

#### 书籍详情

再加一个单元测试：

```jsx
it('renders description', () => {
  const props = {
    book: {
      name: 'Refactoring',
      description: `Martin Fowler's Refactoring defined core ideas and techniques that hundreds of thousands of developers have used to improve their software.`
    }
  }
  const { container } = render(<BookDetail {...props} />)
  const description = container.querySelector('p.book-description')
  expect(description.innerHTML).toEqual(props.book.description)
})
```

直接实现它：

```jsx
const BookDetail = ({book}) => {
  return (<div className='detail'>
    <h2 className='book-title'>{book.name}</h2>
    <p className='book-description'>{book.description}</p>
  </div>)
}
```

所有测试都通过了！不过这时候让我们回头看看，如何让代码库更好。可以看到最突出的问题是项目结构，我们创建的文件全都暴露在最外层。

### 文件结构

我们的文件结构还是扁平的——组件与组件之间没有继承关系，都在同一个文件夹下。这是一种坏味道。让开发者很难立刻找到需要的文件。来做一下重构。

```text
// 现在的文件结构
src
├── App.js
├── BookDetail.jsx
├── BookDetail.test.jsx
├── BookDetailContainer.jsx
├── BookList.jsx
├── BookList.test.jsx
├── BookListContainer.jsx
├── hooks.js
└── index.js
```

对于一个应用来说有很多种组织文件的风格。在我为不同项目尝试了多种拆分方式之后，发现按功能拆分应用更好用。

#### 模块化

那么我们就按功能定义两个独立文件夹：*BookDetail* 和 *BookList*：

```text
src
├── App.js
├── BookDetail
│   ├── BookDetail.jsx
│   ├── BookDetail.test.jsx
│   └── BookDetailContainer.jsx
├── BookList
│   ├── BookList.jsx
│   ├── BookList.test.jsx
│   └── BookListContainer.jsx
├── hooks.js
└── index.js
```

这种结构很棒，而且更有可读性，便于开发者定位需要改动的组件位置。

## 测试数据

你可能发现了在功能测试中清理全部数据带来了一些问题。运行完测试之后你在浏览器中再次进入页面，会发现没有数据。

为了解决这个问题我们需要用 json-server 再加入一个数据库文件 *books.json* 放在 *stub-server* 下：

```json
{
  "books": [
    {"name": "Refactoring", "id": 1, "description": "Martin Fowler's Refactoring defined core ideas and techniques that hundreds of thousands of developers have used to improve their software."},
    {"name": "Domain-driven design", "id": 2, "description": "Explains how to incorporate effective domain modeling into the software development process."},
    {"name": "Building Microservices", "id": 3, "description": "Author Sam Newman provides you with a firm grounding in the concepts while diving into current solutions for modeling, integrating, testing, deploying, and monitoring your own autonomous services."},
    {"name": "Acceptance Test Driven Development with React", "id": 4, "description": "This book describes how to apply the Acceptance Test Driven Development when developing a Web Application named bookish with React / Redux and other tools in react ecosystem."}
  ]
}
```

把 *package.json* 中的 `stub-server` 脚本命令改为：

`json-server --watch books.json --port 8080`

使用 `npm run stub-server` 启动服务。

这时也要重新运行端到端测试。犹豫我们改变了书籍列表的数据，我们也就需要修改测试中的预期。由于服务器模拟出了全部数据，所以这里不需要 `beforeEach` 和 `afterEach`。

## 完善 UI

我们现在完成了两个有趣且有挑战性的功能。然而，用户操作界面如下图一样朴素，需要加点样式。

![](images/chapter6/2.png)

Material-UI 提供了许多基础和进阶 UI 组件，还有一些 helper 方法例如 `responsive` 网格系统。

### 使用 `Grid` 组件系统

使用 `Grid` 和 `Card` 组件美化 `BookList`：

```jsx
import React from 'react'
import {
  Button,
  Card,
  CardActionArea,
  CardActions,
  CardContent,
  Grid,
  Typography
} from '@material-ui/core'
import { Link } from 'react-router-dom'

const BookList = ({ loading, error, books }) => {
  const classes = useStyles()
  if (loading) {
    return <p>Loading...</p>
  }
  
  if (error) {
    return <p>Error...</p>
  }

  return <div data-test='book-list' className={classes.root}>
    <Grid container spacing={3}>
      {
        books.map(book => (<Grid item xs={4} sm={4} key={book.id} className='book-item' >
          <Card>
            <CardActionArea>
              <CardContent>
                <Typography gutterBottom variant='h5' component='h2' className={classes.name}>
                  {book.name}
                </Typography>
                <Typography variant='body2' color='textSecondary' component='p' className={classes.description}>
                  {book.description}
                </Typography>
              </CardContent>
            </CardActionArea>
            <CardActions>
              <Button size='small' color='primary'>
                <Link to={`/books/${book.id}`}>View Details</Link>
              </Button>
            </CardActions>
          </Card>
        </Grid>))
      }
    </Grid>
  </div>
}
```

代码是有点多，但大部分都是修饰性标签。

### 完善组件样式

为了完成这一步，我们需要使用 Material-UI 的 `makeStyles` 函数，它可以通过函数组件的钩子式的调用来连接样式表。

```jsx
const useStyles = makeStyles(theme => ({
  root: {
    flexGrow: 1,
  },
  paper: {
    padding: theme.spacing(2),
    textAlign: 'center',
    color: theme.palette.text.secondary,
  },
  name: {
    maxHeight: 30,
    overflow: 'hidden',
    textOverflow: 'ellipsis',
  },
  description: {
    maxHeight: 40,
    overflow: 'hidden',
    textOverflow: 'ellipsis',
  }
}))
```

我们只需要在使用样式的组件最开始调用 `useStyles` 来生成类名，然后赋值给组件的 `className` 属性：

`const classes = useStyles()`

![](images/chapter6/3.png)

## 处理默认值

不过现在有一个需求变动：后端提供的数据中有些字段可能是 `null` 值，这需要我们进行处理。例如，不能保证 `description` 字段一直存在（可能是空字符串或是 `null`）。以防万一，我们可以用书名当做书籍描述作为后备。

### 由 `undefined` 引起的失败测试

基于上面的情况我们可以添加一个测试来固定它，`props` 提供的数据不包含 `description` 字段：

```jsx
it('displays the book name when no description was given', () => {
  const props = {
    boos: {
      name: 'Refactoring'
    }
  }
  const { container } = render(<BookDetail {...props} />)

  const description = container.querySelector('p.book-description')
  expect(description.innerHTML).toEqual(props.book.name)
})
```

测试结果可能如下图所示：

![](images/chapter6/4.png)

修改一下具体实现：

```jsx
const BookDetail = ({book}) => {
  return (<div className='detail'>
    <h2 className='book-title'>{book.name}</h2>
    <p className='book-description'>{book.description ? book.description : book.name}</p>
  </div>)
}
```

注意这里使用了三元运算符。现在看起来很直观，但是一旦涉及到逻辑改动很快就会复杂起来。更好的做法是把表达式提取成一个单独的函数。例如，我们使用提取函数的手法把潜在的变化隔离成一个纯计算函数。

```jsx
const getDescriptionFor = (book) => {
  return book.description ? book.description : book.name
}

const BookDetail = ({book}) => {
  return (<div className='detail'>
    <h2 className='book-title'>{book.name}</h2>
    <p className='book-description'>{getDescriptionFor(book)}</p>
  </div>)
}
```

这个分离渲染和计算的方法，可以让代码变得更易测试和更可读。

## 最后的变化

现在需要考虑另一个变化：如果 `description` 的长度超过 300 个字，我们需要在 300 个字处截断内容并展示 `show more ...` 链接。用户点击链接即可看到完整内容。

可以为这种情景加一个测试：

```jsx
it('Shows *more* link when description is too long', () => {
  const props = {
    book: {
      name: 'Refactoring',
      description: 'The book about how to do refactoring ....'
    }
  }
  const { container } = render(<BookDetail {...props} />)
  const link = container.querySelector('a.show-more')
  const title = container.querySelector('p.book-description')

  expect(link.innerHTML).toEqual('Show more')
  expect(title.innerHTML).toEqual('The book about how to do refactoring ....')
})
```

这个测试也将驱动我们贴合需求的实现并修改代码。一旦所有测试通过，我们就可以重构了：提取函数，创建新文件，移动函数或类，重命名变量或者修改文件结构等等。

这是一个永无止境的过程。我们永远有提升的空间。当我们时间充足，我们可以重复进行这一过程，直到代码变得干净整洁，且具备自文档性。

## 总结

本章中，我们使用验收测试的方式驱动实现了书籍详情功能；学习了如何渐进式的重构。下一章我们将深入学习 stub 的测试方法。
