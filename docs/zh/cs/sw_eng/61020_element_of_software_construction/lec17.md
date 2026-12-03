---
title: 回调函数与图形用户界面
type: lecture
lecture: 17
tags: [回调函数, 事件循环, Promise, 监听器模式, GUI]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/17-callbacks-guis/'
---

# Lec 17 回调函数与图形用户界面（Callbacks and Graphical User Interfaces）

## TL;DR

- 回调函数是客户端传递给模块、由实现者在合适时机反向调用的函数；同步回调在调用返回前执行完毕，异步回调则被保存并在事件循环的后续轮次中触发。
- TypeScript / JavaScript 运行时通过先进先出的事件队列与事件循环调度定时器、GUI 输入和 I/O 回调；任何阻塞或忙等待都会冻结事件循环，且异步回调抛出的异常无法被调度方外层的 `try-catch` 捕获。
- `Promise<T>` 的核心操作 `then` 负责把异步计算与后续回调组合为新的 `Promise<U>`；`then` 永远异步调用其回调，`async`/`await` 本质上是对 `then` 回调链的语法转换。
- HTML DOM 将界面组织为空间嵌套的树形对象，并通过监听器模式（网页端 `addEventListener`、Node.js 端 `on`）分发用户输入事件；监听器必须快速返回、避免互触发循环并及时清理。

## 学习目标与核心定位

| 避免 Bug（Safe from bugs） | 易于理解（Easy to understand） | 易于变更（Ready for change） |
|---|---|---|
| 今天正确，在未知的未来也正确 | 与未来的程序员（包括未来的自己）清晰沟通 | 无需重写即可适应变化 |

本讲讨论**回调函数（callbacks）**：由实现者调用客户端提供的函数。我们将先在 Promise 的语境下剖析这一机制，展示 `await` 如何借助回调实现；随后探讨回调在图形用户界面（GUI）中的应用——一种称为**监听器（listener）**的回调如何响应用户输入事件。下一讲在介绍 Web 服务器时，我们还会看到更多回调的应用实例。

## 回调函数（Callbacks）

::: definition 回调函数（Callback）
**回调函数**是客户端提供给模块、由该模块来调用的函数。这与常规控制流相反：在常规控制流中，客户端主动向下调用模块提供的函数；而使用回调时，客户端把一段代码交给实现者去调用。
:::

我们在函数式编程中已经见过一种回调：传给 `map`、`filter` 或 `reduce` 的函数，它们会对序列中的每个元素重复调用。这属于**同步回调（synchronous callback）**，因为它只在 `map`/`filter`/`reduce` 执行期间被调用，之后不再使用，回调的使用过程完全同步地嵌套在原函数调用与返回之间。

本讲重点关注**异步回调（asynchronous callback）**——模块会将回调保存起来，在接收该回调的函数已经返回之后的**未来某个时刻**再调用它。

下面用一个类比帮助理解同步与异步的区别：

- 常规（同步）函数调用就像拿起电话拨打银行客服查询账户余额。你向客服提供查询所需信息（类比**传入参数**），对方在电话里念出余额（类比**返回值**），然后你挂断电话（拿回控制权）。在这个类比中，你是客户端，银行是你调用的模块。
- 有时银行查询较慢，你会被保持在线等待，直到对方查出结果。这就像一个同步函数调用会一直等待直到准备好返回，期间你无法拿回控制权。
- 但有时任务耗时太久，银行不想让你一直在线干等，于是向你要一个**回拨电话号码**，并承诺在未来某个不确定的时刻把答案打回给你。把电话号码留给银行，就类比于客户端把一个异步回调函数交给模块。

（当然，这只是个直观类比，回拨电话号码与回调函数在机制上仍有很大差异，但它能很好地建立“在线死等”与“先挂断去做别的事、等回电再处理”的直觉区别。）

有时异步回调函数只会被调用一次（或最多一次），作为一次性请求的响应，就像查询账户余额；但回调也可能在某个事件每次发生时被**重复调用**。对应到银行类比，这就像账户防欺诈保护——每当账户出现可疑交易时，银行都会拨打你登记的号码。本讲将同时看到这两种异步回调。

### 定时器回调（Timer callbacks）

