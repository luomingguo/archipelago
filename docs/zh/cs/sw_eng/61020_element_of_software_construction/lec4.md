---
title: 接口规格
type: lecture
lecture: 4
tags: [接口规格, 前置条件, 后置条件, 异常处理, 模块化]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/04-specifications/'
---
# Lec 4 接口规格（Specifications）

## TL;DR

- 规格是客户端与实现者之间的行为契约：前置条件（`requires`）限定合法调用并由客户端负责，后置条件（`effects`）限定返回值、异常与副作用并由实现者保证。
- 行为等价取决于客户端通过规格所依赖的可观察结果，而非代码结构；契约像一道防火墙，使双方可以在各自一侧独立修改而不破坏正确性。
- 除非规格显式允许，函数参数与返回值默认禁止 `null`、默认允许空值（如 `""`、`[]`），且默认不允许修改输入可变对象。
- 异常应用于信号化可预期失败（写入 `@throws`）或暴露程序 bug（如 `TypeError`，不写入 `@throws`）；在 TypeScript 中，用 `T | undefined` 联合类型配合严格空值检查表达特殊返回结果比非受检异常更安全。

## 学习目标与课前准备

本讲完成后，你应当能够：

- 理解函数规格中的**前置条件（precondition）**与**后置条件（postcondition）**，并能够编写正确的规格；
- 依据规格而非实现细节编写正确的测试用例；
- 理解何时以及如何使用异常（exceptions）与特殊返回值。

如果使用官方课程环境学习，可在 VS Code 的 Praxis Tutor 中完成 **Comments & Assertions** 与 **Exceptions** 两个练习分类。

## 规格建立实现与客户端的契约

**规格（Specifications）**是团队协作的基石——没有规格，就不可能把实现某个函数的职责清晰地委派给别人。规格扮演着**契约（contract）**的角色：实现者有责任满足契约，而调用函数的客户端可以放心依赖契约。就像现实中的法律合同一样，规格对双方都提出要求：当规格包含前置条件时，客户端同样负有遵守义务。

本讲围绕**函数规格**展开，剖析前置条件和后置条件对实现者与客户端的意义，并讨论如何在 TypeScript 中安全、清晰地结合静态类型、TypeDoc 注释、异常和联合类型表达接口契约。

## 行为等价（Behavioral Equivalence）

假设你正在维护一个包含如下查找函数的程序，该函数返回整数在数组中的下标：

```ts
function find(arr: Array<number>, val: number): number {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === val) return i;
    }
    return -1;
}
```

`find` 在程序中有大量客户端（调用点）。你注意到实际调用大数组时，目标值往往要么靠近开头（很快找到）、要么靠近结尾（极慢，几乎扫完整张数组），于是想到一个聪明的主意——从数组两端同时向中间夹逼搜索：

```ts
function find(arr: Array<number>, val: number): number {
    for (let i = 0, j = arr.length - 1; i <= j; i++, j--) {
        if (arr[i] === val) return i;
        if (arr[j] === val) return j;
    }
    return -1;
}
```

能否安全地用新实现替换旧实现而不引入 bug？判断**行为等价（behavioral equivalence）**的关键在于：**能否在不影响正确性的前提下用一方替换另一方**。

这两个实现不仅性能特征不同，在某些输入下的输出也不同：如果 `val` 在数组中出现多次，旧版总是返回最小下标，而新版可能返回最小或最大下标。但如果 `val` 在数组中**恰好只出现一次**，两个版本的输出完全相同。假如客户端原本就只在 `val` 唯一出现时调用它，那么对这些客户端而言两个实现就是等价的。

**行为等价取决于“旁观者（即客户端）”的视角**。要确定何时允许替换实现，就必须有一份规格来明确宣告客户端可以依赖什么：

```text
find(arr: Array<number>, val: number): number
  requires: val occurs exactly once in arr
  effects:  returns index i such that arr[i] = val
```

其中 `requires` 子句规定合法调用必须满足的前提，`effects` 子句规定在合法调用下实现必须给出的行为。注意两段实现末尾都写了 `return -1`，但规格里只字未提 `-1`——因为规格只需描述合法调用下的行为；当 `find` 被合法调用时，`-1` 永远不会被执行到。

::: example 阅读练习：规格时序与行为等价判断

