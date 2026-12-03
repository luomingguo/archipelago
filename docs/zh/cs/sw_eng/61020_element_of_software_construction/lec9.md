---
title: 相等性
type: lecture
lecture: 9
tags: [equality, equivalence-relation, hash-function, object-identity, mutability]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/09-equality/'
---
# Lec 9 相等性（Equality）

## TL;DR

- 相等操作在数学上必须是等价关系（自反性、对称性、传递性），否则连基于简单线性查找的集合去重都会因为插入顺序或特殊值而破坏不变式。
- 对于不可变类型，可以通过抽象函数（$AF(a) = AF(b)$）或不可区分的观察结果来定义值相等，两种定义必须一致；TypeScript 对自定义对象缺少内建值相等运算符，通常约定提供 `equalValue()` 方法。
- 可变类型同时存在观察相等（当前状态调用观察者/生成者不可区分，对应 `equalValue()`）与行为相等（包括未来任意修改操作在内都永远不可区分，对应 `===`）。
- 哈希函数必须与相等关系保持一致且随时间稳定：若两个值相等则哈希值必须相同，因此哈希表键只能使用行为相等性（Python 禁止对可变集合实现 `__hash__`，TypeScript `Set`/`Map` 的键基于 `===` 哈希）。

## 抽象值与相等语义

在之前的课程中，我们通过“由操作而非内部表示定义的类型”建立了严格的数据抽象概念。对于一个抽象数据类型（ADT），抽象函数（abstraction function）说明了如何把具体的表示值解释为抽象类型中的值；我们也看到，抽象函数的选择决定了如何编写 ADT 各个操作的实现。

本讲我们探讨如何在数据类型中定义“值的相等”这一概念：抽象函数将为我们提供一种清晰的方式来定义 ADT 的相等操作。

在物理世界中，每个对象都是独一无二的——哪怕两片看起来完全相同的雪花，在空间位置或微观结构上也存在差异。因此，两个物理实体从未真正“相等”，它们只是具有不同程度的相似性。

然而，在人类语言和数学概念的世界里，同一个事物可以有多个名字。因此我们自然会问：两个表达式何时代表“同一个东西”？例如，$1+2$、$\sqrt{9}$ 和 $3$ 都是同一个理想数学值的不同表达方式。

本讲前半部分重点讨论**不可变类型**的相等性定义——这样我们可以先在没有“状态变化”干扰的情况下理解核心概念；随后，我们将讨论扩展到**可变类型**的相等性。

## 等价关系

我们先看一个合理的相等性概念必须满足的数学性质。

定义在类型 $T$ 上的相等操作可以视为一个二元关系 $E \subseteq T \times T$：当且仅当 $(x, y) \in E$ 时，我们认为 $x$ 和 $y$ 在 $E$ 意义下相等。此外，作为相等操作，$E$ 必须是一个**等价关系（equivalence relation）**，也就是同时满足以下三条性质：

::: definition 等价关系（Equivalence Relation）
对于类型 $T$ 上的关系 $E \subseteq T \times T$，若满足：
1. **自反性（Reflexive）**：对所有 $t \in T$，都有 $(t, t) \in E$。
2. **对称性（Symmetric）**：$(t, u) \in E \implies (u, t) \in E$。
3. **传递性（Transitive）**：$(t, u) \in E \land (u, v) \in E \implies (t, v) \in E$。

则称 $E$ 是一个等价关系。
:::

以 TypeScript 的 `===` 为例，其对应的等价关系 $E$ 就是所有使 `x === y` 成立的有序对 $(x, y)$ 组成的集合。用 `===` 来写，这三条性质就是：

- **自反性**：对所有 $t \in T$，`t === t`
- **对称性**：`t === u` $\implies$ `u === t`
- **传递性**：(`t === u`) $\land$ (`u === v`) $\implies$ (`t === v`)

相等操作必须始终是一个等价关系，否则程序就会出现令人困惑的行为和难以察觉的 Bug。

::: example 阅读练习：违背等价关系带来的后果
为了观察破坏等价关系会造成什么意想不到的结果，假设我们正在设计 Python，并决定 `==` 在各种情形下的行为。下面用数组简单实现两个集合操作，它们的行为直接依赖 `==` 的语义：

```python
def is_member(x, set):
    '''
    Returns True iff x is a member of set.
    Requires that set contain only unique elements.
    '''
    for y in set:
        if x == y:
            return True
    return False

def insert(x, set):
    '''
    Insert an element into a set.
    Modifies the set so that set = set U { x }.
    Requires and guarantees that set contain only unique elements.
    '''
    if not is_member(x, set):
        set.append(x)
```

**练习 1（不要 `None`）**：假设我们规定 Python 的 `None`（类似 TypeScript 的 `null`）非常糟糕，永远不与任何值相等，即对所有 `x`，`None == x` 都为 `False`。

1. 这个决定违背了等价关系的哪条性质？
2. 在这条规则下，连续两次把同一个 `x` 插入空集合：
   ```python
   set = []
   insert(x, set)
   insert(x, set)
   print(len(set))
   print(is_member(set[0], set))
   ```
   - 当 `x` 为 `5` 时输出什么？
   - 当 `x` 为 `None` 时输出什么？

**解答与解析**：
1. 违背**自反性（reflexivity）**：取 $t = \text{None}$，`None == None` 为 `False`，不满足 $t == t$。（对称性与传递性在此规则下并未被破坏。）
2. 当 `x = 5` 时：第一次插入后 `set = [5]`，第二次 `is_member(5, [5])` 返回 `True` 不再重复插入，最终输出 `1` 和 `True`。
3. 当 `x = None` 时：第一次插入后 `set = [None]`；第二次调用 `is_member(None, [None])` 时，`None == None` 为 `False`，导致 `None` 被再次追加，破坏了集合元素唯一的后置条件！最终输出 **`2`** 和 **`False`**（连刚取出的 `set[0]` 都不被认为是集合成员）。

