在开始本书主题内容之前，我们要提前搭好基础环境。用 create-react-app 来建立项目，安装并配置 Material-UI 框架简化 UI 开发；最后也是最重要的，建立端到端的 UI 测试框架 Cypress。

## 需求分析

本书会从零开始实现一个 Web 应用。我们叫它 Bookish；一个简单的书籍管理应用——如名所示。用户可以通过应用管理书籍列表，可以通过关键字搜索书籍，可以查看书籍详情，可以查看描述、评论以及评分。我们通过 ATDD 的手法完成这些功能。

### 功能 1——书籍列表

实际的项目中的需求颗粒度要比本书示例的大。虽然但是，我们的一个功能中也包含许多用户故事，例如书籍列表，分页，列表样式之类的。我们以一个功能一个故事的颗粒度划分。

- 展示书籍列表

我们可以用下面的格式描述用户故事：作为一名用户，我想要浏览书籍列表，好让我能看看要学什么新东西。

这是一种非常常用的描述用户故事的格式。“作为一名 <角色>”，点出了谁会从这个功能中受益；“我想要 <做什么事情>”，告诉你了用户与系统的关系。最后，“好让 <达到目的>”，隐含了这个功能背后的商业价值。

这种格式能让我们站在客户角度思考，同时告知商业分析者和开发者用户故事中最重要（最有价值）的要点。

验收标准是：

- 假设系统中有十本书，用户要在页面上看到这十本书
- 对每一本书来说，需要展示：书名，作者，价格和评分

验收标准一般可以按下面格式书写：

```text
Given 假定现有 `10` 本书
When  用户浏览首页
Then  用户可以在首页看到这 `10` 本书
And   每一本书至少要包含 `name`, `author`, `price`, `rating` 信息
```

given 条件是应用的当前状态；when 条件意味着用户触发某些操作，例如点击按钮或导航页；then 条件是断言应用的期望效果。

### 功能 2——书籍详情

- 展示书籍详情

作为一名用户，我想要看到书籍详情，好让我能快速获知书籍相关的内容

验收标准是：

- 用户点击书籍列表中的一项，页面会跳转到详情页
- 详情页展示书名，作者，价格，内容描述，评论

### 功能 3——搜索

- 通过书名搜索

作为一名用户，我想要通过书名找到一本书，好让我能快速找到我感兴趣的东西

验收标准是：

- 用户输入 Refactoring 作为搜索关键词
- 书名中包含 Refactoring 的书籍被展示在页面上

### 功能 4——评论

- 在详情页留下新的信息

作为一名用户，我想要给一本书添加评论，好让那些与我兴趣相同的人决定是否阅读本书

验收标准是：

- 用户可以在详情页看到评论
- 用户可以发表评论
- 用户可以编辑自己发表的评论

所有需求定义完成，我们可以开始建立项目了。

## 创建项目

我们从一些核心包的安装和配置开始。确保你的 node 环境最低是 8.1.0。然后你可以使用 npm 来安装创建 Bookish 的工具（上一章的内容已经装了一些，安装其他包也是同样步骤）。

### 使用 create-react-app

安装完成后，我们可以使用 create-react-app 来创建我们的项目

`npx create-react-app bookish-react`

create-react-app 会默认安装 react，react-dom 和 命令行工具 react-scripts。还会自动安装一些依赖库如 webpack，babel 等。之后我们不需要做任何配置就能运行项目了。

安装完成后，根据控制台输入的提示，我们进入 *bookish-react* 文件夹下并运行 `npm start`，可以看到如下输出：

![图 4-1](images/chapter4/1.png)

