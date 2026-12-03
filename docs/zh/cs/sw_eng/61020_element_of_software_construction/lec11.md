---
title: 递归数据类型
type: lecture
lecture: 11
tags: [recursive-data-type, immutable-list, recursion, algebraic-data-type]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/11-recursive-data-types/'
---
# Lec 11 递归数据类型（Recursive Data Types）

## TL;DR

- 递归数据类型（代数数据类型）由基本变体与递归引用自身的变体通过并集（`+`）构成，可以用有限的类型定义描述链表、树与逻辑公式等无限结构集合。
- 不可变链表 `ImList<Element> = Empty + Cons(first, rest)` 通过接口暴露抽象操作、两个协作变体类承载实现，并用哨兵对象 `Empty` 代替 `null`/`undefined` 以保证多态调用安全。
- 处理递归数据的函数通常镜像数据定义：在接口中声明操作，在每个变体类中分别给出基本情况与递归步骤的实现；应依赖接口抽象操作与动态分派，避免使用破坏可扩展性的 `instanceof`。
- 不可变递归结构支持安全的尾部共享，使回溯搜索无需手工撤销状态且天然适合并行化，并可通过良性副作用（如缓存 `size`）在不改变抽象值的前提下优化性能。

## 递归数据类型概述与学习目标

本讲探讨以递归方式定义的数据类型、如何为这类类型编写操作规格，以及如何实现它们。贯穿全讲的主要示例是**不可变链表（immutable lists）**。

完成本讲学习后，应当掌握：

- 理解递归数据类型的核心概念；
- 能够阅读和编写数据类型定义（data type definitions）；
- 理解并实现定义在递归数据类型上的操作函数；
- 理解不可变链表并掌握其标准操作；
- 掌握并遵循使用抽象数据类型编写程序的通用方法。

## 递归回顾

在引入同时具备“数据结构递归”和“计算过程递归”的递归数据类型之前，先简要回顾递归函数的基本概念：

- **递归（Recursion）**：由基本情况（base case）和递归步骤（recursive step）组成，常需要递归辅助函数。
- **递归与迭代（Recursion and Iteration）**：递归（函数调用自身）与迭代（循环）在表达重复计算上具有对偶性；常见的递归计算模式分为**链表型（list-like）**、**树型（tree-like）**和**图型（graph-like）**，其中链表型和树型在本讲尤为重要。

正如递归函数是用自身来定义的，**递归数据类型也是用自身来定义的**。我们同样需要基本情况和递归情况，只不过它们现在体现为抽象类型的不同具体变体（variants）。

::: example 阅读练习：递归调用追踪与典型缺陷
**练习 1（递归阶乘的基本情况次数）**：
```ts
function factorial(n: number): number {
    if (n === 0) {
        return 1; // base case
    } else {
        return n * factorial(n - 1); // recursive step
    }
}
```
调用 `factorial(3)` 时，基本情况 `return 1` 会执行多少次？
- **1 次**：调用链为 `factorial(3) → factorial(2) → factorial(1) → factorial(0)`，仅在 `n === 0` 时命中一次基本情况。

---

**练习 2（递归斐波那契的基本情况次数）**：
```ts
function fibonacci(n: number): number {
    if (n === 0 || n === 1) {
        return 1; // base cases
    } else {
        return fibonacci(n - 1) + fibonacci(n - 2); // recursive step
    }
}
```
调用 `fibonacci(3)` 时，基本情况 `return 1` 会执行多少次？
- **3 次**：`fibonacci(3)` 拆分为 `fibonacci(2) + fibonacci(1)`，其中 `fibonacci(1)` 命中 1 次基本情况，而 `fibonacci(2)` 继续拆分为 `fibonacci(1) + fibonacci(0)` 又命中 2 次基本情况，共计 3 次。

---

**练习 3（危险的递归 `maxArray`）**：
下面这段寻找数组最大值的递归代码存在哪些 Bug？
```ts
/**
 * @param array must be nonempty
 * @returns the maximum integer in array
 */
function maxArray(array: Array<number>): number {
  return maxOfRange(array, 0, array.length - 1);
}

// helper function -- finds the max of array[start]...array[end]
function maxOfRange(array: Array<number>, start: number, end: number): number {
  if (start === end) {
    const elem = array[start];
    array.splice(start, 1);
    return elem;
  } else {
    const midpoint = Math.floor((start + end + 1) / 2);
    return Math.max(maxOfRange(array, start, midpoint), maxOfRange(array, midpoint + 1, end));
  }
}
```
**解答与解析**：该实现同时犯了三类错误：
1. **递归步骤可能无法缩小为更小子问题**：当子数组只有两个元素（如 `start = 0, end = 1`）时，`midpoint = Math.floor((0 + 1 + 1) / 2) = 1`，于是第一路递归调用 `maxOfRange(array, 0, 1)`，与原问题完全相同；
2. **部分输入会导致无限递归**：任何长度 $\ge 2$ 的数组最终都会进入 `end === start + 1` 的状态并无限递归下去（同时另一路 `(midpoint + 1, end)` 即 `(2, 1)` 也会越过 `start === end`）；
3. **可变对象别名在递归调用间共享并发生破坏性修改**：基本情况中 `array.splice(start, 1)` 原地删除了数组元素，改变了共享数组的长度与后续元素下标。
（注：`maxOfRange` 并没有调用 `maxArray`，因此不存在相互递归导致的问题。）
:::

## 示例：不可变链表

我们从最经典的递归数据类型——**不可变链表（immutable list）**——开始。

不可变性的强大之处不仅在于它安全，还在于它允许**结构共享（sharing）**。共享能带来实实在在的性能收益：更少的内存占用、更少的拷贝开销。这里我们将看到一种与熟悉的数组列表或传统可变链表截然不同的列表表示方式。

定义一个不可变链表类型 `ImList<Element>`，它有四个基本操作：

| 操作签名 | 含义 |
|---|---|
| `empty: void → ImList` | 返回一个空链表 |
| `cons: Element × ImList → ImList` | 将元素添加到另一个链表的头部，返回新链表 |
| `first: ImList → Element` | 返回链表的第一个元素（要求链表非空） |
| `rest: ImList → ImList` | 返回除第一个元素外其余元素组成的链表（要求链表非空） |

