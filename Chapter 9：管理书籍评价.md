在真实项目中，我们通常要解决一些资源类型管理的问题。一个广告管理系统可能需要管理活动时间表的增删改查。HR 系统可能需要管理雇佣记录的增删改查。如果你仔细观察这些系统想要解决的问题，你会发现一个共同的模式：它们都要对一些资源使用 CRUD（增删改查）。

虽然但是，也不是所有系统都需要全部应用这四项操作；如果是一个严格系统，可能会不允许删除数据——开发者通常会设置一个标记字段来指示数据失效，但数据本身依然存在，只是无法被 GUI 获取展示。

本章中，我们将会学习如何应用经典的 CRUD 操作。目的是开发 Bookish 中对书籍进行评价的数据资源，并且使用 ATDD 来开发。

## 业务需求

书籍详情页包含了关于书籍的一些关键信息，书名，描述，封面等等。但是我们还想要一些信息来帮助用户更了解一本书——比如其他用户对书籍的评价。一般来说，一本书有许多评价。这些用户对一本书有强烈的表达欲。不过评价可能是正面的也可能是负面的。所以，为了直观展示，评价通常与评分一起出现。

让我们从一个最简单的暂无评价场景出发。我们需要渲染一个空容器——可以叫做 `reviews-container`。

### 从一个空列表开始

先写测试：

```jsx
import React from 'react'
import ReviewList from './ReviewList'
import { render } from '@testing-library/react'
import toBeInTheDocument from '@testing-library/jest-dom'

describe('ReviewList', () => {
  it('renders an empty list', () => {
    const props = {
      reviews: []
    }
    const { container } = render(<ReviewList {...props} />)
    const reviews = container.querySelector('[data-test="reviews-container"]')
    
    expect(reviews).toBeInTheDocument()
  })
})
```

简单的实现：

```jsx
import React from 'react'

const ReviewList = () => {
  return (<div data-test='reviews-container'></div>)
}

export default ReviewList
```

### 渲染静态列表

第二个测试用例就要包含一些 mock 数据了：

```jsx
it('renders a list when data is passed', () => {
  const props = {
    reviews: [
      { name: 'Juntao', date: '2018/06/21', content: 'Excellent work, really impressed by your efforts' },
      { name: 'Abruzzi', date: '2018/06/22', content: 'What a great book' }
    ]
  }
  const { container } = render(<ReviewList {...props} />)
  const reviews = container.querySelectorAll('[data-test="reviews-container"] .review')
  
  expect(reviews.length).toBe(2)
  expect(reviews[0].innerHTML).toEqual('Juntao')
})
```

这条测试声明了外部如何使用这个组件（传递一个评价的数组，数组中的每一项都包含 `name`, `date`, `content` 字段）。这样的测试可以帮助别的开发者不用看组件源码就能复用组件。

一个简单的 `map` 函数就可以让测试通过。不过 React 的循环渲染需要一个 `key` 属性，可以结合 `name` 和 `date` 作为 `key`；后面的部分我们可以给评价一个 `id` 然后通过后端 API 把数据返回前端：

```jsx

import React from 'react'

const ReviewList = () => {
  return (<div data-test='reviews-container'>
    {reviews.map(
      review => <div key={review.name + review.date} className='review'>{review.name}</div>
    )}
  </div>)
}

export default ReviewList
```

### 使用评价组件

我们需要把 `ReviewList` 与 `BookDetail` 结合起来。不过还是要先写测试。

我们可以在 *BookDetail.test.js* 中新增测试用例：

```jsx
it('renders reviews', () => {
  const props = {
    name: 'Refactoring',
    description: 'Martin Fowler’s Refactoring defined core ideas and techniques that hundreds of thousands of developers have used to improve their software.',
    reviews: [
      {
        name: 'Juntao',
        date: '2018/06/21',
        content: 'Excellent work, really impressed by your efforts'
      }
    ]
  }
  const { container } = render(<BookDetail {...props} />)
  const reviews = container.querySelectorAll('[data-test="reviews-container"] .review')
  
  expect(reviews.length).toBe(1)
  expect(reviews[0].innerHtml).toEqual('Juntao')
})
```

