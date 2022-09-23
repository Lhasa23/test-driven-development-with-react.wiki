在本章中，我们会学到如何将 TDD 逐步应用到日常开发中。随着 demo 的推进，你会学到如何拆解大型任务变成较小的任务，并且通过一系列通过的测试依次完成他们。同时也能学到一些重构技术。在深入代码之前，需要先基本了解一下如何写一个合适的测试。

## 写测试

那么你是从何处着手开始写一个测试的呢？通常我们需要三步（一如既往，哪怕把大象装进冰箱也只要三步）。首先，做一些准备工作，比如设置数据库，初始化待测试对象，准备 fixture 数据等。第二步，触发待测试的函数，通常是将结果分配给一些变量。最后，做断言判断结果是否符合期望。

### 使用 Given-When-Then 安排任务

排布方法通常被称作 Given-When-Then 或 3As 模式（Arrange，Act，Assert）。两种叫法都是相同的步骤。

在 Given 阶段，你可以描述所有的准备工作，包括设置依赖。在 When 阶段，触发待测主体的动作或改变其状态，通常是一个特定传参的函数调用。最后在 Then 阶段，检查结果是否符合期望（可能是相等，或者是包含特定模式，或是抛出异常等等）。

接下来看一个例子，明确的展示以上阶段：

```javascript
// given
const user = User.create({ name: 'Juntao', address: 'ThoughtWorks Software Technologies (Melbourne)' })
// when
const name = user.getName()
const address = user.getAddress()
// then
expect(name).toEqual('Juntao')
expect(address).toEqual('ThoughtWorks Software Technologies (Melbourne)')
```

通常我们会把测试用例分成许多断言，尽量确保每个独立的测试单元只含有一句断言：

```javascript
it('creates user name', () => {
  // given
  const user = User.create({ name: 'Juntao', address: 'ThoughtWorks Software Technologies (Melbourne)' })
  
  // when
  const name = user.getName()
  
  // then
  expect(name).toEqual('Juntao')
})

it('creates user address', () => {
  // given
  const user = User.create({ name: 'Juntao', address: 'ThoughtWorks Software Technologies (Melbourne)' })
  
  // when
  const address = user.getAddress()
  
  // then
  expect(address).toEqual('ThoughtWorks Software Technologies (Melbourne)')
})
```

## 三角测量法

有许多方法来写测试并且驱动实现。大家通用的一个方法是三角测量法（triangulation）。我们通过几个例子来学习这个方法。

### 例子：实现加法操作

假设我们要实现一个计算器。那么加法操作的测试是一个很好的开始点。

#### 加法操作的第一个测试

加法的规则应该是这样的：

```javascript
describe('addition', () => {
  it('returns 5 when adding 2 and 3', () => {
    const a = 2, b = 3
    const result = add(a, b)
    expect(result).toEqual(5)
  })
})
```

#### 一个“简单”的实现

最简单的实现可以是：

`const add = () => 5`

你可能永远也不会这么写一个函数。但是这样实现有几个好处。比如开发者可以很快看到测试与实现是否调通。如果把返回值 `5` 改成 `3`，但是测试仍然通过，说明测试与实现之间没有正确联通。

#### 第二个测试用例确保实现抽象一点

再为 `add` 函数新增一个测试：

```javascript
it(`returns 6 when adding 2 and 4`, () => {
  const a = 2, b = 4
  const result = add(a, b)
  expect(result).toEqual(6)
})
```

为了让测试通过，简单修改一下实现：

`const add = (a, b) => 2 + b`

这里编写了一个失败但具体的测试，是为了驱动实现更通用。现在的实现确实比第一步时更通用。但我们都知道还可以更进一步。

#### 最后的测试与简单实现

第三个测试如下：

```javascript
it('returns 7 when adding 3 and 4', () => {
  const a = 3, b = 4
  const result = add(a, b)
  expect(result).toEqual(7)
})
```

这次测试数据没有格式了，因此我们必须写更复杂的实现来通过测试：

`const add = (a, b) => a + b`

现在实现变得更通用并且覆盖了最多的加法运算场景。未来我们的计算器可能需要支持多个数字相加；我们就可以用同样的方式添加测试驱动实现。