---

**练习 2（自动类型转换的隐患）**：假设我们规定 `==` 在左右两侧类型不同时，自动把右侧值转换为左侧类型再比较（失败则返回 `False`）。例如 `"5" == 5` 等价于 `"5" == str(5)`（为 `True`），`5 == "5"` 等价于 `5 == int("5")`（为 `True`），`5 == "abc"` 转换失败返回 `False`。但代码审查员指出，`int()` 会忽略前导零（如 `"007"`）。

1. `7 == "007"` 和 `"007" == 7` 的结果分别是什么？这违背了哪条性质？
2. 下面两段代码仅插入顺序不同，各自打印什么？
   ```python
   # 代码 A
   set = []
   insert("007", set)
   insert(7, set)
   print(len(set))

   # 代码 B
   set = []
   insert(7, set)
   insert("007", set)
   print(len(set))
   ```

**解答与解析**：
1. `7 == "007"` 等价于 `7 == int("007")`，即 `7 == 7`，结果为 **`True`**；`"007" == 7` 等价于 `"007" == str(7)`，即 `"007" == "7"`，结果为 **`False`**。这直接违背了**对称性（symmetry）**。
2. **代码 A 打印 `1`**：`set` 先存入 `"007"`，接着 `insert(7, set)` 调用 `is_member(7, ["007"])`，检查 `7 == "007"` 为 `True`，于是跳过插入，`len(set)` 为 `1`。
3. **代码 B 打印 `2`**：`set` 先存入 `7`，接着 `insert("007", set)` 调用 `is_member("007", [7])`，检查 `"007" == 7` 为 `False`，于是又把 `"007"` 插入集合，`len(set)` 变为 `2`。仅调换插入顺序就改变了集合大小！
:::

## 不可变类型的相等性

在建立了相等操作的数学基础后，我们来看抽象数据类型中的相等性，先从**不可变类型**开始。

形式上，可以用两种方式定义不可变类型上的相等性：

1. **通过抽象函数（Using the abstraction function）**：回顾抽象函数 $AF: R \to A$ 将具体表示实例映射到对应的抽象值。用 $AF$ 定义相等性，即：两个具体实例 $a$ 和 $b$ 相等，当且仅当 $AF(a) = AF(b)$。
2. **通过观察（Using observation）**：如果两个对象无法通过观察来区分——即我们能对它们调用的每一个操作都产生相同的结果——那么这两个对象就是相等的。例如集合表达式 $\{1, 2\}$ 与 $\{2, 1\}$，使用集合提供的观察者操作（基数 $|\dots|$ 与成员判定 $\in$），它们完全不可区分：
   - $|\{1, 2\}| = 2$ 且 $|\{2, 1\}| = 2$
   - $1 \in \{1, 2\}$ 为真，且 $1 \in \{2, 1\}$ 为真
   - $2 \in \{1, 2\}$ 为真，且 $2 \in \{2, 1\}$ 为真
   - $3 \in \{1, 2\}$ 为假，且 $3 \in \{2, 1\}$ 为假
   - ……以此类推

在抽象数据类型中，“观察”意味着调用对象上的操作。因此，两个不可变对象相等，当且仅当无法通过调用该 ADT 的任何操作（对不可变类型而言即任意**观察者**或**生成者**操作）将它们区分开来。

这两种相等性定义——基于抽象函数的定义与基于观察的定义——**必须彼此一致**，否则就说明设计中存在问题。

### 示例：`Duration`

下面是一个简单的不可变 ADT 示例：

```ts
class Duration {
    private readonly mins: number;
    private readonly secs: number;
    // Rep invariant:
    //    mins >= 0, secs >= 0
    // Abstraction function:
    //    AF(mins, secs) = the span of time equal to `mins` minutes plus `secs` seconds

    /** Make a duration lasting for m minutes and s seconds. */
    public constructor(m: number, s: number) {
        this.mins = m;
        this.secs = s;
    }
    /** @returns length of this duration in seconds */
    public get length(): number {
        return this.mins * 60 + this.secs;
    }
}
```

现在创建如下四个对象，其中哪些应该被视为相等？

```ts
const d_1_2  = new Duration(1, 2);
const d_1_3  = new Duration(1, 3);
const d_0_62 = new Duration(0, 62);
const e_1_2  = new Duration(1, 2);
```

请分别从“基于抽象函数的相等性”和“基于观察的相等性”两个角度思考。

::: example 阅读练习：不可变类型的 AF 相等性与观察相等性
**练习 1（`Duration` 的抽象函数与观察相等性）**：
针对上面创建的 `d_1_2`、`d_1_3`、`d_0_62`、`e_1_2`：
1. 按照抽象函数定义，哪些对象与 `d_1_2` 相等？
2. 按照观察相等性定义，哪些对象与 `d_1_2` 相等？

**解答与解析**：
- 两题答案均为：**`d_1_2`、`d_0_62`、`e_1_2`**。
- 解析：根据抽象函数，$AF(1, 2) = 62\text{ 秒}$，$AF(0, 62) = 62\text{ 秒}$，$AF(1, 3) = 63\text{ 秒}$。而 `Duration` 唯一的观察操作是 `length`，对 `d_1_2`、`d_0_62`、`e_1_2` 均返回 `62`，对 `d_1_3` 返回 `63`。抽象函数相等性与观察相等性完全一致。

---

**练习 2（`LetterSet` 的一致性检查）**：
考虑下面表示“忽略大小写的字母集合”的不可变 ADT：

```ts
/** Immutable type representing a set of letters, ignoring case */
class LetterSet {
    private readonly s: string;

    // Abstraction function:
    //    AF(s) = the set of the letters that are found in `s`
    //            (ignoring non-letters and alphabetic case)
    // Rep invariant:
    //    true

    /**
     * Make a LetterSet consisting of the letters found in chars
     * (ignoring alphabetic case and non-letters).
     */
    public constructor(chars: string) {
        this.s = chars;
    }

    ... // observer and producer operations
}
```

