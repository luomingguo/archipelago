---
title: Promises
type: lecture
lecture: 15
tags: [Promise, 异步编程, 协作式并发, 错误处理]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/15-promises/'
---
# Lec 15 Promises（Promises）

## TL;DR

- `Promise<T>` 表示一个已经启动但结果可能尚未就绪的并发计算，状态只能从 `pending` 单向转变为 `fulfilled`（携带 `T` 值）或 `rejected`（携带 `Error` 对象），且不可逆转。
- `await` 并不启动计算，而是等待已有 Promise 落定并解包返回值（或重抛异常）；`async` 函数总是返回 Promise，其内部的 `return` 与 `throw` 会自动转化为对应 Promise 的兑现或拒绝。
- JavaScript 每个全局环境只有一条用户代码执行线程，采用以 `await` 为让出点的**协作式并发**；`Promise.all()`、`Promise.any()` 与 `Promise.race()` 分别提供全成、任一成与最先落定的聚合语义。
- Promise 故意不提供同步轮询状态的方法，因为**忙等待（busy-waiting）**会占死单线程，使运行时系统永远拿不到控制权从而导致 I/O 永久无法完成。

## 学习目标与异步计算概述

本讲讨论如何借助 **Promise** 编写并发计算程序。我们从最高层的抽象入手——介绍 `Promise` 类型、`await` 操作符以及 `async` 异步函数声明，它们让 TypeScript 能以非常接近传统同步代码的方式驾驭并发；随后再深入底层，剖析 JavaScript 运行时系统究竟如何调度 `Promise`、`await` 与 `async` 的控制流交错。

## Promise 的概念与三种状态（Promises）

**Promise** 代表一个**已经启动但计算结果可能尚未就绪**的并发计算。这个名字源于“承诺”——它保证在未来某个时刻完成计算并交付结果。TypeScript 中的 `Promise` 是泛型类型：`Promise<T>` 表示一个最终预期产生类型为 `T` 的结果的并发计算。

以下是使用 Promise 表达并发计算的典型例子（部分来自 Node 标准库，部分为便于演示的概念函数）：

- `readFile(pathname: string, ...)` 返回 `Promise<string>`：文件在后台并发加载，最终承诺交付文件内容字符串。
- `diskSpace(folder: string)` 返回 `Promise<number>`：在后台遍历文件系统目录树并累加文件大小，最终承诺交付总字节数。
- `fetch(url: string)` 返回 `Promise<Response>`：在后台发起网络请求打开 URL，最终承诺交付 [HTTP Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) 对象。
- `timeout(milliseconds: number)` 返回 `Promise<void>`：启动一个持续指定毫秒数的定时器，最终交付的结果类型为 `void`（类似于无返回值函数）。这听上去像个“空头承诺”，但实际上非常有用——我们可以借此在定时器到期时触发后续计算。

最关键的一点是：**这些函数几乎会立即返回 Promise**。函数启动了一项耗时操作（如加载网页或扫描磁盘），但**不会阻塞等待它完成**，而是立刻返回一个与该并发计算关联的 Promise 对象；当后台计算结束时，结果就可以通过这个 Promise 取得。

这样做带来的直接收益就是**并发性**：只要先连续启动多个异步计算并收集各自的 Promise，它们就能同时推进：

```ts
const promise1 = fetch('http://www.mit.edu/');
const promise2 = fetch('http://www.harvard.edu/');
const promise3 = fetch('http://www.tufts.edu/');
// 此时我们已经同时向三台 Web 服务器发起了连接请求
```

更具体地讲，`Promise<T>` 是一个拥有三种状态的可变对象：

1. **`pending`（待定）**：关联的计算尚未结束。
2. **`fulfilled`（已兑现）**：计算成功结束，Promise 内部保存了产出的 `T` 类型结果值。
3. **`rejected`（已拒绝）**：计算因某种原因失败，Promise 内部保存了描述失败原因的 `Error` 对象。

每个 Promise 初始都处于 `pending` 状态，最终可能转变为 `fulfilled`（计算正常完成）或 `rejected`（计算抛出异常），也可能永远停留在 `pending` 状态（例如等待一个永远不会发生的事件）。一旦 Promise 进入 `fulfilled` 或 `rejected`，它的状态就**永久锁定**，无法再被重置回 `pending`。

在调试时直接打印 Promise，可以看到它当前的状态以及内部存储的结果。例如在 `npx ts-node` 交互环境中，刚创建时立即打印会看到 `<pending>`：

```ts
> const promise = fs.promises.readFile('account', { encoding: 'utf-8' }); console.log(promise);
Promise { <pending> }
```

假设 `account` 文件存在且内容为 `200`，由于读取文件比人手打字快得多，下一行再打印就会看到 Promise 已变为已兑现：

```ts
> console.log(promise);
Promise { '200' }
```

相反，如果 `account` 文件不存在，则会看到 Promise 处于 `<rejected>` 状态，原本应当抛出的异常对象被存入其中：

```ts
> console.log(promise);
Promise {
  <rejected> [Error: ENOENT: no such file or directory, open 'account'] { ... }
}
```

## 等待结果：`await` 操作符（Await）

