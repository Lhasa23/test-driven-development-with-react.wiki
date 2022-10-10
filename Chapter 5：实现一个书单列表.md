我们的第一个需求是开发一个书籍列表。从验收测试的角度看，我们必须要保证首页包含一个书籍列表——我们不需要关注实现的具体技术栈。页面是动态生成或是静态 HTML 也不重要，只需要一个书籍列表展示在页面上就够了。

## 书籍列表的验收测试

### 书籍列表

首先，在 *bookish.spec.js* 文件的 `describe` 中新增一个测试用例：

```js
it('Shows a book list', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div[data-test="book-list"]').should('exist');
  cy.get('div.book-item').should('have.length', 2);
})
```

我们期望页面上包含一个具有 `data-test="book-list"` 属性的容器，容器中有几个 `.book-item` 元素。如果现在运行测试（`npm run e2e`)，测试必然是失败的。跟着 TDD 的步骤，我们需要最简单的实现代码让测试通过：

```jsx
// ...
<Typography variant='h2' component='h2' data-test='heading'>
  Bookish
</Typography>
<div data-test='book-list'>
  <div className='book-item'>
  </div>
  <div className='book-item'>
  </div>
</div>
// ...
```

### 验证书名

现在测试通过了。正如我们看到的这样，我们通过测试驱动了 HTML 结构的开发。现在添加另一个期望：

```js

it('Shows a book list', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div[data-test="book-list"]').should('exist');
  cy.get('div.book-item').should((books) => {
    expect(books).to.have.length(2);
    
    const titles = [...books].map(x => x.querySelector('h2').innerHTML);
    expect(titles).to.deep.equal(['Refactoring', 'Domain-driven design'])
  })
})
```

为了让这个测试通过，我们可以再一次写死代码：

```jsx
<div data-test='book-list'>
  <div className='book-item'>
    <h2 className='title'>Refactoring</h2>
  </div>
  <div className='book-item'>
    <h2 className='title'>Domain-driven design</h2>
  </div>
</div>
```

测试再次通过了。现在是时候回顾代码，识别一下坏味道并做一些必要的重构。

### 重构——提取函数

首先，把所有 `.book-item` 元素提取为一个 `render` 函数可能不是很理想。那么我们可以用循环渲染来生成 HTML 内容。

静态的重复对于一个追求干净代码的开发者来说很难被接受。因此我们提取变量并用 `map` 来渲染：

```jsx
function App() {
  const books = [{ name: 'Refactoring' }, { name: 'Domain-driven design' }]
return (
  <div>
    <Typography variant='h2' component='h2' data-test='heading'>
      Bookish
    </Typography>
    <div data-test='book-list'>
      {
        books.map(book => (<div className='book-item'>
          <h2 className='title'>{book.name}</h2>
        </div>))
       }
    </div>
  </div>)
}
```

然后我们可以提取调用 `map` 的部分变成一个函数，循环渲染参数传进来的书籍对象数组：

```js
const renderBooks = (books) => {
  return <div data-test='book-list'>
    {
      books.map(book => (<div className='book-item'>
        <h2 className='title'>{book.name}</h2>
      </div>))
    }
  </div>
}
```

之后每次需要渲染书籍列表的时候，就调用这个方法并传递书籍对象数组即可：

```jsx
// ...
<Typography variant='h2' component='h2' data-test='heading'>
  Bookish
</Typography>
{renderBooks(books)}
// ...
```

我们的测试仍然通过。我们优化了内部实现却没有破坏外部表现。这是一次对于 TDD 优点的良好示范：更轻松更安全的优化代码。

### 重构——提取组件

现在代码更加干净整洁，但其实它还能变得更好。一个可行的方式就是将代码模块化；抽象的粒度可以基于组件而非函数。例如，我们使用 `rnderBooks` 函数来渲染书籍列表的数组，那么我们就可以抽象出一个 `BookList` 组件来实现同样的效果。创建一个 *BookList.js* 文件，然后把 `renderBooks` 函数移入其中。

React 16 之后的版本允许我们创建函数式组件。通过纯函数实现组件更加简单（代码量更少）。

