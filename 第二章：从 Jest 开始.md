在本章中，我们将会学习一些 jest——一个 JavaScript 测试框架——的原理和特性，例如不同类型的 `matchers`，强大且灵活的 `expect`，单元测试中非常好用的 `mock` 等等。另外，我们还将学习如何以易于维护行为的顺序排列测试，由此掌握现实中项目添加测试的最佳实践。

首先，你将会看到如何配置环境来写第一个测试。本书将全程使用 ES6 作为主要开发语言。

现在，事不宜迟，让我们开始吧。

## 安装环境

### 安装 Node.js

我们将会使用 node.js 作为本书的开发环境。如果你还没有安装 node，MacOS 可以通过 `homebrew` 安装：

```shell
brew install node
```

其他操作系统可以点击[这里](https://nodejs.org/en/download/)下载。

一旦装好本地环境，就立刻可以使用 `npm` （Node Package Manager）来安装 node 依赖包——这是一个 node 运行时提供的二进制程序。

### 安装并配置 Jest

`Jest` 是由 Facebook 开发的测试框架，它让开发者可以用更高可读性的语法书写可靠且执行快速的测试。它可以监听测试文件/源文件的代码改动，然后自动执行必要的测试。这让你可以快速收到反馈，这是 TDD 的重要元素。反馈速度甚至决定了你是不是在进行真正的 TDD。简而言之，测试执行的越快，开发者效率越高。

我们先创建一个文件夹来进行试验，初始化文件夹可以通过 *package.json* 来维护下列包的安装：

```shell
mkdir jest-101
cd jest-101
npm init -y # init the current folder with default settings
```

将 `jest` 安装为开发环境依赖（development dependency），这样 `jest` 就不会被打包到生产环境包中：

```shell
npm install --save-dev jest
```

安装完成后，运行 `jest --init` 来初始化默认设置，例如测试文件目录和源文件目录在哪里，jest 应该针对什么环境（浏览器环境或者 node 后端）运行测试等等。初始化运行过程中，要回答进程抛出的一系列问题进行定制化的初始化进程；对于现在而言，全部选择 Yes 即可。

需要注意的是，如果你全局安装了 `jest` （通过 `npm install jest -g` 命令安装），就可以直接使用下面命令进行初始化配置：

```shell
jest --init
```

否则就要使用 `npx` 进行局部安装，该命令会从 *node_modules/.bin/* 中寻找 jest 的二进制文件来执行：

```shell
npx jest --init
```

为简单起见，我们使用 node 作为测试环境，不配置测试覆盖率报告，其他设置采取默认配置：

```text
npx jest --init

The following questions will help Jest to create a suitable configuration 
for your project:
✔ Choose the test environment that will be used for testing › node
✔ Do you want Jest to add coverage reports? ... no
✔ Which provider should be used to instrument code for coverage? › v8
✔ Automatically clear mock calls and instances between every test? ... no
📝   Configuration file created at /Users/juntaoqiu/learn/jest-101/jest.config.js
```

## 初识 Jest

不错，现在我们准备写点测试来验证上面的内容可以正常工作了。让我们创建一个文件夹命名为 *src* 然后在里面创建两个文件：*calc.test.js* 和 *calc.js*。

jest 会识别名字以 *\*.test.js* 结尾的文件，并将它们作为测试，结尾标志可以在 *jest.config.js* 中定义。

```javascript
// jest.config.js
// The glob patterns Jest uses to detect test files
testMatch: [
  "**/__tests__/**/*.js?(x)",
  "**/?(*.)+(spec|test).js?(x)"
]
```

现在，让我们向 *calc.test.js* 中加入一点代码：

```javascript
// calc.test.js

var add = require('./calc.js')

describe('calculator', function () {
  it('add two numbers', function () {
    expect(add(1, 2)).toEqual(3)
  })
})
```

如果你从未用 jasmine（jest 时代之前的一个非常流行的测试框架）写过测试，那这里的代码对你来说会有点陌生：`describe` 和 `it` 函数都是从 jasmine 继承来的。`describe` 函数被用来创建一个测试单元，在测试单元内可以通过 `it` 函数定义测试用例。`describe` 第一个参数是人类可读的测试描述，第二个参数放置可执行的回调函数。`it` 函数类似，区别在于第二个参数写具体的测试代码。

真正的断言是表达式 `expect(add(1, 2)).toEqual(3)`，它描述了我们期望函数调用 `add(1, 2)` 的结果为 `3`。

`add` 从另一个文件中引入，它的实现如下：

```javascript
function add(x, y) {
  return x + y
}