发现了么？新的书籍详情包含了 `reviews` 字段。实现方面，在 `BookDetail` 中引入 `ReviewList` 组件：

```jsx
import React from 'react'
import ReviewList from './ReviewList'

const BookDetail = ({book}) => {
  return (<div className='detail'>
    <h2 className='book-title'>{book.name}</h2>
    <p className='book-description'>{book.description}</p>
    {book.reviews && <ReviewList reviews={book.reviews}/>}
  </div>)
}

export default BookDetail
```

### 填充书籍评价表单

我们可以生成一些静态数据返回给 `BookDetail` 组件做展示，但如果我们能展示一些真实的用户数据显然更好。所以我们需要一个简单的表单，用户可以使用表单提交自己的想法。现在我们只需要两个输入框和一个提交按钮。第一个输入框输入用户名（可以使 e-mail），第二个输入框（textarea）输入用户评价内容。

在 *BookDetail.test.js* 中新增一条测试用例：

```jsx
it('render review from', () => {
  const props = {
    book: {
      name: 'Refactoring',
      description: 'Martin Fowler’s Refactoring defined core ideas and techniques that hundreds of thousands of developers have used to improve their software.',
    }
  }
  const {container} = render(<BookDetail {...props} />)
  const form = container.querySelector('form')
  const nameInput = container.querySelector('input[name="name"]')
  const contentTextArea = container.querySelector('textarea[name="content"]')
  const submitButton = container.querySelector('button[name="submit"]')
  
  expect(form).toBeInTheDocument()
  expect(nameInput).toBeInTheDocument()
  expect(contentTextArea).toBeInTheDocument()
  expect(submitButton).toBeInTheDocument()
})
```

确保 `<form>` 标签的位置在书籍描述和评价之间。然后使用 material-ui 提供的 `TextField` 和 `Button` 组件：

```jsx
const [name, setName] = useState('')
const [content, setContent] = useState('')

return (<div className='detail'>
  <h2 className='book-title'>{book.name}</h2>
  <p className='book-description'>{book.description}</p>
  <form noValidate autoComplete='off'>
    <TextField
      label='Name'
      name='name'
      margin='normal'
      variant='outlined'
      value={name}
      onChange={e => setName(e.target.value)}
    />
    <TextField
      label='Content'
      name='content'
      margin='normal'
      variant='outlined'
      multiline
      rowsMax='4'
      value={content}
      onChange={e => setContent(e.target.value)}
    />
    <Button variant='contained' color='primary' name='submit'>
      Submit
    </Button>
  </form>

  {book.reviews && <ReviewList reviews={book.reviews}/>}
</div>)
```

## 端对端测试

你应该已经注意到了我们写的这个功能是从 `ReviewList` 的单元测试开始的。这是因为现在所有的改动都还是静态的——暂时还没有用户行为交互。不过你也可以从端到端测试开始——自上向下——或者像如今这样自下向上。我推荐从组件测试开始，因为这样的反馈更快一点，快速驱动我们的实现。

端到端测试可以如下描述：去到书籍详情页，找到输入框，向输入框填充一些内容然后点击提交按钮。最终，我们期望内容被提交并被展示在页面上：

```js
it('Write a review for a book', () => {
  gotoNthBookInTheList(0)
  checkBookDetail('Refactoring')
  
  cy.get('input[name="name"]').type('Juntao Qiu')
  cy.get('textarea[name="content"]').type('Excellent work!')
  cy.get('button[name="submit"]').click()
  
  cy.get('div[data-test="reviews-container"] .review').should('have.lengeth', 1)
})
```

点击后测试会失败（如下图），这是因为填充的数据没有发送到服务端保存起来，服务端也没有返回新的评价数据进行重绘。

![](images/chapter9/1.png)

为了实现这个测试，我们需要去 Redux 中新增一个 action。

### 新增 action

我们已经学习了 actions 可以接管所有网络活动和行为。所以首先定义一个创建评价的 action：

