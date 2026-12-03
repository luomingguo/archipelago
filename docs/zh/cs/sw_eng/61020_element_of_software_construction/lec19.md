---
title: 领域特定语言与访问者模式
type: lecture
lecture: 19
tags: [领域特定语言, 递归数据类型, 组合模式, 解释器模式, 访问者模式]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/19-little-languages/'
---

# Lec 19 领域特定语言与访问者模式（Little Languages）

## TL;DR

- 当需要解决一类相关问题时，与其只写解决单一问题的程序，不如设计一门领域特定语言（DSL）：外部 DSL 拥有独立语法与解析器（如简化 abc 记谱法），内部 DSL 则借助宿主语言的 ADT 与一等函数构造（如 `Music`）。
- 组合模式（Composite pattern）让原始元素（`Note`、`Rest`）与组合元素（`Concat`）实现同一接口，自然构成树形结构，并以零时长值 `Rest(0)` 优雅表达“空音乐”。
- 解释器模式（按列组织代码）利用动态分派在各变体类内实现操作，便于新增变体；访问者模式（按行组织代码）将操作封装为实现了 `FormulaVisitor<R>` 的一等对象，通过 `accept` 双重分派提供类型安全的 `switch` 语义，便于新增操作与客户端扩展。
- 解释器模式与访问者模式并不互斥，同一个递归 ADT（如抽象语法树）可以同时对外提供常规方法与 `accept` 访问者入口。

## 学习目标与核心定位

| 避免 Bug（Safe from bugs） | 易于理解（Easy to understand） | 易于变更（Ready for change） |
|---|---|---|
| 今天正确，在未知的未来也正确 | 与未来的程序员（包括未来的自己）清晰沟通 | 无需重写即可适应变化 |

本讲开始探索如何设计一门用于构造和操纵音乐的**小语言（little language）**。核心理念十分鲜明：**当你需要解决某个问题时，与其编写一个只解决这单个问题的程序，不如构建一门能够解决一类相关问题的语言。**

本讲的学习目标是引入**代码即数据（representing code as data）**的思想，并熟悉初始版本的**音乐语言（`Music`）**。在此过程中，我们还将引入**访问者模式（Visitor pattern）**——这是将函数视作**一等值**的又一典范，也是在递归数据类型上实现操作的另一种策略，在以递归 ADT 实现的小语言中极为常见。

## 代码即数据（Representing code as data）

回忆[递归数据类型](./lec11.md)一讲中的布尔公式数据类型 `Formula`：

```text
Formula = Variable(name:String)
          + Not(formula:Formula)
          + And(left:Formula, right:Formula)
          + Or(left:Formula, right:Formula)
```

我们曾用 `Formula` 的实例把命题逻辑公式（例如 $p \land q$）表示成内存中的数据结构：

```text
And(Variable("p"), Variable("q"))
```

用[文法与解析](./lec12.md)的术语来说，布尔公式是一门**语言**，而 `Formula` 就是它的**抽象语法树（abstract syntax tree, AST）**。

不过你可能会问：为什么费事定义 `Formula` 类型？TypeScript 本身就已经能表达布尔变量的“逻辑与”“逻辑或”和“逻辑非”了——给定布尔变量 `p` 和 `q`，直接写下面这行不就行了吗？

```ts
p && q
```

::: insight 为什么直接写 `p && q` 不够用？
代码表达式 `p && q` 在运行到它所在那一行时就会**立即求值**。相反，`Formula` 值 `And(...)` 是一个**一等值（first-class value）**：它可以被存进变量或集合、在函数间传递和返回、被结构化地分析与变换，也可以按需在现在、稍后甚至多次求值。
:::

`Formula` 类型就是**代码即数据**的一个实例。其实我们之前还见过另一个例子——[一等函数（first-class functions）](./lec10.md)：

```ts
const andFunction = (p: boolean, q: boolean) => p && q;
```

## 构建语言以解决问题（Building languages to solve problems）

每当我们定义一个[抽象数据类型（ADT）](./lec6.md)，本质上都是在扩展 TypeScript 内置类型的宇宙，加入一套贴合问题域的新类型和新操作。这个新类型就像一门新语言：带来一组新的**名词（值）**和**动词（操作）**供我们操纵。（当然，这些新名词和动词本身也是搭建在宿主语言已有抽象之上的。）

**语言**拥有远胜于单一**程序**的灵活性，因为语言可以解决一大类相关问题，而程序往往只解决其中某一个问题：

- 这就是直接写 `p && q` 与设计 `Formula` 类型来表达等价布尔公式之间的区别；
- 也是直接写一个整数加法函数与设计 `IntegerExpression` 类型来表达算术表达式——并能存储、重排、化简和求值这些表达式——之间的区别。

::: definition 领域特定语言（Domain-Specific Language, DSL）
专门用于解决某特定窄领域（而非像 TypeScript 或 Python 那样通用）问题的语言称为**领域特定语言（DSL）**。DSL 可进一步分为两类：
- **外部 DSL（External DSL）**：拥有独立设计的定制语法与语义，不依附于任何通用编程语言。课程中见过的例子包括正则表达式、ParserLib 文法，以及简化 abc 记谱法。
- **内部 DSL（Internal DSL）**：嵌入在通用宿主编程语言之中，直接复用宿主语言的语法和抽象机制。一等函数让内部 DSL 尤为强大，因为我们可以把计算模式封装成可复用的抽象。本讲开发的 `Music` 音乐语言就是一个内部 DSL。
:::

## 音乐语言（Music language）