1. 按 `LetterSet` 的抽象函数定义，下面哪些与 `new LetterSet("abc")` 相等？
   - `new LetterSet("aBc")` / `new LetterSet("")` / `new LetterSet("bbbbbbbc")` / `new LetterSet("1a2b3c")`
2. 考虑以下候选操作：
   ```ts
   public get size(): number { ... }              // 集合大小
   public contains(letter: string): boolean { ... } // 忽略大小写是否包含该字母
   public get length(): number { ... }            // 构造字符串 s 的长度
   public union(that: LetterSet): LetterSet { ... } // 并集
   public isAllLowercase(): boolean { ... }       // s 中字母是否全为小写
   public first(): string { ... }                 // s 中的第一个字母
   ```
   - 下面哪些操作子集能使“观察相等性”与“抽象函数相等性”保持一致？
     A. 仅 `contains()`
     B. 仅 `size`
     C. `size` 和 `contains()`
     D. `length` 和 `contains()`
     E. 仅 `union()`
   - 上述 6 个操作中，哪些**明确与抽象函数矛盾**？

**解答与解析**：
1. **`new LetterSet("aBc")` 和 `new LetterSet("1a2b3c")`**。它们经 `AF` 映射后都对应集合 $\{a, b, c\}$；`""` 对应 $\emptyset$，`"bbbbbbbc"` 对应 $\{b, c\}$。
2. 一致的操作子集为 **A（仅 `contains()`）和 C（`size` 与 `contains()`）**：
   - `contains()` 单独就能测试每个字母是否在集合中，足以唯一确定抽象字母集合。
   - 仅 `size` 无法区分元素不同但大小相同的集合（如 `"abc"` 和 `"xyz"`）。
   - `length` 暴露了底层字符串长度（如 `"abc"` 长度为 3，`"aabbcc"` 长度为 6，虽然二者抽象值相等）。
   - 仅 `union()` 没有任何观察者能读出返回值内部的区别，所有 `LetterSet` 在观察上都将无法区分。
3. 明确与 `AF` 矛盾的操作为：**`length`、`isAllLowercase()`、`first()`**。它们都会对 `AF` 相等的两个实例（如 `"abc"` 与 `"CBA"` 或 `"1a2b3c"`）给出不同返回值，暴露了抽象函数本应忽略的顺序、大小写或非字母字符信息。

---

**练习 3（`MyLine` 的观察与抽象函数匹配）**：
考虑下面缺失了 `AF`/`RI` 的不可变 ADT：

```ts
/** Immutable type representing lines in the plane that are neither horizontal nor vertical. */
class MyLine {
    private readonly a: number;
    private readonly b: number;

    /**
     * Make a MyLine that passes through all the points (p[2i], p[2i+1]).
     * p must contain at least 2 points and all points in p must be collinear
     * on a line that is neither horizontal nor vertical.
     */
    public constructor(p: Array<number>) { ... }

    /** @returns the slope of the line. */
    public get slope(): number { ... }
}
```

1. 按观察相等性（唯一操作是 `slope`），哪些对象与 `new MyLine([0,0, 1,1])` 相等？
   - `new MyLine([0,0, -1,-1])` / `new MyLine([5,10, 6,11])` / `new MyLine([0,0, 1,5])` / `new MyLine([0,0, 1,1, 2,2])`
2. 以下哪些抽象函数能使 AF 相等性与观察相等性一致？
   - `AF(a,b) = 方程 y=ax+b 给出的直线`
   - `AF(a,b) = 所有斜率为 a/b 的直线的集合`
   - `AF(a,b) = 所有形如 y=ax+c（对某个 c）的直线的集合`
   - `AF(a,b) = 平面上通过 p 中所有点的直线集合`

**解答与解析**：
1. **`new MyLine([0,0, -1,-1])`、`new MyLine([5,10, 6,11])`、`new MyLine([0,0, 1,1, 2,2])`**。由于 `MyLine` 只有 `slope` 这一个观察者，所有斜率为 $1$ 的直线在观察上都不可区分（`[0,0, 1,5]` 斜率为 $5$，可区分）。
2. 一致的抽象函数是 **`AF(a,b) = 所有斜率为 a/b 的直线的集合`** 与 **`AF(a,b) = 所有形如 y=ax+c（对某个 c）的直线的集合`**。前两个反例把同一斜率但不同截距的直线（如 $y=x$ 与 $y=x+5$）映射成不同的抽象值，从而与 `slope` 给出的观察相等性发生冲突。
:::

## 引用相等 vs. 值相等

许多编程语言提供了两种语义截然不同的对象相等测试操作：

- **引用相等（Reference equality）**：测试两个引用是否指向内存中的同一块存储位置。用快照图（snapshot diagram）来说，如果两个引用的箭头指向同一个对象气泡，它们就满足引用相等。
- **值相等（Value equality）**：测试两个对象是否代表相同的抽象值——也就是本讲前面一直讨论的相等含义。

下面对比几种常见语言中针对**对象类型**的相等操作：

| 编程语言 | 引用相等 | 值相等 |
|---|---|---|
| Python | `is` | `==` |
| Java | `==` | `equals()` |
| Objective-C | `==` | `isEqual:` |
| C# | `==` | `Equals()` |
| TypeScript / JavaScript | `===` | 缺失（无内建操作） |

遗憾的是，`==` 运算符在 Python 和大多数其他语言中的含义正好相反。

TypeScript 和 JavaScript 使用严格相等运算符 `===`（triple-equals）。这两种语言中也存在双等号 `==`，但它会执行各种自动类型转换，使得它很难作为安全的相等运算符使用：由于自动类型转换，`==` 有时表现得像引用相等，有时又像类型转换后的值相等，它甚至**不是一个等价关系**（前面的练习已经展示了原因）。`==` 既不安全（not safe from bugs）也不易理解（not easy to understand），因此现代 TS/JS 程序员极力避免使用它。