```jsx
// BookList.js
import React from 'react';

const BookList = ({books}) => {
  return <div data-test='book-list'>
    {
      books.map(book => (<div className='book-item'>
        <h2 className='title'>{book.name}</h2>
      </div>))
    }
  </div>;
}
export default BookList;
```

现在我们吧之前的函数调用替换成自定义组件：

```jsx
function App() {
  const books = [
    { name: 'Refactoring' },
    { name: 'Domain-driven design' }
  ];

  return (
    <div>
      <Typography variant='h2' component='h2' data-test='heading'>
        Bookish
      </Typography>
      <BookList books={books} />
    </div>
  );
}
```

通过这次重构，我们的代码变得更有声明性也更容易理解。另外，我们的测试仍然是通过的。使用 TDD 我们可以大胆修改代码，不用担心破坏现有功能。这给了你修改已有代码和提升代码质量的信心。

## 与书籍服务器对话

一般来说，书籍列表的数据不能写死在代码里。真实项目中数据都存放在远端服务器中，应用需要主动请求。为了让我们的应用以这种方式工作，我们需要：

- 配置一个 stub server 来提供我们需要的书籍数据
- 使用 axios 库从 stub server 中获取数据
- 使用获取到的数据渲染组件

虽然可以使用原生 API `fetch`，但我还是更推荐 axios。因为它提供了语义化的 API（`axios.get`，`axios.put` 之类），而且它利用抽象和垫片（shims）来屏蔽不同浏览器以及同浏览器不同版本之间的差异。

现在我们先进行 stub server。

### Stub Server

一个 stub server 通常用于开发阶段。本书使用 json-server 来实现。它是一个轻量级易上手的 node 包。

#### 建立 json-server

首先，我们需要全局安装这个包：

`npm install json-server --global`

在项目中创建一个空文件夹取名 *stub-server*：

```shell
mkdir -p stub-server
cd stub-server
```

在其中创建 *db.json* 文件并输入以下内容：

```json
{
  "books": [
    {"name": "Refactoring"},
    {"name": "Domain-driven design"}
  ]
}
```

这个文件定义了一个路由，并给该路由赋予了一些数据。现在我们可以启动 server：

`json-server --watch db.json --port 8080`

如果你打开浏览器访问 http://localhost:8080/books 你应该可以看到下面的内容：

```text
[
  {
    "name": "Refactoring"
  },
  {
    "name": "Domain-driven design"
  }
]
```

在命令行中使用 `curl` 命令：

`curl http://localhost:8080/books`

同样可以得到上述的返回内容。

#### 确保 Stub Server 可用

我们在 *package.json* 文件中加入运行脚本：

```json
"scripts": {
  "stub-server": "json-server --watch db.json --port 8080"
}
```

现在我们可以通过 `npm run stub-server` 命令来启动 stub server。是时候把书籍列表修改为请求获取数据的方式来渲染了。

### 异步请求

回到项目，先安装一下 axios 库：

`npm install axios --save`

然后把 *App.js* 文件的内容修改为获取请求：

```jsx
import React, { useState, useEffect } from 'react;
import Typography from '@material-ui/core/Typography';
import axios from 'axios';

import BookList from './BookList';

const App = () => {
  const [books, setBooks] = useState([]);

  useEffect(() => {
    const fetchBooks = async () => {
      const res = await axios.get('http://localhost:8080/books');
      setBooks(res.data);
    }
    
    fetchBooks();
  }, [])
  
  return (<div><!-- ... --></div>)
}
```

你可能注意到了这里进行了一个小重构。函数式组件允许我们使用钩子函数 `useState` 和 `useEffect`。`useState` 类似于类组件中的 `this.setState` API。`useEffect` 类似 `setTimeout` 或是 `async` 用来处理远程调用的副作用，在它的回调中，我们定义了发往 localhost:8080/books 的异步请求，一旦数据返回，就会调用 `setBooks` 来给 `books` 赋值；最终吧数据渲染到 `BookList` 中。

请求数据的时候，可以看到 server 控制台中出现了一些输出：

![图 5-1](images/chapter5/1.png)

### 建立与销毁