这种写测试的方法就是三角测量法：写一个失败的测试然后编写能 *刚好* 通过测试的实现，然后写另一个测试来驱动实现从另一个角度完善。最终可以让你的实现变得更加通用。以这种方法继续努力下去，直到你的代码变得足够通用能够覆盖业务需求中的绝大多数场景为止。

当然这个例子过于简单低效，但是作为实例说明坚实的概念基础倒很合适。无论是简单还是复杂的任务，你都可以应用同样的步骤。当然用在复杂任务上，就涉及到 TDD 另一个关键点，如何合理的拆解简化大型任务。

那好，接下来就实践一个更复杂的例子吧。

## 如何用 TDD 实现任务分配

在我目前工作的项目中，我们的团队使用一种非常简单的方式来跟踪每个用户故事（一小块可以独立完成的工作）。通常，在敏捷项目中，每个卡片的生命周期为：analysis、doing、testing，done。如果卡片所依赖的东西不完整或尚未准备好时，也可能被阻塞。

我们所使用的衡量卡片的大小是非常简单的。通常，我们跟踪需要多少天开发或被阻塞了多少天。然后，项目经理就可以了解项目进展，项目的整体健康状况，也许还可以采取进一步的行动来改善它。

我们使用一个小写的 d 标记卡片已经开发了半天，大写的 D 标记卡片已经开发了一整天。那么用小写的 q 标记 QA 进行了半天，大写 Q 标记 QA 进行了一整天就顺理成章了。这意味着在任何一个时刻，你可能会看到一张卡片的头部写着：“[ddDQbq] 允许用户登录到他们的个人简介页”——b 是被阻塞标记。

### 追踪进度的表达式解析器

让我们建立一个可以从 ddDQbq 标记中读取任务进度并把它翻译成人类可读格式的解析器。

```json
{
  "Dev days": 2.0,
  "QA days": 1,
  "Blocked": 0.5
}
```

这样是不是更直观了？是不是等不及去写代码了？稍微一等，我们要先写测试，体验一下如何使用 TDD 完成这个任务。

#### 把解析器应用于子任务

第一个问题可能是：我们如何把这个任务拆解成易达成易验证的小任务？有许多方法可以做到，一个合理的拆解可能是下面这样：

1. 写一个测试确保 d 可以被翻译为开发半天
2. 写一个测试确保 D 可以被翻译为开发一天
3. 写一个测试确保可以处理多个标记 dD
4. 写一个测试可以处理 q
5. 写一个测试可以处理 qQ
6. 写一个测试可以处理 ddQ

正如我们在第一章讨论过的，拆解是 TDD 的精髓。小任务可以在不同方面鼓励你：

1. 它很有趣（已经证明，当我们体验到少量的成就时，我们的大脑会释放多巴胺，这与快乐、学习和动机的感觉有关）
2. 它确保了快速反馈
3. 它让你在任何时候都能轻松了解任务的进展

我们定义好了上面那些步骤，现在要通过 TDD 一步步的实现它们。

### 逐步应用 TDD

随着任务拆分完成，我们只需要把它们翻译成对应的单元测试即可。现在开始第一个测试。

#### 第一步——解析并计算 d 标记

根据任务步骤写出第一个测试：

```js
it('translates d to half a dev day', () => {
  expect(translate('d')).toEqual({'Dev': 0.5})
})
```

直接一点，实现写的越简单越好：

```js
const translate = () => ({'Dev': 0.5})
```

这个实现忽视了输入，写死了返回值 `{'Dev': 0.5}`，但无论如何它已经满足当前任务了。

#### 第二步——处理 D 标记

现在勾掉第一条任务并继续下一条：

```js
it('translates D to one dev day', () => {
  expect(translate('D')).toEqual({'Dev': 1.0})
})
```

你能想到的最直接的解决方案是什么？也许像这样：

```js
const translate = (c) => (c === 'd' ? {'Dev': 0.5}: {'Dev': 1.0})
```