```js
it('Save a review for a book', () => {
  const review = {
    name: 'Juntao Qiu',
    content: 'Excellent work!'
  }
  axios.post = jest.fn().mockImplementation(() => Promise.resolve({}))
  const store = mockStore({ books: [], term: '' })
  
  return store.dispatch(saveReview(1, review)).then(() => {
    expect(axios.post).toHaveBeenCalledWith('http://localhost:8080/books/1', review)
  })
})
```

假设当触发 `http://localhost:8080/books/1` `POST` 请求时会把一些数据发送给后端，在 `id` 为 1 的书籍下创建一条评价。

```json
{
  "name": "Juntao Qiu",
  "content": "Excellent work!"
}
```

创建一个异步 action 对现在的我们来说应该很轻松了吧：

```js
export const saveReview = (id, review) => {
  return (dispatch) => {
    dispatch({type: types.SAVE_BOOK_REVIEW_PENDING})
    return axios.post(`http://localhost:8080/books/${id}`, review).then((res) => {
      dispatch({type: types.SAVE_BOOK_REVIEW_SUCCESS, payload: res.data})
    }).catch((err) => {
      dispatch({type: types.SAVE_BOOK_REVIEW_FAILED, err: err.message})
    })
  }
}
```

然后我们在 `BookDetail` 组件中加入 `onClick` 事件：

```jsx
<Button
  variant='contained'
  color='primary'
  name='submit'
  onClick={() => dispatch(actions.saveReview(book.id, {name, content}))}
>
  Submit
</Button>
```

`BookDetail` 的单元测试现在可能会抛出异常，因为 `useDispatch` 钩子只能在 `Provider` 标签内使用。可以通过使用之前定义的 `renderWithProvider` 来修复这个问题。

### 自定义 json-server

之前的工作中我们使用 json-server 简化了后端 API 的功能。现在需要对它进行一些小提升来实现新需求。我们期望评价数据是一本书籍数据的子数据，可以通过 `/books/1/reviews` 来请求特定书籍的评价数据。

另外，`/books/1` 请求到的数据中也要内嵌评价数据。这会让书籍详情页渲染评价内容更方便。新增的 API 可以通过在 json-server 定义一个新路由实现：

```js
server.use(jsonServer.rewriter({
  '/books/:id': '/books/:id?_embed=reviews'
}))

server.use(router)
```

然后只要访问 `/books/1`，返回结果中就会带着评价数据。

这样的请求：

`curl http://localhost:8080/books/1`

会受到这样的返回：

```json
{
  "name": "Refactoring",
  "id": 1,
  "description": "Refactoring",
  "reviews": [
    {
      "name": "Juntao",
      "content": "Very great book",
      "bookId": 1,
      "id": 1
    }
  ]
}
```

做的不错！而且现在如果向 `http://localhost:8080/books/1/reviews` 发送一些数据，就会在 `id` 为 1 的书籍下创建一条评价数据。

所以现在就可以通过表单创建评价了。注意一下服务器返回的 201 http 码的意思是评价数据被接受（创建成功）。

![](images/chapter9/2.png)

当然了，创建完成后需要刷新页面才能看到新增的评价：

```jsx
export const saveReview = (id, review) => {
  const config = {
    herders: {
      'Content-Type': 'application/json'
    }
  }
  
  return (dispatch) => {
    dispatch({type: types.SAVE_BOOK_REVIEW_PENDING})
    return axios
      .post(`http://localhost:8080/books/${id}/reviews`, JSON.stringify(review), config)
      .then((res) => {
        dispatch({type: types.SAVE_BOOK_REVIEW_SUCCESS, payload: res.data})
        dispatch(fetchABook(id))
      })
      .catch((err) => {
        dispatch({type: types.SAVE_BOOK_REVIEW_FAILED, err: err.message})
      })
  }
}
```

要注意的是这里多加了一行 `dispatch(fetchABook(id))`。它是用来更新评价信息。不过重新运行测试会发现创建评价会失败，这是因为测试用例的上一次执行结果没有清理。

这是一个重复 id 的问题，解决它首先需要定义一个映射，映射关系写在 *server.js* 中：

```js
const relations = {
  'books': 'reviews'
}
```

然后定义一个函数来生成嵌套路由，路由可以根据给定关系动态生成：

```js
const buildRewrite = (relations) => {
  return _.reduce(relations, (sum, embed, resources) =>{
    sum[`/${resources}/:id`] = `/${resources}/:id?_embed=${embed}`
    return sum
  }, {})
}