我们已经知道如何启动并发计算并拿到对应的 `Promise` 对象，那么如何取出它最终产出的值呢？最直接的方式是使用 `await` 关键字：

```ts
const promise: Promise<string> = fs.promises.readFile('account', { encoding: 'utf-8' });
const data: string = await promise;
// 现在 data 的值是 '200'
```

`await` 是 TypeScript/JavaScript 内置的操作符，用于把 `Promise<T>` 类型的值转换为 `T` 类型的值。它会等待 Promise 进入 `fulfilled` 状态，然后将其解包取出承诺的结果；如果 Promise 变成了 `rejected`，`await` 则会直接**抛出异常**（抛出 Promise 内部保存的那个 `Error` 对象）。

**务必注意：`await` 并不触发或启动计算！** 计算早在生成 Promise 的函数被调用那一刻就已经开始执行了。等到控制流走到 `await` 这一行时，计算可能已经取得了一定进展，甚至早已完成了。

理解 `await` 的更好心智模型是：把它看作在**处理一次“延迟返回（deferred return）”的函数调用**。它等待计算结束，然后像普通同步函数调用一样，要么给出返回值，要么抛出异常。

借助 `await`，我们可以先把三个网页请求都并发发出去，再逐一等待它们的结果：

```ts
const promise1: Promise<Response> = fetch('http://www.mit.edu/');
const promise2: Promise<Response> = fetch('http://www.harvard.edu/');
const promise3: Promise<Response> = fetch('http://www.tufts.edu/');
// 此时已经开始并发联系三台 Web 服务器

const response1: Response = await promise1;
const response2: Response = await promise2;
const response3: Response = await promise3;
// 此时已经收到全部三台服务器的初始响应（除非其中某个失败并抛出异常）
```

后文还会介绍用 `Promise.all()` 同时等待多个 Promise 的更优写法。

