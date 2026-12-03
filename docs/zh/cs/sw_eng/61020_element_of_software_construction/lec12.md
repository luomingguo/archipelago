---
title: 文法与解析
type: lecture
lecture: 12
tags: [grammar, parsing, regular-expression, syntax-tree]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/12-grammars-parsing/'
---
# Lec 12 文法与解析（Grammars & Parsing）

## TL;DR

- 文法（grammar）使用终结符、非终结符、产生式以及重复 `*`、连接、交替 `|` 等运算符，为文件格式、网络协议和命令行接口等字符序列提供可执行的接口规格。
- 正则文法可以通过消除非根非终结符化简为单条产生式并改写为正则表达式（regex）；但包含本质递归嵌套的上下文无关文法（如 HTML、编程语言语法）无法由正则表达式完整描述。
- 解析器生成器（如课程使用的 `ParserLib`）能把无左递归的文法编译为解析器，将字符串解析为反映产生式结构的具体语法树（`ParseTree`）。
- 工程实践的最后一步是递归遍历 `ParseTree`，将其转换为丢弃多余字符细节的抽象语法树（AST，即递归数据类型）；使用 `@skip` 控制空白符时需注意其仍会保留在非终结符的 `text` 属性中。

## 学习目标与序列规格

本讲介绍三个相互关联的核心概念：

- **文法（grammars）**：包括产生式（productions）、非终结符（nonterminals）、终结符（terminals）与运算符（operators）；
- **正则表达式（regular expressions）**；
- **解析器生成器（parser generators）**。

完成本讲学习后，应当能够：

- 理解文法产生式与正则表达式运算符的概念；
- 阅读文法或正则表达式，判断它是否匹配某个字符序列；
- 编写文法或正则表达式来匹配特定集合的字符序列；
- 结合文法与解析器生成器，将字符序列解析为解析树（parse tree）；
- 将解析树转换为程序易于使用的抽象数据类型。

许多程序模块以字节或字符序列作为输入或输出（存在内存中称为字符串，进出模块时称为流）。正如具有多个客户端与多种实现的方法需要共享接口规格一样，处理这类序列的各方也必须对序列格式有一致的理解：

- 内存中的一个字符串；
- 磁盘上的文件，其格式规格称为**文件格式（file format）**；
- 网络中传输的消息，其格式规格称为**网络协议（wire protocol）**；
- 用户在控制台输入的命令，其格式规格称为**命令行接口（command line interface）**。

为此我们引入**文法**的概念：它不仅让我们能够精确区分合法与非法序列，还能将序列**解析（parse）**为程序直接可用的数据结构——这种数据结构通常正是在 [Lec 11 递归数据类型](./lec11.md) 中学到的递归数据类型。我们还会学习文法的特例**正则表达式**（广泛用于文本分解、提取和转换），以及自动把文法转化为解析器的**解析器生成器**。

## 文法

为了紧凑地描述一组符号串（无论是字节、字符还是来自某个固定字符集的符号），我们使用**文法（grammar）**。

文法定义了一组字符串的集合，通常称为一种**语言（language）**。本讲前半部分以 HTTP 协议中合法 URL 的格式作为贯穿示例。

文法由两类基本要素构成：**终结符（terminals）**与**非终结符（nonterminals）**：

- **终结符（Terminals）**：文法中的字面字符串，因为它们不能再被进一步展开，故称终结符。通常用单引号括起来，如 `'http'` 或 `':'`。
- **非终结符（Nonterminals）**：可以看作变量，能够匹配一组可能的字符串，因此可以继续向下展开。

文法由一组**产生式（productions）**或**规则（rules）**组成，每条产生式用其他非终结符、运算符和终结符来定义一个非终结符，一般形式为：

```text
nonterminal ::= expression of terminals, nonterminals, and operators
```

文法中的某个非终结符被指定为**根（root）**。按惯例把根产生式写在最前面以方便阅读。文法所识别的字符串集合，就是所有能与根非终结符匹配的字符串（有时根叫做 `root`、`start` 或 `S`，但实际工程中常使用更有语义的名字，如 `url`、`html`、`markdown`）。

例如，只允许单个特定 URL 的极简文法只有一条产生式：

```text
url ::= 'http://mit.edu/'
```

### 基本文法运算符

产生式右侧可以使用运算符组合终结符与非终结符。最重要的三个基本运算符是：

1. **重复（Repetition）**，用 `*` 表示：`x ::= y*` 表示 `x` 匹配零个或多个 `y`。
2. **连接（Concatenation）**，用空格分隔表示：`x ::= y z` 表示 `x` 匹配 `y` 紧跟着 `z`。
3. **并集 / 交替（Union / Alternation）**，用 `|` 表示：`x ::= y | z` 表示 `x` 匹配 `y` 或 `z`。

按惯例，后缀运算符（如 `*`）优先级最高，其次是连接，交替 `|` 优先级最低；圆括号 `(...)` 用于改变默认优先级：

```text
m ::= a (b|c) d      // m 匹配 a，后接 b 或 c，再接 d
x ::= (y z | a b)*   // x 匹配零个或多个 yz 或 ab 组合
```

用这些运算符扩展前面的 `url` 文法，使其还能匹配 `http://stanford.edu/` 和 `http://google.com/`：

```text
url ::= 'http://' hostname '/'
hostname ::= 'mit.edu' | 'stanford.edu' | 'google.com'
```

第一条规则展示了连接运算，`hostname` 规则展示了交替运算，整套文法精确定义了仅包含 3 个 URL 字符串的集合。更进一步，我们希望允许任意小写字母单词组成主机名：

```text
url ::= 'http://' hostname '/'
hostname ::= word '.' word
word ::= letter*
letter ::= ('a' | 'b' | 'c' | 'd' | 'e' | 'f' | 'g' | 'h' | 'i'
                | 'j' | 'k' | 'l' | 'm' | 'n' | 'o' | 'p' | 'q'
                | 'r' | 's' | 't' | 'u' | 'v' | 'w' | 'x' | 'y' | 'z')
```