同时注意，上表仅适用于**对象类型**（例如我们用来定义新 ADT 的类）。TypeScript 中的内建原始类型（primitive types，如 `number` 或 `string`）遵循不同的规则：对于 `string` 等原始类型，`===` 执行的是值相等，且根本不存在“引用相等”的概念。

对于**不可变对象类型**，测试引用相等的 `===` 通常不是我们想要的相等操作；而 TypeScript 和 JavaScript 又不像其他语言那样为对象类型提供内建的值相等操作。因此，当我们定义一个新的数据类型时，值相等是一项非常有用的操作，适合将它作为方法引入。课程中的约定是将该方法命名为 `equalValue()`：

```ts
/** Some immutable type T. */
class T {
    ...

    /**
     * @param that  value to compare `this` with
     * @returns true iff this and that represent the same abstract value.
     *    Must be an equivalence relation (reflexive, symmetric, and transitive).
     */
    public equalValue(that: T): boolean;
}
```

决定某个数据类型“值相等”的语义并正确实现 `equalValue()` 是设计者的责任。以下是 `Duration` 的 `equalValue()` 实现：

```ts
class Duration {
    ...
    public equalValue(that: Duration): boolean {
        return this.length === that.length;
    }
}
```

::: example 阅读练习：三等号过强
沿用前面创建的四个 `Duration` 对象：

```ts
const d_1_2  = new Duration(1, 2);
const d_1_3  = new Duration(1, 3);
const d_0_62 = new Duration(0, 62);
const e_1_2  = new Duration(1, 2);
```

以下哪些表达式满足 `____ === d_1_2` 为 `true`？
- `d_1_2` / `d_1_3` / `d_0_62` / `e_1_2`

**解答与解析**：
只有 **`d_1_2`**。因为 `===` 对类实例执行引用相等，而 `new Duration(...)` 每次都会在堆上分配独立的新对象，所以即使 `e_1_2` 和 `d_0_62` 与 `d_1_2` 抽象值相同，它们的引用也各不相同。
:::

### 破坏等价关系

我们必须确保 `equalValue()` 实现的相等定义确实是一个等价关系（自反、对称、传递）。如果不是，依赖 `equalValue()` 的其他操作（例如在数组中查找元素）就会表现得混乱且不可预测。你肯定不希望在编程时遇到“有时 `a` 等于 `b`，但 `b` 不等于 `a`”的数据类型——那会引发隐蔽而痛苦的 Bug。

来看一个善意地尝试“让相等更灵活”却弄巧成拙的例子。假设由于不同计算机的时钟可能略微不同步，我们想在比较 `Duration` 对象时允许一定的容差：

```ts
private static readonly CLOCK_SKEW: number = 5; // seconds

// returns true iff this and that represent the same abstract value within a clock-skew tolerance
public equalValue(that: Duration): boolean {
    return Math.abs(this.length - that.length) <= Duration.CLOCK_SKEW;
}
```

这破坏了等价关系的哪条性质？

::: example 阅读练习：近似相等与 `==` 陷阱
**练习 1（容差比较 `Equals-ish`）**：
使用上述带 `CLOCK_SKEW = 5` 的 `Duration.equalValue()`，创建：

```ts
const d_0_60 = new Duration(0, 60);
const d_1_00 = new Duration(1, 0);
const d_0_57 = new Duration(0, 57);
const d_1_03 = new Duration(1, 3);
```

1. 下面哪些表达式返回 `true`？
   - `d_0_60.equalValue(d_1_00)`
   - `d_1_00.equalValue(d_0_60)`
   - `d_1_00.equalValue(d_1_00)`
   - `d_0_57.equalValue(d_1_00)`
   - `d_0_57.equalValue(d_1_03)`
   - `d_0_60.equalValue(d_1_03)`
2. 这种 `equalValue()` 破坏了等价关系的哪些性质？

**解答与解析**：
1. 除 `d_0_57.equalValue(d_1_03)` 外全部返回 **`true`**：$|57 - 63| = 6 > 5$，因此 `d_0_57.equalValue(d_1_03)` 返回 **`false`**，其余差值均为 $0$ 或 $3$（$\le 5$）。
2. 仅破坏了**传递性（transitivity）**：自反性（$|x-x|=0 \le 5$）和对称性（$|x-y|=|y-x|$）依然成立，但 `d_0_57` 等于 `d_0_60` 且 `d_0_60` 等于 `d_1_03`，却无法推出 `d_0_57` 等于 `d_1_03`。

---

**练习 2（反例规模）**：
如果你想证明某个相等操作因为“不满足自反性”而有 Bug，最少需要几个对象构成反例？

**解答与解析**：
**1 个对象（1 object）**。自反性要求 $\forall t \in T, t = t$，只需找到单个不等于自身的 $t$ 即可推翻。

---

**练习 3（JavaScript `==` 的传递性失效）**：
给定一个空字符串和两个空数组：

```ts
const s = "";
const arr1 = [];
const arr2 = [];
```

已知 `[].toString()` 返回 `""`，根据 JS/TS `==` 规范：
1. 以下哪些返回 `true`？
   `s == s`、`arr1 == arr1`、`arr2 == arr2`、`arr1 == arr2`、`arr2 == arr1`、`s == arr1`、`s == arr2`、`arr1 == s`、`arr2 == s`
2. 仅就 `s`、`arr1`、`arr2` 上的表现而言，`==` 不满足等价关系的哪些性质？

