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

### 我们做了什么？

## 继续优化

## 总结