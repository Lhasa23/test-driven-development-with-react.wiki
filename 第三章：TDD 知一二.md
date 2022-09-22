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

### 追踪进度的表达式解析器

### 逐步应用 TDD

### 持续重构——提取函数到文件

## 总结