这四个操作历史悠久，是早期表处理语言 Lisp 与 Scheme 的基石（在那里它们分别叫做 `nil`、`cons`、`car` 和 `cdr`）。在函数式编程中，`first` 和 `rest` 有时也被称为 `head` 和 `tail`。

在设计 TypeScript 类之前，先用方括号表示链表（如 `[1, 2, 3]`），把操作先写成普通函数形式来熟悉它们的含义：

```text
empty() → [ ]
cons(0, empty()) → [ 0 ]
cons(0, cons(1, cons(2, empty()))) → [ 0, 1, 2 ]

x = cons(0, cons(1, cons(2, empty()))) → [ 0, 1, 2 ]
first(x) → 0
rest(x) → [ 1, 2 ]

first(rest(x)) → 1
rest(rest(x)) → [ 2 ]
first(rest(rest(x))) → 2
rest(rest(rest(x))) → [ ]
```

`first`、`rest` 与 `cons` 之间的根本关系是：

```text
first(cons(x, y)) = x
rest(cons(x, y)) = y
```

`cons` 负责把元素与子链表拼接在一起，而 `first` 与 `rest` 负责将它们拆解开。

### TypeScript 中的不可变链表

在 TypeScript 中，我们用一个接口来定义这个 ADT：

```ts
// todo: empty() returning ImList<Element>
interface ImList<Element> {
    cons(first: Element): ImList<Element>;
    readonly first: Element;
    readonly rest: ImList<Element>;
}
```

这个接口声明了一个泛型类型 `ImList<Element>`，可以针对任意类型实例化（如 `ImList<number>`、`ImList<string>`）。编译器会在静态类型检查时将类型参数 `Element` 替换为实际元素类型。

接着编写两个实现该接口的具体类：

- `Empty`：表示 `empty()` 操作的结果（空链表）；
- `Cons`：表示 `cons()` 操作的结果（一个头元素与另一个链表拼接而成的非空链表）。

```ts
class Empty<Element> implements ImList<Element> {
  public constructor() {
  }
  public cons(first: Element): ImList<Element> {
    return new Cons<Element>(first, this);
  }
  public get first(): Element {
    throw new Error("unsupported operation");
  }
  public get rest(): ImList<Element> {
    throw new Error("unsupported operation");
  }
}
```

这里为 `first` 和 `rest` 使用了 **getter 属性**，使得在空链表上非法访问这两个属性时能快速失败（fail fast）。下面是 `Cons` 类：

```ts
class Cons<Element> implements ImList<Element> {
  public readonly first: Element;
  public readonly rest: ImList<Element>;

  public constructor(first: Element, rest: ImList<Element>) {
    this.first = first;
    this.rest = rest;
  }
  public cons(first: Element): ImList<Element> {
    return new Cons<Element>(first, this);
  }
}
```

现在 `cons`、`first`、`rest` 都有了，第四个操作 `empty` 放在哪里呢？

一种做法是让客户端直接调用 `new Empty()` 获取空链表，但这会破坏表示独立性——客户端被迫知道了具体类 `Empty`！更好的做法是定义一个独立的工厂函数：

```ts
function empty<Element>(): ImList<Element> {
  return new Empty<Element>();
}
```

下面的快照图与代码对照表展示了这几个操作的实际运行过程。首先，调用 `empty()` 创建空链表 `nil`：

![调用 empty() 创建不可变 Empty 空链表对象的快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec11-imlist-empty.svg)

连续应用 `.cons(2).cons(1).cons(0)` 后，得到包含三个元素的不可变链表 `x`：

![x 指向由三层 Cons 节点嵌套链接至 Empty 的不可变链表快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec11-imlist-x.svg)

当执行 `const y = x.rest.cons(4)` 时，`y` 与 `x` 安全地共享尾部子链表 `[1, 2]`：

![Empty 与 Cons 两种变体实现不可变链表及 x 与 y 共享子链表的快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20251020084047715.png)

| TypeScript 语法 | 函数式写法 | 结果 |
|---|---|---|
| `const nil: ImList<number> = empty();` | `nil = empty()` | `[ ]` |
| `nil.cons(0)` | `cons(0, nil)` | `[ 0 ]` |
| `nil.cons(2).cons(1).cons(0)` | `cons(0, cons(1, cons(2, nil)))` | `[ 0, 1, 2 ]` |
| `const x = nil.cons(2).cons(1).cons(0);` | `x = cons(0, cons(1, cons(2, nil)))` | `[ 0, 1, 2 ]` |
| `x.first` | `first(x)` | `0` |
| `x.rest` | `rest(x)` | `[ 1, 2 ]` |
| `x.rest.first` | `first(rest(x))` | `1` |
| `x.rest.rest` | `rest(rest(x))` | `[ 2 ]` |
| `x.rest.rest.first` | `first(rest(rest(x)))` | `2` |
| `x.rest.rest.rest` | `rest(rest(rest(x)))` | `[ ]` |
| `const y = x.rest.cons(4);` | `y = cons(4, rest(x))` | `[ 4, 1, 2 ]` |

这里最关键的观察点是**不可变链表带来的结构共享**：在最后一行中，`x` 与 `y` 共享了对子链表 `[1, 2]` 的内部表示。内存中只存在一份 `[1, 2]` 的副本，而 `x` 和 `y` 都指向它；因为链表是不可变的，这种别名共享完全安全。

### 两个类协作实现同一接口

在 `ImList` 中，`Empty` 和 `Cons` 这两个具体实现类需要相互协作才能共同实现该数据类型——二者缺一不可。

::: example 阅读练习：`Empty`、`Cons` 的 AF/RI 与链式 `cons` 顺序
**练习 1（`Empty` 的 AF 与 RI）**：
1. `Empty` 最好的抽象函数写法是 **`AF() = an empty list`**（`Empty` 没有任何表示字段，因此 `AF` 的参数列表为空）。
2. `Empty` 的表示不变式是 **`true`**（不存在字段约束；“this is empty”描述的是抽象语义而非 rep 字段）。

---

**练习 2（`Cons` 的 AF 与 RI）**：
1. `Cons` 恰当的抽象函数写法是 **`AF(first, rest) = a list where the first element is first and the remaining elements are rest`**（`AF(first, rest) = Cons` 只写了类名，`a non-empty list` 漏掉了字段如何映射，`a two-element list` 错误地把 `rest` 当成了第二个元素）。
2. `Cons` 的表示不变式是 **`true`**（`first: Element` 与 `rest: ImList<Element>` 的静态类型已保证结构合法，无需额外表示约束）。