1. **规格建立的时机**：
   以下 5 个动作：`S`（编写上述 `find` 规格）、`T`（编写测试套件）、`I1`（编写正向搜索实现）、`C`（他人编写调用 `find` 的客户端）、`I2`（编写双端搜索实现），最不容易出 bug 的顺序是 **`S, T, I1, C, I2`**。如果在编写客户端 `C` 之后才补写规格 `S`，那么客户端可能已经暗中依赖了“返回最小下标”等未写明的旧实现行为。

2. **修改 `find` 未找到时的返回值**：
   考虑两个实现：版本 A 未找到时 `return arr.length;`，版本 B 从后往前找且未找到时 `return -1;`。
   - 若规格仍是“`val` 在 `arr` 中恰好出现一次”：**行为等价**（合法调用下两者的未找到分支均不会执行）。
   - 若规格改为“`val` 在 `arr` 中则返回满足 `arr[i] === val` 的某个下标 `i`，否则返回一个不是合法数组下标的整数 `j`”：**依然行为等价**！因为 `arr.length` 和 `-1` 都不是合法数组下标，且当 `val` 多次出现时规格同样允许返回任意匹配下标。
:::

## 为什么需要规格

`find` 示例揭示了规格如何同时服务于 **RFC（便于修改）** 和 **SFB（避免出错）**。程序中最棘手的 bug 往往源自两段代码在接口行为上的理解偏差：即使程序员脑子里各有“规格”，如果不白纸黑字写下来，团队成员就会各自假设不同的契约，出错后也很难界定故障归属（应当归责于哪段代码，而非指责个人）。

1. **对客户端而言（ETU）**：规格就像贴在黑盒外面的标签，让你无需通读源码就能理解模块功能。例如比较左侧简洁的 `find` 规格与右侧双指针实现，阅读规格显然轻松得多。
2. **对实现者而言（RFC & 性能）**：规格赋予了实现者在黑盒内部自由重构或优化实现的权利，无需通知任何客户端；同时，通过在前置条件中排除非法状态，实现者还能省去原本高昂的防御性检查，写出更高效的代码。

![规格契约作为客户端与实现者之间的防火墙解耦双方代码](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec4-firewall.svg)

契约充当了客户端与实现者之间的**防火墙（firewall）**：它对客户端屏蔽模块内部实现细节（客户端无需看源码），也对实现者屏蔽调用方的具体用法（实现者无需逐一询问客户端意图）。双方只要各自履行契约义务，就能完全独立地演进。

## 规格的结构

从抽象层面看，函数规格由三部分组成：

- **函数签名**：给出函数名、参数类型与返回值类型。
- **`requires` 子句**：描述对参数的额外限制条件。
- **`effects` 子句**：描述返回值、异常及其他副作用。

它们共同构成函数的**前置条件（precondition）**和**后置条件（postcondition）**：

::: definition 前置条件与后置条件的逻辑蕴涵
- **前置条件（Precondition）**是**客户端**的义务，规定调用函数时程序必须满足的状态——既包含签名中的参数个数与静态类型，也包含 `requires` 中的额外约束（如参数值域收窄 $x \ge 0$、参数间关系 `val` 在 `arr` 中恰好出现一次）。
- **后置条件（Postcondition）**是**实现者**的义务，规定若调用前前置条件成立，则函数结束时必须满足的状态——既包含签名中的静态返回类型，也包含 `effects` 中描述的返回值与输入的关系、抛出的异常以及对可变对象的修改。

整个契约是一个**逻辑蕴涵（logical implication）**关系：**如果**调用时前置条件成立，**那么**函数完成时后置条件必须成立。
:::

![前置条件由客户端保证、后置条件由实现保证的责任边界](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819065807250.png)

而如果在调用时**前置条件不成立**，实现者就**不再受后置条件任何约束**：此时函数行为完全未定义——它可以死循环不返回、抛出规格未提及的异常、返回任意结果，甚至随意修改传入对象。

![当客户端违反前置条件时实现不再受后置条件约束](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec4-firewall-unsat.svg)

::: example 阅读练习：逻辑蕴涵下的合法实现
针对上文 `find(arr, val)`（前置条件：`val` 在 `arr` 中恰好出现一次）：
1. 如果 `arr` 为空时返回 `0`、或抛出异常；如果 `val` 出现两次时抛出异常、甚至把 `arr` 全清零再抛异常；或者 `arr` 非空且不含 `val` 时随机改写一个元素再返回该下标——**全部都符合规格**！因为这些情况均违反了前置条件，规格不约束后续行为。
2. 即使在实现中写了“`arr[0] === val` 时继续往后找并返回最大匹配下标”，当 `val` 只出现一次时它依然正确返回 `0`，而当 `val` 出现多次时前置条件已破坏，因此同样**合法**。
3. 至于为什么实际工程中通常选择在 `arr` 为空时主动抛出异常而不是返回 `0`，依据的是上一讲的 **Fail Fast（尽早失败）** 原则。
:::

