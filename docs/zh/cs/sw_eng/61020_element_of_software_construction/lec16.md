---
title: 互斥
type: lecture
lecture: 16
tags: [互斥, 异步ADT, 竞态条件, 死锁, 协作式并发]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/16-mutual-exclusion/'
---
# Lec 16 互斥（Mutual Exclusion）

## TL;DR

- 异步 ADT 的多个操作可能并发执行并共享内部可变表示；当操作在`await`处让出控制权时，其他并发调用或恢复中的操作可能交错介入，从而破坏表示不变式（**竞态条件**，威胁**安全性 Safety**）或形成循环等待（**死锁**，威胁**活性 Liveness**）。
- 在单线程 TypeScript/JavaScript 协作式并发模型中，**只有 `await` 处可能失去控制权**；没有任何 `await` 的连续代码段天然拥有**互斥（mutual exclusion）**性，可作为不可分割的原子操作执行。
- 当需要等待内部条件（而非外部 I/O）时，切忌忙等待或固定间隔轮询，而应使用 `Promise.withResolvers()` 或封装 `Deferred<T>` 将“资源暂不可用”的前置条件转为等待协议，并在事件达成时主动 `resolve()` 唤醒等待者。
- 健壮的异步操作应采用“循环等待直至所有条件同时满足 + 在无 `await` 的互斥临界区内一次性完成全部状态修改”的模式，但客户端若按相反顺序分步持有资源，仍可能引发死锁。

## 异步 ADT 中的共享状态

本讲把前两讲关于[并发（Lec 14）](./lec14.md)与 [Promise（Lec 15）](./lec15.md)的概念结合起来，聚焦于**异步抽象数据类型（asynchronous ADT）**——即对外提供异步操作、且这些操作可能并发运行并同时读写同一份共享可变表示（rep）的 ADT。

我们将看到，并发访问会带来两类棘手缺陷：**竞态条件（race conditions）**与**死锁（deadlocks）**，它们直接威胁 ADT 竭力维护的不变式与行为规格。通过分析并发代码的交错边界，并利用**互斥（mutual exclusion）**（即代码段在执行期间不会与其他并发操作交错的性质），我们能够系统化地消除这些风险。

## 引例：图书馆借还模型（Library Example）

我们以一个允许用户借阅和归还图书的图书馆系统作为贯穿案例。首先定义表示图书与用户身份的类型（此处省略方法，仅利用它们的对象相等性）：

```ts
// Book 表示一本实体图书。
// 相等性判定为 ===，可安全用于 Set 和 Map。
class Book { ... }

// User 表示图书馆的一位读者。
// 相等性判定为 ===，可安全用于 Set 和 Map。
class User { ... }
```

下面给出图书馆接口及其两个核心操作 `checkout`（借出）和 `checkin`（归还）的初始规格：

```ts
// Library 表示一组可被用户借阅的可变图书集合。
// 在任意时刻，图书馆内有一组实体在馆图书，
// 每位用户有一组已借阅的图书。
// 这些集合两两互斥（不相交），因为同一本实体书不可能同时出现在两个地方。
interface Library {

    /**
     * 借出 `books` 中的每一本书，使 `user` 成为它们的借阅者。
     * 要求 `books` 中的每一本书当前都实体在馆中。
     */
    checkout(books: Array<Book>, user: User): void;

    /**
     * 归还 `books` 中的每一本书，使其重新回到图书馆在馆集合中。
     * 若其中某本书此前正被某位用户借走，归还后即不再处于该用户的借阅集合中。
     */
    checkin(books: Array<Book>): void;

}
```

这个 `checkout` 的初始规格还很薄弱，接下来我们会逐步演进它；同时它暴露出的设计缺陷也将揭示并发编程中的核心挑战。

::: example 阅读练习：理解 `Library` 初始规格的合法调用（Using the library）

假设已创建空图书馆 `library: Library = new MITLibrary()`，且**只有 `hobbit` 在馆内**，其余图书（如 `fellowship`）既不在馆也未被借出。判断下列关于 `Library` 规格的陈述哪些为真：

1. “`library.checkin([fellowship])` 不合法，因为该书此前并未被借出。” —— **假（False）**。`checkin` 没有要求图书此前必须已被借出的前置条件（新购入图书也可以直接入馆）。
2. “`library.checkin([hobbit])` 不合法，因为 `hobbit` 已经在馆内了。” —— **假（False）**。`checkin` 没有任何前置条件限制，重复归还在馆图书同样合法（幂等）。
3. “`library.checkin([hobbit, hobbit])` 不合法，因为同一本书被归还了两次。” —— **假（False）**。同理，重复列入数组并不违反规格。
4. **“`library.checkout([], gandalf)` 合法。”** —— **真（True）**。空数组中的“每一本书”真空意义上都在馆中，满足前置条件。
5. **“`library.checkout([hobbit, hobbit], gandalf)` 合法。”** —— **真（True）**。在调用时刻，数组中涉及的每一本书（即 `hobbit`）确实都在馆内，满足前置条件。
6. “`library.checkout([hobbit], gandalf); library.checkout([hobbit], gandalf)` 合法。” —— **假（False）**。第一次 `checkout` 之后 `hobbit` 已不在馆中，因此紧接着的第二次 `checkout` 违反了前置条件。
:::

## 同步版本的 ADT 实现（Synchronous ADT）