---

**练习 3（链式调用 `cons` 的元素顺序）**：
```ts
const airports = empty().cons("SFO").cons("IAD").cons("BOS");
```
1. `airports.first` 的值是什么？ -> **`"BOS"`**（最后一次 `cons` 把 `"BOS"` 放到了链表头部，即 `["BOS", "IAD", "SFO"]`）。
2. `airports.rest.rest` 的值是什么？ -> **`[ "SFO" ]`（包含单一元素 `"SFO"` 的链表）**（`airports.rest` 是 `["IAD", "SFO"]`，再取 `.rest` 是链表 `["SFO"]`，而不是字符串 `"SFO"`）。
:::

### TypeScript 简写：参数属性

面向对象编程中经常出现把构造函数参数直接存入 rep 字段的模式，正如 `Cons` 中对 `first` 和 `rest` 所做的那样：

```ts
class Cons<Element> implements ImList<Element> {
  public readonly first: Element;
  public readonly rest: ImList<Element>;

  public constructor(first: Element, rest: ImList<Element>) {
    this.first = first;
    this.rest = rest;
  }
  public cons(first: Element): ImList<Element> {
    return new Cons<Element>(first, this);
  }
}
```

TypeScript 为这种常见写法提供了简写语法——**参数属性（parameter properties）**：在构造函数参数前加上 `public` / `private` / `readonly`，就会自动声明同名实例字段并完成赋值：

```ts
class Cons<Element> implements ImList<Element> {
  public constructor(
    public readonly first: Element,
    public readonly rest: ImList<Element>
  ) {
  }
  public cons(first: Element): ImList<Element> {
    return new Cons<Element>(first, this);
  }
}
```

同样的语法也适用于由构造函数参数直接初始化的 `private` 字段。但请务必牢记把构造参数直接放进 rep 的风险（如表示暴露），谨慎使用这一简写！

::: example 阅读练习：参数属性与防御性拷贝漏洞
**练习 1（`public readonly` 暴露可变对象）**：
```ts
/** Represents an immutable forum post. */
class Post {
  public constructor(
    public readonly author: string,
    public readonly text: string,
    public readonly timestamp: Date
  ) {}
}
```
给定 `post: Post`，客户端如何破坏 `post` 的不可变性？
- `post.author = "Anonymous"`：无法通过编译（`readonly` 禁止重赋值）。
- `post.text.toUpperCase()`：无害（`string` 不可变，返回新字符串）。
- **`post.timestamp.setFullYear(2037)`**：**会破坏不可变性！** `Date` 是可变类型，`readonly` 只保护引用本身不被重新指向，并不能阻止客户端通过该引用调用 `Date` 的修改器改变年份。

---

**练习 2（只保护输出、未保护输入的半截防御性拷贝）**：
```ts
class Post {
  private readonly _timestamp: Date;

  public constructor(
    public readonly author: string,
    public readonly text: string,
    timestamp: Date
  ) {
    this._timestamp = timestamp;
  }
  public get timestamp(): Date {
    return new Date(this._timestamp);
  }
}

const timestamp = new Date();
const post = new Post("6.102", "SFB, RFC, ETU", timestamp);
```
此时还能通过哪种方式修改 `post`？
- `post.author = "Anonymous"`：不可（`readonly`）。
- `post.timestamp.setFullYear(2037)`：不会改掉 `post`（getter 返回了防御性副本 `new Date(this._timestamp)`）。
- **`timestamp.setFullYear(2037)`**：**仍然能修改 `post`！** 因为构造函数直接保存了客户端传入的 `timestamp` 引用，未在构造时做防御性拷贝 `new Date(timestamp)`。
:::

## 递归数据类型定义

抽象数据类型 `ImList` 及其两个具体类 `Empty` 和 `Cons` 共同构成了一个**递归数据类型**。`Cons` 是 `ImList` 的一种实现，但它在自己的内部表示（`rest` 字段）中又使用了 `ImList`，因此它递归地依赖 `ImList` 自身来实现其契约。

为了让这一结构关系一目了然，我们写出它的**数据类型定义（data type definition）**：

```text
ImList<Element> = Empty + Cons(first: Element, rest: ImList<Element>)
```

这是将 `ImList` 定义为一个值集合的递归式定义。等号右侧的 `Empty` 和 `Cons(...)` 各自代表以不同方式构造出的值集合，这里重载 `+` 号表示**集合的并集（set union）**。

其高层含义是：`ImList` 集合中的每个值有两种表示方式——要么是一个没有字段的 `Empty` 对象，要么是一个包含元素 `first` 和列表 `rest`（本身也是 `ImList`）的 `Cons` 对象。

更准确地读作：`ImList<Element>` 是一个泛型类型；对于任意类型 `Element`，集合 `ImList<Element>` 由所有表示为 `Empty` 对象或 `Cons` 对象的值组成，其中 `Cons` 对象包含类型为 `Element` 的字段 `first` 和类型为 `ImList<Element>` 的字段 `rest`。

用这种数据类型定义，我们可以把任何具体的 `ImList` 值写成一个构造项表达式，例如列表 `[0, 1, 2]` 可以写作：

```text
Cons(0, Cons(1, Cons(2, Empty)))
```

从基本情况 `Empty` 出发，不断递归地应用 `Cons`，就能构造出由无限多个 `ImList` 值组成的集合。例如对于 `ImList<boolean>`：

| 构造阶段 | 对应集合成员 |
|---|---|
| 基本情况 | `= Empty` |
| 第 1 次递归应用 | `+ Cons(true, Empty)`<br>`+ Cons(false, Empty)` |
| 第 2 次递归应用 | `+ Cons(true, Cons(true, Empty))`<br>`+ Cons(true, Cons(false, Empty))`<br>`+ Cons(false, Cons(true, Empty))`<br>`+ Cons(false, Cons(false, Empty))` |
| 第 3 次及以后 | `+ Cons(true, ...)`、`+ Cons(false, ...)` 等无穷展开 |