**解答与解析**：
1. 返回 `true` 的有：**`s == s`、`arr1 == arr1`、`arr2 == arr2`、`s == arr1`、`s == arr2`、`arr1 == s`、`arr2 == s`**。
   - 两个对象 `arr1` 与 `arr2` 之间用 `==` 比较引用，指向不同数组，故 `arr1 == arr2` 和 `arr2 == arr1` 均为 `false`。
   - 字符串与数组比较时，`==` 会调用 `arr.toString()` 把空数组转为 `""`，于是 `s == arr1` 等四个跨类型比较均为 `true`。
2. 不满足**传递性（`==` is not transitive）**：`arr1 == s` 为真且 `s == arr2` 为真，但 `arr1 == arr2` 为假。
:::

## 可变类型的相等性

到目前为止，我们一直聚焦于不可变对象的相等性。那么**可变对象（mutable objects）**呢？

相等性仍然必须是一个等价关系，并且我们依然希望它尊重抽象函数和观察者操作。但对于可变对象，出现了一种新的可能：在观察之前先对其中一个对象调用修改器（mutator），可能会改变它的状态，从而在原本看起来相同的两个对象之间制造出可观察的差异。

因此，我们需要细化基于观察的定义，区分两种相等性概念：

::: definition 观察相等性 vs. 行为相等性
- **观察相等性（Observational equality）**：指两个引用在**程序当前状态**下无法被区分。客户端只能通过调用不会改变任一对象状态的操作（即只调用观察者和生成者，不调用修改器）并比较结果来试图区分它们。这测试的是两个引用在当前状态下“看起来”是否相同。
- **行为相等性（Behavioral equality）**：指两个引用在**当前以及未来的所有状态**下都无法被区分——即使对其中一个引用调用了修改器而对另一个没有调用，二者依然不可区分。这测试的是两个引用在所有未来状态中是否“表现”得完全一致。
:::

对于**不可变类型**，由于根本不存在能够改变对象状态的修改器方法，观察相等性与行为相等性是完全等价的。所以我们只需要一种相等操作——对于不可变对象类型就是前面定义的 `equalValue()`，对于不可变原始类型（如 `string`、`number`）就是 `===`。

对于**可变类型**，同时拥有这两种相等操作非常有用。在 TypeScript 中，`===` 运算符提供了**行为相等性**，而我们可以继续用 `equalValue()` 方法表示**观察相等性**：

```ts
/**
 * Some mutable type T.
 * Use === to compare elements of type T for behavioral equality.
 */
class T {
    ...

    /**
     * @param that  value to compare `this` with
     * @returns true iff this and that are observationally equivalent.
     *    Must be an equivalence relation (reflexive, symmetric, and transitive).
     */
    public equalValue(that: T): boolean;
}
```

::: example 阅读练习：数组与多重集 `Bag` 的两种相等性
**练习 1（数组的观察相等性与行为相等性）**：

```ts
const arrayA = [1, 2, 3];
const arrayB = [1, 2, 3];
const arrayC = arrayB;
```

1. 若要检验 `arrayA`、`arrayB`、`arrayC` 是否满足**观察相等性**：
   - 比较 `length`、比较 `[0]` 可以作为检验实验；调用 `arrayA[0] = 0` 或 `arrayB.pop()` **不能**用于检验当前状态的观察相等性（它们属于修改器）。
   - 结论：**`arrayA`、`arrayB`、`arrayC` 在观察相等性意义下全部相等**。
2. 若要检验三者是否满足**行为相等性**：
   - 比较 `length`、比较 `[0]`，以及先调用 `arrayA[0] = 0` 或 `arrayB.pop()` 再比较结果，**四项思维实验都有帮助**（观察操作可证伪当前差异，修改器操作可区分非别名对象）。
   - 结论：**`arrayB` 与 `arrayC` 行为相等，而 `arrayA` 与它们不相等**（因为 `arrayB` 和 `arrayC` 指向同一内存对象，修改其一会影响另一方）。

---

**练习 2（可变 ADT `Bag<Element>`）**：
`Bag<Element>` 是一个表示多重集（multiset）的可变 ADT，操作规格如下：

```ts
public constructor();                                // 构造空包
public add(e: Element): Bag<Element>;                // 添加一个 e，修改并返回 this
public remove(e: Element): Bag<Element>;             // 移除一个 e（若有），修改并返回 this
public count(e: Element): number;                    // 返回 e 出现的次数
// 使用 === 比较两个 Bag 的行为相等性
public equalValue(that: Bag<Element>): boolean;      // 返回是否观察相等
```

执行以下代码：

```ts
const b1 = new Bag<string>().add("a").add("b");
const b2 = new Bag<string>().add("a").add("b");
const b3 = b1.remove("b");
const b4 = new Bag<string>().add("b").add("a"); // 调换添加顺序
```

1. 全部执行完后，各对象的元素计数分别是多少？
   - `b1` 和 `b3` 指向同一个 `Bag` 实例，`remove("b")` 修改了 `b1` 并返回 `this`，因此 `b1.count("a") === 1`、`b3.count("a") === 1`，而 `b1.count("b") === 0`、`b3.count("b") === 0`。
   - `b2` 和 `b4` 各自包含 `"a"` 和 `"b"` 各 1 个，因此 `b2.count("a") === 1`、`b2.count("b") === 1`、`b4.count("a") === 1`、`b4.count("b") === 1`。
2. 行为相等性（`===`）测试中哪些为 `true`？
   - 仅 **`b1 === b3`** 和 **`b3 === b1`** 为 `true`，因为 `b3` 与 `b1` 是同一对象的别名。
3. 观察相等性（`equalValue()`）测试中哪些为 `true`？
   - 全部执行后，`b1`、`b3` 为 `{"a"}`，`b2`、`b4` 为 `{"a", "b"}`（`Bag` 是无序的，添加顺序不影响抽象值）。因此 **`b2.equalValue(b4)`** 和 **`b3.equalValue(b1)`** 为 `true`，而 `b1.equalValue(b2)`、`b1.equalValue(b4)`、`b2.equalValue(b3)` 均为 `false`。
