---
title: 设计规格
type: lecture
lecture: 5
tags: [规格设计, 非确定性, 可变性, 别名, 行为契约]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/05-designing-specs/'
---
# Lec 5 设计规格（Designing Specifications）

## TL;DR

- 欠定规格（underdetermined specification）允许同一合法输入对应多种合法输出，从而在算法、性能与数据结构上为实现者保留自由度。
- 声明式规格直接描述“结果与初始状态满足什么性质”，操作式规格则逐步描述“如何计算”；公共接口应优先采用更简短、且不泄露实现细节的声明式规格。
- 规格 $S_2$ 比 $S_1$ 更强，当且仅当 $S_2$ 的前置条件更弱（或相等）且在满足 $S_1$ 前置条件的输入上后置条件更强（或相等）；用更强的规格替换旧规格不会破坏现有客户端。
- 传参或返回可变对象会制造跨模块别名，使双方隐式互相干扰并迫使契约变成难以维持的“终身约束”；优先使用不可变类型与只读接口（并警惕底层别名泄露）才能从根源消除这类缺陷。

## 规格设计的三维权衡与学习目标

在前一讲 [Lec 4 接口规格](./lec4.md) 中，我们看到规格如何充当客户端与实现者之间的行为契约。本讲进一步讨论如何比较针对相似行为的不同规格，并在设计接口时做出合理权衡。我们主要从以下三个维度对比规格：

1. **确定性（determinism）**：对于给定输入，规格是仅规定唯一合法输出，还是允许一组合法的输出？
2. **声明性（declarativeness）**：规格是直接刻画结果应满足的性质，还是详细列出计算步骤？
3. **强度（strength）**：规格是把合法实现限制在很小的集合内，还是允许更广泛的实现方式？

完成本讲学习后，你应当能够：

- 理解**欠定规格（underdetermined specs）**，识别并评估非确定性的函数规格；
- 区分**声明式（declarative）**与**操作式（operational）**规格，并能够编写声明式规格；
- 理解前置条件、后置条件以及规格整体的强弱概念，并能比较不同规格的强弱关系；
- 结合可变性、别名风险与使用上下文，编写连贯、实用且强度恰当的规格说明。

## 确定性规格 vs. 欠定规格

先考察 `find` 函数的两个具体实现：

```ts
function findFirst(arr: Array<number>, val: number): number {
    for (let i = 0; i < arr.length; i++) {
        if (arr[i] === val) return i;
    }
    return arr.length;
}

function findLast(arr: Array<number>, val: number): number {
    for (let i = arr.length - 1; i >= 0; i--) {
        if (arr[i] === val) return i;
    }
    return -1;
}
```

这里的后缀 `First` 和 `Last` 并不是 TypeScript 语法，仅用于在讨论中区分两个实现版本；在真实代码中，它们都命名为 `find`。同理，我们也为下面讨论的不同规格加上描述性后缀以便区分。先看第一个规格：

```text
function findExactlyOne(arr: Array<number>, val: number): number
  requires: val occurs exactly once in arr
  effects:  returns index i such that arr[i] = val
```

`findExactlyOne` 是一个**确定性（deterministic）**规格：只要调用状态满足前置条件，输出结果就完全确定——对任意合法输入，只存在唯一合法的返回值和最终状态。上面给出的 `findFirst` 和 `findLast` 都满足这份规格，因此若客户端只依赖 `findExactlyOne`，这两个实现可以安全互换。

再看一个略作放宽的规格：

```text
function findOneOrMore,AnyIndex(arr: Array<number>, val: number): number
  requires: val occurs in arr
  effects:  returns index i such that arr[i] = val
```

这份规格**不是确定性的**：如果 `val` 在 `arr` 中出现多次，它并不限定必须返回哪一个下标，只要求通过返回的下标访问 `arr` 时能够取到 `val`。也就是说，对于某些合法输入，规格允许多个合法输出。

::: definition 欠定规格（Underdetermined Specification）
在软件工程与并发编程语境中，“非确定性代码（nondeterministic code）”通常指在相同输入下每次运行结果可能不同的代码（例如依赖随机数或并发调度时序）。然而，一条不具确定性的规格**并不要求**其实现是非确定性的——它可以由行为完全确定的代码实现（如 `findFirst` 或 `findLast`）。为避免混淆，我们将允许同一合法输入对应多个合法输出的规格称为**欠定规格（underdetermined specification）**。
:::

`findFirst` 和 `findLast` 分别以各自完全确定的方式满足 `findOneOrMore,AnyIndex`，但客户端不能假定其中某一个的特定返回策略。当然，某种抛硬币决定从左往右还是从右往左搜索的随机实现也满足该规格；不过在实际工程中，欠定规格通常表达的是“将选择权留给实现者在编写实现时静态决定”。

::: example 阅读练习：区分实现是否满足规格 & 判断规格是否欠定

1. **Distinguished（识别不满足规格的输入）**：
   仍使用上述 `findFirst`（未找到返回 `arr.length`）与 `findLast`（未找到返回 `-1`），考察如下规格：
   ```text
   function find(arr: Array<number>, val: number): number
     requires: nothing
     effects:  returns largest index i such that arr[i] = val, or -1 if no such i
   ```
   - **哪些输入能证明 `findFirst` 不满足该规格？**
     - 选项：`[1, 2, 2], 2`；`[1, 2, 3], 2`；`[1, 2, 2], 4`；以上皆非（`findFirst` 满足规格）。
     - **答案**：`[1, 2, 2], 2` 和 `[1, 2, 2], 4`。
     - **解析**：输入 `([1, 2, 2], 2)` 时，规格要求返回最大下标 `2`，但 `findFirst` 从左遍历返回 `1`；输入 `([1, 2, 2], 4)` 时，规格要求未找到返回 `-1`，但 `findFirst` 返回 `arr.length` 即 `3`。只有 `([1, 2, 3], 2)` 恰好只有一个匹配且在下标 `1`，不足以暴露不匹配。
   - **哪些输入能证明 `findLast` 不满足该规格？**
     - **答案**：以上皆非，`findLast` 满足该规格！
     - **解析**：`findLast` 从 `arr.length - 1` 递减遍历，首次命中即为最大下标 `i`；遍历结束仍未命中则返回 `-1`，在所有输入上完全满足后置条件。