::: definition 递归数据类型定义（代数数据类型）
形式上，一个数据类型定义包含：
1. 左侧的抽象数据类型名（正在定义的类型）；
2. 右侧的表示（具体数据结构），由多个**变体（variants）**通过并集运算符 `+` 连接而成；
3. 每个变体写作 `类名(字段名: 字段类型, ...)`，可包含零个或多个字段。

如果在右侧某个变体的字段类型中再次出现了左侧的抽象类型名，该定义就是一个**递归数据类型（recursive data type）**。
:::

另一个典型例子是二叉树：

```text
BinaryTree<Element> = Empty + Node(e: Element, left: BinaryTree<Element>, right: BinaryTree<Element>)
```

`BinaryTree` 类型的值要么是 `Empty`，要么是包含元素 `e` 与左右子树 `left`、`right` 的 `Node`。

这种定义方式在函数式编程中称为**代数数据类型（Algebraic Data Type, ADT）**。虽然 Haskell、ML 等函数式语言语法不同，但核心思想完全一致：类型是若干变体的联合，其中部分变体递归地引用类型自身。在 TypeScript、Python、Java 等面向对象语言中，我们用接口和类来实现这种结构，并应当在变体类前以注释记录其数据类型定义：

```ts
interface ImList<Element> {
    // ...
}

// Data type definition:
//   ImList<Element> = Empty + Cons(first: Element, rest: ImList<Element>)

class Empty<Element> implements ImList<Element> {
    // ...
}

class Cons<Element> implements ImList<Element> {
    // ...
}
```

::: example 阅读练习：读懂与构造数据类型定义
**练习 1（`Geology` 实例中的数值个数）**：
```text
Geology = Core(a: number, b: number, c: number, d: number)
          + Planet(core: Core, a: number, b: number, c: number, d: number)
          + System(geology: Geology, a: number, b: number)
```
持有某个 `Geology` 对象引用时，其内部表示可能包含选项 `[1, 2, 3, 4, 6, 8, 10, 12]` 中的多少个数字？
- **`4, 6, 8, 10, 12`**：`Core` 含 4 个；`Planet` 含 `Core(4) + 4 = 8` 个；每次套一层 `System` 会再增加 2 个，因此所有形如 $4 + 2k\ (k \ge 0)$ 的个数均可构造（1、2、3 不可构造）。

---

**练习 2（辨析五种数据类型定义）**：
```text
T = A(x: number) + B(a1: A, a2: A)
U = D(x: number, y: number)
V = F(z: number, v: V) + G(z: number, v: V)
W = K(n: number) + L(n: number, m: W)
X = M + N(here: number, there: X)
```
1. **哪些不可变类型能够表示一对数字（2 个数）？**
   - **`T`、`U`、`W`、`X`**：`T` 可用 `B(A(1), A(2))`；`U` 可用 `D(1, 2)`；`W` 可用 `L(1, K(2))`；`X` 可用 `N(1, N(2, M))`。而 `V` 无法表示任何值。
2. **哪些数据类型是递归的？**
   - **`V`、`W`、`X`**：它们的右侧变体字段类型中引用了自身抽象类型名。（注意 `T` 的 `B` 引用的是变体 `A` 而不是 `T` 本身，因此 `T` 不是递归数据类型。）
3. **`V` 存在什么问题？**
   - **我们根本无法构造出 `V` 的任何实例**：`V` 缺少不需要 `V` 作为字段的基本变体（base case），陷入鸡生蛋蛋生鸡的无限依赖。
4. **若想把 `W` 当作链表，与等价于 `ImList<number>` 的 `X` 相比有什么缺陷？**
   - **我们无法构造出包含零个数字的 `W`**：`W` 的基本情况 `K(n: number)` 至少携带 1 个数字，无法表示空列表。

---

**练习 3（编写 `Optional<Element>` 的数据类型定义）**：
仿照 `ImList<Element>` 的格式，写出表示“可能存在或缺失一个 `Element` 值”的不可变 `Optional<Element>` 的数据类型定义：
```text
Optional<Element> = Empty + Present(value: Element)
```
（等价变体名如 `None + Some(value: Element)` 同样正确。）
:::

## 递归数据类型上的函数

把数据类型看作由具体变体构成的递归定义，不仅能自然处理链表、树等无穷或递归结构，还为我们**编写该数据类型上的操作**提供了直接蓝图：**每个变体对应函数的一个分支**。

首先对照看看数据类型定义与 TypeScript 接口、具体变体类之间的一一映射：

| 数据类型定义 | 对应的 TypeScript 代码 |
|---|---|
| `ImList<Element>` | `interface ImList<Element> { ... }` |
| `= Empty` | `class Empty<Element> implements ImList<Element> { public constructor() { } }` |
| `+ Cons(first: Element, rest: ImList<Element>)` | `class Cons<Element> implements ImList<Element> { ... }` |

现在添加一个新的链表操作——求链表长度 `size: ImList → number`，并通过对每个变体分别定义来完整描述它的语义：

```text
size(Empty) = 0
size(Cons(first: Element, rest: ImList)) = 1 + size(rest)
```

这是一个递归函数。在具体链表上求值就像一连串归约步骤：

```text
size(Cons(0, Cons(1, Empty)))
   = 1 + size(Cons(1, Empty))
   = 1 + (1 + size(Empty))
   = 1 + (1 + 0)
   = 1 + 1
   = 2
```

把这两个变体情况直接翻译为 `ImList`、`Empty` 和 `Cons` 的 TypeScript 代码：

```ts
interface ImList<Element> {
    // ...
    readonly size: number;
}

class Empty<Element> implements ImList<Element> {
    // ...
    public readonly size = 0;
}

class Cons<Element> implements ImList<Element> {
    // ...
    public get size(): number { return 1 + this.rest.size; }
}
```

这种实现递归数据类型操作的模式——**在抽象数据类型接口中声明操作，并在每个具体变体类中（递归地）实现该操作**——是一种极其常见且实用的设计模式（有时被称为“解释器模式 interpreter pattern”）。

::: insight
递归函数最稳妥的设计起点是数据定义本身：基本变体对应终止分支，递归变体只处理当前一层并把更小子结构交给递归调用。若函数分支与数据变体无法一一对应，往往意味着类型定义或操作职责还不够清晰。
:::

再看几个定义在 `ImList` 上的常见操作，它们全部严格遵循“基本变体直接给出结果、递归变体拆解 `first` 与 `rest` 并向下递归”的同一模式：