:::

## 集合上的“深度相等”

TypeScript/JavaScript 中一个令人遗憾的缺失，是没有为内建集合类型（`Array`、`Set`、`Map`）提供标准的观察相等性操作。例如：

```ts
const arr1: Array<number> = [1, 2, 3];
const arr2: Array<number> = [1, 2, 3];

const set1: Set<string> = new Set(["a", "b"]);
const set2: Set<string> = new Set(["b", "a"]);
```

由于 `Array` 和 `Set` 是可变的，`===` 按预期实现的是行为相等性。在这个例子中，`arr1 !== arr2` 且 `set1 !== set2`，因为它们各自指向内存中不同的可变对象。

但语言没有提供与前文 `equalValue()` 对应的标准观察相等性运算符——没有内建语法能直接判断 `arr1` 和 `arr2` 当前是否代表相同的元素序列，或 `set1` 和 `set2` 是否代表相同的元素集合。

一些库试图弥补这一缺失，提供了“深度相等（deep equality）”操作，它不仅作用于 `Array` 和 `Set` 等集合，也作用于各种对象类型：

- Node 标准库中的 `assert.deepStrictEqual()`
- Underscore.js 及 Lodash 中的 `isEqual()`

这些操作之所以被称为“深度（deep）”，是因为它们可以逐层展开嵌套集合——例如比较类型为 `Array<Map<T, Set<U>>>` 的两个值是否观察相等。

但使用深度相等操作时**必须非常小心**。`assert.deepStrictEqual()` 的规格对 `Map` 和 `Set` 等内建集合有专门处理（例如忽略集合元素顺序），因而能正确比较这些集合的抽象值；但对于**其他对象类型**，深度相等操作只是盲目地逐字段比较内部表示（rep），对支配该表示如何解释的**抽象函数一无所知**。

当嵌套集合的叶子元素是 `number`、`string`、`boolean` 等原始类型时（例如 `Array<Map<string, Set<number>>>`），深度相等通常是安全的；但当叶子元素是像本讲中的 `Duration` 或 `Bag` 这样的自定义对象类型时，深度相等就会产生意外且错误的行为。

::: example 阅读练习：深度相等的能力与边界
**练习 1（原始类型与嵌套数组）**：
下列断言哪些会通过？
- `assert.strictEqual(1, 1)` -> **通过**（原始值 `1 === 1`）
- `assert.deepStrictEqual(1, 1)` -> **通过**
- `assert.strictEqual([1], [1])` -> **失败**（两个不同的数组引用）
- `assert.deepStrictEqual([1], [1])` -> **通过**（深度比较数组元素 `1 === 1`）
- `assert.strictEqual([[1]], [[1]])` -> **失败**（两个不同的外层数组引用）
- `assert.deepStrictEqual([[1]], [[1]])` -> **通过**（递归深度比较嵌套数组）

---

**练习 2（自定义类型 `Duration` 与深度相等失效）**：
给定 `d_0_60 = new Duration(0, 60)` 与 `d_1_00 = new Duration(1, 0)`（抽象值都是 60 秒）：

1. 下面哪些方式能正确断言两者相等？
   - `assert(d_0_60 == d_1_00)` -> 错误（引用不同）
   - `assert(d_0_60 === d_1_00)` -> 错误（引用不同）
   - **`assert(d_0_60.equalValue(d_1_00))`** -> **正确**（使用 ADT 自己按抽象函数定义的值相等操作）
   - `assert.strictEqual(d_0_60, d_1_00)` -> 错误（引用不同）
   - `assert.deepStrictEqual(d_0_60, d_1_00)` -> **错误**（`deepStrictEqual` 逐字段比较 `mins` 和 `secs`，发现 `0 !== 1` 与 `60 !== 0` 而判定不相等，完全无视 `Duration` 的抽象函数！）
2. 若把它们放进数组：`arr1 = [d_0_60]`、`arr2 = [d_1_00]`，如何正确断言两数组的观察相等性？
   - `==`、`===`、`assert.strictEqual` 均错误；`assert.deepStrictEqual(arr1, arr2)` 依然**错误**（递归到内部 `Duration` 时仍按字段比较而失败）。
   - 正确做法是 **`assert(equalValue(arr1, arr2))`**，使用针对 `Array<Duration>` 编写、内部调用 `Duration.equalValue()` 的自定义函数 `equalValue: Array<Duration> × Array<Duration> → boolean`。
:::

## 哈希函数

在大多数语言中（包括 TypeScript 和 Python），`Set` 和 `Map` 类型都是用哈希表（hash table）实现的，它能快速查找集合元素或映射键。哈希表要求集合元素类型或映射键类型提供一个哈希函数操作，用于把对象值转换为一个整数。

本节讨论哈希函数与相等性之间的相互作用。由于 TypeScript 不允许由用户自定义哈希函数，我们将使用 Python 进行说明。

在 Python 中，对象类型的相等操作通过 `__eq__(..)` 实现，类似于我们在 TypeScript 中定义的 `equalValue()`；哈希函数操作则由 `__hash__()` 实现：

```python
def __hash__(self):
    '''
    由内置函数 hash() 调用，也用于集合（set、frozenset）和字典（dict）等需要哈希的集合操作。
    __hash__() 应返回一个整数。
    唯一的要求是：比较相等的对象必须具有相同的哈希值。
    '''
```

要理解为什么 `__hash__` 必须与 `__eq__` 保持兼容，需要了解哈希表的工作原理。Python 的 `set` 和 `dict` 使用哈希表数据结构，它们依赖 `__hash__` 的正确实现来存储和查找键。

哈希表是一种“映射”（mapping）的表示形式——这种抽象数据类型把键映射到值。哈希表提供常数时间的查找，通常比树或列表更快。键不需要有序，也不需要其他特殊性质，只要提供相等比较和哈希操作即可。

