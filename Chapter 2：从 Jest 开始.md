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

Jest 为开发者提供了大量的帮助函数（匹配器）来进行测试断言。这些匹配器可以用来断言不同场景下的多种数据类型。

让我们先看一下基础用法，然后再深入学习进阶用法的示例。

### 相等匹配

`toEqual` 和 `toBe` 可能会是最常用的匹配器，甚至每一个测试用例中都会用到。它们的功能和名字的意思一样，用来断言两边的值（实际值和期望值）是否相等。

例如，它可以用来判断 `string`，`number` 或是复合对象：

```javascript
it('basic usage', () => {
  expect(1+1).toEqual(2)
  expect('Juntao').toEqual('Juntao')
  expect({ name: 'Juntao' }).toEqual({ name: 'Juntao' })
})
```

至于 `toBe`：

```javascript
it('basic usage', () => {
  expect(1+1).toBe(2) // PASS
  expect('Juntao').toBe('Juntao') // PASS
  expect({ name: 'Juntao' }).toBe({ name: 'Juntao' }) //FAIL
})
```

最后一个测试会失败。像 `string`，`number`，`boolean` 这样的基本数据类型，你可以使用 `toBe` 测试相等。对于 `Object` 类型，jest 内部使用 `Object.is` 来实现，这个方法会严格对比对象的内存地址。因此如果你想要确保所有字段都匹配，那么要用 `toEqual`。

### `.not` 函数不相等匹配

Jest 也提供了 `.not` 用于匹配相反值：

```javascript
it('basic usage', () => {
  expect(1+2).not.toEqual(2)
})
```

有时，你可能不想匹配一个确定的值。比如你想要匹配一个字符串是否符合特定格式。那么可以使用 `toMatch`：

```javascript
it('match regular expression', () => {
  expect('juntao').toMatch(/\w+/)
})
```

它支持任何合法的正则表达式：

```javascript
it('match numbers', () => {
  expect('185-3345-3343').toMatch(/^\d{3}-\d{4}-\d{4}$/)
  expect('1853-3345-3343').not.toMatch(/^\d{3}-\d{4}-\d{4}$/)
})
```

Jest 让字符串匹配变得非常简单。如果想比较数字大小可以使用下面方法：

```javascript
it('compare numbers', () => {
  expect(1+2).toBeGreaterThan(2)
  expect(1+2).toBeGreaterThanOrEqual(2)
  
  expect(1+2).toBeLessThan(4)
  expect(1+2).toBeLessThanOrEqual(4)
})
```

### 数组与对象的匹配器

Jest 也为数组和对象提供了匹配器。

#### `toContainEqual` 和 `toContain`

举例说明，这组方法通常用于判断数组中是否包含某元素：

```javascript
const users = ['Juntao', 'Abruzzi', 'Alex']

it('match arrays', () =>{
  expect(users).toContainEqual('Juntao')
  expect(users).toContain(users[0])
})
```

需要注意的是 `toContain` 和 `toContainEqual` 之间的不同。简单来说，`toContain` 通过 `===` 严格判断元素是否存在数组中。而 `toContainEqual` 只判断值是否相等（不判断内存地址）。

例如，如果你想要判断一个对象是否在数组中：

```javascript
it('object in array', () => {
  const users = [
    { name: 'Juntao' },
    { name: 'Alex' }
  ]
  expect(users).toContainEqual({ name: 'Juntao' }) // PASS
  expect(users).toContain({ name: 'Juntao' }) // FAIL
})
```

第二条断言因为使用严格模式匹配所以会失败。如果是一个对象，它只是由 JavaScript 基本类型组合而成，我们可以使用 `.` 标志来测试对象字段名是否存在，或者用上面提到过的匹配器测试字段的值。

```javascript
it('match object', () => {
  const user = {
    name: 'Juntao',
    address: 'Xian, Shaanxi, China'
  }
  expect(user.name).toBeDefined()
  expect(user.age).not.toBeDefined()
})
```

### 强大的 `Expect` 函数

目前我们对匹配器浅浅尝试了一番；现在我们去看看 Jest 提供的另一个超级武器：`expect`。

`expect` 对象有一些十分好用的帮助函数：

- `expect.stringContaining`
- `expect.arrayContaining`
- `expect.objectContaining`

我们可以利用这些函数定义自己的匹配器。例如：

