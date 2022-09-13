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

### Jest 的基本原则

#### Jest API：Describe 与 It

#### 组织便于维护的测试

#### 初始化与销毁

### 使用 ES6

#### Babel 的安装与配置