1. **判空 `isEmpty`**：无需访问元素，仅根据当前变体种类返回布尔值：
   ```text
   isEmpty : ImList → boolean
     isEmpty(Empty) = true
     isEmpty(Cons(first: Element, rest: ImList)) = false
   ```
2. **成员查找 `contains`**：空链表不包含任何元素；非空链表则检查头部是否相等，否则递归查找 `rest`：
   ```text
   contains : ImList × Element → boolean
     contains(Empty, e: Element) = false
     contains(Cons(first: Element, rest: ImList), e: Element) = (first = e) or contains(rest, e)
   ```
3. **按下标取值 `get`**：若索引 `n` 为 `0` 则返回当前头部 `first`，否则以 `n - 1` 向 `rest` 递归推进；若提前触及 `Empty` 则返回 `undefined`：
   ```text
   get : ImList × number → Element
     get(Empty, n: number) = undefined
     get(Cons(first: Element, rest: ImList), n: number) = if n = 0 then first else get(rest, n - 1)
   ```
4. **链表拼接 `concat`**：空链表与 `that` 拼接直接返回 `that`；非空链表则先递归拼接 `rest` 与 `that`，再将 `first` 挂回头部：
   ```text
   concat : ImList × ImList → ImList
     concat(Empty, that: ImList) = that
     concat(Cons(first: Element, rest: ImList), that: ImList) = cons(first, concat(rest, that))
   ```
5. **链表反转 `reverse`**：空链表反转仍是空链表；非空链表先反转 `rest`，再把单元素链表 `cons(first, empty())` 拼接到末尾：
   ```text
   reverse : ImList → ImList
     reverse(Empty) = empty()
     reverse(Cons(first: Element, rest: ImList)) = concat(reverse(rest), cons(first, empty()))
   ```

注意，对于 `reverse`，直接照搬上述递归定义在 TypeScript 中会得到平方时间复杂度 $O(n^2)$ 的低效实现（每次都调用线性耗时的 `concat`）；在实际工程中，如有需要可以改写为带累加器的线性辅助函数。

::: example 阅读练习：在接口与变体类中实现 `isEmpty()` 与 `concat()`
**练习 1（实现 `ImList.isEmpty()`）**：
```ts
interface ImList<Element> {
    // ...
    /** @returns true iff this list is empty */
    isEmpty(): boolean;
}

class Empty<Element> implements ImList<Element> {
    // ...
    public isEmpty(): boolean {
        return true;
    }
}

class Cons<Element> implements ImList<Element> {
    private readonly first: Element;
    private readonly rest: ImList<Element>;
    // ...
    public isEmpty(): boolean {
        return false;
    }
}
```
解析：`Empty` 永远返回 `true`，`Cons` 永远返回 `false`，直接对应 `isEmpty` 的两个变体定义。

---

**练习 2（实现 `ImList.concat()`）**：
```ts
interface ImList<Element> {
    // ...
    /**
     * @param that list to concatenate to this list
     * @returns list with the elements of this followed by the elements of that
     */
    concat(that: ImList<Element>): ImList<Element>;
}

class Empty<Element> implements ImList<Element> {
    // ...
    public concat(that: ImList<Element>): ImList<Element> {
        return that;
    }
}

class Cons<Element> implements ImList<Element> {
    private readonly first: Element;
    private readonly rest: ImList<Element>;
    // ...
    public concat(that: ImList<Element>): ImList<Element> {
        return new Cons(this.first, this.rest.concat(that));
        // 等价写法：return this.rest.concat(that).cons(this.first);
    }
}
```
解析：在 `Empty` 上拼接 `that` 直接返回 `that`；在 `Cons` 上先递归拼接 `this.rest.concat(that)`，再把 `this.first` 放到头部——既可以直接构造 `new Cons(...)`，也可以调用不可变链表自身的 `.cons(this.first)` 方法。
:::

### 调优内部表示（良性副作用）

获取链表长度是非常高频的操作。目前我们对 `size` 的实现耗时 $O(n)$（与链表长度呈线性关系）。通过稍微调整链表的内部表示，首次计算时缓存长度，之后再次查询就只需要 $O(1)$ 常数时间：

```ts
class Cons<Element> implements ImList<Element> {
    private readonly first: Element;
    private readonly rest: ImList<Element>;
    private cachedSize: number | undefined = undefined;
    // rep invariant:
    //   cachedSize is either a positive integer, equal to 1 + the number of Element instances
    //   found in this.rest, or undefined

    // ...
    public get size(): number {
        if (this.cachedSize === undefined) this.cachedSize = 1 + this.rest.size;
        return this.cachedSize;
    }
}
```

这里出现了一个有趣的现象：**这是一个不可变数据类型，但它却拥有可变的内部表示！** 它修改了自己的 `cachedSize` 字段，用于缓存昂贵计算的结果：首次读取 `size` 时若 `cachedSize` 仍为 `undefined`，就递归计算 `1 + this.rest.size` 并写回缓存；之后每次再访问 `size` 时直接返回 `cachedSize`，在 $O(1)$ 时间内完成查询。这就是**良性副作用（benevolent side-effect）**的典型例子——内部状态发生了变化，但对象所代表的抽象值完全不变，且表示不变式始终约束着 `cachedSize` 必须与实际元素数量一致，因此对客户端而言该类型依然是完全不可变的。

## 重温表示独立性与表示暴露

我们的 TypeScript `ImList` 实现是否依然保持着表示独立性？我们已经把 `Empty` 构造函数隐藏在工厂函数 `empty()` 背后，客户端也永远无需直接调用 `Empty` 或 `Cons` 的构造函数。

我们在更改内部实现上拥有极大的自由度——事实上上面刚刚给 `Cons` 加入了 `cachedSize` 字段；我们甚至可以在内部加一个数组来加速 `get()`（虽然会消耗更多空间），完全可以自由做这些权衡。

像 `isEmpty` 这样的操作是否暴露了具体变体而破坏表示独立性呢？**并没有！** 因为 `isEmpty` 的规格绝不是“当且仅当 `this` 是 `Empty` 类实例时返回 `true`”，而是像任何 ADT 操作一样**抽象地规格化**：“当且仅当该链表不含任何元素时返回 `true`”。无论是 `Empty + Cons` 递归实现、数组底层实现还是其他实现，都能满足这份抽象规格。

