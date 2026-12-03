---
title: 并发
type: lecture
lecture: 14
tags: [并发, 共享内存, 消息传递, 竞态条件, 线程]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/14-concurrency/'
---
# Lec 14 并发（Concurrency）

## TL;DR

- 并发指多个计算在时间上重叠执行，主要通过**共享内存**（读写共享对象）或**消息传递**（经通道收发排队消息）两种模型协作。
- 进程拥有隔离的私有内存，抽象为“虚拟计算机”；线程共享所属进程的内存，抽象为“虚拟处理器”；单核或多核处理器通过非确定性的**时间片轮转**交错或并行执行多个线程。
- TypeScript/Node 的 `Worker` 虽然在文档中也称线程，但每个 Worker 拥有独立的全局环境与模块副本，主要通过消息传递通信，行为更接近轻量级进程。
- 当系统正确性依赖并发事件的相对时序时就会出现**竞态条件**；无论是共享内存的读写交错还是消息传递的请求交错都会破坏不变式，且这类**海森堡 bug** 极难复现并常在打印或断点调试时“消失”。

## 学习目标

本讲将介绍并发编程的三大核心概念：

- 并发编程的两种通信模型：**消息传递（message-passing）**与**共享内存（shared-memory）**；
- 并发执行的载体：**进程（processes）**、**线程（threads）**以及**时间片轮转（time slicing）**；
- **竞态条件（race conditions）**的危害及其调试难点。

## 什么是并发（Concurrency）

**并发（Concurrency）**意味着多个计算在同一时间段内同时发生。在现代软件开发中，无论我们喜欢与否，并发都无处不在：

- 网络中多台计算机协同工作；
- 一台计算机上同时运行多个应用程序；
- 一台计算机内部拥有多个处理器（如今通常是单颗芯片上的多个处理器核心）。

事实上，并发已成为现代编程的刚需：

- Web 网站必须同时响应大量并发用户的请求；
- 移动应用需要把部分计算放到云端服务器上完成；
- 图形用户界面（GUI）几乎总是需要不阻塞用户交互的后台任务——例如当你正在编辑 TypeScript 代码时，VS Code 就在后台实时编译并做类型检查。

在可预见的未来，掌握并发编程只会越来越重要：处理器的单核时钟主频已不再持续飙升，每一代新芯片的算力提升主要来自塞入更多核心。因此，想让计算跑得更快，就必须把计算拆分成多个可并发执行的部分。

## 并发编程的两种模型（Two Models for Concurrent Programming）

并发计算主要有两种经典通信模型：**共享内存**与**消息传递**。

### 共享内存（Shared memory）

在**共享内存模型**中，并发模块通过读写内存中同一个共享对象来交互。如下图所示，A 和 B 是能够访问同一片共享内存空间的并发模块；蓝色对象由 A 或 B 各自私有（仅单个模块能访问），而橙色对象被 A 和 B 共享（两个模块都持有指向它的引用）。

![并发模块 A 与 B 通过读写共享内存中的橙色对象进行交互，各自同时持有蓝色私有对象](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6677fe93ec951.png)

共享内存模型的典型场景包括：

- A 和 B 是同一台计算机中的两个处理器（或两个处理器核心），共享同一块物理内存；
- A 和 B 是运行在同一台机器上的两个程序，共享同一个文件系统中的同一批文件并可同时读写；
- A 和 B 是同一个程序中的两个线程（下文详述），共享同一批内存对象。

### 消息传递（Message passing）

在**消息传递模型**中，并发模块通过通信通道互相发送消息来交互。模块向外发送消息，每个模块收到的消息会进入队列依次等待处理。

![并发模块 A 与 B 通过通信通道和传入消息队列互相发送消息进行交互](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/667800709f147.png)

消息传递模型的典型场景包括：