以这种方式写代码确实很傻。然而，正如你所看到的，我们的实现是由相关测试驱动的。只要测试通过——这意味着需求得到满足——我们就可以说完成了。毕竟，我们写代码的唯一目的就是为了满足业务需求。

由于现在测试已经通过，如果你发现有些东西可以改进，比如说神秘数字，或者方法体太长，你可以做一些重构。现在我认为还可以继续任务。

#### 处理标记 dD

第三个测试可以这么写：

```js
it('translates dD to one and a half dev days', () => {
  expect(translate('dD')).toEqual({'Dev': 1.5})
})
```

现在事情变得更复杂了；我们必须单独解析字符串并将结果相加。下面的代码实现应该可以做到这一点：

```js
const translate = (input) => {
  let sum = 0;
  input.split('').forEach((c) => sum += c === 'd' ? 0.5: 1.0)
  return {'Dev': sum}
}
```

现在我们的程序可以毫无问题地处理所有的 d 和 D 的组合序列，如 ddd 或 DDdDd。然后是任务四：

```js
it('translates q to half a qa day', () => {
  expect(translate('q')).toEqual({'QA': 0.5})
})
```

似乎我们需要为每个状态添加一个 sum 函数，例如 Dev 中的 `sum`，QA 中的 `sum`。如果我们可以稍微重构代码以使更改更容易，那会更方便。因此，TDD 最美妙的部分出现了——您不必担心意外破坏任何现有功能，因为您有测试来覆盖它们。

#### 重构——提取函数（Extract Functions）

让我们将解析的部分作为函数提取出来，并在 `translate` 中使用该函数。重构后的翻译函数可能是这样的：

```js
const parse = (c) => {
  switch(c) {
    case 'd':
      return {status: 'Dev', effort: 0.5}
    case 'D':
      return {status: 'Dev', effort: 1}
  }
}
const translate = (input) => {
  const state = {
    'Dev': 0,
    'QA': 0
  }
  input.split('').forEach((c) => {
    const { status, effort } = parse(c)
    state[status] = state[status] + effort
  })
  return state
}
```

现在应该可以毫不费力地通过新的测试。我们可以在 `parse` 中添加一个新 `case`：

```js
const parse = (c) => {
  switch(c) {
    case 'd':
      return {status: 'Dev', effort: 0.5}
    case 'D':
      return {status: 'Dev', effort: 1}
    case 'q':
      return {status: 'QA', effort: 0.5}
  }
}
```

### 继续重构——提取函数到文件（Extract Functions to Files）

对于包含不同字符的任务，代码完全不需要更改。然而，作为一个负责任的程序员，我们可以不断地清理代码到一个理想的状态。例如，我们可以将解析提取成表查询：

```js
const dict = {
  'd': {
    status: 'Dev',
    effort: 0.5
  },
  'D': {
    status: 'Dev',
    effort: 1.0
  },
  'q': {
    status: 'QA',
    effort: 0.5
  },
  'Q': {
    status: 'QA',
    effort: 1.0
  }
}
```

这能把 `parse` 函数简化成：

`const parse = (c) => dict[c]`

为了清晰起见，我们甚至可以将 `dict` 作为数据提取到一个单独的文件，命名为 `constants`，并将其导入 *translator.js*。对于 `translate` 中的 `forEach` 函数，我们可以使用 `Array.reduce` 来使其更加简短：

```js
const translate = (input) => {
  const items = input.split('')
  return items.reduce((accumulator, current) => {
    const { status, effort } = parse(current)
    accumulator[status] = (accumulator[status] || 0) + effort
    return accumulator
  }, {})
}
```

简单明了。如图 3-1 所示所有的测试都通过了。

![图 3-1](images/chapter3/1.png)

请注意，重构过程可以继续进行，直到你对代码感到满意为止。但是不要过度设计它，对潜在的变化进行过多的假设可能会将代码抽象到超出现阶段可用的水平（YAGNI）。

## 总结

我们学习了编写合适的测试的三个基本步骤，现在了解如何使用三角测量法测试来驱动实现中的不同路径。我们还学习了如何拆解任务以帮助我们编写测试。接下来，我们使用 TDD 方式逐步完成了一个小程序，最终得到了一些在现实生活场景中有用的东西。