server.use(jsonServer.rewriter(buildRewrite(relations)))
```

现在我们可以通过额外加入 `DELETE` 请求的步骤清理嵌入资源。首先，检查嵌入式资源中是否包含需要删除的数据。如果包含，清理它们。

```js
server.use((req, res, next) => {
  if (req.method === 'DELETE' && req.query['_cleanup']) {
    const db = router.db
    db.set(req.entity, []).write()
    
    if (relations[req.entity]) {
      db.set(relations[req.entity], []).write()
    }
    res.sendStatus(204)
  } else {
    next()
  }
})
```

然后在测试中使用 `afterEach` 来清理：

```js
afterEach(() => {
  return axios.delete('http://localhost:8080/books?_cleanup=true').catch(err => err)
})
```

现在就不用担心某条测试导致其他测试失败的问题了。

### 重构

我们已经完成了创建评价的实现和删除。测试覆盖率也保持住了。因为这些测试的存在，我们可以开始重构代码了。首先 `BookDetail` 组件中，表单组件可以放在属于它自己的文件中：

```jsx
const ReviewForm = ({id}) => {
  const [name, setName] = useState('')
  const [content, setContent] = useState('')
  
  const dispatch = useDispatch()

  return (
    <form noValidate autoComplete='off'>
      <TextField
        label='Name'
        name='name'
        margin='normal'
        variant='outlined'
        value={name}
        onChange={e => setName(e.target.value)}
      />
      <TextField
        label='Content'
        name='content'
        margin='normal'
        variant='outlined'
        multiline
        rowsMax='4'
        value={content}
        onChange={e => setContent(e.target.value)}
      />
      <Button
        variant='contained'
        color='primary'
        name='submit'
        onClick={() => dispatch(actions.saveReview(id, {name, content}))}
      >
        Submit
      </Button>
    </form>
  )
}

export default ReviewForm
```

提取组件后 `BookDetail` 就变得整洁多了：

```jsx
const BookDetail = ({book}) => {
  return  (<div className='detail'>
    <h2 className='book-title'>{book.name}</h2>
    <p className='book-description'>{book.description}</p>

    <ReviewForm id={book.id} />

    {book.reviews && <ReviewList reviews={book.reviews}/>}
  </div>)
}
```

cypress 的验收测试中，也可以提取出来一些 helper 函数来简化测试用例：

```js
const composeReview = (name, content) => {
  cy.get('input[name="name"]').type(name)
  cy.get('textarea[name="content"]').type(content)
  cy.get('button[name="submit"]').click()
}

const checkReview = () => {
  cy.get('div[data-test="reviews-container"] .review').should('have.length', 1)
}

it('Write a review for a book', () => {
  gotoNthBookInTheList(0)
  checkBookDetail()
  composeReview('Juntao Qiu', 'Excellent work!')
  checkReview()
})
```

现在书籍详情页差不多是下图的样子：

![](images/chapter9/3.png)

## 增加更多表单字段

如果仔细查看评价，会发现缺少了一些关键信息：用户名，创建时间。需要完成这些字段：

```js
expect(reviews.length).toBe(2)
expect(reviews[0].querySelector('.name').innerHTML).toEqual('Juntao')
expect(reviews[0].querySelector('.date').innerHTML).toEqual('2018/06/21')
expect(reviews[0].querySelector('.content').innerHTML).toEqual('Excellent work, really impressed by your efforts')
```

实现很简单：

```jsx
return (<div data-test='reviews-container'>
  {
    reviews.map((review, index) => (
      <div key={index} className='review'>
        <span className='name'>{review.name}</span>
        <span className='date'>{review.date}</span>
        <p className='content'>{review.content}</p>
      </div>
    ))
  }
  </div>)
```

不过评价的部分还可以单独提取出一个独立组件 *Review.jsx*：

```jsx
const Review = ({review}) => {
  return (
    <div key={index} className='review'>
      <span className='name'>{review.name}</span>
      <span className='date'>{review.date}</span>
      <p className='content'>{review.content}</p>
    </div> 
  )
}