> 编写任何 ADT 时，它的规格都绝对不能提及 rep。递归 ADT 的具体变体就是它的 rep，因此规格中不能出现变体名称。

最后，`Cons.rest` 直接返回指向内部子链表的引用，这会造成表示暴露吗？客户端会不会不小心往剩余链表里塞入新元素，进而同时破坏 `Cons` 的不可变性和 `cachedSize` 不变式？答案是**不会有表示暴露风险**，因为内部子链表本身是不可变的，没有任何客户端能改变它的内容或破坏 `Cons` 的表示不变式。

## `null` vs. 哨兵对象 `Empty`

有人可能会想干脆删掉 `Empty` 类，直接用 `null` 或 `undefined` 来表示空链表。**请务必抵制这种诱惑！**

使用专门的对象（而非空引用）来标记数据结构的基本情况或终点，是一种被称为**哨兵对象（sentinel objects）**的设计模式。哨兵对象的巨大优势在于它本身就是该数据类型的一个合法对象，可以直接在上面调用所有操作方法——比如哪怕是空链表也可以直接写 `n = list.size`。如果改用 `null` 或 `undefined` 表示空链表，代码中就会充斥着这类杂乱、掩盖意图且极易遗漏的检查：

```ts
if (list !== null) n = list.size;
```

相比之下，使用哨兵对象只需要简洁得多的一行：

```ts
n = list.size;
```

即便 `list` 指向 `Empty` 对象，它也始终安全有效。把 `null` 挡在你的数据结构之外，编程生活会轻松得多。

## 静态类型 vs. 动态类型

既然开始大量使用接口和类，有必要再次明确 TypeScript（以及所有静态类型检查的面向对象语言）中类型检查的运作方式。

类型检查存在两个截然不同的世界：**程序运行前的编译期（compile time）**与**程序执行时的运行期（run time）**，这在讨论动态分派时已经见过：

- **静态类型（Static type）**，也称声明类型或编译期类型：在编译期，每个**变量**（以及表达式）都拥有一个静态类型，由类型标注显式声明或由初始化表达式推断得出。编译器利用变量的静态类型推断程序中每个表达式的静态类型。例如声明 `s: string` 后，`s`、`s[0]` 的静态类型为 `string`，`s.length` 为 `number`；在 `let n = 5` 中，`n` 的静态类型被推断为 `number`。
- **动态类型（Dynamic type）**，也称实际类型或运行时类型：在运行期，内存中的每个**对象**都拥有一个动态类型，由创建该对象的构造函数赋予。例如 `new Empty()` 创建出的对象动态类型是 `Empty`；而 `new ImList()` 是被禁止的，因为 `ImList` 是接口，没有自己的运行时对象实例和构造函数。

简言之：**编译期的变量拥有静态类型，运行期的对象拥有动态类型。**

::: example 阅读练习：辨析静态类型与动态类型
**练习 1（基本概念辨析）**：
```ts
const hello = "Hello";
```
1. 变量 `hello` 的静态类型是什么？ -> **`string`**（由字面量推断）。
2. 变量 `hello` 的动态类型是什么？ -> **无效问题（invalid question）**（变量只有静态类型，没有动态类型）。
3. `hello` 所引用对象的静态类型是什么？ -> **无效问题（invalid question）**（运行时对象只有动态类型，没有静态类型）。
4. `hello` 所引用对象的动态类型是什么？ -> **`string`**。

---

**练习 2（可变集合 vs. 不可变链表）**：
```ts
const words1: Array<string> = [];
words1.push("hello");

const words2: ImList<string> = empty();
words2.cons("hello");
```
1. 变量 `words1` 的静态类型是 **`Array`**（`Array<string>`）。
2. 代码执行结束时，`words1` 所引用对象的动态类型是 **`Array`**（`push` 原地修改数组）。
3. 变量 `words2` 的静态类型是 **`ImList`**（`ImList<string>`）。
4. 代码执行结束时，`words2` 所引用对象的动态类型是 **`Empty`**！（注意陷阱：`words2.cons("hello")` 创建了一个新的 `Cons` 对象但没有赋值给任何变量，`words2` 本身依然指向原来的 `Empty` 空链表对象！）
:::

## 避免动态类型检查（`instanceof`）

动态分派让我们能够根据 `this` 的动态类型执行不同分支的代码——当客户端调用递归类型的操作时，对应变体的实现就会自动运行。

然而在实现算法时，人很容易产生去直接检查对象运行时类型的冲动。**这是一个坏主意，是一种很快会把代码拖入泥潭的反模式（anti-pattern）。**

例如，假设要实现返回非空链表最后一个元素的操作 `last: ImList → Element`：

```ts
class Cons<Element> implements ImList<Element> {
    // ...
    public last(): Element {
        if (this.rest instanceof Empty) { return this.first; } // 千万不要这样写！
        return this.rest.last();
    }
}
```

`instanceof` 运算符测试一个对象是否是某个特定类/类型的实例，属于**动态类型检查**。它既不如静态类型检查安全（less safe from bugs），也更不利于修改（less ready for change）。根本原因在于未来可能会有新的变体加入该类型。对于接口中定义的实例方法（如 `first`、`rest`），如果新增了变体却漏掉实现，编译器会立即通过静态检查报错；而用 `instanceof` 写的逻辑，编译器完全无法帮你找出哪些地方需要针对新变体修改，其中某些分支甚至会悄无声息地返回错误结果。

举例来说，假设后来有人引入了采用**包装器（wrapper / decorator）模式**的 `CachingList` 变体来缓存昂贵操作（如 `size`）的结果：

```ts
class CachingList<Element> implements ImList<Element> {
    private readonly wrappedList: ImList<Element>;
    private readonly cachedSize: number;
    // rep invariant:
    //   cachedSize === wrappedList.size

    // ... constructor and other operations omitted

    public get first(): Element {
      return this.wrappedList.first;
    }
    public get rest(): ImList<Element> {
      return this.wrappedList.rest;
    }
    public get size(): number {
      return this.cachedSize;
    }
}
```

一旦系统中加入了 `CachingList`，空链表就有了不止一种表示方式：既可能是 `Empty` 实例，也可能是包裹着 `Empty` 的 `CachingList` 实例！于是所有假设“只有 `Cons` 和 `Empty` 两种链表”的 `instanceof` 检查都会在没有任何静态报错的情况下全部失效。**不要使用 `instanceof`。**

