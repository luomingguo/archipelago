---
title: （避免）调试
type: lecture
lecture: 13
tags: [调试, 故障定位, 断言, 可复现性, 作用域]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/13-debugging/'
---
# Lec 13 （避免）调试（(Avoiding) Debugging）

## TL;DR

- 最低成本的调试策略是让错误根本无法发生：静态检查、动态检查、不可变引用（`const`）和不可变类型能在编译期或运行早期直接排除整类缺陷。
- 当缺陷无法完全避免时，应通过快速失败、运行时断言、增量开发、单元测试、版本控制、模块化与最小化变量作用域将错误局部化在极小范围内。
- 对复杂或难以定位的缺陷，应先构造最小可复现测试用例，再运用科学方法（研究数据、提出假设、设计无害探针或二分/差异调试实验、记录审计日志并迭代）逐步缩小根因范围。
- 找到根因后再从设计或同类代码层面彻底修复，清除所有临时调试探针并将复现用例加入回归测试套件，而不是用特判或空 `catch` 掩盖表面症状。

## 学习目标与参考书目

本讲围绕 **调试（debugging）** 展开。我们首先讨论如何“避免调试”——要么通过语言与设计手段彻底杜绝某些错误，要么让错误在不得不调试时尽可能容易定位。然而，有时你别无选择，必须动手调试——尤其是当多个模块拼装成完整系统后才暴露缺陷，或用户在系统上线后才报告故障时，此时往往很难直接把问题归因到某一个局部模块。针对这类情况，本讲建立了一套系统化的高效调试策略。

| 避免出错（Safe from bugs） | 易于理解（Easy to understand） | 易于修改（Ready for change） |
|---|---|---|
| 今天正确，在未知的未来也同样正确。 | 清晰地向未来的程序员（包括未来的你）传达意图。 | 从设计上就能在不重写的前提下适应变化。 |

推荐延伸阅读：