```javascript
it('string contains', () => {
  const givenName = expect.stringContaining('Juntao')
  expect('Juntao Qiu').toEqual(givenName)
})
```

`givenName` 并不是一个简单的值；它是一个新的匹配器，用于匹配包含 `'Juntao'` 的字符串。

同样，你可以使用 `arrayContaining` 来判断一个数组中是否包含特定子集：

```javascript
describe('array', () => {
  const users = ['Juntao', 'Abruzzi', 'Alex']
  it('array containing', () => {
    const userSet = expect.arrayContaining(['Juntao', 'Abruzzi'])
    expect(users).toEqual(userSet)
  })
})
```

乍看上去可能有点奇怪，一旦你掌握了它，这种模式能帮助你建立很多复杂的匹配器。

举例说明，假设现在我们从一个后端 API 中接收到了一些数据，这些数据挂载在一个变量上：

```javascript
const user = {
  name: 'Juntao Qiu',
  address: 'Xian, Shaanxi, China',
  projects: [
    { name: 'ThoughtWorks University' },
    { name: 'ThoughtWorks Core Business Beach'}
  ]
}
```

我们在测试中完全不用关注请求地址。我们只需要关注 `name` 字段中是否包含 `'Juntao'` 以及 `project.name` 是否包含 `'ThoughtWorks'`。

#### `Containing` 函数

继续上面的例子，我们现在使用 `stringContaining`， `arrayContaining`，和 `objectContaining` 来定义匹配器：

```javascript
const matcher = expect.objectContaining({
  name: expect.stringContaining('Juntao'),
  projects: expect.arrayContaining([
    { name: expect.stringContaining('ThoughtWorks') }
  ])
})
```

这个表达式精确描述了我们的期望，接下来我们就可以使用 `toEqual` 来做断言：

`expect(user).toEqual(matcher)`

你可以看到，这个模式非常强大。基本上，你可以像使用自然语言一样定义一个匹配器。它甚至可以被用于前后端的数据通信上。

### 建立你的匹配器

Jest 也允许你拓展 `expect` 对象来定义自己的匹配器。通过这种方式，你可以加强默认匹配器集合，也能让你的测试代码具有更高的可读性。

我们在这一部分学习一个完整的例子。你可能听说过，jsonpath 是一个允许开发者像使用 JavaScript 对象一样使用 JSON 的库——类似于 XML 中的 xpath。

#### 示例：jsonpath 匹配器

首先安装 jsonpath：

```shell
npm install jsonpath --save
```

然后像这样使用：

```javascript
import jsonpath from 'jsonpath'

const user = {
  name: 'Juntao Qiu',
  address: 'Xian, Shanxi, China',
  projects: [
    { name: 'ThoughtWorks University' },
    { name: 'ThoughtWorks Core Business Beach'}
  ]
}
const result = jsonpath.query(user, '$.projects')
console.log(JSON.stringify(result))
```

打印结果你会看到：

`[[{"name":"ThoughtWorks University"},{"name":"ThoughtWorks Core Business Beach"}]]`

请求 `$.projects[0].name`：

```javascript
const result = jsonpath.query(user, '$.projects[0].name')
```

将会打印：

`["ThoughtWorks University"]`

如果请求的字段没有任何匹配将会返回一个空数组（`[]`）：

```javascript
const result = jsonpath.query(user, '$.projects[0].address')
```

#### 拓展 `Expect` 函数

我们通过 `expect.extend` 定义一个名叫 `toMatchJsonPath` 的匹配器：

```javascript
import jsonpath from 'jsonpath'

expect.extend({
  toMatchJsonPath(received, argument) {
    const result = jsonpath.query(received, argument)
    
    if (result.length > 0) {
      return {
        pass: true,
        message: () => 'matched'
      }
    } else {
      return {
        pass: false,
        message: () => `expected ${JSON.stringify(received)} to match jsonpath ${argument}`
      }
    }
  }
})
```

Jest 会传递两个参数给自定义匹配器；第一个参数是实际结果——也就是之前传递给 `expect()` 函数的参数。第二个参数，时传递给匹配器的期望值，在我们的例子中就是 `toMatchJsonPath`。

至于返回值，就是一个包含 `pass` 字段的 JavaScript 对象，字段值是一个 `boolean` 类型用于表示测试通过与否，`message` 字段用于描述测试通过或失败的原因。

