行为驱动开发（BDD）由 *Dan North* 提出。他的目标是提高商业与科技团队之间的沟通，让商业价值和软件创新结合。两个团队间的沟通不当是现在软件交付中最大的瓶颈，通常开发者会误解商业目标，而商业团队会错误评估技术团队的能力。

> BDD 是一套为商业团队与工程师团队的良好沟通设计，旨在提升软件项目交付的流程。使用 BDD 可以确保所有开发工作都会聚焦于交付，聚焦于商业需求，满足用户的所有需求。  
> ——*Konstantin Kudryashov, Alistair Stead, Dan North* 发表的博客：*The Beginner’s Guide to BDD*

它的概念由基础的敏捷实践升级而来，改变了基础敏捷中的一些实践，但是核心仍然是编写自动化测试，写人类可读的代码，最好的测试代码是能让商业和技术团队都能看懂的。它鼓励跨角色来创造一个关于问题的共识解法，致力于将自动化测试发展为系统文档来表达真实的系统行为。

有一些 BDD 的实践方法你可能听说过：通过实例说明问题和实时文档。这些实践提供的技术方案可以提升团队中不同角色的合作。它们可以帮助开发者了解商业目标，在商业目标的框架内做出更好决定。实时文档可以确保软件行为在商业需求变化时及时按期望更新实现。这也能避免像测试全过但系统行为不正确的情况发生。

如果你想尝试 BDD 的实践方式，那你的可用工具有一大堆。我们这里想介绍一下 Cucumber，它为开发者使用了 DSL 来组合出人类可读的文档，并且把可执行代码化为副作用（马上就深入里面的具体实践）。

它可以作为商业分析和开发者之间的沟通桥梁。正如我们所想的，大部分 bug 都来自于沟通不当，所以这样的工具可以很好的帮助我们。在某些场景下，Cucumber 编写的实时文档会不可执行或者运行花费过大。虽然但是，它还是一个有价值的工具，可以在 QA 阶段节省一大笔人力测试的花费。

理论先到此为止，开始实践。

## 使用 Cucumber

好消息是 Cypress 提供了 Cucumber 插件，我们可以一起使用它们。

### 安装并配置 Cucumber 插件

首先安装插件：

`npm install --save-dev cypress-cucumber-preprocessor`

然后在 *cypress/plugins/index.js* 中使用插件：

```js
const cucumber = require('cypress-cucumber-preprocessor').default

module.exports = (on, config) => {
  on('file:preprocessor', cucumber())
}
```

在 *cypress.json* 文件中，添加下面这行代码，让 Cypress 加载文件后缀名为 *.feature* 的文件：

```json
{
  "testFiles": "**/*.feature"
}
```

最后一步是在 *package.json* 中添加自定义插件：

```json
"cypress-cucumber-preprocessor": {
  "nonGlobalStepDetinitions": true
}
```

完成配置之后，就可以开始写 *.feature* 测试代码了。

## Cucumber 的实时文档

### 文件结构

默认情况下 cypress-cucumber-preprocessor 会在 *cypress/integration* 下寻找 *.feature* 文件：

```text
cypress/integration
├── Bookish
│   ├── heading.js
│   ├── index.js
├── Bookish.feature
```

### 第一个功能说明

因为你可以用纯英文描述你的测试，所以我们可以直接修改使用第 3 章时用过的验收描述：

```text
Feature: Book List
  As a reader
  I want to see books that are trending
  So I know what to read next
        
  Scenario: Heading
    Given I am a bookish user
    When I open the list page
    Then I can see the title "Bookish" is listed
```

要注意缩进和关键词比如 `Scenario`, `Given`, `When`, `Then` 等等。第三章中的一些描述只是为了人类可读。比如，`As a <role>, I want to <do something>, So that <business value>` 的部分。这些更像是编程语言中的注释，于 Cucumber 无用。下面我们从 `Scenario` 开始。

### 定义步骤

`Scenario` 中的所有语句都被叫做步骤定义，它们需要以某种方式被翻译为可执行代码。Cucumber 使用了特定的正则表达式来匹配语句。它会提取与剧中的某些部分作为参数，然后传入 `step` 函数。

