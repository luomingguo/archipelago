---
title: 测试
type: lecture
lecture: 2
tags: [软件测试, 测试策略, 等价类划分, 代码覆盖率, 回归测试]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/02-testing/'
---
# Lec 2 测试（Testing）

## TL;DR

- 软件行为在输入空间上呈离散跳变而非连续渐变，穷举和随手试测都不可靠；系统化测试通过等价类划分与边界值分析，用尽量小的测试套件发现尽量多的真实缺陷。
- 单元测试把输入空间划分为互斥、完备且非空的子域并各取代表，借助 Mocha 与 `assert` 自动化校验；测试策略应在 `describe()` 中文档化，且断言只能依赖公开规格。
- 测试优先编程按“规格 → 测试 → 实现”迭代推进，在写实现前用黑盒测试发现规格歧义；随后再用白盒测试与代码覆盖率（语句、分支、路径）查漏补缺。
- 单元测试隔离单个模块以便定位故障，集成测试验证模块间接口契约；自动化回归测试在每次改动后运行全部用例，防止已修复缺陷复发。

## 学习目标

本节学习结束后，你应当能够：

- 理解测试的价值，并掌握**测试优先编程（test-first programming）**的流程；
- 从**正确性（correctness）**、**完备性（thoroughness）**和**规模（size）**三个维度评判测试套件；
- 通过**划分输入空间（partitioning）**与选取边界用例，系统化地为函数设计测试套件；
- 借助**代码覆盖率**指标评估并补充测试套件；
- 理解并区分何时使用黑盒测试与白盒（玻璃盒）测试、单元测试与集成测试，以及自动化回归测试。

## 验证（Validation）

测试是更广泛过程——**验证（Validation）**——的一部分。验证的目的是揭示程序中的问题，从而增强我们对程序正确性的信心。验证主要包含三种手段：

