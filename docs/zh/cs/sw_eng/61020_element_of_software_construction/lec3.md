---
title: 代码审查
type: lecture
lecture: 3
tags: [代码审查, 重构, 代码质量, DRY, 可维护性]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/03-code-review/'
---
# Lec 3 代码审查（Code Review）

## TL;DR

- 代码审查是由非原作者对源代码进行系统化同行检查，兼具发现缺陷、统一代码规范与促进团队知识共享三重作用。
- 消除重复（DRY）、在关键假设处注释、尽早失败（Fail Fast）、消除魔法数字与魔法字符串，以及保持“单变量单用途”，都能显著降低误用与漏改风险。
- 避免使用全局变量、避免在底层函数中直接打印而非返回结果、避免为特例编写冗余分支，并控制模块、函数与代码行的长度。
- 审查后的重构应坚持小步迭代、利用静态类型检查定位影响面、每次改动后跑全量测试并及时提交版本控制。

## 学习目标与课前准备

本讲重点练习两项核心工程技能：

- **代码审查（Code review）**：系统化地阅读与讨论他人编写的代码。
- **优秀代码的通用原则**：识别在任何编程语言、任何项目中都值得关注的坏味道（bad smells）与改进方法。

如果使用官方课程环境学习，可在 VS Code 的 Praxis Tutor 中继续完成 **Variables**、**More Types**、**Library Types** 与 **More Statements** 四个练习分类。

## 代码审查的角色与目标

**代码审查（Code review）**是指由非原作者对源代码进行的细致、系统化的检查，类似于请他人校对论文。它主要服务于两个目标：