在浏览器访问 [http://localhost:3000](http://localhost:3000)。可以看到下图 UI：

![图 4-2](images/chapter4/2.png)

#### 项目文件结构

create-react-app 生成的文件中我们只需要一部分，在 *src* 路径下我们只需要留下面这一部分：

```text
src
 |---- App.css
 |---- App.js
 |---- index.css
 |____ index.js
```

更改一下 *App.js* 文件中的内容：

```js
// src/App.js
import React from 'react'
import './App.css'

function App() {
  return (
    <div className='App'>
      <h1>Hello world</h1>
    </div>
  )
}
export default App;
```

*index.js* 的内容如下：

```js
// src/index.js
import React from 'react'
import ReactDOM from 'react-dom'
import './index.css'
import App from './App'

ReactDOM.render(<App />, document.getElementById('root'))
```

这时 UI 如下图所示：

![图 4-3](images/chapter4/3.png)

### Material-UI

为了让我们的应用展示效果更真实，而且减少一些需要维护的 css 代码，我们要使用 Material-UI。这个库包含大量开箱即用的可复用组件，例如 `Tabs`，`ExpandablePanel` 等等。它能帮助我们更快更简单的建立应用。

安装方法很简单，直接使用 `npm` 安装即可：

`npm install @material-ui/core #material-ui/icons --save`

安装完成后，我们在 *public/index.html* 中加入一些字体文件。

#### 字体与图标

文件第二行代码是 svg 图标：

```html
<!-- public/index.html -->
<link rel='stylesheet' href='https://fonts.googleapis.com/css?family=Roboto:300,400,500,700&display=swap' />
<link rel='stylesheet' href='https://fonts.googleapis.com/icon?family=Material+Icons' />
```

我们暂时只需要这么多。

#### 使用 Typography 做示范

我们可以在代码中直接使用 Material-UI 的组件，在 *App.js* 中引入模块：

```js
// src/App.js
import React from 'react'
import Typography from '@material-ui/core/Typography'

function App() {
  return (
    <div>
      <Typography variant='h2' component='h2' data-test='heading'>
        Bookish
      </Typography>
    </div>  )
}

export default App
```

Material-UI 不需要一个单独的 css 文件，它使用 css-in-js 封装组件来使其无依赖。我们可以删除所有的 *.css* 文件并移除它们的所有引用。

现在目录结构只剩两个文件了：

```text
src
 |---- App.js
 |____ index.js
```

### Cypress

在本书的第一版中，我用 [puppeteer](https://github.com/puppeteer/puppeteer) 作为 UI 测试的引擎，它也是一个符合需要的好工具。但是我后来发现它的 API 对于大多数初学者级别太低。从终端用户的视角来看，你必须记住许多不必要的细节例如请求页面元素用到的 `async/await`。而且它没有提供基础的帮助函数，例如在 TDD 中大量使用的 fixtures 或 stubs。

所以这一次，我选用了 Cypress——产品思路相同，Cypress 会提供给我们许多配置项，这可以使我们的测试写的更轻松。而且附带 `fixture` 和 `route` 功能，让我们整个开发进程更简单。

初始安装很简单，而且不用做配置。

#### 设置 Cypress

运行命令安装 Cypress：

`npm install cypress --save-dev`

安装完成后，确保 bookish-react 正在运行中，然后运行 `npx cypress open` 命令启动 GUI 来创建第一个测试单元，如下图所示：

![图 4-4](images/chapter4/4.png)

它会在项目中创建一个 *cypress* 文件夹。

现在，让我们把大部分生成的代码去掉，然后在 *cypress/integration/ui* 路径下创建一个文件 *bookish.spec.js*，这是我们第一个端到端测试。文件结构如下图所示：

![图 4-5](images/chapter4/5.png)

现在只需要关注 *bookish.spec.js*。其他文件后续章节才会用到。

#### 写第一个端到端测试

你还记得我们谈论过 TDD 最具挑战性的部分可能是如何开始写第一个测试吗？

我们第一个测试的可行方案是：

- 确保页面上有一个标题，内容是 `Bookish`。

这个测试乍看之下可能毫无意义，但实际上，它可以确保：

- 前端代码编译正常
- 浏览器渲染页面正常（没有任何 script 错误）

因此代码如下：

```js
describe('Bookish application', function() {
  it('Visits the bookish', function() {
    cy.visit('http://localhost:3000/')
    cy.get('h2[data-test="heading"]').contains('Bookish')
  })
})
```

`cy` 是 cypress 的全局对象。它包含我们写测试需要用到的一切：访问浏览器，请求页面元素，做断言。我们刚刚写的测试线尝试访问 `http://localhost:3000`，然后页面上包含一个有 `data-test` 标记的 `h2` 标签，它的内容是 `Bookish`（如下图）。

![图 4-6](images/chapter4/6.png)

在日常开发中，如果有几个端到端的测试同时在运行时，你可能不想看到所有的细节（填写表单字段，滚动页面或一些通知），所以你可以用以下命令，它会将测试配置为不打开测试视图模式运行。

`npx cypress run`

#### 定义一个简写命令

在 *package.json* 中的 `scripts` 部分添加一个新任务：

```json
"scripts": {
  "e2e": "cypress run"
}
```

确保程序在运行状态下，然后在一个新的终端中运行 `npm run e2e`。它会在后台完成测试然后输出一份测试报告：

![图 4-7](images/chapter4/7.png)

另一个好处是你可以在 CI 环境使用这个命令。

### 提交代码版本控制

太棒了！我们现在实现了一个验收测试，现在也是我们提交版本的好时机，也可以给未来回顾留下备份。本书会使用 git 作为版本控制，它是现在最流行的几乎每一个程序员都是用它进行版本控制。

运行命令 `git init`，会在当前路径下新建 git 仓库。

然后提交本地：

```shell
git add .
git commit -m "make the first e2e test pass"
```

当然如果你愿意的话也可以把它提交远程仓库 Github 或 Gitlab。

#### 忽略文件

如果你有些东西不希望被版本控制，那么在项目根路径创建一个 *.gitignore* 文件，把你不希望被管理的文件名或路径名写入：

```text
*.log
.idea/
debug/
node_modules/
```

## 总结

现在回顾一下本章学习的内容：

- 一个可运行的测试模块
- 一个渲染着 `Bookish` 标题的页面

这是很大的进步。现在我们已经设置好了必要的基础框架，下面我们将关注业务需求的实现。