- Andreas Zeller，《*Why Programs Fail*》：系统化调试的经典著作，本讲许多思想均受该书启发。
- John Regehr，[《How to Debug》](https://blog.regehr.org/archives/199)：嵌入式系统课程的调试讲义，更偏底层，但系统化调试的通用原则完全一致。
- David Agans，《*Debugging: The Nine Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems*》：极其通俗实用的调试指南，涵盖软件、硬件乃至汽车与管道维修场景；本讲引用了其中的[调试九法则（Nine Rules）](http://www.debuggingrules.com/Debugging_CH2.PDF#page=2)。

## 常见缺陷图鉴（A Rogue's Gallery of Bugs）

在探讨防御和定位手段之前，先回顾我们要面对的问题，列举几类软件工程中最臭名昭著的缺陷（bug）。

### 别名缺陷（Aliasing bug）

当两个或多个引用指向同一个可变对象，其中一个别名修改了该对象，而另一个别名却预期它保持不变时，就会产生**别名缺陷（aliasing bug）**。在设计规格（见 [Lec 5](./lec5.md)）和抽象函数与表示不变式（见 [Lec 7](./lec7.md)）中我们已经见过典型案例——尤其当不可变类型发生表示泄露（rep exposure）时，别名导致的隐蔽修改往往非常致命。

### 差一缺陷（Off-by-one bug）

**差一缺陷（off-by-one bug）** 的常见形态包括：

- **0 起始与 1 起始索引混淆**：例如你使用的日期处理 API 中，月份究竟是 `0`–`11` 还是 `1`–`12`？
- **循环终止条件错误**：倒序遍历数组时，终止条件应写成 `i > 0` 还是 `i >= 0`？遍历相邻元素对 `a[i]` 与 `a[i+1]` 时，条件应写成 `i < a.length` 还是 `i < a.length - 1`？
- **[栅栏柱缺陷（Fencepost bug）](https://en.wikipedia.org/wiki/Off-by-one_error#Fencepost_error)**：如果你要建造一段有 `n` 根横杆的栅栏，需要多少根立柱？（答案是 `n + 1` 根。）

### 顺序混淆缺陷（Ordering bug）

与别名缺陷和差一缺陷不同，这类错误并没有固定俗称，但同样高频：不同社区、语境或心智模型对某个任意顺序作出了相反约定。例如开车靠右还是靠左、行人走人行道哪一侧、推双扇门的哪一扇，一旦约定不一致就会发生碰撞。编程中常见的顺序混淆包括：

- **y 轴原点与方向**：二维坐标系中，数学课通常把原点放在左下角、y 轴向上递增；而几乎所有计算机图形学系统都把原点放在左上角、y 轴向下递增。
- **坐标分量顺序**：几何习惯按 `(x, y)`（水平坐标在前）指定坐标，而矩阵索引习惯按 `(row, column)`（水平坐标在后）。
- **拷贝方向**：在拷贝或传输数据的变更操作中，第一个参数究竟是源还是目标？应该写 `copy(from, to)` 还是 `copy(to, from)`？（别急着认为 `copy(to, from)` 反直觉——赋值语句恰恰就是 `to = from`！因此两种心智模型各有依据，真实 API 中两种参数顺序也确实都存在。）

### 代码克隆缺陷（Code-clone bug）

在[代码审查（Lec 3）](./lec3.md)的 DRY（Don't Repeat Yourself）原则中讨论过：把一段代码复制粘贴（clone）到新位置后再做局部适配，极易留下缺陷——要么适配不完整，要么日后修复了其中一份却忘了同步其他副本。已有自动化分析工具仅在 Linux 内核中就发现了 [28 个代码克隆缺陷](https://www.usenix.org/legacy/publications/library/proceedings/osdi04/tech/full_papers/li_z/li_z.pdf)。

### 迭代中修改缺陷（Mutating-while-iterating bug）

在遍历列表、映射（`Map`）或集合（`Set`）等数据结构的过程中向其中添加或删除元素，可能破坏迭代器状态并引发漏删、重复或崩溃（见[函数式编程（Lec 10）](./lec10.md)）。

### 真实的“虫子”（An actual insect）

极其罕见，但计算机史上确实留下过著名的[“第一个计算机 Bug”故事](https://lunduke.substack.com/p/the-story-of-the-first-computer-bug)（继电器中的飞蛾）。

::: example 阅读练习：查阅权威规格（月份编号与拷贝参数顺序）

**练习 1：一年中的月份编号（Month of the year）**

查阅以下语言官方标准库文档（查看构造器参数 `month` 或月份观察器返回值），判断月份是 `0`–`11`（一月为 0）还是 `1`–`12`（一月为 1）：

1. **Python `date`**（`datetime.date(year, month, day)`）：**1–12**。`datetime.date` 规定 `1 <= month <= 12`，1 表示一月，12 表示十二月。
2. **JavaScript `Date`**（`new Date(year, monthIndex, day)` / `getMonth()`）：**0–11**。JavaScript 沿用早期 Java `Date` 的设计，0 表示一月，11 表示十二月。
3. **Java `Calendar`**（`Calendar.JANUARY`、`Calendar.MONTH`）：**0–11**。`Calendar.JANUARY` 常量值为 0，`Calendar.DECEMBER` 为 11。
4. **Java `LocalDate`**（`LocalDate.of(year, month, dayOfMonth)` / `getMonthValue()`）：**1–12**。`java.time.LocalDate` 修正了旧 API 的反直觉编号，1 表示一月，12 表示十二月。

**练习 2：拷贝方向（`a` 到 `b` 还是 `b` 到 `a`？）**

查阅以下 API 的官方规格，判断数据是从 `a` 拷贝到 `b`，还是从 `b` 拷贝到 `a`：

1. **C 语言 `bcopy(a, b, ...)`**：**`a` 拷贝到 `b`**。POSIX/BSD 中 `void bcopy(const void *src, void *dest, size_t n)` 将源缓冲区 `src`（即 `a`）拷贝到目标缓冲区 `dest`（即 `b`）。
2. **C 语言 `memmove(a, b, ...)`**：**`b` 拷贝到 `a`**。标准 C `void *memmove(void *dest, const void *src, size_t n)` 的参数顺序模仿赋值 `dest = src`，第一个参数 `a` 是目标，第二个参数 `b` 是源。
3. **Java `System.arraycopy(a, ..., b, ...)`**：**`a` 拷贝到 `b`**。其完整签名为 `arraycopy(Object src, int srcPos, Object dest, int destPos, int length)`，源数组参数在目标数组参数之前。
4. **Python Pillow `a.paste(b)`**（`a`、`b` 均为 `Image` 对象）：**`b` 拷贝到 `a`**。`Image.paste(im)` 会把传入的图像 `b` 粘贴到接收者图像 `a` 上，直接修改 `a`。

**核心启示**：遇到不确定的行为时，先去读你正在使用的 API 规格！它的行为是否真的如你所想？有没有被你忽略的前置条件或后置条件？
:::

## 第一道防线：让 Bug 变得不可能（Make Bugs Impossible）

> “人很难完全避免犯错，但放任错误而不去预防是不可接受的。”
> —— Andreas Zeller，《*Why Programs Fail*》，第 3 章

抵御缺陷的最高境界，是通过设计让特定类型的缺陷根本不可能发生。

### 静态检查与动态检查

- **静态检查（Static checking）**：如我们在 [Lec 1](./lec1.md) 所讨论，静态类型检查能在编译期直接消灭大量类型不匹配、空值误用与非法操作。
- **动态检查（Dynamic checking）**：对于无法在编译期静态判定的条件，运行时动态检查同样可以阻断灾难性错误。例如 Python 会在列表下标越界时立即抛出 `IndexError`；相比之下，JavaScript 的表现要差一些，越界读取会悄无声息地返回 `undefined`；而 C 和 C++ 等非内存安全语言更为危险，它们允许对定长数组做越界写入，从而引发难以察觉的内存破坏与[缓冲区溢出漏洞](http://en.wikipedia.org/wiki/Buffer_overflow)。2024 年 2 月，美国国家网络总监办公室（ONCD）专门发布了[技术报告](https://bidenwhitehouse.archives.gov/oncd/briefing-room/2024/02/26/press-release-technical-report/)，建议逐步淘汰 C/C++ 等非内存安全语言以提升软件安全性。

### 不可变性（Immutability）

[不可变性（见 Lec 7）](./lec7.md) 是另一项预防缺陷的核心原则，它包含两种形态：

1. **不可变类型（Immutable types）**：例如 TypeScript 中的 `string`（`String`），没有任何方法能改变一个字符串所代表的字符序列，因此可以安全地在模块间共享和传递，不必担心被意外修改。
2. **不可重新赋值的引用（Unreassignable references / constants）**：在 TypeScript 中，用 `const` 声明的变量只能初始化赋值一次，之后不能再重新指向其他值。声明局部变量时应尽可能使用 `const`——它和变量类型一样，既是对读者的关键文档，也会由编译器静态检查。

来看下面这段代码：

```ts
const letters: Array<string> = ['a', 'e', 'i', 'o', 'u'];
```

变量 `letters` 使用 `const` 声明，但它指向的数据真的不可变吗？下面两条语句中哪条合法、哪条会被编译器静态拦截？

```ts
letters = ['x', 'y', 'z']; // 非法：const 引用不能重新赋值
letters[0] = 'z';          // 合法：Array<string> 本身是可变对象
```

务必理解 `const` 的准确语义：**`const` 仅保证引用本身不能被重新赋值，但该引用指向的对象仍然可以是可变的**。

::: example 阅读练习：不可重赋值变量与不可变对象

**第一部分：合法性判断**

假设以下 TypeScript 代码按顺序执行：

```ts
let text0: string = 'a';
const text1: string = text0;

let text2: string = text1 + 'eiou';
const text3: string = text2;

let text4: Array<string> = [text0, 'e', 'i', 'o', 'u'];
const text5: Array<string> = text4;
```

若紧接其后分别写下以下语句，哪些是合法的（不会产生编译期错误）？

- `text0 = 'y';` —— **合法**（`let` 声明的变量允许重新赋值）。
- `text1 = text0;` —— **非法**（`const` 声明的变量不可重新赋值）。
- `text2 = "uoie" + text1;` —— **合法**（`let` 声明的 `string` 变量可重新赋值）。
- `text3 = text2;` —— **非法**（`const` 变量不可重新赋值）。
- `text2[0] = 'x';` —— **非法**（`string` 是不可变类型，不允许通过索引修改字符，编译器报错索引签名只读）。
- `text3[0] = 'x';` —— **非法**（同上，`string` 不可变）。
- `text4 = text5;` —— **合法**（`text4` 用 `let` 声明，可以重新赋值为另一个 `Array<string>` 引用）。
- `text5 = text4;` —— **非法**（`text5` 用 `const` 声明，引用本身不可改绑）。
- `text4[0] = 'x';` —— **合法**（`Array<string>` 是可变类型，修改数组元素合法）。
- `text5[0] = 'z';` —— **合法**（`const` 只限制 `text5` 本身不能重新赋值，数组内容依然可变）。

**第二部分：执行结果追踪**

将上面所有合法语句按顺序加入程序并执行：

```ts
let text0: string = 'a';
const text1: string = text0;

let text2: string = text1 + 'eiou';
const text3: string = text2;

let text4: Array<string> = [text0, 'e', 'i', 'o', 'u'];
const text5: Array<string> = text4;

text0 = 'y';
text2 = 'uoie' + text1;
text4 = text5;
text4[0] = 'x';
text5[0] = 'z';
```

最终各变量所包含的字母序列如下：

- `text0`：**`y`**（被直接重新赋值为 `'y'`）。
- `text1`：**`a`**（`text0` 改绑 `'y'` 不会影响已经指向 `'a'` 的 `text1`）。
- `text2`：**`uoiea`**（`'uoie' + 'a'`）。
- `text3`：**`aeiou`**（`text2` 重新赋值只是把 `text2` 指向新字符串，原先 `text3` 指向的 `'aeiou'` 不受影响）。
- `text4`：**`zeiou`**（`text4` 和 `text5` 指向**同一个**可变数组；`text4[0] = 'x'` 将首元素改为 `'x'` 后，紧接着 `text5[0] = 'z'` 又将同一数组的首元素覆盖为 `'z'`）。
- `text5`：**`zeiou`**（与 `text4` 为同一数组对象的别名）。
:::

## 第二道防线：让 Bug 容易发现（Make Bugs Easy to Find）

> “我也想宣称自己是个从不犯错的超级程序员——但我和所有人一样只是凡人。”
> —— Andreas Zeller，《*Why Programs Fail*》，序言

静态检查、动态检查与不可变性只能预防一部分错误。当错误不可避免地出现时，第二道防线是让它们**更容易被发现**。我们可以把缺陷的影响**局部化（localize）**到程序的一小块区域，避免在整座代码库里大海捞针；当缺陷被限定在单个方法或小模块内时，甚至只需通读代码就能直接看出来。

我们在[代码审查（Lec 3）](./lec3.md)中介绍过**快速失败（fail fast）**：问题暴露得越早（离根因越近），修复成本就越低。来看一个简单的示例：

```ts
/**
 * @param x  要求 x >= 0
 * @returns x 的平方根近似值
 */
function sqrt(x: number): number { ... }
```

假如调用方传入了负数参数，什么才是最好的行为？由于调用方违反了 `x >= 0` 的前置条件，`sqrt` 在契约上已经不受约束，理论上返回任意值、死循环甚至耗尽 CPU 都“不违规”。但传入非法参数说明**调用方存在缺陷**，因此最有价值的做法是尽早暴露这个缺陷。我们可以在函数入口处插入运行时前置条件检查：

```ts
/**
 * @param x  要求 x >= 0
 * @returns x 的平方根近似值
 */
function sqrt(x: number): number {
    if (!(x >= 0)) throw new Error("required x >= 0, but was: " + x);
    ...
}
```

当前置条件不满足时，这段代码立即抛出带有实际错误参数的异常并终止当前执行路径，既阻断了错误状态继续向后传播，又向调用方提供了明确的定位线索。这种做法称为**防御性编程（defensive programming）**——现实程序几乎不可能完全没有缺陷，而防御性编程能在我们还没发现缺陷所在时，先行限制其破坏范围。

### 断言（Assertions）

实践中通常会专门使用一个 `assert` 函数来执行这类防御性检查，从而将“检查条件”与“条件失败时如何处理（退出程序、写日志或上报错误）”解耦。

JavaScript/TypeScript 语言本身没有内置 `assert`，在 6.102 中我们使用 [Node 的 `assert` 包](https://nodejs.org/api/assert.html)。最基本的断言接收一个布尔表达式，若求值为 `false` 则抛出 `AssertionError`：

```ts
assert(x >= 0);
```

断言的附加价值在于它是一份**可执行的假设文档**：读到 `assert(x >= 0)` 的人能立刻明白“执行到此处时 `x >= 0` 必须始终成立”，而与普通注释不同的是，断言会在运行时真正强制检验这一假设。

我们还可以向 `assert` 传入一条说明消息，在断言失败时提供更多上下文信息：

```ts
assert(x >= 0, "x is " + x);
```

如果此时 `x === -1`，断言失败会打印错误信息 `x is -1`，并附带完整的[调用栈轨迹（stack trace）](https://en.wikipedia.org/wiki/Stack_trace)，清晰指明断言所在的代码位置及一路调用至此的函数链——单凭这条栈轨迹，往往就足以开启故障定位。

需要注意，在许多编程语言（例如 Java）中，断言**默认是关闭的**，需要显式开启。语言设计者之所以这么做，是因为某些断言的性能开销不小：例如二分查找要求输入数组有序，若在入口用断言校验有序性，就必须扫描整个数组，使原本对数时间 $O(\log n)$ 的操作退化为线性时间 $O(n)$。在测试阶段，我们应当非常乐意付出这一点性能代价以换取极高的可调试性；而在上线发布后则可选择关闭高开销断言。但对多数常见场景而言，断言开销远低于业务本身。注意：**Node.js 的 `assert` 库始终会执行断言，不存在默认关闭的问题**；而在默认关闭断言的语言中使用时，务必记得在测试时显式启用它们。

#### 应当断言什么（What to assert）

以下三类关键约束应当积极使用断言：

- **参数前置条件（Argument preconditions）**：如上文 `sqrt` 对 `x >= 0` 的检查。
- **返回值后置条件（Return value postconditions）**：也称**自检（self check）**。例如 `sqrt` 在返回结果 `r` 前可以通过平方来核对结果误差是否在允许范围内：

  ```ts
  function sqrt(x: number): number {
      assert(x >= 0);
      let r: number;
      ... // 计算平方根结果 r
      assert(Math.abs(r * r - x) < 0.0001);
      return r;
  }
  ```

- **表示不变式（Rep invariant）**：即在每个抽象数据类型（ADT）中编写 `checkRep()` 并在操作的关键入口或出口处调用（见 [Lec 7](./lec7.md)）。

**何时编写运行时断言？** 应当**在写业务代码的同时**就写下断言，而不是事后补写。写代码时你对不变式和边界条件的理解最清晰；一旦拖到后面，往往会遗漏关键约束，甚至干脆忘了写。

#### 不应断言什么（What not to assert）

运行时断言不是免费的，过多无用断言会让代码杂乱不堪，因此必须有节制地使用：

- **避免琐碎断言（Trivial assertions）**：就像不要写废话注释一样，不要写局部上下文一眼就能看出的断言。例如：

  ```ts
  // 反例：不要这样写
  x = y + 1;
  assert(x === y + 1);
  ```

  这条断言检查的不是你代码里的 bug，而是编译器或 JavaScript 解释器本身有没有算错加法——在找到确凿证据之前，你应当信任语言运行时。

- **不要用断言检验程序外部条件**：例如文件是否存在、网络是否连通、人类用户的输入是否合法。断言检验的是**程序内部状态**是否保持在规格约定之内；断言失败意味着程序本身走偏了，存在代码缺陷。而文件缺失或网络断开属于外部故障，并非程序内部 bug，应当通过异常或错误处理机制应对，而不是断言。
- **断言表达式不能带有副作用（Side-effects）**：由于很多语言的断言机制允许在生产环境禁用断言，程序的正确性绝不能依赖断言表达式本身是否被求值。例如，要从列表弹出元素并断言弹出前列表非空，错误写法与正确写法对比如下：

  ```ts
  // 反例：若断言被禁用，list.pop() 根本不会执行
  assert(list.pop());

  // 正例：先执行带副作用的操作，再对结果做断言
  const found = list.pop();
  assert(found);
  ```

- **用 `assert.fail` 拦截不应到达的条件分支**：如果一系列 `if/else` 本应覆盖所有合法情形，应在末尾 `else` 中放入失败断言，明确拦截非法状态：

  ```ts
  if (level == UNDERGRAD) {
      return 'U';
  } else if (level == GRAD) {
      return 'G';
  } else {
      assert.fail('should never get here');
  }
  ```

::: example 阅读练习：断言的合理位置（`quadraticRoots`）

观察下面这个尚未写完的函数：

```ts
/**
 * 求解一元二次方程 ax^2 + bx + c = 0。
 *
 * @param a 二次项系数，要求 a != 0
 * @param b 一次项系数
 * @param c 常数项
 * @returns 方程所有互不相同的实根组成的列表
 */
function quadraticRoots(a: number, b: number, c: number): Array<number> {
    const roots: Array<number> = [];
    // A
    ... // 计算实根并填入 roots
    // B
    return roots;
}
```

**问题 1：位置 A（函数入口）适合放置哪些断言？**

- `assert(a !== 0);` —— **适合**。检查参数前置条件 `a != 0`，实现快速失败。
- `assert(b !== 0);` —— **不适合**。规格未限制 `b` 不能为 0。
- `assert(c !== 0);` —— **不适合**。规格未限制 `c` 不能为 0。
- `assert(roots.length >= 0);` —— **不适合**。任何数组长度都非负，属于无意义的琐碎断言。
- `assert(roots.length <= 2);` —— **不适合**。此时尚未计算 `roots`，`roots` 必为空数组，检查长度上限毫无意义。
- `for (const x of roots) { assert(Math.abs(a * x * x + b * x + c) < 0.0001); }` —— **不适合**。此时 `roots` 为空，且验证解是返回前的自检任务。

**问题 2：位置 B（`return` 之前）适合放置哪些断言？**

- `assert(a !== 0);` —— **不适合**。前置条件应在入口 A 处尽早检查，而非算完再查。
- `assert(b !== 0);`、`assert(c !== 0);`、`assert(roots.length >= 0);` —— **不适合**（同上）。
- `assert(roots.length <= 2);` —— **适合**。一元二次方程（$a \neq 0$）最多只有 2 个不同实根，这是对返回值后置条件的合理自检。
- `for (const x of roots) { assert(Math.abs(a * x * x + b * x + c) < 0.0001); }` —— **适合**。验证计算出的每个根确实近似满足方程，是极佳的后置条件自检。
:::

### 增量开发（Incremental Development）

把缺陷限制在极小代码范围内的另一项强力实践是**增量开发**：每次只构建程序的一小块功能，彻底测试通过后再继续下一步。这样每当新发现一个 bug 时，它大概率就藏在你刚刚写下的那几行代码里。

配合增量开发的工程实践包括：

- **[单元测试（Unit testing）](./lec2.md)**：把模块隔离起来单独测试，能确定缺陷要么就在这个单元里，要么在测试用例本身。
- **[回归测试（Regression testing）](./lec2.md)**：向大系统添加新特性时尽可能频繁地运行全部回归测试套件；一旦某条原本通过的测试失败，问题多半就出在刚刚修改的代码中。
- **版本控制（Version control）**：勤做 `add`、`commit`、`push` 不仅能防丢失，还能保存一个个经过验证的“已知可工作版本”。一旦出现新 bug，就可以直接对比当前版本与上一个正常提交之间的差异（diff）来迅速定位。

### 模块化与封装（Modularity & Encapsulation）

> “好的设计不仅让程序更易于理解、维护、重构和复用，也更容易调试。”
> —— Andreas Zeller，《*Why Programs Fail*》，第 4 章

良好的软件设计本身就能显著缩小调试搜索空间：

- **模块化（Modularity）**：将系统拆分为可独立设计、实现、测试、推理和复用的组件（module）。与之相对的是**单体式（monolithic）**结构——例如一个几百行的超长函数，各部分纠缠耦合，既难阅读又难隔离错误。拆成职责清晰的小函数和类之后，排查范围自然缩小。
- **封装（Encapsulation）**：在模块周围筑起边界，由模块全权负责自身内部状态，避免外部代码的失误破坏其完整性。最直接的手段就是使用 `public` 与 `private` [访问控制](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes/Private_class_fields)——尤其是尽可能将表示字段设为 `private`，把能触及并破坏状态的代码限制在同一个类内部。
- **最小化变量作用域（Minimizing variable scope）**：变量的**作用域（scope）**是指程序中可以引用乃至修改该变量的区域：
  - 函数参数的作用域是整个函数体；
  - 局部变量的作用域从声明处延伸到所在最近花括号块的末尾；
  - 未导出的模块级全局变量作用域从声明处延伸到文件末尾；
  - 导出的全局变量则暴露在所有导入该模块的程序中。

把变量作用域缩得越小，推理“哪里可能改坏这个变量”就越轻松。例如，假如你发现如下循环陷入了死循环（`i` 始终没到 100）：

```ts
// 反例：i 声明在外部，整个模块都有可能改写它
let i: number;
...
for (i = 0; i < 100; ++i) {
    ...
    doSomeThings();
    ...
}
```

若 `i` 的作用域覆盖整个模块，那么 `doSomeThings()`、它调用的更深层函数，甚至同一文件中的异步并发代码都可能偷偷改掉 `i`。而如果你把 `i` 限制在 `for` 循环内部：

```ts
// 正例：i 的作用域仅限于当前 for 循环，doSomeThings() 根本访问不到它
for (let i = 0; i < 100; ++i) {
    ...
    doSomeThings();
    ...
}
```

此时你甚至无需检查 `doSomeThings()` 的实现，因为它在词法作用域上根本看不见 `i`。

在 TypeScript 中缩窄作用域的四条实用守则：

1. **循环变量一律声明在 `for` 初始化器中**（`for (let i = 0; ...)`），不要提前声明在循环外部。
2. **始终使用 `const` 或 `let`，严禁使用 `var`**：`const`/`let` 拥有块级作用域（最近的花括号），而 `var` 的作用域是整个外层函数（这也是 Python 局部变量的规则，但在 JS/TS 中历史遗留的 `var` 极易引发意外遮蔽与共享）。
3. **只在首次需要时才声明变量，且放在最内层代码块中**：不要在函数开头一股脑声明所有局部变量。
4. **避免使用全局变量**：不要图省事用全局变量在多个函数之间传递状态，应当通过函数参数显式传递，或封装成职责清晰的 ADT。

::: example 阅读练习：变量作用域与快照图（Variable Scope & Snapshots of Scope）

**练习 1：变量作用域判断**

分析下面这段缺少部分变量声明的代码：

```ts
 1 class Apartment {
 2
 3     private bathrooms: number;
 4     // 此处应声明实例变量 roommates
 5
 6     public constructor(bathrooms: number) {
 7         this.bathrooms = bathrooms;
 8         this.roommates = new Set<Person>();
 9     }
10
11     public addRoommate(newRoommate: Person): void {
12         this.roommates.add(newRoommate);
13         if (this.roommates.size > PEOPLE_PER_BATHROOM * this.bathrooms) {
14             this.roommates.delete(newRoommate);
15             throw new Error('too many people');
16         }
17     }
18
19     public getMaximumOccupancy(): number {
20         return PEOPLE_PER_BATHROOM * this.bathrooms;
21     }
22 }
```

1. **哪些行处于参数 `newRoommate` 的作用域内？**
   **第 12 行与第 14 行**。`newRoommate` 是 `addRoommate` 方法的参数，其作用域仅限于第 11–17 行的方法体内部（第 3 行与第 20 行不在该方法体内）。
2. **实例变量 `roommates`（第 4 行）的作用域覆盖文件哪部分？**
   **第 2–21 行**。类字段在整个 `Apartment` 类体内部均可访问。
3. **从以下选项中选出 `roommates` 实例变量的最佳声明：**
   - `roommates: Array<Person>;`
   - `roommates: Set<Person>;`
   - **`readonly roommates: Set<Person>;`**（最佳选择；实际工程中还应加上 `private`，在给定选项中 `readonly` 配合 `Set` 既保证集合去重语义，又静态禁止构造函数之外重新赋值 `this.roommates`）。
4. **从以下选项中选出 `PEOPLE_PER_BATHROOM` 的最佳声明：**
   - `let PEOPLE_PER_BATHROOM: number = 5;`
   - `public PEOPLE_PER_BATHROOM: number = 5;`
   - **`const PEOPLE_PER_BATHROOM: number = 5;`**（顶层常量应使用 `const`，且模块顶层变量不能使用类修饰符 `public`）。

**练习 2：作用域快照图（Snapshots of scope）**

补全全部变量声明并加入 `main()` 后，程序如下：

```ts
const PEOPLE_PER_BATHROOM = 5;

class Apartment {

    private bathrooms: number;
    private roommates: Set<Person>;

    public constructor(bathrooms: number) {
        this.bathrooms = bathrooms;
        this.roommates = new Set<Person>();
    }

    public addRoommate(newRoommate: Person): void {
        this.roommates.add(newRoommate);
        if (this.roommates.size > PEOPLE_PER_BATHROOM * this.bathrooms) {
            this.roommates.delete(newRoommate);
            throw new Error('too many people');
        }
    }

    public getMaximumOccupancy(): number {
        return PEOPLE_PER_BATHROOM * this.bathrooms;
    }
}

function main() {
    const apt: Apartment = new Apartment(1);
    apt.addRoommate(new Person("Sherlock Holmes"));
}
main();
```

假设程序刚好暂停在 `addRoommate()` 方法体内部，右侧（下方）是这一刻的不完整快照图。结合快照图中各符号的位置约定，判断各个位置对应的变量名：

![Apartment 与 addRoommate 调用瞬间的内存快照图，标出了栈帧 A（addRoommate）、栈帧 B（main）、对象 C（Apartment 实例）以及全局区 D](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec13-snapshot-diagram.svg)

- **位置 A（`addRoommate` 栈帧框内）**：**`newRoommate`**、**`this`**（当前方法的形参和接收者引用）。
- **位置 B（`main` 栈帧框内）**：**`apt`**（`main` 函数的局部变量）。
- **位置 C（`Apartment` 对象椭圆内）**：**`bathrooms`（实例变量）**、**`roommates`**（属于 `Apartment` 对象实例的私有字段）。
- **位置 D（所有形状之外，标为 `global`）**：**`PEOPLE_PER_BATHROOM`**（模块顶层/全局常量）。
- **哪些名字既超出当前作用域，此时在程序状态中也不复存在？**：**`bathrooms`（局部变量）**（它是 `constructor(bathrooms: number)` 的形参，当 `new Apartment(1)` 返回时其栈帧已被销毁）。
- **哪些名字超出当前作用域（在 `addRoommate()` 内部无法直接按名访问），但此时依然存在于程序状态中？**：**`apt`**（`main()` 尚未返回，因此 `apt` 仍保存在调用栈的 `main` 栈帧中，只是在 `addRoommate` 作用域内不可见）。
:::

## 复现 Bug（Reproduce the Bug）

当你收到软件缺陷报告（例如在提交作业 alpha 版后有隐藏测试失败）时，系统化调试的第一步是**找到一个能稳定复现故障的小型测试用例**。

- 如果缺陷是由[回归测试](./lec2.md)发现的，那你已经现成拥有了一个失败用例；
- 如果是用户报上来的问题，往往需要花些工夫复现。尤其是图形界面或并发程序，若故障依赖事件到达或线程调度的相对时序，复现会更加困难。

无论如何，把测试用例做小、做稳定都是极其划算的投资：在定位和修复期间你需要反复运行它成百上千次；而在修复完成后，你还要把它永久留进回归测试套件，防止同一个问题死灰复燃。一旦拿到明确可复现的失败用例，让这条测试通过就成了清晰的验收目标。

来看一个具体例子：假设你编写了如下函数：

```ts
/**
 * 查找字符串中出现次数最多的单词。
 * @param text 包含零个或多个单词的字符串；单词是由非字母数字字符分隔的连续字母数字串
 * @returns text 中出现次数最多的单词（忽略英文字母大小写）
 */
function mostCommonWord(text: string): string {
    ...
}
```

有用户把莎士比亚全部剧作拼接在一起传入该函数：`mostCommonWord(allShakespearesPlaysConcatenated)`，结果本该返回 `"the"` 或 `"a"` 这类常见英文词，却意外返回了 `"e"`。莎翁全集有十万行、超过八十万个单词，直接拿着如此庞大的输入去单步调试痛苦不堪。此时应先利用**二分缩减**把输入缩放到仍能复现同类缺陷的最小规模：

- 只传入前一半剧作，是否依然复现相同的 bug？（若是，继续对半切分！）
- 只传入某一部剧作呢？
- 只传入某一段独白呢？

先在小测试用例上找到原因并修复，然后再用最初那份超大输入验证，确认同一个 bug 确实已被彻底解决。

::: example 阅读练习：缩减测试用例与补充回归测试

**练习 1：把缺陷报告缩减为更小输入**

用户报告调用 `mostCommonWord("chicken chicken chicken beef")` 返回了 `"beef"` 而不是 `"chicken"`。在开始调试前，为了缩短和简化输入，以下哪些测试用例值得尝试？（提示：多选时不仅看最极简的一个，因为最极简的输入有时已经不再触发缺陷。）

- `mostCommonWord("chicken chicken beef")` —— **值得尝试**。缩短了列表长度，仍保持第一个词比第二个词频次更高（2 vs 1），可验证是不是少于 3 次重复就正常。
- `mostCommonWord("Chicken Chicken Chicken beef")` —— **不值得**。引入了大小写混用这一新变量，比原用例更复杂而非更简单。
- `mostCommonWord("chicken beef")` —— **不值得**。两个词都只出现 1 次，按规格返回 `"beef"` 本身就是**合法**输出，不再是 bug。
- `mostCommonWord("a b c")` —— **不值得**。三个词均出现 1 次，与原失败结构无关，返回任意一个都合法。
- `mostCommonWord("c c c b")` —— **值得尝试**。在保持 `3:1` 词频结构的前提下，把长单词简化为单字母单词，排除词长或特定字母引发问题的可能。

**练习 2：修复后的回归测试**

假设你最终把 `"chicken chicken chicken beef"` 缩减到 `"c c b"`（同样复现了错误），查明原因并修复了 bug，现在 `"c c b"` 和 `"chicken chicken chicken beef"` 都返回了正确答案。接下来应当将哪些测试加入回归测试套件？

- `assert.strictEqual(mostCommonWord("chicken chicken chicken beef"), "chicken")` —— **应当添加**（原始用户报告的失败用例）。
- `assert.strictEqual(mostCommonWord("c c b"), "c")` —— **应当添加**（精简后的最小复现用例，运行快、定位准）。
- `assert.strictEqual(mostCommonWord("c b"), "c")` —— **不应添加**！在输入 `"c b"` 下 `"c"` 和 `"b"` 频次同为 1，按规格返回 `"b"` 也是完全正确的，强行断言必须等于 `"c"` 属于**错误的测试用例**。
- “不应修改测试套件，因为规格没有变” —— **错误**。发现并修复缺陷后，正应把遗漏覆盖该缺陷的用例补进回归套件。
:::

## 运用科学方法定位 Bug（Find the Bug Using the Scientific Method）

拿到最小复现用例后，就可以运用**科学方法（Scientific method）**定位故障根因：

1. **研究数据（Study the data）**：仔细检查触发故障的输入、错误输出结果、失败断言以及异常栈轨迹。
2. **提出假设（Hypothesize）**：提出一个与当前所有已知数据相容的假设，判断缺陷可能在哪里（或者不可能在哪里）。一开始假设宜宽泛、宏观。
3. **设计实验（Experiment）**：设计并执行实验来检验你的假设。初期实验最好是**只观察、不扰动**系统的无害探针。
4. **循环迭代（Repeat）**：把实验采集到的新数据纳入已知事实，淘汰被证伪的假设，提出更精准的新假设，逐步缩小搜索范围。

当然，并不是每个 bug 都需要摆出这套完整流程。只要做好了快速失败与断言，多数 bug 会直接在源头附近抛出异常，看一眼栈轨迹和代码就能秒解。那什么时候该切换为科学方法呢？一个经验法则是 **10 分钟法则**：如果你凭直觉东翻西看找了 10 分钟还没头绪，就该立刻停下来，改用系统化的科学方法，并**把过程从大脑工作记忆搬到纸笔或文本记录中**。每一轮迭代记下四项：

- **假设（Hypothesis）**：基于目前掌握的信息，你认为缺陷位置或成因是什么？
- **实验（Experiment）**：你打算做什么来证实或证伪该假设？
- **预测（Predictions）**：如果假设成立，实验预期会产生什么结果？
- **观察（Observations）**：实验实际发生了什么？

::: example 阅读练习：识别科学方法的步骤

将失败用例简化为最小输入的过程本身就是科学方法的缩影。判断以下各步分别对应科学方法的哪一阶段：

1. 用户报告 `mostCommonWord("chicken chicken chicken beef")` 返回了 `"beef"` 而不是 `"chicken"`。
   —— **研究数据（Study the data）**。
2. “也许引发失败的并不是 `'chicken'` 和 `'beef'` 这两个具体单词，真正起决定作用的是它们出现的次数。”
   —— **提出假设（Hypothesize）**。
3. 运行测试用例 `mostCommonWord("a a a b")` 观察输出。
   —— **设计并运行实验（Experiment）**。
:::

### 1. 研究数据（Study the Data）

异常提供的**栈轨迹（stack trace）**是最重要的原始数据之一。学会快速阅读栈轨迹能为你省下大量排查时间：

- 在典型的栈轨迹中，**最新调用在最顶部，最早调用在最底部**；
- 顶部（底层库报错处）和底部（测试框架或运行时入口）往往是你没写过的库代码，而**你自己的代码——也是缺陷最可能藏身的地方——通常夹在中间**；
- 不要被库函数调用吓住，从上往下扫视栈轨迹，直到看见熟悉的文件名与函数名，直接跳转到那一行。

::: example 阅读练习：阅读并还原异常栈轨迹

假设 Ben Bitdiddle 在运行 TypeScript 程序时收到如下栈轨迹：

```text
Error: ENOENT: no such file or directory, open 'art-coordinates.txt'
 at Object.openSync (fs.js:476:3)
 at Object.readFileSync (fs.js:377:35)
 at Object.drawPersonalArt (src/turtlesoup.ts:92:5)
 at Context.<anonymous> (test/turtlesoup.test.ts:13:9)
 at processImmediate (internal/timers.js:461:21)
```

**第一部分：定位关键代码行**

1. 真正抛出异常的是哪一行？文件名 **`fs.js`**，行号 **`476`**（栈顶最内层调用）。
2. 异常抛出时，Ben 自己的代码中最后执行到哪一行？文件名 **`src/turtlesoup.ts`**，行号 **`92`**（从栈顶向下遇到的第一处用户代码）。
3. 这条栈轨迹中，Ben 自己代码的入口点（最早被调用的一行）在哪里？文件名 **`test/turtlesoup.test.ts`**，行号 **`13`**（从栈底向上进入用户代码的第一帧）。

**第二部分：按时间先后排序事件**

1. **第 1 步**：Ben 运行自己的测试套件（底层测试运行器触发 `processImmediate`）。
2. **第 2 步**：一条 `turtlesoup` 单元测试调用 `drawPersonalArt`（`test/turtlesoup.test.ts:13`）。
3. **第 3 步**：`drawPersonalArt` 尝试通过 `fs` 库读取文件（`src/turtlesoup.ts:92` → `fs.js:377`）。
4. **第 4 步**：`fs.js` 内部尝试打开不存在的文件 `art-coordinates.txt` 并抛出 `ENOENT` 错误（`fs.js:476`）。
:::

### 2. 提出假设（Hypothesize）

程序最终抛出异常或返回错误结果的地方，**未必就是缺陷真正所在之处**。有缺陷的代码可能先造出一个错误值，经过好几个完全无辜的模块传递后，才在下游某处引爆。因此，你的假设应当针对“缺陷真正藏在哪一环（以及肯定不在哪一环）”。

把程序想象成一条**数据流（dataflow）**或算法流水线，一次排除整段代码，会非常高效。仍以 `mostCommonWord()` 为例，假设它由三个辅助函数串联而成：

```ts
/**
 * 查找字符串中出现次数最多的单词。
 */
function mostCommonWord(text: string): string {
    const words: Array<string> = splitIntoWords(text);
    const frequencies: Map<string, number> = countOccurrences(words);
    const winner: string = findMostFrequent(frequencies);
    return winner;
}
```

下图展示了 `mostCommonWord()` 的模块间数据流向：

![mostCommonWord 函数的数据流图：原始文本 text 流入 splitIntoWords 生成单词数组 words，再流入 countOccurrences 生成词频映射 frequencies，最后流入 findMostFrequent 输出最高频单词 winner](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec13-dataflow.svg)

假设我们在 `countOccurrences()` 中遇到了意外异常。那么沿着数据流下游的所有部分都可以直接排除嫌疑——例如不必去翻看 `findMostFrequent()`，因为报错时它根本还没执行。结合数据流，按时间从故障点倒推，合理且完备的假设只有以下几种：

- 缺陷在 `countOccurrences` 内部：输入合法，但函数自己抛出了异常；
- 缺陷在 `splitIntoWords` 与 `countOccurrences` 的衔接契约上：两函数各自都实现了自己的规格，但前者保证的后置条件未能满足后者要求的前置条件；
- 缺陷在 `splitIntoWords` 内部：输入合法，却产出了错误输出；
- 缺陷在传入 `mostCommonWord` 的原始输入上：`text` 本身违反了整个函数的前置条件。

**先检验哪个假设？用二分查找（Binary search）！** 调试本质上是搜索过程，你可以把整条数据流从中间劈开——比如先在 `splitIntoWords` 和 `countOccurrences` 之间插入断言、断点或打印探针，检查中间结果 `words` 是否正确。只做这一次实验，就能把嫌疑范围砍掉一半，明确接下来该查上游还是下游。

#### 差异调试（Delta debugging）

在缩减测试用例的过程中，如果能找到一对非常接近、恰好“夹住”缺陷的用例——一个通过、一个失败——就能立刻获得极具价值的假设线索。例如：`mostCommonWord("c c, b")` 失败，而 `mostCommonWord("c c b")` 成功。

此时只需对比两次执行的差异（delta）：哪些代码路径在失败用例中被执行而在成功用例中被跳过（或反之）？缺陷就极可能藏在这些差异代码里。这种比较成功运行与失败运行以定位故障的方法称为**[差异调试（Delta debugging）](https://en.wikipedia.org/wiki/Delta_Debugging)**。

另一种常见的差异调试场景是**回归测试突然挂掉**：利用 Git 等版本控制系统回溯最近一次通过该测试的提交，然后用二分法（如 `git bisect`）对比正常旧版本与失败新版本之间的代码改动，很快就能锁定引入 bug 的那次提交。

#### 按嫌疑概率排列假设优先级（Prioritize hypotheses）

提出假设时，应充分考虑系统各层的可靠度差异，优先怀疑最容易出错的环节：

- 久经沙场的老代码通常比你刚写的新代码更可靠；
- 标准库/成熟第三方库通常比你自己的业务代码更可靠；
- TypeScript 编译器、JavaScript 运行时、操作系统乃至硬件底座，一层比一层经过了更充分的检验。除非你有强有力的反证，否则不要轻易把锅甩给编译器或操作系统。

::: example 阅读练习：排列调试排查顺序

假设你正在调试偶尔返回错误结果的 `quadraticRoots` 函数：

```ts
/**
 * 求解一元二次方程 ax^2 + bx + c = 0。
 * @param a 二次项系数，要求 a != 0
 * @param b 一次项系数
 * @param c 常数项
 * @returns 方程实根列表
 */
function quadraticRoots(a: number, b: number, c: number): Array<number> { ... }
```

请按最合理的优先级从 `1` 到 `3` 排列以下行动：

1. **第一步（1）**：**复现 bug（Reproduce the bug）**。先稳定复现问题并拿到最小失败输入，否则一切后续实验都无从谈起。
2. **第二步（2）**：**在函数各处插入 `console.log()` 打印中间计算值**。优先排查自己刚编写的逻辑和数据流中间状态。
3. **第三步（3）**：**把代码从 Chrome 换到 Firefox 中运行**。浏览器/JavaScript 引擎高度可靠，只有排除自身逻辑问题后才最后怀疑运行时环境。
:::

### 3. 设计并执行实验（Experiment）

一个好的假设应当给出明确的**预测**（例如“执行到此处时变量 `x` 的值出了错”或“这个分支根本没走到”），而实验正是为了检验这个预测。最好的实验是**探针（probe）**——温和地观察程序内部状态，尽量减少对原有系统的干扰。

#### 再谈断言（Assertions, revisited）

前面已经深入介绍过一类极佳的探针：[运行时断言](#断言assertions)。例如在排查时怀疑变量 `x` 超限，可以在怀疑位置临时插入 `assert(x <= 100);`。断言的优点是不必人工肉眼翻看输出；如果该条件在规格上普遍成立，调试结束后甚至可以永久保留在代码里（但若只是针对当前特定调试用例才成立的条件，调试完务必移除）。需注意在默认关闭断言的语言（如 Java）中，别被“其实根本没跑的断言”欺骗。

#### 打印语句与日志（Print statements & logging）

打印调试（历史习惯上也叫 `printf` debugging）几乎适用于所有编程语言。它的缺点是直接改动了源代码，长期调试后如果忘了还原，很容易留下一地乱七八糟的打印语句；同时打印探针应带清晰标记（如 `"start of calculateTotalBonus"`），不要在十五个地方全都打印 `"hi!"`，最后自己都分不清哪条对应哪行。

更成熟的做法是使用**日志框架（logging）**：在代码中长期保留有价值的观测点，通过全局开关（如 `DEBUG` 标志或日志级别）控制输出。浏览器和 Node 内置的 [`console`](https://developer.mozilla.org/en-US/docs/Web/API/Console#outputting_text_to_the_console) API 就提供了分级输出：`console.log()`、`console.info()`、`console.warn()`、`console.error()`；而在生产系统中，常会使用像 [winston](https://www.npmjs.com/package/winston) 这样的日志库，把结构化日志写入文件或远程服务器，用于线上故障诊断。

**打印探针同样严禁引入副作用！** 下面这段代码就是一个危险反例——在打印时重复调用了递归函数自身：

```ts
// 反例：打印探针本身调用了 recursiveHelper(arr)，不仅多跑一遍甚至倍增指数级耗时，
// 若有副作用还会改变程序行为！
function recursiveHelper(arr: Array<number>): number {
    ...
    console.log("recursiveHelper returning:", recursiveHelper(arr)); // 极其危险！
    return recursiveHelper(arr);
}
```

正确做法是先把返回值存进常量，再打印并返回同一个常量，既杜绝副作用与重复计算，又保证日志打印的正是实际返回的值：

```ts
// 正例：将返回值保存进常量后再打印
function recursiveHelper(arr: Array<number>): number {
    ...
    const output = recursiveHelper(arr);
    console.log("recursiveHelper returning:", output);
    return output;
}
```

此外，在 TypeScript/JavaScript 中打印 `Map` 或 `Set` 时有一个常见坑：它们默认的 `toString()` 会输出毫无信息量的 `"[object Map]"`。用字符串拼接 `console.log("map is " + map)` 会踩中这个坑。正确做法有两种：

```ts
// 方式一：将对象作为 console.log 的独立参数传入
console.log("map is", map);

// 方式二：使用 Node 的 util.inspect 格式化对象内容
import util from 'node:util';
console.log("map is " + util.inspect(map));
```

::: example 阅读练习：提交前清理调试探针

下面这段代码已经调试完成，但还残留着调试期间写下的语句：

```ts
/**
 * 将客户持有的货币兑换为目标货币。
 * @param fromCurrency 客户当前持有的货币（如 DOLLAR）
 * @param fromValue 持有金额（如 145.23）
 * @param toCurrency 客户想兑换的目标货币（如 EURO），必须与 fromCurrency 不同
 * @returns 扣除汇率与银行手续费后客户实际得到的目标货币金额
 */
function convertCurrency(fromCurrency: Currency, fromValue: number, toCurrency: Currency): number {
    assert(fromCurrency !== toCurrency);

    const rate: number = getConversionRate(fromCurrency, toCurrency);
    console.log("conversion rate is " + rate);

    const fee: number = getFee();
    assert(fee === 0.01); // 目前银行收取 1% 手续费

    return fromValue * rate * (1 - fee);
}
```

在执行 `git commit` 和 `git push` 之前，应当删除哪几行？

- `assert(fromCurrency !== toCurrency);` —— **保留**。这是参数前置条件检查（规格明确要求两币种不同），属于永久性防御断言。
- `const rate: number = getConversionRate(fromCurrency, toCurrency);` —— **保留**（核心计算逻辑）。
- `console.log("conversion rate is " + rate);` —— **删除**。临时打印调试探针，不应留进正式提交。
- `const fee: number = getFee();` —— **保留**（核心计算逻辑）。
- `assert(fee === 0.01); // 目前银行收取 1% 手续费` —— **删除**。规格并未约定手续费恒为 `0.01`，这只是针对当前费率假设的临时探针，一旦银行调整手续费就会误杀正常程序。
- `return fromValue * rate * (1 - fee);` —— **保留**（返回值计算）。
:::

#### 交互式调试器（The debugger）

第三类强力探针是使用**调试器（debugger）**设置断点（breakpoint），让程序在指定位置暂停，单步推进并实时检视任意变量的状态。调试器虽然需要一点学习成本，但回报极高。交互式调试器通常提供以下单步控制动作：

- **Step in（步入）**：进入当前暂停行所调用的第一个函数内部并停在其第一行；
- **Step out（步出）**：执行完当前被调函数的剩余部分，返回并暂停在调用方的下一处；
- **Step over（步过）**：把当前行的函数调用当作一步直接跑完，停在当前函数的下一行（等效于一步完成 step in + step out）；
- **Continue（继续）**：恢复程序全速运行，直到命中下一个断点或程序结束。

程序在断点暂停时，还可以打开 **Debug Console（也称 Debug REPL，读取-求值-打印循环）**，直接在当前暂停的栈帧上下文中执行任意表达式，检视局部变量甚至调用辅助函数。此外，调试器并不只属于 VS Code——早在 1986 年发布的 [GDB](https://en.wikipedia.org/wiki/GNU_Debugger) 至今仍广泛使用；除了找 bug，调试器也是理解陌生大型代码库（program comprehension）的利器。

与打印调试相比，打印需要提前猜好“要在哪几行打印哪些变量”，事后再拼凑执行过程；调试器则允许你在暂停现场按需追问深层状态，且**事后无需清理任何代码修改**（注意：虽然某些调试器允许在运行时直接改写变量值，但极不推荐这么做，往往会制造更多混乱）。学习 6.102 课程时，可通过 VS Code 的 Praxis Tutor 完成 *Error Interpretation*、*Effective Print Probes*、*Print Debug Strategies*、*Basic Debugger*、*Debug Session*、*The Debug REPL* 及中高级调试会话练习来熟练这些操作。

> “即使在使用交互式调试器时，也应当始终明确自己当前的假设以及验证它所需的步骤……调试器是极佳的工具——但前提是它与严谨的思考相结合。”
> —— Andreas Zeller，《*Why Programs Fail*》，第 8 章

#### 替换组件实验（Swap components）

如果你怀疑缺陷藏在某个模块中，且手里恰好有满足同一接口的替代实现，就可以做替换对比实验：

- 怀疑自己的 `binarySearch()` 有问题？临时换成更简单直观的 `linearSearch()` 试试；
- 怀疑 JavaScript 运行时？换个浏览器或不同版本的 Node 跑一下；
- 怀疑操作系统或硬件？换台系统或机器测试。

不过，正如[按嫌疑概率排列假设](#按嫌疑概率排列假设优先级prioritize-hypotheses)所强调的，无端怀疑底层可靠组件只会浪费时间，除非已有充分线索指向它。

#### 一次只修一个 Bug（One bug at a time）

在调试某个缺陷的过程中，顺带发现其他问题（例如读代码时发现另一处错漏）是非常常见的。此时务必保持克制：

- **维护一份 Bug 清单（Bug list）**：把新发现的问题记在笔记本、文本文件或 GitHub Issues 里，留待后续处理；
- **不要中途递归切换主线**：不要立刻去追查新问题，否则大脑栈帧一深，很容易忘记原本在查什么；也不要在调试实验期间顺手大改无关代码，因为你不知道这些改动会不会污染当前实验结果；
- 只有当新发现的问题直接阻断了当前调试（例如让程序随机崩溃导致无法稳定跑完实验）时，才应先撤回或注释当前探针、把原问题记入清单，优先解决阻塞项。

#### 先别急着动手“修复”（Don't fix yet）

调试时很容易冲动：刚猜出一个可能原因，就跳过探针直接改代码“试着修一下”。这几乎总是坏习惯：

1. 它会退化成漫无章法的“猜一猜、试一试（guess-and-test）”编程，把代码越改越臃肿脆弱；
2. 所谓的“修复”可能只是掩盖了表象症状，真正的病根还留在代码里。例如遇到 `RangeError` 时直接加一个 `try { ... } catch (e) {}` 吞掉异常，绝对不是在修复问题，而是在制造更大的隐患。

::: example 阅读练习：识别“打补丁掩盖症状”的过早修复

下面这段 `isAnagram` 代码经过了一番“修修补补”式的调试：

```ts
/**
 * @returns 当且仅当 word1 是 word2 的字母异位词（字符排列）时返回 true
 */
function isAnagram(word1: string, word2: string): boolean {
    if (word1 === "" || word2 === "") {
        return word1 === "" && word2 === "";
    }

    try {
        word1 = sortCharacters(word1);
        word2 = sortCharacters(word2);
        return word1 === word2;
    } catch (e) { return false; }
}
```

哪几条 `return` 语句很可能是为了“掩盖缺陷”而打的补丁，而不是真正解决了根因？

- `return word1 === "" && word2 === "";` —— **是掩盖缺陷的补丁**。它把空字符串硬生生分流成特判，通常是因为底层的 `sortCharacters` 对空字符串处理有 bug，作者没有修好 `sortCharacters`，而是在调用处绕开它。
- `return word1 === word2;` —— **不是**。这是函数正常的核心比较逻辑。
- `catch (e) { return false; }` —— **是掩盖缺陷的补丁**。盲目捕获所有异常并一律返回 `false`，把内部异常与真正“不是异位词”混为一谈，彻底掩盖了真正抛错的原因。
:::

### 4. 循环迭代与实践法则（Repeat）

每次实验结束后，对照观察结果更新你的假设：若与预测相悖，推翻原假设并提出新假设；若与预测吻合，则收窄假设继续深挖，直到精准定位根因。

#### 保留审计日志（Keep an audit trail）

这是 Agans 调试九法则中的重要一条。如果一个 bug 查了几分钟、经历两轮以上“研究-假设-实验”循环还没解决，立刻开始用文本文件记笔记：

- 当前正在验证的假设；
- 为检验该假设所做的实验；
- 实验的实际观察结果（测试通过还是失败、程序输出、调试信息以及完整栈轨迹）。

差异调试和输入二分通常需要很多轮迭代，人脑的短期工作记忆很快就会把“试过哪些输入、哪次通过、哪次失败”搅成一锅粥，写下来远比硬记可靠。

#### 检查电源插头（Check the plug）

当多轮调试下来所有观察结果都显得自相矛盾、毫无道理时，请想起 Agans 的另一条法则：**Check the plug**——质疑你认为理所当然的前提假设。就像电器按开关没反应时，先别急着拆开关，先看看插头到底插没插上、插座有没有电。

在编程里，“检查插头”的典型场景包括：

- **确认正在运行的代码与你正在阅读的源码一致**：如果行为怎么都对不上号，怀疑一下是不是还在跑旧的编译产物！拉取最新代码，删除所有编译生成的 `.js` 文件并重新编译全部 TypeScript 源码；
- **复核失败的测试用例本身是否写错了**：它传入的输入是否合法？它断言的预期输出是否真的符合规格？

> 调试的六个阶段（《*Why Programs Fail*》，第 2 章）：
> 1. 这不可能发生。（That can't happen.）
> 2. 在我机器上明明好好的。（That doesn't happen on my machine.）
> 3. 这根本不应该发生。（That shouldn't happen.）
> 4. 到底为什么会发生？（Why does that happen?）
> 5. 哦，我明白了。（Oh, I see.）
> 6. 这段代码以前到底是怎么跑通的？！（How did that ever work?）

#### 不是你亲手修好的，就不算真正修好（If YOU didn't fix it, it isn't really fixed）

在复杂系统中，有时 bug 会莫名其妙自己“消失”。如果你根本不知道自己做了什么（或者为什么会好），那它几乎肯定**并没有被修好**，只是被环境变化暂时掩盖了，迟早会在某一天重新冒出来（下一讲并发编程中的“海森堡 bug”正是典型例子）。

系统化调试建立信心的完整闭环是：**先稳定复现失败状态 → 在不修改功能的前提下查明根因 → 根据对根因的理解精准修复 → 亲眼看到系统因为这一改动从失败转为通过，且明白其中因果**。

## 修复 Bug（Fix the Bug）

查明缺陷根因后，接下来才进入真正的设计修复阶段：

1. **辨别编码失误与设计缺陷**：不要草率贴上补丁了事。想清楚这是拼写错误、参数传反等局部编码失误，还是接口欠规格、抽象不合理等设计问题？如果是设计缺陷，应当退一步审视整体设计，至少检查同一个故障接口的所有其他调用方是否也埋着同样的雷。
2. **举一反三并评估副作用**：如果在这里发现了除零错误，代码库其他地方是否也写了类似的除法？同时思考这次修改会不会破坏其他依赖方。
3. **撤销所有调试探针**：定位过程中临时注释掉的代码、加上的 `console.log()` 或特定用例断言，提交前务必全部清理干净。用 `git diff` 逐行复核变更，是防止探针残留的最好习惯。
4. **补充回归测试**：将最小复现用例（以及必要时的原始报告用例）加入回归测试套件，运行全量测试确认两件事：（a）该缺陷已被修复；（b）没有引入任何新缺陷。
5. **提交并复盘（Add, Commit, Push, and Reflect）**：保存成果后花一点时间复盘：这次调试哪一步最有效？日后如何从源头预防同类错误？真正修好一个 bug 后，你应该对整个系统有更强的掌控感；如果心里依然发虚，往往说明你只处理了表面症状，而未触及根因。

### 其他实用调试技巧

- **换一双眼睛看问题（Get a fresh view）**：Agans 九法则之一。把问题大声讲给别人听——即便对方完全不懂你在写什么——往往讲到一半你就自己看破了症结。这就是著名的**[橡皮鸭调试法（rubber-duck debugging）](https://en.wikipedia.org/wiki/Rubber_duck_debugging)**（或泰迪熊调试法）。
- **把问题描述写成文字（Describe it in writing）**：当橡皮鸭也不奏效时，试着起草一封（假想的）求助邮件。对照你的审计日志，在 1–2 个精炼段落里写清：
  1. **症状**：给出[最小可复现示例](https://stackoverflow.com/help/minimal-reproducible-example)，对比预期行为与实际行为，附上运行时错误信息并指出系统哪一部分出了错；
  2. **已做的实验**：列出已经检验过哪些假设、查过哪些资料，以及它们为什么没能解决当前问题；
  3. **站在读者视角审校**：如果别人把这份报告发给你，信息是否足以让你施以援手？很多时候，光是[把问题严谨地写下来](https://blog.regehr.org/archives/208)，答案自己就浮现了。
- **及时求助（Seek help）**：编程本就不易，向课程助教、同学、同事或技术社区寻求新鲜视角完全值得鼓励。
- **睡一觉再查（Sleep on it）**：大脑疲惫时调试效率会断崖式下跌，用适当休息换取清醒判断，往往比硬熬更省时间。

## 调试方法如何支撑软件质量

本讲系统探讨了如何降低调试成本并高效定位疑难缺陷：

- **避免调试**：借助静态类型检查、自动动态检查与不可变性从源头消灭缺陷；
- **限制缺陷传播范围**：用快速失败与断言阻断错误扩散，借增量开发、单元测试、高频版本提交、模块化、封装与最小化变量作用域缩小搜索空间；
- **系统化调试**：先稳定复现并保留回归测试，再运用科学方法（二分法与差异调试构造假设，用断言、日志和调试器等低扰动探针验证，并记录审计日志）；
- **彻底修复**：直面根因而非遮掩表象。

这些实践直接强化了软件质量的三大核心支柱：

- **避免出错（Safe from bugs）**：预防整类错误发生，并高效清除已经潜入的缺陷；
- **易于理解（Easy to understand）**：静态类型、`const`/`readonly` 声明与运行时断言都是可执行的设计文档；最小化变量作用域则显著减轻读者追踪状态的认知负担；
- **易于修改（Ready for change）**：断言与静态检查把关键假设变成了自动化守门员，当未来程序员重构或扩展代码时，任何意外破坏都会被第一时间捕获。

::: insight
调试的核心是最大化每次实验获得的信息，而不是不断修改代码碰运气。先固定可复现输入，再只改变一个变量并记录结果；当观察会影响时序时，应改用可控日志、事件记录或确定性测试环境，避免探针本身改变故障。
:::