export default Review
```

使用的地方就可以简写成：

```jsx
return (<div data-test='reviews-container'>
  {
    reviews.map((review, index) => <Review review={review} />)
  }
  </div>)
```

渲染评价的全部逻辑都移动到它自己的组件内部，因此也可以拆分出来单独的组件测试了：

```jsx
import Review from './Review'

describe('Review', () => {
  it('renders', () => {
    const props = {
      review: {
        name: 'Juntao',
        date: '2018/06/21',
        content: 'Excellent work, really impressed by your efforts'
      }
    }
    const {container} = render(<Review {...props} />)
    const review = container.querySelector('.review')

    expect(review.querySelector('.name').innerHTML).toEqual('Juntao')
    expect(review.querySelector('.date').innerHTML).toEqual('2018/06/21')
    expect(review.querySelector('.content').innerHTML).toEqual('Excellent work, really impressed by your efforts')
  })
})
```

这样可以更简单的测试不同数据。假设明天产品负责人决定要展示相对时间（“发表于 5 分钟前”，“发表于昨天”），修改现有逻辑的时候修改范围就可以只限定在 `Review` 组件中。

现在所有测试都通过了。代码简洁且内聚，责任明确。覆盖率很高的测试也意味着重构时不用担心破坏现有功能。

## 编辑评价

`Review` 组件提供了基础的展示。不过在真实场景中，用户可能会修改一些错别字或者是完全重写评价。所以我们需要允许用户编辑已经发布的评价。

我们需要加一个 Edit 按钮，用户点击按钮后文字内容会变成 Submit，提交后，重新变回 Edit。先写测试：

```jsx
it('editing', () => {
  const props = {
    review: {
      name: 'Juntao',
      date: '2018/06/21',
      content: 'Excellent work, really impressed by your efforts'
    }
  }
  const {getByText} = render(<Review {...props} />)
  const button = getByText('Edit')
  
  expect(button.innerHTML).toEqual('Edit')
  
  userEvent.click(button)
  
  expect(button.innerHTML).toEqual('Submit')
})
```

`userEvent.click` 可以模拟点击事件，这样就能验证按钮的文字变化了。我们通过引入一个组件状态来实现这个功能：

```jsx
const [editing, setEditing] = useState(false)
```

变化产生的时候只需要转换 `editing` 的布尔值即可。渲染方式上，可以使用三元表达式：

```jsx
<Button variant='contained' color='primary' name='submit' onClick={() => setEditing(!editing)}>
  {!editing ? 'Edit' : 'Submit'}
</Button>
```

用户点击 Edit 按钮后会出现一个 textarea，其内容是已经发布的评价信息：

```jsx
it('copy content to a textarea for editing', () => {
  const props = {
    review: {
      name: 'Juntao',
      date: '2018/06/21',
      content: 'Excellent work, really impressed by your efforts'
    } 
  }
  const {getByText, container} = render(<Review {...props} />)
  const button = getByText('Edit')
  const content = container.querySelector('p.content')
  const editingContent = container.querySelector('textarea[name="content"]')

  expect(content).toBeInTheDocument()
  expect(container.querySelector('textarea[name="content"]')).not.toBeInTheDocument()
  
  userEvent.click(button)

  expect(content).not.toBeInTheDocument()
  expect(container.querySelector('textarea[name="content"]')).toBeInTheDocument()
  expect(container.querySelector('textarea[name="content"]').innerHTML).toEqual('Excellent work, really impressed by your efforts')
})
```

接下来实现同样引入一个新状态：

```jsx
const [content, setContent] = useState(review.content)

//......

{!editing 
  ? <p className='content'>{review.content}</p> 
  : (<TextField
    name='content'
    label='Content'
    margin='normal'
    variant='outlined'
    multiline
    rowsMax='4'
    value={content}
    onChange={e => setContent(e.target.value)}
  />)
}
```

现在 `Review` 组件有了两种不同的状态：查看和编辑。状态切换是在点击 Edit 按钮时实现的。具体的评价内容存储在后端，我们要定义一个 action 来获取。

### Action——保存评价

与创建评价、保存评价一样，我们需要向后端发送请求。好消息是 json-server 已经提供了这个功能。向 `http://localhost:8080/reviews/{id}` 发送 `PUT` 请求就可以更新评价。当然，还是先写 action 的测试：

