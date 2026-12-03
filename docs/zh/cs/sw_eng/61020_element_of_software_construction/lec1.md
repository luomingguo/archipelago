---
title: 静态检查
type: lecture
lecture: 1
tags: [静态类型, 类型系统, TypeScript, 不可变性]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/01-static-checking/'
---
# Lec 1 静态检查（Static Checking）

## TL;DR

- 静态检查在程序运行前依据类型规则发现错误，能尽早拦截类型误用、拼写与返回缺失等缺陷，减少缺陷在运行时悄然传播。
- TypeScript 在 JavaScript 上叠加了编译期静态类型，但外部输入与运行时语义仍沿用 JavaScript：数组越界、映射缺失返回 `undefined`，除零返回 `Infinity`，且 `number` 存在 53 位安全整数精度与浮点误差陷阱。
- 区分值不可变性（如 `string`、`ReadonlyArray<T>`）与引用不可重赋值（`const`），并把编译器无法检查的假设写进规格注释，是工程化开发而非“黑客式编程”的基础。
- 静态类型同时服务于软件工程的三大目标——避免错误（SFB）、易于理解（ETU）与便于修改（RFC），但语言选择仍需结合问题与生态权衡。

## 学习目标

本讲围绕以下两个核心主题展开：

- 静态类型（Static typing）
- 优秀软件的三大性质（The big three properties of good software）

## 引入示例：冰雹序列（Hailstone Sequence）

我们以**冰雹序列**作为贯穿本讲的示例，其定义如下：从某个正整数 $n$ 出发，

- 若 $n$ 为偶数，则下一项为 $n / 2$；
- 若 $n$ 为奇数，则下一项为 $3n + 1$；
- 当序列到达 $1$ 时停止。

几组具体示例如下：

- `2, 1`
- `3, 10, 5, 16, 8, 4, 2, 1`
- `4, 2, 1`
- `2^n, 2^(n-1), …, 4, 2, 1`
- `5, 16, 8, 4, 2, 1`
- `7, 22, 11, 34, 17, 52, 26, 13, 40, …?`（这个序列会在何处终止？）

