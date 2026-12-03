---
title: 抽象函数与表示不变式
type: lecture
lecture: 7
tags: [抽象函数, 表示不变式, 表示暴露, 不可变性, 抽象数据类型]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/07-abstraction-functions-rep-invariants/'
---
# Lec 7 抽象函数与表示不变式（Abstraction Functions & Rep Invariants）

## TL;DR

- 表示不变式（RI）规定哪些内部表示值合法，抽象函数（AF）将合法表示映射为客户端可见的抽象值；二者共同精确定义类如何实现 ADT。
- 表示暴露会让客户端绕过 ADT 操作直接修改内部状态并破坏不变式，应通过 `private`/`readonly`、不可变类型和防御性拷贝加以阻断。
- 创建者与生成者必须建立不变式，修改者、观察者与生成者必须保持不变式；在操作边界调用 `checkRep()` 能在运行时尽早暴露数据结构损坏。
- 不可变 ADT 允许在保持抽象值不变的前提下修改内部表示（仁慈的副作用），而将业务约束编码进 ADT 不变式可大幅简化外围函数的调用前置条件。

## 核心概念与学习目标

本讲在 [Lec 6 抽象数据类型](./lec6.md) 的基础上，用更严谨的数学模型刻画“一个类如何正确实现抽象数据类型（ADT）”，核心引入四个概念：

- **不变式（invariants）**
- **表示暴露（representation exposure）**
- **抽象函数（abstraction functions, AF）**
- **表示不变式（representation invariants, RI）**

这些理论概念在工程中具有直接而深远的实用价值：抽象函数为我们清晰定义 ADT 的相等性（[Lec 9 相等性](./lec9.md)）奠定基础；表示不变式则能帮助我们在数据结构刚刚受损时就立刻捕获 bug。

## 不变式

承接“什么样的 ADT 才是好 ADT”的讨论，**最后也是或许最重要的一条性质是：一个优秀的 ADT 必须能够自己维护自己的不变式（preserves its own invariants）**。

::: definition 不变式（Invariant）
**不变式**是指在程序执行过程中，只要在初始状态成立，就必然在所有可达运行时状态中始终为真的程序性质（这与离散数学/6.1200 中的归纳不变式一脉相承）。
:::

我们已经熟悉的一个关键不变式就是**不可变性（immutability）**：一旦不可变对象被创建，它在整个生命周期中都应当永远代表同一个值。除此之外还有各种不变式，例如变量类型不变式（`i: number` 保证 `i` 始终是数字）以及变量间关系不变式（用 `i` 遍历数组时，循环体内始终保持 `0 <= i < array.length`）。

说“ADT 维护自己的不变式”，意味着 ADT **自己承担确保不变式始终成立的责任**——而不依赖外部调用者的自觉。通常通过两步实现：
1. 隐藏或保护参与不变式的字段（如使用 `private`）；
2. 只允许外部通过契约明确的操作（方法）与对象交互。

当一个 ADT 能守住自己的不变式时，推理代码会轻松得多。例如正因为你能确信 `string` 不可变，调试使用字符串的代码或基于字符串构建更上层 ADT 的不变式时，就可以彻底排除“字符串被别处暗改”的可能；相反，若换作可变字符串，任何拿到引用的代码都可能改动它，推理 bug 就必须排查所有触达过该字符串的路径。无论个人开发、团队协作还是发布公共库，让 ADT 自主守护不变式都能显著提升可靠性（safe from bugs）。

::: example 阅读练习：Statically-checked invariants
考察下面这行 TypeScript 代码：

```ts
const names: Array<string> = ["Huey", "Dewey", "Louie"];
```

下列哪些是这行代码在语言层面静态表达并保证的不变式？（多选）

1. `names` 指向一个类型为 `Array` 的对象 ✅
2. `names` 中的每个元素都是真实人名 ❌
3. `names` 中的每个元素都是类型为 `string` 的对象 ✅
4. `names` 的第一个元素是字符串 `"Huey"` ❌

- **答案**：**1、3**。
- **解析**：TypeScript 静态类型检查保证了 `names` 始终引用 `Array<string>` 且元素均为 `string`（`const` 还禁止重赋值 `names` 本身）。但编译器不理解“真实人名”的语义（2 错）；更重要的是 `Array<string>` 是可变的，之后完全可以执行 `names[0] = "Scrooge"`，因此第 4 项并不是不变式！
:::

### 不可变性与表示暴露示例

下面以一个论坛发帖类型 `Post` 为例，逐步演示如何保护不可变性不变式。

#### 起点：公开字段导致的直接表示暴露

在初学面向对象设计时，人们常顺手把类的内部字段全部声明为 `public`，以为只要加上一条“这是不可变类型”的文档注释就能万事大吉。下面这段初版 `Post` 代码便是最典型的反例：

```ts
/**
 * This immutable data type represents a post on a forum.
 */
class Post {

    public author: string;
    public text: string;
    public timestamp: Date;

    /**
     * Make a Post.
     * @param author    user who wrote the post
     * @param text      text of the post
     * @param timestamp date/time when the post was sent
     */
    public constructor(author: string, text: string, timestamp: Date) {
        this.author = author;
        this.text = text;
        this.timestamp = timestamp;
    }
}
```

一旦字段暴露为 `public`，外部代码就可以完全绕过类的构造方法与业务检查，像操作普通结构体一样直接改写内部数据，甚至破坏原本试图维持的不可变性或格式约束：

```ts
let post: Post = new Post("justinbieber",
                    "Thanks to all those beliebers out there inspiring me every day",
                    new Date());
post.author = "rbmllr";
```