同时，我们也能看出为什么“空”Promise（`Promise<void>`）同样有用——就像返回 [`void`](https://www.typescriptlang.org/docs/handbook/2/functions.html#void) 的函数一样：

```ts
const promise: Promise<void> = timeout(2000);
// 启动一个 2000 毫秒的定时器

await promise;
// 虽然没有返回数据，但执行到下一行时我们确定 2000 毫秒已经过去了
```

注意在 TypeScript 中，`void` 与 [`undefined`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#null-and-undefined) 是不同的概念：`void` 用于表示“函数不为了返回值而调用，仅关心它完成或产生副作用（如定时器延时）”；而 `undefined` 表示“‘缺少值’这一事实本身是有意义的”。

::: example 阅读练习：计算 Promise 与忙等待的执行耗时（Timing）

已知以下两个函数都用于等待指定毫秒数：

```ts
// 返回一个在调用后经过 milliseconds 毫秒兑现的 Promise
function timeout(milliseconds: number): Promise<void>;

// 在返回前忙等待 milliseconds 毫秒
function busyWait(milliseconds: number): void;
```

注意 `timeout` 使用 Promise，而 `busyWait` 不使用。判断以下 7 段代码各自大约需要多久才会打印 `'done'`：

1. **并发启动两个 `timeout` 再先后 `await`**：
   ```ts
   const promise1 = timeout(1000);
   const promise2 = timeout(2000);
   await promise1;
   await promise2;
   console.log('done');
   ```
   **答案：约 2 秒（2 seconds）**。两个计时器在最初两行同时启动并并行倒数；1 秒后 `promise1` 兑现，此时 `promise2` 已经走过了 1 秒，只需再等 1 秒即可。

2. **顺序执行两次 `busyWait`**：
   ```ts
   busyWait(1000);
   busyWait(2000);
   console.log('done');
   ```
   **答案：约 3 秒（3 seconds）**。同步调用逐个阻塞等待，$1 + 2 = 3$ 秒。

3. **等完第一个再启动第二个**：
   ```ts
   const promise1 = timeout(1000);
   await promise1;
   const promise2 = timeout(2000);
   await promise2;
   console.log('done');
   ```
   **答案：约 3 秒（3 seconds）**。由于第 2 行直接 `await promise1`，必须等 1 秒后第 3 行才会启动 `promise2`，总耗时 $1 + 2 = 3$ 秒。

4. **只启动不等待**：
   ```ts
   const promise1 = timeout(1000);
   const promise2 = timeout(2000);
   console.log('done');
   ```
   **答案：远小于 1 秒（much less than 1 second）**。两个 `timeout` 几乎立刻返回 Promise，代码没有遇到任何 `await`，直接打印 `done`。

5. **只等待第一个，不等待第二个**：
   ```ts
   const promise1 = timeout(1000);
   await promise1;
   const promise2 = timeout(2000);
   console.log('done');
   ```
   **答案：约 1 秒（1 second）**。等完 `promise1` 耗费 1 秒，启动 `promise2` 后没有 `await`，立刻打印 `done`。

6. **先启动 `timeout`，紧接着同步 `busyWait`**：
   ```ts
   const promise = timeout(1000);
   busyWait(2000);
   await promise;
   console.log('done');
   ```
   **答案：约 2 秒（2 seconds）**。`timeout(1000)` 已经启动了 1 秒计时；随后的 `busyWait(2000)` 独占线程空转 2 秒；2 秒结束后进入 `await promise` 时，1 秒早就超过了，`promise` 已经兑现，因此交出控制权后几乎立刻恢复并打印 `done`。

7. **对同一个 `promise` 重复 `await` 三次**：
   ```ts
   const promise = timeout(1000);
   await promise;
   await promise;
   await promise;
   console.log('done');
   ```
   **答案：约 1 秒（1 second）**。三次 `await` 针对的是同一个 Promise 对象；第 2 行等满 1 秒后 `promise` 永久进入 `fulfilled` 状态，第 3、4 行的 `await` 不会重新计时，交出控制权后会几乎立刻取回已兑现的结果。
:::

## 异步函数（Asynchronous Functions）

前面用到的返回 Promise 的函数（`readFile`、`fetch`、`timeout`）都是**异步函数（asynchronous function）**——即**在自身计算彻底完成之前就把控制权交还给调用者的函数**。与之相对的是更熟悉的同步函数：必须等到计算全部算完、结果已知时才返回控制权。

在现代 TypeScript/JavaScript 中，使用 `async` 关键字声明异步函数，且其返回类型**必须**写作 `Promise<T>`：

```ts
async function getBalance(): Promise<number> {
    const data: string = await fs.promises.readFile('account', { encoding: 'utf-8' });
    const balance: number = parseInt(data);
    if (isNaN(balance)) throw new Error('account does not contain a number');
    return balance;
}
```

可以看到，在 `async` 函数体内部，依然可以像同步函数那样直接写 `return` 和 `throw` 语句——运行时会自动把它们转化为对所返回 Promise 的操作：`return balance` 会使该 Promise 以 `balance` 值**兑现**，而 `throw` 会使该 Promise 以传入的 `Error` 对象**拒绝**。

由于 `getBalance()` 返回的是 `Promise<number>`，调用方必须恰当地与 Promise 交互，最典型的方式就是 `await`：

```ts
const myBalance = await getBalance();
```

同时，**`await` 绝对不能出现在普通同步函数（未标记 `async` 的函数）内部**。TypeScript 会在编译期静态强制检查这一点，直接给出静态错误。

::: example 阅读练习：异步函数调用、`async` 传染性与顶层类型

**练习 1：`getBalance()` 的合法调用方式（Windfall）**

已知 `getBalance(): Promise<number>`，以下哪些表达式合法？

- `await ( 10 * getBalance() )` —— **错误**。`getBalance()` 的类型是 `Promise<number>`，不能直接参与 `10 * ...` 乘法运算，编译器报错。
- **`10 * await getBalance()`** —— **正确**。`await` 先把 `Promise<number>` 解包为 `number`，再与 `10` 相乘。
- `10 * getBalance()` —— **错误**。同第一项，Promise 不能直接做算术乘法。

**练习 2：表达式静态类型判断（Double balance）**

判断以下两个表达式的类型：

- `[ getBalance(), getBalance() ]` —— **`Array<Promise<number>>`**（数组元素是两个尚未解包的 Promise）。
- `[ await getBalance(), await getBalance() ]` —— **`Array<number>`**（两个元素均已通过 `await` 解包为 `number`）。

**练习 3：`await` 的逐层向上传递（It's awaits all the way down）**

给定同步调用链 `main -> f -> g`：

```ts
function main(): void { console.log(f()); }
function f(): number { return g() + 50; }
function g(): number { return 0; }
```

现在把 `g()` 内部改为使用 `await`：

```ts
function g(): number { return await getBalance(); }
```

此时程序存在静态编译错误，需要在 `g()`、`f()` 和 `main()` 上分别做哪些改动？

1. **对 `g()` 的修改**：
   - 将 `function` 改为 `async function`；
   - 将返回类型 `g(): number` 改为 `g(): Promise<number>`。
   （无需添加 `try-catch`。）
   ```ts
   async function g(): Promise<number> { return await getBalance(); }
   ```
2. **对 `f()` 的修改**：
   - 因 `g()` 现在返回 `Promise<number>`，必须将 `g() + 50` 改为 `(await g()) + 50`；
   - 因使用了 `await`，将 `function` 改为 `async function`；
   - 将返回类型 `f(): number` 改为 `f(): Promise<number>`。
   ```ts
   async function f(): Promise<number> { return (await g()) + 50; }
   ```
3. **对 `main()` 的修改**：
   - 将 `console.log(f())` 改为 `console.log(await f())`（否则只会打印出 `Promise { <pending> }` 而非数值结果）；
   - 将 `function` 改为 `async function`；
   - 将返回类型 `main(): void` 改为 `main(): Promise<void>`。
   ```ts
   async function main(): Promise<void> { console.log(await f()); }
   ```
:::

### 顶层 `await`（Top-level `await`）

前面把 `g`、`f` 一路改到入口函数 `main` 都成了 `async`，那么在任何函数之外的模块最顶层代码里直接调用 `main()` 时该怎么处理呢？

```ts
async function main(): Promise<void> { ... }
...
main(); // 该如何处理 main() 返回的 Promise？
```

如果把最后一行直接改成 `await main()`，在没有外层 `async` 函数包裹的情况下能通过吗？答案取决于代码运行的 JavaScript 模块环境：

- **现代 ES6 模块（ECMAScript 6 modules）**：允许使用[顶层 `await`（top-level await）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules#top_level_await)，其语义与在 `async` 函数中完全一致（6.102 课程代码尽量采用现代模块规范，因此直接支持顶层 `await`）：

  ```ts
  async function main(): Promise<void> { ... }
  ...
  await main(); // 在现代 ES6 模块中完全合法，会等待 main() 执行结束
  ```

- **传统非模块化脚本**：顶层代码是同步执行的，不允许使用 `await`，直接写 `await main()` 会报语法/编译错误。在这种环境下的标准做法是：把所有顶层逻辑放进异步 `main()` 中，然后**直接调用它而不等待**。Node.js 运行时会追踪所有未决的 Promise，不会在 `main()` 的 Promise 落定之前提前退出进程。为了向编译器和读者明确表达“我们有意忽略该 Promise 返回值”，避免触发未处理 Promise 警告，可以在调用前加上 [`void`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/void) 运算符：

  ```ts
  async function main(): Promise<void> { ... }
  ...
  void main(); // 启动 main() 但不等待它，在所有 JS 环境中均合法
  ```

## 协作式并发模型（Concurrency Model）

下面深入一层，看看 JavaScript 运行时系统（如 Node.js、[Deno](https://deno.com/)、[Bun](https://bun.sh/) 或 Web 浏览器）到底是如何执行异步函数的。

正如在 [Lec 14](./lec14.md) 所介绍的，**JavaScript 每个全局环境只有一条用户控制线程**（虽然 `Worker` 能创建新线程，但每个 Worker 拥有全新的全局环境，通常只能通过消息传递与外界通信，不能直接共享常规可变对象）。

这就引出一个核心问题：既然单个 JavaScript 环境里只有一条控制线程，那么“多个异步函数同时在推进”究竟是什么意思？当一个异步函数还没算完就返回了 Promise，它**何时**以及**如何**重新拿回控制权，继续算完并最终兑现或拒绝那个 Promise？

我们通过同时读取两个银行账户余额并求和的例子，逐步追踪它的完整执行流：

```ts
async function totalBalance(): Promise<number> {
    const checkingPromise = getBalance('checking');
    const savingsPromise = getBalance('savings');
    return (await checkingPromise) + (await savingsPromise);
}

async function getBalance(account: string): Promise<number> {
    const data: string = await fs.promises.readFile(account, { encoding: 'utf-8' });
    return parseInt(data);
}
```

假设某个客户端调用了 `totalBalance()`，幕后会依次发生以下 10 步：

1. `totalBalance` 调用 `getBalance('checking')`，后者调用 `fs.promises.readFile`，向运行时发起文件读取并**立即**返回一个表示文件内容的 `Promise<string>`。
2. `getBalance('checking')` 紧接着遇到 `await`，必须让出控制权。于是它构造一个新的 `Promise<number>` 代表自己的最终结果，并将这个 Promise 返回给调用方 `totalBalance`。
3. `totalBalance` 并未立刻 `await` 它，而是把它存入局部变量 `checkingPromise`，接着直接调用 `getBalance('savings')`。
4. `getBalance('savings')` 经历完全相同的流程：发起文件读取，在 `await` 处让出控制权，把代表储蓄账户余额的 `Promise<number>` 返回给 `totalBalance` 并存入 `savingsPromise`。
   - 此时 `totalBalance` 已经同时发起了两个并发计算（分别加载 `checking` 和 `savings` 文件）。**“先发起调用保存 Promise，稍后再统一 `await`”正是基于 Promise 实现并发的精髓**：它让两个计算独立推进，而不是等第一个彻底完成才开始第二个。
5. 随后 `totalBalance` 必须把两个 Promise 解包才能相加。TypeScript/JavaScript 严格[从左到右求值表达式](https://en.wikipedia.org/wiki/Evaluation_strategy#Evaluation_orders)，因此先执行 `await checkingPromise`。由于此时 `checkingPromise` 仍在 `pending` 中，`totalBalance` 构造一个代表自己总和结果的 `Promise<number>` 并返回给最初的调用方。
6. 最初的调用方（代码未展示）继续执行它后面的同步部分，最终将控制权交还给 JavaScript 运行时系统（即最初启动我们这段代码的总调度者）。运行时系统则在后台处理文件 I/O 等底层任务。
7. 假设 `savings` 文件率先读取完毕，其 `Promise<string>` 以 `"200"` 兑现。运行时把控制权交回给一直在等待它的 `getBalance('savings')`，`await` 表达式求值为 `"200"`。`getBalance('savings')` 算完 `parseInt` 并返回 `200`，从而将 `savingsPromise` 兑现为 `200`，随后交还控制权给运行时。由于此刻 `totalBalance` 正在等的是 `checkingPromise` 而非 `savingsPromise`，`totalBalance` 暂不恢复。
8. 接着 `checking` 文件也加载完成，其 `Promise<string>` 以 `"50"` 兑现。运行时唤醒 `getBalance('checking')`，后者将 `checkingPromise` 兑现为 `50` 并把控制权交还给运行时。
9. 因为 `totalBalance` 正挂在 `await checkingPromise` 上，运行时立即将 `50` 交给 `totalBalance` 恢复执行。紧接着表达式向右求值，遇到 `await savingsPromise`，于是 `totalBalance` **再次把控制权交还给运行时**。
10. 由于 `savingsPromise` 早已兑现为 `200`，运行时很快（甚至立刻在下一微任务回合）就会把控制权和 `200` 交回给 `totalBalance`。`totalBalance` 计算出 `50 + 200 = 250` 并执行 `return`，最终将自己返回给最初调用方的 Promise 兑现为 `250`。

这段追踪揭示了异步控制流的四条核心规律：

- **每一个 `await` 都是异步函数主动交出控制权的让出点**。
- 在异步函数中遇到**第一个 `await`** 时，“交出控制权”表现为**把该函数自己的 Promise 返回给直接调用者**；**后续的 `await`** 则是直接把控制权交还给 JavaScript 运行时系统。
- 每次从 `await` 恢复执行时，**控制权都是由运行时系统交回来的**。
- 一个异步函数在逻辑上被 `await` 切割成了若干连续计算片段；不同异步函数调用的这些片段会在运行时的调度下**交错执行**。

这种并发模型被称为**[协作式并发（cooperative concurrency）或非抢占式并发（non-preemptive concurrency）](https://en.wikipedia.org/wiki/Cooperative_multitasking)**：只有一条控制线程，各个并发计算必须自觉地在明确声明的节点（如 `await` 和 `return`）让出控制权，彼此才有机会运行。

**重要细节**：即使 `await` 等待的 Promise **早已兑现**（如第 9 步中的 `savingsPromise`），`await` **依然会交出控制权**！它可能会几乎立刻重新取回控制权，但在那之前，它会先给运行时和其他就绪的异步计算一次继续推进的机会。

这也让我们看到 `async` 函数里的 `await` 与[生成器函数（Lec 10）](./lec10.md)里的 `yield` 在机制上的高度相似性：两者都会暂停当前函数并交出控制权，在特定条件满足时恢复执行——`await` 等待所等 Promise 兑现后恢复，`yield` 等待调用方请求下一个元素（`next()` 或 `for` 循环迭代）时恢复，因此两者都是**协作式并发**的体现。

最后需要澄清：“只有一条控制线程”是指**只有一条线程在运行我们的 TypeScript/JavaScript 代码**。JavaScript 运行时系统内部完全可以使用其他后台线程来处理网络、页面渲染或文件系统读写（正是这些后台工作让 `readFile()` 或 `fetch()` 返回的 Promise 最终得以兑现），但等待这些 Promise 的 JS/TS 代码，必须排队等到那唯一一条主执行线程空闲时才会恢复执行。

::: example 阅读练习：控制流跟踪、并发写法辨析与无限异步循环

**练习 1：统计第 6 步时挂起的 Promise 数量（Promises promises）**

在上面 `totalBalance` 的第 6 步——即控制权首次回到 JavaScript 运行时系统那一刻（仅考虑展示出来的代码）：

1. **有多少个 `Promise<number>` 处于 `pending` 状态？** **3 个**。分别是 `checkingPromise`（由 `getBalance('checking')` 返回）、`savingsPromise`（由 `getBalance('savings')` 返回）以及 `totalBalance()` 自己返回给外层调用者的 Promise。
2. **有多少个 `Promise<string>` 处于 `pending` 状态？** **2 个**。分别是两次 `getBalance` 调用各自发起 `fs.promises.readFile(...)` 所返回的 Promise。

**练习 2：五种 `totalBalance` 写法的并发性对比（Checking carefully）**

将 `totalBalance` 的函数体改写为下列 5 种形式（省略变量类型标注），分别判断它们的并发行为或编译结果：

1. 先分别保存两个 Promise 再依次等待：
   ```ts
   const savings = getBalance('savings');
   const checking = getBalance('checking');
   return (await savings) + (await checking);
   ```
   **并发：两个文件同时加载**。前两行都先发起异步调用并保存 Promise，之后才 `await`。

2. 先 `await` 第一个调用再发起第二个调用：
   ```ts
   const checking = await getBalance('checking');
   const savings = await getBalance('savings');
   return checking + savings;
   ```
   **非并发：`checking` 文件总是彻底加载完之后，才开始加载 `savings` 文件**。第 1 行的 `await` 阻塞了第 2 行的启动。

3. 直接对两个 Promise 做加法：
   ```ts
   const checking = getBalance('checking');
   const savings = getBalance('savings');
   return checking + savings;
   ```
   **编译失败（静态类型错误）**。`checking` 和 `savings` 都是 `Promise<number>`，不能直接使用 `+` 相加。

4. 先启动 `checking`，再在左操作数中启动 `savings`：
   ```ts
   const checking = getBalance('checking');
   return (await getBalance('savings')) + (await checking);
   ```
   **并发：两个文件同时加载**。第 1 行已经启动了 `checking` 的读取；第 2 行从左到右求值时，先调用 `getBalance('savings')` 启动 `savings` 的读取，**然后**才在左边的 `await` 处挂起让出控制权，因此两个文件读取在后台同时进行！

5. 在同一加法表达式中直接依次 `await`：
   ```ts
   return (await getBalance('savings')) + (await getBalance('checking'));
   ```
   **非并发：`savings` 文件总是彻底加载完之后，才开始加载 `checking` 文件**。表达式从左到右求值，左操作数 `await getBalance('savings')` 彻底落定后，右操作数 `getBalance('checking')` 才会被调用。

**练习 3：永不终止的异步时钟（Tick tock）**

分析如下 `clock` 函数：

```ts
async function clock(milliseconds: number): ________ {
    while (true) {
        await timeout(milliseconds);
        console.log('tick');
    }
}
```

1. **横线处 `clock()` 的返回类型是什么？** **`Promise<void>`**。`async` 函数必须返回 Promise，且函数体没有具体返回值。
2. **直接调用 `clock(1000)` 会发生什么？** **几乎立即返回一个 Promise**。`clock(1000)` 同步执行到第一个 `await timeout(1000)` 时立即交出控制权并返回 `Promise<void>` 给调用方（同时它自己会在后台通过事件循环每秒打印一次 `'tick'`）。
3. **执行 `await clock(1000)` 会发生什么？** **永远不会返回，且每秒打印一次 `'tick'`**。因为 `while (true)` 永不退出，`clock(1000)` 返回的 Promise 永远处于 `pending` 状态，`await` 会一直等待下去。
:::

## 聚合多个 Promise（Aggregating Promises）

当同时启动多个并发异步任务时，经常需要用类似逻辑“与（AND）”或“或（OR）”的组合器把多个 Promise 聚合成一个：

- **[`Promise.all()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)（逻辑 AND）**：接收一个可迭代的 Promise 集合，返回一个新的单一 Promise。它会等待**所有**子 Promise 都兑现，并以数组形式按输入顺序返回所有结果；只要其中**任意一个**子 Promise 失败拒绝，整个 `Promise.all()` 也会立即失败拒绝：

  ```ts
  const allResponses: Array<Response> = await Promise.all([
      fetch('http://www.mit.edu/'),
      fetch('http://www.harvard.edu/'),
      fetch('http://www.tufts.edu/')
  ]);
  ```

- **[`Promise.any()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/any)（逻辑 OR，等待首个成功）**：等待**任意一个**子 Promise 成功兑现并立即返回它的结果；只有当**全部**子 Promise 都失败拒绝时，整个 `Promise.any()` 才会失败。常用于向多个冗余镜像服务发请求：

  ```ts
  const firstResponse: Response = await Promise.any([
      fetch('http://www.mit1.edu/'),
      fetch('http://www.mit2.edu/'),
      fetch('http://www.mit3.edu/')
  ]);
  ```

- **[`Promise.race()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/race)（逻辑 OR，等待首个落定）**：只要任意一个子 Promise 最先落定（无论是兑现还是拒绝），就立刻以相同结果或错误结束。最经典的用途是为异步操作添加超时控制：

  ```ts
  const responseOrTimeout: Response | void = await Promise.race([
      fetch('http://www.mit.edu/'),
      timeout(5000)
  ]);
  ```

::: example 阅读练习：被遗忘的 Promise 与同步改异步的顺序特征

**练习 1：丢弃异步调用返回的 Promise（Dropped promises）**

最初我们有一个同步移动文件夹的辅助函数和清理流程：

```ts
function keep(source: string, dest: string): void {
    const sourcePath = `/Users/bitdiddle/Downloads/${source}`;
    const destPath = `/Users/bitdiddle/Documents/${dest}`;
    fs.renameSync(sourcePath, destPath);
}

function cleanupFilesystem(): void {
    // 将多个文件合并……

    // 移动 6.102 相关文件夹
    for (const folder of ['readings', 'psets', 'quizzes']) {
        keep(folder, `6.102/${folder}`);
    }

    // 清空 Downloads 文件夹……
}
```

现在为了并发移动三个文件夹，我们把 `keep()` 改写为异步函数，却**忘了修改调用方 `cleanupFilesystem()`**：

```ts
async function keep(source: string, dest: string): Promise<void> {
    const sourcePath = `/Users/bitdiddle/Downloads/${source}`;
    const destPath = `/Users/bitdiddle/Documents/${dest}`;
    await fs.promises.rename(sourcePath, destPath);
}
```

1. **`cleanupFilesystem()` 会出现什么问题？**
   **无编译或运行时报错，但（可能）产生错误结果（`no error but (potentially) wrong result`）**。因为调用 `keep(...)` 时丢弃返回的 `Promise<void>` 在语法与类型上完全合法，但 `cleanupFilesystem()` 不会等待文件夹移动完成，就会继续往下执行“清空 `Downloads` 文件夹”，极可能把还没来得及移走的课程文件一并删掉！
2. **重构 `cleanupFilesystem()` 的最佳方式是什么？**
   **使用 `Promise.all()`**。将 `cleanupFilesystem` 改为 `async` 函数，先通过 `map` 并发发起三次 `keep(...)` 调用收集全部 Promise，再用 `await Promise.all(...)` 等待它们全部移动完毕后再清空 `Downloads`：
   ```ts
   async function cleanupFilesystem(): Promise<void> {
       // ...
       const folders = ['readings', 'psets', 'quizzes'];
       await Promise.all(folders.map(folder => keep(folder, `6.102/${folder}`)));
       // 全部移动完成后再安全清空 Downloads……
   }
   ```

**练习 2：从同步调用到异步组合的行为对比（From synchronous to asynchronous）**

最初 `f`、`g`、`h` 和 `main` 全是同步函数：`function main(): void { f(); g(); h(); }`。随后 `f`、`g`、`h` 全部改成了异步函数。对照以下 5 条性质，逐一判断原同步版与 3 种异步改写版的行为：

- 性质 ① **串行（serially）**：`f`、`g`、`h` 的执行在时间上绝不重叠；
- 性质 ② **并发（concurrently）**：`f`、`g`、`h` 的执行在时间上可能重叠；
- 性质 ③ `f` 总是先于 `g` 启动，`g` 总是先于 `h` 启动；
- 性质 ④ `f` 总是先于 `g` 结束，`g` 总是先于 `h` 结束；
- 性质 ⑤ `main` 总是在 `f`、`g`、`h` 全部结束之后才结束。

1. **原同步版本** `f(); g(); h();`：**① 串行、③ 启动有序、④ 结束有序、⑤ `main` 最后结束**（仅 ② 不成立）。
2. **依次 `await`**：`await f(); await g(); await h();`：**① 串行、③ 启动有序、④ 结束有序、⑤ `main` 最后结束**（虽然都是异步函数，但逐个等待退化成了纯串行执行）。
3. **前两个不等待**：`f(); g(); await h();`：**② 并发、③ 启动有序**。注意：④ 不成立（三者并发，结束顺序不确定）；**⑤ 也不成立**（`main` 只等了 `h()`，完全可能在 `f()` 或 `g()` 尚未完成时就返回了！）。
4. **使用 `Promise.all`**：`await Promise.all([f(), g(), h()]);`：**② 并发、③ 启动有序、⑤ `main` 最后结束**。注意数组 `[f(), g(), h()]` 从左到右求值因此启动仍有序，三者并发推进故 ④ 结束顺序不固定，而 `Promise.all` 保证了 ⑤ `main` 在三者全完成后才完成。
:::

## 切勿忙等待（Never Busy-Wait）

我们已经看到，`Promise` 只有一个观察者操作——`await`，它让客户端获取 Promise 的值（并且总是先交出控制权，必要时挂起等待 Promise 兑现）。**JavaScript 故意没有在 `Promise` 上提供直接查询状态的方法（如“你还在 pending 吗？”），也没有提供不交出控制权就能同步取值的 API**。

这样设计有充分理由：如果存在这类方法，程序员就会被诱惑去写**忙等待（busy-waiting）**代码——在一个死循环里反复检查事件是否发生，而不交出控制权。比如下面这个忙等待计时器：

```ts
async function busyWait(milliseconds: number): Promise<void> {
    const now = new Date().getTime(); // new Date().getTime() 返回当前系统毫秒时间戳
    const deadline = now + milliseconds;
    while (new Date().getTime() < deadline) {
        // 什么都不做，只是空转忙等待直到系统时间到达 deadline
    }
}
```

这段代码在狭义上“能用”——调用 `busyWait(500)` 确实会耗满 500 毫秒后兑现返回。但由于 `while` 循环体里**没有任何 `await`**，`busyWait` 在这半秒钟内从未交出控制权，导致整个程序里所有其他异步函数完全失去运行机会，运行时系统也拿不到控制权。整个程序会彻底冻结，直到 `busyWait()` 跑完为止，因此它毫无并发价值。

如果假设 `Promise` 提供了同步查询状态的 `isPending()` 和 `get()`，程序员就可能写出下面这种灾难性的代码：

```ts
const promise = readFile('account', { encoding: 'utf-8' });
while (promise.isPending()) { // 假设代码：isPending() 并不存在
    // 忙等待！极其糟糕的做法
}
const data: string = promise.get(); // 假设代码：get() 并不存在
```

这段代码不仅会冻结整个程序，而且**永远无法达成目的**：因为忙等待循环死死霸占着唯一的控制线程，控制权永远回不到负责处理磁盘 I/O 事件的顶层运行时系统手里，于是 `readFile()` 的结果永远没机会把 `promise` 标记为 `fulfilled`，`isPending()` 永远为 `true`，程序彻底死锁卡死！

在并发编程中，忙等待几乎总是坏主意（仅有自旋锁等极少数底层例外），而在单线程协作式的 Promise / `async`/`await` 模型中它更是致命毒药。正确的做法永远是使用 `await` 主动让出控制权并响应 Promise 的状态迁移。

## Promise 与异常处理（Promises and Exception Handling）

前文主要聚焦于正常返回路径：异步函数通过 `return` 把结果存进 Promise 使之兑现，然后由 `await` 解包取出该值。同样重要的是理解异步编程中的**错误处理机制**：

- 当 `async` 函数内部抛出异常时，其关联的 Promise 会转变为 **`rejected`（已拒绝）**状态，异常对象被保存在该 Promise 中；
- 当控制流执行到等待这个 Promise 的 `await` 表达式时，`await` 不会给出普通返回值，而是将保存的那个异常重新**抛出**。

可以把 `await` 统一理解成“获取异步函数的最终结果——无论是正常返回值，还是抛出的异常”。

对比同步函数与异步函数的调用方式：调用同步函数时，**调用点与结果/异常发生在同一行**：

```ts
try {
    // fs.readFileSync() 是同步的：当场运行完毕，要么返回文件内容，要么当场抛出异常
    fileContents = fs.readFileSync('account', { encoding: 'utf-8' });
} catch (e) {
    // 捕获 fs.readFileSync() 抛出的异常
    console.error("can't read account file");
}
```

而调用异步函数时，**调用与结果在时间上分离**，异常处理也随之推迟到 `await` 处：

```ts
// fs.promises.readFile() 是异步的：它只返回一个 Promise，绝不会在这一行直接抛出文件错误异常
const promise = fs.promises.readFile('account', { encoding: 'utf-8' });
...
// 程序稍后（或别处）在 await 该 Promise 时统一捕获可能发生的异常
try {
    fileContents = await promise;
} catch (e) {
    // 捕获 fs.promises.readFile() 拒绝 Promise 时携带的异常
    console.error("can't read account file");
}
```

当你自己**编写**一个 `async` 异步函数时，想要拒绝自己的 Promise，正确做法就是直接像普通函数那样 `throw` 异常：

```ts
async function getBalance(account: string): Promise<number> {
    const data: string = await fs.promises.readFile(account, { encoding: 'utf-8' });
    const balance: number = parseInt(data);
    if (Number.isNaN(balance)) {
        throw new Error('account balance is not an integer'); // 抛出异常会自动拒绝返回的 Promise
    }
    return balance;
}
```

你不需要专门调用 `Promise.reject()` 来构造拒绝态的 Promise——在 `async` 函数中，`throw` 负责拒绝 Promise，正如 `return` 负责兑现 Promise 一样自然。

::: example 阅读练习：异步函数中的前置条件断言异常（Assert）

观察下面这个带前置条件断言的异步函数及一次违规调用：

```ts
// requires: n >= 0
// effects: ...
async function f(n: number): Promise<void> {
    assert(n >= 0);
    ...
}

const promise = f(-1);
```

仅考虑 `const promise = f(-1);` 这一行代码的执行过程，以下哪些事件会实际发生？

- `f()` 被调用 —— **发生**。
- `assert()` 被调用 —— **发生**（`async` 函数体在第一个 `await` 之前的部分会立即同步执行）。
- `assert()` 抛出异常 —— **发生**（`-1 >= 0` 为假，抛出 `AssertionError`）。
- 异常对象的引用被存入 Promise —— **发生**（`async` 函数机制会自动捕获内部未处理的异常，将其封装进返回的 Promise 中）。
- Promise 被标记为 `rejected` —— **发生**。
- `f()` 返回一个 `Promise` 对象的引用 —— **发生**（异常不会从 `f(-1)` 调用处直接同步向外飞出，而是转化为返回的已拒绝 Promise）。
- 该 `Promise` 引用被存入局部变量 `promise` —— **发生**。
- Promise 被标记为 `fulfilled` —— **不发生**。
- 程序在这一行直接报错终止 —— **不发生**（该行没有 `await promise`，异常已被包进 `promise` 并成功赋值给变量 `promise`，当前语句正常执行完毕；只有当后续 `await promise` 且未 `try/catch`，或者始终未处理该拒绝直到运行时检测未捕获拒绝时，才会报出未处理错误）。
:::

## Promise 如何支撑软件质量

本讲系统梳理了基于 Promise 的异步并发编程机制：

- Promise 代表一个已启动但尚未必完成的计算，支持编写**绝不忙等待**的并发代码；
- `await` 负责交出控制权并获取 Promise 的最终结果（返回值或异常）；
- `Promise.all()`、`Promise.any()`、`Promise.race()` 为多路并发提供结构化聚合；
- `async` 函数将控制权返还给调用者或 JavaScript 运行时，使顺序化书写的函数体在 `await` 边界处实现协作式交错。

对照软件工程的三大质量支柱：

- **避免出错（Safe from bugs）**：Promise 类型配合静态检查强迫调用方在结果未就绪前无法把它当普通值使用（必须经过 `await` 解包），避免未就绪数据的误用；
- **易于理解（Easy to understand）**：`async`/`await` 让异步流程读起来近似直线型的同步代码，极大降低心智负担；但正如所有并发模型一样，`await` 边界处的交错仍可能带来微妙的竞态副作用（下一讲将专门解决）；
- **易于修改（Ready for change）**：Promise 作为一等值可以被保存、传递与灵活组合（`all`/`any`/`race`），这是传统裸线程和底层 Worker 难以优雅支持的抽象能力。

::: insight
`await` 只让异步代码看起来像顺序代码，并没有消除并发边界。每个 `await` 都可能让其他任务运行，因此在它前后跨越的可变状态、超时、取消和重复执行都应被视为接口设计问题，而不是实现细节。
:::