定义好后，就可以像其他原生匹配器一样使用它：

```javascript
describe('jsonpath', () => {
  it('matches jsonpath', () => {
    const user = {
      name: 'Juntao'
    }
    expect(user).toMatchJsonPath('$.name')
  })
  it('does not match jsonpath', () => {
    const user = {
      name: 'Juntao',
      address: 'ThoughtWorks'
    }
    expect(user).not.toMatchJsonPath('$.age')
  })
})
```

很厉害对吧？当你想通过使用一些特定领域的语言使匹配器更具可读性时，它会非常有用。 例如：

```javascript
const employee = {}
expect(employee).toHaveName('Juntao')
expect(employee).toBlongToDepartment('Product Halo')
```

## Mock 与 Stub

大部分情况下，你不想在一个单元测试中调用一个真实的外部底层函数。你更希望 `mock` 它——只是假装我们调用了一个真实的函数。例如，当你测试一个邮件模块的功能是否正常时可能不想真的发送一封邮件。你可能只是想看看生成的 HTML 是否包含了正确的内容，或者你只是想确顶邮件被发送到了一个特定的地址。另外，连接一个生产环境数据库来测试 API 是否正常工作在大多数场景下都是不可取的。

### `jest.fn` 伪造

作为开发者，我们需要建立一个机制使得 mock 可行。Jest 提供了很多方法来实现。最简单的方式就是使用 `jest.fn` 函数来建立一种伪造：

```javascript
it('create a callable function', () => {
  const mock = jest.fn()
  mock('Juntao')
  expect(mock).toHaveBeenCalled()
  expect(mock).toHaveBeenCalledWith('Juntao')
  expect(mock).toHaveBeenCalledTimes(1)
})
```

`jest.fn()` 可以创建一个可以被监测的新函数。一个 `mock` 可以追踪到所有对它的调用。还可以记录调用次数以及每次调用的传入参数。这在很多场景下会很有用，例如我们只需要确保特定传参的特定函数被以正确的顺序调用——而我们不需要真正的调用它。

### Mock 一个实现

上面的例子中 `mock` 并没有做有意义的事情。下面的例子更贴合实际：

```javascript
it('mock implementation', () => {
  const fakeAdd = jest.fn().mockImplementation((a, b) => 5)
  expect(fakeAdd(1, 1)).toBe(5)
  expect(fakeAdd).toHaveBeenCalledWith(1, 1)
})
```

除了定义一个静态的 `mock`，我们还可以自定义一个实现。真实的实现可能会更为复杂；它可能会用些许参数做一些复杂的逻辑运算。

### Stub 一个远端服务调用

另外，想象一下我们有一个函数调用一个远端 API 获取数据：

```javascript
export const fetchUser = (id, process) => {
  return fetch(`http://localhost:4000/users/${id}`)
}
```

在测试代码，尤其是单元测试中，我们不需要真的请求远端接口，因此需要 `mock`。下面的例子中，我们测试了 `fetchUser` 函数会调用 `fetch` 函数：

```javascript
describe('mock Api call', () => {
  const user = {
    name: 'Juntao'
  }
  it('mock fetch', () => {
    // given
    global.fetch = jest.fn().mockImplementation(() => Promise.resolve({user}))
    const process = jest.fn()
    // when
    fetchUser(111).then(x => console.log(x))
    // then
    expect(global.fetch).toHaveBeenCalledWith('http://localhost:4000/users/111')
  })
})
```

我们期望 `fetch` 去请求 `http://localhost:4000/users/111`；注意这里用到的 `id`。然后我们就可以看到在控制台打印出来的信息：

```text
PASS src/advanced/matcher.test.js
  • Console
      console.log src/advanced/matcher.test.js:152
        { user: { name: 'Juntao' } }
```

这同样很有用。Jest 还提供了其他 `mock` 机制，但是我们不在这里继续讨论下去。本书将会用到的也就是前面学到的特性。

如果你还感兴趣，请自行查阅 jest 文档。

## 总结

本章我们学习了如何上手 ES6 和 jest，然后学习了 jest 测试框架的一些基本原则和不同类型匹配器的用法。我们自定义了一个 `jsonpath` 匹配器，也见识到了它是如何简化测试中的匹配工作以及如何让测试代码更细化更具有可读性。