module.exports = add
```

然后运行测试：

```shell
npx jest
```

或者通过下面的方式运行：

```shell
npm test
```

上面的命令会触发 *node_modules/.bin/jest* 中的钩子，运行结果如下图所示：

![图 2-1](./images/chapter2/1.png)

太棒了，我们有了最初始的测试和运行结果。

### Jest 的基本原则

在这一部分，我们学习 Jest 的一些基本原则。我们使用 `describe` 定义一个测试单元。也可以用这一机制来组织不同的测试用例以及把相关的测试用例集合成一组测试单元。

#### Jest API：Describe 与 It

例如，我们可以把所有数学运算放入一组：

```javascript
describe('calculator', () => {
  it('should perform addition', () => {})
  it('should perform subtraction', () => {})
  it('should perform multiplication', () => {})
  it('should perform division', () => {})
})
```

甚至我们可以嵌套一层 `describe`：

```javascript
describe('calculator', () => {
  describe('should perform addition', () => {
    it('adds two positive numbers', () => {})
    it('adds two negative numbers', () => {})
    it('adds one positive and one negative numbers', () => {})  })
})
```

最基本的思想在于确保相关的测试被放在一起，这样便于测试描述对后来维护的人更有意义。如果你能用领域内的语言描述测试业务（`describe` 和 `it` 函数的第一个参数），那将会很有帮助。

#### 组织便于维护的测试

先举个例子，你现在要开发一个宾馆房间预订系统，然后看到了这样的测试：

```javascript
describe('Hotel Sunshine', () => {
  describe('Reservation', () => {
    it('should make a reservation when there are enough rooms available', () => {})
    it('should warn the administrator when there are only 5 available rooms left', () => {})
  })
  describe('Checkout', () => {
    it('should check if any appliance is broken', () => {})
    it('should refund guest when checkout is earlier than planned', () => {})
  })
})
```

你可能突然发现有重复代码散落在不同的测试用例中，例如，在每个测试中设置一个主题的情况并不少见：

```javascript
describe('addition', () => {
  it('adds two positive numbers', () => {
    const options = {
      precision: 2
    }
    const calc = new Calculator(options)
    const result = calc.add(1.333, 3.2)
    expect(result).toEqual(4.53)
  })
  it('adds two negative numbers', () => {
    const options = {
      precision: 2
    }
    const calc = new Calculator(options)
    const result = calc.add(-1.333, -3.2)
    expect(result).toEqual(-4.53)
  })
})
```

#### 设置与清理

为了归纳重复代码，我们可以使用 `beforeEach` 函数，jest 使用它来定义一些可复用的对象实例。它在 jest 运行每一个测试用例前自动触发。在我们的例子中，`calculator` 实例可以被同一个 `describe` 块中的所有测试用例使用：

```javascript
describe('addition', () => {
  let calc = null
  beforeEach(() => {
    const options = {
      precision: 2
    }
    calc = new Calculator(options)
  })
  it('adds two positive numbers', () => {
    const result = calc.add(1.333, 3.2)
    expect(result).toEqual(4.53)
  })
  it('adds two negative numbers', () => {
    const result = calc.add(-1.333, -3.2)
    expect(result).toEqual(-4.53)
  })
})
```

当然了，你可能好奇是否有一个对应的 `afterEach` 或者其他什么名字的函数，可以再执行完成后进行清理工作：恭喜你猜对了！

```javascript
describe('database', () => {
  let db = null
  beforeEach(() => {
    db.connect('localhost', '9999', 'user', 'pass')
  })
  afterEach(() => {
    db.disconnect()
  })
})
```

像这样，我们在每一个测试用例执行前都建立好了一个数据库链接，执行完测试后关掉链接。在实际开发中，你可能会需要在 `afterEach` 中进行回滚数据库变化或者其他清理工作。

另外，如果你想要在所有测试用例开始前设置并且在所有测试用例执行完成后清理，那么 `beforeAll` 和 `afterAll` 可以帮到你：

```javascript
beforeAll(() => {
  db.connect('localhost', '9999', 'user', 'pass')
})

afterAll(() => {
  db.disconnect()
})
```

### 使用 ES6

默认情况下，你可以用 ES5（一个相对较老的 JavaScript 版本）来写 node.js（有趣的是，我开始写这一章内容的时候，我还不会在 node 运行时直接使用大部分的 ES6 特性）。然而，现在已经是 2021 年了，ES6 应该成为前端项目中的一种默认的编程语言版本。好消息是你不需要等到所有浏览器实现 ES6 规范；你可以使用 babel 把 ES6 代码转译成 ES5。

#### Babel 的安装与配置

安装 babel 很简单；只需要安装几个依赖包就可以正常使用了：

```shell
npm install --save-dev babel-jest babel-core regenerator-runtime @babel/preset-env
```

安装完成后，在项目根路径下创建一个 *.babelrc* 文件，内容如下：

```json
{
  "presets": [
    "@babel/preset-env"
  ]
}
```

这样就行了！现在你可以在源代码和测试代码中使用 ES6 语法了，剩下的工作 babel 会帮你完成：

```javascript
// calc.test.js
import {add} from './calc'

describe('calculator', () => {
  it('adds two numbers', () => {
    expect(add(1, 2)).toEqual(3)
  })
})

// calc.js
const add = (x, y) => x + y
export {add}
```

使用箭头函数和单行匿名函数让代码变得更简洁明了（如 `add` 函数）。另外我推荐使用 `import` 和 `export`，比旧的 `module.exports` 规范的可读性更高。

现在运行 `npm test` 可以看到所有测试都通过了。

## 在 Jest 中使用匹配器

### 等价匹配

### 不匹配的 `.not` 函数

### 数组与对象的匹配器

#### `toContainEqual` 和 `toContain`

### 强大的 `Expect` 函数

#### `Containing` 函数

### 建立你的匹配器

#### 示例：jsonpath 匹配器

#### 拓展 `Expect` 函数

### Mock 与 Stub

#### `jest.fn` 伪造

#### Mock 实现

#### Stub 一个远端服务调用