我们再回看代码和测试。如你所见，测试隐含了一个假设：请求会返回两本书籍数据。`expect(books.length).toEqual(2)` 为什么不能是 `3`？返回的两本书一定是 *Refactoring* 和 *Domain-driven design* 么？这样的假设会给代码带来一定的神秘性。测试中需要尽量避免这样的隐含假设。

我们可以采用创建夹具（fixture）的方式消除假设，夹具可以在每一个测试执行前创建又在每一个测试执行后销毁。

json-server 为实现夹具提供了程序化的方法。我们在 stub server 中加入一些代码。

#### 通过中间件拓展 Stub Book Service

这一步我们需要局部安装 json-server，运行 `npm install json-server --save-dev`。

然后在 *stub-server* 文件夹中创建一个 *server.js* 文件，并在其中加入中间件：

```js
const jsonServer = require('json-server')
const server = jsonServer.create()
const router = jsonServer.router('db.json')
const middlewares = jsonServer.defaults()

server.use((req, res, next) => {
  if (req.method === 'DELETE' && req.query['_cleanup']) {
    const db = router.db
    db.set('books', []).write()
    res.sendStatus(204)
  } else {
    next()
  }
})

server.use(middlewares)
server.use(router)

server.listen(8080, () => {
  console.log('JSON Server is running')
})
```

这个函数会根据接收到的请求方法和请求字符串进行一些反应。如果是 `DELETE` 请求并且请求字符串中有 `_cleanup` 参数，那么它会把 `books` 实体设置为空数组，如同代码所写的一样。

接着通过命令 `node server.js` 运行服务器。

