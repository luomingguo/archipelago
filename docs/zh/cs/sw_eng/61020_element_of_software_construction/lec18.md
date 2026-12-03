---
title: 消息传递与网络编程
type: lecture
lecture: 18
tags: [消息传递, 并发, 客户端-服务器, HTTP, 竞态条件]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/18-message-passing-networking/'
---

# Lec 18 消息传递与网络编程（Message-Passing and Networking）

## TL;DR

- 消息传递模型通过通信通道在并发模块间收发不可变消息（将可变状态严格封装在各自模块内部），从而规避共享可变内存带来的隐式交互与同步缺陷。
- Node.js `worker_threads` 为每个 Worker 提供双向消息端口（`postMessage` 与 `'message'` 事件监听），常配合判别联合类型传递多种请求，并用“毒丸”消息实现优雅停机而非粗暴 `terminate()`。
- 消息传递仍无法杜绝跨多条消息的竞态条件（如非原子的“先查后取”会在多客户端交错时产生过时读取），需要精心设计原子协议。
- 网络通信采用客户端/服务器模式，依赖 IP 地址、主机名（DNS）与端口号定位进程，并通过 HTTP（`GET`/`POST`、路径/查询/请求体参数、状态码与 JSON/文本响应体）定义 Web API 契约；Express 路由处理器若使用 `async`/`await` 仅挂起当前请求，不会阻塞整个服务器事件循环。

## 学习目标与核心定位

| 避免 Bug（Safe from bugs） | 易于理解（Easy to understand） | 易于变更（Ready for change） |
|---|---|---|
| 今天正确，在未知的未来也正确 | 与未来的程序员（包括未来的自己）清晰沟通 | 无需重写即可适应变化 |

学完本讲并研读配套代码后，你应当能够使用**消息传递（message passing）**而非共享内存来实现 TypeScript Worker 之间的通信，并理解**客户端/服务器通信（client/server communication）**如何通过网络进行消息传递。

网络通信本质上是并发的，因此构建客户端和服务器要求我们能够推理它们的并发行为，并以线程安全（concurrency-safe）的方式实现它们。同时，我们必须设计客户端与服务器之间使用的**通信协议（protocol）**，就像设计抽象数据类型（ADT）时定义客户端交互操作一样。

## 并发的两种模型（Two models for concurrency）

在并发导论中，我们见过了[并发编程的两种模型](./lec14.md)：**共享内存（shared memory）**与**消息传递（message passing）**。

![共享内存并发模型：并发模块 A 与 B 通过读写共享可变对象交互](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6677fe93ec951.png)

- **共享内存模型**：并发模块通过**读写共享的可变对象**进行交互。在单个进程内创建多个线程是共享内存并发的主要例子。由于 TypeScript 本身没有直接创建共享内存线程的 API，课程的许多示例代码使用文件系统作为共享可变状态。

![消息传递并发模型：并发模块 A 与 B 通过通信通道收发不可变消息交互](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/667800709f147.png)

- **消息传递模型**：并发模块通过通信通道（communication channel）彼此发送**不可变消息**进行交互。这条通信通道既可以位于同一进程内，也可以跨越网络连接到不同计算机（如网页浏览、即时通信等）。

::: insight 为什么消息传递在安全性上优于共享内存？
消息传递模型相比共享内存具备多项优势，归根结底在于**更高的防 Bug 安全性（safe from bugs）**：
1. **显式交互替代隐式交互**：在消息传递中，并发模块通过通道显式地发送和接收消息，而不是通过修改共享数据隐式耦合。共享内存的隐式交互极易造成意外干扰——程序某部分在不知自己处于并发环境的情况下访问和修改了共享数据，从而破坏并发安全策略。
2. **只跨边界共享不可变消息**：消息传递只在模块之间传递不可变消息，而共享内存**必须**共享可变对象——而可变别名即便在单线程非并发程序中也是常见的 bug 根源。
:::

本讲将在两种场景下探讨消息传递的实现方式：

1. 运行在同一进程中的 **TypeScript Worker 之间**的消息传递：使用通道抽象配合**回调函数**来收发消息；
2. 运行在不同机器上的**网络进程之间**的消息传递：使用客户端与服务器通过 **HTTP** 协议通信。

## Worker 之间的消息传递（Message passing between workers）