2. **Over/under（判断确定性 vs. 欠定）**：
   判断以下 4 个 `find` 规格分别是确定性（deterministic）还是欠定（underdetermined）：
   1. `requires: val occurs exactly once in arr`；`effects: returns index i such that arr[i] = val`
      - **答案**：**确定性（deterministic）**。前提保证了 `val` 仅出现一次，合法输出下标唯一。
   2. `requires: nothing`；`effects: returns largest index i such that arr[i] = val, or -1 if no such i`
      - **答案**：**确定性（deterministic）**。无论 `val` 出现 `0` 次、`1` 次还是多次，“最大下标或 `-1`”在每个输入上都有唯一确定的值。
   3. `requires: val occurs in arr`；`effects: returns an index i such that arr[i] = val`
      - **答案**：**欠定（underdetermined）**。前提只保证至少出现一次，当 `val` 出现多次（如 `[2, 2]` 中找 `2`）时，下标 `0` 与 `1` 都合法。
   4. `requires: val occurs in arr`；`effects: returns largest index i such that arr[i] = val`
      - **答案**：**确定性（deterministic）**。在 `val` 至少出现一次的前提下，最大下标依然唯一。
:::

## 声明式规格 vs. 操作式规格

分类规格的另一维度是描述的抽象层次：

- **操作式规格（Operational specification）**：给出一系列执行步骤或算法过程，伪代码风格就属于操作式规格。
- **声明式规格（Declarative specification）**：不描述中间计算步骤，只陈述最终结果必须满足的性质，以及输出与初始状态之间的关系。

**声明式规格几乎总是优于操作式规格。** 它通常更简短、更易读，更重要的是，它不会无意中把实现步骤写进契约里。假如操作式描述说“沿数组依次查找直到找到 `val`”，不仅含糊，还会暗示客户端“搜索按索引升序进行且返回最小下标”——这会剥夺实现者改用反向搜索或二分查找的自由；若后续修改实现，已经依赖该暗示的客户端就会出错。

程序员之所以有时滑向操作式规格，是因为误把规格注释当成了向维护者解释算法原理的地方。需要解释实现思路时，请将注释写在**函数体内部**，不要写进接口规格注释。

同一语义往往存在多种等价的声明式写法：

```text
function startsWith(str: string, prefix: string): boolean
  effects: returns true if and only if there exists a string suffix such that prefix + suffix = str
```

```text
function startsWith(str: string, prefix: string): boolean
  effects: returns true if and only if there exists integer i such that str.substring(0, i) = prefix
```

```text
function startsWith(str: string, prefix: string): boolean
  effects: returns true if and only if the first prefix.length characters of str match the string prefix
```

我们可以挑选对客户端和维护者都最清晰的表述。此外，这些 `startsWith` 规格除了函数签名的参数个数与类型外没有额外前置条件，因此为简洁起见直接省略 `requires: nothing`。

::: example 阅读练习：识别最声明式的规格（Joint declaration）
考虑行为与 [`Array.join`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) 相同的函数：

```ts
function join(delimiter: string, elements: Array<string>): string
```

下列哪种 `effects` 写法最具有声明性？

1. `returns the result of looping through elements and alternately appending an element and the delimiter`
2. `returns concatenation of elements in order, with delimiter inserted between each pair of adjacent elements`
3. `append together the strings in elements, but at each step, if there are more elements left, insert delimiter`

- **答案**：第 2 项（`returns concatenation of elements in order, with delimiter inserted between each pair of adjacent elements`）。
- **解析**：第 1 项提到了“looping（循环）”和“alternately appending（交替追加）”，第 3 项提到了“at each step（每一步）”，两者都在描述执行步骤（操作式）；第 2 项直接刻画输出字符串与输入元素及分隔符之间的数学关系，是标准的声明式描述。
:::

## 更强 vs. 更弱的规格

在 [Lec 4 接口规格](./lec4.md) 中，我们讨论过只要两个实现都满足同一份规格，就可以安全替换实现。那么如果需要改变的不是实现，而是**规格本身**呢？假设已有不少客户端依赖当前规格 $S_1$，何时可以用新规格 $S_2$ 安全替换 $S_1$？

这就需要比较两条规格的**强度（strength）**。

