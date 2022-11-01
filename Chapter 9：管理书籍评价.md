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

### Redux Action

### 自定义 json-server

### 重构

## 增加字段

## 编辑评价

### Action——保存评价

### 集成测试

## 总结
