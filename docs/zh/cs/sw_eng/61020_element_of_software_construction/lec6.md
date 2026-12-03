---
title: 抽象数据类型
type: lecture
lecture: 6
tags: [抽象数据类型, 表示独立性, 封装, 模块化, 软件测试]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/06-abstract-data-types/'
---
# Lec 6 抽象数据类型（Abstract Data Types）

## TL;DR

- 抽象数据类型（ADT）完全由其对外暴露的操作集及行为规格定义，而不是由内部字段、类或特定数据结构定义。
- ADT 操作按职责分为创建者（creator）、生成者（producer）、观察者（observer）和修改者（mutator）；操作集应保持简单、连贯、完备且领域聚焦。
- 表示独立性（representation independence）使实现者能够在不修改任何客户端代码的前提下替换内部表示，前提是客户端仅依赖操作规格。
- 测试 ADT 必须组合使用创建者、生成者、修改者与观察者，并依据抽象状态与操作历史划分输入空间，绝不能依赖内部表示或未定义的操作（如默认 `===` / `toString()`）。

## 学习目标与核心主题

本讲聚焦软件工程中两项密切相关的核心概念：

- **抽象数据类型（Abstract data types, ADT）**
- **表示独立性（Representation independence）**

数据抽象使程序对数据结构的使用方式与数据结构底层的具体存储形式彻底分离，从而防范软件开发中最危险的错误之一——**客户端对类型的内部表示做出隐含假设**。下面我们将系统探讨抽象的工程含义、ADT 操作的分类、良好 ADT 的设计原则、表示独立性以及 ADT 的系统化测试策略。

## 抽象的含义

抽象数据类型是软件工程一条通用基本原则的体现。在不同语境下，人们常用以下几个相近但侧重点略有不同的术语描述它：

- **抽象（Abstraction）**：用更简单、更高层次的概念省略或隐藏底层细节。
- **模块化（Modularity）**：将系统划分为若干组件或模块，使每个模块都能独立于系统其余部分进行设计、实现、测试、推理和复用。
- **封装（Encapsulation）**：在模块周围筑起一道防护墙，让模块自己对内部行为负责，确保系统其他部分的 bug 不会破坏其内部完整性。
- **信息隐藏（Information hiding）**：向系统其余部分隐藏模块的实现细节，以便日后修改这些细节时无需波及外部代码。
- **关注点分离（Separation of concerns）**：将某项功能或“关注点”集中归属为单一模块的职责，而不是分散到多个模块中。

这些理念的共同目标，正是支撑优质软件的三大核心性质：**避免错误（Safe from bugs）**、**易于理解（Easy to understand）** 和 **便于修改（Ready for change）**。事实上，我们在前面讨论函数与规格时已经见过这些原则的雏形：