- A 和 B 是网络中通过网络连接通信的两台计算机；
- A 和 B 是 Web 浏览器与 Web 服务器：A 建立到 B 的连接并请求网页，B 将网页数据发回给 A；
- A 和 B 是即时通讯客户端与服务器；
- A 和 B 是同一台计算机上运行、通过命令行[管道（pipe）](https://en.wikipedia.org/wiki/Anonymous_pipe)连接标准输入输出的程序，例如 `ls | grep`。

## 进程、线程与时间片轮转（Processes, Threads, Time-slicing）

消息传递与共享内存描述的是并发模块之间**如何通信**，而并发模块本身主要有两种执行载体：**进程**与**线程**。

### 进程（Process）

**进程（Process）**是一个正在运行的程序实例，它与同一台机器上的其他进程相互隔离，特别是拥有专属于自己的私有内存空间。

抽象来看，可以把进程想象成一台**虚拟计算机（virtual computer）**——它让程序感觉自己独占了整台机器，就像操作系统刚为这个程序专门划出了一台带全新内存的独立电脑。正如通过网络相连的计算机一样，进程之间默认不共享内存：一个进程根本无法直接访问另一个进程的内存或对象（多数操作系统虽然提供跨进程共享内存机制，但需要额外显式配置）。相反，每个新进程在创建时就自带标准输入和标准输出流，天然适合**消息传递**。每当你在电脑上启动一个程序，系统就会创建一个新进程来承载它。

### 线程（Thread）

**线程（Thread）**是运行中程序内部的一条**控制流（locus of control）**。可以把它理解成程序当前正在执行的位置，加上一路走到该位置的函数调用栈（这样遇到 `return` 语句时线程才能沿栈退回）。

如果说进程是一台虚拟计算机，那么**线程就是这台虚拟计算机里的一颗虚拟处理器（virtual processor）**。创建新线程相当于在进程这台虚拟计算机内部再加一颗处理器：这颗新虚拟处理器运行同一份程序代码，并与同一进程内的其他线程共享同一片内存空间。因此可以说“一个进程包含一个或多个线程”。

线程天然具备**共享内存**能力，因为它们共享进程的全部内存；如果反而想要只属于单个线程私有的“线程本地（thread-local）”内存，则要付出额外工作。每当你启动一个 TypeScript/JavaScript 程序时，程序总是从一条主线程开始执行入口文件。

### 时间片轮转（Time slicing）

![两颗物理处理器 P1 和 P2 通过时间片轮转交替运行三个并发线程 T1、T2 与 T3 的示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6678324207db8.png)

当你的计算机只有一两颗物理处理器时，如何同时拥有大量并发线程？答案是当线程数多于物理处理器数时，系统通过**时间片轮转（time slicing）**来模拟并发——让处理器在多个线程之间快速切换。

如上图所示，机器只有两颗物理处理器 `P1` 和 `P2`，却要运行三个线程 `T1`、`T2` 和 `T3`。图中时间自上而下流逝：起初 `P1` 运行 `T1`，`P2` 运行 `T2`；随后 `P2` 切换去运行 `T3`，而 `T2` 只是暂停挂起，等待下一个时间片到来时再回到同一颗或另一颗处理器上继续运行。图最右侧展示了每个线程自身视角的生命周期：有时在处理器上积极运行，有时被挂起等待下一次调度机会。（注意：同一个线程在任意时刻最多只能在一颗处理器上运行——让同一个控制流同时在两颗处理器上跑毫无意义。）

当多个线程在同一时刻分别运行在不同物理处理器上时，称它们处于**并行（parallel）**状态，这就构成了软件中的**并行性（parallelism）**；如果多个线程只是轮流分时复用同一颗处理器，则它们是**并发（concurrent）**的，但并非并行的。然而，即便没有硬件并行，单核时间片轮转下的并发依然充满陷阱——在绝大多数系统中，时间片切换的时机是**不可预测且非确定性的**，意味着任何线程都可能在任意时刻被暂停或恢复。

## Python 中的线程（Threads in Python）

先看 Python 中的线程用法。Python 的线程 API 与 Java 等面向对象语言十分相似：创建一个 [Thread](https://docs.python.org/3/library/threading.html#thread-objects) 实例，把待执行的函数传给构造函数，再调用 `start()` 启动新线程：

```python
from threading import Thread

def hello():
    print("Hello from a thread!")

t = Thread(target=hello)  # 创建一个准备调用 hello() 的线程对象
t.start()                 # 真正启动新线程并在其中执行 hello()
```

::: example 阅读练习：Python 线程生命周期与数量统计

**练习 1：线程生命周期（Thread lifecycle）**

把上面两行用零参数 `lambda` 压缩为一行：

```python
Thread(target=lambda: print("Hello from a thread!")).start()
```

按事件实际发生的先后顺序排列下列步骤：

1. **定义函数对象**（`the function object is defined`）—— 先求值 `lambda` 表达式创建函数对象作为参数；
2. **创建 `Thread` 对象**（`a Thread object is created`）—— 调用 `Thread(...)` 构造函数返回线程实例；
3. **调用 `start()`**（`start() is called`）—— 在该线程实例上调用 `.start()`；
4. **函数对象被调用**（`the function object is called`）—— 新线程启动后调用目标函数；
5. **打印 `"Hello from a thread!"`**（`“Hello from a thread” is printed`）—— 执行函数体；
6. **函数对象返回**（`the function object returns`）—— 函数执行完毕，新线程结束。

**练习 2：程序启动时的处理器、进程与线程（Processes and threads 1）**

在命令行运行 `python my-program.py` 时，最初会创建多少个处理器、进程和线程？

- 创建的处理器数量：**0 个（no processors）**（处理器是物理硬件，软件无法创建处理器）。
- 创建的进程数量：**1 个（one process）**（操作系统为程序实例创建独立进程）。
- 创建的线程数量：**1 个（one thread）**（进程启动时默认包含一条主线程）。

**练习 3：有缺陷的线程创建代码（Processes and threads 2）**

观察下面这段包含 bug 的 Python 程序：

```python
from threading import Thread

clotho = Thread(target=lambda: print('spinning'))
clotho.start()

Thread(target=lambda: print("measuring")).start()

Thread(target=lambda: print("cutting"))
```

1. **共创建了多少个新的 `Thread` 对象？** **3 个**（调用了 3 次 `Thread(...)`）。
2. **实际运行了多少个新线程？** **2 个**（前两个调用了 `.start()`，第三个创建后忘了调用 `.start()`，因此不会启动新线程）。
3. **同一时刻最多可能有多少个线程同时运行？** **3 个**（1 条主线程加上成功启动的 2 条新线程）。
:::

## TypeScript 中的 Worker（Workers in TypeScript）

TypeScript 没有直接暴露给用户代码的传统线程，但提供了名为 [`Worker`](https://developer.mozilla.org/en-US/docs/Web/API/Worker) 的并发抽象。由于这套 API 最早出现在浏览器中，也常被称为 [Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)，而 [Node.js 同样支持](https://nodejs.org/api/worker_threads.html)这套抽象。

创建 `Worker` 时需要传入一个**已编译好的 JavaScript 文件路径**作为入口。例如，假设 `hello-world.ts` 已编译为 `hello-world.js`：

```ts
// hello-world.ts（编译为 hello-world.js）
console.log('Hello from a worker!');
```

随后我们可以启动一个 Worker 来运行它：

```ts
const worker: Worker = new Worker('./hello-world.js');
// ...
```

执行这行代码后，运行时会立即为该 `Worker` 创建新环境并开始执行 `hello-world.js` 打印问候语；与此同时，启动它的主代码也会继续并发往下执行。注意 `new Worker` 接收的是 `.js` 文件，因此用 TypeScript 编写的 Worker 代码必须先编译成 JavaScript 才能启动。

虽然 Mozilla 和 Node 文档都将 Worker 称为“线程（worker threads）”，但它的行为其实更像**独立进程**：

- **有限的共享内存**：与线程类似，Worker 可以通过 [`SharedArrayBuffer`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer) 共享底层的[二进制字节数组（Typed arrays）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Typed_arrays)；
- **隔离的全局环境**：与进程一样，每个新 `Worker` 都在全新的全局环境中运行代码；导入模块时会加载该模块的一份私有副本，不能与其他 Worker 共享普通变量或常规对象实例；
- **默认消息传递**：正因为共享内存能力受到严格限制，Worker 之间通常使用消息传递通信——在创建 Worker 的代码与 Worker 内部代码之间，运行时会自动建立一条双向消息通信通道。

总体而言，可以把 TypeScript/JavaScript 中的 `Worker` 理解为一种**轻量级进程（lightweight process）**。

::: example 阅读练习：Node.js 与 Worker 的并发行为

**练习 1：Worker 生命周期（Worker lifecycle）**

已知 `main.ts`（编译为 `main.js`）通过 `const worker: Worker = new Worker('./hello-world.js');` 启动 `hello-world.js`（执行 `console.log('Hello from a worker!')`）。按发生顺序排列下列事件：

1. `main.js starts running`（主脚本开始运行）
2. `a Worker object is created`（创建 `Worker` 实例）
3. `hello-world.js starts running`（Worker 启动并开始执行目标脚本）
4. `console.log(..) is called`（Worker 内调用 `console.log`）
5. `hello-world.js stops running`（Worker 执行完毕退出）

**练习 2：Node 进程与线程（Node processes and threads）**

用 `npm start` 运行一个 Node.js 程序时，最初会创建多少处理器、进程和线程？

- 处理器：**0 个（no processors）**
- 进程：**1 个（one process）**
- 线程：**1 个（one thread）**（单条 JavaScript 执行主线程）

**练习 3：三个并发 Worker 的输出与数量（Node workers 1）**

已知三个独立文件分别编译为 `.js`：`nona.ts` 打印 `'spinning'`，`decima.ts` 打印 `'measuring'`，`morta.ts` 打印 `'cutting'`。`main.ts` 依次启动它们：

```ts
// main.ts
new Worker('./nona.js');
new Worker('./decima.js');
new Worker('./morta.js');
```

1. **同一时刻最多可能有多少个 Worker 同时运行？** **3 个**（三个 Worker 均并发存在）。
2. **同一时刻“必然”至少有多少个 Worker 在运行（即能保证重叠运行的最小 Worker 数）？** **1 个**（虽然最多可以 3 个重叠，但调度完全可能让第一个 Worker 在第二个启动前就跑完了，因此唯一能 100% 确定的同时运行数只有 1 个）。
3. **以下哪些控制台输出顺序是可能的？**
   - `spinning, measuring, cutting` —— **可能**
   - `measuring, spinning, cutting` —— **可能**
   - `cutting, spinning, measuring` —— **可能**
   - `cutting, measuring, spinning` —— **可能**
   （四者全部可能！三个 Worker 并发启动，操作系统与运行时的调度顺序完全不确定，6 种排列均可能出现。）

**练习 4：Worker 未捕获异常导致进程终止（Node workers 2）**

当某个 Worker 抛出未捕获异常时，Node 的默认行为是打印栈轨迹并**终止整个程序**。若把 `decima.ts` 改为 `throw new Error('measurement failure');`，其余两个文件不变，以下哪些输出是可能的？

- `spinning, Error: measurement failure (with stack trace), cutting` —— **不可能**（在异常发生并终止整个进程后，尚未执行的 `morta.ts` 无法继续运行并打印 `cutting`）。
- `spinning, Error: measurement failure (with stack trace)` —— **可能**（`nona` 先打印，随后 `decima` 抛错并终止进程，`morta` 尚未来得及打印）。
- `cutting, spinning, Error: measurement failure (with stack trace)` —— **可能**（`morta` 和 `nona` 都抢在 `decima` 抛错前完成了打印）。
- `Error: measurement failure (with stack trace)` —— **可能**（`decima` 最先抛错并立即终止整个进程，`nona` 和 `morta` 均未能打印）。
:::

## 共享内存并发示例（Shared Memory Example）

下面通过一个共享内存示例说明并发编程为何容易产生极其隐蔽的缺陷。这里我们以**文件系统**作为共享内存。

![多个银行取款机 Worker 通过共享文件系统读写同一个账户文件 account.txt 的示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819110242902.png)

假设一家银行的多台自动取款机（ATM）共享同一个文件系统，将单一账户的美元余额以文本形式存储在 `account.txt` 文件中，所有取款机都通过读写该文件更新余额：

```ts
import fs from 'node:fs';

// 假设所有取款机共享存储在 account.txt 中的同一个银行账户
export function readBalance(): number {
    const fileData = fs.readFileSync('account.txt').toString();
    return parseInt(fileData);
}

export function writeBalance(balance: number): void {
    fs.writeFileSync('account.txt', balance.toString());
}
```

定义两个基本操作——存 1 美元（`deposit`）和取 1 美元（`withdraw`）：

```ts
function deposit(): void {
    let balance = readBalance();
    balance = balance + 1;
    writeBalance(balance);
}

function withdraw(): void {
    let balance = readBalance();
    balance = balance - 1;
    writeBalance(balance);
}
```

每名顾客在取款机上做一组“先存 1 美元再立即取 1 美元”的交易，从逻辑上讲，这组操作完成后账户余额应当保持不变：

```ts
// cash-machine.ts：每台 ATM 循环执行存 1 元再取 1 元的操作
for (let txn = 0; txn < TRANSACTIONS_PER_MACHINE; ++txn) {
    deposit();  // 存入 1 美元
    withdraw(); // 立即取出 1 美元
}
```

如果清晨开张时账户里有 `$200`，那么无论同时开了多少台取款机、处理了多少笔这样的交易，一天结束时账户余额按理应该仍然是 `$200`：

```ts
// 初始余额设为 200
writeBalance(200);

for (let machine = 0; machine < NUMBER_OF_CASH_MACHINES; ++machine) {
    new Worker('./cash-machine.js'); // 启动多台取款机并发执行上述交易
}
```

然而一旦真正运行这段代码，你很快就会发现一天结束后的余额**经常不是 `$200`**！这背后的原因并不是文件读写 API 本身坏掉了，也不是单台取款机的加减逻辑写错了，而是多个并发 Worker 毫无协调地共享并修改了同一份外部存储状态：只要两台机器几乎同时读出旧余额、各自在自己的局部变量里算完新值并先后写回，其中一台机器的更新就会被另一台机器直接覆盖丢失。下面我们就把单次操作拆解到读写原语级别，分析究竟发生了怎样的交错执行，才让原本守恒的账户不变式在并发调度下悄然失守。

## 交错执行（Interleaving）

假设两台取款机 Worker A 和 B 同时执行 `deposit()`。每笔 `deposit()` 实际上会拆成三个更底层的步骤：

1. `readBalance()` 返回 `200`
2. 局部变量加 `1`（得到 `201`）
3. `writeBalance(201)` 写回文件

当 A 和 B 并发运行时，两者的底层操作可能发生**交错执行（interleave）**——即 A 的操作与 B 的操作在时间线上任意穿插（若 A 和 B 跑在不同物理核心上，某些指令甚至会真正重叠并行，但先分析交错顺序就足以看清问题）。

一种**正常的交错顺序**如下：

| A | B |
|---|---|
| `A readBalance()` 返回 `200` | |
| `A add 1` | |
| `A writeBalance(201)` | |
| | `B readBalance()` 返回 `201` |
| | `B add 1` |
| | `B writeBalance(202)` |

这种交错最终得到 `202`，A 和 B 各自存入的 1 美元都生效了。但如果交错顺序变成了下面这样：

| A | B |
|---|---|
| `A readBalance()` 返回 `200` | |
| | `B readBalance()` 返回 `200` |
| `A add 1` | |
| | `B add 1` |
| `A writeBalance(201)` | |
| | `B writeBalance(201)` |

最终余额变成了 `201`——**A 存入的那 1 美元凭空丢失了！** 原因在于 A 和 B 在彼此写回之前同时读到了旧值 `200`，各自在私有局部变量里算出 `201`，再竞相写回文件，后者直接覆盖了前者的更新。

## 竞态条件（Race Condition）

上面的“丢钱”事故就是典型的**竞态条件（race condition）**：程序的正确性（是否满足规格的后置条件并保持不变式）取决于并发计算 A 和 B 之间事件发生的**相对时序（relative timing）**。此时我们称“**A 与 B 处于竞争中（A is in a race with B）**”。

某些事件交错顺序会给出正确结果（与单线程顺序执行一致），但另一些交错顺序却会悄悄破坏规格或不变式。

::: example 阅读练习：分析共享内存竞态的所有可能终值

观察下面启动两个 Worker 的程序：

```ts
writeBalance(1);

new Worker('./A.js');
new Worker('./B.js');
```

其中 `A.js` 和 `B.js` 的核心逻辑分别是：

```ts
// A.js
writeBalance(readBalance() * 2);
writeBalance(readBalance() * 3);
```

```ts
// B.js
writeBalance(readBalance() * 5);
```

**练习 1：顺序执行（Race conditions 1）**

如果 Worker A 和 Worker B 严格顺序执行（先完整跑完一个，再跑另一个），最终账户余额是多少？

- **答案：`30`**。无论是先 A 后 B（$1 \to 2 \to 6 \to 30$）还是先 B 后 A（$1 \to 5 \to 10 \to 30$），最终结果都是 `30`。

**练习 2：并发交错执行（Race conditions 2）**

现在允许 A 和 B 并发运行，其底层 `readBalance` 与 `writeBalance` 指令任意交错（同一 Worker 内部仍保持顺序，即 A 的第一句必须早于第二句）。在 `1`、`2`、`5`、`6`、`10`、`30`、`150` 中，哪些是**可能**的最终余额？

设 $A_1$ 为 A 的第一条语句（读后乘 2 再写），$A_2$ 为 A 的第二条语句（读后乘 3 再写），$B$ 为 B 的语句（读后乘 5 再写）。因为 $A_1$ 严格先于 $A_2$，**最后一次写文件操作只可能来自 $A_2$ 或 $B$**。逐项验证：

- **`1`**：**不可能**。所有写入值都至少把某个已读正数乘以 2、3 或 5，没有任何写操作会写回 `1`。
- **`2`**：**不可能**。只有 $A_1$ 可能写出 `2`，但 $A_1$ 之后必然还有 $A_2$（且此时文件至少已有 `2`，所以 $A_2$ 至少写出 `6`）和 $B$（至少写出 `5`），因此 `2` 绝不可能是**最终**残留在文件里的值。
- **`5`**：**可能**。$B$ 先读到 `1`，之后 $A$ 跑完写出 `2` 和 `6`，最后 $B$ 写入 $1 \times 5 = 5$ 覆盖掉 `6`。
- **`6`**：**可能**。$A_1$ 读到 `1` 算出 `2` 并挂起；$B$ 跑完 $1 \to 5$；接着 $A_1$ 写入 `2` 覆盖 `5`，随后 $A_2$ 读到 `2` 写入 `6`。
- **`10`**：**可能**。$A_1$ 跑完 $1 \to 2$；$B$ 读到 `2` 并挂起；$A_2$ 跑完 $2 \to 6$；最后 $B$ 写入 $2 \times 5 = 10$。
- **`30`**：**可能**。无破坏性交错即可得到 $1 \to 2 \to 6 \to 30$。
- **`150`**：**不可能**。乘数只有 2、3、5 各一次，乘积上限为 $2 \times 3 \times 5 = 30$。

（注：穷举所有合法拓扑交错，全部可能终值集合为 $\{5, 6, 10, 15, 30\}$，其中 `15` 可由交错 $A_1$ 读 1、$B$ 读 1 写 5、$A_1$ 写 2 覆盖 5……不对，应为：$A_1$ 读 1、$B$ 读 1、$A_1$ 写 2、$B$ 写 5、$A_2$ 读 5 写 15。）
:::

## 消息传递并发示例（Message Passing Example）

现在改用**消息传递模型**重新设计这个银行系统：

![消息传递银行模型：取款机向账户模块发送消息，账户模块将传入请求放入队列依次逐条处理](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819225650744.png)

此时不仅每台取款机是一个模块，每个银行账户也成为独立模块，模块之间完全通过互发消息通信。账户模块收到的请求会进入传入队列，一次只处理一条消息（如上图 Account 1 队列中有 3 个待处理请求）；发送方发出请求后不必原地卡死，在等待回复期间仍可继续处理自己队列里的其他消息，而账户的回复最终会作为另一条异步消息传回。

**不幸的是，消息传递并不能自动消除竞态条件！**

![两台取款机 A 和 B 先发送查询余额消息、再各自发送取款消息导致的跨消息竞态透支示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819230609882.png)

假设账户对外支持 `get-balance` 和 `withdraw` 两种消息操作。两名用户分别站在取款机 A 和 B 前，同时尝试从同一个账户取走 1 美元。为了防止透支触发银行高额罚金，两台机器都执行如下伪代码逻辑：

```text
send get-balance message, and store the reply in local variable bal
if bal >= 1 then send withdraw-1-dollar message
```

问题依然出在**交错**上——只不过这次交错的不再是读写文件的底层指令，而是**发送到账户模块的请求消息的到达顺序**。如果账户初始只有 1 美元，当两台机器的 `get-balance` 消息恰好都在任何 `withdraw` 消息之前到达账户时，A 和 B 都会收到 `bal = 1`，于是双方都被“骗”着发出了取款消息，最终导致账户透支！

::: example 阅读练习：消息交错与接口原子性（Racing with messages）

假设账户初始余额仅为 `$1`，取款机 A 和 B 按上述伪代码同时尝试取走 1 美元。针对账户模块实际收到的以下三种消息到达顺序，分别判断该交错**是否可能发生（possible / impossible）**，以及账户是否安全（**safe** / **overdrawn**）：

1. **顺序 1**：`get-balance(A) → get-balance(B) → withdraw(A) → withdraw(B)`
   - **可能发生（possible）**，账户**透支（overdrawn）**。A 和 B 都在扣款前查到了余额 `$1`，因此两者都会发送 `withdraw` 消息，银行先后扣两次 1 美元，余额变成 `-$1`。
2. **顺序 2**：`get-balance(B) → get-balance(A) → withdraw(A) → withdraw(B)`
   - **可能发生（possible）**，账户**透支（overdrawn）**。同理，只是查询顺序变为先 B 后 A，双方仍都以为余额充足并各自发出取款消息，最终余额同样变成 `-$1`。
3. **顺序 3**：`get-balance(A) → withdraw(A) → get-balance(B) → withdraw(B)`
   - **不可能发生（impossible）**，账户保持**安全（safe）**。原因在于 A 取款后余额已变为 `$0`，随后 B 发送 `get-balance` 时只会收到 `bal = 0`；由于 `bal >= 1` 不成立，B 根本不会发出 `withdraw(B)` 消息，因此这组四步消息序列在协议下不可能出现，账户也不会透支。
:::

这里给我们的重要教训是：**在消息传递模型中，必须审慎设计暴露给客户端的操作粒度**。与其拆成“先查余额、再取款”两条分立消息，不如直接提供 **`withdraw-if-sufficient-funds`（余额充足时才扣款）** 这样的单一原子消息，把“检查与扣款”合并在账户队列单次消息处理内部完成。

## 并发为什么极难测试与调试（Concurrency Is Hard to Test and Debug）

如果上面已经让你觉得并发很棘手，那么最糟糕的事实还在后面：**竞态条件不仅很难通过测试发现，即便测试抓到了故障，也极难将其定位到代码原因**。

并发缺陷的**可复现性（reproducibility）**极差——很难让同一个故障以完全相同的方式重现两次。指令或消息的交错顺序取决于事件相对时序，而时序高度受外部环境左右：机器上同时运行的其他程序、网络拥塞、操作系统调度决策、处理器主频微调等，全都是程序员几乎无法控制的因素。每次运行存在竞态条件的程序，都可能跑出截然不同的结果。

这类非确定性、难以稳定复现的缺陷被称为 **[海森堡 bug（heisenbug）](https://en.wikipedia.org/wiki/Heisenbug)**（典出量子力学测不准原理）；与之相对的是只要按固定条件观察就会老实重复出现的 **玻尔 bug（bohrbug）**——顺序程序中的绝大多数缺陷都是玻尔 bug。

海森堡 bug 甚至会在你试图用 `console.log` 或调试器观察它时**凭空消失**！原因是打印输出和断点调试比正常内存计算慢得多（往往慢 100 到 1000 倍），这会剧烈改变并发操作的时序与交错顺序。因此程序员很容易产生“我只是加了行打印它就好了”的错觉——其实缺陷只是被暂时掩盖了，并未真正修复，代码其他地方的一点点时序波动随时会把它重新唤醒。

在多核共享内存线程中这种效应尤为明显，因为线程访问内存变量极快；而在前面使用 `Worker` 读写磁盘文件的 TypeScript 示例中，由于文件 I/O 本身跟打印差不多慢，单纯加 `console.log` 没那么容易掩盖，但如果你在调试器里把其中一台取款机停在断点上单步调试，另一台取款机就会趁机不受干扰地跑完全程，问题同样会看似“消失”。

并发编程极难一次写对。本讲的目的之一正是让你对并发缺陷建立敬畏；在接下来的两讲（[Lec 15](./lec15.md) 与 [Lec 16](./lec16.md)）中，我们将学习如何用有原则的抽象与互斥设计，系统化地构建更安全的并发程序。

::: example 阅读练习：识别测试中的海森堡 Bug（Testing concurrency）

你在运行别人编写的测试套件时发现部分用例持续失败。为了排查原因，你在这些失败用例共同调用的那个函数里加了几条 `console.log` 打印局部变量，结果**所有测试突然全部通过了**！以下哪些解释最可能是真正原因？

- “该函数调用了 `Math.random()` 随机数生成器，只是碰巧随机通过了。” —— **不太可能**（加入打印不会让原本多次失败的随机测试突然稳定通过）。
- **“该函数包含并发执行的代码。”** —— **极可能**（并发执行让时序敏感成为可能）。
- **“该函数存在竞态条件。”** —— **极可能**（慢速的打印语句改变了并发时序与交错顺序，暂时掩盖了竞态条件，即典型的海森堡 bug）。
- “测试用例没有满足该函数的前置条件。” —— **不可能**（违背前置条件属于确定性故障，不会因为加了几句打印就变成通过）。
:::

## 并发如何影响软件质量

本讲围绕并发执行的基本机制与风险展开：

- **并发模型**：共享内存模型（读写共享对象）与消息传递模型（经通道排队处理消息）；
- **执行载体**：进程（虚拟计算机，内存隔离）、线程（虚拟处理器，共享进程内存）与 TypeScript `Worker`（拥有隔离全局环境、以消息通信为主的轻量级进程）；
- **时间片轮转**：处理器在多线程间非确定性地切换执行；
- **竞态条件**：程序后置条件或不变式的满足与否取决于并发事件的相对时序。

对照良好软件的三个核心质量目标，并发带来的主要是严峻挑战，后续课程将专门解决这些问题：

- **避免出错（Safe from bugs）**：并发缺陷是最难发现也最难修复的 bug 之一，必须依靠严谨的架构与协议设计来预防；
- **易于理解（Easy to understand）**：让程序员去穷举推理并发代码的所有可能交错顺序极其困难，最好的代码设计应当让人不必去肉眼推导交错；
- **易于修改（Ready for change）**：并发架构选型（例如哪些数据放进共享内存、消息传递协议提供哪些原子消息）不仅决定现在是否安全，也深刻影响未来能否平滑演进。

::: insight
竞态条件不是某一行代码单独“写错”，而是系统允许了会破坏不变式的交错顺序。因此修复目标应是约束所有合法执行，而不是让某次测试恰好通过；互斥、消息协议和不可变数据都是减少危险交错的方法。
:::