完全版的 stub server 代码在仓库 [https://github.com/abruzzi/react-tdd-mock-server](https://github.com/abruzzi/react-tdd-mock-server) 中。

接着我们就可以使用这个中间件对测试设置和销毁夹具了。在 *bookish.spec.js* 文件顶部的 `describe` 块中加入下面代码：

```js
before(()=> {
  return axios
    .delete('http://localhost:8080/books?_cleanup=true')
    .catch((err) => err)
})

afterEach(() => {
  return axios
    .delete('http://localhost:8080/books?_cleanup=true')
    .catch(err => err)
})

beforeEach(() => {
  const books = [
    { 'name': 'Refactoring', 'id': 1 },
    { 'name': 'Domain-driven design', 'id': 2 }
  ]
  return books.map(item =>
    axios.post('http://localhost:8080/books', item,
      { headers: { 'Content-Type': 'application/json' } }
    )
  )
})
```

同时要确保文件顶部引入了 axios 库。

在所有测试运行之前，发送 `DELETE` 请求 `delete('http://localhost:8080/books?_cleanup=true')` 删除数据库中的所有内容。然后在每一个测试执行前，我们通过 `POST` 请求 `post('http://localhost:8080/books', item, { headers: { 'Content-Type': 'application/json' } })` 向 stub server 插入两本书。最后，每一个测试结束后，把数据清除。

保持 stub server 运行，跑一下测试看看控制台输出是什么。

#### `beforeEach` 与 `afterEach` 钩子

现在我们可以为测试任意修改数据。比如想要加一本名叫 *Building Microservices* 的书：

```js
beforeEach(() => {
  const books = [
    { 'name': 'Refactoring', 'id': 1 },
    { 'name': 'Domain-driven design', 'id': 2 },
    { 'name': 'Building Microservices', 'id': 3 }
  ]
  return books.map(item =>
    axios.post('http://localhost:8080/books', item,
      { headers: { 'Content-Type': 'application/json' } }
    )
  )
})
```

这时我们期望测试验证 3 本书：

```js
it('Shows a book list', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div[data-test="book-list"]').should('exist');
  cy.get('div.book-item').should((books) => {
    expect(books).to.have.length(3);
    const titles = [...books].map(x => x.querySelector('h2').innerHTML);
    expect(titles).to.deep.equal(
      ['Refactoring', 'Domain-driven design', 'Building Microservices']
    )
  })
});
```

## 添加加载中指示器

现在我们的应用从远端拉取数据，而且数据不会立刻获取到。所以我们需要一些加载中状态指示器来提升用户体验。另外，无网络连接（超时）状态也需要一些错误信息。

在开始添加这些代码之前，先想象一下我们如何模拟以下两种情景：

- 慢网络环境下的请求
- 请求失败

不幸的是这两种情景都很难模拟，即使可以，测试与代码也将被紧密的耦合。那么换一个角度来思考：组件有三个状态（加载中，错误，成功），如果我们分别测试这三种状态下的组件行为，那么就可以确保组件功能正常。

### 先重构

为了能轻易的加入新的测试，我们需要先进行一个小重构，现在 *App.js* 中的代码如下：

```js
// App.js
import BookList from './BookList'

const App = () => {
  const [books, setBooks] = useState([]);
  useEffect(() => {
    const fetchBooks = async () => {
      const res = await axios.get('http://localhost:8080/books');
      setBooks(res.data);
    };
    fetchBooks();
  }, []);

  return (
    <div>
      <Typography variant='h2' component='h2' data-test='heading'>
        Bookish
      </Typography>
      <BookList books={books} />
    </div>
  );
}
```

#### 加入更多的状态

如果我们想要处理**加载中**和**错误**的状态，我们需要引入更多的状态：

```js
// App.js
import BookList from './BookList'

const App = () => {
  const [books, setBooks] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(false);
  useEffect(() => {
    const fetchBooks = async () => {
      setError(false);
      setLoading(true);
      try {
        const res = await axios.get('http://localhost:8080/books');
        setBooks(res.data);
      } catch (e) {
        setError(true);
      } finally {
        setLoading(false);
      }
    };
    fetchBooks();
  }, []);

  return (
    <div>
      <Typography variant='h2' component='h2' data-test='heading'>
        Bookish
      </Typography>
      <BookList books={books} />
    </div>
  );
}
```

我们不需要在整个页面展示这两种状态，那就可以把状态移入 *BookListContainer.js* 组件中。

#### 重构——提取组件

```js
// BookListContainer.js
import React, {useEffect, useState} from 'react';
import axios from 'axios';
import BookList from './BookList';

const BookListContainer = () => {
  const [books, setBooks] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(false);
  useEffect(() => {
    const fetchBooks = async () => {
      setError(false);
      setLoading(true);
      try {
        const res = await axios.get('http://localhost:8080/books');
        setBooks(res.data);
      } catch (e) {
        setError(true);
      } finally {
        setLoading(false);
      }
    };
    fetchBooks();
    }, []);
  return <BookList books={books} />
}
export default BookListContainer;
```

然后在 *App.js* 中调用：

```js
const App = () => {
  return (
    <div>
      <Typography variant='h2' component='h2' data-test='heading'>
        Bookish
      </Typography>
      <BookListContainer/>
    </div>
  );
}
```

这么做是不错，但也会带来一个问题，那就是网络请求与渲染耦合了。这会让单元测试非常复杂。所以我们把网络请求与测试解耦。

### 定义一个 React 钩子

React 有自定义钩子的能力。我们可以把网络请求模块提取出来变成自定义钩子。我们创建一个 *hooks.js* 文件来实现：

```js
// hooks.js
export const useRemoteService = (initial) => {
  const [data, setData] = useState(initial);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(false);
  useEffect(() => {
    const fetchBooks = async () => {
      setError(false);
      setLoading(true);
      try {
        const res = await axios.get('http://localhost:8080/books');
        setData(res.data);
      } catch (e) {
        setError(true);
      } finally {
        setLoading(false);
      }
    };
    fetchBooks();
  }, []);
  return {data, loading, error};
}
```

然后在 *BookListContainer.js* 中使用这个钩子：

```js
// BookListContainer.js
const BookListContainer = () => {
  const {data, loading, error} = useRemoteService([]);
  return <BookList books={books} />
}
export default BookListContainer;
```

`useRemoteService` 只需要一个参数，作为书籍列表展示的默认值。代码干净整洁，测试也仍然通过。

#### 使用 `useRemoteServer` 钩子

另外，推荐将 UI 元素整合到一起，这会更方便写单元测试：

```js
// BookListContainer.js
const BookListContainer = () => {
  const {data, loading, error} = useRemoteService([]);
  return <BookList books={books} loading={loading} error={error} />
}
export default BookListContainer;
```

我们通过 `loading` 和 `error` 来控制 `BookList` 组件在不同情况下的展示。在写具体实现之前先写测试。

### 用 react-testing-library 写单元测试

这一部分需要用到一个新的库：

`npm install @testing-library/react --save-dev`

#### 测试加载中状态

在 *src* 目录下创建 *BookList.test.js* 文件：

```js
import React from 'react'
import {render} from '@testing-library/react'
import BookList from './BookList';
describe('BookList', () => {
  it('loading', () => {
    const props = {
      loading: true
    };
    const {container} = render(<BookList {...props} />)
    const content = container.querySelector('p');
    expect(content.innerHTML).toContain('Loading');
  });
});
```

运行 `npm test`，毫无疑问现在测试会失败。现在写一个快速实现：

```js
// BookList.js
const BookList = ({loading, books}) => {
  if(loading) {
    return <p>Loading...</p>
  }
  return <div data-test='book-list'>
    {
      books.map(book => (<div className='book-item'>
        <h2 className='title'>{book.name}</h2>
      </div>))
    }
  </div>;
}
```

#### 测试错误状态

现在测试错误状态：

```js
it('error', () => {
  const props = {
    error: true
  };
  const {container} = render(<BookList {...props} />);
  const content = container.querySelector('p');
  expect(content.innerHTML).toContain('Error');
})
```

```js
// BookList.js
const BookList = ({loading, books}) => {
  if(loading) {
    return <p>Loading...</p>
  }
  if (error) {
    return <p>Error...</p>
  }
  return <div data-test='book-list'>
    {
      books.map(book => (<div className='book-item'>
        <h2 className='title'>{book.name}</h2>
      </div>))
    }
  </div>;
}
```

### 测试期望数据

最后添加 happy path 来确保成功返回数据的场景：

```js
it('render books', () => {
  const props = {
    books: [
      { 'name': 'Refactoring', 'id': 1 },
      { 'name': 'Domain-driven design', 'id': 2 },
    ]
  };
  const { container } = render(<BookList {...props} />);
  const titles = [...container.querySelectorAll('h2')].map(x => x.innerHTML);
  expect(titles).toEqual(['Refactoring', 'Domain-driven design']);
})
```

你可能会疑惑这是否是重复代码——我们不是已经在验收测试中测试了同样的内容么？答案是：没错但两者不完全相同。单元测试中的测试用例可以当做文档来使用；它揭示了组件需要哪些参数，相应的字段和类型。例如，在 `props` 中，很明显可以看出来组件需要 `books` 字段，值为一个数组的书籍列表数据。

现在运行测试时，你可能会看到控制台打印下面这样的警告：

```text
console.error node_modules/react/cjs/react.development.js:172
    Warning: Each child in a list should have a unique 'key' prop.
    
    Check the render method of "BookList." See https://fb.me/react-warning- keys for more information.
        in div (at BookList.jsx:14)
        in BookList (at BookList.test.jsx:32)
        ......
```

这个警告是说：渲染一个列表的时候，React 需要为列表的每一项确定一个唯一的 key 值，就像 id 一样。我们快速修复这个问题。方法就是为循环中的每一个子项添加 `key` 属性。实际项目中可以使用唯一的 ISBN（the International Standard Book Number：国际标准书号）作为书籍 id，`key` 属性也就可以直接使用这个 id。

```js
import React from 'react';

const BookList = ({loading, error, books}) => {
  if(loading) {
    return <p>Loading...</p>
  }
  if(error) {
    return <p>Error...</p>
  }
  return <div data-test='book-list'>
    {
      books.map(book => (<div className='book-item' key={book.id}>
        <h2 className='title'>{book.name}</h2>
      </div>))
    }
  </div>;
}
export default BookList;
```

截止现在，所有测试仍然是通过的。

## 总结

有时，我们可能会发现为代码写测试很复杂：可能有很多的外部依赖。在这种情况下，我们需要先进行重构，把依赖关系提取出来，然后再添加测试。
