---
title: TypeScript 基础
type: lecture
lecture: 0
tags: [TypeScript]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/tools/typescript/'
---
# Lec 0 TypeScript 基础

## TL;DR

- 快照图用栈帧、堆对象、双线边框（不可变值）和双线箭头（不可重赋值引用）可视化程序运行时状态，区分变量重赋值与值本身被修改。
- TypeScript 提供 `Array<T>`、`Map<K, V>` 与 `Set<T>` 等泛型集合，通过 `for...of` 安全遍历，且空集合在条件判断中始终为真值（truthy）。
- 优先使用 `const` 与类型推断，避免 `var` 带来的函数级作用域陷阱；对象字面量与 `enum` 分别支撑轻量记录返回和类型安全的有限集合。
- 依托 MDN、Node.js 与 TypeScript Handbook 的 API 文档及规格说明，结合 VS Code、`tsc`、Node.js 和 `npm` 工具链进行渐进式开发与实验。

## 学习目标与入门准备

本讲旨在建立后续软件构造课程所需的 TypeScript 编程基础：

- 掌握基础 JavaScript 与 TypeScript 的语法与语义。
- 完成从编写 Python 到编写 TypeScript 的思维与工具链切换。

如果是在官方课程环境中学习，可以先在 Visual Studio Code 的 Praxis Tutor 中完成前两个练习分类：**Basic TypeScript** 与 **Numbers & Strings**（环境配置可参考 [Getting Started: Praxis Tutor](https://web.mit.edu/6.102/www/sp26/tools/getting-started/#praxis-tutor)）。建议将侧边栏的 Praxis Tutor 面板适当拉宽（拖动资源管理器右边缘分隔条），并折叠其他标签页以获得更大的操作空间；练习完成后，对应分类旁边会显示绿色的完成标记。

## 运行时快照图

为了分析程序运行时的微妙问题，画出当前正在发生的事情非常有帮助。**快照图（Snapshot diagram）**用于表示程序在运行时的内部状态：包括**栈（stack）**（正在执行的方法及其局部变量）以及**堆（heap）**（当前存在的对象）。

在 6.102 中使用快照图主要有三个原因：

- **借助图形高效沟通**：在课堂讨论或团队会议中，用图片而非纯文字对齐对程序状态的理解。
- **阐明核心语义概念**：直观区分不可变值（immutable values）与不可重赋值引用（unreassignable references）、指针别名（pointer aliasing）、栈与堆、抽象与具体表示等。
- **为后续设计符号铺垫**：快照图能够自然推广到后续课程中更丰富的设计表示法，例如 6.104（原 6.170）中的对象模型（object models）。 

尽管本课程的示例使用 TypeScript，快照图的符号体系可以应用于任何现代编程语言，例如 Python、Java、C++ 和 Ruby。

### 基本值与对象节点

最简单的快照图只包含变量名以及一条指向变量值的箭头：

```ts
let n: number = 1;
let x: number = 3.5;
```

![基本数值变量 n 和 x 在快照图中的箭头指向表示](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/Screenshot%202025-08-19%20at%2006.08.35.png)

当我们希望展示值的类型或更多内部结构细节时，可以用标有类型名称的圆角框（或圆圈）将值框起来：

```ts
let val: BigInt = BigInt("1234567890");
```

![带有 BigInt 类型标签的对象值在快照图中的表示](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819060909051.png)

快照图语法设计的初衷是保持**灵活性**，不必每次都画出全部细节，这样我们就能画出简洁的图，聚焦于当前要讨论的程序状态侧面。例如，下面几种画法都可以合理地在快照图中展示字符串变量 `s`：

```ts
let s: string = "hello";
```

![字符串变量 s 在不同细节层级下的快照图画法](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819061210904.png)

我们在不同语境下会选用不同画法：有时关心字符串的具体字符值，有时则不关心；有时需要强调字符串是一个对象值，有时这一点则无关紧要。

当需要展示对象值的更多内部细节时，我们会在对象圆圈内部写出字段（field）名称，并由字段引出箭头指向对应的值；若需更详细地表达，还可以在字段上标出其声明类型：

```ts
let pt: Point = new Point(5, -3);
```

![Point 对象内部字段 x 和 y 及其声明类型的快照图画法](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-fields.svg)

## 可变值与不可重赋值引用

快照图为我们提供了一种直观区分**修改变量**与**修改值**的可视化手段：

- 当你对一个变量或字段赋值时，改变的是**变量箭头的指向**——你可以让它指向一个不同的值。
- 当你修改一个可变对象（例如数组）的内容时，改变的是**该值自身内部的引用关系**。

### 变量重赋值与不可变值

例如，假设有一个字符串变量 `s`，我们可以将它从 `"a"` 重新赋值为 `"ab"`：

```ts
let s: string = "a";
s = s + "b";
```

![字符串变量 s 从 "a" 重新赋值为 "ab" 的快照图过程](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819061627757.png)

`string` 是**不可变类型（immutable type）**的典型例子：一旦创建，它的值就永远不能被改变。不可变性是本课程的核心设计原则之一，后续课程会深入讨论。

在快照图中，当需要强调某个对象（例如字符串）的不可变性时，我们会用**双线边框**来绘制该对象，如上图所示。

### 可变值

相对地，数组（`Array`）是**可变对象（mutable object）**，它提供的方法会直接原地修改对象的值：

```ts
let arr: Array<string> = ["a"];
arr.push("b");
```

![可变数组 arr 通过 push 修改内部元素引用的快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819061929049.png)

可变性与不可变性之间的差异，在后续编写“避免出错（safe from bugs）”的代码时将发挥关键作用。

### 不可重赋值引用

TypeScript 还提供了针对引用的“不可变性”：变量只能被赋值一次，之后绝不能重新赋值。要声明不可重赋值的引用，使用 `const` 关键字：

```ts
const n: number = 5;
```

在这段代码中，`n` 永远不能被重新赋值；它在整个生命周期内都将指向值 `5`。如果 TypeScript 编译器无法确信你的 `const` 变量在运行时只会被赋值一次，就会在编译期报错。因此，`const` 为不可重赋值引用提供了静态检查保障。

![用双线箭头表示不可重赋值的 const 变量 n](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-final-variable.svg)

在快照图中，当需要关注“是否可重赋值”时，我们用**双线箭头**表示不可重赋值的引用。下图展示了一个对象，其 `id` 字段不可重赋值（不能再指向别的数字），而 `age` 字段则可以修改指向：

![对象中不可重赋值字段 id（双线箭头）与可重赋值字段 age（单线箭头）的快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-final-and-reassignable-fields.svg)

注意，完全可以存在一个**指向可变值的不可重赋值引用**：即使变量始终指向同一个对象，该对象内部的值依然可以被修改：

```ts
const arr: Array<string> = ["a"];
arr.push("b");
```

![const 不可重赋值引用指向可变数组并调用 push 修改元素](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20250819062411431.png)

同样，也可以存在一个**指向不可变值的可重赋值引用**：变量的值之所以看似“变化”，是因为变量被重新指向了另一个新对象：

```ts
let s: string = "a";
s = "ab";
```

![可重赋值变量 s（单线箭头）从不可变字符串 "a" 改指 "ab"](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-reassignment-of-immutable.svg)

双线边框和双线箭头有助于在快照图中突出“不可改变的部分”。不过，当可变性或可重赋值性显而易见、或者与当前讨论无关时，我们会保持图形简洁，只画单线箭头和单线边框。

::: example 阅读练习：重赋值与可变性辨析

1. **丢弃的返回值（discard pile）**：

```ts
let s: string = "abc";
s.concat("123"); // 注意！
```

运行结束后，`s` 指向什么字符串？
**答案**：`"abc"`。`string` 是不可变类型，`s.concat("123")` 会创建一个新字符串 `"abc123"` 并返回它，但代码没有把返回值重新赋给 `s`，新字符串被丢弃，`s` 仍然指向 `"abc"`。

2. **按值传递参数（I'll pass）**：

```ts
function f(n: number): void {
    n++; // 注意！
}
let i: number = 0;
f(i);
```

运行结束后，`i` 指向什么数字？
**答案**：`0`。函数调用时把 `i` 的值拷贝给了局部形参变量 `n`；`n++` 只改变了局部变量 `n` 的指向（从 `0` 改为 `1`），不会影响调用方的 `i`。

3. **不可变字符串与可变数组混用（ft. T-Arr）**：

```ts
function f(s: string, arr: Array<string>): void {
    s.concat("b");
    s += "c";
    arr.push("d");
}

let t: string = "a";
let tarr: Array<string> = [t];
f(t, tarr);
```

运行结束后，`t` 和 `tarr` 分别指向什么？
**答案**：`t` 为 `"a"`，`tarr` 为 `["a", "d"]`。形参 `s` 最初指向 `"a"`，`s.concat("b")` 返回值未保存，`s += "c"` 只是让局部形参 `s` 改指新字符串 `"ac"`，既不修改 `"a"`，也不影响 `t` 或 `tarr[0]`；而形参 `arr` 与 `tarr` 指向同一个可变数组对象（别名），因此 `arr.push("d")` 直接向该数组追加了 `"d"`。
:::

## 集合类型：Array、Map 与 Set

### Array（数组）

TypeScript 的 [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) 类似于 Python 的 [list](https://docs.python.org/3/library/stdtypes.html#sequence-types-list-tuple-range)。`Array` 保存零个或多个对象的有序集合，同一对象可以出现多次。我们可以向数组添加或删除元素，数组会自动扩容或收缩。

常用 `Array` 操作与 Python 对比：

| TypeScript | 说明 | Python |
|---|---|---|
| `lst[2]` | 读取下标为 2 的元素 | `lst[2]` |
| `lst[2] = e` | 设置下标为 2 的元素 | `lst[2] = e` |
| `lst.length` | 获取元素个数 | `len(lst)` |
| `lst.push(e)` | 在末尾添加元素 | `lst.append(e)` |
| `lst.pop()` | 移除并返回末尾元素 | `lst.pop()` |
| `if (lst.length === 0) ...` | 判断数组是否为空 | `if not lst: ...` |
| `lst.includes(e)` | 判断数组是否包含某元素 | `e in lst` |
| `lst.splice(i, 1)` | 删除下标为 `i` 的元素 | `del lst[i]` |
| `lst.slice(i, j)` | 获取从下标 `i` 到 `j`（不含 `j`）的浅拷贝切片 | `lst[i:j]` |

::: pitfall 空数组在条件判断中始终为真值（truthy）
在 TypeScript 中，**不要写 `if (!lst)`** 来判断数组是否为空。这与 Python 的习惯截然不同：TypeScript 中的 `Array`、`Map` 和 `Set` 对象**即使为空，其布尔真值也永远是 [truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy)**（即 `![]` 为 `false`）。判断集合是否为空，必须显式检查 `lst.length === 0`（数组）或 `map.size === 0`（Map/Set）。
:::

在快照图中，我们将 `Array` 画成一个以数组下标作为字段的对象。例如下面的 `cities` 数组表示从波士顿到波哥大再到巴塞罗那的行程：

![cities 数组在快照图中以数字下标 0、1、2 作为字段指向各字符串元素](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-snapshot-array-cities.svg)

### Map（映射）

TypeScript 的 [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) 类似于 Python 的字典（[dict](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict)）。在 Python 中，字典的键必须满足[可哈希（hashable）](https://docs.python.org/3/glossary.html#term-hashable)；TypeScript 的要求甚至更严格（这涉及后续“对象相等性”一讲中的规则）。**目前最安全的做法是只使用 `string` 和 `number` 作为 `Map` 的键，而不要使用任意对象。**

常用 `Map` 操作与 Python 对比：

| TypeScript | 说明 | Python |
|---|---|---|
| `map.set(key, val)` | 添加或更新映射 `key -> val` | `map[key] = val` |
| `map.get(key)` | 根据键读取对应的值 | `map[key]` |
| `map.has(key)` | 判断映射中是否包含某键 | `key in map` |
| `map.delete(key)` | 删除指定键的映射 | `del map[key]` |
| `map.size` | 获取键值对数量 | `len(map)` |

在快照图中，我们将 `Map` 画成包含键值对映射关系的对象。下图中的 `turtles` 映射将字符串键 `"Bob"`、`"Buckminster"` 和 `"Buster"` 分别映射到对应的 `Turtle` 对象：

![turtles 映射在快照图中展示字符串键与 Turtle 对象的对应关系](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-snapshot-map-turtles.svg)

### Set（集合）

TypeScript 的 [Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) 是包含零个或多个**不重复**元素的集合（不关注顺序概念）。与数学集合和 Python [set](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset) 一样——而与 `Array` 不同——同一个对象不能在 `Set` 中出现多次：要么在集合里，要么不在。

与 `Map` 的键类似，Python 集合元素必须可哈希；在 TypeScript 中，目前也只建议将适合作为 `Map` 键的类型（即 `string` 和 `number`）放入 `Set`。

常用 `Set` 操作与 Python 对比：

| TypeScript | 说明 | Python |
|---|---|---|
| `s.has(e)` | 判断集合是否包含元素 `e` | `e in s` |
| `s.add(e)` | 向集合添加元素 `e` | `s.add(e)` |
| `s.delete(e)` | 从集合移除元素 `e` | `s.remove(e)` |
| `s.size` | 获取集合元素个数 | `len(s)` |

在快照图中，我们将 `Set` 画成带有匿名字段（无下标、无键名）的对象，如下图中包含 `42`、`1024` 和 `-7` 的数字集合：

![numbers 集合在快照图中用无名字段指向集合中的数字元素](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-snapshot-set-numbers.svg)

### 集合字面量（Literals）

Python 为创建列表和字典提供了非常简练的字面量语法：

```python
letters = ["a", "b", "c"]
fruits = {"apple": 5, "banana": 7}
```

TypeScript 对数组字面量采用了相同的方括号语法，但创建带有初始数据的 `Map` 需要多写一步：最推荐的方式是把键值对数组传入 `new Map(...)` 构造函数：

```ts
let letters: Array<string> = ["a", "b", "c"];

let fruits: Map<string, number> = new Map([
    ["apple", 5],
    ["banana", 7],
]);
```

### 泛型与集合类型声明

与 Python 的集合不同，TypeScript 集合允许在类型声明中约束容器内部元素的类型。向集合添加元素时，编译器会执行静态类型检查以确保只放入合法类型的元素；读取元素时，我们也能确信取出的值具有预期类型。

声明持有集合的变量语法如下：

```ts
let cities: Array<string>;        // 元素为 string 的数组
let numbers: Set<number>;         // 元素为 number 的集合
let turtles: Map<string, Turtle>; // 键为 string、值为 Turtle 的映射
```

TypeScript 也支持另一种数组类型写法，即在元素类型后面加方括号：

```ts
let cities: string[]; // 同样表示字符串数组
```

本课程通常优先使用 `Array<T>` 写法，让代码意图更清晰；不过 `T[]` 写法也完全可用。在 TypeScript 中，`Array<T>` 与 `T[]` 含义**完全等价**（这与某些其他编程语言不同）。

### 集合遍历（Iteration）

遍历数组、集合和映射中的元素是最常见的任务之一。在 Python 中通常这样写：

```python
for city in cities:
    print(city)

for num in numbers:
    print(num)

for key in turtles:
    print("%s: %s" % (key, turtles[key]))
```

TypeScript 提供了类似的语法来遍历 `Array` 和 `Set`，但关键字使用 `of` 而不是 `in`：

```ts
for (const city of cities) {
    console.log(city);
}

for (const num of numbers) {
    console.log(num);
}
```

虽然这里也允许写 `let city of cities`，但更推荐使用 `const`，它可以防止你在循环体中无意间重赋值循环变量 `city`。另外，TypeScript 不允许在 `for...of` 里显式标注循环变量类型（例如 `const city: string of cities` 是非法语法），编译器会自动根据 `cities` 的元素类型推断 `city` 的类型。

::: pitfall 避免在 TypeScript 中使用 `for...in`
在 TypeScript 中，[`for...in`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in) 虽然是合法语法，但行为与直觉完全相反：

- 遍历数组 `["a", "b"]` 时，`for...in` 遍历的**不是元素值**（`"a"`, `"b"`），而是**字符串形式的下标**（`"0"`, `"1"`）。
- 遍历 `Set` 或 `Map` 时，`for...in` 会**悄无声息地什么都不做**，让你误以为集合是空的。

请始终避免 `for...in`，改用 `for...of`。
:::

对于 `Map`，我们可以通过 `.keys()`、`.values()` 或 `.entries()` 来分别遍历键、值或键值对：

```ts
for (const key of turtles.keys()) {
    console.log(key + ": " + turtles.get(key));
}

for (const value of turtles.values()) {
    console.log(value); // 打印每个 Turtle 对象
}

for (const [key, value] of turtles.entries()) {
    console.log(key + ": " + value);
}
```

在底层，这类 `for...of` 循环使用了 [Iterator（迭代器）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols) 这一设计模式，后续课程会专门介绍。

::: pitfall 切勿在遍历集合的同时修改集合结构
在遍历一个集合的过程中，向其添加、删除或替换元素会破坏迭代状态，甚至导致程序崩溃或漏掉元素（Python 中同样存在此陷阱）。例如下面的 Python 代码并不会像直觉那样清空列表：

```python
numbers = [100, 200, 300]
for num in numbers:
    numbers.remove(num) # 危险：正在遍历集合时直接修改它
print(numbers) # 此时列表并不会变空（会残留 [200]）
```
:::

### 使用下标遍历数组

如果需要通过下标遍历数组，TypeScript 支持 C 风格的计数器 `for` 循环：

```ts
for (let ii = 0; ii < cities.length; ii++) { // 类似 Python 的 for ii in range(len(cities))
    console.log(cities[ii]);
}
```

但除非确实需要用到下标 `ii`，否则这种写法既冗长又容易藏匿 bug（例如误从 1 开始、误写 `<=` 导致越界、多处用到 `ii` 时拼错变量名等）。如果确实同时需要下标和元素，可以使用数组的 [`entries()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/entries) 方法（对应 Python 的 [`enumerate()`](https://docs.python.org/3/library/functions.html#enumerate)）：

```ts
for (const [ii, city] of cities.entries()) {
    console.log(ii + ": " + city);
}
```

即便如此，只要不需要下标，仍应优先使用简单的 `for (const city of cities)`。

### 映射与数组中的缺失值及稀疏性

当调用 `Map.get(key)` 查询一个不存在的键时，方法会返回特殊值 `undefined`：

```ts
const prices: Map<string, number> = new Map();
prices.set("apple", 5);
prices.get("apple");   // 返回 5
prices.get("banana");  // 返回 undefined
```

类似地，使用越界下标或负数下标访问数组时，结果也是 `undefined`（不像 Python 支持负数反向索引，也不像 Python 会抛出 `IndexError`）：

```ts
const fruits: Array<string> = ["apple", "banana"];
fruits[0];   // 返回 "apple"
fruits[1];   // 返回 "banana"
fruits[2];   // 返回 undefined
fruits[-1];  // 返回 undefined
```

::: pitfall JavaScript 数组的稀疏性（Sparsity）
令人意外的是，JavaScript 数组实际上可以是**稀疏的（sparse）**：你可以直接把元素写入任意大的下标位置，而不必从 `0` 开始连续填充；所有未赋值的空洞位置都会返回 `undefined`：

```ts
const arr: Array<string> = [];
arr[2] = "x";
arr[0]; // undefined
arr[1]; // undefined
arr[2]; // "x"
arr[3]; // undefined
```

在实际工程中，TypeScript/JavaScript 程序员几乎从不使用稀疏数组。除非规格另有明确说明，类型 `Array<T>` 默认表示从 `0` 开始连续编号的**稠密数组**，就像其他语言中的列表和数组一样。
:::

::: example 阅读练习：集合类型与遍历

1. **写出匹配的数组类型**：
   - `let names: Array<string> = ["Huey", "Dewey", "Louie"];`（或 `string[]`）
   - `let numbers: Array<number> = [1, 2, 3];`（或 `number[]`）
   - `let matrix: Array<Array<number>> = [[1, 0], [0, 1]];`（或 `number[][]`）

2. **X marks the spot（Map 操作追踪）**：

```ts
let treasures: Map<string, number> = new Map();
let x: string = "palm";
treasures.set("beach", 25);
treasures.set("palm", 50);
treasures.set("cove", 75);
treasures.set("x", 100);
treasures.set("palm", treasures.size);
treasures.delete("beach");
let found: number = 0;
for (const treasure of treasures.values()) {
    found += treasure;
}
```

求最终结果：
- `treasures.get(x)`：此时变量 `x` 的值是 `"palm"`。执行 `treasures.set("palm", treasures.size)` 时 `treasures` 中有 4 个键，所以 `"palm"` 被更新为 `4`，答案为 `4`。
- `treasures.get("x")`：`"x"` 是字面量键，对应值为 `100`。
- `found`：删除 `"beach"` 后剩下的值为 `4 + 75 + 100 = 179`。

3. **const 还是 let（循环打印城市名）**：

```ts
const cities: Array<string> = ["New York", "Seoul", "Paris"];
```

判断下列循环中哪些能正确打印三个城市名称：
- `for (let ii = 0; ii < cities.length; ii++) { console.log(cities[ii]); }`：正确。
- `for (const ii = 0; ii < cities.length; ii++) { console.log(cities[ii]); }`：编译错误，`ii++` 试图对 `const` 变量重新赋值。
- `for (const city in cities) { console.log(city); }`：错误，会打印数组下标 `"0"`, `"1"`, `"2"`。
- `for (const city of cities) { console.log(city); }`：正确（最推荐）。
:::

## 变量声明与作用域

### 从初始化器推断类型

在声明变量并同时赋予初始值时，通常可以省略显式的类型注解，TypeScript 会自动从初始化表达式推断出变量类型。例如：

```ts
// 显式标注
let x: number = 5;
let name: string = "Frodo";

// 自动类型推断
let x = 5;          // 推断为 x: number
let name = "Frodo"; // 推断为 name: string
```

对于 `Array`、`Set` 和 `Map`，可以把完整泛型类型写在声明处，也可以写在右侧初始化器处，TypeScript 会自动推断另一侧：

```ts
// 左侧声明完整类型，右侧由上下文推断
let numbers: Array<string> = [];
let map: Map<string, number> = new Map();

// 右侧给出完整泛型类型，左侧变量类型由初始化器推断
let numbers = new Array<string>();
let map = new Map<string, number>();
```

但下面这些两侧都没有给出元素或键值类型的写法是不完整的，后续会在静态检查中引发类型错误（或隐式退化为不安全的 `any`）：

```ts
let numbers = [];      // 错误：无法推断数组元素类型
let ages = new Set();  // 错误：无法推断集合元素类型
let map = new Map();   // 错误：无法推断键和值的类型
```

原因在于空数组字面量 `[]` 或无参数构造函数 `new Set()`、`new Map()` 本身不包含任何元素实例，编译器既无法像非空字面量那样从成员反推元素类型，又在左侧缺少类型注解时找不到约束依据。因此，只要容器初始化时为空，就必须在声明侧或构造侧至少一端明确写出泛型参数。

### `let`、`const` 与 `var` 的作用域差异

TypeScript 推荐用两种方式声明局部变量：需要重赋值时用 `let`，不可重赋值时用 `const`。在较老的 JavaScript 代码中，你可能会见到 `var`：

```ts
var x = 5; // 禁止：避免使用 var
```

强烈不推荐使用 `var`，因为 `var` 声明的变量具有**函数级作用域**（类似于 Python 局部变量，在整个函数体内都可见），而 `let` 和 `const` 具有**块级作用域**（仅限于包裹它的最近一对花括号 `{ ... }` 内有效）。更多细节可参阅 [TypeScript Handbook: Variable Declarations](https://www.typescriptlang.org/docs/handbook/variable-declarations.html)。

::: example 阅读练习：局部变量作用域与确定赋值检查

观察以下函数体内的代码片段：

```ts
let a = 5;     // (1)
if (a > 10) {  // (2)
    let b = 2; // (3)
} else {       // (4)
    b = 4;     // (5)
}              // (6)
b *= 3;        // (7)
```

1. **最早在哪一行发生编译错误？**
   第 5 行（`b = 4;`）。第 3 行的 `let b = 2;` 只在 `if` 分支的花括号块级作用域内有效，在 `else` 分支和外层作用域中 `b` 均未声明。

2. **如果只希望存在一个变量 `b`，修复编译错误的最小修改集是什么？**
   在第 1 行之后声明 `let b: number;`，并将第 3 行改为赋值 `b = 2;`（去掉 `let`）。这样第 5 行和第 7 行访问的都是同一个外层 `b`。

3. **在完成上述修复后，如果把 `else` 分支的赋值体注释掉会发生什么？**
   TypeScript 编译器会在程序运行前**直接报静态编译错误**（`Variable 'b' is used before being assigned.`）。因为若 `a <= 10`，控制流不会经过 `b = 2;`，到达第 7 行 `b *= 3;` 时 `b` 可能尚未被初始化。
   :::

## 对象字面量与对象类型

TypeScript 支持使用**对象字面量（object literal）**直接创建一个带有初始化字段的对象：

```ts
{ x: 5, y: -2 }
```

![point 对象字面量在快照图中展示 x 和 y 两个实例字段](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-snapshot-object-point.svg)

（需要注意，Python 中花括号 `{ ... }` 创建的是字典 `dict`，而不是带有固定属性字段的对象。）

上述表达式的静态类型是 `{ x: number, y: number }`，可以用它来声明变量，并通过点号语法 `point.x` 和 `point.y` 访问字段：

```ts
let point: { x: number, y: number } = { x: 5, y: 2 };
```

只包含一组命名字段、而不包含方法或行为的对象类型称为**记录类型（[record type](https://en.wikipedia.org/wiki/Record_(computer_science))）**（在 C/C++ 等语言中也称结构体 `struct`）。我们在后续的抽象数据类型（ADT）章节会学习管理复杂数据的更好方式，但这种轻量级记录类型非常适合临时打包一组相关数据，尤其是当函数需要返回多个值时：

```ts
function integerDivision(a: number, b: number): { quotient: number, remainder: number } {
    return {
        quotient: Math.trunc(a / b), // 商
        remainder: a % b,            // 余数
    };
}
```

配合 JavaScript/TypeScript 的[对象解构赋值（destructuring assignment）](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment#object_destructuring)，调用方可以非常优雅地提取返回字段：

```ts
const { quotient, remainder } = integerDivision(23, 7);
```

这行代码同时声明了局部变量 `quotient` 和 `remainder`，并分别用 `integerDivision()` 返回对象中的同名字段完成初始化。

## 枚举类型（Enumerations）

有时一个类型只包含一个很小且有限的不可变值集合，例如：

- 一年中的月份：January, February, …, November, December
- 一周中的星期：Monday, Tuesday, …, Saturday, Sunday
- 罗盘方位：north, south, east, west
- 可用的画笔颜色：black, gray, red, …

当取值集合很小且有限时，把所有合法值定义为一组命名常量最为合理。TypeScript 将其称为**枚举（enumeration）**，并用 `enum` 关键字声明：

```ts
enum Month {
    JANUARY, FEBRUARY, MARCH, APRIL,
    MAY, JUNE, JULY, AUGUST,
    SEPTEMBER, OCTOBER, NOVEMBER, DECEMBER,
}

enum PenColor {
    BLACK, GRAY, RED, PINK, ORANGE,
    YELLOW, GREEN, CYAN, BLUE, MAGENTA,
}
```

之后就可以像使用普通类型名一样在变量或方法签名中使用 `PenColor`，并通过 `枚举名.成员名` 引用具体值：

```ts
let drawingColor: PenColor;
drawingColor = PenColor.RED;
```

关键在于，**枚举会创建一个全新的独立类型**。旧式语言（如 Python 2 或原生 JavaScript）往往用数字常量或字符串字面量来充当有限集合，但 `enum` 具备强得多的类型安全性，能在编译期捕获两类常见错误：

1. **捕获类型混用**：

```ts
let month: number = TUESDAY;          // 若用数字常量，编译器无法发现错误
let month: Month = DayOfWeek.TUESDAY; // 若用枚举，编译器立即报静态类型错误
```

2. **捕获拼写错误**：

```ts
let color: string = "REd";                 // 若用字符串，拼写错误直到运行时才暴露
let drawingColor: PenColor = PenColor.REd; // 若用枚举，拼写错误直接触发静态检查报错
```

[Python 3 的 `enum` 模块](https://docs.python.org/3/library/enum.html)提供了类似的枚举概念，但它不像 TypeScript 那样具有静态类型检查保护。

## API 文档与规格初识

在前文与外部阅读中多次链接到了 JavaScript 与 TypeScript 的官方文档。**API（Application Programming Interface，应用程序编程接口）**规定了软件组件对外暴露的调用方式——例如，如果要开发一个与某个平台交互的应用，该平台会公布对应的 API 供开发者编程调用。

由于 TypeScript 是 JavaScript 的超集，它的大部分基础功能直接依赖 JavaScript API。而 JavaScript 主要有两类运行宿主环境：Web 浏览器内，以及浏览器之外（Node.js），不同宿主提供各自专属的系统 API。

因此，在 TypeScript/JavaScript 开发中，最常用的三大权威参考文档来源是：

- [MDN JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)：JavaScript 通用核心特性以及 Web 浏览器环境专用 API。
- [Node.js Reference](https://nodejs.org/docs/latest-v24.x/api/index.html)：浏览器之外运行在 Node.js 环境下的专用 API。
- [The TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)：TypeScript 特有的类型系统与语言特性文档。

跨环境通用的 MDN 核心 API 示例：

- [`String`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)：对应 TypeScript 中的 `string` 类型，可用双引号或单引号构造。
- [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)：对应有序可变列表。
- [`Map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)：对应键值映射。

仅在 Node.js 中可用的环境 API 示例：

- [`fs.readFileSync()`](https://nodejs.org/api/fs.html#fs_fs_readfilesync_path_options)：从本地磁盘同步读取文件内容。
- [`os.homedir()`](https://nodejs.org/api/os.html#os_os_homedir)：获取当前用户主目录路径。

### 如何阅读 MDN 文档（以 `Map` 为例）

MDN 的 [`Map` 文档页面](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)中包含许多尚未讲到的语言细节，初次阅读时可以聚焦于以下核心区域：

1. **搜索框与类概览**：右上角的搜索框可快速跳转到指定类、接口或具体方法；页面开头的类描述有时措辞偏严谨抽象，但仍是理解该类的第一入口。

![MDN Map 文档页面的搜索框与类概览说明区域](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-map-1.png)

2. **构造函数（Constructor）**：若要创建新的 `Map` 实例，应首先查看 Constructor 章节。构造函数并非获得新对象的唯一途径，但最常见。

![MDN Map 文档页面的构造函数章节截图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-map-2.png)

3. **实例属性与实例方法**：Instance properties 和 Instance methods 区域列出了 `Map` 对象上所有可用的属性和方法。点击具体方法（例如 `Map.prototype.get()`）可进入详情页，里面包含：
   - **方法签名（Signature）**：方法名与参数列表。
   - **完整描述（Description）**：方法的语义行为。
   - **参数说明（Parameters）**：各传入参数的约束与含义。
   - **返回值说明（Return value）**：调用结果及其边界情况（如找不到键时返回 `undefined`）。

![MDN Map 文档页面的实例属性与实例方法列表截图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-ts-map-3.png)

### 规格（Specifications）

上述方法详情页中的描述正是**规格（specification）**。借助规格，我们可以直接使用 `Map`、`String` 或 `Set` 等工具，而无需阅读或理解其内部实现源码。阅读、编写、理解与分析规格，将成为 6.102 前半程最核心的工程训练之一。

许多 MDN 文档底部还会附带一个名为 “Specifications” 的小节，指向 **ECMAScript** 语言标准中更形式化的规范条文（ECMAScript 是 Ecma International 标准组织制定的 JavaScript 官方标准，所有主流浏览器和 Node.js 均遵循该标准）。不过 6.102 采用的是**一线软件工程师日常使用的规格粒度**（即类似 MDN 方法正文描述的抽象层级），而非语言标准委员会的形式化规范，因此除非出于好奇，通常不必点进 ECMAScript 标准原文。

## 编程工具链与实验环境

在学习 Python 时，你可能习惯用文本编辑器写完代码后直接运行 `python` 命令，或者使用 Spyder、Jupyter Notebook。在 TypeScript/JavaScript 生态中，开发工具链会更丰富一些，也是课程作业与课堂练习的基础设施（安装步骤参见 [Getting Started](https://web.mit.edu/6.102/www/sp26/tools/getting-started/)）：

- **[Visual Studio Code](https://code.visualstudio.com/)**：课程使用的代码编辑器，内置强大的 TypeScript 语言服务。
- **TypeScript 编译器（[`tsc`](https://www.typescriptlang.org/docs/handbook/compiler-options.html)）**：对 TypeScript 代码执行静态类型检查，并将其编译转换为 JavaScript 代码。VS Code 内置了实时运行的类型检查器，能在编码过程中即时标红报错；而在构建与运行阶段，通常会通过 `npm` 间接调用 `tsc` 将 `.ts` 文件编译输出为磁盘上的 `.js` 文件。
- **[Node.js](https://en.wikipedia.org/wiki/Node.js)**：`node` 命令是 JavaScript 解释器运行时，在命令行中的角色相当于 `python` 命令，用于执行编译后的 JavaScript 文件（有时课程代码也会在浏览器中运行）。
- **[npm](https://docs.npmjs.com/about-npm)（Node Package Manager）**：承担两项核心职责：
  1. **依赖管理**：拉取并管理项目依赖的第三方库。拿到任何 TypeScript/JavaScript 工程后，第一步通常都是执行 `npm install`，它会读取 `package.json` 并将依赖下载到当前项目根目录的 `node_modules` 子目录中（项目隔离而非全局污染；若遇到找不到模块的奇怪报错，往往是因为忘记运行 `npm install`）。
  2. **任务运行器**：统一驱动编译、测试等工具链脚本，例如课程中会频繁使用 `npm test` 来先用 `tsc` 编译再运行自动化测试套件。注意不要随意修改作业模板中的 `package.json`。

### 运行与实验 TypeScript 代码

在 Python 中直接输入 `python` 即可打开交互式解释器（REPL）随手实验代码片段。但在 TypeScript/JavaScript 世界中，直接运行 `node` 打开的是 **JavaScript 交互提示符**，它无法识别 TypeScript 特有的静态类型语法与类型检查。

实验短小 TypeScript 代码片段有两种常用方式：

- **本地项目内使用 `npx ts-node`**：在已完成 `npm install` 的课程工程目录下运行 `npx ts-node`（若提示未找到，可安装 `ts-node`），即可进入支持 TypeScript 语法且能直接 `import` 当前项目依赖库的交互式提示符。
- **浏览器在线使用 [TypeScript Playground](https://www.typescriptlang.org/play?target=7)**：无需配置环境即可在浏览器中编写、类型检查并运行 TypeScript 短代码；但需注意它运行在浏览器沙箱中，无法调用 `fs`、`os` 等 Node.js 专属库。

在完成以上所有阅读练习后，如使用官方 Praxis Tutor，还需一并完成 **Arrays**、**Equality** 与 **Functions** 三个练习分类，以巩固本讲涉及的基础语法与语义。