#### 按步骤定义解读语句

我们可以为 `Given`, `When`, `Then` 函数定义正则表达式，为它们的功能做自定义：

```js
import {checkAppTitle, gotoApp} from '../../helpers'
import {Given, Then, When} from 'cypress-cucumber-preprocessor/steps'

Given(`I am a bookish user`, () => {
  // ......
})

When(`I open the list page`, () => {
  gotoApp()
})

Tnen(`I can see the title {string} is showing`, (title) => {
  checkAppTitle(title)
})
```

三个函数的传参都类似；第一个参数是一个正则表达式，用于匹配 *.feature* 文件中的语句。第二个参数是回调函数，当正则匹配到后触发。如果正则中有一些模式匹配，匹配提取的值也将传递给第二个参数。这是一种简单但高效的机制，可以实现一些有趣的效果——比如启动浏览器后检查特定元素是否在页面中展示了。注意这里我们复用了之前定义的 `gotoApp` 和 `checkAppTitle` 函数。

现在运行 `npm run e2e` 看看运行结果吧。

![](images/chapter10/1.png)

我们的功能正确的通过了，模式匹配和字符串提取也正确无误。

### 书籍列表

随着每一部分都依次组合起来了，现在我们可以用已有的 helper 函数定义一个步骤。

#### 定义书籍列表 `Scenario`

```text
Scenario: Book List
  Given I am a bookish user
  When I open the list page
  And there is a book list
    | name                   |
    | Refactoring            |
    | Domain-driven design   |
    | Building Microservices |
```

如果你曾经用过 markdown 来写文档，你会注意到这里我们定义了一个表格。没错，你可以用表格的语法在 *.feature* 文件中定义许多复杂的数据结构：表格的语法是一个 `|`。这是一种用来组织重复性数据的很好的方式，而这种定义方式人类也可以看懂。

#### 使用数据表格接口

表格会被解析的类似于数据表，表格的每一行都是数据表中的每一行，你可以定义更多的列：

```text
 And there is a book list
    | name                   | price |
    | Refactoring            | $100  |
    | Domain-driven design   | $120  |
    | Building Microservices | $80   |
```

Cucumber 提供了 DTI（数据表接口） 来帮助开发者组合和使用数据表格。例如，如果我们想要获取上面定义的书籍列表，我们可以使用 `table.rows`：

```js
And(`there are a book list`, (table) => {
  console.log(table.rows())
})
```

就会收到如下打印结果：

```text
[
 [ 'Refactoring' ],
 [ 'Domain-driven design' ],
 [ 'Building Microservices' ]
]
```

另外也可以选择 JSON 的格式，需要调用 `table.hasher()`：

```text
[
 { 'Refactoring' },
 { 'Domain-driven design' },
 { 'Building Microservices' }
]
```

这样我们就能使用步骤定义中的数据来断言：

```js
And(`there are a book list`, (table) => {
  const actual = table.rows().map(x => x[0])
  checkBookListWith(actual)
})
```

#### 钩子的 `Before` 和 `After`

前面章节的内容中，我们要在 cypress 测试中不断的建立/销毁 fixture 数据，现在可以由 Cucumber 接管了：

```js
import {feedStubBooks} from '../../helpers'
import {cleanUpStubBooks} from '../../helpers'

import {Before, After} from 'cypress-cucumber-preprocessor/steps'

Before(() => {
  feedStubBooks()
})

After(() => {
  cleanUpStubBooks()
})
```

### 搜索

下一个场景是搜索功能。我们可以如下描述商业需求：

```text
Scenario: Search by keyword
  Given I am a bookish user
  When I open the list page
  And I typed "design" to perform a search
  Then I should see "Domain-driven design" is matched
```

#### 步骤定义

步骤定义的实现非常简单，因为所有 helper 函数都可以使用：

```js
import {checkBookListWith, performSearch} from '../../helpers'
import {And, Then} from 'cypress-cucumber-preprocessor/steps'

And(`I typed {string} to perform a search`, (term) => {
  performSearch(term)
})

Then(`I should see {string} is matched`, (book) => {
  checkBookListWith([book])
})
```