由于奇数分支会让数值增大，序列在最终降到 1 之前可能上下起伏。数学界猜想“所有冰雹终将落到地面”——即无论从哪个正整数 $n$ 开始，序列最终都会到达 1——但这至今仍是一个著名的未解数学难题（[Collatz 猜想](https://en.wikipedia.org/wiki/Collatz_conjecture)）。它之所以被称为冰雹序列，是因为冰雹在云层中上下翻飞，直到积累足够重量才坠落地面。

### 计算冰雹序列

下面用 Python 和 JavaScript/TypeScript 分别编写从起始值 $n = 3$ 开始计算并打印冰雹序列的代码，以便对照语法差异：

```python
# Python 实现
n = 3
while n != 1:
    print(n)
    if n % 2 == 0:
        n = n / 2
    else:
        n = 3 * n + 1

print(n)
```

```ts
// JavaScript（或 TypeScript，这段代码在两种语言中都能合法运行）
let n = 3;
while (n !== 1) {
    console.log(n);
    if (n % 2 === 0) {
        n = n / 2;
    } else {
        n = 3 * n + 1;
    }
}
console.log(n);
```

JavaScript 中表达式和语句的基本语义与 Python 非常接近，例如 `while` 和 `if` 关键字的行为一致。但从 Python 过渡时需要注意几个关键语法点：

- **条件括号**：JavaScript 要求在 `if` 和 `while` 的条件外加上圆括号 `(...)`。
- **分号结尾**：JavaScript 语句以分号 `;` 结尾。虽然技术上分号是可选的（因为 JavaScript 有[自动分号插入规则 ASI](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Lexical_grammar#automatic_semicolon_insertion)），但 ASI 存在隐晦的边界陷阱，容易导致意外行为与 bug，因此始终显式写分号是良好习惯。
- **花括号与缩进**：JavaScript 使用花括号 `{ ... }` 划分代码块，而不是依赖缩进。但即便语言本身不解析多余空白，你依然应当始终对齐缩进——编程不仅是在与编译器对话，也是在与人类读者沟通，人类需要靠缩进看清结构。

::: pitfall 比较运算符的陷阱：`===` 与 `!==`
注意上面的 JavaScript 代码使用了 `===` 和 `!==`，而不是 Python 中的 `==` 和 `!=`。原因是 JavaScript 的 `==` 和 `!=` 会执行各种[隐式类型转换](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Equality#description)，强行让左右两侧变得可比较——例如 `0 == ""` 在 JavaScript 中居然为 `true`，非常反直觉。

严格相等运算符 `===` 和 `!==` 则安全且可预测得多（`0 === ""` 为 `false`）。专业的 JavaScript/TypeScript 开发者只应使用 `===` 与 `!==`，这是从 Python 迁移过来最容易踩中的陷阱之一。
:::

## 类型（Types）

严格来说，本课程使用的不是纯 JavaScript，而是 **TypeScript**——它在 JavaScript 基础上扩展了在程序中声明类型的能力。例如，我们可以显式指定变量 `n` 的类型为 `number`：

```ts
let n: number = 3;
```

::: definition 类型（Type）与操作（Operation）
**类型**是一组值以及可在这些值上执行的操作的集合。**操作**则是接收输入并产生输出（有时还会修改输入自身的值）的函数。
:::

TypeScript 内置的基本类型包括：

- `number`：同时表示整数和浮点数。
- `boolean`：逻辑真假值 `true` 或 `false`。
- `string`：字符序列。

操作的书写语法多种多样，但无论形式如何，我们都把它们看作函数：

- **作为运算符**：如 `a + b` 调用的是 `+ : number × number → number`（箭头前表示两个输入参数的类型，箭头后表示输出类型）。
- **作为类上的函数**：如 `Math.sin(theta)` 调用 `sin : number → number`。注意这里的 `Math` 不是实例对象，而是包含 `sin` 函数的类/命名空间。
- **作为对象的方法**：如 `str1.concat(str2)` 调用 `concat : string × string → string`。
- **作为对象的属性**：如 `str.length` 调用 `length : string → number`（注意属性后没有括号）。

对照来看，TypeScript 的 `str.length` 与 Python 的 `len(str)` 执行的是同一个操作——接收字符串并返回长度——只是语法不同。

有些操作是**重载（overloaded）**的，即同一个操作名可用于接受不同参数类型的函数。例如 TypeScript 中的 `+`：用于数字时 `5 + 3` 得到 `8`；用于字符串时则执行拼接，`"5" + "3"` 得到 `"53"`。不仅运算符可以重载，方法与函数在包括 TypeScript 在内的许多语言中也支持[函数重载](https://en.wikipedia.org/wiki/Function_overloading#Languages_supporting_overloading)。

## 静态类型（Static Typing）

TypeScript 是一种**静态类型语言**。变量可以在**编译期**（程序运行之前）被赋予类型，编译器据此推导表达式的类型：如果 `a` 和 `b` 均声明为 `number`，编译器就能断定 `a + b` 也是 `number`。VS Code 等编辑器会在你写代码的同时实时完成这种推导与检查，让你在敲键盘时就立刻看到错误提示。

相比之下，JavaScript 和 Python 是**动态类型语言**，这类类型检查被推迟到**运行时**（程序真正执行到那一行时）才发生。

静态类型是**静态检查（static checking）**的一种具体形式，即在编译期检查 bug。消除缺陷是本课程的核心主线之一，而静态检查正是第一道防线。它能挡住一整类常见错误——由“对错误类型的参数调用操作”引发的 bug。例如写了 `"5" * "6"` 这样试图把两个字符串相乘的错误代码时，静态类型检查会在编码阶段立即报错，而无需等到程序运行时才暴露。

### 编译期静态类型与运行时动态类型

静态类型声明用于在编译期完成静态检查，但加上静态类型并不会改变“程序在运行时的行为由实际值驱动”这一事实。在冰雹序列中，即使声明 `let n: number = 3;`，运行时的初始值依然是具体的 `3`，而非泛泛的任意 `number`。

当某个静态类型覆盖了多种可能的运行时类型时，尤其要记住这一区分：例如一个静态类型为 `Animal` 的变量，在运行时实际持有的对象可能是 `Dog`、`Fish` 或 `SpottedOwl`。

实际上，与许多静态类型语言一样，TypeScript 在编译后会**擦除所有静态类型信息**——编译器生成的产物就是纯 JavaScript：

```ts
// 待编译的 TypeScript 源码
function hello(name: string): string {
    return 'Hi, ' + name;
}
let greeting: string = hello('types');
```

```js
// 编译生成的 JavaScript 代码
function hello(name) {
    return 'Hi, ' + name;
}
let greeting = hello('types');
```

### 动态类型语言对静态类型的支持

正如 TypeScript 为动态类型的 JavaScript 加上了静态类型，Python 3.5 及以上版本也引入了[类型提示（PEP 484）](https://www.python.org/dev/peps/pep-0484/)：

```python
# 带类型注解的 Python 函数
def hello(name: str) -> str:
    return 'Hi, ' + name
```

借助 [Mypy](https://mypy-lang.org/) 或 [Pyright](https://microsoft.github.io/pyright/) 等工具，开发者同样无需运行代码就能对 Python 代码做静态类型检查。这体现了软件工程界的广泛共识：**静态类型对于构建和维护大型软件系统至关重要**。

向动态类型语言添加静态类型的演进方式被称为**[渐进式类型（gradual typing）](https://en.wikipedia.org/wiki/Gradual_typing)**：允许代码的一部分写明静态类型声明，另一部分暂时省略，从而让早期实验性原型能够平滑演进为大规模、稳定、可维护的系统。

## 静态检查、动态检查与无检查

语言能够提供的自动检查可以分为三个层级：

- **静态检查（Static checking）**：在程序运行之前自动发现 bug。
- **动态检查（Dynamic checking）**：在程序执行过程中自动发现 bug。
- **无检查（No checking）**：语言完全不帮你找错，要么靠你自己小心留意，要么直接算出错误结果。

显然，**能静态捕获优于动态捕获，能动态捕获优于完全不检查**。

通常来说，**静态检查**可以捕获以下几类问题：

- **语法错误**：如多余标点或拼写错乱的关键字。即便是 Python 这类动态类型语言也会做语法静态检查（例如缩进错误在程序开始运行前就会报错）。
- **名称拼写错误**：如把 `Math.sin(2)` 误写成 `Math.sine(2)`。
- **参数个数错误**：如调用 `Math.sin(30, 20)`。
- **参数类型错误**：如传入字符串 `Math.sin("30")`。
- **返回值类型错误**：如声明返回 `number` 的函数却写 `return "30";`。

总体而言，静态检查擅长发现与**变量类型**（在 TypeScript 中即编译期已知的允许值集合）有关的错误，但通常无法发现涉及该类型中**某个具体取值**的错误。

而**动态检查**则通常用于捕获具体取值层面的错误，例如：

- **特定非法参数值**：如 `x / y` 在 `y === 0` 时无意义，但编译器无法提前得知运行时 `y` 是否恰好为 0；Python 会在运行时抛出 `ZeroDivisionError`。
- **非法类型转换**：当具体字符串内容无法解析为目标类型时（如 Python 的 `int("hello")` 抛出 `ValueError`）。
- **下标越界或键缺失**：如 Python 中 `"hello"[13]` 抛出 `IndexError`，`{'a': 1}['b']` 抛出 `KeyError`。

::: pitfall TypeScript 运行时几乎不做这些动态检查
上述动态检查例子全部来自 Python。在 TypeScript 中，静态检查由 TypeScript 完成，但**运行时行为完全由 JavaScript 提供**——而 JavaScript 的设计者在许多场景下选择了**完全不做检查**：

- 当字符串或数组下标越界、或 `Map` 中找不到键时，JavaScript 返回特殊值 `undefined`，而不是像 Python 那样抛出异常。
- 当除数为 0 时，JavaScript 返回表示无穷大的特殊数值，而不是报错。

“无检查”比动态报错更危险，因为 `undefined` 或 `Infinity` 这类特殊值会继续参与后续计算，直到在远离真正出错位置很远的地方才引爆故障，极大增加定位成本。
:::

### 意外陷阱：`number` 并非真正的数学实数

与许多编程语言一样，TypeScript 的数值类型存在与直觉整数、实数不符的边界行为，导致一些本应由动态检查拦下的错误根本不会被发现：

- **整数精度受限**：TypeScript 中所有 `number` 底层都是浮点数，因此极大整数只能近似表示。只有在 $(-2^{53}, 2^{53})$ 开区间内的整数才能精确表示；超出该范围后，浮点表示只保留最高位的二进制有效数字。例如在 TypeScript 中，`(2**60 + 1) === 2**60` 的结果竟然为 `true`——本应报错或进位的运算静默算出了错误结果。安全整数边界可通过内置常量访问：
  - `Number.MAX_SAFE_INTEGER`（约为 $2^{53} - 1$，约 $10^{16}$）：最大可精确表示的安全整数。
  - `Number.MIN_SAFE_INTEGER`（约为 $-(2^{53} - 1)$，约 $-10^{16}$）：最小可精确表示的安全整数。
- **特殊非数值**：`number` 类型包含若干并非实数的特殊值：
  - `Number.NaN`（Not a Number，例如对负数开平方 `Math.sqrt(-1)` 的结果）。
  - `Number.POSITIVE_INFINITY`（打印为 `"Infinity"`，如正数除以 `0`）。
  - `Number.NEGATIVE_INFINITY`（打印为 `"-Infinity"`，如负数除以 `0`）。
- **上溢与下溢**：TypeScript 无法表示绝对值过大或过于接近 0 的数：
  - `Number.MAX_VALUE`（约 $10^{308}$）：可安全表示的最大正数；更大则静默上溢为 `Infinity` 或 `-Infinity`。
  - `Number.MIN_VALUE`（约 $10^{-324}$）：可安全表示的最小正数；更小则静默下溢为 `0`。

::: pitfall 区分大写的 `Number` 与小写的 `number`
上述特殊常量都挂在首字母大写的包装类 `Number` 上；但在声明变量、参数或返回值的静态类型时，**永远不要写 `Number`**，而应始终使用小写的基本类型 [`number`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#the-primitives-string-number-and-boolean)。
:::

::: example 阅读练习：判断错误在何时被发现
判断以下 5 段有缺陷的 TypeScript 代码分别表现为**静态错误**、**动态错误**，还是**无报错但结果错误 / 死循环**：

1. **字符串拼接赋给数值变量**：
   ```ts
   let n: number = 5;
   n = n + ".0";
   ```
   **结论**：**静态错误**。`n + ".0"` 的结果类型为 `string`，无法赋值给声明为 `number` 的变量 `n`，编译期即被拦截。

2. **大奇数平方**：
   ```ts
   let odd: number = 2**30 - 1;         // 一个奇数
   let oddSquared: number = odd * odd;  // 奇数的平方本应仍是奇数
   ```
   **结论**：**无报错，结果错误**。$(2^{30} - 1)^2 = 2^{60} - 2^{31} + 1$ 远超 `Number.MAX_SAFE_INTEGER`（$2^{53} - 1$），最低位精度丢失，导致 `oddSquared` 变成一个偶数，但运行时不会有任何报错。

3. **除以零**：
   ```ts
   let sum: number = 7;
   let n: number = 0;
   let average: number = sum / n;
   ```
   **结论**：**无报错，结果错误**。`7 / 0` 在 JavaScript/TypeScript 中求值为 `Infinity`（其静态类型仍属 `number`），不抛出异常。

4. **十进制小数累加误差**：
   ```ts
   let x: number = 0;
   x += 0.1; x += 0.1;
   x += 0.1; x += 0.1;
   x += 0.1; x += 0.1;
   x += 0.1; x += 0.1;
   x += 0.1; x += 0.1;
   // 数学上 x 应为 1.0
   ```
   **结论**：**无报错，结果错误**。二进制浮点数无法精确表示 `0.1`，十次累加后 `x` 约为 `0.9999999999999999`，而非精确的 `1.0`。

5. **跨越安全整数边界的循环**：
   ```ts
   let n: number = 2**53 - 1000;
   while (n !== 2**53 + 1000) {
       n = n + 1;
   }
   ```
   **结论**：**无报错，死循环**。当 `n` 自增到达 $2^{53}$ 后，由于 IEEE 754 双精度浮点数在此量级的相邻可表示数间距已变为 `2`，`2**53 + 1` 会被舍入回 `2**53`，于是 `n` 永远卡在 $2^{53}$ 无法抵达终止条件。
:::

## 数组与函数封装

### 用数组保存冰雹序列

为了让程序把冰雹序列保存进数据结构而不仅仅是打印输出，我们可以使用数组类型 `Array<number>`（可变长序列，类似于 Python 的 `list`）：

```ts
let array: Array<number> = [];
let n: number = 3;
while (n !== 1) {
    array.push(n);
    if (n % 2 === 0) {
        n = n / 2;
    } else {
        n = 3 * n + 1;
    }
}
array.push(n);
```

### 封装为函数与规格注释

把上述逻辑封装为可复用函数时，除了参数与返回值类型声明，还应附上规格注释：

```ts
/**
 * Compute a hailstone sequence.
 * @param n  starting number for sequence.  Assumes n > 0.
 * @returns hailstone sequence starting with n and ending with 1.
 */
function hailstoneSequence(n: number): Array<number> {
    let array: Array<number> = [];
    while (n !== 1) {
        array.push(n);
        if (n % 2 === 0) {
            n = n / 2;
        } else {
            n = 3 * n + 1;
        }
    }
    array.push(n);
    return array;
}
```

请特别留意函数上方 `/** ... */` 形式的文档注释——它是该函数的**规格（specification）**，用于描述操作的输入前提与输出承诺。好的规格应当简洁、清晰、精确，且**重点补充函数类型签名尚未表达的信息**：例如这里不需要重复说明“返回值是一个数字数组”（因为函数签名里的 `: Array<number>` 已经写明），但必须说明“序列以 `n` 开头、以 `1` 结尾”以及前提条件 `n > 0`，因为类型系统无法表达这些业务语义。我们会在后续课程系统学习如何设计规格，但从现在起就需要开始阅读并实践它。

::: example 阅读练习：函数返回值的静态检查
已知函数签名为 `function hailstoneSequence(n: number): Array<number> { ... }`，若在函数体末尾分别出现以下 `return` 语句，TypeScript 编译器会判定合法还是静态错误？

- `return array;`：**合法**（`array` 类型为 `Array<number>`）。
- `return [];`：**合法**（空数组字面量可匹配期望返回类型 `Array<number>`；虽然逻辑不对，但类型静态合法）。
- `return ["8", "4", "2", "1"];`：**静态错误**（返回的是 `Array<string>`，与 `Array<number>` 不匹配）。
- `return Array<number>;`：**静态错误**（`Array<number>` 是类型写法而非运行时值表达式）。
- `return new Array<number>();`：**合法**（构造并返回了一个类型为 `Array<number>` 的空数组）。
- `return;`：**静态错误**（返回 `undefined` / `void`，不满足 `Array<number>` 返回类型）。
- 函数体末尾完全没有 `return` 语句：**静态错误**（声明了非 `void` 返回类型的函数必须确保所有路径都有返回值）。
:::

## 可变值与不可重赋值引用

变化是“必要的恶”，优秀的程序员会尽量限制代码中发生变化的成分，因为意外修改是 bug 的温床。**不可变性（Immutability）**——即有意在设计上禁止某些内容在运行时发生变化——是本课程的核心设计原则。

不可变性包含两个正交维度：**值本身是否可变**，以及**引用（如变量）是否可重赋值**。

### 值不可变性：`string` 与 `ReadonlyArray`

**变更（Mutation）**指修改一个值内部包含的内容。一旦创建后内容永远不可改写的类型称为**不可变类型（immutable type）**。在 Python 和 TypeScript 中，`string` 都是不可变类型：你无法把已有字符串改长、改短或替换其中某个字符，只能构造一个包含修改结果的新字符串。

相反，TypeScript 的 `Array` 与 Python 的 `list` 一样属于**可变类型**：可以原地增、删、替换元素。Python 还提供了不可变序列 `tuple`；TypeScript 没有内置不可变元组类型，但提供了 **`ReadonlyArray<T>`**——一种剔除了所有变更方法的只读数组视图类型。当把变量或返回值类型声明为 `ReadonlyArray<T>` 后，调用 `push()`、`splice()` 或执行 `arr[i] = ...` 元素赋值都会直接触发编译器报错，因为 `ReadonlyArray` 类型中根本不包含这些变更操作。

### 引用不可重赋值：`const`

**重赋值（Reassignment）**指改变变量箭头指向的对象。Python 允许任意变量被重新赋值，而 TypeScript 允许用 `const` 声明**不可重赋值引用**（常量）：变量只能被赋值一次，之后绝不能重新赋值。

```ts
const n: number = 5;
```

如果 TypeScript 编译器无法确信你的 `const` 变量在运行时只会被赋值一次，就会报静态错误。因此，`const` 由编译器提供静态检查保障。应养成**尽可能多地使用 `const`** 的习惯：与类型声明一样，`const` 是重要的代码文档，既方便人类读者理解意图，又由编译器自动核验。

::: example 阅读练习：`const` 与 `ReadonlyArray`
1. **哪些变量可以声明为 `const`？**
   在 `hailstoneSequence` 函数中，局部变量 `array` 从未被重新赋值（`array.push(n)` 是在修改数组对象内部的元素，而不是让 `array` 指向另一个数组），因此应当写为 `const array: Array<number> = [];`。而形参 `n` 在循环体内部被重新赋值（`n = n / 2` 与 `n = 3 * n + 1`），因此不能使用 `const`。

2. **如果把 `hailstoneSequence` 中的 `Array` 全改为 `ReadonlyArray`**：
   ```ts
   function hailstoneSequence(n: number): ReadonlyArray<number> {
       let array: ReadonlyArray<number> = [];
       while (n !== 1) {
           array.push(n); // 静态错误！
           ...
       }
       array.push(n);     // 静态错误！
       return array;
   }
   ```
   `let array: ReadonlyArray<number> = [];`、`while` 条件以及 `return array` 本身都合法，但两处 `array.push(n)` 均会引发静态编译错误，因为 `ReadonlyArray` 上不存在 `push` 方法。
:::

## 编写文档化的假设与工程化习惯

### 记录假设的双重意义

把类型写下来其实是在记录对变量的**假设**：例如 `n: number` 记录了“`n` 永远指向数字”，TypeScript 会在编译期替你核验整个程序中没有任何地方违反这一假设。把变量声明为 `const` 同样是一种文档——声明该变量初始化后永不重赋值，也由编译器静态检查。而对于 TypeScript 无法自动检查的假设（例如 `n > 0`），我们必须在规格注释中用文字明确写出来。

为什么要不厌其烦地写下假设？因为编程处处依赖隐含前提；如果不写下来，你自己很快会遗忘，后续需要阅读或修改代码的同事更无从得知，只能靠猜。写程序永远同时面向两个目标：

1. **与计算机对话**：先说服编译器程序在语法和类型上自洽，再保证运行时逻辑正确。
2. **与人类对话**：让代码易于理解，确保未来某人（很可能是几个月后的你自己）能够顺利修复缺陷、改进实现或适配新需求。

### 黑客式编程 vs. 工程化开发

课程初学阶段写出的脚本式代码往往偏“黑客式（hacking）”，其典型特征是盲目乐观：

- ❌ **一次写完大段代码再统一测试**。
- ❌ **把所有假设都记在脑子里**，默认自己和调用者永远不会忘，不写入代码或注释。
- ❌ **假设不会出 bug**，或者即使出了也很容易找到并修好。

而**软件工程（software engineering）**恰恰相反，工程师是“悲观主义者”：

- ✅ **渐进式开发**：每次只写一小段代码，边写边测（后续课程将引入测试优先编程）。
- ✅ **显式记录假设**：把代码依赖的前提条件清晰文档化。
- ✅ **防御性编程**：借助静态检查等工具防范愚蠢的失误——尤其是防范我们自己犯错。

::: example 阅读练习：识别代码假设与可静态检查性
考察下面这段 Python 函数：

```python
from math import sqrt

def fun_fact_about(person):
    if sqrt(person.age) == int(sqrt(person.age)):
        print("The age of " + person.name + " is a perfect square: " + str(person.age))
```

1. **这段代码无报错运行所依赖的假设有哪些？**
   - `person` 必须是一个具有 `age` 和 `name` 实例属性的对象（成立）。
   - `person.age` 必须是非负数（成立，否则 `sqrt` 会抛出数学域错误）。
   - `person.age` 必须是整数？（**不需要**：即使 `person.age` 是浮点数如 `2.5` 或 `4.0`，代码也能无报错执行完，只是 `sqrt(2.5) == int(sqrt(2.5))` 为假）。
   - `person.name` 必须是字符串（成立，否则 `"The age of " + person.name` 拼接会报错）。

2. **如果用 TypeScript 改写，哪些假设可以由类型声明记录并被编译器静态检查？**
   - `person` 具有 `age` 和 `name` 字段、且 `person.age` 为 `number`、`person.name` 为 `string`：**均可静态检查**（例如定义为 `{ age: number, name: string }`）。
   - `person.age` 必须是非负数：**无法**由 TypeScript 基本类型系统静态检查，必须写入规格注释并在必要时做运行时防卫。
:::

## 软件工程的三大目标与选型权衡

### 6.102 的三大核心目标

本课程的根本目标是学会构建满足以下三项性质的软件：

1. **避免出错（Safe from bugs, SFB）**：既要求**当前正确性（correctness）**，也要求**未来防御性（defensiveness）**——在后续演进中依然不容易被改出缺陷。
2. **易于理解（Easy to understand, ETU）**：代码必须向未来的维护者清楚传达意图。未来的维护者很可能是几个月或几年后的你自己——如果不写清楚，你很快就会忘光自己的设计。
3. **便于修改（Ready for change, RFC）**：软件总在不断变化。好的设计让改动局部化、代价低；糟糕的设计则往往迫使你推翻重写大量代码。

软件还有其他重要维度（如性能、可用性、安全性），有时会与这三项目标发生权衡；但在软件构造实践与本课程中，这三者始终居于核心地位。学习每一项语言特性、工程实践和设计模式时，都值得追问它如何服务于这三大目标。

::: example 阅读练习：特性与三大目标的对应关系
结合本讲内容，判断以下机制各自主要帮助达成哪项软件目标：

- **促进避免出错（SFB）**：动态检查、`const` 变量、静态类型（数值溢出属于破坏正确性的缺陷来源，显然不是帮助避免出错的特性）。
- **促进易于理解（ETU）**：注释中写明的假设、`const` 变量、静态类型（运算符/函数重载本身如果使用不当反而可能增加理解负担，并非直接服务于 ETU 的核心手段）。
- **促进便于修改（RFC）**：注释中写明的假设、函数模块化封装、静态类型。
:::

### 为什么本课程选用 TypeScript

既然先修课 6.101（原 6.009）已经使用 Python，为什么 6.102 要转向 TypeScript / JavaScript？

- **安全性（SFB）**：TypeScript 提供强有力的静态检查（主要是类型检查，也包括“确保声明了返回类型的函数确实返回了值”等控制流检查）。学习良好的软件工程原则时，在静态检查严格的语言里更容易建立清晰边界与习惯。
- **普适性与前端/全栈能力**：TypeScript 编译为纯 JavaScript，后者广泛用于科研、教育和工业界，既能运行在浏览器中，也能运行在服务器端（Node.js）甚至桌面端应用。
- **现代且丰富的类型系统**：相比 Java，TypeScript 所需的模板代码更少、类型表达力更强，非常适合构建现代 UI 与 Web 应用——其[类型系统能力](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)甚至足以在类型层面完成令人惊叹的计算。
- **多语言工程素养与生态**：优秀的程序员必须掌握多种语言，因地制宜选择工具（MIT 后续课程或实习中还会用到 Java、C/C++、Scheme、Ruby、Haskell 等）。JavaScript 拥有与 Python 旗鼓相当的庞大库生态和免费开发工具链（VS Code、编译器、测试框架、覆盖率工具、代码风格检查器等），TypeScript 可无缝复用这一生态。

当然，押注 JavaScript 生态也有客观遗憾：JavaScript 历史悠久、体量庞大，背负了来自 C/C++ 的旧包袱（例如过时且易出错的 [`switch`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/switch) 语句）；早期语言设计也遗留了一些臭名昭著的缺陷（例如导致 `0 == ""` 为 `true` 的弱类型转换规则、`[] + []` 莫名其妙得到空字符串，以及运行时动态检查偏弱）。TypeScript 修复了其中一部分问题，但未能彻底消除全部历史包袱，因此许多危险特性在现代工程实践中已被弃用。

总体而言，TypeScript 是当前学习“安全、清晰、可演进软件构造”的务实载体。更重要的是，你从这门课带走的并非某门具体语言的语法细枝末节，而是能够穿越语言潮流的通用工程原则：**安全性、清晰度、抽象能力与工程直觉**。

## 静态检查如何支撑三大软件质量目标

回到本讲的核心概念——**静态检查**，它与课程三大目标的对应关系可以概括为：

- **避免出错（SFB）**：在程序运行前捕获类型误用、拼写错误与缺失返回等缺陷，缩短缺陷传播链。
- **易于理解（ETU）**：类型注解和 `const` 直接把关键假设显式写在代码中，成为由编译器自动核验的接口文档。
- **便于修改（RFC）**：当你重构函数签名或数据结构时，静态检查器会立刻指出所有需要同步修改的调用点，大幅降低大型代码库的演进风险。

::: insight
类型系统最有价值的地方不是减少键盘输入，而是把一部分设计约束变成持续执行的检查。它尤其擅长保护模块边界和重构过程；对于外部数据是否合法、数值是否符合业务范围等语义问题，仍需要规格、验证和测试共同承担。
:::