我们先看 TypeScript Worker 之间的消息传递，重点关注 Node.js [`worker_threads`](https://nodejs.org/api/worker_threads.html) 包中的 `Worker` 接口（浏览器中的 [Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) 在细节上略有不同，但核心消息传递操作完全相同）。

当创建一个 Worker 时，它自带一条**双向通信通道（two-way communication channel）**，通道的两端称为**消息端口（message ports）**。创建 Worker 的一方可以通过 `Worker` 对象的 `postMessage` 方法向 Worker 发送消息：

```ts
import { Worker } from 'worker_threads';

const worker = new Worker('./hello.js');
worker.postMessage('hello!'); // 向 worker 发送一条消息
```

而在 Worker 内部，可以通过 `worker_threads` 模块提供的全局对象 `parentPort` 访问通道的另一端，向父线程发回消息：

```ts
// hello.ts
import { parentPort } from 'worker_threads';

parentPort.postMessage('bonjour!'); // 向父线程发回一条消息
```

上面的示例只发送了简单的字符串消息，且双方都还没有真正**接收**消息。下面依次解决消息类型与消息接收的问题。

### 消息类型（Message types）

消息端口通常可以传输多种类型的数据，包括数组、`Map`、`Set` 以及记录类型（record types）。但有一条重要限制：**不能传输自定义类的实例**，因为类的方法代码不会被复制到通道另一端。

一种常见模式是用记录类型表示消息。例如，下面这条消息类型（来自本讲主示例）表示向冰箱存入或取出饮料后的结果：

```ts
type FridgeResult = {
    drinksTakenOrAdded: number,
    drinksLeftInFridge: number
};
```

当通道上需要传输多种不同种类的消息时，可以使用[判别联合类型（discriminated union）](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#discriminated-unions)将它们统一起来——即由多个对象类型组成的联合类型，且它们共享一个字面量类型的鉴别字段：

```ts
type DepositRequest  = { name: 'deposit', amount: number };
type WithdrawRequest = { name: 'withdrawal', amount: number };
type BalanceRequest  = { name: 'balance' };
type BankRequest = DepositRequest | WithdrawRequest | BalanceRequest;
```

这里的 `name` 字段是一个字符串字面量类型，用来区分向银行发起的三种不同请求；每种对象类型的其余字段则各自携带该请求所需的数据。

### 接收消息（Receiving messages）

要接收从消息端口传入的消息，我们需要注册一个[事件监听器](./lec17.md)——一个每当消息到达时便会被调用的回调函数。例如，Worker 可以这样监听来自父线程的消息：

```ts
import { parentPort } from 'worker_threads';

parentPort.on('message', (greeting: string) => {
    console.log('received a message', greeting);
});
```

当父线程调用 `worker.postMessage('hello!')` 时，Worker 就会收到这条消息，并触发上述匿名函数，其中参数 `greeting` 的值为 `"hello!"`。

### TypeScript 消息传递完整示例：`DrinksFridge`

下面是用消息传递实现的一台“饮料冰箱”模块（[`drinksfridge.ts`](https://web.mit.edu/6.102/www/sp26/classes/18-message-passing-networking/code.html#DrinksFridge)）：

```ts
/**
 * 表示装有饮料的冰箱的可变类型。
 */
class DrinksFridge {

    private drinksInFridge: number = 0;

    // 抽象函数（Abstraction function）：
    //   AF(drinksInFridge, port) = 一个装有 `drinksInFridge` 瓶饮料的冰箱，
    //                              从 `port` 接收请求并向 `port` 发送回复
    // 表示不变式（Rep invariant）：
    //   drinksInFridge >= 0

    /**
     * 构造一个 DrinksFridge 实例，监听请求并生成回复。
     *
     * @param port 用于接收请求和发送回复的消息端口
     */
    public constructor(
        private readonly port: MessagePort
    ) {
        this.checkRep();
    }

    ...
}
```

冰箱提供 `start` 方法开始监听传入消息，并将请求转发给内部处理函数：

```ts
/** 开始处理饮料请求。 */
public start(): void {
    this.port.on('message', (n: number) => {
        const reply: FridgeResult = this.handleDrinkRequest(n);
        this.port.postMessage(reply);
    });
}
```

传入消息是一个整数：正数表示请求从冰箱取走饮料，负数表示向冰箱补充饮料：

```ts
/** @param n 请求取出的饮料数（> 0 时），或放入冰箱的饮料数（< 0 时） */
private handleDrinkRequest(n: number): FridgeResult {
    const change = Math.min(n, this.drinksInFridge);
    this.drinksInFridge -= change;
    this.checkRep();
    return { drinksTakenOrAdded: change, drinksLeftInFridge: this.drinksInFridge };
}
```

传出的回复消息是简单记录类型 `FridgeResult` 的实例：

```ts
/** DrinksFridge 回复消息的记录类型。 */
type FridgeResult = {
    drinksTakenOrAdded: number, // 从冰箱取出的数量（> 0）或放入的数量（< 0）
    drinksLeftInFridge: number
};
```

主线程加载并驱动冰箱运行的完整示例代码见 [`loadfridge.ts`](https://web.mit.edu/6.102/www/sp26/classes/18-message-passing-networking/code.html#loadfridgets)。在该示例中，主线程创建 `new Worker('./dist/loadfridge.js')`，先后向其发送 `-42`（装入 42 瓶饮料）和 `2`（取出 2 瓶饮料），并通过 `worker.on('message', ...)` 打印每次回复；Worker 侧则在确认 `parentPort` 非空后运行 `new DrinksFridge(parentPort).start()`。

值得留意 `handleDrinkRequest(n)` 的统一处理技巧：当传入负数 `n = -42` 时，`Math.min(-42, 0)` 得到 `-42`，执行 `this.drinksInFridge -= (-42)` 恰好使库存增加 42 瓶，随后 `checkRep()` 验证库存仍非负，从而在不写额外 `if/else` 分支的前提下同时支持取饮料与补货两种操作。

## 停止机制（Stopping）

如果我们想关闭 `DrinksFridge`，让它不再等待新输入，该怎么做？一种常用策略是发送**毒丸（poison pill）**：一种特殊消息，用来通知消费者结束工作。

由于冰箱最初只接收整数消息，若要关闭它，我们只能挑选某个带特殊含义的“魔法整数”（比如假设没人会要 `0` 瓶饮料？这是个坏主意，应当[避免魔法数字](./lec3.md)）或者使用 `null`（同样是坏主意，应当[避免使用 `null`](./lec4.md)）。更好的做法是把输入消息改为判别联合类型：

```ts
type FridgeRequest = DrinkRequest | StopRequest;
type DrinkRequest = { name: 'drink', drinksRequested: number };
type StopRequest  = { name: 'stop' };
```

当需要停止冰箱时，只需发送一个 `StopRequest`，即 `fridge.postMessage({ name: 'stop' })`。而当 `DrinksFridge` 收到停止消息时，它需要停止继续监听传入消息——这就要求我们把监听器回调函数保存下来，以便后续移除。

::: example 阅读练习：使用 `FridgeRequest` 实现停机（Using FridgeRequest）

补全下列 `DrinksFridge` 中的三处空白 `▶▶A◀◀`、`▶▶B◀◀`、`▶▶C◀◀`：

```ts
class DrinksFridge {

    ...

    // 回调函数现在保存为私有字段
    private readonly messageCallback = (req: FridgeRequest) => {
        // 检查是否应当停止
        if (req.name === 'stop') {
            // TypeScript 在此处推断 req 必为 StopRequest
            this.stop();
            ▶▶A◀◀;
        }
        // 只要空白 A 填写正确，
        // TypeScript 在此处就会把 req 收窄为 DrinkRequest
        // 计算结果并回复
        const n = ▶▶B◀◀;
        const reply: FridgeResult = this.handleDrinkRequest(n);
        this.port.postMessage(reply);
    };

    /** 开始处理饮料请求。 */
    public start(): void {
        this.port.on('message', this.messageCallback);
    }

    private stop(): void {
        this.port.removeListener('message', ▶▶C◀◀);
        // 注意：一旦该线程没有剩余可执行代码，也没有任何挂载的监听器，线程就会自然终止
    }

    ...
}
```

- **答案与解析**：
  - **`▶▶A◀◀`**：`return`（遇到 `'stop'` 后必须直接从回调返回，一方面阻止继续执行下面的 `handleDrinkRequest`，另一方面让 TypeScript 控制流分析把后续的 `req` 自动收窄为 `DrinkRequest`）。
  - **`▶▶B◀◀`**：`req.drinksRequested`（从收窄后的 `DrinkRequest` 中取出请求的饮料数量）。
  - **`▶▶C◀◀`**：`this.messageCallback`（`removeListener` 必须传入当初注册 `'message'` 时所用的同一个函数引用）。

:::

如果你惊讶于箭头函数字段 `messageCallback` 内部竟然能正确引用 `this`，好眼力！[箭头函数](./lec10.md)本身不绑定自己的 `this`，而是向外层词法作用域查找；在 TypeScript 类的成员属性初始化中，字段值表达式是在构造函数执行期间求值的，因此那里的 `this` 正好指向当前 `DrinksFridge` 实例。

顺带一提，虽然也可以通过调用 `Worker` 的 [`terminate()`](https://nodejs.org/api/worker_threads.html#worker_threads_worker_terminate) 方法来终止 Worker，但该方法会强行中断 Worker 执行，把正在处理中的未完成工作直接丢弃，甚至可能让文件系统、数据库或通信通道处于残缺状态。因此，通过消息通道发送毒丸来**优雅停机（clean shutdown）**才是正道。

## 竞态条件（Race conditions）

在[并发导论](./lec14.md)的银行账户示例中我们已经看到，消息传递并不会消除**竞态条件（race condition）**的可能性——并发的消息传递进程仍然可能以糟糕的方式交错执行。

尤其当客户端必须向模块发送**多条消息**才能完成一次逻辑操作时，更容易发生竞态：因为这些消息（以及客户端对回复的处理）可能会与另一位客户端发出的消息交错。`DrinksFridge` 的消息协议经过精心设计以妥善处理一部分交错，但在某些场景下依然会出现竞态条件。下面两道练习将剖析这一问题。

::: example 阅读练习：消息传递下的不变式与“先查后取”竞态

#### 练习 1：会破坏表示不变式吗？（Breaking the rep invariant?）

假设 `DrinksFridge` 目前只剩 2 瓶饮料，两位非常口渴的用户同时各发送一条请求，每人请求 3 瓶饮料。在两条消息都被冰箱处理完毕后，下列哪种结果是可能的？

- **答案**：**一人拿到 2 瓶饮料，另一人拿到 0 瓶饮料，冰箱现在剩余 0 瓶饮料**。
- **解析**：Node.js Worker 的事件循环每次只从消息队列取出一条消息，完整执行 `handleDrinkRequest(n)` 直到返回后才处理下一条。由于 `handleDrinkRequest` 内部使用 `const change = Math.min(n, this.drinksInFridge)` 做了截断（且 `n=3` 不违反前置条件），先到达的请求取走 2 瓶（剩余 0），后到达的请求取走 `min(3, 0) = 0` 瓶，冰箱不会出现负数，表示不变式 `drinksInFridge >= 0` 始终成立。

#### 练习 2：抢饮料竞态（Racing for a drink）

假设 `DrinksFridge` 仍只剩 2 瓶饮料，现在有三位用户各自都想喝 1 瓶，但他们非常礼貌——**谁也不想拿走最后一瓶让冰箱变空**。于是三人都执行下面这套“先看后拿（LOOK before you TAKE）”算法：

1. **LOOK**：发送请求 `0` 瓶，只为查看冰箱里还剩多少瓶（不取走任何饮料）；
2. 如果回复显示冰箱剩余数量 `> 1`：
   - **TAKE**：发送请求 `1` 瓶；
3. 否则不取饮料直接离开。

在三人都执行完这套算法且所有消息都处理完毕后，哪些结果是可能的？

- **可能 1**：**两个人各拿到 1 瓶，第三个人拿到 0 瓶，冰箱现在剩余 0 瓶**。
  - **交错过程**：假设三个人在任何人的 TAKE 到达之前，都先完成了各自的 LOOK！由于冰箱此时还有 2 瓶，三个人收到的回复都是 `drinksLeftInFridge: 2`（均满足 `> 1`），于是三个人全都发送了 TAKE(`1`)！前两条 TAKE 各拿到 1 瓶把冰箱拿空，第三条 TAKE 只拿到 0 瓶——所有人的“不拿光冰箱”愿望都落空了！
- **可能 2**：**一个人拿到 1 瓶，另外两个人拿到 0 瓶，冰箱现在剩余 1 瓶**。
  - **交错过程**：第一个人先完成 LOOK（看到 2 瓶）并紧接着完成 TAKE（拿走 1 瓶，剩 1 瓶）；随后另外两人才开始 LOOK，看到的都是 `drinksLeftInFridge: 1`（不满足 `> 1`），于是乖乖离开。
- **不可能的结果**：不可能三人都拿到 1 瓶（一共只有 2 瓶），不可能剩 -1 瓶（`Math.min` 保证不变式），也不可能无人拿走饮料（第一个 LOOK 必定看到 2 瓶并触发至少一次 TAKE）。

:::

## 客户端/服务器设计模式（Client/server design pattern）

现在我们把注意力转向另一类重要的消息传递：用于网络通信的**客户端/服务器设计模式（client/server design pattern）**。

在这个模式中有两类进程：**客户端（clients）**和**服务器（servers）**。客户端通过连接到服务器来发起通信；客户端向服务器发送请求，服务器发回回复；最后客户端断开连接。一台服务器可以同时并发处理来自许多客户端的连接，而一个客户端也可以同时连接多台服务器。

大量互联网应用都采用这种模式：网页浏览器是 Web 服务器的客户端，Outlook 等邮件客户端是邮件服务器的客户端，等等。在互联网上，客户端与服务器进程通常运行在不同的机器上，仅通过网络连接；但这并非必须——服务器完全可以是与客户端运行在**同一台机器**上的另一个进程。

## 网络基础（Networking basics）

下面梳理几个与网络通信密切相关的基础概念。

### IP 地址（IP addresses）

网络接口由 [IP 地址](http://en.wikipedia.org/wiki/IP_address)唯一标识。IPv4 地址是一个 32 位整数，通常写成四个 8 位字节（点分十进制）。例如：

- `18.9.22.69`：一台 MIT Web 服务器的 IP 地址；
- `173.194.193.99`：一台 Google Web 服务器的 IP 地址；
- `104.47.42.36`：一台 Microsoft Outlook 邮件处理器的 IP 地址；
- `127.0.0.1`：**回环（[loopback](http://en.wikipedia.org/wiki/Loopback) / [localhost](http://en.wikipedia.org/wiki/Localhost)）**地址，永远指向本机。（严格来说，第一个八位组为 `127` 的所有地址都是回环地址，但 `127.0.0.1` 是标准写法。）

一般而言，当你带着笔记本电脑在不同网络间移动时，每次连入新网络都可能被分配一个新的 IP 地址。

### 主机名（Hostnames）

[主机名（Hostnames）](http://en.wikipedia.org/wiki/Hostname)是可以被翻译为 IP 地址的易读名称。同一个主机名在不同时间可能映射到不同的 IP 地址，而多个主机名也可以映射到同一个 IP 地址：

- `web.mit.edu` 是 MIT Web 服务器的名称。你可以在命令行使用 `dig`、`host` 或 `nslookup` 手动查询其 IP 地址：
  ```sh
  $ dig +short web.mit.edu
  18.9.22.69
  ```
- `google.com` 是 Google 的名称（同一命令可能返回多个或动态变化的 IP）。
- `mit-edu.mail.protection.outlook.com` 是 MIT 收件系统（由 Microsoft 托管的垃圾邮件过滤服务）的名称。
- `localhost` 是 `127.0.0.1` 的主机名。当你想与自己本机上运行的服务器通信时，就使用 `localhost`。

将主机名翻译为 IP 地址的工作由[域名系统（DNS）](http://en.wikipedia.org/wiki/Domain_Name_System)完成（它本身非常精妙，不过并非本讲讨论重点）。

### 端口号（Port numbers）

同一台机器上可能同时运行着多个等待客户端连接的服务器程序，因此我们需要一种方式把到达同一个网络接口的流量精准分发给不同的进程。

网络接口拥有多个由 16 位无符号整数标识的**[端口（ports）](http://en.wikipedia.org/wiki/Port_(computer_networking))**。端口 `0` 为保留端口，因此有效端口号范围是 `1` 到 `65535`（即 $2^{16} - 1$）。

当某个服务器进程绑定到特定端口时，我们就说它正在该端口上**监听（listening）**。同一时刻一个端口只能有一个监听者；如果另一个服务器进程尝试监听同一端口，就会失败。

客户端必须知道服务器正在监听哪个端口号。有一批[知名端口（well-known ports）](http://en.wikipedia.org/wiki/List_of_TCP_and_UDP_port_numbers#Well-known_ports)保留给系统级服务使用，为标准服务提供默认端口：

- **端口 22**：标准 SSH 端口（使用 SSH 连接 `athena.dialup.mit.edu` 时默认使用端口 22）；
- **端口 25**：标准电子邮件发送（SMTP）端口；
- **端口 80**：标准 Web（HTTP）服务器端口（在浏览器访问 `http://web.mit.edu` 时即连接 `18.9.22.69` 的 80 端口）；
- **端口 443**：标准**加密** Web（HTTPS）服务器端口（访问 `https://web.mit.edu` 时改为连接 443 端口）。

当服务器使用的不是默认标准端口时，必须在地址中显式写明端口号。例如，URL `http://128.2.39.10:9000` 表示连接 IP 为 `128.2.39.10` 的机器上的 `9000` 端口。

::: example 阅读练习：拼写本地开发服务器 URL（Client server socket packet pocket）

你正在自己的笔记本电脑上开发一个新的 Web 服务器程序，并让它监听在 `8080` 端口。在浏览器中访问你的服务器应当输入什么 URL（格式 `__A__://__B__:__C__`，候选词：`80`、`8080`、`http`、`localhost`、`loopback`、`web-server`）？

- **答案**：**`http://localhost:8080`**（即 `__A__ = http`，`__B__ = localhost`，`__C__ = 8080`）
- **解析**：协议为 `http`；指向本机应使用标准主机名 `localhost`（而非概念词 `loopback`）；服务器监听在非标准端口 `8080` 而非默认 `80`，因此端口部分填 `8080`。

:::

## Web API

当 Web 客户端与 Web 服务器建立网络连接后，双方通过网络来回传送的是什么？不同于 Worker 之间通过消息端口传递内存对象，网络连接收发请求和回复只能传递底层的字节序列。因此我们不是去设计一个内存消息 ADT，而是选择或设计一套 [**Web API**](https://en.wikipedia.org/wiki/Web_API)（应用程序编程接口）。

[超文本传输协议（HTTP）](http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol)是万维网的通用语言。我们已经知道 80 端口是与 Web 服务器说 HTTP 的标准端口，下面用命令行工具 [`curl`](https://everything.curl.dev/)（macOS、Windows 和大多数 Linux 发行版均内置）直接与服务器对话。

面向人类浏览的典型 Web 服务器返回 HTML：

```sh
$ curl -L http://info.cern.ch/
<html><head></head><body><header>
<title>http://info.cern.ch</title>
</header>

<h1>http://info.cern.ch - home of the first website</h1>
<p>From here you can:</p>
<ul>
<li><a href="http://info.cern.ch/hypertext/WWW/TheProject.html">Browse the first website</a></li>
...
</ul>
</body></html>
```

而 Web API 返回的则是更适合程序直接解析的结构化数据。例如，每次请求下面这个 API 都会返回一句随机的《怪奇物语》台词：

```sh
$ curl -L https://strangerthings-quotes.vercel.app/api/quotes
[{"quote":"It's called code shut-your-mouth.","author":"Erica Sinclair"}]
```

再看美国国家气象局（US National Weather Service）提供的剑桥市天气预报 API：

```sh
$ curl -L https://api.weather.gov/gridpoints/BOX/69,75/forecast
{
  ... 前段省略 ...
    "properties": {
        "updated": "2021-11-05T22:53:57+00:00",
        "units": "us",
        "forecastGenerator": "BaselineForecastGenerator",
        ...
        "periods": [
            {
                "number": 1,
                "name": "Tonight",
                "temperature": 33,
                "temperatureUnit": "F",
                "shortForecast": "Clear",
                "detailedForecast": "Clear, with a low around 33. Northwest wind around 2 mph."
            },
  ... 后续大量输出省略 ...
}
```

以上两个 Web API 的返回值都采用 [JSON（JavaScript Object Notation）](https://en.wikipedia.org/wiki/JSON) 格式——它是 JavaScript 语法的一个受限子集，可以表达字符串、数字、数组和对象字面量（字典），现已成为 Web API 交换结构化数据的主流标准。现代浏览器还能把 JSON 格式化成可折叠的树形视图方便查看。

### 路由（Routes）

Web 服务器通常会把站点划分成多个功能区块，称为**路由（routes）**。例如 `web.mit.edu` 的服务器可能包含以下路由：

- `/education`（通过 `http://web.mit.edu/education` 访问）
- `/research`
- `/campus-life`

在 Web API 中，路由往往就对应着请求的**“函数名”**。例如美国国家气象局 API 定义了：

- `https://api.weather.gov/points/...`：获取某经纬度坐标点相关信息
- `https://api.weather.gov/gridpoints/...`：获取指定网格区域的天气预报
- `https://api.weather.gov/alerts/active...`：获取指定区域的天气预警信息

### 参数（Parameters）

如果把调用 Web API 类比成调用函数，我们必须清楚如何向它传参以及如何取回结果。HTTP 传参有三种途径：

1. **路径参数（Path components）**：URL 路径由 `/` 分隔的若干段组成；除了前段指定“函数名”外，后续片段也可充当参数。例如：
   - `https://api.weather.gov/points/42.3541,-71.1104` 将一对经纬度作为路径参数；
   - `https://api.weather.gov/gridpoints/BOX/69,75/forecast` 包含三个路径参数：预报局编号 `BOX`、网格坐标 `69,75`、所需数据类型 `forecast`。
2. **查询参数（Query parameters）**：URL 路径之后可以跟一个可选的查询串，以 `?` 开头，由 `&` 分隔的 `name=value` 键值对构成（网页表单常使用这种方式）。例如：
   - `https://www.google.com/search?q=MIT` 包含查询参数 `q=MIT`；
   - `https://api.weather.gov/alerts/active?area=MA&severity=Minor` 包含两个查询参数 `area=MA` 和 `severity=Minor`。
3. **请求体参数（Body parameters）**：这类参数不出现在 URL 中，而是放在部分 HTTP 请求携带的**请求体（body，任意字节序列）**里，常见格式包括：
   - 纯文本（plain text）
   - 二进制数据块（例如上传的文件）
   - 表单数据（[form data](https://developer.mozilla.org/en-US/docs/Web/API/FormData)，与查询参数类似的键值对）
   - JSON

请求体参数不如路径参数和查询参数常见。HTTP 请求最常见的两种类型（只有其中一种允许携带请求体）分别是：

- **`GET` 请求**：这是 `curl` 默认发出的请求，也是你在浏览器地址栏输入 URL 或点击普通超链接时发出的请求。`GET` 请求有 URL 但**没有请求体**，因此只能使用路径参数和查询参数。`GET` 专为不修改服务器状态的**观察者（observer）**操作设计，应当满足[**幂等性（idempotent）**](https://en.wikipedia.org/wiki/Idempotence#Computer_science_examples)——浏览器在刷新页面时可以安全地重复发送 `GET` 请求，而不必担心创建或破坏任何新状态。
- **`POST` 请求**：同时拥有 URL 和**请求体**。你无法直接在浏览器地址栏发出 `POST` 请求，但 `curl` 和网页表单都可以发送 `POST`。`POST` 用于会修改或新建服务器数据的操作（对应更改器、生产者、创建者）。网页浏览器对重发 `POST` 非常谨慎——你或许见过“确认重新提交表单？”的弹窗，正是因为浏览器无法保证再发一次 `POST` 是否安全（例如会不会重复买下第二张昂贵的机票）。

HTTP 还有 `PUT`、`DELETE` 等其他[请求方法](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)，但在基础 Web API 中用得较少。HTTP 请求的种类被称为它的**方法（method）**——这个叫法容易与面向对象中“对象的方法”混淆；实际上它更接近我们对 ADT 操作的分类，因为 `GET` 本意对应观察者，`POST` 对应创建者与更改器。

### 响应结果（Results）

客户端发出 HTTP 请求后，服务器通常会发回一个 **HTTP 响应（response）**，通过两个部分返回结果：

1. **状态码（Status code）**：每个 HTTP 响应都带有一个三位数字的[状态码](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)，指示请求成功与否。常见状态码包括：
   - [`200 OK`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/200)：请求成功完成；
   - [`404 Not Found`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404)：请求的 Web API 或页面不存在；
   - [`400 Bad Request`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/400)：请求参数存在错误；
   - [`500 Internal Server Error`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/500)：服务器内部因其他原因处理失败。
   还有一些不那么常见但很有趣的状态码：
   - [`412 Precondition Failed`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/412)：条件请求中的前提条件未满足（在真实世界里出现的 6.102 概念！）；
   - [`418 I’m a teapot`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/418)：服务器拒绝煮咖啡，因为它永远是一只茶壶。（还可参考趣味图鉴 [http.cat](https://http.cat/)。）
2. **响应体（Reply body）**：与请求体类似，响应也可以携带任意类型的字节数据，常见格式有：
   - HTML（用于人眼在浏览器中阅读，而非面向程序的 Web API）
   - 纯文本（适用于易于解析的简单结果，例如逗号分隔的两个数字）
   - JSON（复杂结构化结果的事实标准，如前文的天气预报 API）

### 编写 Web API 的规格（Specifying a web API）

仅仅说明参数怎么传、结果怎么返回是不够的——这只相当于 ADT 的**方法签名**。完整的 Web API 规格还必须明确：

- **前置条件（Preconditions）**：请求参数必须满足什么条件？例如某参数要求是一串数字，是不是任意数字都合法，还是必须是服务器上某条已知记录的 ID？
- **后置条件（Postconditions）**：服务器收到合法请求后会执行什么动作？会修改哪些服务端数据？会给客户端返回什么样的响应？

::: example 阅读练习：开放协议的通用性（Protocols）

以下哪些工具可以用来通过 HTTP 协议与 Web 服务器通信？

- 笔记本电脑上的 Chrome 浏览器 —— **可以**
- 手机上的 Chrome 浏览器 —— **可以**
- 命令行工具 `curl` —— **可以**
- 用 TypeScript 编写的某个网页浏览器 —— **可以**
- **你自己**用 TypeScript 编写的网页浏览器 —— **可以**
- Node.js 的 `fetch` API / 包 —— **可以**

**答案与解析**：**以上全部 6 项都可以**。HTTP 是一套开放、语言无关、平台无关的网络协议；只要客户端遵循 HTTP 报文格式收发字节流，无论运行在什么设备、由什么编程语言编写，都能与任何 HTTP 服务器对话。

:::

## 用 TypeScript 编写 Web 服务器（Web server in TypeScript）

下面来看用 TypeScript 编写简单 Web 服务器的具体细节（完整可运行代码见 [`server.ts`](https://web.mit.edu/6.102/www/sp26/classes/18-message-passing-networking/code.html#serverts)，下文部分代码片段为便于展示做了适当简化）。我们将构建一个把客户端发来的问候语“回显（echo）”回去的示例服务器。

### 路由处理（Route handling）

Web 服务器的控制流本质上是一个等待浏览器连接到达的输入循环：当新连接到达时，服务器读取并解析请求，根据匹配的路径将其**路由（route）**到对应的处理函数，由处理函数构造并发回响应。通常只要请求路径的前缀匹配路由即可命中——例如 `http://web.mit.edu/community/topic/arts.html` 会交给 `/community` 处理器（除非注册了更长、更具体的路由前缀）。

Node.js 中最常用的路由框架是 [Express](https://expressjs.com/en/5x/api.html)。创建一个 Express `Application` 对象并启动监听的代码如下：

```ts
import express, { Request, Response } from 'express';

const app = express();

const PORT = 8000;  // 服务器监听传入连接的端口
app.listen(PORT);
```

注意 `express` 是一个返回 [`Application`](https://expressjs.com/en/5x/api.html#app) 对象的工厂函数（复杂服务器有时会创建多个 `Application`，但大多数情况只需一个）。接着可以用 `get()` 向应用注册路由：

```ts
app.get('/echo', (request: Request, response: Response) => {
    ...
});
```

这里的 `get` 对应 HTTP 的 `GET` 方法（在浏览器地址栏输入 URL 回车发出的正是 `GET` 请求）。第一个参数是路由前缀，第二个参数是回调函数：每当收到以 `/echo` 开头的请求时，`app` 就会调用该回调，并传入两个参数：

- [`Request`](https://expressjs.com/en/5x/api.html#req) 对象：提供只读观察者方法与属性来读取请求信息；
- [`Response`](https://expressjs.com/en/5x/api.html#res) 对象：提供更改器方法用来构造发回给浏览器的响应。

例如，若客户端请求 `http://localhost:8000/echo?greeting=hello`，回调内部读取查询参数的方式为：

```ts
const greeting = request.query['greeting']; // 返回 "hello"
```

构造响应时，先设定状态码（成功通常是 `200 OK`）与响应类型（如 `'text'`），再通过 `send` 发出正文：

```ts
response.status(StatusCodes.OK); // 使用 http-status-codes 库
response.type('text');
response.send(`${greeting} to you too!`);
```

由于 `status`、`type`、`send` 这些更改器方法都会返回 `Response` 对象自身而不是 `void`，实际代码中常把它们写成**方法链式调用（method call chaining）**：

```ts
app.get('/echo', (request: Request, response: Response) => {
    const greeting = request.query['greeting'];
    response
        .status(StatusCodes.OK)
        .type('text')
        .send(`${greeting} to you too!`);
});
```

（在函数式编程的 `map`、`filter`、`reduce` 中也常见这种链式调用风格。）再次注意：传给 `app.get` 的 lambda 表达式正是[监听器回调](./lec17.md)的又一个实例——我们作为客户端把一段代码交给 `Application` 对象，让它在“匹配该路由的请求到达”这一事件发生时调用。

::: example 阅读练习：Express 服务器启动与请求时序（At your service）

针对下列简单 Web 服务器代码，将 8 个事件按从先到后的执行顺序排列（1–8）：

```ts
const app = express();

const PORT = 8000;
app.listen(PORT).on('listening', () => console.log(`now listening at http://localhost:${PORT}`));

app.get('/echo', (request: Request, response: Response) => {
  const greeting = request.query['greeting'];
  response
    .status(StatusCodes.OK)
    .type('text')
    .send(`${greeting} to you too!`);
});
```

- **正确顺序**：
  1. `express()` 创建并返回 `Application` 对象；
  2. 将回调函数挂载到 `Application` 对象的 `'listening'` 事件上（`app.listen(PORT).on('listening', ...)` 同步发起绑定并立即注册监听）；
  3. 将回调函数挂载到 `/echo` 路由上（`app.get('/echo', ...)` 紧接着同步注册路由）；
  4. `Application` 对象完成端口绑定，准备好在 8000 端口接收 HTTP 请求；
  5. 服务器打印 `now listening at http://localhost:8000`（`'listening'` 事件异步触发）；
  6. 客户端成功打开到 `http://localhost:8000/echo?greeting=hi` 的连接；
  7. `/echo` 路由回调函数被调用；
  8. 客户端收到响应。

- **解析**：注意 `app.listen(PORT)` 绑定端口并触发 `'listening'` 是**异步**过程，因此 `app.get('/echo', ...)` 会在 `'listening'` 回调打印输出**之前**先执行完毕；只有在端口真正进入就绪状态后，`'listening'` 回调与客户端连接才会依次发生。

:::

### 查询参数 vs. 路由参数（Query parameters vs. route parameters）

在上面的示例里，`greeting` 是查询参数：

```ts
app.get('/echo', (request: Request, response: Response) => {
    const greeting = request.query['greeting'];
    ...
        .send(`${greeting} to you too!`);
});
```

当服务器收到客户端请求 `http://localhost:8000/echo/Ben?greeting=Gday` 时，由于 `/echo` 是路径前缀匹配，返回响应为：

```text
Gday to you too!
```

现在我们扩展该示例，加入**路径参数（path parameter）**，在 Express 中也称为**路由参数（route parameter）**——只需在路由路径相应位置写上以冒号 `:` 开头的参数名：

```ts
app.get('/echo/:person', (request: Request, response: Response) => {
    const person   = request.params['person'];   // <-- 注意！路由参数位于 request.params
    const greeting = request.query['greeting'];  // <--       查询参数位于 request.query
    ...
        .send(`${greeting} to you too, ${person}!`);
});
```

当服务器收到 `http://localhost:8000/echo/Ben?greeting=hi` 时，`"Ben"` 会绑定到路由参数 `person`，`"hi"` 会绑定到查询参数 `greeting`，返回响应：

```text
hi to you too, Ben!
```

Web API 可以包含任意多个查询参数或路由参数：

- **路由参数**必须在 URL 路径中按固定位置顺序出现（很像 TypeScript/Python 中的位置参数）；
- **查询参数**可以以任意顺序出现，但必须显式写出参数名（很像 Python 中的关键字参数）。

### “客户端”的双重含义（Clients）

自从[接口规格](./lec4.md)一讲以来，我们一直用**客户端（client）**指代“使用某个类或模块的代码”。而在本讲网络编程语境下，**客户端**又指网络通信中的请求发起方。使用 Express 时，我们需要同时清醒区分这两层含义：

- **Web 服务器的客户端**：指通过网络发送 HTTP 请求的浏览器或 `curl` 程序（例如发送 `GET /echo?greeting=hello`）；
- **Express `Application` 对象的客户端**：指我们编写的、调用 `app.get()` 并传入回调函数的 TypeScript 代码。

### 错误处理（Error handling）

虽然完整的 [Express 错误处理](https://expressjs.com/en/guide/error-handling.html)超出本课程范围，但最基本的错误处理非常直接：在回调函数中抛出异常，Express 会把包含调用栈的错误页面返回给浏览器。例如：

```ts
app.get('/bad', (request: Request, response: Response) => {
    throw new Error('always fails');
});
```

当浏览器访问 `http://localhost:8000/bad` 时，Express 会自动捕获该同步抛出的异常，并返回 HTTP `500 Internal Server Error` 响应，同时将类似如下的完整调用栈打印给客户端：

```text
Error: always fails
    at ./server.ts:30:11
    at Layer.handle [as handle_request] (./node_modules/express/lib/router/layer.js:95:5)
    at next (./node_modules/express/lib/router/route.js:137:13)
    at Route.dispatch (./node_modules/express/lib/router/route.js:112:3)
    ...
```

在面向真实用户的生产服务器上直接暴露堆栈信息并不安全也不合适——它可能泄露内部文件路径、依赖版本和业务逻辑结构，因此生产环境应当捕获异常并仅返回受控的错误提示与合适状态码；但在开发调试阶段，这种默认错误页非常实用。

### 在回调中使用 `await`（Using `await` in a callback）

Web 服务器在响应请求时经常需要执行耗时操作：读取文件、查询数据库、写入持久化存储等。如果这些操作调用了异步函数，就需要在路由回调中使用 `await`——这也意味着回调函数本身必须声明为 `async`：

```ts
app.get('/lookup', async (request: Request, response: Response) => {
    ...
    const data = await database.lookup(query);
    ...
});
```

::: example 阅读练习：`await` 会阻塞服务器吗？（Blocking the server）

假设 `/lookup` 的路由处理器像上面那样使用了 `await`，该 `await` 会产生哪些效果（多选）？

1. 发起这次 `/lookup` 请求的那个客户端处于等待（被阻塞）状态 —— **正确**（在 `database.lookup(query)` 返回并发送响应之前，该客户端收不到回复）。
2. 其他正在执行各自 `/lookup` 请求的客户端会被阻塞 —— **错误**。
3. 其他正在执行非 `/lookup` 请求的客户端会被阻塞 —— **错误**。
4. 其他尝试发起新 `/lookup` 请求的客户端会被阻塞 —— **错误**。
5. 所有尝试与该服务器建立新连接的客户端会被阻塞 —— **错误**。
6. 整个服务器进程会停在 `await` 这一行，无法执行任何其他代码 —— **错误**。

- **答案**：**仅第 1 项正确**。
- **解析**：正如上一讲对 `async`/`await` 的拆解所示，`await` 不会阻塞线程或事件循环，而是把剩余计算打包进 `then` 回调并立即把控制权交还给服务器的事件循环。因此服务器可以继续接收新连接、处理其他路由或并发推进其他 `/lookup` 请求；唯独发起当前这一次 `/lookup` 请求的客户端需要等到自己的数据库查询完成并收到 `response.send(...)` 为止。

:::

## 并发安全性与可维护性视角下的消息传递网络

把本讲纳入并发与软件工程整体图景来看：

- **避免共享状态同步 Bug**：消息传递系统不依赖多个并发线程对共享可变对象加锁，而是通过流或队列等通信通道传递不可变消息，将所有数据修改严格限制在单个模块内部。
- **C/S 架构中并发不可避免**：客户端与服务器在网络上同时收发消息并期待及时响应；若服务器在处理某个慢客户端时阻塞事件循环，就会拖垮所有其他客户端。因此设计网络客户端与服务器时，必须同时守住**避免 Bug**、**易于理解**与**易于变更**三条底线。