这就是最直白的**表示暴露（representation exposure）**——类外部代码可以直接修改内部表示。由于没有任何封装屏障，类的作者既无法追查究竟是哪一处调用篡改了字段，也无法在不改坏全项目客户端代码的情况下调整底层字段名称或存储结构，因此它不仅破坏不变式，也彻底破坏了[表示独立性](./lec6.md#表示独立性)。此外，即便是简单的测试也很难保证正确性，因为任意外部代码随时可能把非法字符串或矛盾时间戳直接写进对象字段里，使得每次出现错误都必须在全项目的调用点中排查是谁越权改了属性，调试成本呈指数上升。换句话说，只要字段保持为 `public`，类自己就完全丧失了充当“状态守护者”的边界能力，任何基于这些字段的不变式承诺都只能退化为脆弱的口头君子协定。

#### 第一步改进：使用 `private`、`readonly` 与观察者方法

要堵住直接读写字段的漏洞，第一步自然是借助语言提供的访问控制修饰符：TypeScript 提供了 [`private`](https://www.typescriptlang.org/docs/handbook/2/classes.html#private)、[`public`](https://www.typescriptlang.org/docs/handbook/2/classes.html#public) 和 [`readonly`](https://www.typescriptlang.org/docs/handbook/2/classes.html#readonly) 来封锁外部直接字段访问，并禁止类内部在构造函数之外重新赋值字段；同时改由公开的只读观察者方法向外界提供属性读取能力：

```ts
class Post {

    private readonly author: string;
    private readonly text: string;
    private readonly timestamp: Date;

    public constructor(author: string, text: string, timestamp: Date) {
        this.author = author;
        this.text = text;
        this.timestamp = timestamp;
    }

    /**
     * @returns user who wrote the post
     */
    public getAuthor(): string {
        return this.author;
    }

    /**
     * @returns text of the post
     */
    public getText(): string {
        return this.text;
    }

    /**
     * @returns date/time when the post was sent
     */
    public getTimestamp(): Date {
        return this.timestamp;
    }

}
```

加上 `private` 与 `readonly` 之后，外部代码无法再写出 `post.author = ...`，编译器会在编译期直接报错拦截。然而，“字段本身不可重赋值”并不等于“对象内部绝对安全”——如果某个字段指向的 `Date` 是可变对象，外部代码仍然可以通过别名悄悄修改它所指向的对象内容，这正是接下来要解决的深层表示暴露问题。

其中 `readonly` 只用于实例字段，而 `const` 用于局部和全局变量，二者含义相同——**不可重新赋值**。

#### 隐蔽漏洞一：返回可变内部引用

遗憾的是，上面的 `Post` 依然存在表示暴露！来看一段完全合理的客户端代码：

```ts
/**
 * @returns a post that reposts t, one hour later
 */
function repostLater(t: Post): Post {
    const d: Date = t.getTimestamp();
    d.setHours(d.getHours() + 1);
    return new Post("rbmllr", t.getText(), d);
}
```

`getTimestamp()` 直接返回了 `Post` 内部持有的可变 `Date` 对象引用，使得 `t.timestamp` 和 `d` 成为同一个 `Date` 对象的别名。调用 `d.setHours(...)` 时，原帖 `t` 的时间戳也被顺带篡改了！

![快照图：repostLater 中局部变量 d 与原帖 t 的 timestamp 指向同一个 Date 对象导致原帖时间被改写](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec7-repostLater.svg)

修补方法是在返回可变对象前执行**防御性拷贝（defensive copying）**（即调用 `Date` 的拷贝构造器）：

```ts
public getTimestamp(): Date {
    return new Date(this.timestamp.getTime());
}
```

许多可变类型都提供拷贝构造或复制方式（例如 `Map` 的构造器接收由 `entries()` 导出的键值对数组）。

#### 隐蔽漏洞二：保存传入的可变引用

即便修复了 `getTimestamp()`，构造函数里还有另一个同样隐蔽的漏洞：

```ts
/**
 * @returns an array of 24 inspiring posts, one per hour today
 */
function postEveryHourToday(): Array<Post> {
    const array: Array<Post> = [];
    const date: Date = new Date();
    for (let i = 0; i < 24; i++) {
        date.setHours(i);
        array.push(new Post("rbmllr", "keep it up! you can do it", date));
    }
    return array;
}
```

由于构造函数直接保存了调用方传入的 `date` 引用，循环结束时这 24 个 `Post` 全部共享同一个 `Date` 对象——它们的时间戳统统变成了 `23:00`！

![快照图：postEveryHourToday 中 24 个 Post 实例共享同一个 Date 对象导致全部时间戳变成最后一次修改的值](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec7-postEveryHourToday.svg)

同样需要在构造函数中做防御性拷贝：

```ts
public constructor(author: string, text: string, timestamp: Date) {
    this.author = author;
    this.text = text;
    this.timestamp = new Date(timestamp.getTime());
}
```

一般而言，设计 ADT 时要逐一审查**所有操作的参数类型与返回类型**：只要涉及可变类型，就绝不能把内部表示的直接引用交给客户端或直接收留客户端传入的可变对象。

也许有人会问：每次都复制 `Date` 太浪费了，能不能靠文档注释约定“调用方绝不准再修改传入的 `Date`”来替代拷贝？除非对象极其庞大、拷贝开销确实无法承受，否则绝不建议这样做——靠人为遵守的[终身契约](./lec5.md#可变对象的别名会让契约变得极度复杂)会彻底摧毁程序的可推理性。而更根本的治本之道，是**优先选用不可变类型**（如果 `Date` 本身不可变，只靠 `private` 和 `readonly` 就彻底安全了）。

::: example 阅读练习：别名追踪、表示暴露审计与安全问题

1. **Aliasing 1 & 2（`Zoo` 的构造与返回值双重暴露）**：
   ```ts
   class Zoo {
       private animals: Array<string>;
       public constructor(animals: Array<string>) {
           this.animals = animals;
       }
       public getAnimals(): Array<string> {
           return this.animals;
       }
   }
   ```
   执行以下程序：
   ```ts
   let a: Array<string> = [];
   a.push("lion", "tiger", "bear");
   let zoo = new Zoo(a);
   a.push("zebra");
   console.log(a);
   console.log(zoo.getAnimals());

   let b = zoo.getAnimals();
   b.push("flamingo");
   console.log(a);
   ```
   - **Aliasing 1 输出**：两行均打印 **`["lion", "tiger", "bear", "zebra"]`**（构造器未拷贝 `a`，`a` 与 `zoo.animals` 互为别名）。
   - **Aliasing 2 输出**：打印 **`["lion", "tiger", "bear", "zebra", "flamingo"]`**（`getAnimals()` 直接返回了内部数组引用，`b`、`a`、`zoo.animals` 三者指向同一个数组）。

2. **Rep exposure（审计 `RightTriangle` 的五个标记点）**：
   ```ts
         /** Represents an immutable right triangle. */
         class RightTriangle {
   /*A*/     private sides: Array<number>;
   /*B*/     public readonly hypotenuse: number;
             /**
              * Make a right triangle.
              * @param legA, legB  the two legs of the triangle
              * @param hypotenuse  the hypotenuse of the triangle,
   *C*         *           requires hypotenuse^2 = legA^2 + legB^2
              *           (within the error tolerance of double arithmetic)
              */
             public constructor(legA: number, legB: number, hypotenuse: number) {
   /*D*/         this.sides = [ legA, legB ];
   /*D*/         this.hypotenuse = hypotenuse;
             }
             /**
              * Get the two sides of the right triangle.
              * @returns two-element array with the triangle's side lengths
              */
             public getAllSides(): Array<number> {
   /*E*/         return this.sides;
             }
             // ... scale(), regularize() omitted ...
         }
   ```
   逐条判断下列陈述真伪：
   - **`/*A*/` 因为数组可变而构成表示暴露问题**：**假（False）**。私有可变字段本身只要不泄露引用就是安全的，问题出在泄露它的方法上。
   - **`/*B*/` 破坏了表示独立性，使客户端依赖内部表示**：**真（True）**。公开字段 `hypotenuse` 暴露了内部表示结构，客户端代码一旦直接读取 `.hypotenuse`，后续就无法轻易重构为全部存于数组并动态计算的形式。
   - **`*C*` 是个问题，因为创建者操作不应有前置条件**：**假（False）**。创建者完全可以规定前置条件。
   - **`/*D*/` 未对 `legA`、`legB`、`hypotenuse` 做防御性拷贝，是个问题**：**假（False）**。`number` 是不可变基本类型，不需要防御性拷贝。
   - **`/*E*/` 威胁了类的不可变性，是个问题**：**真（True）**。`getAllSides()` 直接返回私有可变数组 `this.sides`，客户端拿到返回值后可以修改数组元素，直接破坏不可变性。

3. **Sign here（真实历史上的安全漏洞）**：
   假设某系统提供 `public getSigners(): Array<Identity>` 并直接返回内部已验证签名的 `private Array<Identity>` 字段，存在哪些 bug？（多选）
   - 选项：客户端可向数组追加更多身份；客户端可替换数组中的身份；客户端可将该字段重新赋值为另一个数组；客户端可破坏与安全相关的不变式。
   - **答案**：**第 1、2、4 项**（`private` 防止了客户端直接对该字段名重新赋值，但拿到底层数组引用后足以篡改数组内容并伪造受信签名）。[Java 1.1（JDK-4048143）](https://bugs.openjdk.java.net/browse/JDK-4048143) 曾真实出现过一模一样的安全漏洞，最终正是通过返回数组副本修复的。
:::

## 表示不变式与抽象函数

现在深入抽象数据类型背后的形式化理论：理解**抽象值空间**与**表示值空间**之间的映射关系。

- **抽象值空间（Abstract value space, $A$）**：从客户端视角出发，该类型设计上支持的所有抽象值的集合。例如 TypeScript 无界整数 [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) 的抽象值空间就是全体数学整数 $\mathbb{Z}$。
- **表示值空间（Representation value space, $R$，简称 rep space）**：在实现中实际用来承载抽象值的具体对象或对象网络。例如 `BigInt` 底层可以用数位数组表示，此时 $R$ 就是所有这类数组的集合；又如 `Array` 若用双向链表实现，每个 rep 值就是一组由 `next`/`prev` 指针连接的对象网络。

以用字符串表示字符集合的 `CharSet` 为例：

```ts
class CharSet {
    private s: string;
    ...
}
```

这里 rep 空间 $R$ 是所有 `string`，抽象空间 $A$ 是所有字符的数学集合。可以用从 $R$ 指向 $A$ 的箭头直观画出两者关系：

![CharSet 的表示空间 R（字符串）与抽象值空间 A（字符集合）之间的映射关系](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20251018033916224.png)

仔细观察上图的三条核心特征：
1. **每个抽象值都至少有一个 rep 值映射到它**：既然要支持对所有抽象值的构造与操作，每个抽象值都必须能被表示；
2. **多个 rep 值可以映射到同一个抽象值**：因为字符串顺序无关紧要，`"abc"` 与 `"bac"` 表示同一集合 `{a, b, c}`；
3. **并非所有 rep 值都有对应的抽象值**：例如我们决定禁止 rep 字符串中出现重复字符（以便 `remove` 找到第一个字符即可停止），那么 `"abbc"` 就不映射到任何抽象值。

由于 $R$ 和 $A$ 通常是无限集，我们在代码中通过两个数学函数来精确刻画这张映射图：

::: definition 抽象函数（AF）与表示不变式（RI）
1. **抽象函数（Abstraction Function）** $\mathrm{AF} : R \to A$：将合法的表示值映射为它所代表的抽象值。从函数性质看，$\mathrm{AF}$ 是[**满射（surjective / onto）**](https://en.wikipedia.org/wiki/Surjective_function)，一般不是[单射（injective）](https://en.wikipedia.org/wiki/Injective_function)（故通常不是[双射](https://en.wikipedia.org/wiki/Bijection)），且往往是[**偏函数（partial function）**](https://en.wikipedia.org/wiki/Partial_function)（只在合法 rep 子集上有定义）。
2. **表示不变式（Representation Invariant）** $\mathrm{RI} : R \to \mathrm{boolean}$：定义在表示空间上的[布尔谓词](https://en.wikipedia.org/wiki/Boolean-valued_function)。对任意 $r \in R$，$\mathrm{RI}(r) = \mathrm{true}$ 当且仅当 $r$ 处于 $\mathrm{AF}$ 的定义域内（即 $r$ 是一个格式合法的表示值）。也可以等价地把 $\mathrm{RI}$ 视为 $R$ 中所有合法 rep 值构成的子集。
:::

例如，对于禁止重复字符的 `CharSet` 表示（`NoRepeatsRep`）：$\mathrm{RI}(\text{"a"}) = \mathrm{true}$、$\mathrm{RI}(\text{"ac"}) = \mathrm{true}$、$\mathrm{RI}(\text{"acb"}) = \mathrm{true}$，而 $\mathrm{RI}(\text{"aa"}) = \mathrm{false}$、$\mathrm{RI}(\text{"abbc"}) = \mathrm{false}$。绿色区域代表满足 $\mathrm{RI}$ 并经 $\mathrm{AF}$ 映射到 $A$ 的合法 rep，红色区域代表违反 $\mathrm{RI}$ 的非法 rep：

![表示不变式将表示空间划分为合法区域（绿色，映射到抽象空间）与非法区域（红色）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20251018034436459.png)

我们应当将 AF 与 RI 直接作为注释写在私有字段声明旁：

```ts
class CharSet {
    private s: string;
    // Rep invariant:
    //   s contains no repeated characters
    // Abstraction function:
    //   AF(s) = {s[i] | 0 <= i < s.length}
    ...
}
```

### 同一个空间也能有不同 RI 与不同 AF

一个常见误解是：只要选定了抽象空间 $A$ 和表示空间 $R$（甚至只选定了 $A$），AF 和 RI 就自动唯一确定了。事实上完全不是这样——**选定表示字段的类型，既不决定哪些表示值合法，也不决定如何解释它们**。

1. **相同 $R$，不同 RI**：如果我们允许 `s` 中出现重复字符，但要求字符按非递减序排列（`SortedRep`），就可以把成员查询从 $O(n)$ 变成二分查找的 $O(\log n)$：

   ![采用有序允许重复表示 SortedRep 时的表示空间划分与映射](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec7-charset-sorted.svg)

   ```ts
   class CharSet {
       private s: string;
       // Rep invariant:
       //   s[0] <= s[1] <= ... <= s[s.length - 1]
       // Abstraction function:
       //   AF(s) = {s[i] | 0 <= i < s.length}
       ...
   }
   ```

2. **相同 $R$ 与相近 RI，不同 AF**：我们甚至可以不把字符逐个存下来，而是把字符串中每对相邻字符解释为闭区间端点（`SortedRangeRep`），例如 `"acgg"` 解释为区间 `[a-c]` 与 `[g-g]` 的并集 `{a, b, c, g}`：

   ![采用区间对编码 SortedRangeRep 时的抽象函数映射，如 "acgg" 映射为 {a,b,c,g}](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec7-charset-sortedrange.png)

   ```ts
   class CharSet {
       private s: string;
       // Rep invariant:
       //   s.length is even
       //   s[0] <= s[1] <= ... <= s[s.length - 1]
       // Abstraction function:
       //   AF(s) = union of { c | s[2i] <= c <= s[2i+1] }
       //           for all 0 <= i < s.length/2
       ...
   }
   ```

   （思考：如果在上面的 RI 里漏掉了 `s.length is even`，当 `s` 长度为奇数时最后一个未配对字符该如何解释？若要求配对，则必须明确把偶数长度写入 RI！）

因此，实现一个 ADT 必须明确决定并记录四件事：抽象空间 $A$、表示空间 $R$、哪些 $r \in R$ 合法（$\mathrm{RI}$），以及如何把合法的 $r$ 解释为抽象值（$\mathrm{AF}$）。否则不同协作者对同一字段含义的理解不一致，代码必然崩溃。（可参考课程示例 [`CharSet` 三种实现源码](https://web.mit.edu/6.102/www/sp26/classes/07-abstraction-functions-rep-invariants/code.html#charsetts)。）

::: example 阅读练习：探索表示不变式与抽象函数，以及协作者分歧的后果

1. **Exploring a rep（检验 `SortedRangeRep`）**：
   使用带偶数长度约束的 `SortedRangeRep`：
   - **哪些 `s` 满足 RI？** `"abc"` ❌（奇数长度）、`"abcd"` ✅、`"eeee"` ✅、`"ad"` ✅、`"adad"` ❌（`'d' > 'a'` 未排序）、`""` ✅（长度 0 为偶数且空区间并集为空集）。
   - **`AF("acfg")` 映射到什么？**
     - **答案**：**`{a, b, c, f, g}`**（区间 `[a, c]` 与 `[f, g]` 的并集）。
   - **哪些 `r` 满足 `AF(r) = AF("tv")`（即 `{t, u, v}`）？**
     - 选项：`r = "ttv"`、`r = "ttuuvv"`、`r = "ttuv"`、`r = "tuv"`。
     - **答案**：**`r = "ttuuvv"`** 与 **`r = "ttuv"`**（`"ttv"` 和 `"tuv"` 长度为奇数，违反 RI，根本不在 AF 定义域内）。

2. **Who knows what?（客户端与维护者的可见信息边界）**：
   - **对客户端可见且应文档化的信息**：**抽象值空间（abstract value space）、创建者操作规格、观察者操作规格**。
   - **ADT 维护者需要知道的信息**：**全部 6 项**（抽象值空间、抽象函数、创建者规格、观察者规格、内部表示 rep、表示不变式）。

3. **Rep invariant pieces（识别合法的 RI 表达式）**：
   已知 `class C { private s: string; private t: string; }`，在不了解 `C` 的抽象含义时，下列哪些可能是 `C` 的 RI 中的条件子句？
   1. `s contains only letters` ✅（仅涉及 rep 字段的布尔条件）
   2. `s.length === t.length` ✅（涉及两个 rep 字段的布尔条件）
   3. `s represents a set of characters` ❌（这是 AF 的职责，不应出现在 RI）
   4. `C's observers` ❌（RI 只能依赖 rep 字段本身，不能引用抽象操作）
   5. `s is the reverse of t` ✅（rep 字段之间的布尔关系）
   6. `s + t` ❌（求值结果是字符串而非布尔值）

4. **Trying to implement without an AF/RI #1–#3（三位协作者各自假设不同 AF/RI 导致的冲突）**：
   假设 `CharSet` 有四种候选 AF/RI：
   - `SortedRep`: `AF(s) = {s[i]}`, `RI: s[0] < s[1] < ... < s[s.length - 1]`（严格递增，无重复）
   - `SortedRangeRep`: `AF(s) = union [s[2i], s[2i+1]]`, `RI: s.length is even && s[0] <= s[1] <= ...`
   - `NoRepeatsRep`: `AF(s) = {s[i]}`, `RI: s contains no character more than once`
   - `AnyRep`: `AF(s) = {s[i]}`, `RI: true`
   分别考察三个方法的实现与哪种 AF/RI 一致：
   - **#1 `add(c)` 实现为 `this.s = this.s + c;`**：
     - **答案**：仅 **`AnyRep`** 一致！
     - **解析**：追加到末尾既不保证排序（打破 `SortedRep` 与 `SortedRangeRep`），也不保持偶数长度（打破 `SortedRangeRep`），还可能引入重复字符（打破 `NoRepeatsRep`）；只有 `AnyRep` 的 `RI: true` 永远成立，且集合新增了 `c`。
   - **#2 `remove(c)` 实现为查找 `indexOf(c)` 并删除首次出现的单个字符**：
     - **答案**：**`SortedRep`** 与 **`NoRepeatsRep`** 一致！
     - **解析**：在无重复（且严格有序）的字符串中删除唯一匹配字符后，既保持严格有序又保持无重复；但 `SortedRangeRep` 会因删除单个字符破坏偶数长度和区间端点；而 `AnyRep` 允许 `"aa"` 这样的重复，只删掉第一个 `'a'` 后集合中依然包含 `'a'`，违反了 `remove` 规格！
   - **#3 `contains(c)` 实现为步长 `2` 遍历区间 `low <= c && c <= high`**：
     - **答案**：仅 **`SortedRangeRep`** 一致！
     - **解析**：其他三种表示把字符逐个存入而非按区间端点成对存入，若把 `"ac"` 当区间查 `'b'` 会误判为 `true`，且遇到奇数长度字符串还会因为末尾配对到空串 `""` 而漏判。
:::

### 示例：有理数 `RatNum`

再看一个使用 [`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) 表示任意精度有理数的例子（注意 `bigint` 字面量带后缀 `n`）：

![有理数 RatNum 的表示空间（分子/分母整数对）与抽象空间（有理数）及 RI/AF 示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec7-ratnum-af-ri.svg)

```ts
class RatNum {

    private readonly numerator: bigint;
    private readonly denominator: bigint;

    // Rep invariant:
    //   denominator > 0
    //   numerator/denominator is in reduced form,
    //       i.e. gcd(|numerator|, denominator) = 1

    // Abstraction function:
    //   AF(numerator, denominator) = numerator / denominator

    /**
     * Make a new RatNum = (n / d).
     * @param n numerator
     * @param d denominator
     * @throws Error if d = 0
     */
    public constructor(n: bigint, d: bigint) {
        // reduce ratio to lowest terms
        const g = gcd(BigInt(n), BigInt(d));
        const reducedNumerator = n / g;
        const reducedDenominator = d / g;

        // make denominator positive
        if (d < 0n) {
            this.numerator = -reducedNumerator;
            this.denominator = -reducedDenominator;
        } else if (d > 0n) {
            this.numerator = reducedNumerator;
            this.denominator = reducedDenominator;
        } else {
            throw new Error('denominator is zero');
        }
        this.checkRep();
    }

}
```

当然，完全可以为同一个有理数 ADT 设计另一套更宽松的 RI（比如只要求 `denominator !== 0`），这会让某些操作更便宜、另一些操作更昂贵——我们将在“仁慈的副作用”一节看到具体写法。

::: example 阅读练习：RatNum 的 AF 与 RI 归因
对照上面的 `RatNum` 代码和示意图，哪一行声明最直接决定了图中下列特征？

1. **`(numerator=1, denominator=-2)` 落在 $R$ 的红色非法区**：
   - **答案**：**`//   denominator > 0`**（分母为负数违反了正分母约束）。
2. **`(numerator=2, denominator=4)` 落在 $R$ 的红色非法区**：
   - **答案**：**`//   numerator/denominator is in reduced form, ...`**（`gcd(2, 4) = 2 ≠ 1`，未化为最简分数）。
3. **一条箭头从 `(numerator=-1, denominator=2)` 指向抽象值 `-1/2`**：
   - **答案**：**`//   AF(numerator, denominator) = numerator/denominator`**（由抽象函数定义具体数值解释）。
:::

### 在运行时检查表示不变式：`checkRep()`

表示不变式不只是纸面上的数学概念——如果实现代码能在运行时主动断言 RI，就能极早暴露隐藏的数据损坏 bug。做法是在类中定义一个私有方法 `checkRep()`：

```ts
// assert the rep invariant
private checkRep(): void {
    assert(this.denominator > 0n);
    assert(gcd(abs(this.numerator), this.denominator) === 1n);
}
```

应当在**所有创建或修改 rep 的操作（即创建者、生成者、修改者）返回之前**调用 `checkRep()`。此外，尽管观察者不修改 rep，**在观察者中也调用 `checkRep()`** 仍是极佳的防御习惯——万一某处存在未察觉的表示暴露破坏了内部结构，观察者也能第一时间将其捕获。

之所以将 `checkRep()` 设为 `private`，是因为维护并检查表示不变式是 **ADT 实现者自己的职责**，客户端既看不到也不应关心内部表示。

::: example 阅读练习：Checking the rep invariant
下列关于 `checkRep()` 的陈述哪些为真？（多选）
1. `checkRep()` 就是抽象函数 ❌
2. `checkRep()` 在运行时断言表示不变式 ✅
3. 实现者在 ADT 公开方法返回前调用 `checkRep()` 是好习惯 ✅
4. 客户端在调用 ADT 公开方法后调用 `checkRep()` 是好习惯 ❌

- **答案**：**2、3**。
- **解析**：`checkRep()` 验证 $\mathrm{RI}$ 而非计算 $\mathrm{AF}$（1 错）；它是实现内部的私有方法，客户端无法也不应调用它（4 错）。
:::

### 表示中禁止出现 `null` 与 `undefined`

延续 [Lec 4 接口规格](./lec4.md) 对 `null` 和 `undefined` 的禁令，在 ADT 的表示不变式中也隐含着一条默认前提：**对 rep 中出现的所有引用 `x`（包含数组、Map 内部元素等），均有 `x !== null` 且 `x !== undefined`**。开启 TypeScript 的严格空值检查（strict null-checking）后，编译器会静态强制保证这一点，因此不必在每条 RI 注释或 `checkRep()` 中重复写 `s !== null`。

只有当业务确实需要某个内部字段可空时，才显式使用[联合类型](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)（如 `string | undefined`），即便如此也应三思而后行。

::: example 阅读练习：Null check?
假设已启用 TypeScript 严格空值检查，考察下面的 `Thing` 类：

```ts
class Thing {
    private i: number;
    private s: string;
    ...
}
```

对下面两条不同的表示不变式，分别选出需要写入 `checkRep()` 的**最小**断言集合：
1. `// Rep invariant: i is positive`
   - **答案**：**`assert(i > 0);`**（`s !== null` 与 `i !== null` 已由严格静态类型检查保证，无需冗余断言）。
2. `// Rep invariant: the length of s is even`
   - **答案**：**`assert(s.length % 2 === 0);`**（同理，只需检查偶数长度）。
:::

## 仁慈的副作用

回顾不可变类型的定义：对象一旦创建，其值就永远不会改变。结合抽象空间 $A$ 与表示空间 $R$，我们可以把定义精确表述为：**抽象值永远不能改变**。但只要新表示值依然通过 $\mathrm{AF}$ 映射到**完全相同的抽象值**，实现层完全可以在客户端毫无察觉的情况下原地修改内部表示。这种对表示的就地优化称为**仁慈的副作用（benevolent side-effect）**。

来看放宽了 RI 的 `RatNum` 版本——它不要求每次算术运算后都立刻约分：

```ts
class RatNum {

    private numerator: bigint;
    private denominator: bigint;

    // Rep invariant:
    //   denominator != 0
    // Abstraction function:
    //   AF(numerator, denominator) = numerator / denominator

    /**
     * Make a new RatNum = (n / d).
     * @param n numerator
     * @param d denominator
     * @throws Error if d = 0
     */
    public constructor(n: bigint, d: bigint) {
        if (d === 0n) throw new Error("denominator is zero");
        this.numerator = n;
        this.denominator = d;
        this.checkRep();
    }

    /**
     * @returns a string representation of this rational number
     */
    public toString(): string {
        const g = gcd(this.numerator, this.denominator);
        this.numerator /= g;
        this.denominator /= g;
        if (this.denominator < 0n) {
            this.numerator = -this.numerator;
            this.denominator = -this.denominator;
        }
        this.checkRep();
        return (this.denominator > 1n) ? (this.numerator + "/" + this.denominator)
                                       : (this.numerator + "");
    }
}
```

尽管 `toString()` 是不可变类型的**观察者**操作，它却重新赋值了私有字段 `numerator` 和 `denominator`！由于 $\mathrm{AF}$ 是多对一函数，分子分母同除公因数或同乘 `-1` 后仍映射到完全相同的有理数抽象值，因此这种修改对外界完全不可见：无论客户端在调用 `toString()` 之前还是之后检查任何公开观察者的返回值，所看到的有理数逻辑值都没有丝毫变化，且后续的运算反而因为提前约分而变得更快、更不容易溢出。工程中常见的缓存（memoization）、数据结构重平衡（如伸展树或红黑树的旋转调整）和惰性清理都依赖仁慈的副作用。但需要特别留意的是：在带有并发或只读字段检查（如 `readonly`）的设计中，如果多个执行流可能同时触发这种延迟就地更新，就必须小心维护不变式不被中途观测到，且通常需要借助同步或原子替换来保证线程安全；同时在设计 `checkRep()` 时也要确保这些就地调整完全保持表示不变式成立——而正因为上述版本提前放宽了表示不变式（不再要求创建时就约分），`toString()` 延迟约分前后就都能合法地通过 `checkRep()` 检验。

## 规范化记录 AF、RI 与防表示暴露论证

在类中撰写 AF、RI 与安全性论证注释时，必须做到**精确（precise）**：

1. **RI 必须精确且只谈论 rep**：不能笼统写“all fields are valid”。若将任意合法或非法的具体字段值代入 RI，应当能明确判定为真或假。**切忌在 RI 中引用抽象值**（非法 rep 本身就没有抽象值，RI 正是用来靠 rep 自身性质过滤它们的）。
2. **AF 必须精确定义解释方式**：不能笼统写“represents a set of characters”。将任意合法字段值代入 AF，必须唯一算出对应的抽象值（如把 `s = "abbc"` 代入 `AF(s) = {s[i] | 0 <= i < s.length}` 可确定得出 `{'a', 'b', 'c'}`）。简洁时可用数学符号，复杂时可用精准的自然语言描述。
3. **防表示暴露论证（Safety from rep exposure argument）**：逐一审查 rep 的每一部分（尤其是涉及参数传入和返回值传出的地方），说明为何不会把内部可变引用泄露给外部。

完整范例 `Post`（注意 `timestamp` 本身在 RI 中只有隐含的非空约束，但因为不可变性依赖它不被篡改，防表示暴露论证中仍必须详细说明对它的防御性拷贝）：

```ts
// Immutable type representing a post.
class Post {

    private readonly author: string;
    private readonly text: string;
    private readonly timestamp: Date;

    // Rep invariant:
    //   author is a forum username (a nonempty string of letters, digits, underscores)
    //   text.length <= 280
    // Abstraction function:
    //   AF(author, text, timestamp) = a post posted by author, with content text,
    //                                 at time timestamp
    // Safety from rep exposure:
    //   All fields are private;
    //   author and text are strings, so are guaranteed immutable;
    //   timestamp is a mutable Date, so Post() constructor and getTimestamp()
    //        make defensive copies to avoid sharing the rep's Date object with clients.

    public constructor(author: string, text: string, timestamp: Date) { ... }
    public getAuthor(): string { ... }
    public getText(): string { ... }
    public getTimestamp(): Date { ... }
}
```

当 rep 全部由不可变类型组成时（如 `RatNum`），论证会格外简洁：

```ts
// Immutable type representing a rational number.
class RatNum {
    private readonly numerator: bigint;
    private readonly denominator: bigint;

    // Rep invariant:
    //   denominator > 0
    //   numerator/denominator is in reduced form, i.e. gcd(|numerator|, denominator) = 1
    // Abstraction function:
    //   AF(numerator, denominator) = numerator / denominator
    // Safety from rep exposure:
    //   All fields are private, and all types in the rep are immutable.

    public constructor(n: bigint, d: bigint) { ... }
    ...
}
```

（反面示例可参见课程中的 [`Timespan` 错误论证](https://web.mit.edu/6.102/www/sp26/classes/07-abstraction-functions-rep-invariants/code.html#bad_Timespan_argument) 与完整版 [`RatNum` 代码](https://web.mit.edu/6.102/www/sp26/classes/07-abstraction-functions-rep-invariants/code.html#ratnumts)。）

::: example 阅读练习：Arguing against rep exposure
考察社交网络关注图 ADT：

```ts
// Mutable type representing a user's followers in a social network.
class FollowGraph {
    private readonly followersOf: Map<string, Set<string>>;

    // Rep invariant:
    //    all strings in followersOf are usernames
    //           (i.e., nonempty strings of letters, digits, underscores)
    //    no user follows themselves, i.e. x is not in followersOf.get(x)
    // Abstraction function:
    //    AF(followersOf) = the follower graph where user x is followed by user y
    //                      if and only if followersOf.get(x).has(y)
    // Safety from rep exposure:
    //    All fields are private, and ..???..

    public constructor() { ... }
    public addFollower(user: string, follower: string): void { ... }
    public removeFollower(user: string, follower: string): void { ... }
    public getFollowers(user: string): Set<string> { ... }
}
```

假设省略的方法体均与下方陈述一致，哪些陈述能替换 `..???..` 构成完整且有说服力的防表示暴露论证？

1. `"Strings are immutable."` → **No**（忽略了可变的 `Map` 与 `Set`）。
2. `"`followersOf` is a mutable `Map` containing mutable `Set` objects, but `getFollowers()` makes a defensive copy of the `Set` it returns, and all other parameters and return values and element types of `Set` or `Map` are immutable `string` or `void`."` → **Yes**（覆盖了 `Map`、`Set`、元素类型及所有出入参）。
3. `"This class is mutable, so rep exposure isn't an issue."` → **No**（即使是可变类，也同样有不可自己随处打破的 RI 与表示独立性，不能把内部 `Map`/`Set` 裸露给外部）。
4. `"`followersOf` is a mutable Map, but it is never passed or returned from an operation."` → **No**（漏掉了 `Map` 值中存储的可变 `Set`，而 `getFollowers()` 正好返回了 `Set`）。
5. `"`FollowGraph()` does not expose the rep; `addFollower()` does not expose the rep; `removeFollower()` does not expose the rep; `getFollowers()` does not expose the rep."` → **No**（只是循环断言结论，没有说明为什么不暴露）。
6. `"`string` is immutable. The `Set` type in the rep is mutable, and the same type is returned by `getFollowers()`, but that return value is a fresh defensive copy, not a reference to any set stored in the rep. The `Map` type in the rep is mutable, but that type is never passed or returned from an operation."` → **Yes**（逐一说明了 `string`、`Set` 与 `Map` 三种成分的安全性）。
:::

### ADT 规格允许谈论什么

![ADT 规格防火墙：客户端只能看到公开操作与抽象值空间，私有表示、RI 与 AF 均隐藏在墙内](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec7-adt-firewall.svg)

ADT `T` 的公开规格（即其所有操作的规格）**只能谈论对客户端可见的事物**：参数、返回值、异常，以及在抽象值空间 $A$ 中的抽象值。绝对禁止在公开规格中提及私有字段或表示空间 $R$ 的细节。这也正是为什么我们将 AF 和 RI 写成类体内部的**普通注释（`//`）**，而不是放在类或方法上方会被 TypeDoc 导出给客户端的文档注释（`/** ... */`）。

## 用 ADT 不变式取代前置条件

设计良好的 ADT 有一项巨大优势：它能把原本需要在许多函数里反复书写的前置条件，直接封装进类型自身的不变式中。例如，下面这个函数带有繁琐的前置条件：

```ts
/**
 * @param set1 is a sorted set of characters with no repeats
 * @param set2 is likewise
 * @returns characters that appear in one set but not the other,
 *  in sorted order with no repeats
 */
static exclusiveOr(set1: string, set2: string): string;
```

若改用专门封装了有序无重复不变式的 `SortedCharSet` ADT，签名立刻变得干净而安全：

```ts
/**
 * @returns characters that appear in one set but not the other
 */
static exclusiveOr(set1: SortedCharSet, set2: SortedCharSet): SortedCharSet;
```

这同时满足了软件工程的三大目标：
- **避免错误**：排序与去重约束集中在 `SortedCharSet` 一处强制执行，并由静态类型检查拦住非法传入；
- **易于理解**：签名简洁直观，`SortedCharSet` 自解释语义；
- **便于修改**：今后可以任意更改 `SortedCharSet` 内部表示，而不影响 `exclusiveOr` 或其调用方。

::: example 阅读练习：Encapsulating preconditions in ADTs
考察下面这个函数规格：

```ts
/**
 * Find posts written by a particular user.
 *
 * @param posts     an array of posts with distinct timestamps, not modified by this function.
 * @param username  forum username (a nonempty sequence of letters, digits, and underscores)
 * @returns all and only the posts in the array whose author is username,
 *          in the same order as in the input array.
 */
function writtenBy(posts: Array<Post>, username: string): Array<Post> { ... }
```

引入哪些 ADT 可以消除该函数的非平凡前置条件？（多选）
- 选项：`PostsAndUsername`、`PostArray`、`Username`、`Array<UsernameCharacter>`。
- **答案**：**`PostArray`** 与 **`Username`**。
- **解析**：`PostArray` 封装“时间戳互异的帖子序列”这一前置条件，`Username` 封装“非空的合法用户名字符串”这一前置条件；`PostsAndUsername` 把两个不相关参数强行捆绑，缺乏连贯性；而 `Array<UsernameCharacter>` 既未强制“非空”，也用可变数组替代了语义清晰的不可变用户名抽象。
:::

## 如何建立与证明不变式（结构归纳法）

对象的生命周期就是它从创建到程序结束的全部状态序列。要保证 ADT 的某条不变式对所有实例永远成立，必须满足三条规则（这本质上是对 ADT 操作的[结构归纳法（structural induction）](https://en.wikipedia.org/wiki/Structural_induction)）：

::: theorem ADT 不变式的结构归纳规则
如果 ADT 的某条不变式满足：
1. 由**创建者（creators）与生成者（producers）**在新建实例时**建立（established）**；
2. 由**修改者（mutators）、观察者（observers）与生成者（producers）**在已有实例上**保持（preserved）**；并且
3. 不存在**表示暴露（representation exposure）**（防止外部绕过 ADT 操作私自篡改内部表示）；

那么该不变式对该 ADT 的**所有实例**永远成立。
:::

::: example 阅读练习：Structural induction（用归纳法审查 `RightTriangle`）
再次考察 `RightTriangle`（这次内部保存三条边，且包含 `getAllSides()`、`getHypotenuse()`、`scale()` 和 `regularize()`）：

```ts
/** Represents an immutable right triangle. */
class RightTriangle {
    private sides: number[];
    // Rep invariant:
    //   sides.length = 3, sides[i] > 0, sides[0]^2 + sides[1]^2 = sides[2]^2
    public constructor(legA: number, legB: number, hypotenuse: number) {
        this.sides = new Array<number>(legA, legB, hypotenuse);
    }
    public getAllSides(): Array<number> {
        return this.sides;
    }
    public getHypotenuse(): number {
        return this.sides[2];
    }
    public scale(factor: number): RightTriangle {
        return new RightTriangle(this.sides[0]*factor, this.sides[1]*factor, this.sides[2]*factor);
    }
    public regularize(): RightTriangle {
        const bigLeg: number = Math.max(this.sides[0], this.sides[1]);
        return new RightTriangle(bigLeg, bigLeg, this.sides[2]);
    }
}
```

假设客户端遵守所有契约（合法传参且不违背前置条件），判断关于勾股定理不变式的五个陈述：
1. 创建者 `RightTriangle()` 在客户端遵守契约时**建立**了不变式 → **True**（前置条件要求 `hypotenuse^2 = legA^2 + legB^2`）。
2. 观察者 `getAllSides()` 在客户端遵守契约时**保持**了不变式 → **False**（它直接返回内部可变数组 `this.sides`，客户端哪怕合法修改返回的数组也会立刻破坏原对象的勾股不变式，属于表示暴露！）。
3. 观察者 `getHypotenuse()` 在客户端遵守契约时**保持**了不变式 → **True**（只返回不可变的 `number`，不修改且不泄露 `this.sides`）。
4. 生成者 `scale()` 在客户端遵守契约时**保持**了不变式 → **True**（三条边同乘正系数 $f$ 后仍满足 $(af)^2 + (bf)^2 = (cf)^2$）。
5. 生成者 `regularize()` 在客户端遵守契约时**保持**了不变式 → **False**（当原本两条直角边不等时，将短边也改成 `bigLeg` 而斜边不变，必然违背勾股定理；甚至直接违反了它自己调用 `new RightTriangle(...)` 时的前置条件！）。
:::

## 面向 ADT 与完整程序的开发工作流

在 [Lec 2 测试](./lec2.md#测试优先编程) 的“编写单个方法”流程（**编写规格 → 编写测试 → 实现方法**，并在期间迭代互相施压改进）基础上，我们可以把它扩展为更完整的工程指南：

### 编写单个 ADT 的步骤
1. **规格（Spec）**：定义抽象值空间，写出所有操作的方法签名、前置条件与后置条件（此时尚未选定 rep，因此不写 AF）。
2. **测试（Test）**：基于规格编写测试——写测试会反向逼迫你发现缺失的操作或模糊的契约边界。
3. **实现（Implement）**：
   - **选择表示**：写下私有字段，并在旁边的注释中明确写出 RI、AF 以及防表示暴露论证；
   - **断言不变式**：实现 `checkRep()` 并在运行时检查复杂 RI；
   - **实现操作**：编写方法体，并在创建/修改/观察边界调用 `checkRep()`，直至全部测试通过。

### 编写完整程序的步骤（由多个 ADT 与函数构成）
1. **选定数据类型**：决定哪些概念建模为可变 ADT，哪些建模为不可变 ADT；
2. **分解函数**：写出顶层 `main` 函数并拆分为职责清晰的步骤；
3. **设计规格**：起草各 ADT 与辅助函数的规格（ADT 操作保持简单精简，按需再增补）；
4. **编写测试**：为每个独立单元（ADT 或函数）编写单元测试；
5. **先跑通简单暴力版本**：选择最简单直观的内部表示，暂缓高级特性、性能优化和冷门边界，尽早把整个程序串起来验证规格、测试与模块衔接（同时用待办清单记录后续改进项）；
6. **迭代优化**：在整套测试护航下，再逐步优化表示、提升性能、加固鲁棒性并重构。

::: example 阅读练习：What's a factory again?
课程中将“作为静态方法或独立函数实现的创建者操作”称为**工厂方法或工厂函数（factory method or function）**，其定义位于 [Lec 6 抽象数据类型：操作分类](https://web.mit.edu/6.102/www/sp26/classes/06-abstract-data-types/#factory_method)（或对应中文笔记 [类型与操作的分类](./lec6.md#类型与操作的分类)）。
:::

## 抽象函数与表示不变式的工程价值

- 一个好的 ADT 必须自己守护不变式：**创建者与生成者**负责建立不变式，**修改者、观察者与生成者**负责保持不变式。
- **表示不变式（RI）**精确定义哪些内部表示合法，应实现为 `checkRep()` 在运行时及早拦截错误。
- **抽象函数（AF）**精确定义如何把合法的内部表示映射为抽象值。
- 不可变 ADT 允许在不改变抽象值的前提下修改内部表示（**仁慈的副作用**）。
- **表示暴露**会同时摧毁不变式保持与表示独立性。
- **不变式必须文档化**（注释 + `checkRep()`），否则无法在工程上得到可靠保护。

对照优秀软件的三大目标：

| 目标 | 抽象函数与表示不变式的作用 |
| --- | --- |
| **避免错误（Safe from bugs）** | ADT 自主维护不变式，隔绝外部误用；显式写出 RI 并在运行时用 `checkRep()` 检查，可尽早捕获数据结构损坏。 |
| **易于理解（Easy to understand）** | RI 与 AF 清晰阐明内部表示的约束条件及其向抽象值的映射语义，消除团队成员间的隐含假设分歧。 |
| **便于修改（Ready for change）** | 抽象与表示彻底分离，使内部数据结构可以在不波及客户端的前提下自由重构或优化。 |

::: insight
表示不变式应在数据进入和离开抽象边界时被建立与检查，而不是靠所有调用者自觉维护。若某个约束需要在许多调用点重复判断，通常意味着它应该被提升为 ADT 的表示不变式，或者被编码进更精确的类型。
:::