不过上述 `word ::= letter*` 允许匹配空字符串，导致该文法也会错误地接受 `http://./`。要强制 `word` 至少包含一个字母，可以改写为 `word ::= letter letter*`；下一节将介绍更简洁的语法糖。

::: example 阅读练习：判读文法匹配的字符串（1）
给定以下文法，哪些字符串能匹配根非终结符 `root`？

```text
root ::= name (' ' name)*
name ::= capitalLetter lowercaseLetter*
capitalLetter ::= ('A' | 'B' | 'C' | ... | 'Z')
lowercaseLetter ::= ('a' | 'b' | 'c' | ... | 'z')
```

候选字符串：`Bob`、`V`、`a`、`The`、`Norma Jeane Mortenson`、`King Edward VIII`、`New York`、`Joe DiMaggio`。

**解答与解析**：
匹配的字符串有：**`Bob`**、**`V`**、**`The`**、**`Norma Jeane Mortenson`**、**`New York`**。
- `V` 满足 1 个大写字母后接 0 个小写字母；
- `a` 首字母小写，不匹配；
- `King Edward VIII` 中的 `VIII` 含多个大写字母，不匹配；
- `Joe DiMaggio` 中的 `DiMaggio` 中间有第二个大写字母 `M`，不匹配。
:::

### 扩展文法运算符（语法糖）

实际编写文法时常使用以下额外运算符，它们本质上都是前述三种基本运算符的语法糖：

- **可选（0 次或 1 次）`?`**：`x ::= y?` 等价于 `x ::=   | y`（注意左侧的空串）。
- **一次或多次 `+`**：`x ::= y+` 等价于 `x ::= y y*`。
- **确切次数与范围 `{n}`、`{n,m}`、`{n,}`、`{,m}`**：
  - `x ::= y{3}` 等价于 `x ::= y y y`；
  - `x ::= y{1,3}` 等价于 `x ::= y | y y | y y y`；
  - `x ::= y{,4}` 等价于 `x ::=   | y | y y | y y y | y y y y`；
  - `x ::= y{2,}` 等价于 `x ::= y y y*`。
- **字符类 `[...]`**：匹配方括号中列出的任意单个字符，如 `x ::= [aeiou]` 等价于 `'a' | 'e' | 'i' | 'o' | 'u'`；可用 `-` 表示范围，如 `[a-ckx-z]`。
- **反向字符类 `[^...]`**：匹配**不在**方括号中的任意单个字符，如 `x ::= [^a-c]` 匹配除 `a`、`b`、`c` 之外的所有字符（包括数字、标点等）。

借助这些语法糖，`url` 文法立刻简洁许多：

```text
url ::= 'http://' hostname '/'
hostname ::= word '.' word
word ::= [a-z]+
```

### 文法中的递归

主机名往往包含多于两段的结构，并且还可能带可选端口号，例如 `http://didit.csail.mit.edu:4949/`。为此可以把 `url` 文法改写为：

```text
url ::= 'http://' hostname (':' port)? '/'
hostname ::= word '.' hostname | word '.' word
port ::= [0-9]+
word ::= [a-z]+
```

注意这里 `hostname` 是用自身递归定义的：基本情况是 `word '.' word`（两段主机名），递归步骤是 `word '.' hostname`（在前方多加一段域名与点号），从而允许任意两段及以上的域名。我们也可以不用递归而改用 `+` 重复运算符来写 `hostname`：

```text
hostname ::= (word '.')+ word
```

有些递归文法可以像这样用重复运算符消除递归，但并非总是可以。

另外值得注意的一点：上述文法其实会接受在网络协议中不合法的端口号（合法端口范围是 $0 \le \text{port} \le 65535 = 2^{16}-1$）。工程上通常不会把范围校验硬塞进复杂的文法里，而是让文法先解析出 `[0-9]+`，再由使用文法的程序代码去检查数值范围约束。

::: example 阅读练习：文法匹配与扩写练习
**练习 1（判读文法 2）**：
```text
root    ::= integer ('-' integer)+
integer ::= [0-9]+
```
以下哪些匹配 `root`？`617`、`617-253`、`617-253-1000`、`---`、`integer-integer-integer`、`5--5`、`3-6-293-1`。
- **匹配**：**`617-253`**、**`617-253-1000`**、**`3-6-293-1`**。
- 解析：`('-' integer)+` 要求连字符加整数至少出现一次，因此单个 `617` 不匹配；`5--5` 连续出现两个 `-` 缺少中间数字；`integer-integer-integer` 把非终结符名当成了字面量。

---

**练习 2（判读文法 3）**：
```text
root ::= (A B)+
A    ::= [Aa]
B    ::= [Bb]
```
以下哪些匹配 `root`？`aaaBBB`、`abababab`、`aBAbabAB`、`AbAbAbA`。
- **匹配**：**`abababab`**、**`aBAbabAB`**（`aaaBBB` 连续三个 `a` 未交替出现 `B`；`AbAbAbA` 末尾缺少 `B`）。

---

**练习 3（编写协议规则）**：
要让 `url ::= protocol '://' hostname (':' port)? '/'` 同时支持 `http`、`https` 与 `ftp`（并拒绝 `ptth://...` 和 `mailto:...`），下列哪些 `protocol` 定义恰当？
- `word`：错误，会错误接受 `ptth` 等任意单词。
- **`'ftp' | 'http' | 'https'`**：**正确**，精确匹配所需三个协议。
- **`('http' 's'?) | 'ftp'`**：**正确**，同样精确匹配 `http`、`https`、`ftp`。
- `('f' | 'ht') 'tp' 's'?`：需谨慎！虽然能匹配 `http`、`https`、`ftp` 并排除 `ptth`/`mailto`，但它同时还会意外匹配未授权的 `ftps`（因为 `'s'?` 作用在末尾，也会结合 `'f' 'tp'`）。
:::