那么该如何正确实现 `ImList.last()` 呢？每当觉得 `instanceof` 很诱人时，退一步重新审视问题：`Cons` 在判断自己的 `first` 是否就是最后一个元素时，并不关心 `rest` 的内部表示是什么，只关心 `rest` 的**抽象值**。如果当前接口操作不够用，我们完全可以为类型增加更有表达力的抽象操作：

::: example 阅读练习：用抽象操作替代 `instanceof` 实现 `last()`
1. 在前文提到的 `ImList` 扩展操作（`size`、`isEmpty()`、`contains(..)`、`get(..)`、`concat(..)`、`reverse()`）中，哪些可以作为辅助操作来无 `instanceof` 地实现 `last()`？
   - **`size`**（判断 `this.rest.size === 0`）、**`isEmpty()`**（判断 `this.rest.isEmpty()`）是最直接清晰的辅助操作；（`get(this.size - 1)` 需依赖 `size`，`reverse().first` 也可行但构造了整条反转链表开销过大；`contains` 和 `concat` 无法判断末尾位置）。
2. 若选用 `size`，下面 `Cons.last()` 中的条件应填什么？
   ```ts
   class Cons<Element> implements ImList<Element> {
       // ...
       public last(): Element {
           if (this.rest.size === 0) { return this.first; }
           return this.rest.last();
       }
   }
   ```
   - 答案：**`this.rest.size === 0`**。这样即使以后加入 `CachingList` 等新变体，`last()` 依然完全正确。
:::

## 递归类型的相等性实现

几乎唯一一处使用 `instanceof` 可能是“最不坏选择”的场景，是为不可变类型定义 `equalValue()` 操作。

在 [Lec 9 相等性](./lec9.md) 中为不可变 TypeScript 类型定义 `equalValue(..)` 时，我们要求参数 `that` 的类型与 `this` 匹配。但对于包含多个具体变体的递归类型 `ImList`，客户端只知道接口 `ImList`——我们无法只在 `Empty` 中接收 `Empty`、只在 `Cons` 中接收 `Cons`，而必须在 `ImList` 接口中统一声明 `equalValue(that: ImList<Element>): boolean`。

此时有两种实现选择：

1. **完全通过抽象观察者实现（不依赖 `instanceof`）**：如果接口已经提供了 `size` 和 `get(..)`，就可以不碰具体变体直接比较：

   ```ts
   interface ImList<Element> {
       // ... includes size and get(..) ...
       equalValue(that: ImList<Element>): boolean;
   }
   class Empty<Element> implements ImList<Element> {
       public equalValue(that: ImList<Element>): boolean {
           return that.size === 0;
       }
   }
   class Cons<Element> implements ImList<Element> {
       public equalValue(that: ImList<Element>): boolean {
           if (this.size !== that.size) { return false; }
           for (let ii = 0; ii < this.size; ii++) {
               if (this.get(ii) !== that.get(ii)) { return false; }
           }
           return true;
       }
   }
   ```

   这种方式写起来略显笨拙（且如果 `get` 为线性复杂度，整体为 $O(n^2)$），但它严格停留在抽象屏障之上，只要所依赖的操作经过充分测试就非常安全，也不会在未来新增替代表示（如 `CachingList`）时失效。

2. **检查运行时类型（使用 `instanceof`）**：如果更看重结构对称性与递归效率，也可以像下面这样直接在 `Empty` 和 `Cons` 中分别检查 `that` 的运行时具体类型，再逐元素递归比对：

   ```ts
   interface ImList<Element> {
       // ...
       equalValue(that: ImList<Element>): boolean;
   }
   class Empty<Element> implements ImList<Element> {
       public equalValue(that: ImList<Element>): boolean {
           return that instanceof Empty;
       }
   }
   class Cons<Element> implements ImList<Element> {
       public equalValue(that: ImList<Element>): boolean {
           if (!(that instanceof Cons)) { return false; }
           return this.first === that.first && this.rest.equalValue(that.rest);
       }
   }
   ```

   这种方式带有运行时类型检查的风险，但代码优雅、结构与数据定义一一镜像（易于理解），也比线性下标遍历更自然。但请注意：这种实现隐含假设了“每个抽象列表值只对应唯一一种变体结构表示”（一旦出现像 `CachingList` 这样的替代表示，直接写死 `instanceof Empty` / `instanceof Cons` 就会出错，必须正确处理替代表示）。

## 另一示例：布尔逻辑公式

计算机科学中另一类极为有用的递归数据类型是**布尔逻辑公式（Boolean formulas）**。例如下面这个命题逻辑公式：

$$(P \lor Q) \land (\neg P \lor R)$$

含义是“$P$ 或 $Q$ 至少有一个为真，且 $P$ 为假或 $R$ 为真”。我们可以给出能够表示所有命题逻辑公式的数据类型定义：

```text
Formula = Variable(name: string)
          + Not(formula: Formula)
          + And(left: Formula, right: Formula)
          + Or(left: Formula, right: Formula)
```

按照这个定义，$(P \lor Q) \land (\neg P \lor R)$ 可以表示为：

```text
And( Or(Variable("P"), Variable("Q")),
     Or(Not(Variable("P")), Variable("R")) )
```

::: example 阅读练习：布尔公式的递归操作与不可变集合 `ImSet`
**练习 1（缩窄 `Not` 变体的反例）**：
Ben 提议把 `Not(formula: Formula)` 改为只能对单个变量取反的 `Not(var: Variable)`，Alyssa 反对。下面哪些公式可以作为反例（新定义无法表示）？
- $(P \lor Q) \land (\neg P \lor R)$ -> 可表示（$\neg$ 只作用于变量 $P$）
- $(P \lor Q) \land (P \lor \neg R)$ -> 可表示
- $(P \lor Q) \land (\neg P \lor \neg R)$ -> 可表示
- **$(P \lor Q) \land \neg(P \lor R)$** -> **反例**（$\neg$ 作用于复合公式 $P \lor R$）
- **$\neg((P \lor Q) \land (P \lor R))$** -> **反例**（$\neg$ 作用于整个复合合取式）

---