哈希表的工作方式如下：它内部维护一个数组，数组长度根据预期插入的元素规模初始化。当插入一对键值时，程序计算键的哈希码（hash code），并将其映射到数组索引范围内（例如通过取模运算），然后把该值存到对应的索引位置。

哈希表的表示不变式（rep invariant）包含一条根本约束：**每个键都必须能从其哈希码所决定的数组槽位（array slot）开始被找到**。

哈希码的设计目标是把键尽可能均匀地分散到各个索引中。但偶尔还是会发生冲突——两个不同的键落到同一个索引上。因此，哈希表在每个索引槽位通常不直接只存单个值，而是存放一个键值对列表，称为**哈希桶（hash bucket）**。插入时，把键值对加入对应哈希码槽位的列表中；查找时，计算查询键的哈希码，定位到对应数组槽位，再逐一检查列表中的元素，直到找到与查询键相等的键为止。

现在就能明白，为什么 `__hash__` 的规格要求“相等的对象必须有相同的哈希码”。如果两个相等的对象拥有不同的哈希码，它们可能被放入不同的数组槽位；于是当你用与插入时相等的另一个键去查找时，就会找错槽位而导致查找失败。

一种极端但满足契约的做法是让 `__hash__` 永远返回同一个常数，这样所有对象的哈希码都一样。这确实满足规格，但在性能上是灾难性的：所有键都会挤在同一个槽位里，每次查找都会退化为沿着超长列表的线性搜索。

构造合理哈希码的标准方式是：对对象中参与决定相等性的每一个组成部分分别计算哈希码（在 Python 中调用 `hash()`），然后通过若干算术运算把它们组合起来。

（在 Java 中，该操作名为 `hashCode`，Josh Bloch 的《Effective Java》对此进行了详尽分析，并给出了编写高质量哈希函数的策略。）

不过要注意，只要满足“相等对象必须有相同哈希码”这一要求，具体使用哪一种哈希计算技巧并不会影响代码的**正确性**。不同技巧可能会因为冲突率高低而影响**性能**，但即便是一个性能较差的哈希函数，也远好于一个违背契约的哈希函数。

因此在 Python 或 Java 这类允许自定义哈希与相等操作的语言中，有一条铁律：**始终确保哈希实现与相等性一致（Always implement hashing consistent with equality）。**

### 破坏哈希表的表示不变式

现在来看可变类型的哈希函数会引发的另一类 Bug。

Python 的 `__eq__()` 实现的是观察相等性，而哈希函数必须与之一致。因此两个元素相同的不同列表对象（如 `[0, 1]` 和 `[0, 1]`）彼此相等，也具有相同的哈希值。

但可变性意味着相等性**不会随时间保持不变**。在程序某一时刻观察相等（或不等）的两个对象，在经过一次修改操作之后可能就不再相等（或变得相等）。既然哈希函数必须与相等操作一致，这就意味着哈希函数的值也会随时间变化——而这会让我们在无意中破坏依赖哈希的集合数据结构的表示不变式。

假设 Python 真的为列表提供了哈希函数，允许我们把列表放进 `set` 里，会发生什么呢？

![将可变列表存入集合并产生哈希冲突的初始状态](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec9-mutable-set-1.svg)

```python
>>> l1 = ['a', 'b']
>>> l2 = ['a']
>>> s = { l1, l2 }    # 实际上不合法，这里假设 Python 允许这样做……
>>> s
{ ['a', 'b'], ['a'] }
```

![修改可变列表之前集合中两个列表分别落在各自对应的哈希槽位](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec9-mutable-set-2.svg)

现在我们修改其中一个列表，再查看集合：

```python
>>> l2.append('b')
>>> s
{ ['a', 'b'], ['a', 'b'] }
```

![对 l2 执行 append 后集合内部出现两个完全相同元素且位于错误槽位](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec9-mutable-set-3.svg)

显然有什么东西被破坏了——集合本不该包含重复元素，但这个集合里现在出现了两个一模一样的列表。更糟的还在后面，我们试着移除其中之一：

```python
>>> s.remove(l1)
>>> s
{ ['a', 'b'] }
```

很好，成功了。那能移除另一个吗？

```python
>>> s.remove(l2)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
KeyError: ['a', 'b']
```

`KeyError`？集合居然找不到 `l2` 了！这是怎么回事？

列表是可变的。在 Python 中，`__eq__` 实现的是观察相等性，而我们假想的列表哈希函数 `__hash__()` 必须与之保持一致。当 `l2` 最初被放入集合时，它被存储在当时值 `['a']` 的 `__hash__()` 所对应的哈希桶中。随后该列表被修改为 `['a', 'b']`，它的 `__hash__()` 值很可能也跟着变了（因为必须与同样发生变化的 `__eq__()` 一致），但集合并不知道应该把它搬到另一个桶里。于是这个列表就“躲”在了错误的哈希桶中：遍历整个集合的所有元素（如打印集合）时还能看见它，但要按哈希精确查找并移除它时就会失败，因为集合会去新哈希值对应的桶里找。

当相等性与哈希值会受修改操作影响时，就会破坏以该对象为键的哈希表的表示不变式——不变式要求每个键必须能在与其 `__hash__()` 对应的哈希桶中被找到，而修改对象若能改变 `__hash__()`，就会打破这一不变式。

以上虚构的“幻觉”例子正是为了说明，为什么对于像列表这样的可变类型，Python 明确**禁止**实现 `__hash__`：

> 如果一个类定义的是可变对象并实现了 `__eq__()` 方法，它就不应该实现 `__hash__()`；因为可哈希集合的实现要求键的哈希值是不可变的（若对象哈希值改变，它就会留在错误的哈希桶中）。

Python 之所以需要这条规定，是因为 `__eq__()` 实现的是观察相等性，它在可变类型上可能随时间改变；而 `__hash__()` 绝对不能随时间改变，否则哈希表就会崩溃。