## 解析树

将文法与字符串进行匹配，可以生成一棵**解析树（parse tree）**（也常称具体语法树），展示字符串的各个片段如何对应到文法的产生式结构。

解析树的**叶节点（leaves）**标注着终结符，代表被解析出来的原始字符片段；叶节点没有子节点，也无法再展开。按从左到右的顺序把所有叶节点拼接起来，就会还原出原始输入字符串。例如单行 URL 文法 `url ::= 'http://mit.edu/'` 唯一可能的解析树如下图所示：

![单行 URL 文法匹配 http://mit.edu/ 生成的解析树](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec12-url-simple.png)

解析树的**内部节点（internal nodes）**标注着非终结符，它们拥有子节点，且每个非终结符节点的直接子节点必须严格遵循该非终结符在文法中的产生式结构。例如对于两段主机名文法：

```text
url ::= 'http://' hostname '/'
hostname ::= word '.' word
word ::= [a-z]+
```

匹配 `http://mit.edu/` 生成的解析树如下，可以看到 `hostname` 的三个子节点正是 `word`、`'.'` 与 `word`：

![包含 url、hostname 与 word 非终结符的 URL 解析树](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec12-url-with-hostname.png)

再看使用递归 `hostname` 规则的 URL 文法：

```text
url ::= 'http://' hostname (':' port)? '/'
hostname ::= word '.' hostname | word '.' word
port ::= [0-9]+
word ::= [a-z]+
```

它生成的解析树具有更深的嵌套结构，每次递归展开都会产生一个新的 `hostname` 内部节点：

![带递归 hostname 规则的 URL 文法解析树](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec12-url-with-recursive-hostname.png)

::: example 阅读练习：解析树还原与节点计数
1. **根据上图递归 URL 解析树，还原被匹配的原始字符串**：
   - 将叶节点从左到右拼接起来，得到 **`http://didit.csail.mit.edu:4949/`**。
2. **如果改用非递归规则 `hostname ::= (word '.')+ word` 匹配同一个字符串，解析树会有多少个内部节点（非终结符节点）？**
   - **`7` 个**。具体为：`url`（1 个）+ `hostname`（1 个，不再递归嵌套）+ `word`（4 个，分别对应 `didit`、`csail`、`mit`、`edu`）+ `port`（1 个，对应 `4949`），共 $1 + 1 + 4 + 1 = 7$ 个。（而原递归文法因有 3 个 `hostname` 节点，共有 9 个内部节点。）
:::

### 示例：Markdown 与 HTML 的嵌套差异

下面对比两种标记语言中仅针对**斜体（italics）**的简化文法：

- **Markdown**：`This is _italic_.`
- **HTML**：`Here is an <i>italic</i> word.`

简化版 Markdown 文法如下（假设普通文本中不允许出现 `_`）：

```text
markdown ::= ( normal | italic ) *
italic ::= '_' normal '_'
normal ::= text
text ::= [^_]*
```

其典型解析树如下，注意 `italic` 内部只能包含 `normal`，是扁平的非递归结构：

![简化版 Markdown 文法解析树，italic 内部仅包含 normal](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec12-markdown.png)

再看简化版 HTML 文法（假设普通文本中不允许出现 `<` 和 `>`）：

```text
html ::= ( normal | italic ) *
italic ::= '<i>' html '</i>'
normal ::= text
text ::= [^<>]*
```

由于 `italic` 内部递归引用了顶层 `html`，HTML 天然允许在斜体标签内部继续嵌套另一层斜体标签，其解析树如下：

![简化版 HTML 文法解析树，italic 内部递归嵌套 html](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec12-html.png)

::: example 阅读练习：扁平文法与递归文法的斜体作用域
比较上述 `markdown` 与 `html` 两个文法，判断下列字符串中哪些字母落在了 `italic` 非终结符的匹配范围内：

1. 对 `markdown` 文法输入 `a_b_c_d_e`：
   - 处于 `italic` 中的字母：**`b` 和 `d`**。
   - 解析：`a`、`c`、`e` 属于 `normal`，`_b_` 与 `_d_` 各自匹配一条 `italic` 产生式。
2. 对 `html` 文法输入 `a<i>b<i>c</i>d</i>e`：
   - 处于 `italic` 中的字母：**`b`、`c`、`d`**。
   - 解析：外层 `italic` 匹配整个 `<i>b<i>c</i>d</i>`，其内部包含嵌套的 `html`（其中 `b` 与 `d` 为 `normal`，`<i>c</i>` 为内层 `italic`），因此 `b`、`c`、`d` 全都位于至少一个 `italic` 节点之下。
:::

## 正则表达式

**正则文法（regular grammar）**有一条重要性质：将除根非终结符以外的每一个非终结符不断替换为它的右侧产生式，最终可以把整个文法化简为**仅包含根非终结符的一条产生式**，且右侧只剩下终结符和运算符。

我们的 URL 文法就是正则文法。经过逐层代换，它可以化简为单条规则：

```text
url ::= 'http://' ([a-z]+ '.')+ [a-z]+ (':' [0-9]+)? '/'
```

Markdown 文法同样是正则文法：

```text
markdown ::= ([^_]* | '_' [^_]* '_' )*
```

但是 HTML 文法**无法**彻底化简。即使把 `normal` 和 `text` 代换掉，最终仍停留在：

```text
html ::= ( [^<>]* | '<i>' html '</i>' )*
```

右侧对 `html` 的本质递归无法消除，也无法简单地用重复运算符 `*` 替代，因此 **HTML 文法不是正则文法**。

把仅剩终结符和运算符的化简式去掉终结符引号以及终结符与运算符之间的空格，写成极其紧凑的形式，就得到了**正则表达式（regular expression，简称 regex）**。例如上述 Markdown 文法对应的正则表达式就是：

```text
([^_]*|_[^_]*_)*
```

正则表达式的可读性远不如原始文法（因为它丢失了用于解释子表达式含义的非终结符名字），但几乎所有编程语言都内置了 regex 标准库（而通常没有内置完整文法解析库），且正则匹配速度通常远快于通用文法解析。

编程库中的正则表达式还提供了几个常用的简写特殊字符：

```text
.   // 匹配任意单个字符（大多数库中默认不包含换行符 \n）
\d  // 匹配任意数字，等价于 [0-9]
\s  // 匹配任意空白字符（空格、制表符、换行符等）
\w  // 匹配任意单词字符（含下划线），等价于 [a-zA-Z_0-9]
```

当需要按字面意思匹配运算符或特殊字符时，必须使用反斜杠 `\` 进行**转义（escape）**，常见需要转义的字符包括：

```text
\.  \(  \)  \*  \+  \|  \[  \]  \\
```

例如将前面的 `url` 写成正则表达式时，其中的 `.` 必须转义为 `\.`：

```text
http://([a-z]+\.)+[a-z]+(:[0-9]+)?/
```

另一种转义方法是将特殊字符放进字符类方括号中，如 `[.]` 同样只匹配字面点号 `.`（在字符类内部大多数特殊字符会失去特殊含义，但 `[`、`]`、`^`、`-`、`\` 仍需用反斜杠转义）。此外，正则表达式也支持字符串中常见的不可见转义符 `\n`（换行）与 `\t`（制表符）。因此反斜杠在 regex 中同时承担三种重载职责：字符类简写（如 `\s`）、字面转义特殊符（如 `\.`）以及控制字符转义（如 `\n`），使用时务必留心。

（课外可用 Regex Crossword 与 Regex 101 等交互工具练习正则阅读与锚点 `^`/`$`、范围和重复模式编写。）

::: example 阅读练习：换行符 `.` 与 `\n` 的匹配行为
大多数正则库中，`.` 默认**不匹配**换行符 `\n`。对于字符串 `"AB\nCD"`，以下哪些正则能够匹配成功？
- `AB.CD` -> **不匹配**（`.` 无法匹配 `\n`）
- **`AB\nCD`** -> **匹配**（`\n` 字面匹配换行符）
- **`AB\sCD`** -> **匹配**（`\s` 包含换行符在内的所有空白符）
- `.*CD` -> **不匹配**（`.` 无法跨越换行符）
- **`AB[^A-Z]CD`** -> **匹配**（反向字符类 `[^A-Z]` 匹配除大写字母外的任意单字符，包括 `\n`）
- **`AB(.|\n)CD`** -> **匹配**（`(.|\n)` 显式允许任意非换行字符或换行符）
:::

### 在编程实践中使用正则表达式

在 TypeScript/JavaScript 中，正则表达式有自己专门的字面量语法 `/.../`（而在 Python、Java 等语言中则需用普通字符串传给正则库）。常见用法包括：

1. **全局查找替换**（加上 `g` 标志以匹配字符串中的所有出现位置，而非仅匹配第一处）：

   ```ts
   const singleSpacedString = s.replace(/ +/g, " ");
   ```

2. **模式校验**（注意在 `/.../` 字面量中 `/` 本身也需转义为 `\/`）：

   ```ts
   if (s.match(/http:\/\/([a-z]+\.)+[a-z]+(:[0-9]+)?\//)) {
       // s 匹配合法的简化 URL
   }
   ```

3. **使用命名捕获组（named capturing groups）提取子串**：

   ```ts
   const s = "2020-03-18";
   const regex = /(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/;
   const m = s.match(regex);
   if (m) {
     assert(m.groups);
     const year = m.groups.year;   // "2020"
     const month = m.groups.month; // "03"
     const day = m.groups.day;     // "18"
   }
   ```

   注意 `(?<name>...)` 中紧跟在左括号后的 `?` 不是“0 次或 1 次”，而是用来标志这组括号具有命名捕获的特殊语法含义。

::: example 阅读练习：正则替换与命名捕获解析
**练习 1（移除单词型小写 HTML 标签）**：
```ts
const input = "The <b>Good</b>, the <i>Bad</i>, and the <strong>Ugly</strong>";
const regex = /PATTERN/g;
const output = input.replace(regex, "");
```
要将任意仅由单个小写单词构成的 HTML 开/闭标签移除（得到 `"The Good, the Bad, and the Ugly"`），`PATTERN` 处最短的正则表达式是什么？
- 答案：**`<\/?[a-z]+>`**（在 TS/JS `/.../` 字面量中 `/` 转义为 `\/`，`/?` 可选匹配闭合标签斜杠，`[a-z]+` 匹配 1 个或多个小写字母）。

---

**练习 2（用命名捕获组解析街道地址）**：
将正则 `[0-9]+ .* (Rd|St|Ave|Ln)` 改写为带有命名捕获组的表达式，使其匹配 `"77 Rose Court Ln"` 后能够提取出 `houseNumber = "77"`、`streetName = "Rose Court"`、`streetType = "Ln"`：
- 答案：**`(?<houseNumber>[0-9]+) (?<streetName>.*) (?<streetType>Rd|St|Ave|Ln)`**
- 解析：注意两个分隔空格必须留在各 `(?<...>)` 捕获组外部，否则提取到的字段会混入多余空格；同时直接把原先的 `(Rd|St|Ave|Ln)` 改为命名捕获组 `(?<streetType>...)`。
:::

### 上下文无关文法

凡是能用本讲这套文法系统表达的语言称为**上下文无关语言（context-free languages）**。并非所有上下文无关语言都是正则语言——只要一种语言允许任意深度的嵌套结构（如括号配对、花括号代码块、HTML 标签嵌套），它就无法消去递归并写成单一非递归正则产生式。绝大多数编程语言的语法都属于上下文无关文法（而非正则文法），例如 TypeScript 语句文法片段：

```text
statement ::=
  '{' statement* '}'
| 'if' '(' expression ')' statement ('else' statement)?
| 'for' '(' forinit? ';' expression? ';' forupdate? ')' statement
| 'while' '(' expression ')' statement
| 'do' statement 'while' '(' expression ')' ';'
| 'try' '{' statement* '}' ( catches | catches? 'finally' '{' statement* '}' )
| 'switch' '(' expression ')' '{' switchgroups '}'
| 'return' expression? ';'
| 'throw' expression ';'
| 'break' label? ';'
| 'continue' label? ';'
| expression ';'
| label ':' statement
| ';'
```

可以看到，像 `statement` 这样在 `'{' statement* '}'`、`if (...) statement`、`while (...) statement` 中多处直接或间接嵌套引用自身的规则，形成了任意深度的语句嵌套层次，这正是正则文法无法表达而上下文无关文法能够精确刻画的原因。

::: insight
文法的价值不只是“检查字符串是否合法”，而是把序列格式写成可执行的接口规格：解析器负责验证并保留结构，后续代码再把语法树转换为领域数据。正则表达式适合局部、扁平的模式；一旦结构允许递归嵌套，就应使用真正的解析器，避免用越来越脆弱的 regex 模拟栈。
:::

## 解析器生成器

**解析器生成器（parser generator）**是一种极其实用的工具：它接收一份文法作为输入，自动生成一个对应的**解析器（parser）**。该解析器接收字符序列并尝试按文法匹配，若成功则输出一棵**解析树（parse tree）**——其根节点对应文法的根非终结符，每个内部节点按文法产生式展开。

解析流程的最后一步是把这棵具体解析树转换为程序易于处理的**抽象语法树（Abstract Syntax Tree, AST）**——也就是一个递归抽象数据类型的值。课程中使用的是工作人员为 TypeScript 开发的轻量解析器生成器 `ParserLib`（设计理念类似工业界常用的 ANTLR，但接口更简洁）。

### `ParserLib` 文法语法

以简化 HTML 文法为例，写成 `ParserLib` 文法如下：

```text
html ::= ( italic | normal ) * ;
italic ::= '<i>' html '</i>' ;
normal ::= text ;
text ::= [^<>]+ ;  /* 匹配一个或多个非 < 非 > 的字符 */
```

要点说明：

- 每条规则以 `规则名 ::= 定义 ;` 的形式书写，以分号结尾，支持 TypeScript 风格的单行与多行注释；
- 约定使用小写命名非终结符（`ParserLib` 对非终结符名大小写不敏感，内部统一转为小写）；
- 终结符必须用引号括起（如 `'<i>'`）或用字符类 `[...]` 表示（不能像裸 regex 那样直接写无引号字母，例如应写 `('alpha'|'beta'|[c-z])*`）；
- 除引号和字符类内部外，规则中的空白符仅用于提升可读性，不影响文法语义；
- 按习惯把根非终结符（起始符号）规则放在最前面，并在编译文法时显式传入根非终结符。

### `@skip` 处理空白符

考虑下面这个整数加法表达式文法：

```text
expr ::= sum ;
sum ::= primary ('+' primary)* ;
primary ::= constant | '(' sum ')' ;
constant ::= [0-9]+ ;
```

它能接受 `42+2+5`，但会拒绝包含空格的 `42 + 2 + 5`。如果手工在各处插入 `whitespace*` 会让文法迅速变得冗长难读。`ParserLib` 提供了 `@skip` 指令简化这一工作：

```text
// IntegerExpression 文法
@skip whitespace {
    expr ::= sum ;
    sum ::= primary ('+' primary)* ;
    primary ::= constant | '(' sum ')' ;
}
whitespace ::= [ \t\r\n]+ ;
constant ::= [0-9]+ ;
```

`@skip whitespace { ... }` 的含义是：在块内规则右侧的每一个终结符、非终结符和字符类的**前后**，自动忽略零个或多个 `whitespace` 匹配，即等价展开为：

```text
expr ::= whitespace* sum whitespace* ;
sum ::= whitespace* primary whitespace* (whitespace* '+' whitespace* primary whitespace*)* whitespace* ;
primary ::= whitespace* constant whitespace* | whitespace* '(' whitespace* sum whitespace* ')' whitespace* ;
```

使用 `@skip` 有两个关键注意点：

1. `whitespace` 并非魔法关键字，你可以对任何自定义非终结符使用 `@skip`（如 `@skip commentsAndSpaces`）；
2. **`constant` 必须刻意放在 `@skip` 块之外！** 这样才能允许 `42 + 2`（数字两侧有空格），同时拒绝 `4 2 + 2`（把单个数字拆开写进空格）。

::: example 阅读练习：`@skip` 的作用域与单字符规则行为
**练习 1（`year` 在 `@skip` 内）**：
```text
@skip spaces {
  semester ::= season year ;
  season ::= 'Fall' | 'Spring' ;
  year ::= [0-9] [0-9] ;
}
spaces ::= ' '+ ;
```
用 `␣` 表示空格，哪些字符串匹配该文法？`Fall15`、`␣␣␣␣Spring␣␣␣␣␣␣23`、`Spring␣9␣9`、`F␣a␣l␣l␣06`。
- **匹配**：**`Fall15`**、**`␣␣␣␣Spring␣␣␣␣␣␣23`**、**`Spring␣9␣9`**。
- 解析：`@skip` 允许跳过**零个或多个** `spaces`；因为 `year` 在 `@skip` 块内，两个 `[0-9]` 之间也被允许插入空格，所以 `Spring␣9␣9` 匹配；而 `'Fall'` 是单一终结符整体，内部不可插空格。

---

**练习 2（`season` 和 `year` 移出 `@skip`）**：
```text
@skip spaces {
  semester ::= season year ;
}
season ::= 'Fall' | 'Spring' ;
year ::= [0-9] [0-9] ;
spaces ::= ' '+ ;
```
- **匹配**：仅 **`Fall15`** 和 **`␣␣␣␣Spring␣␣␣␣␣␣23`**。`year` 移出 `@skip` 后，两位数字之间不再允许空格。

---

**练习 3（将 `spaces` 改为单空格 `space ::= ' '`）**：
```text
@skip space {
  semester ::= season year ;
}
season ::= 'Fall' | 'Spring' ;
year ::= [0-9] [0-9] ;
space ::= ' ' ;
```
- **匹配**：依然是 **`Fall15`** 和 **`␣␣␣␣Spring␣␣␣␣␣␣23`**！因为 `@skip space` 在符号前后插入的是 **`space*`（零个或多个 `space`）**，多个单空格 `' '` 同样能被 `space*` 连续匹配并跳过。
:::

### 生成与调用解析器

在 TypeScript 中使用 `ParserLib` 生成并调用解析器分为三步：

1. **导入库并将文法写入模板字符串**（注意正则反斜杠在 JS 字符串中需双写为 `\\`）：

   ```ts
   import { Parser, ParseTree, compile } from "parserlib";

   const grammar: string = `
     @skip whitespace {
         expr ::= sum;
         sum ::= primary ('+' primary)*;
         primary ::= constant | '(' sum ')';
     }
     constant ::= [0-9]+;
     whitespace ::= [ \\t\\r\\n]+;
   `;
   ```

2. **定义包含文法所有非终结符的枚举**（按惯例首字母大写）：

   ```ts
   enum IntegerGrammar {
     Expr, Sum, Primary, Constant, Whitespace
   }
   ```

3. **调用 `compile` 生成解析器并解析输入字符串**：将文法字符串、非终结符枚举以及指定的根非终结符 `IntegerGrammar.Expr` 一同传入 `compile`，如果文法本身没有语法错误，就会返回一个泛型参数化的 `Parser<IntegerGrammar>` 实例；随后调用 `parse()` 对输入文本执行解析，即可得到对应的 `ParseTree<IntegerGrammar>`（若在开发调试时想直观查看整棵树，除了 `toString()` 还可以借助课程库提供的 `visualizeAsUrl(tree)` 生成可视化链接）：

   ```ts
   const parser: Parser<IntegerGrammar> = compile(grammar, IntegerGrammar, IntegerGrammar.Expr);
   const parseTree: ParseTree<IntegerGrammar> = parser.parse("54+(2+ 89)");
   console.log(parseTree.toString());
   ```

解析 `"54+(2+ 89)"` 得到的解析树如下图所示，其中最外层是 `expr` 和 `sum`，括号内部的 `(2+ 89)` 又通过 `primary` 嵌套回一个新的 `sum` 子树：

![用 IntegerExpression 文法解析 "54+(2+ 89)" 生成的解析树](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec12-parse-tree.png)

### 遍历解析树

`ParseTree<NT>` 同样以非终结符枚举 `NT` 作为泛型参数，提供四个主要只读观察操作：

```ts
interface ParseTree<NT> {
  /** 该解析树节点对应的非终结符名称 */
  readonly name: NT;

  /** 按顺序排列的子节点数组（不包含被 @skip 跳过的子树） */
  readonly children: ReadonlyArray<ParseTree<NT>>;

  /** 该子树在原始输入字符串中所匹配的完整子串 */
  readonly text: string;

  /** 筛选出匹配特定非终结符产生式的子节点 */
  childrenByName(name: NT): ReadonlyArray<ParseTree<NT>>;
}
```

通常用递归函数遍历解析树，例如下面按缩进打印所有节点：

```ts
/**
 * Traverse a parse tree, indenting to make it easier to read.
 * @param node   parse tree to print.
 * @param indent indentation to use.
 */
function printNodes(node: ParseTree<IntegerGrammar>, indent: string): void {
    console.log(indent + node.name + ":" + node.text);
    for (const child of node.children) {
        printNodes(child, indent + "  ");
    }
}
```

在 `"54+(2+ 89)"` 的解析树上运行 `printNodes` 输出如下：

```text
Expr:54+(2+ 89)
  Sum:54+(2+ 89)
    Primary:54
      Constant:54
    Primary:(2+ 89)
      Sum:2+ 89
        Primary:2
          Constant:2
        Primary:89
          Constant:89
```

::: example 阅读练习：理解 `ParserLib` 解析树与快照图
**练习 1（`ParserLib` 解析树性质判断）**：
对照上面 `"54+(2+ 89)"` 的解析树和 `printNodes` 输出，判断哪些陈述正确：
1. 树的根节点对应文法的根非终结符。 -> **真**
2. 树的每个内部节点都由文法中的一个非终结符命名。 -> **真**
3. 终结符（如 `'+'`、`'('`）没有可被 `children` 获取的独立子节点。 -> **真**（`children` 仅包含非终结符子树，字面终结符保留在父节点的 `text` 中）
4. 只有含递归产生式的文法才能生成解析树。 -> **假**（非递归文法同样生成解析树）
5. 一个节点的直接子节点必须对应其产生式右侧提到的非终结符。 -> **真**
6. `@skip N` 意味着被跳过的非终结符 `N` 绝不会出现在 `@skip` 块内规则节点的 `children` 中。 -> **真**

---

**练习 2（`ParseTree` 的内存快照图）**：
下面两张图分别展示了 `"2+ 89"` 对应的解析树局部，以及最左侧分支（`sum` → `primary` → `constant`）在 TypeScript 运行时的内存快照图：

![ParseTree 中 "2+ 89" 子树左侧分支示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec12-parse-tree-subtree.png)

![ParseTree 运行时对象结构的快照图填空（A、B、C 三处）](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec12-parse-tree-snapshot.png)

**解答与解析**：
- **位置 A**：**`Primary`**（紫色 `ParseTree` 节点的 `name` 为枚举值 `IntegerGrammar.Primary`）。
- **位置 B**：**`"2"`**（绿色 `Constant` 节点匹配的原字符串文本为 `"2"`）。
- **位置 C**：**`ReadonlyArray<ParseTree<IntegerGrammar>>`**（`children` 属性的静态/对象数组类型）。
:::

### 构造抽象语法树（AST）

拿到 `ParseTree` 后，我们需要把它转换为更干净的**递归数据类型**——**抽象语法树（Abstract Syntax Tree, AST）**：

```text
IntegerExpression = Constant(n: number)
                  + Plus(left: IntegerExpression, right: IntegerExpression)
```

`IntegerExpression` 只保留真正重要的语义信息（数值与运算分组结构），丢弃括号、前导零和空格等具体字符细节。与之相对，`ParserLib` 生成的 `ParseTree` 被称为**具体语法树（Concrete Syntax Tree）**：字符串 `2+2`、`((2)+(2))` 和 `0002+0002` 会产生三棵截然不同的具体语法树，但转换为 AST 后都是同一个抽象值 `Plus(Constant(2), Constant(2))`。

下面编写递归函数 `makeAbstractSyntaxTree` 将 `ParseTree<IntegerGrammar>` 转换为 `IntegerExpression`：

```ts
/**
 * Convert a parse tree into an abstract syntax tree.
 *
 * @param parseTree constructed according to the IntegerExpression grammar
 * @returns abstract syntax tree corresponding to parseTree
 */
function makeAbstractSyntaxTree(parseTree: ParseTree<IntegerGrammar>): IntegerExpression {
    if (parseTree.name === IntegerGrammar.Expr) {
        // expr ::= sum;
        return makeAbstractSyntaxTree(parseTree.children[0] ?? assert.fail('missing child'));

    } else if (parseTree.name === IntegerGrammar.Sum) {
        // sum ::= primary ('+' primary)*;
        const children = parseTree.childrenByName(IntegerGrammar.Primary);
        const subexprs = children.map(makeAbstractSyntaxTree);
        const expression: IntegerExpression = subexprs.reduce((result, subexpr) => new Plus(result, subexpr));
        return expression;

    } else if (parseTree.name === IntegerGrammar.Primary) {
        // primary ::= constant | '(' sum ')';
        const child: ParseTree<IntegerGrammar> = parseTree.children[0] ?? assert.fail('missing child');
        switch (child.name) {
        case IntegerGrammar.Constant:
            return makeAbstractSyntaxTree(child);
        case IntegerGrammar.Sum:
            return makeAbstractSyntaxTree(child);
        default:
            assert.fail(`Primary node unexpected child ${IntegerGrammar[child.name]}`);
        }

    } else if (parseTree.name === IntegerGrammar.Constant) {
        // constant ::= [0-9]+;
        const n: number = parseInt(parseTree.text);
        return new Constant(n);

    } else {
        assert.fail(`cannot make AST for ${IntegerGrammar[parseTree.name]} node`);
    }
}
```

几点工程要点：

- 函数结构严格镜像文法规则（逐一处理 `Expr`、`Sum`、`Primary`、`Constant`；无需处理 `Whitespace`，因为 `@skip` 子树不会出现在 `children` 中，但要记住跳过空白依然会出现在父节点的 `text` 字段里）；
- `Sum` 分支利用 `map` 与 `reduce` 把任意 $n$ 元加法子节点列表左结合地折叠为二元 `Plus` 节点；
- `Primary` 分支使用 `switch` 并在每个 `case` 中立即 `return` 或报错，避免 `switch` 意外穿透（fallthrough）。

::: example 阅读练习：AST 转换追踪、文法调整与空白边界
**练习 1（字符串转 AST）**：
1. 输入 `"19+23+18"` 经过上述 `makeAbstractSyntaxTree` 后生成哪棵 AST？
   - **`Plus(Plus(Constant(19), Constant(23)), Constant(18))`**（`Array.reduce` 从左向右折叠，先组合前两项再组合第三项）。
2. 下列哪些输入字符串会生成 `Plus(Plus(Constant(1), Constant(2)), Plus(Constant(3), Constant(4)))`？
   - **`"(1+2)+(3+4)"`**：**是**（两个括号各自生成左、右子树）。
   - `"1+2+3+4"`：否（左结合折叠为 `Plus(Plus(Plus(1, 2), 3), 4)`）。
   - `"(1+2)+3+4"`：否（根部 `Sum` 有三个 `Primary` 子节点，仍折叠为 `Plus(Plus(Plus(1, 2), 3), 4)`）。
   - **`"(((1+2)))+(3+4)"`**：**是**（多层括号在转换为 AST 时都会被剥离）。

---

**练习 2（二元解析树 vs. N 元 AST）**：
1. 若想让文法中的 `Sum` 节点本身最多只有两个子节点（无需 `reduce` 折叠 $n$ 个子节点），同时仍匹配任意多项加法，应把 `sum` 改写为：
   - **`sum ::= primary | primary '+' sum`**（右递归且无左递归；`sum ::= sum '+' sum` 存在左递归且无法匹配单个 `primary`）。
2. 若保持 `Sum` 为 $n$ 元，而将 AST 中的 `Plus` 改为 $n$ 元节点，数据类型定义应写为：
   - **`IntegerExpression = Constant(n: number) + Plus(operands: Array<IntegerExpression>)`**。

---

**练习 3（非终结符枚举）**：
给定如下日期文法：
```text
@skip spaces {
  date ::= monthname day ',' year | day '/' monthnum '/' year ;
}
monthname ::= 'January' | 'February' ;
monthnum ::= [0-9]+ ;
day ::= [0-9]+ ;
year ::= [0-9]+ ;
spaces ::= ' '+ ;
```
传入 `compile()` 的 `enum DateGrammar` 中必须包含哪些值？
- **`Date`、`Day`、`MonthName`、`MonthNum`、`Year`、`Spaces`**（必须且只需包含文法中定义的所有非终结符名称）。

---

**练习 4（把逗号分隔整数列表的解析树转为数组）**：
```text
@skip spaces {
  list ::= int (',' list)? ;
}
int ::= '-'? [0-9]+ ;
spaces ::= ' '+ ;
```
```ts
enum ListGrammar { List, Int, Spaces }
function makeList(parseTree: ParseTree<ListGrammar>): Array<number> {
    switch (parseTree.name) {
    case ListGrammar.List:
        let list: Array<number> = [];
        const intChild: ParseTree<ListGrammar> | undefined = parseTree.children[0];
        const listChild: ParseTree<ListGrammar> | undefined = parseTree.children[1];
        assert(intChild);
        list.push(parseInt(▶▶A◀◀));
        if (▶▶B◀◀) {
            list = list.concat(▶▶C◀◀);
        }
        return list;
    default:
        throw new Error("should never get here");
    }
}
```
三个空位应分别填写：
- `▶▶A◀◀`：**`intChild.text`**
- `▶▶B◀◀`：**`listChild`**（或 `listChild !== undefined`）
- `▶▶C◀◀`：**`makeList(listChild)`**

---

**练习 5（`@skip` 对 `node.text` 的微妙影响）**：
```ts
enum SemesterGrammar { Semester, Season, Year, Spaces }
enum Season { Fall, Spring, Winter, Summer }

function convertToSeason(node: ParseTree<SemesterGrammar>): Season {
  assert.equal(node.name, SemesterGrammar.Season);
  return ▶▶A◀◀ ? Season.Fall : Season.Spring;
}
```
1. 当 `season ::= 'Fall' | 'Spring' ;` **位于 `@skip spaces { ... }` 内部**时，`▶▶A◀◀` 最简正确写法是什么？
   - **`node.text.trim() === "Fall"`**：因为 `season` 位于 `@skip` 块内，分隔 `season` 与 `year` 的空格可能被 `season` 规则尾部的隐式 `spaces*` 吞并，导致 `node.text` 为 `"Fall "`，直接 `=== "Fall"` 会出错！
2. 当 `season ::= 'Fall' | 'Spring' ;` **移出 `@skip spaces { ... }` 外部**时，`▶▶A◀◀` 最简正确写法是什么？
   - **`node.text === "Fall"`**：此时 `season` 自身绝不会吸收任何空格，`node.text` 必然严格等于 `"Fall"` 或 `"Spring"`。
:::

### 错误处理与 `ParserLib` 的限制

使用 `ParserLib` 进行解析时，常见的两类错误都通过抛出 `ParseError` 来报告：

- 若文法本身存在语法错误，`compile()` 会抛出 `ParseError`；
- 若输入字符串不符合文法规则（可能因为输入有误或文法写错），`parser.parse()` 会抛出 `ParseError`，并附带可能的出错位置信息。

`ParserLib` 生成的是**自顶向下递归下降解析器（top-down recursive descent parser）**，这种解析器有两个重要限制需要了解：

1. **左递归（Left recursion）**：当某个非终结符的定义把**自己本身放在最左侧第一个符号**时，递归下降解析器会陷入无限循环。例如：

   ```text
   sum ::= number | sum '+' number ;
   number ::= [0-9]+ ;
   ```

   试图匹配 `sum '+' number` 时，第一步就必须立刻再次尝试匹配 `sum`，导致解析器不消耗任何输入字符就不断递归调用自身。哪怕通过另一个非终结符间接左递归也不行：

   ```text
   sum ::= number | thing number ;
   thing ::= sum '+' ;
   number ::= [0-9]+ ;
   ```

   遇到左递归文法，`ParserLib` 会在解析时报错并列出违规非终结符。消除左递归最简单的方法是用重复运算符 `*` 改写为迭代形式：

   ```text
   sum ::= (number '+')* number ;
   number ::= [0-9]+ ;
   ```

2. **贪婪匹配（Greediness）**：`ParserLib` 解析器在每一步都会尽可能贪婪地吞并能匹配当前规则的最长前缀。例如：

   ```text
   g ::= ab threeb ;
   ab ::= 'a'* 'b'* ;
   threeb ::= 'bbb' ;
   ```

   虽然 `'aaaabbb'` 显然属于该语言，但贪婪的 `ab` 会把后面的 `'bbb'` 全部提前吃光，导致轮到 `threeb` 时无字符可读而解析失败。与左递归不同，贪婪性是这类解析器的底层机制限制，编写文法时应避免前缀规则过度吞并后续定界符。

## 总结与三大软件目标

机器可处理的文本语言在计算机科学中无处不在：文法是描述这类语言最核心的形式化工具，而正则表达式则是无需递归即可表达的正则文法子集；在工程中通过解析器生成器得到 `ParseTree` 并进一步转为抽象语法树，可以与 [Lec 19 领域特定语言](./lec19.md) 等后续内容自然衔接。

对照软件构造的三大核心目标：

- **避免 Bug（Safe from bugs）**：文法与正则表达式是字符串与流的声明式规格，直接交由库和解析器生成器执行，比手写状态机与字符串切片代码更简洁可靠、更不容易出错。
- **易于理解（Easy to understand）**：文法以结构化的非终结符层次清晰刻画了序列形态，远比手写解析代码易懂；相比之下，压缩到一行的正则表达式虽然短小精悍，却容易因为失去语义命名而晦涩难读。
- **便于修改（Ready for change）**：修改文法通常只需调整几条清晰的产生式规则；而修改复杂的正则表达式则往往像破解密码一样困难且脆弱。