- **抽象**：规格本身就是一种抽象——客户端只需理解前置条件与后置条件即可使用函数，无需了解函数体内部的完整行为。
- **模块化**：单元测试与规格把函数塑造成可独立验证和复用的模块。
- **封装**：函数的局部变量是封装的，只有函数本身能读写；相反，全局变量或带有外部别名的可变对象局部变量则会威胁封装。
- **信息隐藏**：规格借助信息隐藏为实现者保留算法与实现选择自由。
- **关注点分离**：优秀的[函数规格应当是连贯的](./lec5.md#1-规格应当是连贯的coherent)，只承担单一职责。

从本讲开始，我们将抽象的视角从**函数**拓展到**数据**，不过依然会借助函数及其规格来刻画数据抽象。

### 用户自定义类型

早期的编程语言只提供内建类型（如整数、布尔值、字符串）和内建函数（如输入输出），程序员只能自定义函数并用它们搭出大型程序。

软件发展史上的一项重大飞跃是**抽象类型（abstract types）**——允许编程语言支持用户自定义类型。这一思想凝聚了多位先驱的贡献：发明 [Simula](https://en.wikipedia.org/wiki/Simula) 语言的 Dahl、提出许多抽象类型形式化推理技术的 Hoare，以及提出“信息隐藏（information hiding）”并主张围绕模块所封装的“秘密”组织程序结构的 Parnas。在 MIT，Barbara Liskov 与 John Guttag 在抽象类型的规格定义和语言支持方面做出了奠基性工作，并开设了演化为今天 6.102 的原始课程；Barbara Liskov 也因在抽象类型领域的开创性贡献获得了图灵奖。

数据抽象的核心洞见在于：**一个类型的本质由可以对它执行的操作来刻画**。数字是可以相加和相乘的东西；字符串是可以拼接和取子串的东西；布尔值是可以求反的东西。虽说早期语言也有[记录类型（record type）](https://web.mit.edu/6.102/www/sp26/tools/typescript/#^record_type)（例如包含 `day`、`month`、`year` 整数字段的 `date`），但抽象类型的革命性在于将注意力聚焦于**操作**——使用者无需关心值在内存中如何存储，正如程序员可以忽略编译器如何以二进制存储整数一样。唯一重要的就是操作。

::: example 阅读练习：Abstract data types
考察一个抽象数据类型 `Bool`，它拥有如下操作：

```text
true  : Bool
false : Bool
and   : Bool × Bool → Bool
or    : Bool × Bool → Bool
not   : Bool → Bool
```

其中前两个操作构造该类型的两个值，后三个操作具有标准的逻辑与、逻辑或和逻辑非语义。下列哪些表示方式可以实现 `Bool` 并依然满足所有操作规格？（多选）

1. 用单个比特表示，`1` 代表 `true`，`0` 代表 `false` ✅
2. 用 `number` 值表示，`5` 代表 `true`，`8` 代表 `false` ✅
3. 用 `string` 对象引用表示，`"false"` 代表 `true`，`"true"` 代表 `false` ✅
4. 用 `number` 值表示，所有可能的值都代表 `true` ❌
5. 用大于 `1` 的 `number` 值表示，素数代表 `true`，合数代表 `false` ✅

- **答案**：**1、2、3、5**。
- **解析**：客户端无法直接窥探内部表示，只能通过 `true`、`false`、`and`、`or`、`not` 观察结果。只要表示空间中同时存在能映射到抽象值 `true` 和 `false` 的合法表示，且各个操作按照抽象语义正确返回对应表示即可。第 1、2、3 项各有明确映射（哪怕第 3 项故意用 `"false"` 编码 `true` 也不影响外部契约）；第 5 项把多个素数映射为 `true`、多个合数映射为 `false`，同样可行；唯独第 4 项无法区分 `true` 和 `false`，必定违反 `and` / `or` / `not` 的规格。
:::

## 类型与操作的分类

无论内建还是用户自定义类型，都可以分为**可变（mutable）**和**不可变（immutable）**两类：

- **可变类型**提供能够改变对象自身状态的操作——执行该操作后，同一对象上的其他观察操作会返回不同结果。例如 [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) 是可变的，调用 [`setMonth`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/setMonth) 后再调用 [`getMonth`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getMonth) 会得到新值。
- **不可变类型**的所有操作都只返回新值而不改变已有对象，例如 `string`。有时同一概念会以可变与不可变两种形式成对出现（如 `Array` 与 `ReadonlyArray`）。

抽象类型的操作分为以下四类：

::: definition ADT 操作的四类划分
1. **创建者（Creators）**：创建该类型的新对象。创建者可以接收其他类型的值作为参数，但**不能**接收正在构造的该类型自身的对象作为参数。创建者常实现为构造函数（如 `new Date()`），也可实现为静态方法或独立函数（如 `Array.of()`），后两者通常称为**工厂（factory）**。
2. **生成者（Producers）**：同样创建该类型的新对象，但需要**一个或多个该类型的已有对象**作为输入。例如 [`concat`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/concat)`: string × string → string` 接收两个字符串，生成代表它们拼接结果的新字符串。
3. **观察者（Observers）**：接收抽象类型的对象，返回**另一种类型**的值。有的观察者不接受额外参数（如 [`Map.size`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/size)`: Map<K, V> → number`），有的还接收其他类型参数（如 [`Map.get`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/get)`: Map<K, V> × K → V`）。
4. **修改者（Mutators）**：改变输入对象自身的值。例如 [`Array.push`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push)`: Array<T> × T → number` 向数组末尾追加元素并附带返回新长度。修改者常返回 `void` 或 `undefined` 以强调其副作用，但也并非绝对——例如 [`Set.add()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/add) 返回集合本身以便[链式调用（method chaining）](http://en.wikipedia.org/wiki/Method_chaining)。只要一个操作可能修改对象，无论返回什么类型，它都是修改者；**生成者和观察者绝不应该修改对象**。
:::

### 常见内建类型示例

- **[`number`](https://developer.mozilla.org/en-US/docs/Glossary/Number)**（不可变）：
  - 创建者：数字字面量 `0`, `1`, `2`, ...
  - 生成者：算术运算符 `+`, `-`, `*`, `/`, `**`
  - 观察者：比较运算符 `===`, `!==`, `<`, `>`
  - 修改者：无（不可变）
- **[`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)**（可变）：
  - 创建者：`Array` 构造函数、`[item1, item2, ...]` 字面量、`Array.of`、`Array.from`
  - 生成者：`Array.concat`
  - 观察者：`length`、`[..]` 下标访问
  - 修改者：`push`、`pop`、`shift`、`unshift`、`reverse`、`sort`
- **[`string`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)**（不可变）：
  - 创建者：`"quoted text"` 字面量、`String.fromCharCode` 静态方法
  - 生成者：`concat`、`substring`、`toUpperCase`
  - 观察者：`length`
  - 修改者：无（不可变）

::: example 阅读练习：Operations（分类标准库操作）
注意实例方法（不带 `static` 关键字）有一个隐式的 `this` 参数。判断以下 JavaScript/TypeScript 标准库操作各自属于哪一类：

1. [`Number.parseInt()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/parseInt)：静态方法，签名 `(string, radix?) → number`。
   - **答案**：**创建者（creator）**。输入是 `string`（非 `number`），返回新建的 `number` 值。
2. [`Array.slice()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice)：实例方法，签名 `Array<T> × number × number → Array<T>`。
   - **答案**：**生成者（producer）**。接收隐式 `this: Array<T>`，不修改原数组，返回一个包含切片元素的新 `Array<T>`。
3. [`Array.shift()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/shift)：实例方法，移除并返回数组第一个元素。
   - **答案**：**修改者（mutator）**。尽管返回值是元素类型 `T | undefined` 而非 `void`，但它原地修改了数组本身。
4. [`String.toUpperCase()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toUpperCase)：实例方法，返回全大写的新字符串。
   - **答案**：**生成者（producer）**。接收隐式 `this: string` 并生成新 `string`，原字符串不变。
5. [`Set.has()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set/has)：实例方法，签名 `Set<T> × T → boolean`。
   - **答案**：**观察者（observer）**。接收 `Set<T>` 返回 `boolean`（不同类型），不修改集合。
6. [`Map.keys()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/keys)：实例方法，签名 `Map<K, V> → MapIterator<K>`。
   - **答案**：**观察者（observer）**。返回的是键的迭代器对象（不同于 `Map` 本身的类型），不修改 `Map`。
:::

## 抽象类型由其操作定义

这里的核心原则是：**抽象数据类型由其操作集定义**。类型 `T` 的操作集合及其各自规格，完全刻画了“什么是 `T`”。例如谈到 `Array` 类型时，我们指的并不是连续内存块、链表或哈希表等特定数据结构，而是指满足 `Array` 所有操作规格（`[..]` 索引、`length`、`push()` 等）的不透明值。抽象类型的值对客户端是**不透明的（opaque）**：除了通过公开操作之外，客户端无法探查内部存储的数据。

![数组 ADT 的公开操作与不透明内部表示](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20251018013640712.png)

将前面[规格防火墙](./lec4.md#为什么需要规格)的比喻进一步扩展，你可以把抽象类型的值想象成一层坚硬的外壳：它不仅隐藏单个函数的实现，还隐藏了**一组相互关联的操作**以及这些操作共享的**内部私有字段**。公开操作构成类型的**抽象（abstraction）**，对所有客户端可见；实现类的私有字段及辅助数据结构构成特定的**表示（representation）**，仅对实现者可见。

## 设计良好的抽象类型

设计 ADT 的关键在于挑选合适的操作并定义清晰行为，以下经验法则尤为实用：

1. **宁可用少量可强力组合的简单操作，也不要设计大量复杂操作。**
   每个操作都应目标明确、行为连贯，避免堆砌特殊情况。例如不应该给 `Set` 添加 `sum` 操作：它或许对数字集合方便，但字符串集合或嵌套集合怎么办？大量特例会让操作难以理解和使用。
2. **操作集应当足够完备（adequate）。**
   必须提供足够的操作以支持客户端常见的计算。一个很好的检验标准是：能否方便地提取抽象值的基本信息。如果 `string` 没有下标操作 `[i]`，客户端就无法获取各个字符；同样，`length` 虽然理论上可以通过不断尝试 `[i]` 直到返回 `undefined` 来间接求得，但那样既低效又别扭，因此应当提供。
3. **不要混用通用特性与领域特定特性。**
   类型既可以是通用的（如列表、集合、图），也可以是领域特定的（如街道地图、员工数据库、电话簿），但不应将两者混杂。例如表示扑克牌序列的 `Deck` 类型不应提供接受任意整数或字符串的通用 `add` 操作；反之，把 `dealCards` 这种特定领域操作塞进通用 `Array` 类型也毫无道理。

## 表示独立性

一个优秀的抽象数据类型必须具备**表示独立性（representation independence）**。

::: definition 表示独立性（Representation Independence）
**表示独立性**是指抽象类型的使用方式与它的内部表示（用于实现它的实际数据结构或字段）完全解耦，使得更改内部表示不会对抽象类型自身之外的任何客户端代码产生影响。例如 `Array` 的外部操作行为与它底层究竟是连续内存块、链表还是哈希表无关。
:::

只有当 ADT 的所有操作都用清晰的前置条件和后置条件完整定义时，实现者才能安全替换内部表示——此时客户端明确知道自己可以依赖什么，实现者也明确知道自己可以安全改动什么。

### 示例：用不同表示实现 `MyString`

来看一个简化版不可变字符串 ADT `MyString` 的公开规格：

```ts
/** MyString represents an immutable sequence of characters. */
class MyString {

    //////////////////// Example creator operation ///////////////
    /**
     * @param s
     * @returns MyString representing the sequence of characters in s
     */
    public constructor(s: string) { ... }

    //////////////////// Example observer operations ///////////////
    /**
     * @returns number of characters in this string
     */
    public length(): number { ... }

    /**
     * @param i character position (requires 0 <= i < string length)
     * @returns character at position i
     */
    public charAt(i: number): string { ... }

    //////////////////// Example producer operation ///////////////
    /**
     * Get the substring between start (inclusive) and end (exclusive).
     * @param start starting index
     * @param end ending index. Requires 0 <= start <= end <= string length.
     * @returns string consisting of charAt(start)...charAt(end-1)
     */
    public substring(start: number, end: number): MyString { ... }

    /////// no mutator operations (why not? because MyString is immutable)
}
```

这些公开操作和规格是客户端唯一被允许了解的信息。下面我们依次用两种截然不同的表示（常简称为 **rep**）来实现它：

#### 表示方案一：直接保存字符数组切片

每个字符用 16 位无符号整数（Unicode 码元）表示，借助 [`String.charCodeAt()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charCodeAt)、[`String.fromCharCode()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/fromCharCode) 与定长数组 [`Uint16Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Uint16Array) 实现：

```ts
private a: Uint16Array;

public constructor(s: string) {
    this.a = new Uint16Array(s.length);
    for (let i = 0; i < s.length; ++i) {
        this.a[i] = s.charCodeAt(i);
    }
}

public length(): number {
    return this.a.length;
}

public charAt(i: number): string {
    return String.fromCharCode(this.a[i]);
}

public substring(start: number, end: number): MyString {
    const that = new MyString("");      // make a temporarily-empty MyString object
    that.a = this.a.slice(start, end);  // ... and immediately replace its array
    return that;
}
```

> **思考**：为什么 `charAt` 和 `substring` 在代码里没有显式检查参数是否越界？因为 `MyString` 的规格在前置条件中已经要求 `0 <= i < length` 与 `0 <= start <= end <= length`；如果客户端违背前置条件，则属于客户端违约（底层 `[..]` 或 [`TypedArray.slice`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray/slice) 的行为也不再受保障）。

执行下面两行客户端代码时，内存快照如下图所示——`s` 和 `t` 各自持有独立的 `Uint16Array`：

```ts
const s = new MyString("true");
const t = s.substring(1, 3);
```

![方案一的快照图：s 与子串 t 各自拥有独立的 Uint16Array 数组](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec6-mystring1.svg)

#### 表示方案二：共享底层数组与起止偏移量

方案一每次 `substring` 都要拷贝一份新数组，错失了一个性能优化机会：由于 `MyString` 是**不可变类型**，子串完全可以共享原字符串的底层字符数组，只需记录起止区间 `[start, end)`（Node.js 的 V8 引擎对内置字符串就采用过[类似优化](https://chromium.googlesource.com/v8/v8.git/+/refs/tags/9.3.345.16/src/objects/string.h#786)）。于是我们将 rep 改为：

```ts
private a: Uint16Array;
private start: number;
private end: number;

public constructor(s: string) {
    this.a = new Uint16Array(s.length);
    for (let i = 0; i < s.length; ++i) {
        this.a[i] = s.charCodeAt(i);
    }
    this.start = 0;
    this.end = this.a.length;
}

public length(): number {
    return this.end - this.start;
}

public charAt(i: number): string {
    return String.fromCharCode(this.a[this.start + i]);
}

public substring(start: number, end: number): MyString {
    const that = new MyString(""); // make a temporarily-empty MyString object
    that.a = this.a;               // ... and immediately replace its instance variables
    that.start = this.start + start;
    that.end = this.start + end;
    return that;
}
```

（注意实现 `substring` 时写成 `that.end = this.start + end;`。）此时执行完全相同的客户端代码，内存结构截然不同——`s` 与 `t` 共享同一个 `Uint16Array`：

```ts
const s = new MyString("true");
const t = s.substring(1, 3);
```

![方案二的快照图：s 与子串 t 共享同一个底层 Uint16Array，仅 start 与 end 偏移量不同](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec6-mystring2.svg)

由于既有客户端只依赖公开方法规格，不依赖私有字段，我们可以无缝替换整个内部表示而无需检查或修改任何一行客户端代码——这就是**表示独立性**的威力。

::: example 阅读练习：表示独立性与代码部件分类（Representation 1–4）

1. **Representation 1（忘记加 `private` 导致的静态错误）**：
   最初 `Family` 类的 `people: Array<Person>` 忘记写 `private`（TypeScript 中成员默认 [`public`](https://www.typescriptlang.org/docs/handbook/2/classes.html#public)），`client1` 直接写了 `const baby = f.people[f.people.length - 1];`。后来 `Family` 将 `people` 从 `Array<Person>` 改为 `Set<Person>` 并重新实现 `getMembers()`：
   - **答案**：**`client1` 依赖了 `Family` 的内部表示，且该依赖会在重构后被捕获为静态错误**（`client1 depends on Family's representation, and the dependency would be caught as a static error`）。
   - **解析**：`Set<Person>` 上不存在 `.length` 属性，也不支持数字下标 `[..]` 索引，TypeScript 编译器会直接报静态类型错误。

2. **Representation 2（静默产生的运行时逻辑错误）**：
   同一背景，这次 `Family` 保留 `people: Array<Person>`（仅存核心家庭成员），并新增 `public others: Array<Person>`（存扩展家庭成员），修改 `getMembers()` 返回 `this.people.concat(this.others)`。而 `client2` 直接读取 `const familySize = f.people.length;`。
   - **答案**：**`client2` 依赖了 `Family` 的内部表示，该依赖不会被捕获，而是在运行时静默产生错误答案**（`client2 depends on Family's representation, and the dependency would not be caught but would produce a wrong answer at runtime`）。
   - **解析**：`f.people` 依然是 `Array<Person>`，类型完全兼容，程序既不会报静态错误也不会抛运行时异常，但算出的家庭人数漏掉了 `others`。

3. **Representation 3（遵守抽象边界的安全客户端）**：
   `Family` 同样将 `people` 从 `Array<Person>` 改为 `Set<Person>`，而 `client3` 写的是 `const anybody: Person = f.getMembers()[0];`。
   - **答案**：**`client3` 独立于 `Family` 的内部表示，因此仍能正确工作**（`client3 is independent of Family's representation, so it keeps working correctly`）。
   - **解析**：`client3` 只调用了公开方法 `getMembers()`，而该方法前后都遵守“返回包含全部家庭成员的数组”这一规格契约。

4. **Representation 4（区分 ADT 的规格、表示与实现）**：
   判断 `Family` 类中各部分分别属于**规格（specification）**、**表示（representation）**还是**实现（implementation）**：
   1. `/** Represents a family that lives in a household together. ... */` → **specification**（类型级规格注释）
   2. `class Family {` → **specification**（向客户端声明该公开 ADT 的类型名称）
   3. `// the people in the family, sorted from oldest to youngest, with no duplicates.` → **representation**（关于私有字段组织方式与不变式的表示注释）
   4. `private people: Array<Person>;` → **representation**（私有数据表示字段）
   5. `/** @returns an array containing all the members of the family, with no duplicates. */` → **specification**（方法规格注释）
   6. `public getMembers(): Array<Person> {` → **specification**（公开方法签名）
   7. `return this.people;` → **implementation**（方法体具体实现）
:::

## 在 TypeScript 中实现 ADT 的方式

下表总结了抽象概念与 TypeScript 语言特性之间的对应关系（其中接口、枚举与常量工厂将在后续 [Lec 8 用接口、泛型、枚举与函数定义 ADT](./lec8.md) 深入展开）：

| ADT 概念 | TypeScript 中的实现方式 | 示例 |
| --- | --- | --- |
| 抽象数据类型（Abstract data type） | 类（Class） | [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) |
| | 接口 + 实现类（Interface + class(es)）¹ | [`ArrayLike`](https://typhonjs-typedoc.github.io/ts-lib-docs/2023/esm/interfaces/ArrayLike.html) 与 [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) |
| | 枚举（Enum）² | [`PenColor`](https://web.mit.edu/6.102/www/sp26/psets/ps0/doc/enums/turtle.PenColor.html) |
| 创建者操作（Creator operation） | 构造函数（Constructor） | [`Array()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Array) |
| | 静态/工厂方法（Static/factory method） | [`Array.of()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/of) |
| | 公开常量（Constant）³ | [`Number.POSITIVE_INFINITY`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/POSITIVE_INFINITY) |
| 观察者操作（Observer operation） | 实例方法（Instance method） | [`String.charAt()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charAt) |
| | 静态方法（Static method） | [`Object.entries()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries) |
| 生成者操作（Producer operation） | 实例方法（Instance method） | [`String.trim()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim) |
| | 静态方法（Static method） | [`Math.floor()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/floor) |
| 修改者操作（Mutator operation） | 实例方法（Instance method） | [`Array.push()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) |
| | 静态方法（Static method） | [`Object.assign()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) |
| 内部表示（Representation） | `private` 字段 | 类内部私有实例变量 |

> **说明**：
> 1. 接口 + 类会在 [Lec 8](./lec8.md) 详细讨论；
> 2. 枚举（[`enum`](https://web.mit.edu/6.102/www/sp26/tools/typescript/#enumerations)）非常适合只有少数固定取值的小型 ADT（如星期几）；
> 3. 用常量对象充当创建者常见于不可变类型：最简单或“空”的值直接暴露为公共常量，其余更复杂的值再由生成者基于该常量逐步构造。

## 测试抽象数据类型

为 ADT 编写测试套件时，我们需要为它的每个操作设计测试，但**这些测试不可避免地要相互配合**：检验创建者、生成者和修改者的唯一方法是在结果对象上调用观察者；反之，测试观察者的唯一方法也是先用创建者或生成者造出对象。

针对前文 `MyString` 的四个操作，可以按输入空间划分如下（合并重复子域后）：

```ts
// testing strategy for each operation of MyString:
//
// constructor, length(), charAt(), substring():
//    partition on string length: 0, 1, >1
// length(), charAt(), substring():
//    partition on this: produced by constructor, produced by substring()
// charAt():
//    partition on i=0, 0<i<len-1, i=len-1
// substring():
//    partition on start=0, 0<start<len, start=len
//    partition on end=0, 0<end<len, end=len
//    partition on end-start: 0, >0
```

注意：**不能**用 `assert.strictEqual` 或 `assert.deepStrictEqual` 直接比较两个 `MyString` 对象，因为 `MyString` 的规格尚未定义相等性操作（相等性将在 [Lec 9 相等性](./lec9.md) 专门讨论）。当前只能使用已定义的四个操作编写一组紧凑但覆盖全部子域的测试：

```ts
it('should work for n-character string', () => {
    const s = new MyString('yes');
    assert.strictEqual(s.length(), 3);
    assert.strictEqual(s.charAt(0), 'y');
    assert.strictEqual(s.charAt(1), 'e');
    assert.strictEqual(s.charAt(2), 's');
});

it('should work for 1-character string', () => {
    const s = new MyString('L');
    assert.strictEqual(s.length(), 1);
    assert.strictEqual(s.charAt(0), 'L');
});

it('should work for empty string', () => {
    const s = new MyString('');
    assert.strictEqual(s.length(), 0);
    const t = s.substring(0, 0);
    assert.strictEqual(t.length(), 0);
});

it('should work for substring() of middle of string', () => {
    const s = new MyString('hello').substring(1, 2);
    assert.strictEqual(s.length(), 1);
    assert.strictEqual(s.charAt(0), 'e');
});

it('should work for substring() of whole string', () => {
    const s = new MyString('bye').substring(0, 3);
    assert.strictEqual(s.length(), 3);
    assert.strictEqual(s.charAt(0), 'b');
    assert.strictEqual(s.charAt(1), 'y');
    assert.strictEqual(s.charAt(2), 'e');
});

it('should work for substring() of empty string returned by substring()', () => {
    const s = new MyString('again').substring(1, 1).substring(0, 0);
    assert.strictEqual(s.length(), 0);
});
```

::: example 阅读练习：ADT 测试划分、单元测试粒度与相等性陷阱

1. **Partition covering（测试用例与子域覆盖匹配）**：
   - **哪些测试用例覆盖了 “`charAt()` with string length = 1”？**
     - **答案**：`should work for 1-character string` 与 `should work for substring() of middle of string`（后者得到单字符子串 `'e'` 后调用了 `charAt(0)`）。
   - **哪些测试用例覆盖了 “`substring()` of string produced by `substring()`”？**
     - **答案**：`should work for substring() of empty string returned by substring()`（连续两次调用 `substring`）。
   - **哪些测试用例覆盖了 “constructor returns string length > 1”？**
     - **答案**：`should work for n-character string`（`'yes'`）、`should work for substring() of middle of string`（`'hello'`）、`should work for substring() of whole string`（`'bye'`）、`should work for substring() of empty string returned by substring()`（`'again'`）。

2. **Unit testing an ADT（`should work for n-character string` 测试了哪些“单元”）**：
   - **答案**：**`constructor` 操作、`length` 操作、`charAt` 操作**。
   - **解析**：该测试依次调用了构造器、`length()` 和 `charAt()`，并未调用 `substring()`；而 `assert.strictEqual` 是测试框架断言工具，不是待测 ADT 的操作单元。

3. **Why not just use equality?（为什么不能直接判等）**：
   Louis Reasoner 试图把测试改写为：
   ```ts
   assert.strictEqual(new MyString('bye').substring(0, 3), new MyString('bye'));
   ```
   结果测试失败；改用 `===`、`==` 依然失败；再改写为 `assert(new MyString('bye').substring(0, 3).toString() === 'bye')` 还是失败！
   - **第一问**：`assert.strictEqual()` 底层使用什么比较？
     - **答案**：**`Object.is()`**（Node.js `assert.strictEqual` 使用 `Object.is()`；对对象而言与 `===` 一样比较引用身份，仅对 `NaN` 和 `+0`/`-0` 有细微差别）。
   - **第二问**：`==`、`===`、`Object.is()` 是否会自动调用 `toString()` 把两个 `MyString` 对象转成 `string`？
     - **答案**：**不会发生任何此类自动转换（`none of these automatic conversions happen`）**。两个不同对象实例即使内容相同，引用也不相等。
   - **第三问**：为什么 `toString()` 版本也失效了？Alyssa 指出根本原因是什么？（多选）
     - **答案**：**相等性（equality）本身就是一个 ADT 操作，正如 `charAt()` 和 `length()` 一样**；**`toString()` 也是一个 ADT 操作，正如 `charAt()` 和 `length()` 一样**。因为 `MyString` 规格中根本没有定义这两个操作，测试不能假定它们的存在或语义。

4. **Partitions for a mutable ADT（可变 ADT 的黑盒划分边界）**：
   假设实现可变版 `MutableMyString`（增加 `reverse(): void` 修改者，且只能用非共享的简单数组 `private a: Uint16Array` 表示——思考：为什么不能再共享数组？因为原地 `reverse()` 会污染所有子串别名！）。在为 `substring(start, end): MutableMyString` 设计划分时，下列哪些项适合写入测试划分？（多选）
   - 选项：
     1. `whether start <= end`
     2. `whether this is the empty string`
     3. `whether this is the result of taking a substring`
     4. `whether this is the result of being reverse'd`
     5. `whether start <= a.length`
     6. `whether end <= a.length`
   - **答案**：**2、3、4**。
   - **解析**：划分必须基于规格中对客户端可见的**抽象状态与操作历史**（`this` 是否为空、是否由 `substring` 产生、是否被 `reverse()` 修改过）；`start <= end` 是前置条件，不在合法输入划分范围内；`a` 是私有表示字段，黑盒划分绝不能引用 `a.length`！
:::

## ADT 如何支撑软件质量

总结本讲核心要点：

- 抽象数据类型由它支持的操作及规格来刻画；
- 操作可分为创建者（creator）、生成者（producer）、观察者（observer）和修改者（mutator）四类；
- 良好的 ADT 应当具备**简单、连贯、完备**以及**表示独立（representation independent）**等特质；
- 测试 ADT 时需要为每个操作生成测试，但必须将创建、生成、修改和观察操作组合在同一条测试路径中协同验证。

这些思想与优质软件的三大核心性质一一对应：

- **避免错误（Safe from bugs）**：良好的 ADT 为数据类型建立了明确契约，让客户端清楚可依赖的行为边界，同时给予实现者受控的实现自由。
- **易于理解（Easy to understand）**：良好的 ADT 将复杂实现藏在一组简洁的操作之后，使用者只需理解操作语义而不必深究底层实现。
- **便于修改（Ready for change）**：表示独立性使 ADT 的内部数据结构可以随时演化与优化，而无需修改任何客户端代码。

::: insight
设计 ADT 的关键不是把现有字段包进一个类，而是缩小客户端能够表达的操作集合。操作越贴近领域不变量，错误状态越难构造；如果客户端仍需读取内部字段再自行拼装业务行为，抽象边界实际上还没有建立。
:::