**练习 2（提取公式中的变量集合 `variables`）**：
给定不可变集合 `ImSet<Element>` 的三个操作 `emptySet`、`setAdd` 和 `setUnion`，补全 `variables : Formula → ImSet<string>` 的递归定义：
```text
variables(Variable(x))   = setAdd(x, emptySet())
variables(Not(f))        = variables(f)
variables(And(f1, f2))   = setUnion(variables(f1), variables(f2))
variables(Or(f1, f2))    = setUnion(variables(f1), variables(f2))
```

---

**练习 3（用 `ImList` 实现不可变集合 `ImSet`）**：
令 `ImSet<Element> = ImList<Element>`，利用 `ImList` 的 `empty`、`cons`、`size`、`contains` 等操作补全 `setAdd` 与 `setUnion`（保持无重复元素）：
```text
emptySet() = empty()
setSize    = size

setAdd(elt, set) =
    if contains(set, elt)
    then set
    else cons(elt, set)

setUnion(Empty, set2) = set2
setUnion(Cons(first, rest), set2) =
    if contains(set2, first)
    then setUnion(rest, set2)
    else cons(first, setUnion(rest, set2))
```
解析：若 `first` 已在 `set2` 中，跳过 `first` 直接递归求 `setUnion(rest, set2)`（既缩小了第一参数规模使其趋近 `Empty`，又避免了重复元素）；若不在，则将 `first` 加入 `setUnion(rest, set2)` 的头部。
:::

布尔公式的一个核心应用是**可满足性判定（SAT）**——判断是否存在一组对变量的真/假赋值使整个公式求值为 `true`。一个简单但较慢的算法步骤如下：

1. 使用上面实现的 `variables` 操作从公式中提取全部变量名；
2. 枚举这些变量的所有真/假赋值组合（可用 `ImList` 或不可变映射实现表示变量绑定环境的 `Environment`）；
3. 用递归操作 `evaluate : Formula × Environment → boolean` 在每个环境下求值公式；
4. 返回第一个使公式为 `true` 的环境，若全部失败则判定不可满足。

对 SAT 求解器熟悉的读者会立刻指出，利用**回溯搜索（backtracking）**存在快得多的算法。我们的递归数据类型能够很好地支持回溯吗？下一节就会看到，不仅支持，而且契合得非常好！

## 不可变性与回溯搜索

我们以不可变链表开启了本讲，它允许不同链表实例之间共享大量结构——不过是一种特定方式的共享：**只有链表的尾部可以被共享**。如果两个列表开头相同但中间分叉，它们就必须各自单独存储。

事实证明，**回溯搜索（backtracking search）**正是这类链表的绝佳应用场景。在一个解空间（例如布尔变量赋值空间）中的搜索过程，通常是连续做出一个个选择，一旦发现某条路径走入死胡同，就回退到上一步尝试另一条分支。

可变数据结构通常并不适合做回溯：如果你用一个可变的 `Map` 来记录当前正在尝试的变量绑定，每当回溯一步时，就必须小心翼翼地撤销之前所做的修改，既繁琐又极易出错。相比之下，使用不可变数据结构时，回溯只需把当前步的新对象直接丢弃即可！

但如果一个不可变数据结构**不支持共享**，效果也不理想：以可满足性搜索为例，你需要沿途保留之前每一步的环境以便回退，如果每走一步都要完整拷贝整份环境，空间复杂度就会膨胀到平方级。

而**不可变链表**恰好兼具两者优势：路径上每向前迈出一步，只需在链表头部新增一个绑定，即可与前一步共享全部已有信息；当需要回溯时，只需放弃当前步的状态引用——而前一步的引用依然完好无损地留在那里。

此外，基于不可变数据结构的搜索**天然可以并行化**：你可以直接把不同的分支路径交给多个处理器同时探索，完全不必担心它们会踩坏同一份共享可变状态。这一点将在后续并发编程章节进一步展开。

## 不可变性与性能权衡

既然讨论到了不可变类型，这里正好澄清一个常见的性能误区：人们常常为了性能优化而放弃不可变性改用可变类型，但认为“可变类型一定比不可变类型更高效”是不准确的。

真正决定性能的关键问题在于：**有多少结构可以共享，又有多少数据必须拷贝**。

- 当一个值需要被程序的许多不同部分共享时，不可变值可以零成本安全共享；而可变值在同一场景下不得不反复进行防御性拷贝，反而耗费大量时间与空间。
- 相反，如果一个值需要被高频地小幅局部编辑，可变值往往更高效，因为它不需要每次编辑都复制整份结构。
- 即便不可变值需要频繁编辑，也可以通过精巧的内部共享大幅削减拷贝成本：比如对一条长达百万字符的不可变字符串在中间修改一个字符，看似需要复制其余全部字符，但聪明的实现可以在内部共享编辑点前后未变动的字符片段（类似第 6 讲中讨论的不同内部表示），既返回了新的不可变字符串，又只占用了极少额外内存。

Git 的对象图（object graph）是结构共享的又一典范：正因为提交对象（commit）是不可变的，其他提交才能放心地引用父提交，绝不用担心父提交被中途改写而破坏历史。Dropbox 底层存储系统 Magic Pocket 也将不可变性作为核心设计要求之一。

## 总结与三大软件目标

除了递归数据类型这一核心理念，本讲还建立了三个紧密关联的工具：

- **数据类型定义**：一种强有力地刻画抽象数据类型（尤其是递归类型）的形式化写法；
- **递归数据类型上的操作**：声明在抽象接口中，按每个具体变体一个分支来实现；
- **不可变链表**：作为递归数据类型与结构共享的经典范例，并与解析树和后续的 [Lec 12 文法与解析](./lec12.md) 直接相连。

回到软件构造的三大核心目标：观察 `ImList` 中 `size` 的定义与实现，代码几乎就是数学定义的直接翻译，只是加上了满足编译器静态检查的语法外壳；`isEmpty`、`contains`、`concat` 等方法也是如此——简洁、可读且**不易出错（Safe from bugs）**、**易于理解（Easy to understand）**。只要我们用心规格化操作、杜绝表示暴露并保持表示独立性，代码也同样**便于修改（Ready for change）**：不同客户端可以放心复用该数据类型，而实现者也能在不破坏客户端的前提下自由升级内部表示（例如缓存长度或引入新变体）。