::: definition 谓词与规格强弱（Strength of Specifications）
在[一阶逻辑](https://en.wikipedia.org/wiki/First-order_logic)中，**谓词（predicate）**是把输入映射为真或假的表达式。如果满足谓词 $P$ 的状态集合是满足谓词 $Q$ 的状态集合的真子集，则称 $P$ 比 $Q$ **更强（stronger）**，$Q$ 比 $P$ **更弱（weaker）**。若两者互不为子集，则称它们**不可比较（incomparable）**。

在规格中：
- 前置条件是输入状态上的谓词（前置条件越强，允许的合法输入集合越小）；
- 后置条件是输出状态与副作用上的谓词（后置条件越强，允许的合法输出与效果集合越小）；
- 整份规格则是所有可能函数实现上的谓词：**规格 $S_2$ 比 $S_1$ 更强，意味着满足 $S_2$ 的实现集合是满足 $S_1$ 的实现集合的真子集**（更受限、要求更严格）。
:::

::: theorem 规格强弱的判定准则
规格 $S_2$ 强于或等于规格 $S_1$，**当且仅当**：
1. $S_2$ 的前置条件**弱于或等于** $S_1$ 的前置条件；**并且**
2. 在所有满足 $S_1$ 前置条件的状态上，$S_2$ 的后置条件**强于或等于** $S_1$ 的后置条件。

满足上述条件时，任何满足 $S_2$ 的实现也必然满足 $S_1$，因此将契约从 $S_1$ 升级为 $S_2$ 对所有现有客户端都是安全的。
:::

直观地看：
- **放宽前置条件**不会破坏现有客户端——对调用者要求更少，原先合法的输入依然合法，还额外接纳了新输入；
- **收紧后置条件**不会破坏现有客户端——向调用者做出更多承诺，允许的输出更少，但全部落在客户端原本就准备接收的范围内。

以 `find` 系列规格为例：

1. `findExactlyOne`（要求 `val` 恰好出现一次；返回 `a[i] = val` 的下标）可以被替换为：
   ```text
   function findOneOrMore,AnyIndex(a: Array<number>, val: number): number
     requires: val occurs at least once in a
     effects:  returns index i such that a[i] = val
   ```
   `findOneOrMore,AnyIndex` **更强**，因为它的前置条件更弱（接纳了出现多次的情况）。

2. 它又可以进一步被替换为：
   ```text
   function findOneOrMore,FirstIndex(a: Array<number>, val: number): number
     requires: val occurs at least once in a
     effects:  returns lowest index i such that a[i] = val
   ```
   `findOneOrMore,FirstIndex` **更强**，因为前置条件相同，而后置条件更强（限定返回最小下标）。

3. 再考察下面这条规格：
   ```text
   function findCanBeMissing(a: Array<number>, val: number): number
     requires: nothing
     effects:  returns index i such that a[i] = val, or -1 if no such i
   ```
   将其与 `findOneOrMore,FirstIndex` 比较：`findCanBeMissing` 的前置条件更弱（允许 `val` 不存在），但对于满足 `findOneOrMore,FirstIndex` 前置条件的输入（`val` 至少出现一次），`findCanBeMissing` 去除了“返回最小下标”的要求，因此后置条件反而更弱。两者谁也不能替代谁，属于**不可比较（incomparable）**。

::: example 阅读练习：规格强弱的影响（Bulking up & One client, many implementers）

1. **Bulking up（加强规格的直接后果）**：
   当一条规格被加强时（多选题）：
   - 选项：`fewer implementations satisfy it`；`more implementations satisfy it`；`fewer clients can use it`；`more clients can use it`；`none of the above`。
   - **答案**：`fewer implementations satisfy it`（以及当加强来源于放宽前置条件时 `more clients can use it`，但就“加强”的一般定义而言，必然成立的是 `fewer implementations satisfy it`）。
   - **解析**：按定义，更强的规格只被更严格的子集实现所满足，因此满足它的实现更少；与此同时，由于前置条件只能放宽或保持不变，原有客户端一定仍能使用，不会变成“更少客户端能用”。

2. **One client, many implementers（单客户端、多实现者场景）**：
   前面讨论的都是“一个实现、多个客户端”。反过来，假设一个规格有**很多实现**（例如全班学生提交的作业解答），但只有**一个客户端**（自动评测测试套件）。怎样修改规格不会导致原本已经通过的旧实现突然失效？（多选）
   - 选项：`weaken the precondition`；`strengthen the precondition`；`weaken the postcondition`；`strengthen the postcondition`；`weaken the spec`；`strengthen the spec`。
   - **答案**：**`strengthen the precondition`**、**`weaken the postcondition`**、**`weaken the spec`**。
   - **解析**：要保证所有旧实现依然满足新规格，新规格允许的实现集合必须包含旧实现集合，即新规格必须**弱于或等于**旧规格。这等价于**加强前置条件**（减少需要处理的合法输入）或**放宽后置条件**（给实现者更多合法输出选项）。
:::

## 用几何图景理解规格空间

我们可以抽象地把所有可能的 TypeScript 函数看作一个二维平面空间，其中**每一个点代表一个具体的函数实现**。例如前面写过方法体的 `findFirst` 和 `findLast` 就是空间中的两个点：

![实现空间中的具体实现点 findFirst 与 findLast](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-space1.svg)

而一条**规格**则在这个空间中划出一个**区域**：满足该规格“前置条件蕴涵后置条件”契约的所有实现落在区域内部，不满足的落在区域外部。`findFirst` 和 `findLast` 都满足 `findOneOrMore,AnyIndex`，因此都位于该区域内：

![规格 findOneOrMore,AnyIndex 在实现空间中划出包含 findFirst 与 findLast 的合法区域](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-space2.svg)

可以把客户端想象成从外部望向这个空间的人：规格就是一道防火墙，只保证实际运行时拿到的实现落在区域内部，但不保证是哪一个点：

- **实现者**可以在区域内部自由移动（优化算法、重构代码或修补缺陷），而不必担心破坏客户端；
- **客户端**不知道自己会拿到区域里的哪一个点，只能依赖规格区域本身的保证，从而也能安全演进调用代码。

如果基于规格 $S_1$ 构造一条更强的规格 $S_2$，区域关系会如何变化？
- **收紧后置条件**会缩小区域：原本满足 $S_1$ 的实现（如 `findLast`）不再满足 $S_2$（如 `findOneOrMore,FirstIndex`），因此被排除在区域之外；但任何位于 $S_2$ 内的实现必定也满足 $S_1$，所以 $S_2$ 区域完全被 $S_1$ 区域包含。
- **放宽前置条件**同样会缩小区域：实现必须额外在原本被排除的新输入上也表现正确，原先只在旧输入上正确而新输入上出错的实现会被暴露并踢出区域。

![更强的规格 findOneOrMore,FirstIndex 定义了更小的子区域并将 findLast 排除在外](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-space3.svg)

总之：**规格越强，区域越小；规格越弱，区域越大。** 若两条规格 $S_1$ 与 $S_3$ 不可比较，它们的区域可能部分重叠（各自存在独有实现，也存在同时满足两者的公共实现），也可能完全不相交。

::: example 阅读练习：实现空间图谱推理

1. **Strength is truth（关于规格强弱与前后置条件的关系）**：
   对于一对规格 $A$ 和 $B$，下列哪些陈述可能成立？
   1. $A$ 比 $B$ 强，且 $A$ 有更弱的前置条件 ✅
   2. $A$ 比 $B$ 强，且 $A$ 有相同的前置条件 ✅
   3. $A$ 比 $B$ 强，且 $A$ 有更强的前置条件 ❌
   4. $A$ 比 $B$ 强，且 $A$ 与 $B$ 的前置条件不可比较 ❌
   5. $A$ 比 $B$ 强，且 $A$ 有更弱的后置条件 ❌
   6. $A$ 比 $B$ 强，且 $A$ 有相同的后置条件 ✅
   7. $A$ 比 $B$ 强，且 $A$ 有更强的后置条件 ✅
   8. $A$ 比 $B$ 强，且 $A$ 与 $B$ 的后置条件不可比较 ❌
   9. $A$ 与 $B$ 不可比较 ✅
   - **答案**：**1、2、6、7、9**。
   - **解析**：若 $A$ 强于 $B$，则必须同时满足“$A$ 的前置条件弱于或等于 $B$”且“在 $B$ 的合法输入上 $A$ 的后置条件强于或等于 $B$”（其中至少一项严格成立），因此 3、4、5、8 均违反强弱判定准则；当两者相互不构成包含关系时，即属于 9（不可比较）。

2. **Finding `findExactlyOne`（定位 `findExactlyOne` 区域）**：
   已知 `findOneOrMore,FirstIndex` 强于 `findOneOrMore,AnyIndex`，而后者又强于 `findExactlyOne`。`findExactlyOne` 在图上的位置是哪一种？
   - **答案**：**`findExactlyOne` 包含 `findOneOrMore,AnyIndex`**（对应第 3 张图）。
   - **解析**：因为“更弱的规格定义更大的区域”，`findExactlyOne` 最弱，因此其区域最大，包住 `findOneOrMore,AnyIndex`（而 `findOneOrMore,AnyIndex` 又包住 `findOneOrMore,FirstIndex`）。

   | 候选示意图 | 说明 |
   | --- | --- |
   | ![findOneOrMore,FirstIndex 包含 findExactlyOne（错误）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find1-small.svg) | 错误：将最弱规格画成最小子集 |
   | ![findOneOrMore,AnyIndex 包含 findExactlyOne 且与 FirstIndex 不相交（错误）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find1-between.svg) | 错误：与强弱传递性矛盾 |
   | ![findExactlyOne 包含 findOneOrMore,AnyIndex（正确）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find1-large.svg) | **正确**：最弱规格对应最大区域 |
   | ![findExactlyOne 与 findOneOrMore,AnyIndex 不相交（错误）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find1-outside.svg) | 错误：两者并非不可比较 |

3. **Finding `findCanBeMissing`（逐一比较 `findCanBeMissing` 与其他三条规格）**：
   - 与 `findExactlyOne` 比较：**不可比较（incomparable）**。`findCanBeMissing` 前置条件更弱（允许不出现），但在 `val` 出现时两者后置条件一致？Wait——仔细看：`findExactlyOne` 要求 `val` 只出现一次，在该前置条件下，两者后置条件都是“返回满足 `a[i] = val` 的下标 `i`”，完全相同！等等：如果前置条件更弱，且在旧前置条件下的后置条件相等，那么 `findCanBeMissing` 实际上**强于** `findExactlyOne`！
     - **严谨推导**：设输入满足 `findExactlyOne` 的前置条件（`val` 恰好出现一次）。此时 `val` 一定存在，因此 `findCanBeMissing` 的后置条件“返回 `a[i] = val` 的 `i`，或不存在时返回 `-1`”等价于“返回 `a[i] = val` 的 `i`”，与 `findExactlyOne` 的后置条件**完全相同**！而 `findCanBeMissing` 的前置条件（`nothing`）严格弱于 `findExactlyOne`。因此 **`findCanBeMissing` 强于 `findExactlyOne`**！
   - 与 `findOneOrMore,AnyIndex` 比较：**`findCanBeMissing` 强于 `findOneOrMore,AnyIndex`**。在满足 `val` 至少出现一次时，两者后置条件都允许返回任意匹配下标 `i`；而 `findCanBeMissing` 前置条件更弱（还必须正确处理 `val` 不存在时返回 `-1`）。
   - 与 `findOneOrMore,FirstIndex` 比较：**不可比较（incomparable）**。`findCanBeMissing` 前置条件更弱，但在 `val` 出现多次时其后置条件更弱（不要求返回最小下标）。

4. **Found（定位 `findCanBeMissing` 区域）**：
   由上题结论可知，满足 `findCanBeMissing` 的实现必定满足 `findOneOrMore,AnyIndex`（故区域落在 `findOneOrMore,AnyIndex` 内部），但它与 `findOneOrMore,FirstIndex` 不可比较（例如一个从右向左找且找不到返回 `-1` 的 `findLast` 满足 `findCanBeMissing` 但不满足 `FirstIndex`；一个从左向右找但找不到返回 `arr.length` 的 `findFirst` 满足 `FirstIndex` 但不满足 `findCanBeMissing`；同时满足两者的实现则从左向右找且找不到返回 `-1`）。因此两区域交叉重叠且互不包含。
   - **答案**：**`findOneOrMore,AnyIndex` 包含 `findCanBeMissing`，且 `findOneOrMore,FirstIndex` 与 `findCanBeMissing` 部分重叠（无包含关系）**（对应第 4 张图 `find4-overlap3.svg`）。

   | 候选示意图 | 说明 |
   | --- | --- |
   | ![findOneOrMore,FirstIndex 包含 findCanBeMissing（错误）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find4-small.svg) | 错误：忽略了 `findLast` 满足 `findCanBeMissing` 却不满足 `FirstIndex` |
   | ![FirstIndex 与 CanBeMissing 不相交，AnyIndex 与 CanBeMissing 重叠（错误）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find4-overlap2.svg) | 错误：`CanBeMissing` 强于 `AnyIndex`，应被其完全包含 |
   | ![CanBeMissing 同时与 AnyIndex 和 FirstIndex 重叠（错误）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find4-overlap23.svg) | 错误：未体现 `CanBeMissing` 被 `AnyIndex` 包含 |
   | ![AnyIndex 包含 CanBeMissing，FirstIndex 与 CanBeMissing 重叠（正确）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find4-overlap3.svg) | **正确**：满足强度蕴涵与交叉关系 |
   | ![CanBeMissing 与 AnyIndex 不相交（错误）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-find4-outside.svg) | 错误：`CanBeMissing` 是 `AnyIndex` 的加强 |
:::

## 可变性与别名风险

接下来讨论规格设计中另一个核心决策：参数和返回值究竟该使用**可变类型（mutable）**还是**不可变类型（immutable）**。

回顾 [Lec 1 静态检查](./lec1.md) 中的概念：不可变对象一旦创建就始终代表同一个值，而可变对象拥有可以改变自身值的方法。TypeScript 的 [`string`](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#the-primitives-string-number-and-boolean) 是不可变类型：要向字符串末尾拼接字符，只能创建新的字符串对象并让变量重新指向它：

```ts
let s = "a";
s = s.concat("b"); // s += "b" 与 s = s + "b" 含义相同
```

![不可变字符串变量 s 从指向 "a" 重新赋值为指向新字符串 "ab"](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-snap-string-s.svg)

相比之下，[`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) 是可变类型，它的修改方法会直接改变数组对象自身的内容：

```ts
let v: Array<string> = ["a"];
v.push("b");
```

![可变数组变量 v 指向的 Array<string> 对象原地新增了元素 "b"](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-snap-array-v.svg)

如果对象只有一个引用，`s` 和 `v` 最终都代表字符序列 `ab`，差别似乎不大。但一旦出现**多个引用指向同一对象**，差异就会瞬间显现：

```ts
let t = s;
t = t + "c";

let w = v;
w.push("c");
```

![快照图对比：修改不可变字符串别名 t 不影响 s，而修改可变数组别名 w 会同时改变 v](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-snap-mutability.svg)

快照图清晰显示：重新赋值 `t` 丝毫不影响 `s`，但通过 `w.push("c")` 修改数组会同时改变 `v` 所见的内容——这正是许多隐蔽 bug 的根源。

::: example 阅读练习：在快照图中追踪可变性与引用（Follow me）
观察下面的快照图（单线箭头表示可重新赋值的引用，双线箭头表示不可重新赋值的引用；单线圆角框表示可变对象，双线圆角框表示不可变对象）：

![包含 petStore、terrarium 与 george 引用的复杂快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-snapshot-diagram.svg)

1. **持有变量 `terrarium` 的客户端能修改红色的 `Turtle` 对象吗？**
   - **答案**：**不能，因为 `Turtle` 对象是不可变的**（`No, because the Turtle object is immutable`）。
   - **解析**：图中 `Turtle` 为双线框（不可变对象），任何代码都无法修改它自身的值；虽然数组下标 `0` 是单线可重赋值箭头（可以换成别的动物），但那不会修改 `Turtle` 对象本身。
2. **持有变量 `george` 的客户端能修改蓝色的 `Gecko` 对象吗？**
   - **答案**：**不能，因为 `Gecko` 对象是不可变的**（`No, because the Gecko object is immutable`）。
   - **解析**：`Gecko` 同样是双线框不可变对象。
3. **仅持有变量 `petStore` 的客户端能让仅持有 `terrarium` 的客户端再也无法访问到蓝色的 `Gecko` 吗？（多选）**
   - **答案**：**能，因为 `Array` 对象是可变的**（`Yes, because the Array object is mutable`），且**数组下标 `1` 到 `Gecko` 的引用是可重新赋值的**（`Yes, because the reference from array index 1 to the Gecko is reassignable`）。
   - **解析**：`petStore` 通过 `nonFurry` 可以到达与 `terrarium` 相同的 `Terrarium` 对象，进而到达同一份 `animals` 数组。虽然 `animals` 箭头本身不可重赋值，但 `Array<Animal>` 对象是可变的，且其下标 `1` 到 `Gecko` 的箭头是单线可重赋值的，因此 `petStore` 只需覆盖或弹出数组下标 `1`，就能切断 `terrarium` 通往 `Gecko` 的路径。相反，仅仅重赋值 `petStore` 变量或修改 `PetStore.nonFurry` 只会改变 `petStore` 这一侧的指向，不影响 `terrarium`。
:::

### 可变性的风险

可变类型乍看之下比不可变类型更强大。在“数据类型超市”里，如果摆着不可变的 [`ReadonlyArray`](https://typhonjs-typedoc.github.io/ts-lib-docs/2023/esm/interfaces/ReadonlyArray.html) 和功能齐全、支持 `push()` / `pop()` 的可变 [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)，直觉往往会选功能更多的 `Array`。但工程事实是：**不可变类型更安全（safe from bugs）、更易理解（easy to understand），也更便于修改（ready for change）**。下面两个危险案例直观说明原因。

#### 危险案例一：传递可变对象

先看一个对数组元素求和的简单函数：

```ts
/**
 * @returns the sum of the numbers in the array
 */
function sum(arr: Array<number>): number {
    let sum = 0;
    for (const x of arr) {
        sum += x;
    }
    return sum;
}
```

接着再写一个求“绝对值和”的函数。为了遵循 [DRY（Don't Repeat Yourself）](http://en.wikipedia.org/wiki/Don't_repeat_yourself) 原则并省去创建百万元素新数组的内存开销，实现者选择原地修改传入数组并复用 `sum()`：

```ts
/**
 * @returns the sum of the absolute values of the numbers in the array
 */
function sumAbsolute(arr: Array<number>): number {
    // let's reuse sum(), because DRY, so first we take absolute values
    for (let i = 0; i < arr.length; ++i) {
        arr[i] = Math.abs(arr[i]);
    }
    return sum(arr);
}
```

当外部代码同时调用这两个函数时，灾难悄然发生：

```ts
let myData: Array<number> = [-5, -3, -2];
console.log(sumAbsolute(myData));
console.log(sum(myData));
```

::: example 阅读练习：Risky #1
上述代码最终会打印哪两个数字？
- **答案**：**`10` 和 `10`**。
- **解析**：调用 `sumAbsolute(myData)` 时，`arr` 与 `myData` 指向同一个数组，`myData` 被原地改写为 `[5, 3, 2]`，因此第一行打印 `10`；随后调用 `sum(myData)` 时数组内容早已不是原来的负数，结果再次打印 `10`，而不是预期的 `-10`。
:::

从软件质量三要素审视这个案例：
- **避免错误（Safe from bugs）**：尽管看似 `sumAbsolute` 越界修改了规格未授权修改的参数，但根本隐患在于传递可变数组——只要传递可变对象，就潜伏着被善意“复用/优化”顺手改坏的 bug；
- **易于理解（Easy to understand）**：读者在调用点看到 `sumAbsolute(myData)` 与 `sum(myData)` 时，根本看不出 `myData` 在中间被偷偷修改了。

#### 危险案例二：返回可变对象

不仅传参有风险，**返回可变对象**同样危险。假设我们编写函数返回今年春天的第一天，使用可变的 JavaScript [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) 类型：

```ts
/**
 * @returns the first day of spring this year
 */
function startOfSpring(): Date {
    return askGroundhog();
}
```

调用方使用它来安排派对：

```ts
function partyPlanning(): void {
    let partyDate: Date = startOfSpring();
    // ...
}
```

起初一切正常。后来，两个程序员各自独立做出了看似合理的修改：

1. `startOfSpring()` 的作者发现总问土拨鼠太烦了，于是增加缓存，只询问一次：
   ```ts
   let groundhogAnswer: Date | undefined = undefined;

   /**
    * @returns the first day of spring this year
    */
   function startOfSpring(): Date {
       if (groundhogAnswer === undefined) {
           groundhogAnswer = askGroundhog();
       }
       return groundhogAnswer;
   }
   ```
2. `partyPlanning()` 的作者觉得春天第一天太冷，决定把派对改在一个月后举行：
   ```ts
   function partyPlanning(): void {
       // let's have a party one month after spring starts!
       let partyDate: Date = startOfSpring();
       partyDate.setMonth(partyDate.getMonth() + 1);
       // ...
   }
   ```

当这两处独立改动碰撞在一起时，不仅 `partyDate` 变成了四月，缓存在 `groundhogAnswer` 中的“春天第一天”也被悄悄改成了四月！更糟糕的是，最先踩到这个 bug 的往往既不是 `startOfSpring()`，也不是 `partyPlanning()`，而是程序中第三个完全无辜的调用者。

::: example 阅读练习：Risky #2（识别演示 bug 的快照图）
假设用 `Date` 对象的 `month` 字段指向 `...march...` 或 `...april...` 来抽象表示月份。下面哪张快照图准确刻画了上述两处独立修改交互后产生的 bug？

| 候选快照图 | 含义与判定 |
| --- | --- |
| ![risky2-1：groundhogAnswer 指向 null](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-risky2-1.svg) | 错误：`groundhogAnswer` 在返回前已被赋值为该 `Date` 对象，不应指向 `null` |
| ![risky2-2：两个独立的 Date 对象都被改成 april](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-risky2-2.svg) | 错误：缓存直接返回了同一个 `Date` 引用，图中不应有两个 `Date` 对象 |
| ![risky2-3：groundhogAnswer 指向三月而 partyDate 指向独立的四月 Date](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-risky2-3.svg) | 错误：这是采用“防御性拷贝”修复之后的正确隔离状态，并非发生 bug 的状态 |
| ![risky2-4：groundhogAnswer 与 partyDate 共同指向同一 Date 且 month 从三月被改写为四月](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-risky2-4.svg) | **正确**：两个变量成为同一可变 `Date` 对象的别名，`setMonth` 的修改同时污染了缓存 |
| ![risky2-5：groundhogAnswer 与 partyDate 共同指向同一三月 Date](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-risky2-5.svg) | 错误：尚未体现 `setMonth` 将月份从三月改成四月 |

- **答案**：第 4 张图（`risky2-4`）。
:::

如果不修改函数签名，最简单的补救方案是在 `startOfSpring()` 返回前做一次**防御性拷贝（defensive copying）**：

```ts
return new Date(groundhogAnswer);
```

这样 `partyPlanning()` 无论如何修改自己的副本，都不会污染缓存。但这也揭示了可变类型的另一个反直觉缺点——**可变对象反而可能拖累性能**：防御性拷贝迫使每次调用都额外分配内存并复制对象，哪怕 99% 的调用方根本不会修改返回值；而如果使用**不可变类型**，不同模块完全可以安全共享内存中的同一份实例，既不需要拷贝，也更省空间。

### 别名才是可变类型危险的根源

其实，只要可变对象完全局限在函数内部且**只有一个引用**，使用它是安全的。真正引发上述问题的，是多个引用指向同一个可变对象——即**别名（aliasing）**：

- 在危险案例一中，`arr` 和 `myData` 是同一数组的别名；
- 在危险案例二中，`groundhogAnswer` 和 `partyDate` 成了分散在不同模块、由不同程序员维护的别名。

::: example 阅读练习：Aliasing 1
下列代码会输出什么？

```ts
let a: Array<string> = [];
let b: Array<string> = a;
a.push("cat");
b.push("dog");
console.log(a);
console.log(b);
```

- **答案**：**`["cat", "dog"]`** 和 **`["cat", "dog"]`**。
- **解析**：`let b = a` 使 `a` 和 `b` 指向同一个 `Array<string>` 对象（形成别名）。因此 `a.push("cat")` 和 `b.push("dog")` 修改的都是同一个底层数组，两次打印结果相同。
:::

### 可变对象的别名会让契约变得极度复杂

前面我们提到，规格默认不允许修改参数。但案例二说明，**返回值同样会在调用者和实现者之间共享可变对象**，而且修改甚至不必发生在函数调用期间！如果要诉诸“软件工程法庭”，到底是谁违约——是客户端不该修改拿到的 `Date`，还是实现者不该保留返回的 `Date` 引用？

如果试图用注释来打补丁：

```ts
/**
 * @returns the first day of spring this year. Caller may never modify the returned Date.
 */
function startOfSpring(): Date
```

这会制造一条糟糕的**终身契约（lifetime contract）**：它不是只在函数调用前后生效，而是强迫客户端在余下整个程序生命周期里都不许修改这个对象。即便改成：

```ts
/**
 * @returns a fresh Date object representing the first day of spring this year.
 */
function startOfSpring(): Date
```

也依然无法阻止实现者自己保留这个新 `Date` 对象的别名并在未来修改或复用它。相比之下，直接把返回类型换成不可变类型（例如 JavaScript/TypeScript 提案中的 [`Temporal.PlainDate`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Temporal/PlainDate)）才能从类型层面一劳永逸地解决问题：

```ts
/**
 * @returns the first day of spring this year.
 */
function startOfSpring(): Temporal.PlainDate
```

调用方和实现方再也不必靠人工阅读注释来防踩踏，实现者也得以自由引入缓存优化。

### TypeScript 中的只读集合

TypeScript 为 `Array`、`Set` 和 `Map` 提供了对应的只读接口 [`ReadonlyArray`](https://typhonjs-typedoc.github.io/ts-lib-docs/2023/esm/interfaces/ReadonlyArray.html)、[`ReadonlySet`](https://typhonjs-typedoc.github.io/ts-lib-docs/2023/esm/interfaces/ReadonlySet.html) 和 [`ReadonlyMap`](https://typhonjs-typedoc.github.io/ts-lib-docs/2023/esm/interfaces/ReadonlyMap.html)，它们移除了所有修改方法。将变量声明为只读接口后，调用修改方法会直接触发静态编译错误：

```ts
const arr: ReadonlyArray<number> = [1, 2, 3];
arr.push(4); // 静态错误：ReadonlyArray 上不存在 push() 操作

const set: ReadonlySet<number> = new Set([1, 2, 3]);
set.add(4);  // 静态错误：ReadonlySet 上不存在 add() 操作

const map: ReadonlyMap<string, number> = new Map(Object.entries({ "apple": 5, "banana": 7 }));
map.set("pear", 9); // 静态错误：ReadonlyMap 上不存在 set() 操作
```

![快照图：静态类型为 ReadonlyArray 的变量 arr 在运行时指向一个可变 Array 对象](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec5-snap-readonly-array.svg)

这体现了**变量的静态类型（static type）**与**运行时对象的动态类型（dynamic type）**之间的区别：变量 `arr` 的静态类型是 `ReadonlyArray`，但它运行时实际指向的是一个 `Array` 对象。由于 `ReadonlyArray` 的方法集是 `Array` 方法集的子集，静态允许的每个操作在运行时都确实存在。

::: pitfall 只读接口并不等于真正不可变
`ReadonlyArray`、`ReadonlySet` 和 `ReadonlyMap` 只是接口，没有构造函数，因此你总是先创建一个可变集合，再把它赋给只读变量。如果程序别处仍然保留着对底层可变集合的别名，只读视图的内容依然会被暗中改写！

只有 TypeScript 的真正不可变类型——`number`、`boolean`、`string`、[`bigint`](https://developer.mozilla.org/en-US/docs/Glossary/bigint)——才不存在别名修改的风险，因为根本没有任何操作能够改变它们的值。
:::

::: example 阅读练习：Readonly and aliasing
给定以下声明：

```ts
let yourArray: Array<number> = [1, 2, 3];
const myArray: ReadonlyArray<number> = yourArray;
```

下列哪些表达式最终会改变 `myArray` 的内容？
1. `myArray = []`
2. `myArray[0] = 100`
3. `myArray.push(4)`
4. `yourArray = []`
5. `yourArray[0] = 100`
6. `yourArray.push(4)`

- **答案**：**`yourArray[0] = 100`** 和 **`yourArray.push(4)`**。
- **解析**：
  - `myArray = []`、`myArray[0] = 100`、`myArray.push(4)` 全部无法通过静态编译（`const` 禁止重赋值，`ReadonlyArray` 禁止下标写入与 `push`）；
  - `yourArray = []` 只是让变量 `yourArray` 指向一个新数组，原本的 `[1, 2, 3]` 对象未变，`myArray` 仍指向原数组；
  - `yourArray[0] = 100` 与 `yourArray.push(4)` 直接修改了与 `myArray` 共享的底层数组对象，导致 `myArray` 观察到的内容发生变化。
:::

## 如何设计优秀的规格说明

设计一个函数，核心工作就是编写它的规格说明。形式上应当简练、清晰、结构工整；内容上虽无放之四海而皆准的铁律，但以下四条准则极具指导价值。

### 1. 规格应当是连贯的（Coherent）

连贯的规格对客户端而言是一个完成单一任务的完整单元。冗长的参数列表、控制行为模式的布尔标志、过多的分支特例，都是缺乏连贯性的危险信号。例如：

```text
function sumFind(a: Array<number>, b: Array<number>, val: number): number
  effects: returns the sum of all indices in arrays a and b at which val appears
```

它把“在两个数组中查找”和“对下标求和”两个毫不相干的职责硬凑在了一起，拆成“查找下标”和“求和”两个独立函数会清晰得多。检验连贯性的一个好办法是看函数名：如果名字必须写成 `doesXandYandZandsometimesW` 才能说清功能，那它几乎肯定不够连贯。

再看代码审查一讲中的反面教材 `countLongWords`：

```ts
let LONG_WORD_LENGTH: number = 5;
let longestWord: string;

/**
 * Update longestWord to be the longest element of words, and print
 * the number of elements with length > LONG_WORD_LENGTH to the console.
 * @param text     text to search for long words
 */
function countLongWords(text: string): void
```

除了使用全局变量、打印而非返回值、提及未声明变量 `words` 之外，它的规格也是分裂的——同时在做“统计长单词数量”和“找最长单词”两件事。拆分职责才能既易于理解，又方便在别的场景中复用。

同样地，看下面这个合并函数：它把原本彼此独立的两套逻辑强行塞进了同一个泛型数组中，只能靠运行期或复杂的文字前置条件去约束输入元素不得混杂：

```text
function combine(a: Array<number|string>): number|string
  requires: a contains only numbers or only strings, but not a mix of numbers and strings
  effects:  returns the sum of the numbers in a or the concatenation of the strings in a
```

用 `Array<number> | Array<string>` 可以把前置条件变成静态类型检查，但更好的设计是干脆拆成“数字求和”和“字符串拼接”两个单职责函数。拆分之后，每个函数拥有更简单的参数签名、更直观的空数组边界语义（求和返回 `0`，拼接返回 `""`），调用方也不必再阅读复杂的条件分支说明。

### 2. 规格必须审慎对待可变性（Mutation）

函数签名本身就是规格的一部分。只要可行，尽量选用 `string`、`number` 等内建不可变类型，防止客户端与实现者踩入别名陷阱；若无明确声明，默认禁止修改传入参数；如需允许修改，务必把边界写清楚；同时优先考虑 `readonly` 只读集合接口。

### 3. 规格应当足够“强”（Strong enough）

规格必须向客户端提供足够实用的保证，尤其要注意异常和边界情况不能把常规承诺掏空。客户端在调用某个模块时，不仅关心正常路径下的返回值，更关心一旦中途出错，程序状态是否还保持清晰可控。观察下面这条看似合理、实则暗藏隐患的 `addAll` 规格：

```text
function addAll(arr1: Array<T>, arr2: Array<T>): void
  effects: appends the elements from arr2 to arr1 in order, unless it encounters a null
           element in arr2, at which point it throws a TypeError
```

这条规格不仅偏向操作式写法，更严重的是它**不够强**：如果在抛出 `TypeError` 之前已经把部分元素追加进了 `arr1`，客户端捕获异常后根本不知道到底追加了多少个，整个对象陷入了半修改的污染状态。将其加强为“要么全部追加成功，要么在抛出异常时保持 `arr1` 原封不动”的原子性契约会实用得多：

```text
function addAll(arr1: Array<T>, arr2: Array<T>): void
  effects: appends the elements from arr2 to arr1 in order. If arr2 contains null
           elements, it throws a TypeError and no elements are appended to arr1.
```

在实际工程中，这种“失败时保持原状态不变”的强契约（常被称为强异常安全保证）能让调用方放心地用 `try...catch` 恢复执行，而不必担心数据结构遭到局部破坏。

### 4. 规格也应当足够“弱”（Weak enough）

反过来，规格也不能做出实现根本无法兑现的承诺：

```text
function open(filename: string): File
  effects: opens a file named filename
```

这条规格不仅遗漏了读写模式、文件不存在时是报错还是新建等关键信息，还**太强了**——没有任何程序能绝对保证“一定打开文件”，因为进程可能没有权限或文件系统可能故障。合理的规格应当更弱一些：说明函数尝试打开文件，若失败则抛出异常，若成功则返回满足特定性质的 `File` 对象。

## 前置条件还是后置条件

另一个常见设计抉择是：面对非法调用，究竟该写成**前置条件**（要求调用方保证），还是在**后置条件**中主动检测并抛出异常？

非平凡的前置条件会给客户端带来负担：调用方必须自己保证绝不传入非法状态，否则程序将进入未定义行为，无法可靠恢复。因此现代库（如 JavaScript 标准库）普遍倾向于在参数不合法时由后置条件规定抛出异常，以便尽早定位调用方 bug。

一般工程原则是**快速失败（fail fast）**——尽量在靠近错误源头的地方立即报错，而不是让坏数据在系统里默默传播。即便 `atan(y, x)` 在数学上把 `(0, 0)` 列为前置条件，实际检查并抛出带清晰消息的异常，也远比返回垃圾数值更有帮助。

不过，**前置条件最典型的存在理由，恰恰是“在函数内部检查该条件代价过高”**。例如用二分查找实现 `find` 时，必须把“数组已排序”设为前置条件；如果强迫 `find` 在函数体开头检查整个数组是否有序，复杂度就会从 $O(\log n)$ 退化回 $O(n)$，彻底丧失二分查找的意义。

因此，选择前置条件还是抛异常是一个工程权衡，核心看两点：**检查代价**与**函数作用域**。模块内部的私有辅助函数通常调用点有限且可控，适合通过人工审查调用点来履行前置条件；而导出的公共 API 或发布给外界的库函数面对不可控的调用方，通常更适合检查参数并抛出异常。

::: example 阅读练习：判断好规格与审查奇异规格

1. **Show me a sign（好规格的标志）**：
   以下哪些是优秀规格的标志？
   1. 规格是声明式的 ✅
   2. 规格是操作式的 ❌
   3. 规格尽可能强 ❌
   4. 规格尽可能弱 ❌
   5. 允许实现忽略非法参数 ✅
   6. 允许实现根据不同参数选用不同算法 ✅
   7. 规格利用了读者对实现的了解 ❌
   - **答案**：**1、5、6**。
   - **解析**：优秀规格应是声明式的（1），强度要“恰当”而非盲目追求极强或极弱（3、4 错），不应泄露或依赖实现细节（7 错）；若出现前置条件不允许的非法参数，实现无需承担保证责任（5 对）；良好的抽象允许实现针对不同规模或特征的参数选用最优算法（6 对）。

2. **That's an odd way of looking at it（审查奇异规格）**：
   ```text
   function secondToLastIndexOf(arr: Array<number>, val: number): number
     requires: val appears in arr an odd number of times
     effects:  returns the 2nd-largest i such that arr[i] = val
   ```
   对这条规格的合理批评是哪项？
   - 选项：`The spec is not well-defined, we cannot implement it`；`The spec is not coherent`；`The spec is not deterministic`；`The spec is not operational`。
   - **答案**：**`The spec is not well-defined, we cannot implement it`**（或准确地说在 `val` 只出现 1 次时无法满足）。
   - **解析**：前置条件允许 `val` 出现任意奇数次，包含 `1` 次！但当 `val` 仅出现 `1` 次时，“第 2 大的下标”根本不存在，因此任何实现都无法满足这个后置条件。至于连贯性、确定性（`>= 3` 次时第 2 大下标唯一）和声明性本身并不是这里的致命缺陷。

3. **Behavioral oddities（判断测试用例与规格修改方向）**：
   继续使用上面那条存在缺陷的 `secondToLastIndexOf` 规格（注：在 `val` 出现 `1` 次时规格自相矛盾）。考察下面 4 个“预期行为”测试案例，判断它们当前是否合法，或者需要怎样修改规格才能合法：
   - **`[1, 3, 4], 3` 返回 `1`**：
     - 选项：`valid test case`；`could be valid with a weaker precondition, same postcondition`；`could be valid with a weaker precondition, stronger postcondition`；`could be valid with same precondition, weaker postcondition`。
     - **答案**：**`could be valid with same precondition, weaker postcondition`**。
     - **解析**：输入中 `3` 出现 `1` 次（奇数次），已满足现有前置条件；但当前后置条件要求第 2 大下标（不存在），因此只有放宽后置条件（例如“若仅出现 1 次则返回该唯一位置”），才能使返回 `1` 合法。
   - **`[1, 3, 3, 4], 3` 返回 `1`**：
     - **答案**：**`could be valid with a weaker precondition, same postcondition`**。
     - **解析**：输入中 `3` 出现 `2` 次（偶数次），不满足当前“奇数次”前置条件；若把前置条件放宽为“至少出现 2 次”或“至少出现 3 次/偶数次”，而维持“返回第 2 大下标”的后置条件不变，下标 `1` 正是第 2 大位置，测试即告合法。
   - **`[1, 3, 3, 3, 4], 3` 返回 `2`**：
     - **答案**：**`valid test case`**。
     - **解析**：`3` 在下标 `1, 2, 3` 出现共 `3` 次（满足奇数次前置条件），第 2 大下标正是 `2`，完全符合原规格。
   - **`[3, 3, 3, 3], 3` 抛出异常**：
     - **答案**：**`valid test case`**。
     - **解析**：`3` 出现 `4` 次（偶数次），**违反了前置条件**！当客户端违反前置条件时，后置条件对实现毫无约束，抛出异常是完全合法的行为。
:::

## 规格的使用上下文

规格的设计决策高度依赖于它所处的工程上下文，即：有多少客户端（1 个还是很多）、有多少实现（1 个还是很多）、由多少开发者协作使用：

- **私有辅助函数（Helper function）**：位于模块内部甚至嵌套在另一个函数内，通常只有 1 个调用点、1 个实现，且客户端和实现由同一位程序员编写。
- **导出函数（Exported function）**：在同一个程序内被多处调用（多客户端、单实现），通常由同一团队或公司的开发者使用。
- **库函数（Library function）**：被许多不同程序调用（大量客户端、单实现），可能通过 npm 或 PyPI 发布给全世界，但实现本身一般仍由单一团队维护。
- **标准（Standard）**：既有跨全球的大量客户端，也有多个独立实现（如由 ECMAScript 规范定义、MDN 文档化，并由 Node、Chrome、Safari、Firefox、Edge 等各自实现的 JavaScript 标准 API）。

::: example 阅读练习：Designing for context
下列关于不同上下文的陈述哪些是正确的？（多选）
1. 辅助函数可以使用前置条件，但库函数应尽量避免前置条件而改用带异常的后置条件 ✅
2. 库函数在加强规格时应当谨慎，因为它有多个可能受影响的客户端 ❌
3. 标准在加强规格时应当谨慎，因为它有多个可能受影响的实现 ✅

- **答案**：**第 1 项和第 3 项**。
- **解析**：
  - 库函数有大量外部客户端，难以约束调用方遵守非平凡前置条件，因此改用异常更好（1 对）；
  - 加强规格（放宽前置条件或收紧后置条件）对已有**客户端**是安全且向后兼容的，受威胁的是**实现者**（2 错）；
  - 标准有多个彼此独立的实现，一旦加强规格，就可能让某些原本合规的实现（例如 Chrome 或 Safari 的旧实现）变成违规实现（3 对）。
:::

## 规格设计与软件质量目标

规格是客户端与实现者之间的重要防火墙，它使独立开发成为可能：客户端无需查看源码即可调用模块，实现者也无需了解每个调用方的细节即可编写实现。声明式规格在实践中最为有用；前置条件虽然会加重客户端负担，但谨慎使用能让实现者做出关键假设（例如假设有序以支持二分查找）。

回到软件工程的三大核心目标：

- **避免错误（Safe from bugs）**：没有规格，哪怕改动程序最微小的角落都可能引发多米诺骨牌式的崩溃。结构清晰、连贯的规格能减少契约误解，借助静态检查、测试与代码审查最大限度保障正确性。
- **易于理解（Easy to understand）**：编写良好的声明式规格让客户端无需阅读实现源码（例如阅读 Python `dict.update` 的声明式文档远比啃 CPython C 源码高效得多）。
- **便于修改（Ready for change）**：足够弱的规格赋予实现者重构和优化的自由，足够强的规格赋予客户端可靠的依赖；只要只朝“加强规格”（弱化前置、强化后置）的方向演进，甚至无需修改任何现有调用点即可平滑升级契约。

::: insight
好的规格通常比当前实现更抽象、比客户端的隐含假设更明确。客户端越多、实现越多、维护周期越长，声明式行为边界与不可变类型契约就越重要；私有辅助函数则可以采用更窄、更贴近上下文的契约，以降低不必要的文档与防御成本。
:::