1. **改进代码**：发现现有 bug、预判潜在缺陷、检查代码清晰度，并核对是否符合项目的编码规范。
2. **改进程序员**：开发者在互相评审中交流语言新特性、设计决策、编码标准与工程技巧。在开源社区中，大量技术讨论就发生在 Pull Request 的评审过程里（例如 [TypeScript 官方仓库的 PR 讨论](https://github.com/microsoft/TypeScript/pull/3622)）。

Apache、Mozilla 等开源项目以及 Google、Microsoft 等工业界团队都将代码审查作为强制环节——例如 [Google 的代码审查流程](https://google.github.io/eng-practices/review/)规定，未经另一位工程师评审签字的代码不得合入主仓库。在众多带有流行口号的软件工程流程（如 Agile、Scrum）中，代码审查是少数具备扎实实证证据的实践之一：研究者 [Hillel Wayne 汇总的研究结果](https://threadreaderapp.com/thread/1120495752969641986.html)指出，代码审查可以发现 70%–90% 的软件缺陷，且绝大多数一线工程师认为它极具价值。

在 6.102 课程中，作业代码审查通过 [Caesar](https://caesar.mit.edu/) 系统完成（具体规则见课程官网 [Code Reviewing 指南](https://web.mit.edu/6.102/www/sp26/general/code-review.html)）。

### 编码风格规范

大多数公司和大型项目都有详细的编码风格指南，甚至会细致规定缩进空格数以及花括号、圆括号的换行位置——这类细节极易引发工程师之间的“[圣战（holy wars）](https://wiki.c2.com/?HolyWar)”。

6.102 不强制唯一的风格指南，但若你是 JavaScript / TypeScript 新手，推荐参考以下两份资料：

- [Idiomatic JavaScript](https://github.com/rwaldron/idiomatic.js)（以可读性著称）
- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)（针对 TypeScript 的规范）

VS Code 内置了代码格式化工具（右键菜单选择 **Format Document**），其默认规则与 Google 风格接近。本课程不强求花括号必须放在哪一行，但有两条硬要求：**个人代码前后必须保持自洽**，以及**必须遵守所在团队或项目的现有约定**——如果你每次改一个文件就顺手把整份文件格式化成个人喜好，队友会非常反感。

更重要的是，本讲关注的是比“花括号换行”更深刻、直接服务于 **SFB / ETU / RFC** 三大质量目标的通用代码准则（后续课程还会把规格、抽象数据类型与表示不变式、并发与线程安全纳入代码审查清单）。

## 带有异味的示例 #1：`dayOfYear`

程序员常把写得糟糕的代码称为带有“坏味道（bad smell）”，需要通过“代码卫生（code hygiene）”清理掉。下面先看第一段充满坏味道的代码：它的设计目标是给定某年某月某日，计算出这一天属于当年的第几天（例如 1 月 1 日是第 1 天，2 月 1 日是第 32 天，以此类推），但在短短几十行实现中却同时埋下了大量可读性、维护性与正确性方面的严重隐患：

```ts
function dayOfYear(month: number, dayOfMonth: number, year: number): number {
    if (month === 2) {
        dayOfMonth += 31;
    } else if (month === 3) {
        dayOfMonth += 59;
    } else if (month === 4) {
        dayOfMonth += 90;
    } else if (month === 5) {
        dayOfMonth += 31 + 28 + 31 + 30;
    } else if (month === 6) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31;
    } else if (month === 7) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30;
    } else if (month === 8) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31;
    } else if (month === 9) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31;
    } else if (month === 10) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30;
    } else if (month === 11) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30 + 31;
    } else if (month === 12) {
        dayOfMonth += 31 + 28 + 31 + 30 + 31 + 30 + 31 + 31 + 30 + 31 + 31;
    }
    return dayOfMonth;
}
```

接下来几节将逐一拆解这段代码里的具体问题：可以看到短短三十余行里同时集中了大量代码复制（例如重复出现的月份天数累加表达式和 `dayOfMonth +=`）、缺失的月份编号约定说明（调用方无从知晓 `month` 是从 0 还是从 1 开始）、未加防护的参数顺序陷阱（日与月颠倒也不会报错）、满屏无法自解释的魔数累加（如 `59` 和 `90`），以及被原地覆写的输入参数 `dayOfMonth`（参数中途改变语义），非常适合作为代码审查的综合训练样本。不仅如此，这段代码还没有考虑闰年、也没有对非法月份做任何防御性校验，导致一旦输入越界就悄无声息地返回错误结果；甚至连参数 `year` 在整个函数体里也根本没有被读取过，属于典型的“看似已接入逻辑、实则完全被忽略的死参数”。我们将在下文围绕每一条工程准则逐层重构它，展示如何一步步把这段难懂且脆弱的函数改造成安全、清晰、易于演进的代码：既要让逻辑足够精简、把月天数抽成清晰数据结构，也要利用类型系统与显式检查尽早暴露错误输入，让未来的维护者可以一目了然地读懂并放心修改。

## 不要重复自己（DRY）

重复代码是对程序**安全性**的直接威胁：如果在两个地方写了相同或极其相似的逻辑，一旦其中隐藏着 bug，维护者极可能只修了一处而忘了另一处。

应当像“不看路不横穿马路”一样避开代码复制。每次忍不住复制粘贴时，脊背都应该感到一丝危险——复制的代码块越长，隐患越大。[Don’t Repeat Yourself（DRY）](https://en.wikipedia.org/wiki/Don't_repeat_yourself) 已成为软件工程的黄金准则之一。消除重复的常用手段包括：

- 用命名良好的局部变量替代重复出现的表达式；
- 用循环替代在同一位置重复出现多次的相似代码块；
- 用辅助函数替代在不同位置重复出现的代码块。

::: example 阅读练习：量化 `dayOfYear` 中的重复并消除它
1. **重复的数值**：在 `dayOfYear()` 中，四月的天数 `30` 被硬编码了 **8 次**（`month === 5` 到 `12` 各出现一次）。若假设历法把二月从 28 天改为 30 天，这段代码中必须修改的数字多达 **10 处**（`59`、`90` 以及 8 个 `28`）。
2. **用数组和循环重构**：若定义 `const monthLength: Array<number> = [0, 31, 28, 31, 30, ..., 31];`，那么只需一次 `dayOfMonth +=` 的合理骨架是：
   - `for (let m = 1; m < month; ++m) { dayOfMonth += monthLength[m]; }`
   - 或等价的 `while (m < month) { dayOfMonth += monthLength[m]; m += 1; }`
   （而 `switch` 依然存在大量分支重复；递归版本 `dayOfYear(month - 1, monthLength[month - 1], year)` 则会把原始参数 `dayOfMonth` 丢掉。）
:::

## 在需要的地方写注释

优秀的开发者会**审慎地（judiciously）**写注释。好注释能提升代码可读性（ETU）、记录关键假设从而降低出错率（SFB），并使代码更便于修改（RFC）。

### 两类不可或缺的注释

1. **规格说明（Specification）**：写在函数或类上方，采用 TypeDoc 文档注释格式（以 `/**` 开头，包含 `@param`、`@returns` 等标签）来记录前置条件、后置条件与关键假设：
   ```ts
   /**
    * Compute the hailstone sequence.
    * See https://en.wikipedia.org/wiki/Collatz_conjecture#Statement_of_the_problem
    * @param n starting number of sequence; requires integer n > 0.
    * @returns the hailstone sequence starting at n and ending with 1.
    *          For example, hailstone(3) = [3, 10, 5, 16, 8, 4, 2, 1].
    */
   function hailstoneSequence(n: number): Array<number> {
       ...
   }
   ```
2. **来源说明（Provenance）**：记录从网上或外部资料借用、改编代码的出处。这既是职业开发者的基本规范，也是 [6.102 合作与引用政策](https://web.mit.edu/6.102/www/sp26/general/collaboration.html#citing-external-sources) 的硬性要求：
   ```ts
   // reverse a string of digits
   // see https://stackoverflow.com/questions/1611427/reversing-a-string-in-javascript
   const digitsReversed = digits.split('').reverse().join('');
   ```
   标注来源有两个实际原因：一是**避免版权或开源协议违规**（Stack Overflow 的小片段通常属于公共领域，但其他来源可能有严格许可限制）；二是**便于追踪潜在 bug 或过时写法**（例如上面那条高赞回答的评论区就指出该写法无法正确处理非 ASCII 字符或组合字符）。

### 坏注释与段落注释

糟糕的注释只是把 TypeScript 代码直译成人类语言——阅读代码的人已经懂 TypeScript，这类噪声注释毫无价值：

```ts
while (n !== 1) { // test whether n is 1   （不要写这种废话注释！）
    ++i; // increment i
    l.push(n); // add n to l
}
```

相反，晦涩的数学公式、物理近似或隐含约定则必须加注释解释：

```ts
const sum = n * (n + 1) / 2; // Gauss's formula for the sum of 1...n

// here we're using the sin x ≈ x approximation, which works for very small x
const moonDiameterInMeters = moonDistanceInMeters * apparentAngleInRadians;
```

此外，可以把函数体划分成若干“段落”，每个段落开头写一句主题句式的注释：

```ts
// prepare the rocket
...
// launch the rocket
...
// enter orbit
...
```

当你习惯这样组织逻辑时，往往会发现这些段落本身就应该抽取成命名清晰的辅助函数，注释也随之自然融入函数名中：

```ts
prepareRocket(...);
launchRocket(...);
enterOrbit(...);
```

清晰的命名往往能直接省掉注释。这种“先写段落注释、再把段落提炼为带意图的函数名”的思考方式，不仅让主流程读起来像自然语言大纲，也同时把复杂实现隔离到了独立的小函数中——每个辅助函数只负责一件清晰的事，测试与阅读成本都会大幅下降。回到 `dayOfYear`，函数显然缺少规格注释——如果不写明，调用者根本无从得知 `month` 是从 `0..11` 还是 `1..12` 编号，也不知道遇到非闰年或非法月份时应当期待何种行为。因此注释应当精准聚焦于“代码本身无法表达的契约、数学依据与外部来源”，而不是复述语法动作，否则过多的废话注释反而会稀释真正关键的警告和假设。

::: example 阅读练习：甄别有价值的注释
```ts
/**
 * @param month month of the year, where January=1 and December=12  [C1]
 */
function dayOfYear(month: number, dayOfMonth: number, year: number): number {
    if (month === 2) {     // we're in February  [C2]
        dayOfMonth += 31;  // add in the days of January that already passed  [C3]
    } else if (month === 3) {
        dayOfMonth += 59;  // month is 3 here  [C4]
    }
    ...
    return dayOfMonth; // the answer  [C5]
}
```
- **有价值的注释**：`C1`（明确文档化 `month` 从 1 到 12 的约定）与 `C3`（解释魔数 `31` 的来源含义）。
- **无用注释**：`C2`、`C4`、`C5` 均属于对代码字面意思的同义重复。
:::

## 尽早失败（Fail Fast）

**尽早失败（Fail fast）**意味着让代码在出错时越早暴露问题越好——异常发生位置越贴近根本原因，定位和修复就越容易。静态检查比动态检查失败得更早，而动态检查又比“静默算出错误答案并污染后续计算”更安全。

`dayOfYear` 显然没有做到尽早失败：不同国家和日期库对年月日排列习惯不同（见 [各地日期格式差异](https://en.wikipedia.org/wiki/Date_format_by_country)），一旦调用方把参数顺序传反，`dayOfYear` 不会报错，而是默默返回一个错误的天数。

::: example 阅读练习：参数误传与如何更快失败

1. **假设要计算 2019 年 2 月 9 日（正确结果 `40`），以下调用会怎样？**
   - `dayOfYear(2, 9, 2019)`：**无 bug，返回正确答案 40**。
   - `dayOfYear(1, 9, 2019)`：**无报错，返回错误答案 9**（误用 0 基月份）。
   - `dayOfYear(9, 2, 2019)`：**无报错，返回错误答案**（日月颠倒成 9 月 2 日）。
   - `dayOfYear("February", 9, 2019)`：**静态编译错误**（`string` 不能传给 `number`）。
   - `dayOfYear(2019, 2, 9)`：**无报错，返回错误答案 2**（年与日位置颠倒，`month === 2019` 不匹配任何 `if`，直接返回 `dayOfMonth = 2`）。
   - `dayOfYear(2, 2019, 9)`：**无报错，返回错误答案 2050**（日与年颠倒）。

2. **哪些设计改动可以让参数传错更快失败？**
   - `enum Month { JANUARY, FEBRUARY, ..., DECEMBER };` 并将 `month` 类型改为 `Month`：**更快失败（静态错误）**，编译器会拦截数字顺序颠倒、字符串拼错等大量错误。
   - 遇到 `month < 1 || month > 12` 时 `throw new Error("month out of range")`（或在 `else` 分支抛出异常）：**更快失败（动态错误）**，能把 `dayOfYear(2019, 2, 9)` 等越界调用在入口处立刻拦下。
   - 遇到非法 `month` 时 `return -1;`：**不能更快失败**，它只是返回了一个可能继续污染后续计算的数字哨兵值。
:::

## 避免魔法数字与魔法字符串

计算机科学界有个著名玩笑：计算机科学家真正能直接理解的数字只有 `0`、`1`，偶尔还有 `2`。其他凭空出现、毫无解释的字面量常量都被称为**[魔法数字（magic numbers）](https://en.wikipedia.org/wiki/Magic_number_(programming)#Unnamed_numerical_constants)**。

虽然可以用注释解释数字，但更好的办法是声明清晰的**具名常量（named constant）**。`dayOfYear` 中的大量魔法数字揭示了它们的三大危害：

1. **可读性差**：`2..12` 远不如 `FEBRUARY..DECEMBER` 一目了然。
2. **难以修改**：若同一个常量在多处硬编码出现，未来调整时极易漏改。
3. **隐藏常量间依赖**：像 `59` 和 `90` 这样由程序员心算累加出来的数字尤其危险——既无注释又无法反映推导关系。**永远不要硬编码手算出的中间常量**，而应通过其他具名常量的表达式直接算出来。

那么像 $\pi$、三角形内角和、万有引力常数 $G$ 这类永恒不变的数学物理常数呢？它们同样应当定义为具名常量：一方面多位数极易抄错（你能一眼看出 `3.14159265358979323846` 和 `3.1415926538979323846` 谁对吗？）；另一方面，它们仍隐含精度位数或度量单位等设计决策。

此外，当代码中到处充斥魔法数字时，往往提示你应当把它们视为**数据**放进数组或映射等数据结构中（如 `monthLength[month]`），代码会立刻变得更短、更 DRY、更易读。

::: example 阅读练习：辨识魔法数字与魔法字符串

1. **以下哪行代码中的 `0` 属于魔法数字？**
   - `if (date.getMonth() === 0) { ... }`：**是魔法数字**（读者无法仅凭 `0` 知道这代表一月还是非法值，而 `JANUARY` 一目了然）。
   - `setSortingAlgorithm(0);`：**是魔法数字**（`0` 代表哪种排序算法完全不可读）。
   - `for (let i = 0; i < total; ++i)`、`if (array.length === 0)`、`let count = 0;`：**不是魔法数字**，分别是标准 0 起点下标、空长度判定和计数初值。

2. **用具名常量改写绘制正五边形的代码**：
   原始代码 `for (let i = 0; i < 5; ++i) { turtle.forward(36); turtle.turn(72); }` 存在魔法数字 `5`、`36`、`72`。
   - 写成 `const five = 5; const thirtySix = 36; const seventyTwo = 72;`：**毫无改善甚至更糟**（只是把数字拼成英文单词，完全没解释语义）。
   - 存入数组 `const numbers = [5, 36, 72];`：**毫无改善甚至更糟**（反而增加了理解下标含义的负担）。
   - 写成 `const oneRevolution = 360.0; const numSides = 5; const sideLength = 36;` 并用 `oneRevolution / numSides` 计算转角：**同时提升了 SFB、ETU 和 RFC**（消除了手算的 `72`，改成六边形只需改一处 `numSides = 6`）。

3. **魔法字符串（Magic strings）陷阱**：
   把 `pluralize(word: string, language: number)` 改为 `pluralize(word: string, language: string)`（例如传入 `'English'`、`'Deutsch'`）虽然比数字更易读（ETU）、更易于增删语言（RFC），但**仍然不够安全（Not SFB）**：调用方写错参数顺序 `pluralize('English', 'dog')` 或拼错语言名 `pluralize('Hund', 'Deutch')` 都不会触发任何静态类型错误——使用 `enum Language` 才是更安全的设计。
:::

## 每个变量只承担一个用途

在 `dayOfYear` 中，参数 `dayOfMonth` 被顺手复用来累加前几个月的天数并充当函数返回值——同一个变量前半段表示“当月第几天”，后半段却变成“当年第几天”。

**不要复用参数，也不要复用局部变量**。变量在编程中不是稀缺资源，尽管程序员有时像省内存一样舍不得多起一个变量。应当自由地引入语义明确的新变量；如果一个变量在几行之后含义突然变了，不仅会严重迷惑读者（损害 ETU），也容易埋下误用 bug（损害 SFB）并阻碍未来演化（损害 RFC）。

尤其不要修改函数参数，以免函数后续逻辑想要读取原始输入时早已面目全非。TypeScript 中应对尽可能多的局部变量使用 `const`（让编译器静态阻止重赋值）；可惜 TypeScript 目前尚不支持在参数列表上直接标注 `const`。

## 带有异味的示例 #2：`leap`

`dayOfYear` 还有一个潜藏功能缺陷：完全没有处理闰年。下面是另一段“坏味道”十足的闰年判断代码：

```ts
function leap(y:number):boolean {
    let tmp=y.toString();
    if(tmp[2]==='1'||tmp[2]==='3'||tmp[2]==='5'||tmp[2]==='7'||tmp[2]==='9') {
        if(tmp[3]==='2'||tmp[3]==='6') return true; /*R1*/
        else
            return false; /*R2*/
    }else{
        if(tmp[2]==='0' && tmp[3]==='0') {
            return false; /*R3*/
        }
        if(tmp[3]==='0'||tmp[3]==='4'||tmp[3]==='8') return true; /*R4*/
    }
    return false; /*R5*/
}
```

::: example 阅读练习：人肉跟踪 `leap` 中的逻辑缺陷与魔数
1. **带入不同年份测试**：
   - `leap(2016)`：`tmp = "2016"`，`tmp[2] === '1'` 进第一分支，`tmp[3] === '6'` → 在 **R1 返回 `true`**。
   - `leap(2017)`：`tmp = "2017"`，`tmp[2] === '1'`、`tmp[3] === '7'` → 在 **R2 返回 `false`**。
   - `leap(10016)`：`tmp = "10016"`，`tmp[2] === '0'` 且 `tmp[3] === '1'` → 落到 **R5 返回 `false`**（严重 bug：把 10016 年误判为非闰年）。
   - `leap(916)`：`tmp = "916"`，`tmp[2] === '6'` 且 `tmp[3] === undefined` → 落到 **R5 返回 `false`**（严重 bug：所有非 4 位数年份全部出错，且 400 的倍数如 2000 年在 R3 也会被误判为 `false`）。
2. **用 `isDivisibleBy(year, ...)` 按格里高利历重写**：
   若改用整除辅助函数按[格里高利历闰年规则](https://en.wikipedia.org/wiki/Leap_year#Gregorian_calendar)重写（能被 400 整除，或能被 4 整除但不能被 100 整除），代码中的年份魔数就只有 **`4`、`100`、`400` 这 3 个**（如果再给它们起具名常量或配合适当注释，清晰度远超上面充斥十余处字符/下标魔数的字符串切片写法）。
:::

## 使用良好的命名

好的函数名和变量名应当清晰且自描述，甚至可以直接取代多余的注释：

```ts
// 不佳
const tmp = 86400; // tmp is the number of seconds in a day

// 优秀
const secondsPerDay = 86400;
```

像 `tmp`、`temp`、`data` 这样的变量名毫无信息量——每个局部变量都是临时的，每个变量都是数据，用它们纯粹是“懒得起名”。

命名还应严格遵循所在语言的词法惯例：

- **大小写风格**：Python 与 TypeScript 中，类名均以大写字母开头（PascalCase），函数名和变量名均以小写字母开头；但多词组合在 Python 中用 `snake_case`（如 `starts_with`），在 TypeScript 中用 `camelCase`（如 `startsWith`、`getFirstName`）。
- **常量区分**：模块级全局常量通常用 `ALL_CAPS_WITH_UNDERSCORES`，而函数内部局部常量（如 `secondsPerDay`）仍用 `camelCase`。
- **词性**：函数名多为动词或判断短语（如 `getDate`、`isUpperCase`），变量与类名多为名词短语。
- **避免缩写与无意义单字母**：`message` 远胜 `msg`，`word` 远胜 `wd`（团队成员母语各异，缩写更容易产生歧义）。除笛卡尔坐标 `x`/`y`、循环计数 `i`/`j` 等强约定外，切忌按字母表顺手取 `e, f, g, h`。

代码**被阅读的次数远多于被编写的次数**，现代 IDE 又有自动补全，花几秒钟取个好名字极其划算。更多命名建议可参考 [*Effectively Naming Software Thingies*](https://medium.com/@rabinovichsagi/effectively-naming-software-thingies-fcea9d78a699) 与 Robert Martin 的《Clean Code》第 2 章。

::: example 阅读练习：改进命名与识别类型暗示
1. **改进 `leap` 与 `tmp`**：`isLeapYear`（遵循 `camelCase` 与布尔动词短语惯例）与 `yearString`（比 `leapYearString` 更准确，因为此时尚未知是否为闰年）。
2. **用命名省去注释**：`const a = 18; // stores the age when you can first vote` 可直接改名为 `const minimumVotingAge = 18;` 或 `const votingAge = 18;`，注释即可删去。
3. **能向读者暗示其值类型的名字**：`bookTitle`（字符串）、`date`（日期/字符串）、`getAge()`（数字）、`widthInPixels`（数字）都能传达类型与单位线索；而 `b`、`previous`、`tmp` 几乎不传达任何类型信息。
:::

## 使用空白和标点帮助读者

1. **保持一致的缩进与列对齐**：`dayOfYear` 将数字纵向对齐成列，方便肉眼比对检查，是空白使用的正面示例；而 `leap` 拥挤不堪，难以阅读。
2. **二元运算符两侧留空格并做多行对齐**：把密密麻麻挤在一起的条件拆行对齐，相似点与差异点立即可见（而且对齐后往往一眼就能看出应该进一步 DRY 化）：
   ```ts
   if (   tmp[2] === '1'
       || tmp[2] === '3'
       || tmp[2] === '5'
       || tmp[2] === '7'
       || tmp[2] === '9' ) {
   ```
3. **只用空格（Space）缩进，绝不使用制表符（Tab 字符）**：不同工具和终端对 `\t` 的宽度解释各异（2/4/8 空格不等），在 `git diff` 或其他编辑器里极易导致版面错乱。按 Tab 键时应由编辑器自动插入空格（[VS Code 默认如此](https://code.visualstudio.com/docs/editor/codebasics#_indentation)）。
4. **每条语句末尾加分号**：虽然 JS/TS 有自动分号插入（ASI），但存在边缘陷阱，始终显式写 `;` 更稳妥。
5. **所有 `if`、`while`、`for` 代码块始终加花括号 `{ ... }`**：即使只有一行语句也不要省略花括号，避免后续增删语句时引发悬挂缩进 bug（典型教训如 Apple 著名的 `goto fail;` SSL 漏洞）。

## 带有异味的示例 #3：`countLongWords`

下面这段示例用于统计输入文本中长度超过阈值的长单词个数，同时暗中更新最长单词并直接把结果打印到控制台，我们将借助它引出关于全局变量、返回值设计与特例分支的最后几项重要审查原则：

```ts
let LONG_WORD_LENGTH = 5;
let longestWord;

function countLongWords(text: string): void {
    let words: Array<string> = text.split(' ');
    if (words.length === 0) {
        console.log("0");
        return;
    }
    let n = 0;
    longestWord = "";
    for (let word of words) {
        if (word.length > LONG_WORD_LENGTH) ++n;
        if (word.length > longestWord.length) longestWord = word;
    }
    console.log(n);
}
```

仔细观察不难发现，这段代码存在多重隐忧：`LONG_WORD_LENGTH` 和 `longestWord` 暴露在全局作用域中，任何函数都能随时篡改它们；结果靠 `console.log(n)` 输出而不是通过返回值交给调用方，导致无法被其他计算逻辑复用；而开头对 `words.length === 0` 的特例判断不仅多余，还跳过了一行关键状态重置。接下来逐一分析这些问题。

## 不要使用全局变量

**全局变量（global variable）**是指：
- **变量**：值可以被修改的名字；
- **全局的**：可在程序任意位置被读取和改写。

[Global Variables Are Bad](http://c2.com/cgi/wiki?GlobalVariablesAreBad) 总结了全球开发者在全局变量上踩过的坑。在 TypeScript 中，全局变量指在任何函数定义之外用 `let` 或 `var` 声明的变量。

不过，如果改用 **`const`** 声明，并且该值的类型本身是**不可变的**，那么它就变成了**全局常量（global constant）**——全局常量可被各处安全读取，但绝不能被重新赋值或篡改，风险随之消失，在工程中非常有用。

对于必须传递或维护的可变状态，应当把全局变量转化为**函数参数与返回值**，或封装到对象内部通过方法受控访问。

::: example 阅读练习：识别示例 #3 中的全局变量与 `const` 影响
在 `countLongWords` 示例中：
1. **全局变量是**：`LONG_WORD_LENGTH`（用 `let` 声明在顶层）和 `longestWord`（用 `let` 声明在顶层）；`countLongWords` 是函数名，`text`、`words`、`n`、`word` 都是局部变量或形参。
2. **将各变量改为 `const` 会发生什么？**
   - `LONG_WORD_LENGTH`：成功变为全局常量，消除了全局可变状态风险。
   - `word`：合法且成为每次循环迭代内的局部常量。
   - `words`：合法且变为不可重赋值局部常量（注意其指向的数组仍可变，若需只读应搭配 `ReadonlyArray`）。
   - `n`：报错（编译期错误），因为循环内执行了 `++n` 重新赋值。
   - `longestWord`：报错（编译期错误），因为函数体内对其重新赋值。
:::

### 快照图中的三类变量

绘制程序运行时快照图时，务必分清三种作用域与生命周期完全不同的变量：

- **局部变量（Local variable）**：位于函数内部（栈帧中），调用时创建、返回时销毁；若存在并发或递归调用，每次调用拥有各自独立的局部变量副本。
- **实例变量（Instance variable）**：位于对象实例内部（堆中）——在不同语言中常分别称为 property（TS/JS）、member variable（C++）、attribute（Python）或 field（Java）。随 `new` 创建对象而生，随对象不再可达并被垃圾回收而灭。
- **全局变量（Global variable）**：位于所有函数与对象之外，自声明执行起一直存活到程序结束。

```ts
let taxRate = 0.05;

class Payment {
    public value: number;
}

function main(): void {
    let payment: Payment = new Payment();
    payment.value = 100;
    taxRate = 0.05;
    console.log(payment.value * (1 + taxRate));
}
```

在快照图中绘制上述 `main()` 运行结束时的状态时：`main()` **栈帧（stack frame）**内部包含局部变量 `payment`，箭头指向堆中的 `Payment` 对象（其内部字段 `value` 指向 `100`）；而全局变量 `taxRate` 位于栈帧外部（全局区），箭头指向 `0.05`。

## 函数应该返回结果，而不是直接打印

`countLongWords` 把结果直接 `console.log(n)` 打到控制台，严重损害了**便于修改（RFC）**性：一旦未来需要在其他上下文中复用这个计数值（比如做进一步计算、写入文件或渲染到网页界面），就必须修改函数本身。

一般原则是：**只有程序最顶层（如 `main` 入口或 UI 交互层）才应该与用户或控制台交互；底层逻辑函数应通过参数接收输入、通过返回值输出结果**。唯一的例外是开发期间临时添加的调试输出，但它不应成为正式设计的一部分。

::: example 阅读练习：用返回值替代控制台打印与全局变量
1. **仅返回单词计数 `n`**：`function countLongWords(text: string): number` 是最佳签名（`string` 虽然能转成数字字符串却增加了调用方解析负担）。
2. **同时返回 `n` 与 `longestWord`**：`function countLongWords(text: string): { count: number, longestWord: string }` 是最佳签名——相比元组 `[string, number]` 或字符串数组 `Array<string>`，具名字段的对象类型（记录类型）清晰地标明了每个返回值的含义，无需调用方靠下标记忆顺序。
:::

## 避免写特殊情况代码

程序员常常忍不住为自以为的“特殊情况”（如参数为 `0`、空数组、空字符串）单独写一套分支。例如 `countLongWords` 开头的这段逻辑：

```ts
if (words.length === 0) {
    console.log("0");
    return;
}
```

这段 `if` **完全多余**：如果删掉它，当 `words` 为空时 `for...of` 循环直接跳过，同样会打印 `0`。更糟糕的是，这种“画蛇添足”的特殊分支反而**制造了一个隐藏 bug**——它提前 `return`，跳过了紧随其后的 `longestWord = ""` 重置语句，导致空输入与“非空但没有长单词”输入在全局状态 `longestWord` 上行为不一致！

应当主动抵制为特例单写分支的冲动：先专注于写出简洁、通用的常规逻辑，再检查特例是否已经被自然覆盖（绝大多数情况下确实如此），或者只需微调常规逻辑即可统一涵盖。先写干净的通用算法，只有在性能分析证实确有必要时才考虑针对性优化。

## 控制适当的代码长度

正如冗长啰嗦的句子和密密麻麻的长段落会妨碍阅读自然语言一样，过长的代码同样是坏味道，提示我们需要重新组织结构：

1. **程序层面**：将大型程序拆分为职责清晰的小模块，避免写成上千行毫无抽象的“巨石代码（monolithic code）”。
2. **函数层面**：单个函数体最好不超过“一屏（一页）”，使读者无需上下反复滚动就能看清完整控制流。避免深层嵌套的长 `if/else` 拖到最后才返回，可改用早返回（early return）或抽离命名良好的辅助函数。
3. **段落层面**：函数内部按小目标分成逻辑“段落”，配合小标题式注释或直接拆成辅助函数。
4. **单行层面**：每行尽量控制在 70–100 个字符以内，避免左右横向滚动。过长语句应合理换行分组对齐，或将复杂子表达式提取为语义清晰的局部变量（即便只使用一次）。

## 安全重构（Refactoring）

代码审查后，即便功能已经正确，通常仍需改进结构——**在不改变程序外部行为的前提下改善代码内部质量**的过程称为**重构（refactoring）**。重命名变量、改善注释属于小重构；拆出辅助函数、调整参数设计属于大重构。

安全重构遵循五步工作法：

1. **小步前进**：一次只做一项局部改动（例如一次只抽一个辅助函数），验证通过后再迈下一步，不要推倒全盘重写。
2. **暂时注释旧代码而非立刻删除**：复杂控制流调整时先留着注释版旧逻辑以便对照，新代码跑通后再删。
3. **善用静态类型检查器引导修改**：例如给函数新增参数后，TypeScript 编译器会自动标出全项目所有需要同步补参的调用点。
4. **每完成一小步立刻运行全部测试**：变动越小，新引入的 bug 就越容易秒级定位。
5. **删除旧代码并立即提交版本控制**：确保每次小步成果都有可回退的干净检查点。

## 代码审查如何支撑三大软件质量目标

代码审查与优秀代码的三大质量目标关系如下：

- **避免出错（Safe from bugs）**：同行评审通过他人视角直接发现缺陷；DRY 让 bug 只需在一处修复；清晰注释减少误解；Fail Fast 让缺陷尽早暴露；不用全局变量把状态变更限制在局部范围。
- **易于理解（Easy to understand）**：他人审阅是检验代码是否晦涩的最可靠方式；恰当注释、清晰命名、合理空白、单变量单用途与适中代码长度共同提升可读性。
- **便于修改（Ready for change）**：经验丰富的评审者能预判演进风险；DRY 降低同步修改成本；返回结果而非打印输出让模块易于在新场景复用。

此外，在所有有充分实证研究支撑的软件工程高产实践中，除了代码审查，还有一项常常被忽视的要素——**[充足的睡眠](https://increment.com/teams/the-epistemology-of-software-quality/)**。

::: insight
代码审查不只是合并前的质量闸门，也是团队建立共同设计语言的反馈回路。高价值评论应说明风险和约束，例如“这个全局状态会让测试相互影响”，而不是只给出个人风格偏好；能由格式化器或静态检查器决定的问题应交给工具。
:::