### 评价页

类似的，评价页的功能描述语句也可以重写：

```text
Scenario: Write a review
  Given I am a bookish user
  When I open the book detail page for the first item
  And I add a review to that book
    | name       | content          |
    | Juntao Qiu | Excellent work!  |
  Then I can see it displayed beneath the description section with the text "Excellent works!"
```

接下来是步骤定义：

```js
import {When, And, Then} from 'cypress-cucumber-preprocessor/steps'
import {checkBookDetail, checkReview, composeReview, gotoNthBookInTheList} from '../../helpers'

When(`I open the book detail page for the first item`, () => {
  gotoNthBookInTheList(0)
})

And(`I add a review to that book`, table => {
  const reviews = table.hashes()
  const review = reviews[0]
  composeReview(review.name, review.content)
})

Then(`I can see it displayed beneath the description section with the text {string}`, (content) => {
  checkReview(content)
})
```

如上所示，通过提取行为到 helper 函数中，我们可以让场景描述语句更精确更有意义。把所有相关代码放在一起也会让未来可能得需求变化更容易维护。例如，如果有一些 UI 元素出现变化，你可能能更快导航到对应文件然后修改替换 UI 元素。

## 测试报告

cypress-cucumber-preprocessor 提供了一个还厉害的功能——生成多种格式的测试报告。我更推荐 json 的格式。

### cypress-cucumber-preprocessor 的更多配置

以 json 格式输出测试结果，只用在 *package.json* 中简单配置即可：

```json
"cypress-cucumber-preprocessor": {
  "nonGlobalStepDefinitions": true,
  "cucumberJson": {
    "generate": true,
    "outputFolder": "cypress/cucumber-json",
    "filePrefix": "",
    "fileSuffix": ".cucumber"
  }
}
```

这时候运行 `npm run e2e`，会在 *cypress/cucumber-json* 下生成 json 报告。*Bookish.cucumber.json* 的内容可能如下：

```json
[
  {
    "description": "  As a reader\n  I want to see books in the trend\n So I can learn what to read next",
    "keyword": "Feature",
    "name": "Book List",
    "line": 1,
    "id": "book-list",
    "tags": [],
    "uri": "Bookish.feature",
    "elements": []
  }
]
```

其中 `element` 中的每一项，都有 `Scenario` 的执行结果，比如：

```json
{
  "id": "book-list;heading",
  "keyword": "Scenario",
  "line": 6,
  "name": "Heading",
  "tags": [],
  "type": "scenario",
  "steps": [
    {
      "arguments": [],
      "keyword": "Given ",
      "line": 7,
      "name": "I am a bookish user",
      "result": {
        "status": "passed",
        "duration": 57000000
      }
    }
    //......
  ]
}
```

这个元数据也可以被用于生成最终的 HTML 报告（也是可选择的另一种报告格式）。

### 使用 HTML 报告

生成 HTML 报告需要另一个插件：cucumber-html-reporter

`npm install cucumber-html-reporter --save-dev`

写一个脚本，基于 json 数据生成 HTML 报告：

```js
var reporter = require('cucumber-html-reporter')

var options = {
  theme: 'bootstrap',
  jsonFile: 'reports/report.json',
  output: 'reports/report.html',
  reportSuiteAsScenarios: true,
  launchReport: true
}

reporter.generate(options)
```

最终通过 node 运行这个脚本 `node report.js`，最终的 HTML 报告可能如下：

![](images/chapter10/2.png)

## 总结

BDD 的美妙之处在于可以用人类的语言描述测试场景，让非技术人员也能看懂。BDD 打破了传统测试代码只能由测试人员或开发人员维护的僵局，团队中任何一个感兴趣的人都可以编写行为场景。

在本章，我们讨论了如何使用 cypress-cucumber-preprocessor 以及编写和运行实时文档。以这种方式工作的话我们可以使用大部分的 helper 函数（在前几章的内容中写在 cypress 中的测试函数）。