```js
it('Update a review for a book', () => {
  const config = {
    herders: { 'Content-Type': 'application/json' }
  }
  const review = {
    name: 'Juntao Qiu',
    content: 'Excellent work!'
  }
  
  axios.put = jest.fn().mockImplementation(() => Promise.resolve({}))
  const store = mockStore({list: {books: [], term:''}})
  return store.dispatch(updateReview(1, review)).then(() => {
    expect(axios.put).toHaveBeenCalledWith('http://localhost:8080/reviews/1', JSON.stringify(review), config)
  })
})
```

这里依然是 mock 了 `axios.put`。通常来说，如果需要修改某些已存在资源，就需要使用 `PUT` 请求。

```js
export const updateReview = (id, review) => {
  const config = {
    headers: {'Content-Type': 'application/json'}
  }
  
  return (dispatch) => {
    dispatch({type: types.SAVE_BOOK_REVIEW_PENDING})
    return axios.put(`http://localhost:8080/reviews/${id}`, JSON.stringify(review), config).then((res) => {
      dispatch({type: types.SAVE_BOOK_REVIEW_SUCCESS, payload: res.data})
    }).catch((err) => {
      dispatch({type: types.SAVE_BOOK_REVIEW_FAILED, err: err.message})
    })
  }
}
```

这里复用了，`SAVE_BOOK_REVIEW` 类型。

### 集成测试

现在所有准备工作都完成了，是时候组装到一起了。我们需要确保点击 Submit 时，会触发保存 action：

```jsx
// ......
const props = {
  bookId: 123,
  review: {
    name: 'Juntao',
    date: '2018/06/21',
    content: 'Excellent work, really impressed by your efforts'
  }
}
const {getByText, container} = renderWithProvider(<Review {...props} />)
userEvent.click(getByText('Edit'))

const content = container.querySelector('textarea[name="content"]')
userEvent.type(content, 'Fantastic work')

userEvent.click(getByText('Submit'))
// ......
```

现在唯一的问题就剩下：我们如何验证按钮点击后可以触发正确的 action。jest 提供了多种方式来设置 mock 和 stub。在这里，我们可以引入真实的 action 然后覆写它的行为，这样就不用发送真实的网络请求，然后我们就可以验证 `updateReview` 是否被调用了：

```jsx
import * as actions from '../redux/actions/actions'

it('send requests', async () => {
  const fakeUpdateReview = () => {
    return () => {
      return Promise.resolve({})
    }
  }
  jest.spyOn(actions, 'updateReview').mockImplementation(() => fakeUpdateReview)
  
  // ......

  const {getByText, container} = renderWithProvider(<Review {...props} />)
  userEvent.click(getByText('Edit'))

  const content = container.querySelector('textarea[name="content"]')
  userEvent.type(content, 'Fantastic work')

  userEvent.click(getByText('Submit')) 
  
  expect(actions.updateReview).toHaveBeenCalledWith(123, {content: 'Fantastic work'})
})
```

`updateReview` action 本身的行为已经在单元测试中验证过了，我们可以对它的功能放一百个心。接着来实现这整个功能：

```jsx
import {useDispatch} from 'react-redux'
import * as actions from '../redux/actions/actions'

const Review = ({review}) => {
  const [editing, setEditing] = useState(false)
  const [content, setContent] = useState(review.content)

  const dispatch = useDispatch()

  const clickHandler = () => {
    if(editing) {
      dispatch(actions.updateReview(review.id, {content}))
    }
    setEditing(!editing)
  }
  return //......
}
```

![](images/chapter9/4.png)

## 总结

非常不错，我们已经完成了整个评价模块。这个模块包含很多组件：评价列表（每一条评价详情），添加评价的表单，修改已有评价。

这一部分，我们尝试了一种 TDD 的新方式——先写脱离具体组件和具体 action 的单元测试，然后写集成测试来确保每一个分离的部分都正确的组合起来了。