先用最直接的表示来实现这个同步版本——用一个 `Set` 记录在馆图书，用一个 `Map` 记录每位用户借走的图书集合（完整源码可参考官方 [Library 代码页](https://web.mit.edu/6.102/www/sp26/classes/16-mutual-exclusion/code.html)）。在同步执行模型下，每次方法调用都独占控制权直到返回为止，因此只要我们在 `constructor`、`checkout` 和 `checkin` 的入口与出口维护好“同一本书绝不能同时出现在 `inLibrary` 和某个用户的借阅集合里，也不能同时被两名用户持有”的不变式，`checkRep()` 就永远不会失败。阅读下面这段同步实现时，请重点留意 `checkout` 与 `checkin` 内部是如何分步修改 `inLibrary` 和 `borrowed` 这两个集合的——一旦进入异步并发世界，这些看似无害的多步状态变更之间就可能被其他并发调用插入执行：

```ts
class MITLibrary implements Library {

    private inLibrary: Set<Book> = new Set();
    private borrowed: Map<User, Set<Book>> = new Map();

    // AF(inLibrary, borrowed) = 图书馆抽象状态，其中
    //   实体在馆图书为集合 `inLibrary`，
    //   用户 u 借阅的图书为 `borrowed.get(u)`（若不存在则为空集）

    // Rep invariant（表示不变式）:
    //   `inLibrary` 与 `borrowed` 中所有用户集合两两不相交

    // Safety from rep exposure（防止表示泄露）:
    //   - 所有表示字段均为 private；
    //   - 可变的 Set 与 Map 字段既不作为参数传入，也不被公共方法返回；
    //   - Book 与 User 虽然与客户端共享别名，但仅使用其安全的 === 相等性。

    private checkRep(): void {
        // 断言表示中的每本书最多只出现一次
        const allBooks: Set<Book> = new Set(this.inLibrary);
        this.borrowed.values().forEach((borrowedBooks: Set<Book>) => {
            borrowedBooks.forEach((book: Book) => {
                assert(!allBooks.has(book));
                allBooks.add(book);
            });
        });
    }

    public constructor() {
        this.checkRep();
    }

    /** @inheritdoc */
    public checkout(books: Array<Book>, user: User): void {
        // 借出图书
        for (const book of books) {
            this.inLibrary.delete(book);
            this.borrowedByUser(user).add(book);
        }

        this.checkRep();
    }

    /** @inheritdoc */
    public checkin(books: Array<Book>): void {
        for (const book of books) {
            // 图书不再处于借出状态，从所有借阅集合中移除
            for (const borrowedBooks of this.borrowed.values()) {
                borrowedBooks.delete(book); // 至多只有一个集合包含该书
            }

            // 图书放回在馆集合
            this.inLibrary.add(book);
        }

        this.checkRep();
    }

    /**
     * @returns `user` 借阅图书的可变集合；若该用户此前未借过书则新建空集合
     */
    private borrowedByUser(user: User): Set<Book> {
        let books = this.borrowed.get(user);
        if (books === undefined) {
            books = new Set();
            this.borrowed.set(user, books);
        }
        return books;
    }
}
```

在这套同步设计中，`borrowedByUser` 是一个私有辅助方法：它懒初始化用户对应的借阅集合并直接返回该 `Set` 的引用，由于它只供内部 `checkout` 调用且从不暴露给外部客户端，因此在单线程同步模型下既简洁又安全。此外还需注意，`checkRep()` 之所以能放心运行，是因为所有同步方法都从头到尾连续执行完毕，没有任何中间时刻会被外部观察到。在代码细节上，`checkout` 与 `checkin` 都需要逐一在 `inLibrary` 和 `borrowed` 之间搬移图书引用：例如在 `checkin` 中必须先遍历所有用户的借阅集合删掉已归还图书，再把它重新放回 `inLibrary`，以此确保表示不变式（每个 `Book` 最多只能属于其中某一个集合）在方法返回时严丝合缝地重新建立。需要特别留意 `checkRep()` 内部的写法：它先以 `inLibrary` 的全部图书初始化一个临时集合 `allBooks`，随后遍历 `borrowed` 中每一位用户的借阅集合，逐本检查 `!allBooks.has(book)` 后再加入 `allBooks`；一旦有任何一本书既留在馆内又挂在某位读者名下（或同时挂在两位读者名下），`assert(!allBooks.has(book))` 就会立即触发失败。正是因为这些多步修改操作在单线程同步下不会被任何其他任务打断，整个类才得以保持一致；然而，只要我们尝试把 `checkout` 变成“如果书不在馆就异步等待”的方法，这一同步假设就会立刻土崩瓦解。

## 异步方法（Asynchronous Methods）

使用同步版 `Library` 的读者很快会遇到一个痛点：如果我想借的书此刻正好不在馆内怎么办？例如：

```ts
library.checkout([fellowship], bilbo);
// ... 一段时间后，Frodo 也来借同一本书：
library.checkout([fellowship], frodo);
```

Bilbo 先借走了《护戒同盟》（`fellowship`），随后 Frodo 也想借它。在当前规格下，第二次调用是非法的，因为它违反了“所有请求的书必须在馆”的前置条件。但并发场景下 Frodo 怎么可能提前知道？即便我们提供一个观察器让 Frodo 先查一下书在不在，他依然不知道该等谁、怎么等。因此这个同步 `checkout` 对客户端极不友好。

我们可以通过**将 `checkout` 异步化**来彻底改善接口：不再要求调用瞬间所有书都已经在馆，而是自动等待缺席的书归还后再完成借出，并返回一个 `Promise<void>`：

```ts
/**
 * 借出 `books` 中的每一本书，使 `user` 成为借阅者。
 * 若其中任何一本书当前不在馆中，则等待直至它们全部归还并成功借给 `user` 后，
 * 再兑现返回的 Promise。
 */
checkout(books: Array<Book>, user: User): Promise<void>;
```

现在 Bilbo 和 Frodo 就可以各自在独立的异步函数中并发地与图书馆交互：

| Bilbo 的异步流程 | Frodo 的异步流程 |
|---|---|
| `await library.checkout([fellowship], bilbo);` | `await library.checkout([fellowship], frodo);` |
| `... // Bilbo 花时间阅读这本书` | `... // Frodo 花时间阅读这本书` |
| `library.checkin([fellowship]);` | `library.checkin([fellowship]);` |

那么，如何实现这个异步版 `checkout` 呢？先写出一个大致骨架：

```ts
public async checkout(books: Array<Book>, user: User): Promise<void> {
    // 第一部分：等待所有图书回到馆内
    for (const book of books) {
        if (!this.inLibrary.has(book)) {
            // 这本书当前正被别人借走
            // 此处需补全等待图书归还的机制
        }
    }

    // 第二部分：借出所有图书
    for (const book of books) {
        this.inLibrary.delete(book);
        this.borrowedByUser(user).add(book);
    }

    this.checkRep();
}
```

如果所有想要的书都在馆中，第一部分顺利跳过，第二部分直接借出并返回；但如果某本书暂时不在馆中，控制流就进入了尚待实现的等待分支。该如何实现这里的“等待”？

::: example 阅读练习：两种错误的等待方式（忙等待与轮询）

**练习 1：用空 `while` 循环直接等（How not to wait）**

考虑如下糟糕的等待实现填法：

```ts
public async checkout(books: Array<Book>, user: User): Promise<void> {
    for (const book of books) {
        while (!this.inLibrary.has(book)) {
            // 书当前不在馆中，循环空转等它回来
        }
    }
    ...
}
```

当程序进入这个 `while` 循环时，会发生什么？（选出所有成立项）

- **JavaScript 运行时系统永远拿不回控制权**（正确——循环内没有任何 `await`）。
- 发生竞态条件并破坏 `inLibrary` 集合（错误——没有任何其他代码能交错执行）。
- 借走书的用户最终能调用 `checkin` 把书还回来（错误——运行时拿不到控制权，其他异步任务永远无法被调度执行）。
- **发生忙等待（busy-waiting）**（正确——线程死循环空转）。

**练习 2：用固定间隔 `await timeout(100)` 轮询（Another way not to wait）**

如果改成每隔 100 毫秒醒来检查一次：

```ts
public async checkout(books: Array<Book>, user: User): Promise<void> {
    for (const book of books) {
        while (!this.inLibrary.has(book)) {
            await timeout(100);
        }
    }
    ...
}
```

虽然这样不会卡死运行时，但在并发性能上非常糟糕：

1. **假设书在 `while` 循环开始后仅仅 `1` 毫秒就被归还了，这段代码还必须额外白白延迟多久才能继续？**
   **约 `99` 毫秒**。因为刚进入 `while` 就睡了 100 ms，哪怕 1 ms 后书就还了，也必须等 100 ms 定时器满期才醒来复查。
2. **假设书在 `while` 循环开始后 `10.01` 秒才被归还，整个循环一共调用了多少次 `this.inLibrary.has(book)`？**
   **`102` 次**。在 $t = 0.0\text{ s}, 0.1\text{ s}, \dots, 10.0\text{ s}$ 时共检查了 $101$ 次，全部返回 `false` 并重新睡 100 ms；书在 $10.01\text{ s}$ 归还后，最后一次睡眠在 $10.10\text{ s}$ 醒来做第 $102$ 次检查才得到 `true` 并退出循环。
:::

## 创建并兑现自己的 Promise（Making and Keeping a Promise）

当书不在馆时，我们需要等待“这本书被还回图书馆”这个事件；而谁能通知等待中的 `checkout` 继续运行呢？正是在归还者调用 `checkin` 把书放回 `inLibrary` 的那一刻！

这就需要我们重新审视 `Promise` 作为一个 ADT 的完整操作集：

- 此前我们只用过 `await`（**观察者**），而所有 Promise（定时器、文件 I/O、网络请求）都是底层库替我们创建的（**创建者**）。
- 现在事件完全发生在**我们自己的应用代码内部**，没有时钟或操作系统 I/O 介入，因此我们自己的代码必须能够**亲手创建并改变 Promise 的状态**。

这里体现了 Promise 的双客户端权限分离设计：一方是**消费者（consumer）**，只能通过 `await` 读取结果；另一方是**承诺者（promiser）**，即负责计算结果并决定何时兑现/拒绝的代码。**只有承诺者才有权访问改变 Promise 状态的 `resolve()` 和 `reject()` 变更器**——它们绝不是公开挂在 `Promise` 实例上的普通方法（`Promise.resolve()` 和 `Promise.reject()` 只是创建已落定 Promise 的静态工厂方法，并不能改变已有 Promise 的状态）。

标准 JavaScript/Node 提供了工厂函数 [`Promise.withResolvers()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/withResolvers)，它会一次性返回包含三个字段的记录对象：

- `promise: Promise<T>`：新创建的 `pending` 状态 Promise；
- `resolve: (t: T) => void`：将 `promise` 以值 `t` 兑现的变更器；
- `reject: (err: Error) => void`：将 `promise` 以错误 `err` 拒绝的变更器。

为了使用更顺手，课程进一步定义了一个辅助 ADT **`Deferred<T>`**（可参见官方 [`Deferred` 示例源码](https://web.mit.edu/6.102/www/sp26/classes/16-mutual-exclusion/code.html#deferredts)），把 `Promise<T>` 与它的两个变更器打包在同一个对象里：

- `new Deferred<T>()`：创建新的 `Deferred<T>` 对象；
- `deferred.promise`：关联的 `Promise<T>`（交给消费者去 `await`）；
- `deferred.resolve(t: T)`：用值 `t` 兑现关联的 Promise；
- `deferred.reject(err: Error)`：用错误 `err` 拒绝关联的 Promise。

`Deferred` 不在 Node/JS 标准库中，但可以直接用 `Promise.withResolvers()` 寥寥数行实现出来。

::: example 阅读练习：实现 `timeout` 函数（Timeout using Promise & Deferred）

利用原生定时器 `setTimeout(callback, ms)`，分别用 `Promise.withResolvers()` 和 `Deferred` 实现 `timeout`：

**练习 1：使用 `Promise.withResolvers()`**

```ts
/**
 * @param milliseconds 等待时长（毫秒）
 * @returns 在调用 timeout() 经过指定毫秒后兑现的 Promise
 */
function timeout(milliseconds: number): Promise<void> {
    const { promise, resolve, reject } = Promise.withResolvers<void>();
    ___A___;
    return ___B___;
}
```

- **`___A___` 可填入的正确表达式**：**`setTimeout(() => resolve(), milliseconds)`** 或 **`setTimeout(resolve, milliseconds)`**。（注意 `setTimeout(resolve(), milliseconds)` 是**错误**的，因为 `resolve()` 会当场立刻执行而不是在到期后回调；`() => resolve()` 没有调用 `setTimeout`；`setTimeout = resolve` 是非法赋值。）
- **`___B___` 应填入**：**`promise`**。

**练习 2：使用 `Deferred`**

```ts
function timeout(milliseconds: number): Promise<void> {
    const deferred = new Deferred<void>();
    setTimeout(___A___, milliseconds);
    return ___B___;
}
```

- **`___A___` 应填入**：**`() => deferred.resolve()`**。（注意 `() => deferred.resolve` 只是返回了函数引用而并未调用它，必须带括号 `()`。）
- **`___B___` 应填入**：**`deferred.promise`**。（注意函数返回类型是 `Promise<void>`，不是 `Deferred<void>`。）
:::

## 在异步方法中创建并唤醒 Promise

借助 `Deferred`，我们可以为每本书维护一个**预约等待队列（hold queue）**——这正对应现实图书馆里的“预约排队（put a book on hold）”机制：

```ts
private holds: Map<Book, Array<Deferred<void>>>;
```

当 `checkout` 发现某本书当前不在馆时，就创建一个 `Deferred<void>`，把它推入该书的等待队列，然后 `await hold.promise` 挂起等待：

```ts
public async checkout(books: Array<Book>, user: User): Promise<void> {
    // 等待所有图书归还
    for (const book of books) {
        if (!this.inLibrary.has(book)) {
            // 书当前已被借出：新建预约句柄放入等待队列并挂起等待
            const hold = new Deferred<void>();
            this.holdsForBook(book).push(hold);
            await hold.promise;
        }
    }

    // 借出图书
    for (const book of books) {
        this.inLibrary.delete(book);
        this.borrowedByUser(user).add(book);
    }

    this.checkRep();
}

/**
 * @returns `book` 的可变等待队列；若尚不存在则自动创建
 */
private holdsForBook(book: Book): Array<Deferred<void>> {
    ... // 实现方式与 borrowedByUser() 辅助方法相同
}
```

当借书人稍后调用 `checkin` 把书还回图书馆时，除了把书放回 `inLibrary`，还要从该书的 `holds` 队列头部取出第一位等待者（若有）并调用 `deferred.resolve()` 唤醒它：

```ts
public checkin(books: Array<Book>): void {
    for (const book of books) {
        // 图书不再处于借出状态，从所有借阅集合中移除
        for (const borrowedBooks of this.borrowed.values()) {
            borrowedBooks.delete(book); // 至多只有一个集合包含该书
        }

        // 图书放回在馆集合
        this.inLibrary.add(book);

        // 唤醒该书预约等待队列中的第一位等待者（若存在）
        const holds = this.holds.get(book);
        if (holds !== undefined) {
            const deferred = holds.shift();
            if (deferred !== undefined) {
                deferred.resolve();
            }
        }
    }

    this.checkRep();
}
```

让我们追踪两位并发读者 Bilbo 和 Frodo 的一种可行交错执行：

| Bilbo | Frodo |
|---|---|
| `await library.checkout([fellowship], bilbo);` | `await library.checkout([fellowship], frodo);` |
| `... // Bilbo 阅读图书` | `... // Frodo 阅读图书` |
| `library.checkin([fellowship]);` | `library.checkin([fellowship]);` |

1. 假设 Bilbo 先调用 `checkout`，书在馆中，直接借出并立即兑现 Promise，Bilbo 开始读书。
2. 随后 Frodo 调用 `checkout`，发现书不在馆，于是在 `fellowship` 上放入一个 `hold` 并挂起在 `await hold.promise`（从而让 Frodo 的外层 `await library.checkout(...)` 一同等待）。
3. Bilbo 读完后调用 `checkin([fellowship])`，先把书放回 `inLibrary`，接着取出 Frodo 的 `hold` 并调用 `deferred.resolve()`。
4. Frodo 的 `checkout` 从 `await` 处恢复，顺利把书借给自己；读完后归还。

如果换成 Frodo 抢先一步借到书，过程也完全对称，只是 Bilbo 与 Frodo 角色互换。

## 竞态条件与崩溃（Race Conditions）

然而，上面这版实现看似运转良好，实则暗藏致命的竞态条件。加入第三位读者 Gandalf，看看三个人同时借书会发生什么：

| Bilbo | Frodo | Gandalf |
|---|---|---|
| `await library.checkout([twoTowers], bilbo);` | `await library.checkout([fellowship, twoTowers], frodo);` | `await library.checkout([fellowship], gandalf);` |
| `... // 阅读` | `... // 阅读` | `... // 阅读` |
| `library.checkin([twoTowers]);` | `library.checkin([fellowship, twoTowers]);` | `library.checkin([fellowship]);` |

先看一种**正常的交错顺序**：

1. Bilbo 借走《双塔奇兵》（`twoTowers`）。
2. Frodo 检查发现《护戒同盟》（`fellowship`）还在馆内，继续检查下一本 `twoTowers` 发现不在，于是为 `twoTowers` 登记预约并 `await`。
3. Bilbo 归还 `twoTowers` 并唤醒 Frodo 的等待。
4. Frodo 恢复执行，顺利借出《护戒同盟》和《双塔奇兵》。
5. Gandalf 来借 `fellowship` 时发现已借出，登记预约等待；等 Frodo 归还两本书后，Gandalf 恢复并完成借阅。

但再看下面这种**毁灭性的交错顺序**（关键分歧在第 3 步与第 5 步）：

1. Bilbo 借走 `twoTowers`。
2. Frodo 检查发现 `fellowship` 此时确实在馆内（但他**还没有把它标记为借出**！），接着发现 `twoTowers` 不在馆内，于是在 `await hold.promise` 处让出控制权。
3. **就在 Frodo 等待 `twoTowers` 期间，Gandalf 进来把 `fellowship` 借走了！**
4. Bilbo 归还 `twoTowers` 并唤醒 Frodo。
5. **Frodo 从 `await` 恢复，以为前面检查过的 `fellowship` 依然在馆，直接把 `fellowship` 和 `twoTowers` 一并记入自己的借阅集合！**

问题在于：在 Frodo 睡醒的那一刻，`fellowship` 早就已经被 Gandalf 借走了，根本不在馆内！这段 `checkout` 存在典型的[竞态条件（Lec 14）](./lec14.md)——正确性与否完全取决于“Gandalf 有没有趁 Frodo 等待期间把书借走”的时序巧合。

::: example 阅读练习：坏交错的直接后果（Racing to a crash）

上述坏交错执行到最后一步结束时，程序会产生什么结果？

- **图书馆的表示（rep）中出现同一本书的重复副本（`a book is duplicated in the library's rep`）** —— **正确**。`fellowship` 同时出现在 Gandalf 的借阅集合和 Frodo 的借阅集合里。
- **动态运行时错误（`dynamic error`）** —— **正确**！因为 `checkout` 末尾调用了 `this.checkRep()`，它会遍历 `inLibrary` 和所有用户的 `borrowed` 集合并断言每本书仅出现一次；一旦发现 `fellowship` 重复，`checkRep()` 就会**立刻抛出 `AssertionError` 崩溃**！
:::

## 修复竞态与由此引发的死锁（Fixing the Race & Deadlock）

为了堵住刚才那个漏洞，一个很自然的想法是：**不要等到最后才统一借书，而是在循环里检查到一本书在馆时就“立刻把它借走”**：

```ts
public async checkout(books: Array<Book>, user: User): Promise<void> {
    for (const book of books) {
        if (!this.inLibrary.has(book)) {
            // 书当前已被借走，放入等待队列并等待
            const hold = new Deferred<void>();
            this.holdsForBook(book).push(hold);
            await hold.promise;
        }
        // 立刻借走当前这本书！
        assert(this.inLibrary.has(book));
        this.inLibrary.delete(book);
        this.borrowedByUser(user).add(book);
    }

    this.checkRep();
}
```

回看刚才的三人并发场景：当 Frodo 看到 `fellowship` 在馆时，他立刻把它划归自己名下，然后再去等待 `twoTowers`；于是后续进来的 Gandalf 会发现 `fellowship` 已被 Frodo 借走，只能老老实实排队等待——**刚才那个竞态条件确实消失了！**

但可惜，这个新方案紧接着又制造了一个更可怕的新故障：**死锁（deadlock）**！

假设 Bilbo 仍先借着 `twoTowers`，而 Frodo 和 Gandalf 同时想借齐整套三部曲，只是两人传入参数数组的书目顺序恰好相反：

| Bilbo | Frodo | Gandalf |
|---|---|---|
| `await library.checkout([twoTowers], bilbo);` | `await library.checkout([fellowship, twoTowers, returnOfKing], frodo);` | `await library.checkout([returnOfKing, twoTowers, fellowship], gandalf);` |
| `... // 阅读` | `... // 阅读` | `... // 阅读` |
| `library.checkin([twoTowers]);` | `library.checkin([fellowship, twoTowers, returnOfKing]);` | `library.checkin([returnOfKing, twoTowers, fellowship]);` |

追踪下面这种完全合法的交错过程：

1. Bilbo 借走 `twoTowers`。
2. Frodo 看到 `fellowship` 在馆，立刻借走 `fellowship`，接着在 `twoTowers` 上登记等待。
3. **Gandalf 看到 `returnOfKing` 在馆，立刻借走 `returnOfKing`，接着也在 `twoTowers` 上登记等待。**
4. Bilbo 归还 `twoTowers`，并唤醒队列排在第一的 Frodo。
5. **Frodo 恢复执行，立刻借走 `twoTowers`，接着去等第三本书 `returnOfKing` 并挂起。**

此刻系统彻底卡死了：**Frodo 拿着 `fellowship` 和 `twoTowers`，死等 Gandalf 手里的 `returnOfKing`；而 Gandalf 拿着 `returnOfKing`，死等 Frodo 手里的 `twoTowers`！** 谁都不肯先还书，双方陷入“致命拥抱（deadly embrace）”，永远等不到天亮。

::: definition 死锁（Deadlock）
当一组并发模块因为互相等待对方占有的资源或动作而全部陷入停滞、谁也无法继续推进时，就发生了**死锁（deadlock）**。死锁可能涉及两个以上模块（例如 A 等 B、B 等 C、C 等 A），其本质特征是存在一个**循环依赖环（cycle of dependencies）**。
:::

::: example 阅读练习：把参数从 `Array` 改成 `Set` 能避免死锁吗？（Sets of books）

如果把 `checkout` 参数类型改为无重复集合 `Set<Book>`：

```ts
checkout(books: Set<Book>, user: User): Promise<void>;
```

Frodo 和 Gandalf 分别传入 `new Set([fellowship, twoTowers, returnOfKing])` 和 `new Set([returnOfKing, twoTowers, fellowship])`，`checkout` 内部的 `for-of` 循环不变，那么这段代码还会发生死锁吗？

- **答案：`yes, although Set iteration has a well-defined order, it may still deadlock`（是的，尽管 `Set` 具有确定性的迭代顺序，它依然可能死锁）**。
- **解释**：在 TypeScript/JavaScript 中，`Set` **并不是**随机乱序的，它严格按照元素**插入顺序（insertion order）**进行迭代。因此 Frodo 的 `Set` 仍按 `fellowship -> twoTowers -> returnOfKing` 顺序加锁等待，而 Gandalf 的 `Set` 仍按完全相反的 `returnOfKing -> twoTowers -> fellowship` 顺序等待，死锁照样会发生。
:::

## 交错与互斥（Interleaving and Mutual Exclusion）

为了根治 `checkout` 中层出不穷的竞态与死锁，我们必须采取更严谨、更悲观的并发思维方式：

1. **每次 `await` 都是让出控制权的交错风险点**：在挂起期间，其他异步代码随时可能穿插运行；恢复之后，之前检查过的所有状态假设可能早已失效，必须重新检验。
2. **推迟状态变更，直到所有前置条件一并满足，然后在不可分割的无中断区间内一次性完成修改**：绝不在修改只做了一半、且占着部分资源时交出控制权！

这总结为并发编程的两个核心思考习惯：

- **哪里可能发生危险的交错？**（识别潜在竞态条件，筑起防线）；
- **哪里绝对不能发生交错？**（识别必须独占共享可变数据的临界区）。

好消息是，在单线程协作式并发的 TypeScript/JavaScript 中，这两个问题比在抢占式多线程中容易回答得多：

- **任何 `await` 都是交错点**：代码只会在 `await` 处交出控制权，让运行时去恢复其他正在等待的 `async` 函数，或允许客户端发起新的 ADT 操作（如另一个 `checkout` 或 `checkin`）。
- **不含任何 `await` 的代码区间具有天然互斥性**：两个 `await` 之间（或完全不含 `await` 的函数体内部）的代码会**连续、不被任何其他异步任务打断地一路执行完毕**（除非主动 `return` 或抛出异常）。

这种“同一时刻只允许一个计算访问共享数据、排除其他并发计算干扰”的性质，正是**互斥（mutual exclusion）**——它是防范竞态条件的基石。

::: example 阅读练习：精准定位让出点、控制流去向与互斥区间

**练习 1：哪里可能丢失控制权？（Losing control）**

判断以下 4 段代码分别在哪些行可能丢失控制权（让其他异步函数交错运行）：

1. 纯同步算术与输出：
   ```ts
   1 const answer = 3 ** 23 + 29;
   2 console.log(answer);
   ```
   **从不（never）**。没有任何 `await`。

2. 连续两个 `await`：
   ```ts
   1 await timeout(1000);
   2 await timeout(2000);
   ```
   **第 1 行期间与第 2 行期间**。两行各有一次 `await`。

3. 启动定时器但未 `await`：
   ```ts
   1 timeout(4000);
   2 console.log("done");
   ```
   **从不（never）**。第 1 行启动定时器但没有 `await`，控制权不会交出。

4. 对已立即兑现的异步函数返回值执行 `await`：
   ```ts
     async function f(): Promise<number> {
   1   return 5;
     }
   2 const promise = f();
   3 await promise;
   ```
   **仅在第 3 行期间**。第 1 行没有 `await`，调用 `f()` 同步创建已兑现 Promise 并立刻返回给第 2 行；而第 3 行的 `await promise` **即使面对已兑现的 Promise 也依然会把控制权交还给运行时**，因此可能发生交错。

**练习 2：控制权究竟交给了谁？（It's awaits all the way down）**

回看上一讲的 `totalBalance` 与 `getBalance`（假设外层某个 `main()` 调用了 `totalBalance()`）：

```ts
    async function totalBalance(): Promise<number> {
1       const checkingPromise = getBalance('checking');
2       const savingsPromise = getBalance('savings');
3       return (await checkingPromise) + (await savingsPromise);
    }

    async function getBalance(account: string): Promise<number> {
4       const data: string = await fs.promises.readFile(account, { encoding: 'utf-8' });
5       return parseInt(data);
    }
```

1. **在第 4 行的 `await` 交出控制权时，下一步谁的代码会执行？**
   **`totalBalance()`**。因为第 4 行是 `getBalance` 内部遇到的**第一个 `await`**，它交出控制权的方式就是把自身的 `Promise<number>` 返回给直接调用者 `totalBalance()`。
2. **在第 3 行的第一个 `await`（`await checkingPromise`）交出控制权时，下一步谁的代码会执行？**
   **`main()`**。同理，这是 `totalBalance()` 内部遇到的**第一个 `await`**，因此控制权回到直接调用者 `main()`。
3. **在第 3 行的第二个 `await`（`await savingsPromise`）交出控制权时，下一步谁的代码会执行？**
   **JavaScript 运行时系统（the JavaScript runtime system）**。因为 `totalBalance()` 早已通过第一个 `await` 把 Promise 返回给了 `main()`，所有后续 `await` 都是直接把控制权交还给运行时调度器。

**练习 3：哪些行拥有互斥保证？（Find the awaits）**

针对同一段 `totalBalance` / `getBalance` 代码，哪些行保证在执行期间**绝不会**被其他异步函数交错打断？

- **第 1 行** —— **互斥**（同步调用 `getBalance('checking')` 直至其返回 Promise 均无挂起交错）。
- **第 2 行** —— **互斥**（同上）。
- 第 3 行 —— **非互斥**（包含两个 `await`，挂起期间任意其他异步任务均可运行）。
- 第 4 行 —— **非互斥**（包含 `await`，挂起期间允许交错）。
- **第 5 行** —— **互斥**（纯同步计算 `parseInt(data)` 并返回，中间无 `await`）。
:::

## 用互斥原则重构 `checkout`（Redesigning `checkout`）

现在运用上述互斥原则彻底重构 `checkout`，将其拆成严格分明的两段：

1. **等待阶段（可重入、无副作用）**：利用预约队列与 `Promise.all()` 等待所有请求的图书回到馆内；因为苏醒时可能有另一本书被别人抢走，所以用 `while` 循环反复复查“是否所有书此刻同时都在馆内”。在所有书齐备之前，**绝对不借出任何一本书**。
2. **借出临界区（无 `await`、严格互斥）**：一旦跳出 `while` 循环，就在没有遇到任何 `await` 的同一段连续代码中，**一次性原子地将全部图书从 `inLibrary` 划入用户的 `borrowed` 集合**。

结合 [Lec 10](./lec10.md) 的 `map`/`filter`/`every` 与 [Lec 15](./lec15.md) 的 `Promise.all()`，完整实现如下：

```ts
public async checkout(books: Array<Book>, user: User): Promise<void> {
    const isInLibrary = (book: Book) => this.inLibrary.has(book);
    const notInLibrary = (book: Book) => !isInLibrary(book);
    const waitForBook = (book: Book) => { // 前置条件：notInLibrary(book)
        const hold = new Deferred<void>();
        this.holdsForBook(book).push(hold);
        return hold.promise;
    };

    // 第一阶段：持续等待，直到请求的每一本书同一时刻都在馆内
    while (!books.every(isInLibrary)) {
        await Promise.all(books.filter(notInLibrary).map(waitForBook));
    }

    // 第二阶段：借出全部图书（严格互斥临界区）
    // 正确性依赖刚刚建立的前置条件：
    assert(books.every(isInLibrary));
    // 在全部借完之前这些书绝不能被别人拿走，因此此区间内严禁出现任何 await！
    for (const book of books) {
        assert(isInLibrary(book));
        this.inLibrary.delete(book);
        this.borrowedByUser(user).add(book);
    }
    // 全部借出完成，互斥区间结束；之后可以安全让出控制权。

    this.checkRep();
}
```

通过这一设计，`checkout` 的借出阶段相对于 `Library` 的其他方法变成了**原子操作（atomic action）**：它仿佛瞬间一体完成，内部中间步骤绝不会与其他操作交错，也不会在只借了一半时把残缺状态暴露给外部异步调用。

回看前面导致崩盘的竞态条件与多书反序死锁：

- **竞态条件已消除**：在 `while` 循环中只要有任何一本书不在馆，当前调用就不会提前借走任何书，也就不会占据部分资源；只有当 `books.every(isInLibrary)` 在某次恢复后为 `true` 时，才立刻在同一同步切片里把所有书全部划走。
- **多书反序传入时的死锁已消除**：Frodo 和 Gandalf 在等待三本书齐备期间各自不占用任何一本书（除非一开始就能把三本全拿走），因此彻底打破了“持有部分资源等待对方”的循环等待条件！

::: example 阅读练习：静态类型守护与客户端级别的死锁边界

**练习 1：如果后人误在 `borrowedByUser()` 中加了 `await` 会怎样？（But is it safe）**

上面临界区代码的安全性重度依赖注释 `// 此区间内严禁出现任何 await！`，但临界区最后调用了辅助方法 `this.borrowedByUser(user)`。假如未来的维护者不小心在 `borrowedByUser()` 方法体内部加上了一个 `await`，对照 [Lec 1](./lec1.md) 的快速失败层级，会发生什么？

- **答案：`static error`（编译期静态错误）**！
- **解释**：TypeScript 静态禁止在未标记 `async` 的函数内使用 `await`。若维护者在 `borrowedByUser()` 里加入 `await`，编译器会逼着他把 `borrowedByUser()` 改成 `async` 并把返回类型改为 `Promise<Set<Book>>`；紧接着，临界区里的 `this.borrowedByUser(user).add(book)` 就会因为 `Promise` 没有 `.add()` 方法而直接**编译失败**！静态类型系统在这里替我们守住了临界区的互斥边界。

**练习 2：如果客户端自己分三次单本借书呢？（Singleton books）**

假设我们把 `checkout` 改成了上面的最终安全版本，但 Frodo 和 Gandalf 在客户端代码里改成**一本一本地依次调用 `checkout`**：

| Frodo | Gandalf |
|---|---|
| `await library.checkout([fellowship], frodo);` | `await library.checkout([returnOfKing], gandalf);` |
| `await library.checkout([twoTowers], frodo);` | `await library.checkout([twoTowers], gandalf);` |
| `await library.checkout([returnOfKing], frodo);` | `await library.checkout([fellowship], gandalf);` |

这样还会发生死锁吗？

- **答案：`yes, it might sometimes deadlock`（是的，有时仍可能发生死锁）**。
- **解释**：虽然 `Library` 内部的每次单本 `checkout` 都是原子的，但**客户端业务协议本身**依然在“持有第一本书的同时等待下一本书”，且两人请求的先后顺序恰好相反。只要 Frodo 先借到了 `fellowship`、Gandalf 先借到了 `returnOfKing`，接下来两人都去等各自还没拿到的书，依然会再次形成循环等待死锁！（之所以是“有时可能”，是因为如果其中一方足够快、在另一方借走书之前就把三本全借到手了，就不会死锁。）
:::

## 其他实现互斥的技术（Other Techniques for Mutual Exclusion）

TypeScript/JavaScript 运行在单进程单线程环境中，通过基于 `async`/`await` 的协作式（非抢占式）并发在模块间切换控制权，因此只需检查 `await` 点即可推理交错与互斥。（除了 JS/TS，[Python](https://docs.python.org/3/library/asyncio-task.html)、[Swift](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)、[Rust](https://rust-lang.github.io/async-book/01_getting_started/04_async_await_primer.html) 和 [C#](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/async/) 也都采用类似的 `async`/`await` 协作式并发模型。）

相比之下，在共享内存的**多线程底层系统**中，情况要复杂得多：线程采用**抢占式并发（preemptive concurrency）**——一个线程可能在计算过程中的**任意指令位置**被调度器强行打断，而不仅仅局限在 `await` 等少数几个显式让出点。面对随时可能被打断的共享数据访问，必须借助**[锁（locks）](<https://en.wikipedia.org/wiki/Lock_(computer_science)>)、互斥量（mutexes）或[信号量（semaphores）](<https://en.wikipedia.org/wiki/Semaphore_(programming)>)** 等同步原语人为构造互斥临界区。抢占式并发超出 6.102 课程范围，可进一步修读 MIT 6.180（计算机系统工程）与 6.181（操作系统工程）。

此外，在分布式客户端/服务器系统（如 Web 应用）中，另一种极其常见的并发共享状态管理方案是**数据库（database）**：数据库通过**事务（transactions）**为一组连续的读写操作自动提供原子性与互斥隔离，从而避免竞态条件（可进一步修读 MIT 6.583 数据库系统）。

## 互斥如何支撑软件质量

本讲总结了并发环境下保证异步 ADT 正确性的核心原则：

- 设计异步 ADT 时，必须主动防范**竞态条件**与**死锁**；
- 借助 `Promise.withResolvers()` 或 `Deferred<T>`，让应用代码能够像底层 I/O 一样把 Promise 与它的 `resolve`/`reject` 变更器打包管理，优雅实现异步等待协议；
- 充分利用“两个 `await` 之间天然互斥”的规律组织原子临界区，大幅简化并发交错推理；
- 牢记每个 `await` 都会让出控制权，醒来后不仅其他进行中的异步调用可能推进过，客户端也可能发起过全新的 ADT 操作。

在评估并发程序是否满足“避免出错（Safe from bugs）”时，核心要守护两大系统性质：

- **安全性（Safety）**：并发程序是否始终满足其不变式与规格？（能否证明“坏事绝对不会发生”？）**竞态条件直接威胁安全性。**
- **活性（Liveness）**：程序能否持续推进并最终完成任务，而不至于在某个角落永久干等？（能否证明“好事最终一定会发生”？）**死锁直接威胁活性。**

在单线程协作式的 TypeScript/JavaScript 编程中，唯有对**交错边界**（哪里可能被打断）与**互斥区间**（哪里绝不能被打断）做严谨推演，才能同时守住并发软件的安全性与活性。

::: insight
合作式并发中最实用的审查规则是：不要跨 `await` 暂时破坏共享表示不变式。若必须等待外部事件，应先把状态转换为一个明确、合法的“等待中”状态，并保证成功、失败和取消路径都会兑现或拒绝相应 Promise。
:::