- **形式化推理（Formal reasoning / Verification）**：构建程序正确性的形式化数学证明。手工验证极其繁琐，自动化验证工具也仍是活跃的研究领域；但对于小而关键的模块（例如操作系统调度器、虚拟机字节码解释器或[经形式验证的文件系统](https://www.csail.mit.edu/news/crash-proof-computer-systems)），形式化验证具有重要价值。
- **代码审查（Code review）**：让他人仔细阅读你的代码并进行非正式推理，就像请人校对论文一样。详见下一讲[代码审查](./lec3.md)。
- **测试（Testing）**：在精心选择的输入上运行程序并核验结果。

## 为什么软件测试很困难

在软件工程中，有几类看似直觉、实则失效的测试思路：

1. **穷举测试（Exhaustive testing）不可行**：可能的输入空间往往大到无法穷举。例如即便是简单的 32 位浮点数乘法 `a * b`，输入组合也有 $2^{64}$ 种之多。
2. **随手试测（Haphazard testing）效果极差**：“随便跑几个输入看看能不能工作”只有在程序烂到随手一测就会挂的程度时才容易发现问题，它无法建立我们对正确性的信心。
3. **纯随机或统计测试对软件不适用**：其他工程学科（如硬件制造）可以随机抽检 1% 的硬盘来推断整批产品的缺陷率，或用 24 小时开关冰箱门 1000 次来模拟 10 年寿命。这些手段成立的前提是物理系统的缺陷在空间或时间上具有**连续性或均匀性**（临界前常出现裂纹等征兆）。但**软件行为在输入空间上是离散且不连续的**：程序可能在绝大多数输入上都正常，却在某一个单独的边界点上突然崩溃——例如著名的 [Pentium 浮点除法缺陷](https://www.willamette.edu/~mjaneba/pentprob.html)仅影响约九十亿分之一的除法运算；栈溢出、内存耗尽、整数溢出也都是突然且确定性地在特定阈值处爆发。

因此，我们必须**系统化地挑选测试用例**。随机化测试在软件工程中确实也有用武之地（通常用于后期评估常见场景的稳定性或发现边界崩溃），但它应与系统化测试结合使用，而不能替代后者。

::: example 阅读练习：大海捞针与阿里亚娜 5 号事故

1. **大海捞针（`andAll` 的差一错误）**：
   ```ts
   /**
    * @param bits an array of 32 true/false values
    * @returns the Boolean AND of all values in the array
    */
   function andAll(bits: Array<boolean>): boolean {
     let result = bits[0];
     for (let i = 1; i < 31; i++) {
       result = result && bits[i];
     }
     return result;
   }
   ```
   - 传入 32 个 `true` 时：正确返回 `true`。
   - 传入 32 个 `false`/`true` 交替的数组时：由于 `bits[0]` 为 `false`，正确返回 `false`。
   - **隐藏的 bug**：循环条件 `i < 31` 漏掉了最后一个元素 `bits[31]`（应为 `i < 32`）。
   - **穷举测试规模**：$2^{32} \approx 4.29 \times 10^9$，属于**数十亿（billions）**量级。
   - **单次随机测试捕获该 bug 的概率**：仅当 `bits[0..30]` 全为 `true` 且 `bits[31]` 为 `false` 时才会暴露错误，概率仅为 $1 / 2^{32}$！

2. **真实灾难：阿里亚娜 5 号（Ariane 5）火箭**：
   20 世纪 90 年代，欧洲航天局的阿里亚娜 5 号火箭在首次发射 37 秒后自毁，损失达 10 亿美元。原因是其制导软件复用了飞行速度更慢的阿里亚娜 4 号代码：当水平速度计算结果从 64 位浮点数转换为 16 位有符号整数时发生溢出并抛出异常，而异常处理程序出于性能考虑被禁用了，导致制导系统崩溃。
   - 这个案例说明：**即便是高质量的安全关键软件仍可能潜藏残余缺陷**，且**软件行为具有物理系统所没有的不连续突变特征**；同时需要注意，穷举所有输入在工程上不可行，而这类具体运行时数值范围溢出也无法仅靠静态类型检查捕获。
:::

## 测试优先编程（Test-First Programming）

在深入之前，先明确五个核心术语：

::: definition 模块、规格、实现、客户端与测试用例
- **模块（Module）**：软件系统中可以脱离其余部分独立设计、实现、测试和推理的单元。本讲聚焦于**函数**模块；后续课程会扩展到包含多个交互方法的类等更大模块。
- **规格（Specification / Spec）**：描述模块行为的契约。对于函数，规格包含参数类型及额外约束（如 `sqrt` 要求非负），以及返回值类型和返回值与输入的关系。在 TypeScript 中，规格由函数签名和上方的文档注释共同构成。
- **实现（Implementation）与客户端（Client）**：模块通过实现（函数体）提供行为，由客户端（调用方代码）使用，而规格同时约束双方。
- **测试用例（Test case）**：一组选定的输入，以及规格所要求的预期输出行为。
- **测试套件（Test suite）**：针对某个模块的一组测试用例集合。
:::

在**测试优先编程（test-first programming）**中，我们在编写实现代码之前就先写出规格和测试，单个函数的开发顺序如下：

1. **规格（Spec）**：编写函数签名与规格注释。
2. **测试（Test）**：依据规格编写测试用例（此时测试代码就是模块的第一个“客户端”）。
3. **实现（Implement）**：编写函数体，直到通过所有测试。

测试优先编程的最大收益在于**避免出错（safe from bugs）**。不要把测试留到开发结束、堆满一大堆未经验证的代码之后再做——届时 bug 可能藏在任意角落，调试会变得漫长而痛苦。边开发边测试要轻松得多。

::: example 阅读练习：测试优先编程的阶段划分
在针对单个函数的测试优先开发流程中，各项工作分别属于哪个阶段？
- 首次写出函数签名：**1. Spec（规格）**
- 写出函数体最后的 `return` 语句：**3. Implement（实现）**
- 写出模块的第一个客户端代码：**2. Test（测试）**（测试套件本身就是函数规格的第一个调用方）
- 首次写出规格文档注释：**1. Spec（规格）**
:::

## 系统化测试（Systematic Testing）

我们追求的是**系统化测试**——以有原则的方法挑选测试用例，使测试套件同时满足三项理想性质：

- **正确性（Correct）**：测试套件必须是规格的合法客户端，且能**无异议地通过所有合法实现**。这样我们就可以自由修改模块内部实现，而不必频繁改写测试。
- **完备性（Thorough）**：能够真正暴露实现中由程序员常见失误导致的缺陷。
- **精简性（Small）**：测试用例数量较少，编写与维护成本低，运行速度快，从而能被开发者高频运行。

用这三条标准衡量：穷举测试够完备但规模不可行；随手测试够精简但不够完备；随机测试要达到完备性只能靠堆砌海量用例。

要兼顾**完备性**与**精简性**，测试者必须切换心态：写代码时你总希望程序“能跑通”，但设计测试套件时你必须**想方设法把程序搞挂**，专挑最脆弱、最容易出错的角落去试探。这正是支持测试优先编程的另一个重要理由：面对自己已经辛苦写完的代码，人很容易手下留情；而在实现还没动笔之前就戴上“苛刻测试者”的帽子，更容易写出真正犀利的测试。

::: example 阅读练习：正确性、完备性与空测试套件
1. **什么时候称一个测试套件是“正确的”？**
   当它在**所有合法实现上都能通过全部测试用例**时（注意：如果合法实现都会被某个测试判失败，说明测试本身违背了规格，即测试错了）。
2. **什么时候称测试套件 $T_1$ 比 $T_2$ 更“完备”？**
   当 $T_1$ 至少能抓出 $T_2$ 所能抓出的全部有缺陷实现，且能多抓出一些额外缺陷实现（即失败的缺陷实现集合严格更大），而不是单纯比拼测试用例行数。
3. **对于非平凡规格，一个空测试套件（0 个用例）具有什么性质？**
   它是**正确的**（真空意义下不会错杀任何合法实现）且**精简的**（体积为 0），但它完全**不完备**（找不出任何 bug）。
:::

## 通过划分输入空间选择测试用例（Partitioning）

设计测试套件本质上是一个权衡设计问题：用例既要少到好写、好维护、跑得快，又要足够全面以捕获潜在缺陷。

![将函数输入空间划分为互不重叠子域并各选一个代表测试用例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec2-partition.png)

核心方法是将程序的**合法输入空间（input space）**划分为若干**子域（subdomain）**。这些子域共同构成数学意义上的**[划分（partition）](https://en.wikipedia.org/wiki/Partition_of_a_set)**——一组互不相交、非空、且并集完全覆盖合法输入空间的集合。随后我们从每个子域中任选一个代表作为测试用例。

子域划分的直觉在于：将程序行为相似的输入归为同一集合，每组只测一个代表即可，既能通过避免同类重复用例保持**精简**，又能迫使测试触及随手测试往往忽略的区域从而保证**完备**。需要注意，输入空间只包含**合法输入**（规格定义了行为的输入）；未定义行为的非法输入不应纳入划分。

### 示例：`abs()`

以 [`Math.abs()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/abs) 为例，其数学类型签名为 `abs : number → number`：

```ts
/**
 * @param a  the argument whose absolute value is to be determined
 * @returns  the absolute value of the argument.
 */
function abs(a: number): number
```

![Math.abs 一维输入空间按正负划分的示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec2-abs-partition.png)

`abs` 的输入是一维实数空间。根据绝对值行为，可初步划分为两个子域：`{ a | a ≥ 0 }` 与 `{ a | a < 0 }`，紧凑记法为：

```ts
// partition: a >= 0; a < 0
```

从每个子域各选一个代表即可组成测试：`a = 17` 覆盖 $a \ge 0$，`a = -3` 覆盖 $a < 0$。

### 示例：`max()`

再看两参数形式的 [`Math.max()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/max)，类型为 `max : number × number → number`：

```ts
/**
 * @param a  an argument
 * @param b  another argument
 * @returns the larger of a and b.
 */
function max(a: number, b: number): number
```

![Math.max 二维输入空间按 a 与 b 大小关系划分的示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec2-max-partition.png)

这是一个二维输入空间 $(a, b)$。根据规格，`a < b` 返回 `b`，`a > b` 返回 `a`；但只写这两个子域还不构成完备划分，还必须补上 `a = b`：

```ts
// partition: a < b; a > b; a = b
```

对应测试用例为 `(1, 2)`、`(10, -8)` 和 `(9, 9)`。

总结来说，合法的划分必须满足三条性质：

::: definition 输入空间划分的三条准则
- **互斥（Disjoint）**：任意两个子域之间没有交集。
- **完备（Complete）**：所有子域的并集完全覆盖合法输入空间。
- **非空（Nonempty）**：每个子域至少包含一个合法输入，以便从中选出测试用例。
:::

::: example 阅读练习：评估 `sqrt` 与 `gcd` 的候选划分

1. **平方根函数 `sqrt(x: number): number`（前置条件 `x >= 0`）**：
   - `// partition: x < 0; x >= 0`：**不合法**。虽然两部分在数学实数轴上互斥、也覆盖了合法空间，但 `x < 0` 落在合法输入空间之外（其中不包含任何合法输入）。
   - `// partition: x is a perfect square; x is > 0 but not a perfect square`：**合法**。`0` 属于完全平方数（$0^2$），正非完全平方数与之互斥；二者并集覆盖全部 $x \ge 0$ 且均非空。
   - `// partition: x=0, x=1, x=7, x=16`：**不完备**。四个单点互斥且非空，但漏掉了 $2, 3, 0.5, \dots$ 等绝大多数合法输入。

2. **最大公约数 `gcd(x: number, y: number): number`（前置条件 `x, y` 为整数且不全为 0）**：
   - `// partition: x and y are not both 0`：**合法但无实用价值**。只有一个包含整个合法输入空间的子域，虽满足互斥/完备/非空，却起不到细分测试行为的作用。
   - `// partition: x is divisible by y; y is divisible by x; x and y are relatively prime`：**既不互斥也不完备**。例如 `(1, 1)` 同时满足全部三个条件，`(0, 1)` 满足第一和第三个条件（不互斥）；而 `(4, 6)` 互不整除且最大公约数为 2 不互质，完全未被覆盖（不完备）。
:::

### 将边界值纳入划分

缺陷极其频繁地出现在子域交界处，常见边界包括：

- 正数与负数之间的分界点 `0`；
- 数值类型的极值与安全精度边界，如 [`Number.MAX_SAFE_INTEGER`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER) 或 [`Number.MAX_VALUE`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_VALUE)；
- 集合类型的空值，如空字符串 `""`、空数组 `[]`、空集合；
- 序列的首个元素与最后一个元素。

边界容易出错的原因主要有三点：一是程序员常犯差一错误（如误写 `<=` 代替 `<`、计数器从 0 还是 1 初始化）；二是边界往往在实现中被当作特殊情况分支处理；三是某些边界本身对应行为不连续点（例如整数超过 `Number.MAX_SAFE_INTEGER` 后突然失去精确性）。

为了确保测试套件必定包含边界，我们将边界拆成**单元素子域**。于是 `abs` 的划分更新为：

```ts
// partition:
//   a < 0
//   a = 0
//   a > 0
```

对应测试用例为 `a = 0`、`a = 17`、`a = -3`。

::: example 阅读练习：边界值选择
已知函数：
```ts
/**
 * @param winsAndLosses  a string of length at most 5 consisting of 'W' or 'L' characters
 * @returns the fraction of characters in winsAndLosses that are 'W'
 */
function winLossRatio(winsAndLosses: string): number
```
合法边界测试值应选择：`""`（最小长度 0）、`"LLLLL"`（最大长度 5 且全为 `'L'`，胜率 0）、`"WWWWW"`（最大长度 5 且全为 `'W'`，胜率 1）。`"WLW"` 属于普通内部情况而非边界；`"xxxxx"` 违反了仅由 `'W'`/`'L'` 组成的前置条件，不是合法测试输入。
:::

### 示例：`BigInt` 乘法

[`BigInt`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/BigInt) 是 TypeScript 内置的任意精度整数类型，不受 `number` 范围限制，支持 `+`、`-`、`*`、`/`、`**` 等算术操作：

```ts
let a = BigInt(Number.MAX_SAFE_INTEGER); // 2^53 - 1
let b = BigInt(4);
let ab = a * b; // 应精确等于 2^55 - 4
```

将乘法视为函数 `multiply : BigInt × BigInt → BigInt`，输入空间是所有整数对 $(a, b)$。围绕符号、乘法零元 `0`、乘法单位元 `1`，以及是否超出 `Number.MAX_SAFE_INTEGER`（16 位十进制数，能否精确放进 `number`），我们可以把单个参数划分为 6 个子域：

![BigInt 乘法二维输入空间按 6x6 笛卡尔积划分的网格图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec2-multiply-partition.png)

如果对 `a` 和 `b` 取笛卡尔积，会产生 $6 \times 6 = 36$ 个网格子域，对应 36 个测试用例（如 `(0, 0)`、`(0, 1)`、`(0, 8392)`、…、`(-10^60, -10^810)`）。

### 使用多重独立划分（Multiple Partitions）

当函数参数增多时，对每个参数取笛卡尔积会导致测试用例数随参数个数 $n$ 呈**指数级爆炸**，手工编写很快变得不可行。

![将 BigInt 乘法拆分为分别针对 a 和 b 的两个独立划分](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec2-multiply-a-b-partition.png)

更好的做法是**针对不同关注维度分别建立多个独立划分**——例如一个只看 `a` 的划分，另一个只看 `b` 的划分：

```ts
// partition on a:
//   a = 0
//   a = 1
//   a is small positive integer > 1
//   a is small negative integer
//   a is large positive integer
//   a is large negative integer
//      (where "small" fits in a TypeScript number, and "large" doesn't)
// partition on b:
//   b = 0
//   b = 1
//   b is small positive integer > 1
//   b is small negative integer
//   b is large positive integer
//   b is large negative integer
```

现在同一个测试用例可以同时覆盖多个划分中的子域，因此只需 **6 个测试用例**即可完全覆盖这两个划分的所有子域。

不过，把 `a` 和 `b` 独立划分后，可能遗漏两参数之间的**交互行为**（例如两数相乘结果的符号）。为此可以再增加第三个划分专门捕获交互特征：

![为 BigInt 乘法增加 a 与 b 符号交互的第三个划分](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec2-multiply-sign-partition.png)

```ts
// partition on signs of a and b:
//   a and b are both positive
//   a and b are both negative
//   a positive and b negative
//   a negative and b positive
//   one or both are 0
```

即便加到了三个划分（分别有 6、6、5 个子域），精心挑选下仍然**只需 6 个测试用例**就可以覆盖全部子域，而不必用到 $6 \times 6 \times 5$ 个用例。在测试优先编程起点，覆盖各独立划分的精简测试集已经能在规模与完备性之间取得极佳平衡；必要时再对关键维度做笛卡尔积（注意互斥子域组合会在笛卡尔积中被自然消去）。

::: example 阅读练习：多重划分、笛卡尔积与输出空间划分

1. **拆分单一复合划分**：
   上例对 `a` 的 6 子域划分其实混合了“正负号”、“特殊边界 0/1”和“数量级大小”三个关注点，可拆分为三个合法独立划分：
   - `partition on a: 0, positive, negative`
   - `partition on a: 1, !=1`
   - `partition on a: small (fits in a number), large (doesn't fit in a number)`

2. **覆盖子域 vs. 覆盖笛卡尔积**：
   - 若只需**覆盖这三个划分中的每一个子域**：只需 **3 个** `a` 的值即可（例如：`0` 覆盖 `{0, !=1, small}`；`1` 覆盖 `{positive, 1, small}`；`-2^60` 覆盖 `{negative, !=1, large}`）。
   - 若要**覆盖这三个划分的笛卡尔积**：理论组合数为 $3 \times 2 \times 2 = 12$，但其中部分子域互斥（`0` 不可能是 `1` 或 `large`；`1` 不可能是 `negative` 或 `large`），实际可行的合法组合共有 **6 种**（恰好对应原本的 6 子域划分）。

3. **按输出特征表达输入划分**：
   有时按输出描述划分更直观，例如 `// partition on a*b: 0, positive, negative` 本质上对应输入空间的三分法 $\{ (a, b) \mid ab = 0 \}$ 等：
   - 对于 `a: 0, + , -`、`b: 0, + , -`、`a*b: 0, + , -` 三个划分：最少需要 **4 个**测试用例（例如 `(0, 0)`、`(1, 2)`、`(-1, -2)`、`(-1, 2)`，才能同时覆盖 `b < 0`、`b > 0`、`a*b > 0` 与 `a*b < 0`）。
   - 对于 `abs(x)` 的两个划分（值与 `x` 相同/不同；结果符号为 0/正）：只需 **2 个**用例即可覆盖（例如 `x = 0` 和 `x = -3`）。

4. **字符串切片反转 `reverseEnd(text: string, start: number): string`（要求 `0 <= start <= text.length`）**：
   - 合理的 `start` 划分：`start = 0; 0 < start < text.length; start = text.length`（非空 `text` 下覆盖两端边界及内部位置）。
   - 合理的 `text` 划分：`text.length = 0; text.length > 0`，以及按待反转片段奇偶性划分 `text.length - start = 0; text.length - start is odd; text.length - start is even (> 0)`。
:::

## 自动化单元测试（Automated Unit Testing）

经过良好测试的程序会为每个独立模块编写单元测试（unit test）。让单元测试真正高频跑起来的关键是**完全自动化**：由测试驱动器（test driver / test runner）自动调用模块并校验结果，只输出“全部通过”或“哪些用例失败”，而绝不是交互式人工输入检查。

不同语言有各自的单元测试框架（Java 的 [JUnit](https://junit.org/junit5/)、Python 的 [unittest](https://docs.python.org/3/library/unittest.html)），JavaScript/TypeScript 生态中常用的是 [Mocha](https://mochajs.org/)。

在 Mocha 中，一个测试用例写成 `it(名称, 回调函数)`，在函数体中调用待测模块并用 Node.js [`assert`](https://nodejs.org/api/assert.html#assertvalue-message)、[`assert.strictEqual`](https://nodejs.org/api/assert.html#assertstrictequalactual-expected-message) 或 [`assert.throws`](https://nodejs.org/api/assert.html#assertthrowsfn-error-message) 等函数断言结果；一组测试用例组织在 `describe(模块名, 回调函数)` 中：

```ts
describe("Math.max", function() {
  it("covers a < b", function() {
    assert.strictEqual(Math.max(1, 2), 2);
  });

  it("covers a = b", function() {
    assert.strictEqual(Math.max(9, 9), 9);
  });

  it("covers a > b", function() {
    assert.strictEqual(Math.max(10, -9), 10);
  });
});
```

::: pitfall `assert.strictEqual` 的参数顺序与集合比较限制
1. **参数顺序**：`assert.strictEqual(actual, expected, message?)` 的第一个参数必须是**实际返回值**，第二个参数必须是**预期值**（通常是常量）；写反会导致失败提示信息颠倒混淆。加上第三个可选描述字符串会让报错更清晰。
2. **数据结构的相等性陷阱**：`strictEqual` 对 `number`、`string` 等基本类型有效，但比较数组、集合、映射或对象字面量时会失败（例如 `assert.strictEqual([1], [1])` 报错），因为它检查的是对象引用标识而非内容相等。
   - 若确切知道预期结构，应使用 [`assert.deepStrictEqual`](https://nodejs.org/api/assert.html#assertdeepstrictequalactual-expected-message)；但切记 **`deepStrictEqual` 只适用于由基本类型组成的内置 `Array`、`Set`、`Map` 和普通对象字面量，不要用于自定义类实例**。
   - 若合法答案不唯一（如随机返回集合中任一元素），应改用基础 `assert(...)` 和 `assert.strictEqual(...)` 直接验证结构属性。
:::

即使有 Mocha 这样的自动化框架，**好用例仍需人来设计**，自动生成高质量测试用例至今仍是计算机科学的研究难题。

::: example 阅读练习：编写恰当的 Mocha 断言

1. **补全 `Math.abs(-3)` 断言**：`assert.strictEqual(result, 3);`（注意实参在前、期望在后）。
2. **测试随机抽取函数 `pickRandomly(set)`**：不应断言等于某个固定元素（如 `-3`），而应断言返回值属于该集合并附上可读的失败诊断信息：
   `assert(set.has(result), "expected result from {" + Array.from(set) + "} but actually was " + result);`
3. **验证 `actual` 为仅含 `"hello"` 的 `Set`**：除 `assert.deepStrictEqual(actual, new Set(["hello"]))` 外，等价的充要属性断言组合是 `assert(actual.has("hello"));` 加上 `assert.strictEqual(actual.size, 1);`（注意 `actual.values()` 返回迭代器而非数组，直接 `strictEqual(..., ['hello'])` 会失败）。
:::

## 测试策略文档化实践

将测试策略明确记录在测试套件中至关重要，这能使测试的完备性对阅读者透明，并帮助开发者快速识别划分或子域覆盖的遗漏。推荐在 `describe()` 函数体顶部通过注释说明策略框架，把每个输入划分与对应子域清晰列出，方便同行在代码审查时对照核验：

```ts
describe("max", function() {
  /*
   * Testing strategy
   *
   * partition:
   *   a < b
   *   a > b
   *   a = b
   */

   it(...); // test cases here
   it(...);
});
```

在策略注释放置完毕后，每个 `it()` 测试用例的名称也应明确标注它具体覆盖了哪几个子域；这样一旦测试失败，或者测试集需要扩展新边界，维护者无需通读断言就能立刻定位受影响的子域：

```ts
it("covers a < b", function() {
  assert.strictEqual(Math.max(1, 2), 2);
});
```

对于涉及多个维度的复杂操作（如 `BigInt` 乘法），可同时组合笛卡尔积策略与独立子域覆盖策略——先对需要全面交互组合的维度取笛卡尔积，再对额外的交叉性质（如两数符号组合）使用单划分覆盖，从而在保持用例数量可控的同时覆盖关键交互路径。具体在编写注释时，建议把“笛卡尔积覆盖”的维度与“只需各自至少覆盖一次”的维度分成两段清晰列举，再在每条 `it(...)` 用例标题里逐一列出其所命中的子域标签，便于后续评审者核对是否存在未覆盖的盲区：

```ts
describe("multiplication", function() {
  /*
   * Testing strategy
   *
   * cover the cartesian product of these partitions:
   *   partition on a: positive, negative, 0
   *   partition on b: positive, negative, 0
   *   partition on a: 1, !=1
   *   partition on b: 1, !=1
   *   partition on a: small (fits in a TypeScript number), or large (doesn't fit)
   *   partition on b: small, large
   *
   * cover the subdomains of these partitions:
   *   partition on signs of a and b:
   *      both positive
   *      both negative
   *      different signs
   *      one or both are 0
   */

  it("covers a = 1, b != 1, a and b both positive", function() {
    assert.strictEqual(BigInt(1) * BigInt(33), BigInt(33));
  });

  it("covers a is positive, b is negative, "
      + "a fits in a number, b fits in a number, "
      + "a and b have different signs", function() {
    assert.strictEqual(BigInt(73) * BigInt(-2), BigInt(-146));
  });
});
```

通过这种“顶层策略总览 + 单例覆盖标签”的双层文档结构，测试套件本身就成为了规格边界与等价类划分的活文档：一方面，当团队新增一条规格需求（例如补充极大负数的特殊边界）时，维护者可以先在顶部策略注释里补充新子域，再按需增补对应 `it(...)` 用例；另一方面，代码审查者只需扫一眼顶部划分与所有 `it(...)` 标题，就能迅速判断测试集是否既满足正确性又兼顾精简性与完备性，而不必逐行逆向猜测每个测试魔法数字背后的设计意图。在 6.102 的所有作业与项目里，清晰且诚实地写明 `Testing strategy` 注释也是代码审查的必查项之一：如果策略里列出了某个子域却找不到对应 `it(...)` 用例，或者用例名与实际输入不符，都会被评审者直接指出。

::: example 阅读练习：策略注释在测试文件里的摆放位置
以 Mocha 测试套件测试 `max(a, b)` 为例，三段文档应各自放在何处？
- **参数 `a` 的输入划分说明**：放在传给 `describe()` 的回调函数体顶部的块注释 `/* Testing strategy ... */` 中。
- **短语 `"covers a < b"`**：作为第一个字符串参数传给具体的 `it("covers a < b", ...)` 测试用例。
- **注释 `"@returns the max of a and b"`**：放在被测函数 `max()` 自身定义正上方的规格注释中（而不是测试文件里）。
:::

## 黑盒测试与白盒（玻璃盒）测试

- **黑盒测试（Black box testing）**：仅根据函数的**规格**来划分输入空间和挑选测试用例，不参考具体实现代码。上述 `abs`、`max` 与 `BigInt` 乘法示例都属于黑盒测试；按测试优先开发时，此时实现代码甚至还未编写。
- **玻璃盒 / 白盒测试（Glass box testing）**：在已知函数**内部实现**的前提下补充测试用例。例如：若实现依据输入规模切换不同算法，则应围绕算法切换阈值划分测试；若实现内部维护了缓存，则应测试重复输入以验证缓存命中逻辑。又比如，若 `BigInt` 乘法内部用十进制或 $2^{32}$ 进制（[`Uint32Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint32Array)）数字数组表示大整数，白盒测试就需要补充按“内部数组长度（单数字 vs. 多数字）”划分的用例。

::: pitfall 白盒测试依然不能依赖规格未承诺的细节
做白盒测试时，必须确保用例的断言依然忠于规格，**不能强求规格并未规定的实现行为**。例如规格只说“格式错误时抛出异常”，即便当前实现恰好抛出 `TypeError`，测试也不能硬性要求必须是 `TypeError`，否则会剥夺实现者日后修改异常类型的自由。
:::

::: example 阅读练习：识别白盒测试边界
```ts
function sort(values: Array<number>): void {
    if (values.length < 10) {
        radixSort(values);
    } else if (values.length < 1_000_000_000) {
        quickSort(values);
    } else {
        mergeSort(values);
    }
}
```
在只看规格的情况下，`values = []` 属于黑盒边界；而长度为 10 的数组 `values = [9, 8, 7, 6, 5, 4, 3, 2, 1, 0]` 恰好踩在 `values.length < 10` 的实现算法切换阈值上，属于典型的**白盒测试边界用例**。
:::

## 测试覆盖率（Coverage）

衡量测试套件在多大程度上执行了程序代码，称为**覆盖率（coverage）**，主要有三个层级：

1. **语句覆盖率（Statement coverage）**：每条可执行语句是否都至少被一个测试用例执行过？
2. **分支覆盖率（Branch coverage）**：每个控制分支（如 `if`、`while` 或[三元条件运算符 `?:`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Conditional_Operator)）的真假两个方向是否都至少走过一次？
3. **路径覆盖率（Path coverage）**：程序中所有可能的分支组合路径是否都至少走过一次？

![Istanbul / c8 代码覆盖率报告中的语句高亮与分支 I/E 标记示例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/68531bee7ee24.png)

覆盖率严格性排序为：**路径覆盖率 > 分支覆盖率 > 语句覆盖率**。在工业界，100% 语句覆盖率是常见目标（但往往因不可达的防御性断言而难以完全达到）；100% 分支覆盖率非常理想，航空等安全关键行业甚至要求更严格的 [MC/DC（修正条件/判定覆盖）](https://en.wikipedia.org/wiki/Modified_condition/decision_coverage)；而 100% 路径覆盖率由于组合数随分支数指数爆炸，现实中通常不可行。

标准工作流是：先通过黑盒测试写出初始套件，再用 TypeScript/JavaScript 的覆盖率工具（如 [c8](https://www.npmjs.com/package/c8)）测量覆盖情况，通过白盒测试补齐未执行到的关键语句与分支。在 HTML 报告中：

- **绿色行**：已被执行（左侧数字表示执行次数）；
- **红色行**：尚未执行；
- **`I` / `E` 图标**：分支仅走过单侧（`I` 表示 `if` 真分支未执行，`E` 表示 `else` 假分支未执行）。

::: example 阅读练习：覆盖率层级与 `hailstone.ts` 实验
1. **单用例 `getVowelsIn("aeiou")`**：
   循环体中每个字符都在 `"aeiou"` 内，因此 `if (letters.indexOf(vowel) !== -1)` 每次都为真，`vowelsFound += vowel;` 也被执行——达到了 **100% 语句覆盖**，但未达到 100% 分支覆盖（`if` 从未走假分支）和 100% 路径覆盖。
2. **冰雹序列覆盖率观察**：
   - 当初始 `n = 3` 时，序列经过 `3 → 10 → 5 → 16 → 8 → 4 → 2 → 1`，`if` 与 `else` 分支都会走过，`n = n / 2` 为**绿色**。
   - 当初始 `n = 16` 时，序列一路除以 2（`16 → 8 → 4 → 2 → 1`），`n = 3 * n + 1` 从未执行，显示为**红色**。
   - 当初始 `n = 1` 时，`while (n !== 1)` 条件直接为假，整个循环体都会显示为**红色**。
:::

## 单元测试与集成测试

至今我们讨论的都是尽量隔离单个模块进行的**单元测试**。隔离测试让调试极其高效：某个模块的单元测试失败时，可以确信问题大概率就在该模块内部。

与之相对，**集成测试（Integration test）**同时测试多个模块的组合乃至整个系统。如果只有集成测试，一旦失败就只能满程序大海捞针。但集成测试同样不可或缺，因为故障常常出在**模块之间的接口衔接处**（例如上游返回格式与下游预期不匹配）。如果各模块先有充分的单元测试建立信心，集成失败时的排查范围就会大大缩小。

以搜索引擎为例（包含读文件的 `load(filename)`、分词的 `extract(s)` 以及建索引的 `index(filenames)`）：
- 切忌在 `extract` 的测试里调用 `load` 读取文件再喂给 `extract`——一旦失败无法区分是 `load` 错还是 `extract` 错。正确的做法是在 `extract` 测试中直接传入字面量字符串，保持隔离。
- 像 `index` 这样的高层模块天然会调用 `load` 和 `extract`；在大型工程中可以通过构造桩函数（stub）或[模拟对象（mock object）](https://en.wikipedia.org/wiki/Mock_object)（如 TypeScript 的 [Jest](https://jestjs.io/) 或 Python 的 [unittest.mock](https://docs.python.org/3/library/unittest.mock.html)）进一步隔离，不过在 6.102 中通常直接结合独立单元测试与集成测试使用。

::: example 阅读练习：披萨制作中的测试分类
制作披萨包含面团、酱汁、配料三个“模块”：
- 单独烘烤面团品尝酥脆度：**单元测试**。
- 购买现成香料调制酱汁并单独品尝：**单元测试**。
- 把酱汁和配料铺在面饼上一起烘烤，检查湿料下饼底是否仍能烤熟：**集成测试**。
:::

## 自动化回归测试（Automated Regression Testing）

拥有自动化测试后，每次改动代码都必须重新运行全部测试。无论是修 bug、加新功能还是性能优化，都极易破坏原有行为，导致**退化（regression）**。每次改动后都运行全部测试的做法称为**回归测试（regression testing）**。

每当发现并修复一个 bug 时，都应当把触发该 bug 的输入作为一条新测试用例永久加入自动化套件中（通常以 Bug 编号命名，如 `it("covers bug #1079")`），这种用例称为**回归测试（regression test）**。这不仅能丰富测试集，还能防止未来改代码时重蹈覆辙——这正是**测试优先调试（test-first debugging）**的核心流程。

自动化测试与回归测试几乎总是相辅相成：只有高度自动化，才可能高频运行全量回归测试；例如每次 `git add/commit/push` 前、性能优化重写函数后、测量覆盖率时以及修复 bug 后，都应当运行全量测试。

## 迭代式测试优先编程

高效的软件工程从来不是线性一次成型的，而应采用**迭代式测试优先编程（iterative test-first programming）**——随时准备回退并修订前期产物：

1. 写出函数规格；
2. 编写测试并借此检验规格（发现规格错误、歧义或边界遗漏时立即修正）；
3. 编写实现并借此检验规格与测试（遇到难以满足的契约或遗漏分区时继续迭代）。

由于返工几乎必然发生，**不必追求某一步一步到位再往下走**：面对大规格可以先写核心子集跑通闭环；面对复杂测试先挑关键分区；面对精巧算法（如二分查找）可以先写一个朴素的暴力实现（如线性查找）来验证规格和测试套件本身没错，之后再放心地实现高效但易错的版本。

迭代式开发是 [Agile](https://en.wikipedia.org/wiki/Agile_software_development) 与 [Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development)) 等现代软件工程方法的基石。与学生在考场或作业中“从头写到尾争取一次完美”的线性习惯不同，工程思维强调尽快做出粗略可用的初版并持续打磨，留出推翻重做的余地。

## 随机化测试技术

在项目后期，当系统化测试已验证主要逻辑后，随机生成的测试用例常用于补充压测：

- **[模糊测试（Fuzz testing）](https://en.wikipedia.org/wiki/Fuzzing)**：向函数或完整程序投喂大量随机输入，由于不知道具体正确输出，主要检查程序是否干净运行、不崩溃且正常报错。
- **[基于属性的测试（Property-based testing）](https://fast-check.dev/)**：更加系统化（如 TypeScript 的 `fast-check`）。它按前置条件过滤并生成贴近真实分布的随机输入，然后验证输出满足某些比完整后置条件更弱的**通用属性**（例如验证字符串切片结果必定是原串的子串）。模糊测试可视作“期望属性为不崩溃”的特例。

## 测试如何支撑三大软件质量目标

本讲的核心工具链与思维方法对 6.102 三大质量目标的贡献如下：

- **避免出错（Safe from bugs）**：测试直接用于发现缺陷；测试优先开发能在引入 bug 后立刻暴露问题；回归测试防止历史缺陷复发。
- **易于理解（Easy to understand）**：系统化的测试策略注释把用例设计逻辑与覆盖范围清晰呈现给读者。
- **便于修改（Ready for change）**：正确的测试套件只依赖规格而不绑定实现细节，让代码得以安全重构；自动化回归测试则为性能调优与功能扩展提供信心保障。

::: insight
覆盖率回答的是“哪些代码被执行过”，不是“实现是否满足规格”。更可靠的测试设计从行为契约和风险出发：先找可能被误解的边界、失效模式和状态组合，再用覆盖率检查是否遗漏了实现路径。
:::