因此，**哈希必须始终基于行为相等性，以确保哈希值不随时间改变。**

因为对于不可变类型，观察相等性与行为相等性完全一致，所以 Python 只允许对不可变类型进行哈希。

### TypeScript / JavaScript 中的哈希

在 TypeScript 和 JavaScript 中，哈希函数是语言内建的，目前无法为自定义类型重写。预定义的哈希函数被设计为与 `===` 保持一致，因此**凡是使用 `===` 表示行为相等性的类型，都可以安全地作为 `Set` 的元素或 `Map` 的键**。也就是说，`Set` 元素和 `Map` 键可以是不可变的内建类型（如 `number` 或 `string`），也可以是可变的对象类型（使用引用相等）。这些类型都拥有与 `===` 一致的内建哈希函数。

但遗憾的是，我们无法在 TypeScript 中直接把**不可变对象类型**用作 `Set` 元素或 `Map` 键，因为 `Set` 和 `Map` 没有提供为不可变类型自定义相等操作或哈希函数的机制（切记 `===` 对不可变对象类型执行的是引用比较，语义是错的）。

有几种常见应对方法：

1. **驻留模式（Interning）**：一种设计模式，保证程序为每个抽象值只创建唯一一个对象实例，此后每次需要同一抽象值时都复用该实例。当每个抽象值在内存中只有唯一实例时，观察相等性就等价于引用相等性，对象的内建哈希函数（基于引用相等）也就能正确地在 `Set` 或 `Map` 中哈希并识别该对象。实现驻留模式通常需要维护一个已创建对象的缓存，以及一个在新建实例前先查询缓存的工厂函数。
2. **定义规范化的原始类型表示**：为该类型的每个抽象值定义唯一对应的原始类型表示。例如，可以将 `Date` 对象转换为时间戳数值或标准化的字符串格式，从而安全地用作 `Map` 的键。
3. **使用第三方集合库**：使用支持自定义相等操作与哈希函数的第三方库，例如 `collections.js` 或 `Immutable.js`。

## Python 与 TypeScript/JavaScript 相等性对照

下表总结了不同种类的数据类型在 Python 和 TypeScript/JavaScript 中关于相等性与哈希的行为差异：

| 类型种类 | Python | TypeScript / JavaScript |
|---|---|---|
| **不可变原始类型**<br>Python: `int`, `float`, `str`<br>TS/JS: `number`, `string`, `bigint` | `==` 表示值相等（观察与行为一致）<br>可哈希（hashable） | `===` 表示值相等（观察与行为一致）<br>可哈希（hashable） |
| **可变集合类型**<br>Python: `list`, `dict`, `set`<br>TS/JS: `Array`, `Map`, `Set` | `==` 表示值相等（仅观察）<br>`is` 表示引用相等（行为）<br>不可哈希（因为 `==` 非行为相等） | 无内建值相等（需借助第三方库）<br>`===` 表示引用相等（行为）<br>可哈希（因为 `===` 是行为相等） |
| **不可变集合类型**<br>Python: `tuple`, `frozenset` | `==` 表示值相等（观察与行为一致）<br>可哈希（因为 `==` 是行为相等） | 无内建不可变集合类型<br>（想想为什么 `ReadonlyArray` 不算？） |
| **不可变自定义类型**<br>例如 `Duration` | `==` 表示值相等（观察与行为一致）<br>可哈希（若正确实现 `__eq__` 与 `__hash__`） | `equalValue()` 表示值相等（观察与行为一致）<br>不可哈希（因为 `===` 比较引用） |
| **可变自定义类型**<br>例如 `Bag` | `==` 表示值相等（仅观察）<br>`is` 表示引用相等（行为）<br>不可哈希（因为 `==` 仅观察相等） | `equalValue()` 表示值相等（仅观察）<br>`===` 表示引用相等（行为）<br>可哈希（因为 `===` 是行为相等） |

## 工程实践清单与三大软件目标

最后总结一下不同类型在 TypeScript 中的使用准则：

- **对于不可变内建类型（如 `number`、`string`、`bigint`）**：
  - 使用 `===` 同时表达行为相等性与观察相等性（没有修改器，二者一致）。
  - 避免使用 `==`（存在隐式类型转换陷阱）。
  - 可安全用作 `Set` 元素和 `Map` 键。
- **对于不可变对象类型（如 `Duration`）**：
  - 使用 `equalValue()` 同时表达行为相等性与观察相等性。
  - 避免使用 `===`（过强，只比较引用）和 `==`（隐式转换）。
  - 不能直接用作原生 `Set` 元素或 `Map` 键，因为原生集合使用 `===` 比较对象。
- **对于可变对象类型（如 `Bag`、`Array`）**：
  - 使用 `===` 表示行为相等性。
  - 使用 `equalValue()` 表示观察相等性。
  - 避免使用 `==`。
  - 可安全用作原生 `Set` 元素或 `Map` 键。

相等性是实现抽象数据类型的重要组成部分，它直接服务于软件构造的三大核心目标：

- **避免 Bug（Safe from bugs）**：正确实现的相等性是数据类型客户端正常使用的前提，也是编写可靠单元测试的基石。
- **易于理解（Easy to understand）**：阅读规格的客户端与其他开发者会自然期望类型提供恰当的相等操作，缺失或违背直觉的相等语义会带来极大困惑。
- **便于修改（Ready for change）**：对不可变类型正确实现值相等，能够将“引用是否相同”与“抽象值是否相同”解耦，从而对客户端隐藏诸如是否共享实例（如驻留优化）等内部决策。

::: insight
相等性不是对象自带的唯一事实，而是客户端观察模型的一部分。若一个类型要作为集合元素、缓存键或唯一标识，应先明确相等关系是否会随时间变化，再设计哈希、不可变性与身份策略；否则“相等”会在不同调用场景中产生冲突。
:::