## TypeScript 中的规格与 TypeDoc

少数语言（如 [Eiffel](http://en.wikipedia.org/wiki/Eiffel_(programming_language))）把前置条件和后置条件直接内建为编译器或运行时可自动检查的语言结构。TypeScript 虽未做到这一步，但它的**静态类型声明本身就是前置条件和后置条件中由编译器自动检查并强制执行的一部分**；而类型无法表达的契约内容，则必须写在函数上方的文档注释中，依靠人工阅读、检查与测试来保证。

TypeScript/JavaScript 沿用了源自 Java 的 [TypeDoc 文档注释](https://typedoc.org/guides/doccomments/)约定：

- 用 [`@param`](https://typedoc.org/tags/param/) 子句描述参数及其前置约束；
- 用 [`@returns`](https://typedoc.org/tags/returns/) 子句描述返回值与后置承诺。

例如上述 `find` 规格在 TypeDoc 中的标准写法为：

```ts
/**
 * Find a value in an array.
 * @param arr array to search, requires that val occurs exactly once
 *            in arr
 * @param val value to search for
 * @returns index i such that arr[i] = val
 */
function find(arr: Array<number>, val: number): number
```

使用 TypeDoc 格式有两大好处：VS Code 会在调用处悬停提示中直接展示规格信息；同时可用 [TypeDoc](https://typedoc.org/) 工具一键生成 HTML API 文档。

::: example 阅读练习：TypeDoc 写法纠错与条件归属

1. **辨识有问题的 TypeDoc 写法**：
   ```ts
   /*                                                               // 问题：必须用 /** 开头
    * Check if a word is a palindrome.
    * A palindrome is a sequence of characters
    * that reads the same forwards and backwards.
    * @param string word                                          // 问题：TypeDoc 不在 @param 中写类型
    * @requires word contains only alphanumeric characters          // 问题：非标准 TypeDoc 标签
    * @effects returns true if and only if word is a palindrome   // 问题：非标准 TypeDoc 标签
    * @returns boolean                                            // 问题：只重复了返回类型，未说明含义
    */
   ```
   标准写法应以 `/**` 开头，将前置约束并入 `@param word ...`，将后置承诺写入 `@returns true if and only if ...`。

2. **分析 `endGame` 规格各行的契约归属**：
   ```ts
   /**
    * Find the winner of a standard 3x3 tic-tac-toe game.
    * @param board   a completely-full board of 'X' or 'O', in row-major order
    * @returns 'X' or 'O', or 'tie' if the board is a tie
    */
   function endGame(board: Array<Array<'X'|'O'>>): 'X'|'O'|'tie'
   ```
   - 函数签名 `function endGame(board: Array<Array<'X'|'O'>>): 'X'|'O'|'tie'`：**同时属于前置条件和后置条件**（参数类型限制了调用方，返回字面量联合类型限制了实现方）。
   - `@param board ...`：**前置条件**。
   - `@returns ...`：**后置条件**。
   - 标题行 `Find the winner ...`：既包含对参数代表的棋盘语境预设，也概括了返回值目标（在具体化为 `@param`/`@returns` 前属于整体目的说明；而在 Python docstring 范例中，`def guess(secret_word, letters_guessed):` 限定了参数个数，属于前置条件，`secret_word: string, ...` 与 `letters_guessed: ...` 属于前置条件，`returns: ...` 属于后置条件）。
:::

### 规格可以谈论什么，不能谈论什么

![规格防火墙屏蔽函数内部的局部变量与私有辅助函数](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec4-firewall-talk.svg)

函数规格可以谈论**参数**和**返回值**，但**绝不能谈论函数体内的局部变量或内部私有辅助函数**。对于规格读者而言，实现代码隐藏在防火墙之后、完全不可见（TypeDoc 生成 HTML 文档时甚至根本不展示源码）。这种信息隐藏让客户端免于依赖实现细节，只对规格负责。

## 避免 `null` 与区分空值

### 避免使用 `null`

许多语言允许变量取特殊值（如 Python 的 `None`、JS/TS 的 `null`）表示“不指向任何对象”。在默认（非严格）模式下，TypeScript 允许任何类型变量被赋值为 `null`，这在静态类型系统中是一个危险漏洞，因为 `null` 并不是合法的 `string` 或对象：

```ts
let word: string = null;
word.toLowerCase(); // 运行时抛出 TypeError
word.length;        // 运行时抛出 TypeError
```

即使数组本身非 `null`，内部元素也可能是 `null`：

![数组本身非 null 但内部元素索引 0 指向 null 的快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec4-contain-null.svg)

```ts
let words: Array<string> = [ null ];
```

由于 `null` 极易引发运行时崩溃，**除非规格显式允许，否则参数、返回值以及集合元素一律隐式禁止为 `null`**。当 TypeScript 开启 [`strictNullChecks`](https://www.typescriptlang.org/tsconfig#strictNullChecks)（6.102 课程默认开启）时，编译器会在编译期静态拦截上述 `null` 赋值错误。若确实需要允许 `null`，必须在类型中显式写出联合类型（如 `string | null`），但应极力避免。

Google 在其核心 Java 库 [Guava 的 `null` 使用规范](https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained)中指出：约 95% 的集合本就不应允许 `null`，让其尽早失败比静默容忍 `null` 更有帮助；而且 `null` 语义极其含糊（例如旧式 `Map.get(key)` 返回 `null` 既可能表示值本身就是 `null`，也可能表示键不存在）。

### 区分 `null` 与“空值（Emptiness）”

不要混淆 `null` 和**空值**：在 Python 中，`None` 与 `""`、`[]`、`{}` 截然不同——空对象只是恰好包含 0 个元素的**合法对象**，可以正常执行其类型上的全部操作（如 `len("") === 0`、`"" + "a" === "a"`），而 `len(None)` 会直接报错。

TypeScript 同理：`null` 不是合法字符串或数组，但 `""` 和 `[]` 是完全合法的值。因此，**除非规格显式禁止，空值总是允许作为参数或返回值**。

::: example 阅读练习：空集合全称命题、区间记法与空集折叠

1. **空数组的“真空真（Vacuous truth）”**：
   对于 `computeSomething(array: Array<string>): string`：
   - 传入 `[]`（空数组）：因为其中没有任何元素，所有形如“数组中每个字符串都满足……”的全称前置条件**全部在逻辑上真空成立**，因此 `[]` 满足全部四个前置条件（全大写、非零长度、Athena 用户名、`array[i].toUpperCase() === array[i]`）！
   - 传入 `[""]`（含一个空字符串的数组）：满足“只含大写字母”和“`array[i].toUpperCase() === array[i]`”，但不满足“非零长度”和“Athena 用户名”。
   - 传入 `[null]`：违反了未声明允许 `null` 时的隐式非空前置条件，全部不允许。

2. **区间记法与隐含范围**：
   若规格 `oddsInRange(a: number, b: number): Set<number>` 声明返回满足 $x \in [a, b)$ 的奇数集合，那么 **`a` 和 `b` 可以是任意数字**——并没有隐含 $a < b$ 或 $a \le b$ 的前置条件，因为当 $a \ge b$ 时，半开区间 $[a, b)$ 自然就是空集 $\emptyset$。

3. **空集合 / 空列表上的二元聚合（幺元）**：
   - 空数字集合之和：**`0`**
   - 空数字集合之积：**`1`**
   - 空布尔集合之逻辑与（AND）：**`true`**
   - 空布尔集合之逻辑或（OR）：**`false`**
   - 空字符串集合之拼接：**`""`**
   - 空集合列表之并集：**`{}`（空集）**
:::

## 测试与规格

无论黑盒测试还是白盒（玻璃盒）测试，**所有测试用例都必须严格遵守规格**。即便你的实现提供了比规格更强的保证，或者在规格未定义的输入上有特定行为，测试套件也绝不能依赖这些未承诺的细节。

例如在如下弱后置条件的 `find` 规格中：

```text
find(arr: Array<number>, val: number): number
  requires: val occurs in arr
  effects:  returns index i such that arr[i] = val
```

即使当前实现总是返回最小下标 `0`，测试用例也不能写死断言 `i === 0`，而只能验证规格承诺的性质：

```ts
const array: Array<number> = [7, 7, 7];
const i = find(array, 7);
assert.strictEqual(i, 0);        // 错误：依赖了规格未承诺的细节
assert.strictEqual(array[i], 7); // 正确：严格依据后置条件断言
```

同样，测试用例也不能调用违反前置条件的输入去测试“是否抛出异常”——因为前置条件被破坏时规格允许任意行为。如果希望把“非法输入应报错”纳入测试，就应当修改规格：移除该前置条件，并在后置条件中明确规定应抛出的异常或特殊返回值。

### 单元测试与集成测试的规格隔离

回顾搜索引擎案例（`load` 读文件、`extract` 分词、`index` 建索引）：一个函数的单元测试只应针对它自己的规格，不应因为另一个函数违背了规格而失败（例如测试 `extract()` 时不应调用 `load()`）；而集成测试则负责检验多个函数的规格之间是否兼容。仅靠集成测试无法替代系统的单元测试，因为 `index()` 只会用 `load()` 可能产出的文本去调用 `extract()`，很容易漏掉 `extract()` 输入空间的其他分区。

::: example 阅读练习：为 `gcd` 补写规格与测试边界
```ts
function gcd(a: number, b: number): number {
    if (a > b) {
        return gcd(a - b, b);
    } else if (b > a) {
        return gcd(a, b - a);
    }
    return a;
}
```
1. **Alice 应在前置条件中写入什么？**
   应写入 `a > 0`、`b > 0` 以及 `a and b are integers`（否则传入负数、0 或小数时递归会陷入死循环）；不需要写 `gcd(a, b) > 0`（循环定义，且是后置性质而非独立前提）。
2. **Bob 的测试策略**：
   若 Alice 在前置条件中加入了 `a > 0`，Bob **不应**测试负数 `a`（违反前置条件）；若 Alice 未加入 `a > 0`，Bob **应当**测试负数 `a` 以暴露该实现缺陷。
:::

## 可变函数的规格

如何在规格中描述对可变对象或 I/O 状态的副作用？看一个修改传入数组的函数 `addAll`：

```text
addAll(array1: Array<string>, array2: Array<string>): boolean
  requires: array1 and array2 are not the same object
  effects:  modifies array1 by adding the elements of array2 to the end of it,
            and returns true if and only if array1 changed as a result of call
```

1. **后置条件**同时约束两件事：`array1` 如何被修改，以及返回值何时为 `true`。
2. **前置条件**要求 `array1 !== array2`（不允许传入别名引用同一个数组）。原因显而易见：简单实现会一边从 `array2` 逐个读元素，一边 `push` 到 `array1` 末尾；若两者是同一个数组对象，遍历永远追不上增长，最终陷入死循环或耗尽内存——因为违反了前置条件，规格允许这种结果。

![addAll 传入同一数组别名时不断自我追加导致无限循环的快照图过程 1](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec4-addall1.svg)

![addAll 传入同一数组别名时不断自我追加导致无限循环的快照图过程 2](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec4-addall2.svg)

![addAll 传入同一数组别名时无限增长的快照图示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec4-addall-infinitum.svg)

对比另外两个数组函数：

- **显式修改参数（`sort`）**：
  ```ts
  /**
   * Sorts an array.
   * @param array - mutated into sorted order, so that
   *     array[i] ≤ array[j] for all 0 ≤ i < j < array.length.
   */
  function sort(array: Array<string>): void { ... }
  ```
- **不修改参数（`toLowerCase`）**：
  ```text
  toLowerCase(array: Array<string>): Array<string>
    requires: nothing
    effects:  returns a new array t, with same length as array,
              where t[i] = array[i].toLowerCase()
  ```

![可变 sort 操作的规格、实现与测试关系](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20251020235512991.png)

::: theorem 默认禁止无声明的副作用
正如未声明时默认禁止 `null` 一样，**除非规格的后置条件（或 `@param` 注释）明确说明会修改输入对象，否则默认禁止一切对输入参数的变更**。因此 `toLowerCase` 的调用方可以放心假设原数组 `array` 保持不变。
:::

::: example 阅读练习：依据规格评审 `min_value` 实现
已知规格：`min_value(array: Array<number>): number`，要求 `array.length > 0`，返回 `array` 中的最小值。在代码审查中：
- “该实现违背了规格，因为它花了 $O(n \log n)$ 时间而非 $O(n)$”：**不成立**（规格未约束时间复杂度）。
- “该实现违背了规格，因为它原地对 `array` 排了序”：**成立**（规格未允许修改输入数组）。
- “该实现违背了规格，因为空数组时它返回了 0”：**不成立**（空数组违反了 `array.length > 0` 前置条件）。
:::

## 异常（Exceptions）

异常（exception）是函数可能产生的一种输出，必要时应使用 TypeDoc 的 [`@throws`](https://typedoc.org/tags/throws/) 标签在后置条件中说明。但并非所有异常都该写入规格，必须区分两类用途：

### 1. 用于标识程序 bug 的异常（不写入规格）

例如 Python 的 `IndexError`、`KeyError`、`TypeError`，以及 TypeScript 中的 `TypeError` 或通用 `Error`。这类异常意味着客户端或实现本身存在 bug。它们**不属于函数的后置条件，不应出现在 `@throws` 中**——参数类型本身已是前置条件，若调用方设法绕过类型传入非法值，实现完全有权直接抛出 `TypeError` 而无需在规格中提前预告。

### 2. 用于表示可预期失败的异常（写入 `@throws`）

当异常用来通知调用方“一种可以预期的失败情况”（调用方可用 `try...catch` 捕获并恢复）时，**必须用 `@throws` 明确记录触发条件**。例如：

```ts
/**
 * Compute the integer square root.
 * @param x integer value to take square root of
 * @returns square root of x
 * @throws NotPerfectSquareError if x is not a perfect square
 */
function integerSquareRoot(x: number): number
```

同理，我们也可以移除 `addAll` 的前置条件 `array1 !== array2`，把它转化为后置条件里的明确异常承诺；这样一来，即使客户端意外传入了同一个数组的两个别名，函数的行为也从“未定义（可能死循环）”转变为“确定地抛出 `AliasingError`”，大大降低了排查难度：

```ts
/**
 * If array1 !== array2, adds the elements of array2 to the end of array1.
 * @returns true if array1 changed as a result
 * @throws AliasingError if array1 === array2
 */
function addAll(array1: Array<string>, array2: Array<string>): boolean
```

对比两个版本的契约变化可以看出，用 `@throws` 取代脆弱的前置条件相当于把防御责任从客户端收归函数自身，使接口更健壮；不过同时也要注意，如果 `try...catch` 的包裹范围过大，异常同样可能掩盖本应继续处理的正常逻辑。

::: example 阅读练习：异常捕获位置过粗的风险
```ts
function analyzeThings(): void {
    try {
        for (const t of allTheThings) {
            analyzeOneThing(t);
        }
    } catch (e) {
        return;
    }
}
```
若 `analyzeOneThing` 对某个元素抛出 `AnalysisError`，外层的 `try...catch` 会直接中断整个 `for` 循环并返回：程序**不会崩溃也不会显示任何报错**，而且**后续剩余的 `Thing` 对象将全部被跳过而得不到处理**。
:::

## 特殊结果与联合类型（Special Results）

异常最适合报告调用方通常无力处理的问题（例如调用方违约导致程序 bug）。但对于**调用方理应准备处理并响应的特殊结果**，不同语言有不同哲学：Java 提供了受检异常（checked exceptions），编译器强制调用方必须 `catch` 或继续向上声明 `throws`；而 **TypeScript 对异常没有任何静态检查**——如果忘记 `try...catch`，程序就会在遇到普通异常输入（如用户输入非法格式）时直接崩溃。

在 TypeScript 中，更好的替代方案是使用**[联合类型（union type）](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types)**返回特殊结果：

```ts
/**
 * Compute the integer square root.
 * @param x integer value to take square root of
 * @returns square root of x if x is a perfect square, undefined otherwise
 */
function integerSquareRoot(x: number): number | undefined
```

按惯例，`null` 表示“一个空对象引用”，应始终避免；而 `undefined` 表示“此处无值”，在开启严格空值检查后专门用来在联合类型中表达特殊返回结果。这样一来，如果调用方忘记处理 `undefined` 的可能，编译器会立刻报静态错误：

```ts
let twice = integerSquareRoot(input) * 2;  // 静态错误
if (integerSquareRoot(input) > 4) { ... }  // 静态错误
```

（不过仍需留心 `console.log(integerSquareRoot(5))` 这类接受任意类型的函数不会报错。）客户端正确处理方式包括：

1. **条件分支收窄类型**：
   ```ts
   const root = integerSquareRoot(input); // 类型为 number | undefined
   if (root === undefined) {
       // 此分支中 root 类型收窄为 undefined
       ...
   } else {
       // 此分支中 root 类型收窄为 number
       const twice = root * 2;
   }
   ```
2. **使用断言或空值合并操作符 [`??`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Nullish_coalescing)**（确信返回 `undefined` 代表程序 bug 时）：
   ```ts
   const root = integerSquareRoot(input) ?? assert.fail('root is undefined');
   // root 此处类型直接收窄为 number
   const twice = root * 2;
   ```

### 缺失的 `Map` 键与越界数组下标

这种差异也体现在内置集合中：Python 查询不存在的字典键会抛出 `KeyError`，而 TypeScript `Map<K, V>.get()` 返回 `V | undefined`。

但数组下标却存在一个默认漏洞：

```ts
const zoo = ['Tim'];
for (let i = 0; i <= 1; i++) {
    const name: string = zoo[i]; // 默认不会报静态错误！
    console.log(`Hello, ${name}!`); // 第二次打印 Hello, undefined!
}
```

默认配置下 TypeScript 假定 `zoo[i]` 总是 `string`，不检查越界返回 `undefined` 的风险；只有开启编译选项 **`noUncheckedIndexedAccess`** 后，`zoo[i]` 的类型才会变成 `string | undefined`，迫使开发者检查边界或优先用 `for...of` 避免直接索引（课程后续作业将启用该选项；另一类产生 `undefined` 的稀疏数组也应始终避免）。

## 模块与模块化规格（Modules）

除了函数级规格，TypeScript/JavaScript 和 Python 也支持更高一级的语言机制——**模块（module）**（注意区分这里语言机制层面的“模块”与广义计算机科学中的“模块”概念，二者兼容但语境不同）。

在现代 TypeScript/JavaScript 中，**每个文件就是一个模块**：模块通过 `export` 导出函数、常量或自定义类型，客户端通过 `import` 引入所需成员。**一个模块的规格就是它所有导出成员规格的集合**；未导出的函数和变量属于模块私有实现细节，客户端无法访问也绝不应依赖它们，因此不属于模块规格。Python 模块机制类似，只是不写 `export`，而是借助下划线前缀 `_` 约定与 [`__all__`](https://docs.python.org/3/tutorial/modules.html#importing-from-a-package) 控制导出边界。

## 规格如何支撑三大软件质量目标

::: example 阅读练习：综合检验 `scrabble` 规格与实现
```ts
/**
 * @param tiles     a string of 7 uppercase letters.
 * @param crossings contains only uppercase letters, without duplicates.
 * @returns an array of words where each word can be made by taking
 *          letters from tiles and at most 1 letter from crossings.
 */
function scrabble(tiles: string, crossings: string): Array<string> {
    if (tiles.length !== 7) { throw new Error("tiles must have length 7"); }
    return [];
}
```
- **前置条件**：`tiles` 和 `crossings` 类型为 `string`、`tiles` 长度为 7、`tiles` 只含大写字母、`crossings` 只含不重复大写字母。
- **后置条件**：返回类型为 `Array<string>`、满足返回单词构造规则。
- **TypeScript 静态检查的部分**：函数接受两个 `string` 参数并返回一个 `Array<string>`（字母大小写、长度 7、是否重复及运行期抛出 `Error` 均无法静态检查）。
- **该实现是否满足规格？** **不满足**——虽然在 `tiles.length !== 7` 时抛出 `Error` 并不违反规格（此时违反前置条件），但对于合法输入它总是返回 `[]`，即使存在可拼出的合法单词也不返回。
:::

规格在实现者与客户端之间建立起清晰的契约防火墙，对三大质量目标的支撑如下：

- **避免出错（Safe from bugs）**：明确记录双方依赖的假设，消除接口沟通歧义；配合静态类型与异常机制把部分契约交由机器检查，进一步减少缺陷。
- **易于理解（Easy to understand）**：简明精确的规格比阅读实现代码容易得多，节省调用者的理解成本。
- **便于修改（Ready for change）**：只要继续遵守契约，模块内部实现与客户端代码可以彼此完全独立地重构和演化。

::: insight
规格本质上是在分配责任：前置条件由客户端保证，后置条件由实现保证。把一个条件放错一侧会直接改变 API 的可用性和实现成本；因此设计规格时应先问“谁最有能力可靠地检查并处理这个条件”，而不是照着当前代码描述一遍。
:::