一个使用回调的简单例子是 JavaScript 内置函数 [`setTimeout`](https://developer.mozilla.org/en-US/docs/Web/API/setTimeout)，它接收两个参数：一个回调函数，以及执行该函数前需要等待的毫秒数：

```ts
setTimeout(
    () => console.log("beep!"),
    3000
);
```

这里的回调函数是由 lambda 表达式 `() => console.log("beep!")` 创建的函数对象。在 TypeScript 交互式终端中运行下面这行代码时，输出顺序如下：

```text
> setTimeout(() => console.log("beep!"), 3000); console.log("boop!");
boop!
>
（3 秒后）
beep!
```

注意这个回调是异步的。`setTimeout()` 调用本身并不会等待 3000 毫秒（3 秒）才去打印 `boop!`；相反，它启动了一个内部计时器，存下回调函数的引用后便立即返回，随后代码打印 `boop!`。3 秒后内部计时器到期，回调函数才会被调用并打印 `beep!`。

顺带一提：`setTimeout` 的参数顺序比较反常，它把回调函数放在第一个参数位置。如果写成单行，有时不容易一眼看出箭头函数表达式在哪里结束、`setTimeout` 的剩余参数从哪里开始。**按照惯例，回调函数通常放在参数列表的最后**，本讲后面的其他示例都遵循这一惯例。

为了展示如何定义一个接受回调的函数，我们来编写一个倒计时定时器 `countdown`：

```ts
/**
 * 启动一个每秒触发一次的定时器，直到倒计时结束。
 * @param ticks      定时器持续时间（秒），必须为 >= 0 的整数
 * @param callback   回调函数：首次同步调用，之后每次计时器滴答时异步调用，
 *                   每次传入距离定时器结束的剩余秒数 ticksLeft。
 *                   ticksLeft 必须是 [0, ticks] 范围内的整数。
 */
function countdown(ticks: number, callback: (ticksLeft: number) => void): void
```

仔细观察 `callback` 参数的类型：这是一个[函数类型（function type）](https://www.typescriptlang.org/docs/handbook/2/functions.html#function-type-expressions)。在这里，`countdown()` 期望接收一个接受单个 `number` 参数并返回 `void` 的回调函数。在终端中调用它时，输出如下：

```text
> countdown(3, (n: number) => console.log(n));
3
>
（1 秒后）
2
（1 秒后）
1
（1 秒后）
0
```

注意上面输出中 `3` 出现的位置：它打印在下一个提示符 `>` 出现**之前**，因为规格要求第一次回调必须**同步**执行（在 `countdown()` 返回之前）；而剩余的回调则随着定时器倒数而在**异步**时刻依次触发。

::: example 阅读练习：定时器回调输出顺序与参数类型

#### 练习 1：打印时机（Time to print）

```ts
setTimeout(() => console.log("A"), 4000);
setTimeout(() => console.log("B"), 1000);
console.log("C");
```

1. **输出顺序**：代码按什么顺序打印 A、B、C？
   - **答案**：**`C, B, A`**
   - **解析**：两次 `setTimeout` 都只是注册定时器并立即返回，因此同步语句 `console.log("C")` 最先执行；大约 1000 毫秒后第二个定时器到期打印 `B`；大约 4000 毫秒后第一个定时器到期打印 `A`。

2. **总耗时**：从代码开始执行到最后一行打印完成，总耗时四舍五入到整秒是多少？
   - **答案**：**`4 seconds`（4 秒）**
   - **解析**：两个定时器几乎同时在 $t \approx 0$ 时启动并并发计时，而不是串行等待，因此总耗时取决于较长的那个定时器（4000 毫秒 = 4 秒），而非 $4 + 1 = 5$ 秒。

#### 练习 2：回调类型（Callback type）

已知 `countdown` 的签名与客户端已定义的函数 `myCallback`：

```ts
function countdown(ticks: number, callback: (ticksLeft: number) => void): void

function myCallback(ticksLeft: number) { console.log(ticksLeft); }
```

1. **客户端传参合法性**（以下哪些说法正确？）：
   - 传入 `(n: number) => console.log(n)` 不合法，因为参数名必须叫 `ticksLeft` 而不是 `n` —— **错误**（函数类型中的形参名仅作文档说明，实际传入的函数可以使用任意形参名）。
   - 传入 `(ticksLeft: bigint) => console.log(ticksLeft)` 不合法，因为参数类型必须是 `number` 而非 `bigint` —— **正确**（参数类型不兼容）。
   - 传入 `myCallback` 不合法，因为回调必须使用类型签名中的 `=>` 箭头语法 —— **错误**（`=>` 用于书写函数类型，任何签名匹配的具名函数或匿名函数都合法）。
   - 传入 `myCallback(5)` 不合法，因为它不匹配 `callback` 的类型 —— **正确**（`myCallback(5)` 是函数调用表达式，求值结果为 `void`，而非函数）。
   - **答案**：第 2 项和第 4 项正确。

2. **`countdown` 实现内部如何合法调用回调**（设 `n` 为当前剩余滴答数）：
   - `callback(n)` —— **合法**
   - `callback()` —— **不合法**（缺少必需的 `number` 参数）
   - `const f = callback; f(n)` —— **合法**（函数是一等值，可赋给局部变量再调用）
   - `myCallback(n)` —— **不合法**（`myCallback` 是客户端定义的函数，不在 `countdown` 作用域内，且实现应当调用传入的形参 `callback`）
   - **答案**：`callback(n)` 与 `const f = callback; f(n)`。

:::

::: example 阅读练习：递归与命令式实现 `countdown()`

#### 练习 3：递归倒计时（Counting down）

下面是用 `setTimeout()` 递归实现 `countdown()` 的代码：

```ts
function countdown(ticks: number, callback: (ticksLeft: number) => void): void {
    const millisecondsPerTick = 1000;
    if ( ticks > 0 ) {
        setTimeout(_____________, millisecondsPerTick);
    }
    callback(ticks);
}
```

1. **填空**：在 `ticks > 0` 的递归分支中，横线处应填入哪个表达式（选项：`callback`、`callback(ticksLeft)`、`countdown`、`countdown(ticks-1, callback)`、`() => countdown(ticks-1, callback)`）？
   - **答案**：**`() => countdown(ticks-1, callback)`**
   - **解析**：`setTimeout` 的第一个参数必须是一个不带参数的函数。若直接写 `countdown(ticks-1, callback)`，会在当前立即同步执行递归调用并把返回值 `void` 传给 `setTimeout`，既导致类型错误又无法延时；用零参箭头函数包裹才能把递归调用推迟到 1000 毫秒之后。

2. **边界行为**：调用 `countdown(0, (ticksLeft) => console.log(ticksLeft))` 会发生什么？
   - **答案**：**立即打印 `0` 并返回（prints `0` immediately and then returns）**
   - **解析**：`ticks` 为 `0` 时 `ticks > 0` 不成立，不会调用 `setTimeout`，随后同步执行 `callback(0)` 打印 `0` 后函数返回。

#### 练习 4：命令式倒计时（Counting down again）

考察下面这个**存在 bug** 的命令式实现：

```ts
function countdown(ticks: number, callback: (ticksLeft: number) => void): void {
    const millisecondsPerTick = 1000;

    function doTick() {
        callback(ticks);
        if ( ticks > 0 ) {
            setTimeout(doTick, millisecondsPerTick);
        }
    }

    doTick();
}
```

1. 调用 `countdown(0, (ticksLeft) => console.log(ticksLeft))` 会怎样？
   - **答案**：**立即打印 `0` 并返回**（`ticks > 0` 为假，不会调度后续定时器）。
2. 调用 `countdown(1, (ticksLeft) => console.log(ticksLeft))` 会怎样？
   - **答案**：**每秒打印一次 `1`，持续很长时间（prints `1` once a second for a very long time）**
   - **解析**：`doTick()` 中从未递减 `ticks`，因此每次触发 `doTick()` 时 `ticks` 始终为 `1`，`ticks > 0` 永远成立，形成无限循环的定时器链。

#### 练习 5：修复无限倒计时（Counting down again, but not ad infinitum）

如果在下面标记为 `A`–`G` 的位置中选择**唯一一处**插入 `--ticks;`，哪些位置能让 `countdown()` 满足规格？

```ts
function countdown(ticks: number, callback: (ticksLeft: number) => void): void {
    const millisecondsPerTick = 1000;
//A
    function doTick() {
//B
        callback(ticks);
//C
        if ( ticks > 0 ) {
//D
            setTimeout(doTick, millisecondsPerTick);
//E
        }
    }
//F
    doTick();
//G
}
```

- **答案**：**`D` 和 `E`**
- **解析**：
  - `A` 和 `F` 只在启动前执行一次：`ticks=0` 时会变成 `-1` 传入 `callback(-1)`，违反 `ticksLeft ∈ [0, ticks]`；`ticks > 0` 时首次回调也少了 1，且之后不会继续递减。
  - `B` 在 `callback(ticks)` 之前递减，导致首次就输出 `ticks - 1`，且 `ticks=0` 时会输出 `-1`。
  - `C` 在 `if (ticks > 0)` 之前递减：当 `ticks=1` 时，首次输出 `1` 后 `ticks` 变成 `0`，`if (0 > 0)` 为假，永远不会在 1 秒后触发 `callback(0)`！
  - `D` 和 `E` 都位于 `if (ticks > 0)` 分支内部：当 `ticks=0` 时不进入分支，直接结束；当 `ticks > 0` 时先以当前 `ticks` 调用 `callback`，再把 `ticks` 减 1 并调度 1 秒后的 `doTick`。由于 `setTimeout(doTick, ...)` 只是注册函数引用而非立即运行 `doTick`，因此在 `setTimeout` 之前（`D`）或之后（`E`）执行 `--ticks;` 效果完全等价。

:::

### 事件循环（Event loop）

这些定时器回调揭示了 TypeScript / JavaScript 编程模型的一个根本特征。JavaScript 运行时系统的核心是一个**事件队列（event queue）**——一个先进先出（FIFO）队列，用来存放来自各种事件源的已到达事件；该队列由**事件循环（event loop）**持续服务，事件循环不断检查队列头部的最新事件并调用对应的回调函数。

事件来源之一就是 `setTimeout` 创建的定时器：定时器到期时，会在队列末尾放入一个“定时器完成”事件及其关联的回调函数。当事件循环最终从队头取出该事件时，便调用回调函数，从而兑现 `setTimeout` 的契约。

本讲后面还会看到另一类事件源：图形用户界面（GUI）。在网页中运行的 JavaScript 里，用户的按键、鼠标移动与点击、触摸屏操作都会被放入事件队列末尾，最终由注册的回调函数处理。此外，文件系统和网络输入输出也是重要的事件源（下一讲将重点介绍）。

实际上，我们编写的所有 TypeScript/JavaScript 代码都运行在事件循环之中——甚至程序本身的启动也是由事件循环发起的。为了保证整个程序正常工作，我们的所有代码都必须及时返回事件循环，这样事件循环才能继续处理队列中的下一个事件，响应后续定时器到期或 GUI / 文件 / 网络事件。

::: pitfall 阻塞事件循环与忙等待
如果代码发生**阻塞（blocking）**——长时间霸占控制流而不返回调用者——事件循环就会停止处理一切事件：定时器回调不再触发，用户界面停止响应，网络连接无法继续接收数据。你在电脑上见过的“旋转彩虹球”或“沙漏”光标，正是事件循环被阻塞、界面无法处理事件的典型征兆。

下面是一个会阻塞 JavaScript 事件循环的简单函数：

```ts
/** 等待 `milliseconds` 毫秒后再返回。 */
function busyWait(milliseconds: number): void {
    const now = new Date().getTime(); // new Date().getTime() 始终返回当前时钟毫秒数
    const deadline = now + milliseconds;
    while (new Date().getTime() < deadline) {
        // 什么也不做，只是空转等待时钟到达 deadline
    }
}
```

调用 `busyWait(10000)` 会让程序在 `while` 循环里空转 10 秒钟不断检查时间。在此期间事件虽会继续堆积到事件队列中，但因为 `busyWait()` 尚未返回，事件循环根本无法处理它们。直到 `busyWait()` 返回给调用者（并逐层返回到最顶层的事件循环），事件循环才能重新取出下一个事件并调用回调——但所有堆积的定时器早已延迟触发。

在循环中空转等待外部状态变化的做法称为**忙等待（busy-waiting）**，在事件循环运行时中属于非常恶劣的代码味道。类似 `busyWait()` 的代码应当改写为由变化触发的回调（如内置 `setTimeout()`）或由变化触发的 Promise（如异步版 `timeout()`）。
:::

::: example 阅读练习：事件循环阻塞、异常传播与 `0ms` 定时器

#### 练习 6：阻塞事件循环（Blocking the event loop）

```ts
/** @returns 一个具有 n 位十进制数字的随机素数。 */
function randomPrime(n: number): bigint;
```

假设 `randomPrime()` 采用“随机猜测并检验素性”的策略实现，因此 `randomPrime(1000)` 耗时不可预测。运行下面代码可能出现哪些行为（多选）？

```ts
setTimeout(() => console.log("A"), 1000);
console.log(randomPrime(1000));
setTimeout(() => console.log("B"), 2000);
```

- **可能 1**：几乎立刻打印一个素数，1 秒后打印 `A`，再过 1 秒打印 `B`。（若 `randomPrime` 很快找到素数，约在 $t=0$ 打印素数并注册 `B` 的 2 秒定时器，于是 `A` 在 $t=1\text{s}$ 打印，`B` 在 $t=2\text{s}$ 打印。）
- **可能 2**：5 分钟内没有任何输出，随后同时打印素数和 `A`，再过 2 秒打印 `B`。（若 `randomPrime` 耗时 5 分钟，它一直阻塞事件循环，因此前 5 分钟无输出；`A` 的 1 秒定时器早已到期并在事件队列等待；`randomPrime` 打印素数并注册 `B` 的 2 秒定时器、返回事件循环后，`A` 立刻执行，2 秒后 `B` 执行。）
- **不可能**：
  - “1 秒后先打印 `A`，过一会儿打印素数……”不可能，因为 `randomPrime` 同步阻塞，不返回就不可能轮到 `A` 执行。
  - “2 秒后打印素数，然后 `A` 和 `B` 一起打印”不可能，因为第二个 `setTimeout(..., 2000)` 要等 `randomPrime` 返回后才开始计时，`B` 最早也要在素数打印后再等 2 秒才会触发。

#### 练习 7：同步回调中的异常（Exceptions from synchronous callbacks）

```ts
function alwaysThrows(n: number) {
    throw new Error("boom!");
}

[1, 2, 3].map(alwaysThrows);
```

若只在代码中的**一个位置**放置 `try-catch`，哪些位置能捕获到 `alwaysThrows` 抛出的异常？

- **答案**：**放在 `alwaysThrows` 函数体内部**（`try { throw ... } catch (e) { ... }`），或**包裹 `[1, 2, 3].map(alwaysThrows)` 这一调用**。
- **解析**：把 `try-catch` 包在函数定义外围不会执行函数体，无法捕获；把 `try-catch` 写在 `map(...)` 实参位置不仅语法非法（`try-catch` 是语句而非表达式），且传递函数引用本身不抛出异常。因为 `map` 是同步回调，`alwaysThrows` 与 `map` 处于同一调用栈中，所以包在 `map` 调用外层的 `try-catch` 能捕获该异常。

#### 练习 8：异步回调中的异常（Exceptions from asynchronous callbacks）

```ts
function alwaysThrows() {
    throw new Error("boom!");
}

setTimeout(alwaysThrows, 1000);
```

若只在一个位置放置 `try-catch`，哪个位置能捕获到异常？

- **答案**：**仅放在 `alwaysThrows` 函数体内部**。
- **解析**：`setTimeout(alwaysThrows, 1000)` 只是把回调登记到定时器后立即返回；外层的 `try { setTimeout(...); } catch (e) {}` 早已执行完毕退出调用栈。1000 毫秒后，是**事件循环**从空调用栈直接调用 `alwaysThrows`，因此外层 `try-catch` 完全无法捕获异步回调抛出的异常。

#### 练习 9：时间到（Time is up）

```ts
setTimeout(() => console.log("A"), 0);
setTimeout(() => console.log("B"), 1000);
console.log("C");
```

- **答案**：**`C, A, B`**
- **解析**：即使延时设为 `0` 毫秒，`setTimeout` 依然会把回调放进事件队列并立即返回；当前脚本继续执行 `console.log("C")` 并返回事件循环后，事件循环才会取出 `"A"` 的回调执行，最后在约 1 秒后执行 `"B"`。

:::

## 结合 Promise 使用回调（Using callbacks with promises）

在 JavaScript 引入 Promise 之前，回调函数是实现异步函数最常见的方式，而如今 JavaScript 生态库中依然广泛使用回调。事实上，Promise 在底层**同样**依赖回调工作。让我们深入 `Promise` 抽象数据类型，理解它的运转机制以及它如何与 `await` 和 `async function` 协作。

一个抽象数据类型由其操作定义，而 `Promise<T>` 最核心的操作称为 `then`。最简版本的 `then` 接口如下：

```ts
interface Promise<T> {
    then(callback: (value: T) => U): Promise<U>;
}
```

`then` 是 `Promise` 的**生产者（producer）**操作：它在一个预期产生 `T` 类型值的已有 Promise 上调用，并为其挂载一个回调函数；该回调函数消费 Promise 最终产出的 `T` 值，并生成某种类型 `U` 的值（`U` 当然也可以与 `T` 相同）。来看一个示例：

```ts
const promise: Promise<string> = fs.promises.readFile('account', { encoding: 'utf-8' });

const biggerPromise: Promise<number> = promise.then(function(data: string) {
    return parseInt(data);
});
```

这里，原始的 `promise`（将文件读取为字符串）通过 `then` 与一个把字符串解析为整数的回调函数组合；得到的 `biggerPromise` 代表整个复合计算（读取文件并解析为数字），并承诺最终产生该数字。

可以把 `then` 理解为**异步计算的组合（composition）操作**：

- 传统函数组合将两个函数 $f$ 和 $g$ 组合为新函数 $g \circ f$，满足 $(g \circ f)(x) = g(f(x))$；若 $f: S \to T$ 且 $g: T \to U$，则 $g \circ f: S \to U$。
- 类似地，`then` 将一个计算 $f$（由返回 `Promise<T>` 表示）与另一个计算 $g$（消费 `T` 并产出 `U`）组合起来，得到的复合计算承诺最终产出 `U`，其类型正是 `Promise<U>`。

另一个有益的类比是把 `Promise<T>` 想象成一个“最终会装入一个 `T` 元素的单元素列表”。从这个角度看，`then(g)` 就像列表上的 `map(g)`——一旦 `T` 元素到达，就对其调用 `g`，生成的 `U` 成为结果 `Promise<U>` 中的唯一元素。（不过这一类比在 `Promise<void>` 上并不完全贴切，因为 `void` Promise 并不携带实际元素值，但在 `Promise<void>` 兑现时调用 `then(g)` 依然会触发 `g`，只是不向其传值。）

我们还需要对 `then` 做一次关键扩展：回调函数不必直接返回已经算好的 `U` 值，它也可以返回**另一个代表异步计算的 `Promise<U>`**：

```ts
interface Promise<T> {
    then(callback: (value: T) => U | Promise<U>): Promise<U>;
}
```

当计算 `U` 本身也需要后台耗时操作时就会用到这种形式。例如抓取网页时，调用 `fetch()` 拿到 `Response` 只说明已经连上 Web 服务器，真正把网页全文下载下来还需要额外时间：

```ts
const promisedResponse: Promise<Response> = fetch('http://www.mit.edu/');

const promisedText: Promise<string> =
    promisedResponse.then(function(response: Response): Promise<string> {
        // 已经建立连接，因此得到了 `response` 对象
        const downloadingPromise: Promise<string> = response.text();
        // 但仍需等待实际正文数据传输完成，因此返回 `downloadingPromise`
        return downloadingPromise;
    });
```

注意这段代码里涉及的几个 Promise：

- `promisedResponse` 表示向 `www.mit.edu` 发起初始连接的计算；
- `downloadingPromise` 表示在连接建立之后下载 MIT 主页正文的后续计算；
- `promisedText` 表示前两步的组合：先连接、再下载，其最终值来自 `downloadingPromise`（即网页文本）。

即使传给 `promisedResponse.then()` 的回调没有写 `async` 或 `await`，它依然返回一个 Promise，因此它本身也是一个**异步函数**。回到函数组合的类比，如果 `promisedResponse` 和 `downloadingPromise` 分别对应 $f$ 和 $g$，那么 `promisedText` 就对应 $g \circ f$。

你可以在同一个 Promise 上调用多次 `then`，挂载不同的回调函数，对同一个计算结果做不同处理。无论该 Promise 当前处于什么状态，都可以调用 `then`：多数情况下 Promise 仍在 pending，回调会在未来某刻运行；即便 Promise **已经兑现（fulfilled）**，回调虽然会更快运行，但**依然是异步的**——`then` 绝不会同步调用它的回调，而是先返回，等控制权交还事件循环之后才调用回调（具体微任务队列调度细节见官方补充材料 [addendum](https://web.mit.edu/6.102/www/sp26/classes/17-callbacks-guis/addendum.html)）。

::: theorem `then` 是 Promise 的核心并发原语
`then` 是访问一个 Promise 计算结果的**唯一方式**（`await` 底层同样使用了 `then`）。这既提供了**安全性**——确保客户端代码永远无法窥探尚未就绪的内部状态——更是一种**并发设计特性**：它让复杂的并发计算能够由一连串 `then` 回调组合而成，从而以受控、可预测的方式交错执行。
:::

::: example 阅读练习：`then` 链的时序（Then more timing）

继续使用计时器函数 `timeout`：

```ts
// 返回一个在调用 timeout 后经过 `milliseconds` 毫秒时兑现的 Promise
function timeout(milliseconds: number): Promise<void>
```

以下四段代码分别大约需要多长时间才能打印出 `'done'`？

1. ```ts
   timeout(1000).then(function() {
     console.log('done');
   });
   timeout(2000);
   ```
   - **答案**：**`1 second`（1 秒）**
   - **解析**：`'done'` 挂载在 `timeout(1000)` 的 `then` 上；下面的 `timeout(2000)` 并发运行，与 `'done'` 的打印时机无关。

2. ```ts
   timeout(1000).then(function() {
     return timeout(2000);
   });
   console.log('done');
   ```
   - **答案**：**`much less than 1 second`（远小于 1 秒）**
   - **解析**：`timeout(1000).then(...)` 立即返回，紧接着同步执行 `console.log('done')`。

3. ```ts
   timeout(1000).then(function() {
     return timeout(2000).then(function() {
       console.log('done');
     });
   });
   ```
   - **答案**：**`3 seconds`（3 秒）**
   - **解析**：先等待 1 秒让 `timeout(1000)` 兑现，随后回调启动 `timeout(2000)` 并等待 2 秒，之后才打印 `'done'`，共 $1 + 2 = 3$ 秒。

4. ```ts
   timeout(1000).then(function() {
       timeout(2000);
   }).then(function() {
       console.log('done');
   });
   ```
   - **答案**：**`1 second`（1 秒）**
   - **解析**：**注意缺少 `return`！** 第一个 `then` 的回调虽然调用了 `timeout(2000)`，却没有把它 `return` 出去，因此该回调直接返回 `undefined`；于是第二个 `then` 无需等待 `timeout(2000)`，在 1 秒后 `timeout(1000)` 兑现时就立即打印 `'done'`。

:::

## 拆解异步函数（Unpacking an asynchronous function）

有了 `then` 操作，我们现在就能看清 `await` 和 `async function` 的真正含义，以及它们如何利用 Promise 和回调来构造异步计算。

来看一个使用 `await` 等待 Promise 完成、随后对结果进行处理的 `async` 函数：

```ts
async function getBalance(): Promise<number> {
    const promise: Promise<string> = fs.promises.readFile('account', { encoding: 'utf-8' });
    const data: string = await promise;
    const balance: number = parseInt(data);
    return balance;
}
```

当函数执行到 `await` 时，TypeScript 会把该函数**剩余待执行的计算**打包封装进一个 `then` 回调中。也就是说，这段代码：

```ts
const data: string = await promise;
const balance: number = parseInt(data);
return balance;
```

在语义上等价于：

```ts
promise.then(function(data: string) {
    const balance: number = parseInt(data);
    return balance;
});
```

`await` 并不会原地空转死等读文件 Promise 完成；相反，它创建了一个**组合 Promise**（将读文件计算与 `parseInt` 计算组合在一起），并连同控制权一起立即返回给调用者。因此，不使用 `await` 和 `async` 的等价写法大致如下：

```ts
function getBalance(): Promise<number> {
    const promise: Promise<string> = fs.promises.readFile('account', { encoding: 'utf-8' });
    return promise.then(function(data: string) {
        const balance: number = parseInt(data);
        return balance;
    });
}
```

注意这个版本的 `getBalance` 之所以看起来如此简单，是因为原函数是一段顺序执行的直线代码。如果 `await` 出现在循环内部，那么“函数剩余的计算”就包含循环的剩余所有迭代，此时无法像上面那样直接做简单的语法重写（因为循环被切分成了多段），但这个等价转换依然准确地揭示了 `await` 的语义本质。

同时还要注意：上面改写后的 `getBalance` 虽然去掉了 `async` 关键字（因为我们在用更底层的 TypeScript 展示 `async` 的含义），但它依然是**异步的**——它返回一个 Promise，代表一个尚未完成的并发计算。

总结一下，当你把普通 `function` 写成 `async function` 时，TypeScript / JavaScript 会在内部对函数行为做三项转换：

- `await` 表达式被转换为返回一个由 `then` 组合而成的新 Promise；
- `return` 与 `throw` 语句分别被转换为兑现（fulfill）或拒绝（reject）该函数的 Promise；
- 若函数执行到达末尾自然返回，同样会先兑现其 Promise 再返回。

::: example 阅读练习：已兑现 Promise 上的 `then`（Then what?）

回忆在 Promise 的规则中，`await` **总是**会交出控制权，即使它等待的 Promise 已经处于兑现（fulfilled）状态。既然 `await` 可以如上所述用 `then` 实现，我们来推断这对 `then` 的行为意味着什么。

假设 `promise` 指向一个**已经兑现**的 `Promise<void>`，运行下列代码：

```ts
promise.then( () => console.log('A') );
console.log('B');
```

1. **输出行为**：这段代码会做什么？
   - **答案**：**立即打印 `B`，然后在控制权返回事件循环后再打印 `A`**（prints `B` immediately, then prints `A` after returning to the event loop）。
2. **推论**：这说明 `then` 如何使用它的回调函数？
   - **答案**：**`then` 总是异步地调用其回调函数，就像 `setTimeout()` 一样**（`then` always uses its callback asynchronously, like `setTimeout()`），从不同步调用（哪怕 Promise 早已兑现）。

:::

## HTML 与文档对象模型（HTML and the Document Object Model）

异步回调在图形用户界面（GUI）中被大量使用。要理解其中的原理，我们需要先以 HTML 网页为例了解用户界面的结构。

HTML 由**元素（elements）**构成，每个元素由开始标签和结束标签界定。例如，下面是一个按钮的 HTML 描述：

```html
<button id='drawButton'>
  Draw
</button>
```

网页浏览器会将其渲染为一个可点击的按钮（标签文字为 `Draw`）。开始标签中常常包含**属性（attributes）**，例如上例中的 `id`（元素的唯一标识符）。其他属性可以指定元素的其他特征，例如下面声明了一块 256×256 像素的绘图画布：

```html
<canvas id="drawingCanvas" width="256" height="256"></canvas>
```

（`<canvas>` 元素提供绘图接口。）HTML 元素还可以彼此嵌套，构成一棵树。下面这段 HTML 使用分组元素 `<div>` 把两个按钮放在第一行、画布放在第二行：

```html
<div>
    <button id="drawButton">Draw</button>
    <button id="clearButton">Clear</button>
</div>
<div>
    <canvas id="canvas" width="256" height="256">
    </canvas>
</div>
```

::: definition 文档对象模型（Document Object Model, DOM）
当网页浏览器加载并渲染上述 HTML 文档时，每个元素都会在内存中对应一个对象实例（[`HTMLElement`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement) 的某个子类型）。这棵元素树称为**文档对象模型（DOM）**。树中每个元素都在屏幕上占据一块特定区域，通常是称为**边界框（bounding box）**的矩形区域；因此 DOM 不仅是一棵普通层次树，还是一棵**空间层次树**——子元素通常嵌套在父元素的边界框之内。
:::

几乎所有 GUI 系统都具备类似的可视化元素树。这棵元素树是极强的结构抽象，在典型 GUI 中同时承担三项核心职责：

- **输出（Output）**：元素的属性和子元素决定它在屏幕上显示的内容（例如按钮的标签就是其开始标签与结束标签之间的文本）。
- **输入（Input）**：元素可以挂接输入处理程序，响应用户的鼠标、键盘及其他事件（详见下节）。
- **布局（Layout）**：DOM 控制元素在屏幕上的排布与边界框分配。自动布局算法依据层叠样式表（CSS）中的样式规则自动计算每个元素的位置与尺寸。（CSS 布局不在 6.102 讨论范围之内。）

### 连接到 TypeScript

为了打造可交互的用户界面，HTML 页面可以加载 JavaScript 代码（或由 TypeScript 编译而来的 JavaScript）。代码可以通过 `getElementByIdAndType()` 获取树中元素的引用：

```ts
const drawButton: HTMLButtonElement = getElementByIdAndType('drawButton', HTMLButtonElement);
```

注意，这里使用的 `getElementByIdAndType()` 并非浏览器标准的 [`document.getElementById()`](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById)，而是课程封装的类型安全 TypeScript 版本（完整实现见官方示例 `draw.ts`：内部调用 `document.getElementById` 并通过 `assert(element instanceof elementType)` 收窄类型）。

DOM 元素是**可变的（mutable）**，因此代码可以通过修改属性或调用更改器方法来增删树中元素，或者改变元素外观。例如下面这行代码把按钮文字改成了 `"Draw Randomly"`：

```ts
drawButton.text = 'Draw Randomly';
```

## 输入处理与监听器模式（Input handling）

GUI 处理输入的方式与命令行或文本交互界面截然不同。典型的文本界面拥有一个**输入循环（input loop）**：打印提示符、读取用户输入的命令、解析命令并分发给程序的不同模块。

如果用同样的方式硬写一个 GUI，伪代码大概会像这样：

```ts
while (true) {
    // 伪代码
    read mouse click
    (x, y) = position of mouse click
    if (mouse was clicked on the Draw button) drawRandomShape();
    else if (mouse was clicked on the Clear button) clearCanvas();
    else if (mouse was clicked somewhere on the canvas) drawShapeAtPosition(x, y);
    ...
}
```

但在真实 GUI 开发中，我们不会直接写这种代码，因为它**缺乏模块化**。GUI 是由按钮、滚动条、文本框、菜单等大量可复用组件库拼装而成的，每个组件都必须自包含并能独立响应自身输入。因此，GUI 库在底层深处内置了一个输入循环，负责读取鼠标和键盘输入，并把事件精准分派给对应的 GUI 组件。

要让按钮在被点击时执行操作，你需要为它挂载一个**监听器（listener）**：

```ts
drawButton.addEventListener('click', (event: MouseEvent) => {
    drawRandomShape();
});
```

::: definition 监听器模式（Listener pattern）
GUI 事件处理是**监听器模式**的典型实例。在该模式中：
1. **事件源（event source）**生成一系列离散事件流；
2. 一个或多个其他模块订阅（即**监听**）该事件流，提供一个当新事件发生时被调用的函数。

在上面的按钮示例里：按钮是**事件源**，按钮点击是**事件**，客户端传入的箭头函数则是**监听器**。事件往往还附带额外信息，打包在事件对象中（如 `MouseEvent`）或作为参数传给监听函数。当事件发生时，事件源调用所有已订阅监听器的回调函数，将事件分发出去。
:::

于是，图形用户界面的控制流按如下方式运转：

- **事件循环**从鼠标和键盘读取输入（在 HTML/JavaScript 及大多数 GUI 框架中，这个循环隐藏在运行时内部，因此监听器看起来像是“自动魔法调用”的）；
- 每个监听器完成它的工作（例如修改界面上的 DOM 对象）后，**立即把控制权交还给事件循环**。

最后一点——监听器必须尽快返回事件循环——至关重要，因为这直接决定了用户界面能否保持流畅响应。

监听器模式不仅用于按钮点击。GUI 中的每个组件都会发出事件，这些高层事件通常是由鼠标、键盘、触控屏等底层输入设备事件组合而成的。例如在 HTML 中：

- 鼠标在按下和松开按键时发送底层事件 [`mousedown`](https://developer.mozilla.org/en-US/docs/Web/API/Element/mousedown_event) 和 [`mouseup`](https://developer.mozilla.org/en-US/docs/Web/API/Element/mouseup_event)；
- 键盘在按下和松开按键时发送类似的底层事件 [`keydown`](https://developer.mozilla.org/en-US/docs/Web/API/Element/keydown_event) 和 [`keyup`](https://developer.mozilla.org/en-US/docs/Web/API/Element/keyup_event)；
- 按钮（`<button>`）在先后收到 `mousedown` 和 `mouseup` 后发出 [`click`](https://developer.mozilla.org/en-US/docs/Web/API/Element/click_event) 事件；
- 下拉菜单（`<select>`）在用户通过鼠标或键盘选中不同选项时发出 [`input`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLElement/input_event) 事件；
- 文本框（`<input type=text>`）在内部文本因键盘或鼠标操作发生变化时发出 `input` 事件。

::: example 阅读练习：GUI 监听器初始化与调用链

#### 练习 10：事件发生顺序（Listeners）

按 HTML GUI 建立与运行的真实时间顺序排列以下 5 个事件：

1. HTML 代码 `<button id="launchButton">` 被网页浏览器解析，在 DOM 中创建出 `HTMLButtonElement` 对象。
2. 执行 `const launchButton: HTMLButtonElement = getElementByIdAndType('launchButton', HTMLButtonElement);`。
3. 执行 `launchButton.addEventListener('click', launchSpacecraft);`。
4. 输入事件循环接收到鼠标点击该按钮的事件。
5. 回调函数 `launchSpacecraft()` 被调用。

- **解析**：浏览器必须先解析 HTML 建立 DOM 节点（1），TypeScript 才能查询到按钮引用（2）并注册监听器（3）；之后当用户点击按钮时，事件循环收到点击事件（4），最终分发调用 `launchSpacecraft()`（5）。

#### 练习 11：控制反转的角色定位（Don’t call me, I’ll call you）

在代码 `drawButton.addEventListener('click', (event: MouseEvent) => { drawRandomShape(); });` 中，“模块的**客户端**把一段**代码**交给**该模块**去调用”：

- **客户端（the client）**是谁？—— **答案**：**配置 `drawButton` 的代码（the code setting up `drawButton`）**
- 提供的**代码（piece of code）**是什么？—— **答案**：**`() => { … }` 箭头函数**
- **该模块（that module）**是谁？—— **答案**：**`drawButton`**

#### 练习 12：动手实验（Try it）

在官方绘图示例（[`code.html`](https://web.mit.edu/6.102/www/sp26/classes/17-callbacks-guis/code.html)）的 `draw.html` 与 `draw.ts` 中，画布定义为 `<canvas id="canvas" width="200" height="300">`，`drawShape` 中包含 `console.log(\`canvas width: ${canvasElement.width}\`);`：

- 控制台打印的画布宽度是多少？—— **答案**：**`200`**
- 若修改代码同时打印 `canvasElement.height`，打印的画布高度是多少？—— **答案**：**`300`**

:::

## 事件源（Event sources）

监听器模式是一种通用的编程思想，在 TypeScript / JavaScript 中主要以两种 API 形式出现：

- **浏览器网页端**：可作为事件源的对象实现 `EventTarget` 接口，提供 [`addEventListener()`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener) 方法；
- **Node.js 端**：事件源继承或实现 `EventEmitter`，提供 [`on()`](https://nodejs.org/api/events.html#emitteroneventname-listener) 方法（[`addListener()`](https://nodejs.org/api/events.html#emitteraddlistenereventname-listener) 是 `on()` 的同义词）。

`addEventListener()` 与 `on()`/`addListener()` 的参数结构基本一致：第一个参数是事件类型名称字符串，第二个参数是事件发生时调用的回调函数。

## 监听器的常见陷阱（Pitfalls in listeners）

在 GUI 中使用监听器设计模式时，有三个常见陷阱必须警惕：

::: pitfall GUI 监听器的三大陷阱
1. **监听器必须快速运行并立即返回**
   如果监听器在响应事件时执行耗时的慢计算，整个用户界面就会卡死。因为监听器是由 GUI 事件循环调用的，在它返回之前，事件循环无法处理任何其他输入事件：
   ```ts
   drawButton.addEventListener('click', (event: MouseEvent) => {
       for (let i = 0; i < 1_000_000; i++) {
           drawRandomShape();
       }
   });
   ```
   绘制一百万个图形会导致漫长的停顿：网页彻底冻结，点击无反应、无法滚动、按键失灵，操作系统往往会把光标变成沙漏或旋转彩球。直到一百万个图形画完、监听器返回后，事件循环才会把积压在队列里的所有输入事件一次性处理。因此经验法则是：**GUI 监听器通常应在几毫秒内完成并返回**；若确需长耗时计算，必须借助并发机制异步处理。

2. **警惕互依赖引起的监听器环（Cycles）**
   当两个 GUI 组件相互依赖时，例如同时用数字输入框和滑动条控制图形大小：
   ```html
   <div>
       Size:
       <input type="number" id="sizeTextbox" value="10" min="1" max="50" maxlength="2">
       <input type="range" id="sizeSlider" value="10" min="1" max="50">
   </div>
   ```
   ```ts
   sizeTextbox.addEventListener('input', (event: Event) => {
       // 让滑动条同步文本框的值
       sizeSlider.value = sizeTextbox.value;
   });
   sizeSlider.addEventListener('input', (event: Event) => {
       // 让文本框同步滑动条的值
       sizeTextbox.value = sizeSlider.value;
   });
   ```
   这种双向监听在一般场景下可能形成**监听器环**：A 改变触发 B，B 改变又触发 A，陷入无限递归或事件风暴。在这个具体例子中，HTML 规范打破了死循环——`input` 事件明确规定只在**用户**通过鼠标或键盘修改值时触发，由**代码**赋值修改 `.value` 不会触发 `input` 事件。但在使用自定义事件或更复杂的框架时，依然必须时刻防范循环触发风险。

3. **不要忘记清理监听器（Clean up）**
   当程序进入不再需要接收某事件的状态时，应当主动移除不再使用的监听器。`EventTarget` 的 `addEventListener()` 与 `EventEmitter` 的 `on()`/`addListener()` 分别配有对应的移除方法 [`removeEventListener()`](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/removeEventListener) 和 [`off()`](https://nodejs.org/api/events.html#emitteroffeventname-listener)/[`removeListener()`](https://nodejs.org/api/events.html#emitterremovelistenereventname-listener)。忘记移除废弃监听器会导致内存泄漏、性能下降或意外的错误行为。
:::

## 回调机制与软件质量三维度的联系

从软件工程的三个核心目标来看，回调与监听器模式带来的工程收益十分明确：

- **易于变更（Ready for change）**：回调允许客户端在事件发生时注入自定义逻辑，而不必把具体行为硬编码在模块实现内部，大大提升了扩展灵活性。
- **避免 Bug（Safe from bugs）与易于理解（Easy to understand）**：如果试图用单个庞大的 `while` 输入循环统管大型系统里的所有可能事件，那段代码很快就会膨胀成无所不知、耦合一切的“巨兽”；而借助回调与监听器模式，系统中的每个模块都可以独立、模块化地只对自己关心的事件负责。