本讲我们将设计并实现一门生成和播放音乐的语言：先看如何直接写**程序**驱动 [MIDI](http://en.wikipedia.org/wiki/MIDI) 合成器奏响音符，再抽象出递归 ADT 来构造**音乐语言**，最后选择一种字符记谱法并实现解析器来生成 `Music` 实例。

### 播放 MIDI 音乐（Playing MIDI music）

配套代码中的 `MidiSequencePlayer` 借助 Jazz MIDI API 播放音符序列，其内部实现较为繁琐，我们无需深究；但它实现了 `SequencePlayer` 接口，使客户端无需依赖具体 MIDI 底层细节即可调度播放。我们需要掌握以下核心接口与依赖类型：

- **`addNote : SequencePlayer × Instrument × Pitch × number × number → void`**（`SequencePlayer.ts`）：音乐播放器的主力方法，用于调度某个音高在乐曲中的指定时刻以指定时长发声。
- **`start : SequencePlayer → Promise<void>`**（`SequencePlayer.ts`）：真正开始播放已调度的音乐。在调用 `start()` 之前，我们只是在排程，不会立刻听到声音。
- **`Instrument`**：包含全部 128 种标准 General MIDI Level 1 乐器的枚举类型（如 `Instrument.PIANO`、`Instrument.GLOCKENSPIEL`）。
- **`Pitch`**：表示音高的不可变抽象数据类型（可想象为钢琴键盘上的琴键），提供静态工厂 `Pitch.make(letter)`（生成中央八度内的音符，其中 `Pitch.make('C')` 是中央 C，内部值 `0`，`A` 为 `9`）、`transpose(semitonesUp)`、`difference(that)`、`equalValue(that)` 与 `toString()` 等方法。

在 `examples/ScaleSequence.ts` 中，程序直接创建 `MidiSequencePlayer`，连续 15 次调用 `player.addNote(...)` 调度一个从中央 C 上行一个八度再下行的音阶，最后 `await player.start()` 播放。

::: example 阅读练习：理解 `Pitch` 与 `SequencePlayer` 的操作分类

1. **音高移调**：`Pitch.transpose(number)` 属于哪类 ADT 操作？
   - **答案**：**生产者（producer）**
   - **解析**：`Pitch` 是不可变类型，`transpose(semitonesUp)` 读取 `this.value` 并返回一个移调后的全新 `Pitch` 实例，不会修改原对象。

2. **推断频率**：`MidiSequencePlayer` 可以合理使用哪些 `Pitch` 观察者来确定任意一个 `Pitch` 代表什么频率？
   - **答案**：**`difference(Pitch)`、`toString()`、以及（在有限钢琴音域内可行的）`equalValue(Pitch)`**。
   - **解析**：查看 `MidiSequencePlayer.ts` 源码可知，它实际使用的是 `MIDI_NOTE_MIDDLE_C + pitch.difference(Pitch.MIDDLE_C)`，通过与已知基准音高 `Pitch.MIDDLE_C` 求半音差直接算出 MIDI 音符编号；此外 `toString()` 返回含音名、升降号和八度标记的 abc 字符串，同样可唯一确定音高；由于 MIDI 音高总数有限（0–127），`equalValue(Pitch)` 理论上也能逐一比对确定。而 `transpose(number)` 是生产者（不返回非 `Pitch` 观察结果），`Pitch` 也没有公开 `value()` 方法（`value` 是私有字段）。

3. **排程音符**：`SequencePlayer.addNote(..)` 属于哪类操作？
   - **答案**：**更改器（mutator）**
   - **解析**：`addNote` 返回 `void`，它修改 `SequencePlayer` 内部的待播放事件队列状态。

:::

### `Music` 数据类型（Music data type）

为了封装整首乐曲的表示，我们定义抽象数据类型 `Music`，先确立它的核心操作：

- **`notes : string × Instrument → Music`**（`MusicLanguage.ts`）：工厂函数，由简化 abc 记谱法字符串构造 `Music`。
- **`duration : Music → number`**（`Music.ts`）：返回整段音乐的总拍数（作为 `Music` 接口的只读属性 `duration: number` / getter）。
- **`play : Music × SequencePlayer × number → void`**（`Music.ts`）：从指定延迟拍数 `atBeat` 开始，在给定的序列播放器上播放这段音乐。

注意，`duration` 和 `play` 作为实例方法声明在 `Music` 接口中，而 `notes` 及后续操纵 `Music` 的辅助函数则统一放在独立模块 `MusicLanguage.ts` 中，与具体表示分离。

接下来为 `Music` 选择内部表示。观察 `ScaleSequence` 可知，最基本的元素就是一次发声（音高、乐器、持续时间）——即 **`Note`**；音乐的另一种基本要素是音符之间的静默——即 **`Rest`**；最后我们需要把基本片段粘合成更大乐曲，这里选择一棵二叉树结构：**`Concat(first: Music, second: Music)`**，表示先演奏 `first` 再演奏 `second`。于是得到递归数据类型定义：

```text
Music = Note(duration: number, pitch: Pitch, instrument: Instrument)
        + Rest(duration: number)
        + Concat(first: Music, second: Music)
```

#### 组合模式（Composite pattern）

::: definition 组合模式（Composite pattern）
在**组合模式**中，单个基础对象（**原始元素 primitives**，如 `Note`、`Rest`）与由对象组合而成的复合对象（**组合元素 composites**，如 `Concat`）实现同一个接口、属于同一抽象类型，从而让客户端可以用完全一致的方式对待它们。
:::

- 前文见过的递归数据类型（如 `Formula` 中的 `Variable` 与 `Not`/`And`/`Or`）都是组合模式的例子；
- HTML 的文档对象模型（DOM）也重度依赖组合模式：`<img>`、`<input>` 等没有子节点的原始元素与 `<div>`、`<span>` 等包含子元素的组合元素共同实现 `Element` 接口。

组合模式自然形成一棵树：原始元素位于叶节点，组合元素位于内部节点。

#### 空音乐的表示（Emptiness）

最后一个表示层设计问题：如何表示“空音乐”？我们绝不会使用 `null` 或 `undefined`。虽然可以新增一个 `Empty` 变体，但更简洁的做法是用**时长为 `0` 的休止符 `Rest(0)`** 来表示空音乐。

### 实现基本操作（Implementing basic operations）

我们分别实现 `Note`、`Rest` 与 `Concat` 三个变体类（包括构造函数、`checkRep`、观察者方法、`toString` 与 `equalValue`）。为了避免客户端直接调用具体类构造函数造成[表示依赖（constructor dependence）](./lec8.md)，我们在 `MusicLanguage.ts` 中提供隐藏具体类的工厂函数与生产者：

- `note(duration: number, pitch: Pitch, instrument: Instrument): Music`
- `rest(duration: number): Music`
- `concat(m1: Music, m2: Music): Music`

::: example 阅读练习：用 `Music` 构造简单旋律（Music rep）

以下哪些表达式能表示“中央 C 后接中央 C 上方的 A”？

- `new Concat(Pitch.make('C'), Pitch.make('A'))` —— **不能**（`Pitch` 不是 `Music`，不能直接传入 `Concat`）。
- `new Concat(new Note(1, Pitch.make('C'), PIANO), new Note(1, Pitch.make('A'), PIANO))` —— **能**（虽然直接调用了构造器，但确实构造出等价的 `Music` 表达式）。
- `concat(note(1, Pitch.make('C'), PIANO), note(1, Pitch.make('A'), PIANO))` —— **能**（推荐的工厂函数写法）。
- `concat(rest(0), concat(note(1, Pitch.make('C'), PIANO), note(1, Pitch.make('A'), PIANO)))` —— **能**（`rest(0)` 为零拍空音乐，前置拼接不改变演奏内容）。
- `concat(concat(rest(0), note(1, Pitch.make('C'), PIANO)), note(1, Pitch.make('A'), PIANO))` —— **能**（这正是 `notes("C A", PIANO)` 构建出的左结合树形结构）。

**答案**：除第 1 项外，**后 4 项均可**。

:::

### 音乐记谱法（Music notation）

我们使用简化版 [abc 记谱法（abc notation）](http://en.wikipedia.org/wiki/ABC_notation)——一种基于纯文本的外部 DSL——来书写乐曲：

- `C D E F G A B C' B A G F E D C`：表示 `ScaleSequence` 中演奏的 C 大调一个八度上下行音阶。`C` 是中央 C，`C'` 是高一个八度的 C，每个音符默认 1 拍（四分音符）。
- `C/2 D/2 _E/2 F/2 G/2 _A/2 _B/2 C'/2`：表示以两倍速度演奏的 C 小调上行音阶。前缀 `_` 表示降号（flat），`^` 表示升号（sharp），逗号 `,` 表示降八度，后缀 `/2` 表示时长为半拍（八分音符）。

`MusicLanguage.ts` 中 `notes` 规格定义的完整简化 abc 文法如下：

```text
notes      ::= symbol*
symbol     ::= . duration          // 休止符
             | pitch duration      // 音符
pitch      ::= accidental letter octave*
accidental ::= (empty)             // 还原音（natural）
             | _                   // 降半音（flat）
             | ^                   // 升半音（sharp）
letter     ::= [A-G]
octave     ::= '                   // 升一个八度
             | ,                   // 降一个八度
duration   ::= (empty)             // 1 拍
             | /n                  // 1/n 拍
             | n                   // n 拍
             | n/m                 // n/m 拍
```

::: example 阅读练习：简化 abc 时值语法（Simplified abc syntax）

下列哪些音符的持续时间恰好是 `E/4` 的两倍（即 $1/2$ 拍）？

选项：`E2/4`、`E1/2`、`E/2`、`B'/2`、`B''/2`、`C,/2`、`C,,/2`、` _D/2`、`^E/2`

- **答案**：**全部 9 项都是！**
- **解析**：音符的持续时间只取决于 `duration` 部分，与音名、升降号和八度标记（`'`、`,` 可以重复出现多次）完全无关；同时根据文法 `duration ::= /n | n | n/m`，`2/4`、`1/2` 和 `/2` 都是合法语法且数值均等于 $0.5$ 拍（恰好为 $1/4$ 拍的两倍）。

:::

### 实现解析器（Implementing the parser）

`MusicLanguage.ts` 通过三个逐层协作的函数将 abc 字符串解析为 `Music` 对象：

1. **`notes(notes: string, instr: Instrument): Music`**：按空白或小节线 `|` 切分输入为独立符号（如 `A,,/2`、`.1/2`），从空音乐 `rest(0)` 出发，依次解析每个符号并用 `concat` 拼接。（思考：如何用 `map`、`filter` 和 `reduce` 改写这个循环？）
2. **`parseSymbol(symbol: string, instr: Instrument): Music`**：利用正则拆出音高前缀与分数时长，若音高部分为 `"."` 返回 `Rest`，否则调用 `parsePitch` 并返回 `Note`。
3. **`parsePitch(symbol: string): Pitch`**：递归剥离末尾的 `'` / `,`（分别移调 `+12` / `-12` 半音）和开头的 `^` / `_`（分别移调 `+1` / `-1` 半音），到达单字符基本情况时调用 `Pitch.make(symbol.charAt(0))`。

::: example 阅读练习：`parsePitch` 的递归基（parsePitch）

下列哪些输入是 `parsePitch` 的合法输入，且会直接命中**基准情况（base case）**而不发生任何递归调用？

选项：`C`、`_C`、`C'`、`C/2`、`.`、单个空格、单个竖线 `|`

- **答案**：**仅 `C`**
- **解析**：
  - `C` 长度为 1 且不含 `'`、`,`、`^`、`_`，直接进入 `else` 分支调用 `Pitch.make('C')`。
  - `_C` 和 `C'` 虽合法，但会先进入 `startsWith("_")` / `endsWith("'")` 分支并递归调用 `parsePitch("C")`。
  - `C/2` 中的 `/2` 属于时值部分，已在 `parseSymbol` 阶段剥离，不是 `parsePitch` 的合法输入；`.`、` `、`|` 也都不是合法的 `pitch` 产生式。

:::

### 实现播放器（Implementing the player）

回顾 `Music` 的播放操作：

```ts
play(player: SequencePlayer, atBeat: number): void
```

为什么 `play` 需要额外参数 `atBeat`，而不是“立刻就地播放”？因为如果 `play` 只是立即发出声音，就无法把前后相连的音符安排在不同时间点播放——除非在 `play` 内部阻塞或启动大量定时器。既然 `SequencePlayer.addNote` 本身就是用来向未来某一拍排程音符的，让 `play` 接收当前起始拍 `atBeat`，就能在三个变体中无比简洁地递归实现：

- **`Note.play(player, atBeat)`**：调用 `player.addNote(this.instrument, this.pitch, atBeat, this.duration)`；
- **`Rest.play(player, atBeat)`**：直接 `return`（休止符不发声，只通过自身 `duration` 推进后续音乐的起始拍）；
- **`Concat.play(player, atBeat)`**：先执行 `this.first.play(player, atBeat)`，再在 `atBeat + this.first.duration` 处执行 `this.second.play(...)`。

最后，实用模块 `MusicPlayer.ts` 中的 `playOnMidiPlayer(music)` 创建 `MidiSequencePlayer`，留出 `0.125` 拍预热缓冲并调用 `music.play(player, warmup)`，再返回 `player.start()`。配套示例 `examples/ScaleMusic.ts` 与 `examples/RowYourBoatInitial.ts` 展示了用 `notes(...)` 一行代码即可谱写并演奏整首《划船歌（Row, row, row your boat）》。

::: example 阅读练习：快照图、`Music` 对象计数与乐曲总时长

#### 练习 1：单个音符（One note）

考察 `const oneNote: Music = notes("C", PIANO);` 执行后的内存快照图：

1. **快照图结构**（Snapdown 描述）：
   `notes()` 从 `rest(0)` 起步，解析 `"C"` 后调用 `concat(rest(0), #note)`，因此 `oneNote` 指向一个 `Concat` 对象：
   ```text
   oneNote -> (
     Concat
     first -> (Rest duration -> 0)
     second -> #note
   )

   #note -> (
     Note
     duration -> 1.0
     pitch -> (Pitch value -> 0)
     instrument -> (Instrument `PIANO`)
   )
   ```
2. **包含多少个 `Music` 对象？**
   - **答案**：**`3`**（1 个 `Concat` + 1 个 `Rest(0)` + 1 个 `Note`；注意 `Pitch` 和 `Instrument` 均不实现 `Music`）。

#### 练习 2：两个音符（Two notes）

对于 `const twoNotes: Music = notes("C D", PIANO);`，一共使用了多少个 `Music` 对象？

- **答案**：**`5`**
- **解析**：初始 `rest(0)`（1 个 `Music`），每读入一个音符会新建 1 个 `Note` 并用 1 个 `Concat` 拼接到现有结果上，因此 2 个音符共产生 $1 + 2 \times 2 = 5$ 个 `Music` 对象。

#### 练习 3：多个音符（Many notes）

《划船歌（`RowYourBoatInitial`）》共有 27 个音符，调用 `notes(...)` 会创建多少个 `Music` 对象？

- **答案**：**`55`**
- **解析**：按左折叠循环构造公式 $1\text{（初始 } \text{Rest}(0)\text{）} + 27\text{（}\text{Note}\text{）} + 27\text{（}\text{Concat}\text{）} = 55$。

#### 练习 4：乐曲时长（duration）

`rowYourBoat.duration` 的返回值是多少？

- **答案**：**`16`**
- **解析**：逐小节累加 `RowYourBoatInitial.ts` 中的拍数：
  - 第 1 小节 `"C C C3/4 D/4 E"`：$1 + 1 + \frac{3}{4} + \frac{1}{4} + 1 = 4$ 拍；
  - 第 2 小节 `"E3/4 D/4 E3/4 F/4 G2"`：$\frac{3}{4} + \frac{1}{4} + \frac{3}{4} + \frac{1}{4} + 2 = 4$ 拍；
  - 第 3 小节 12 个三连音 `"C'/3 ... C/3"`：$12 \times \frac{1}{3} = 4$ 拍；
  - 第 4 小节 `"G3/4 F/4 E3/4 D/4 C2"`：$\frac{3}{4} + \frac{1}{4} + \frac{3}{4} + \frac{1}{4} + 2 = 4$ 拍；
  - 总时长：$4 + 4 + 4 + 4 = 16$ 拍。

#### 练习 5：合法的 `Music` 表达式（Music）

```ts
const r: Music = rest(1);
const p: Pitch = Pitch.make('A').transpose(6);
const n: Music = note(1, p, Instrument.GLOCKENSPIEL);
const s: Array<Music> = [r, n];
```

下列哪些是合法的 `Music` 值？

- **答案**：**`r`、`concat(r, r)`、`n`**
- **解析**：`concat(r, r, r)` 参数过多（`concat` 只接受 2 个参数）；`p` 的类型是 `Pitch`；`s` 的类型是 `Array<Music>`，均非 `Music`。

:::

## 递归类型上的函数（Functions on recursive types）

从[递归数据类型](./lec11.md)开始，我们一直使用**解释器模式（Interpreter pattern）**为递归数据类型实现操作：

1. 在定义数据类型的接口中声明该操作为实例方法；
2. 在每个具体变体类中分别实现该方法——对应到组合模式，组合变体（如 `Concat`、`Not`）递归实现，原始变体（如 `Note`、`Variable`）实现基准情况。

再看 `Formula`：

```text
Formula = Variable(name: string)
          + Not(formula: Formula)
          + And(left: Formula, right: Formula)
          + Or(left: Formula, right: Formula)
```

假设我们要添加操作 `variables(): Set<string>` 来收集公式中出现的所有变量名。按解释器模式，我们在接口和各变体类中分别添加实现。

::: example 阅读练习：用解释器模式实现 `variables` 与动态分派

#### 练习 1：实现 `variables` 操作（Implementing the variables operation）

已知集合并集辅助函数 `setUnion(set1, set2)`，补全 `Not.variables()`：

```ts
interface Formula {
    variables(): Set<string>;
}
class Variable implements Formula {
    public readonly name: string;
    public variables(): Set<string> { return new Set([this.name]); }
}
class Not implements Formula {
    public readonly formula: Formula;
    public variables(): Set<string> {
        // 填空
    }
}
class And implements Formula {
    public readonly left: Formula;
    public readonly right: Formula;
    public variables(): Set<string> {
        return setUnion(this.left.variables(), this.right.variables());
    }
}
```

- **答案**：`return this.formula.variables();`
- **解析**：在解释器模式中，抽象接口 `Formula` 统一声明 `variables(): Set<string>`，而每个变体只关注自身直接包含的子公式。`Not` 仅包装了一个子公式 `this.formula`，逻辑非本身既不引入新变量也不消去已有变量，因此直接对 `this.formula` 递归调用 `variables()` 并返回结果即可（与拥有两个子公式、需要借助 `setUnion` 合并结果的 `And` 和 `Or` 相呼应）。

#### 练习 2：动态分派判断（Dynamic dispatch）

```ts
const f1: Formula = new And(new Variable("x"), new Not(new Variable("y")));
const f2: Not = new Not(new Variable("y"));
```

1. 变量 `f1` 的**静态类型**是什么？—— **答案**：**`Formula`**
2. `f1` 所引用值的**动态类型**是什么？—— **答案**：**`And`**
3. 以下各调用会如何执行？
   - `f1.variables()`：动态分派调用 **`And.variables()`**；
   - `f2.variables()`：动态分派调用 **`Not.variables()`**；
   - `f1.left.variables()`：**静态错误（无法通过编译）**！因为 `f1` 的静态类型是接口 `Formula`，`Formula` 上并未声明 `left` 属性；
   - `f2.formula.variables()`：动态分派调用 **`Variable.variables()`**！（`f2` 静态类型是 `Not`，拥有公开只读字段 `formula: Formula`，运行时其实际指向 `Variable("y")`。）

#### 练习 3：动态分派 vs. 静态检查（Dynamic dispatch vs. static checking）

- 当说 TypeScript 对方法调用 `object.method(...)` 使用**动态分派（dynamic dispatch）**时，意味着在程序运行时（动态地），方法调用会执行 `object` 的**值（value）**的**动态类型（dynamic type）**中所找到的 `method` 的**实现（implementation）**。
- 当说 TypeScript 对 `object.method(...)` 使用**静态检查（static checking）**时，意味着在程序运行之前（静态地），TypeScript 编译器会根据 `object` 的**变量（variable）**的**静态类型（static type）**中所找到的 `method` 的**规格（specification，即签名类型）**，检查该方法是否存在及实参表达式类型是否兼容。

:::

驱动解释器模式运转的核心机制正是**动态分派（dynamic dispatch）**：变量的**静态类型**在编译期已知（若为接口，则运行时对象的**动态类型**必定不同于该接口，因为接口没有构造函数，只有类能在运行时生成对象），但动态类型必须始终是静态类型的**子类型（subtype）**。这保证了静态类型上可调用的任何方法，在动态类型中都必然存在且拥有相同或更强的规格。

### 解释器模式的缺点（Downsides of Interpreter pattern）

尽管解释器模式直观自然，但它存在两个显著缺点：

1. **代码分散、难于整体理解**：对于一个包含众多变体的数据类型，某个复杂操作的实现代码会零散地分布在每一个变体类中。若要通读、重构或排错，开发者不得不在多个文件/类之间来回跳转，更容易引入 bug。
2. **难以添加新操作**：每当想给数据类型新增一个操作时，必须修改接口以及**所有**实现类。当具体变体很多、代码体量庞大（甚至由不同团队维护）时，这种侵入式修改的成本会非常高。

## 模式匹配（Pattern matching）

如果回到[递归数据类型](./lec11.md)中的函数式定义：

```text
variables(Variable(x)) = setAdd(x, emptySet())
variables(Not(f))      = variables(f)
variables(And(f1, f2)) = setUnion(variables(f1), variables(f2))
variables(Or(f1, f2))  = setUnion(variables(f1), variables(f2))
```

把这四行数学定义直接翻译成代码，我们理想中最希望写出这样的 `switch` 语句（可惜 TypeScript 目前尚不支持按类做模式匹配，不过 Python 3.10 引入的 `match-case` 语句已支持这种写法）：

```ts
function variables(f: Formula): Set<string> {
    // 注意：这不是合法的 TypeScript 语法
    switch(f) {
    case (variable: Variable):
        return new Set([variable.name]);
    case (not: Not):
        return variables(not.formula);
    case (and: And):
        return setUnion(variables(and.left), variables(and.right));
    case (or: Or):
        return setUnion(variables(or.left), variables(or.right));
    }
}
```

### TypeScript 中拙劣的模式匹配（Bad pattern matching in TypeScript）

如果强行用合法的 TypeScript 模拟上面的 `switch`，我们可能会用一连串 `instanceof` 分支：

```ts
function variables(f: Formula): Set<string> {
    // 在每个条件分支内，TypeScript 会收窄 f 的类型
    if (f instanceof Variable) {
        return new Set([f.name]);
    } else if (f instanceof Not) {
        return variables(f.formula);
    } else if (f instanceof And) {
        return setUnion(variables(f.left), variables(f.right));
    } else if (f instanceof Or) {
        return setUnion(variables(f.left), variables(f.right));
    } else {
        throw new Error("don't know what " + f + " is");
    }
}
```

这种写法无法在编译期静态保证我们已经覆盖了 `Formula` 的全部变体，因此**不够安全（not safe from bugs）**。

::: example 阅读练习：`instanceof` 分支链的编译与运行风险

1. **去掉 `else` 分支（Don’t throw that at me）**：如果删除最后那个抛出异常的 `else` 分支，会发生什么？
   - **答案**：**静态错误——代码无法编译（Static error: the code will not compile）**
   - **解析**：TypeScript 编译器认为存在一条 `f` 不属于上述四种类的执行路径，从而可能落出函数末尾返回 `undefined`，违反返回类型 `Set<string>`。
2. **保留 `else` 并新增变体（Throw in another one）**：保留 `else` 抛异常分支，此时若向 `Formula` 添加新具体变体（如 `Xor` 或布尔常量 `Literal`），这段代码会怎样？
   - **答案**：**可能出现动态错误——对某些 `Formula` 实例会在运行时报错（Possible dynamic error）**
   - **解析**：由于存在 `else { throw ... }`，编译器不会发出任何警告；代码在仅含旧变体的公式上仍正常工作，但只要公式中包含 `Xor` 或 `Literal`，就会在运行时触发异常。

:::

### TypeScript 中安全的模式匹配（Good pattern matching in TypeScript）

当子类型集合是**固定且封闭**的时候，TypeScript 确实可以安全地做模式匹配——典型例子正是[上一讲](./lec18.md)用**判别联合类型（discriminated unions）**定义 Worker 消息类型。

## 递归类型上的函数表示（A function on a recursive type）

既然 TypeScript 对开放接口没有内置的模式匹配 `switch`，我们换一个思路：与其把“递归类型上的函数”当作一段普通代码，不如再次运用**代码即数据**的思想，**把函数本身表示成数据对象**。

直接用单参数箭头函数 `(f: Formula) => { ... }` 依然解决不了问题，因为函数体里依然只知道 `f` 的静态类型是 `Formula`，无法区分具体变体。于是我们专门定义一个**按变体分情况表示函数**的接口 `FormulaFunction<R>`：

```ts
/**
 * 表示作用于不同种类的 Formula 上的函数。
 * @param <R> 函数的返回值类型
 */
interface FormulaFunction<R> {

    /** @returns 将本函数应用于 `variable` 的结果 */
    onVariable(variable: Variable): R;

    /** @returns 将本函数应用于 `not` 的结果 */
    onNot(not: Not): R;

    /** @returns 将本函数应用于 `and` 的结果 */
    onAnd(and: And): R;

    /** @returns 将本函数应用于 `or` 的结果 */
    onOr(or: Or): R;
}
```

注意这个接口的巧妙之处：`FormulaFunction<R>` 将原本分散在各个变体类里的方法“反转”并集中到了一起，每个变体对应接口中的唯一一个 `onVariant` 方法，且参数直接是该具体变体类（`Variable`、`Not`、`And`、`Or`），从而让方法体内部可以直接访问 `variable.name`、`and.left` 等变体专属字段。

现在，我们可以把 `variables` 操作定义为一个实现 `FormulaFunction<Set<string>>` 的类 `VariablesInFormula`。基本情况 `onVariable` 很容易写，但递归情况该如何把“当前函数自身”传给子公式呢？

```ts
class VariablesInFormula implements FormulaFunction<Set<string>> {

    public onVariable(variable: Variable): Set<string> {
        return new Set([variable.name]);
    }

    public onNot(not: Not): Set<string> {
        return ???; // 如何把 `this` 递归应用到 not.formula？
    }

    public onAnd(and: And): Set<string> {
        return setUnion(???); // 如何把 `this` 应用到 and.left 与 and.right？
    }

    public onOr(or: Or): Set<string> {
        return setUnion(???);
    }
}
```

一旦解决了“如何在子公式上递归调用 `this`”，`onNot`、`onAnd` 和 `onOr` 的代码就水到渠成了。同时，客户端也面临着同一个问题：手头有一个 `f: Formula` 和 `getVariables = new VariablesInFormula()`，怎么把 `getVariables` 调用到 `f` 上？

答案是使用[**双重分派（double dispatch）**](https://en.wikipedia.org/wiki/Double_dispatch)——连续两次利用动态分派的方法调用：

1. **第一次方法调用**：在 `Formula` 上定义入口方法 `callFunction<R>(fn: FormulaFunction<R>): R`，通过动态分派到达某个具体变体类（如 `And`、`Or`）；
2. **第二次方法调用**：该具体变体类把自身 `this`（此时静态类型已精确为该具体变体！）传给 `fn` 对应的 `onVariant(this)` 方法，再次通过动态分派进入 `VariablesInFormula` 对应的处理分支；
3. 对 AST 的递归遍历便在具体变体类与 `FormulaFunction` 对象之间交替使用动态分派完成。

::: example 阅读练习：补全双重分派与 `VariablesInFormula`

#### 练习 1：在各变体中实现 `callFunction`（Implementing callFunction）

按照双重分派的约定，每个具体变体类的 `callFunction` 都需要把自己（`this`）转发给 `fn` 上与之对应的 `onVariant` 方法。请参照 `Variable` 和 `Not` 的实现，补全 `And` 与 `Or` 中的空白 `▶▶A◀◀` 和 `▶▶B◀◀`：

```ts
class Variable implements Formula {
    public callFunction<R>(fn: FormulaFunction<R>): R { return fn.onVariable(this); }
}
class Not implements Formula {
    public callFunction<R>(fn: FormulaFunction<R>): R { return fn.onNot(this); }
}
class And implements Formula {
    public callFunction<R>(fn: FormulaFunction<R>): R { ▶▶A◀◀ }
}
class Or implements Formula {
    public callFunction<R>(fn: FormulaFunction<R>): R { ▶▶B◀◀ }
}
```

- **答案**：`▶▶A◀◀` 为 `return fn.onAnd(this);`；`▶▶B◀◀` 为 `return fn.onOr(this);`。
- **解析**：在 `And` 类的方法体内部，编译器已知 `this` 的静态类型必然是 `And`（在 `Or` 类内部则是 `Or`），因此无需任何 `instanceof` 判断或类型强制转换，直接调用 `fn.onAnd(this)` 就能把精确的具体类型信息安全地交还给 `FormulaFunction`。这样一来，原本只知道静态类型 `Formula` 的调用方便通过两次动态分派拿到了具体变体类型。

#### 练习 2：补全 `VariablesInFormula`（Implementing VariablesInFormula）

现在每个变体都已经实现了 `callFunction`，请参照 `onAnd` 与 `onOr` 中对子公式调用 `callFunction(this)` 的写法，补全 `VariablesInFormula.onNot` 的递归分支：

```ts
class VariablesInFormula implements FormulaFunction<Set<string>> {
    public onVariable(variable: Variable): Set<string> { return new Set([variable.name]); }
    public onNot(not: Not): Set<string>                { ▶▶A◀◀ }
    public onAnd(and: And): Set<string> {
        return setUnion(and.left.callFunction(this), and.right.callFunction(this));
    }
    public onOr(or: Or): Set<string> {
        return setUnion(or.left.callFunction(this), or.right.callFunction(this));
    }
}
```

- **答案**：`return not.formula.callFunction(this);`
- **解析**：在 `VariablesInFormula.onNot` 中，`this` 指向正在执行遍历的 `VariablesInFormula` 对象本身；通过把它继续传递给 `not.formula.callFunction(this)`，下一次双重分派就会把同一个函数对象沿着 AST 向下传递到子公式的实际动态类型上，直到抵达叶节点 `Variable` 并返回单元素集合。

#### 练习 3：从客户端调用（Calling VariablesInFormula）

```ts
const f: Formula = ...;
const getVariables: FormulaFunction<Set<string>> = new VariablesInFormula();
const theVariables: Set<string> = ??? ;
```

- **答案**：`f.callFunction(getVariables)`

:::

## 访问者模式（Visitor pattern）

我们来追踪一次完整的执行过程。用 `Formula` 表示逻辑公式 $(P \lor Q) \land \neg R$：

```text
And( Or(Variable("P"), Variable("Q")),
     Not(Variable("R")) )
```

设 `f` 为该 `Formula` 实例（显然 `f` 的**动态类型**是 **`And`**）。其内存快照图如下所示：

![布尔公式 (P ∨ Q) ∧ ¬R 的不可变抽象语法树快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec19-formula-snapshot.svg)

当运行 **`f.callFunction(getVariables)`** 时，控制流按表达式的树形结构依次展开 12 步双重分派与递归返回：

1. `f.callFunction(getVariables)` 进入 `And.callFunction` → 调用 `fn.onAnd(this)`，进入 `VariablesInFormula.onAnd`；
2. `and.left.callFunction(this)` 进入 `Or.callFunction` → 调用 `fn.onOr(this)`，进入 `VariablesInFormula.onOr`；
3. `or.left.callFunction(this)` 进入 `Variable("P").callFunction` → 调用 `fn.onVariable(this)`；
4. `VariablesInFormula.onVariable` 返回集合 `{ "P" }`；
5. `or.right.callFunction(this)` 进入 `Variable("Q").callFunction` → 调用 `fn.onVariable(this)`；
6. `VariablesInFormula.onVariable` 返回集合 `{ "Q" }`；
7. `VariablesInFormula.onOr` 对两个子结果求并集，返回 `{ "P", "Q" }`；
8. `and.right.callFunction(this)` 进入 `Not.callFunction` → 调用 `fn.onNot(this)`，进入 `VariablesInFormula.onNot`；
9. `not.formula.callFunction(this)` 进入 `Variable("R").callFunction` → 调用 `fn.onVariable(this)`；
10. `VariablesInFormula.onVariable` 返回集合 `{ "R" }`；
11. `VariablesInFormula.onNot` 将 `{ "R" }` 原样返回；
12. `VariablesInFormula.onAnd` 对左右子树结果求并集，最终返回 `{ "P", "Q", "R" }`。

::: definition 访问者模式（Visitor pattern）
我们通过 `FormulaFunction` 与 `callFunction` 构建出的，正是一种沿着递归树形结构逐节点遍历处理的特殊迭代器——**访问者模式**：
- **在类型上模拟 `switch`**：每个 `onVariant` 方法对应一个分支，借助动态分派自动路由到与运行时动态类型相匹配的分支，且由编译器静态检查分支完整性；
- **将递归函数表示为可传递对象**：如果要给函数传入额外参数，只需把额外参数传入访问者构造函数并保存为私有字段即可。

遵循设计模式的通用命名惯例：我们将 `FormulaFunction` 重命名为 **`FormulaVisitor`**，将 `callFunction` 重命名为 **`accept`**（表示“接受”访问者遍历当前节点）。
:::

标准访问者模式的完整实现如下：

```ts
interface FormulaVisitor<R> {  // 原名 FormulaFunction<R>
    onVariable(variable: Variable): R;
    onNot(not: Not): R;
    onAnd(and: And): R;
    onOr(or: Or): R;
}

interface Formula {
    accept<R>(visitor: FormulaVisitor<R>): R; // 原名 callFunction()
    // ... 其他操作 ...
}

class Variable implements Formula {
    // ...
    public accept<R>(visitor: FormulaVisitor<R>): R {
        return visitor.onVariable(this);
    }
}
class Not implements Formula {
    // ...
    public accept<R>(visitor: FormulaVisitor<R>): R {
        return visitor.onNot(this);
    }
}
class And implements Formula {
    // ...
    public accept<R>(visitor: FormulaVisitor<R>): R {
        return visitor.onAnd(this);
    }
}
class Or implements Formula {
    // ...
    public accept<R>(visitor: FormulaVisitor<R>): R {
        return visitor.onOr(this);
    }
}

class VariablesInFormula implements FormulaVisitor<Set<string>> {
    public onVariable(variable: Variable): Set<string> {
        return new Set([variable.name]);
    }
    public onNot(not: Not): Set<string> {
        return not.formula.accept(this);
    }
    public onAnd(and: And): Set<string> {
        return setUnion(and.left.accept(this), and.right.accept(this));
    }
    public onOr(or: Or): Set<string> {
        return setUnion(or.left.accept(this), or.right.accept(this));
    }
}

// 客户端调用方式：
const f: Formula = ...;
const variables: Set<string> = f.accept(new VariablesInFormula());
```

::: example 阅读练习：带额外参数的访问者与对象字面量简化写法

#### 练习 1：带额外参数的访问者（A visitor with more parameters）

除了无额外参数的 `variables` 外，考察需要对公式求值的操作 `evaluate`：

- 签名：`evaluate: Formula × Map<string, boolean> → boolean`
- `requires`：公式中的所有变量都作为键出现在 `map` 中
- `effects`：将变量替换为 `map` 中对应的值后求取公式真值（例如 `evaluate(a ∧ ¬b, {a: true, b: false, c: true})` 返回 `true`）。

补全下面 `EvaluateVisitor` 与 `evaluate` 函数中的空白 `▶▶A◀◀`–`▶▶G◀◀`：

```ts
class EvaluateVisitor implements FormulaVisitor<▶▶A◀◀> {
    /** 构造一个始终使用 map 中当前值的求值器。 */
    public constructor(
        private readonly map: ▶▶B◀◀
    ) {
    }
    public onVariable(variable: Variable): ▶▶A◀◀ {
        return ▶▶C◀◀(variable.name) ?? assert.fail(variable.name + ' undefined');
    }
    public onNot(not: Not): ▶▶A◀◀ {
        return ! not.formula.accept(this);
    }
    public onAnd(and: And): ▶▶A◀◀ {
        return and.left.accept(this) ▶▶D◀◀ and.right.accept(this);
    }
    public onOr(or: Or): ▶▶A◀◀ {
        return or.left.accept(this) ▶▶E◀◀ or.right.accept(this);
    }
}

function evaluate(formula: Formula, map: Map<string, boolean>): boolean {
    return ▶▶F◀◀.accept(new EvaluateVisitor(▶▶G◀◀));
}
```

- **答案**：
  - `A`: `boolean`
  - `B`: `Map<string, boolean>`
  - `C`: `this.map.get`
  - `D`: `&&`
  - `E`: `||`
  - `F`: `formula`
  - `G`: `map`

#### 练习 2：利用结构化子类型的对象字面量访问者（A visitor literal）

利用 TypeScript 的[结构化子类型（structural subtyping）](./lec8.md)，我们可以直接构造一个包含所有 `onVariant` 方法的对象字面量，使写法几乎和理想中的 `switch` 一模一样，且编译器仍会静态检查是否漏写了任何方法：

```ts
function evaluate(formula: Formula, map: Map<string, boolean>): boolean {
    return formula.accept({
        onVariable(variable: Variable) { return map.get(variable.name) ?? assert.fail(); },
        onNot(not: Not)                { ▶▶A◀◀ },
        onAnd(and: And)                { return evaluate(and.left, map) && evaluate(and.right, map); },
        onOr(or: Or)                   { return evaluate(or.left,  map) || evaluate(or.right,  map); },
    });
}
```

- **答案**：`return !evaluate(not.formula, map);`（或 `return !not.formula.accept(this);`）。
- **解析**：由于 TypeScript 采用结构化子类型检查，只要传入 `formula.accept(...)` 的对象字面量完整实现了 `FormulaVisitor<boolean>` 规定的全部四个 `onVariant` 方法，编译器就会在编译期放行（一旦漏掉任何一个变体方法便会直接报静态类型错误）。递归既可以直接再次调用外层 `evaluate(not.formula, map)`（如 `onAnd` 与 `onOr` 所示），也可以用 `not.formula.accept(this)` 复用当前访问者对象自身，避免每层递归都新建一次对象字面量。

:::

## 为什么使用访问者模式？（Why visitor?）

为了看清访问者模式与解释器模式的根本差异，可以把 `Formula` 所有操作与变体的代码想象成一张二维表格——横向表头是各个**变体类**，纵向表头是各个**操作**：

| 操作 \ 变体 | `Variable(name)` | `And(f1, f2)` | `Or(f1, f2)` | `Not(f)` |
|---|---|---|---|---|
| `variables : Formula → Set<string>` | `{ name }` | `variables(f1) ∪ variables(f2)` | `variables(f1) ∪ variables(f2)` | `variables(f)` |
| `evaluate : Formula × Map<string, boolean> → boolean` | `map.get(name)` | `evaluate(f1, map) ∧ evaluate(f2, map)` | `evaluate(f1, map) ∨ evaluate(f2, map)` | `¬evaluate(f, map)` |
| `conjunctiveNormalForm : Formula → Formula` | `...` | `...` | `...` | `...` |

现在可以清晰对比两种模式的代码组织方式与演进特性：

| 对比维度 | 解释器模式（Interpreter） | 访问者模式（Visitor） |
|---|---|---|
| 代码组织方式 | **按列分组**：每个变体类包含它对所有操作的实现 | **按行分组**：每个访问者类包含一个操作对所有变体的处理 |
| 新增**变体**（加一列） | **容易**：只需新建一个类并实现接口中的所有操作，不改旧代码 | **困难**：必须修改 `Visitor` 接口及所有已有访问者实现类 |
| 新增**操作**（加一行） | **困难**：必须修改 `Formula` 接口及所有变体类 | **容易**：只需新建一个访问者实现类，不改任何已有类或接口 |
| 静态完整性保证 | 编译器强制每个新变体实现全部操作 | 编译器强制每个新访问者覆盖全部变体 |

因此，如果“不断添加新操作”是我们最需要适应的变化，就可以定义访问者接口并将函数写成访问者。

此外，当需要让类型的**客户端**直接理解底层结构并自定义操作时，访问者模式同样非常实用——典型场景就是**解析树与抽象语法树（AST）**！回顾将具体语法树转换为抽象语法树的代码，我们之前写过这样的坏味道：

```ts
function makeAST(parseTree: ParseTree<IntegerGrammar>): IntegerExpression {
    if (parseTree.name === IntegerGrammar.Expr) {
        // ... 对子节点递归调用 makeAST ...
    } else if (parseTree.name === IntegerGrammar.Sum) {
        // ... 遍历子节点并创建 Plus 表达式 ...
    } else if (parseTree.name === IntegerGrammar.Primary) {
        // ... 对子节点递归调用 makeAST ...
    } else if (parseTree.name === IntegerGrammar.Constant) {
        const n = parseInt(parseTree.text);
        return new Constant(n);
    } else {
        assert.fail('cannot make AST for unexpected node');
    }
}
```

这里又出现了靠运行时 `assert.fail` 兜底的 `else` 分支。虽然当 `IntegerGrammar` 是枚举（固定子类型集合）时，可以通过 TypeScript 的穷尽性检查技巧（在 `else` 分支检查 `parseTree.name` 是否收窄为 `never`；若枚举新增了 `Whitespace` 等成员，编译期就能报错）弥补一部分静态检查，但 ParserLib 只胜在简单；在更工业级的解析器库中，`makeAST` 通常正是用访问者模式实现的——不同文法节点各自拥有带精确子节点个数与静态类型的具体类。

对于抽象语法树自身也是如此：如果希望 `IntegerExpression` 的客户端能够设计超出内置方法的自定义遍历操作，就可以在 `IntegerExpression` 上添加 `accept` 方法与相应的访问者接口。**解释器模式与访问者模式并不互斥**：许多递归 ADT 会同时提供解释器风格的常用实例方法，以及 `accept` 访问者入口。

## 小语言设计与软件质量三维度的联系

把本讲概念映射回软件构造的三个核心质量维度：

- **避免 Bug（Safe from bugs）**：访问者模式弥补了许多面向对象语言缺少原生类型模式匹配的不足，让我们能够以类型安全的方式把递归数据类型上的操作封装为自包含的独立模块，彻底摆脱易漏分支的 `instanceof` 链。
- **易于理解（Easy to understand）**：如果预期未来会持续为递归 ADT 添加新操作，访问者模式把同一操作的所有逻辑集中到一个访问者类中（而非分散在十几个变体文件里），同时仍保留编译期静态类型检查的安全性。
- **易于变更（Ready for change）**：在构建小语言（DSL）时，ADT 的设计初衷往往就是允许客户端在原有实现类之外自由定义新操作；访问者模式让这种零侵入的外部扩展成为可能。
