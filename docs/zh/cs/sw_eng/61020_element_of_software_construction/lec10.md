---
title: 函数式编程
type: lecture
lecture: 10
tags: [functional-programming, higher-order-function, iterator, map-reduce]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/10-functional-programming/'
---
# Lec 10 函数式编程（Functional Programming）

## TL;DR

- 一等函数（first-class functions）可以像其他值一样存储在变量中、作为参数传递或作为返回值返回；高阶函数由此把循环、条件筛选和归约等控制模式抽象为可组合的操作。
- 迭代器（`Iterator`）将遍历进度封装为可变状态，而可迭代对象（`Iterable`）代表可被多次遍历的序列本身；在迭代过程中修改底层集合会破坏隐藏的非局部契约并漏掉元素。
- `map`、`filter` 和 `reduce` 分别表达逐元素变换、谓词过滤与序列归约（左折叠 `reduce` 与右折叠 `reduceRight`），无需显式 `for`/`if` 即可组合复杂数据流。
- 函数式风格以不可变数据与纯函数为核心，减少别名与意外副作用，使代码同时满足安全、易懂和易于演进三大软件目标。

## 一等函数与序列抽象概览

本讲将介绍几种操作元素序列的设计模式，并展示为什么“把函数本身视为可以在程序中自由传递和操作的一等值（first-class values）”是一个极其强大的编程思想。本讲核心概念包括：

- 迭代器（Iterators）与生成器（Generators）
- `map` / `filter` / `reduce`
- 高阶函数（Higher-order functions）
- 不可变性（Immutability）

## 一等函数

先回顾你在前置课程中应该已经接触过的一个重要核心理念：**函数作为一等数据值**，意味着它们可以存储在变量中、作为参数传递给函数，也可以像其他值一样在运行时动态创建。

例如，`Math.sqrt` 是指向表示平方根函数对象的引用，该对象的类型是 `(x: number) => number`。你可以把它赋值给另一个变量，行为完全不变：

```ts
const mySquareRoot: (x: number) => number = Math.sqrt;
mySquareRoot(16.0); // 返回 4.0
```

上面为 `mySquareRoot` 声明的类型是一个函数类型表达式。注意其中的参数名 `x` **不可省略**！如果你写成 `(number) => number`，它在 TypeScript 中的意思是“一个接收名为 `number`、隐式类型为 `any` 的参数并返回 `number` 的函数”，因为省略类型标注的参数会隐式成为 `any`。

你也可以将函数引用作为参数传递给另一个函数，像使用数字、字符串或其他对象引用一样使用函数。换句话说，函数在 TypeScript 中是**一等公民（first-class）**：可以作为参数传递、作为返回值返回，也可以存放在变量与数据结构中。

编程语言中有很多东西**不是**一等公民。例如，访问控制修饰符就不是一等公民——你不能把 `public` 或 `private` 当作参数传给函数，也不能存进数据结构，TypeScript 在运行时没有途径引用或操作它们。同样，`while` 循环或 `if` 语句也不是一等公民，你无法单独引用一段控制语句并在运行时传递它。

早期的编程语言中只有数据是一等公民（包括内建类型如数字，以及用户定义类型）。而在 Python 和 JavaScript 等现代语言中，数据和函数都是一等公民。**一等函数**是一个极为强大的编程思想：第一个将其投入实用的语言是由 MIT 的 John McCarthy 发明的 Lisp；而把函数当作一等值来编程的思想其实早于计算机诞生，可以追溯到 Alonzo Church 的 **lambda 演算（lambda calculus）**。lambda 演算使用希腊字母 $\lambda$ 来定义新函数，这个术语一直沿用至今——不仅在 Lisp 及其后代语言中如此，在 Python 中也直接作为 `lambda` 关键字出现。

### TypeScript 中的函数表达式

其实从课程早期的“测试”一讲开始，我们就已经在 Mocha 测试框架中使用函数表达式了：

```ts
describe("Math.max", function() {
  it("covers a < b", function() {
    assert.strictEqual(Math.max(1, 2), 2);
  });
});
```

这段代码包含两个函数表达式：外层的传给 `describe()`，嵌套在内的传给 `it()`。

TypeScript 还提供了更紧凑的**箭头语法（arrow syntax）**，无需写 `function` 关键字：

```ts
describe("Math.max", () => {
  it("covers a < b", () => {
    assert.strictEqual(Math.max(1, 2), 2);
  });
});
```

如果函数体只由单个表达式构成（类似 Python 的 `lambda` 表达式），甚至可以省略花括号：

```ts
it("covers a < b", () => assert.strictEqual(Math.max(1, 2), 2));
```

不过箭头函数与 `function` 表达式之间有一个重要的技术差异，在编写类方法时尤其关键：`function` 表达式会重新绑定 `this`，而箭头函数直接使用外围上下文中的 `this`。因此，**在实例方法内部应当始终使用箭头函数，而不是 `function` 表达式**。

::: example 阅读练习：用比较函数为狗的吠叫声排序
假设我们有如下接口和数组：

```ts
interface Dog {
    name(): string;
    breed(): Breed;
    loudnessOfBark(): number;
}

const dogs: Array<Dog> = ...;
```

`Array.sort` 接收一个类型为 `(dog1: Dog, dog2: Dog) => number` 的比较函数：若 `dog1` 应排在 `dog2` 前面返回负数，应排在后面返回正数，相等返回 `0`。判断下面五种写法能否正确把狗按叫声**从最安静到最响亮**排序：

1. **写法 A**：
   ```ts
   dogs.sort(function(dog1: Dog, dog2: Dog) {
       return dog2.loudnessOfBark() - dog1.loudnessOfBark();
   });
   ```
   - **不正确**：当 `dog1` 更安静时 `dog2 - dog1 > 0`，会把更吵的狗排在前面（降序）。

2. **写法 B**：
   ```ts
   dogs.sort(function(dog1: Dog, dog2: Dog) {
       return dog1.loudnessOfBark() > dog2.loudnessOfBark() ? dog1 : dog2;
   });
   ```
   - **不正确**：比较函数必须返回 `number`，而该表达式返回的是 `Dog` 对象，会触发静态类型错误。

3. **写法 C**：
   ```ts
   dogs.sort((dog1: Dog, dog2: Dog) => {
     return dog1.loudnessOfBark() - dog2.loudnessOfBark();
   });
   ```
   - **正确**：当 `dog1` 音量小于 `dog2` 时差值为负，符合升序排序约定。

4. **写法 D**：
   ```ts
   dogs.sort((dog1: Dog, dog2: Dog) => dog1.loudnessOfBark() - dog2.loudnessOfBark());
   ```
   - **正确**：单表达式箭头函数省略花括号和 `return`，与写法 C 等价。

5. **写法 E**：
   ```ts
   function quietestFirst(dog1: Dog, dog2: Dog) {
       return dog1.loudnessOfBark() - dog2.loudnessOfBark();
   };

   dogs.sort(quietestFirst());
   ```
   - **不正确**：`quietestFirst()` 带了括号，会尝试立刻调用函数而非把函数对象传给 `sort`，应改为 `dogs.sort(quietestFirst)`。
:::

## 抽象化控制流

本节讨论 `map` / `filter` / `reduce`，这是一种能够显著简化“对元素序列进行计算的函数实现”的设计模式。

在下面这个贯穿示例中，我们会遇到许多序列——文件数组、按行组成的输入流序列、每行拆出的单词序列。借助 `map` / `filter` / `reduce`，我们可以在代码中**完全消除显式控制语句**：不需要写哪怕一个 `for` 循环或 `if` 语句。

假设任务是：**编写一个函数，找出项目中所有 TypeScript 文件里的全部单词。**

按照良好的模块化实践，我们把问题拆解为若干简单步骤，并为每一步编写函数：

1. 从项目根目录开始递归扫描，找出项目中的所有文件；
2. 过滤出带特定后缀（此处为 `.ts`）的文件；
3. 打开每个文件并逐行读取内容；
4. 把每一行拆分成单词。

如果直接用底层迭代方式去写这些子步骤，就会写出大量循环与条件判断。例如下面递归遍历项目目录的函数：

```ts
import fs from 'node:fs';
import path from 'node:path';

/**
 * Find names of all files in the filesystem subtree rooted at folder.
 * @param folder root of subtree, requires fs.lstatSync(folder).isDirectory() === true
 * @returns array of names of all ordinary files (not folders) that have folder as
 *          their ancestor
 */
function allFilesIn(folder: string): Array<string> {
    let files: Array<string> = [];
    for (const child of fs.readdirSync(folder)) {
        const fullNameOfChild = path.join(folder, child);
        if (fs.lstatSync(fullNameOfChild).isDirectory()) {
            files = files.concat(allFilesIn(fullNameOfChild));
        } else if (fs.lstatSync(fullNameOfChild).isFile()) {
            files.push(fullNameOfChild);
        }
    }
    return files;
}
```

可以看到，这段目录遍历代码混杂了可变的局部数组 `files`、显式 `for...of` 循环、条件分支以及数组拼接逻辑；真正想表达的“收集目录树下所有普通文件”的意图被层层控制流细节淹没了。

再看按后缀过滤文件列表的函数（例如调用 `onlyFilesWithSuffix(files, ".ts")`），它同样不得不维护一个可变的空数组 `result`，并用 `for...of` 加 `if` 手动把满足条件的文件逐一 `push` 进去：

```ts
/**
 * Filter an array of files to those that end with suffix.
 * @param filenames array of filenames
 * @param suffix string to test
 * @returns a new array consisting of only those files whose names end with suffix
 */
function onlyFilesWithSuffix(filenames: Array<string>, suffix: string): Array<string> {
    const result: Array<string> = [];
    for (const f of filenames) {
        if (f.endsWith(suffix)) {
            result.push(f);
        }
    }
    return result;
}
```

这类“新建结果数组 → 循环遍历 → 条件追加”的样板代码在命令式风格中反复出现：循环变量、条件判断与可变数组状态分散了读者对业务规则本身的注意力，也让代码更难复用到其他序列操作上，这正是后续高阶序列操作要消除的对象。而且每当需求微调（例如增加过滤条件或改成统计单词数量）时，开发者都必须重新修改循环骨架与临时状态变量，既增加了出错机会，也不利于把独立步骤组合起来。接下来我们将先看迭代器如何统一遍历接口，再引入更高层的序列抽象。

## 迭代器

在深入 `map` / `filter` / `reduce` 之前，先来看一个同样用于序列、也能抽象掉控制细节的更简单的设计模式。**迭代器（Iterator）**是一个按顺序步进序列并逐个返回元素的对象。当你在 TypeScript 中用 `for...of` 循环遍历数组时，底层使用的就是迭代器。

针对元素类型为 `T` 的集合，一个 `Iterator<T>` 提供一个方法 `next()`：

- `next()` 返回对象 `{ done: boolean, value?: T }`
- 当 `done` 为 `false` 时，`value` 是集合中的下一个元素
- 当 `done` 为 `true` 时，表示序列已经没有更多元素

因此，下面这段 `for...of` 代码：

```ts
let filenames: Array<string> = ...;
for (const f of filenames) {
    console.log(f);
}
```

在 TypeScript 底层大致会被翻译成如下等价代码（忽略部分细节）：

```ts
let filenames: Array<string> = ...;
let iter: Iterator<string> = filenames.iterator();
for (let result = iter.next(); !result.done; result = iter.next()) {
    const f: string = result.value;
    console.log(f);
}
```

需要注意，`next()` 是 `Iterator` 上的一个**修改器（mutator）**操作：它不仅返回一个元素，还会推进迭代器的内部位置，使下一次调用 `next()` 返回后续元素。

为什么需要迭代器？集合数据结构有很多种（链表、映射、哈希表等），内部表示各不相同。迭代器为它们提供了统一的访问方式，让客户端代码更简洁，也让集合可以在不改动客户端遍历代码的前提下更换实现。如果直接用索引遍历 `filenames`：

```ts
for (let i = 0; i < filenames.length; i++) {
    let f = filenames[i];
    // ...
}
```

这段代码就强依赖 `Array` 的 `length` 属性和 `[..]` 下标运算符——而在 `Set` 等其他数据结构中长度叫 `size`，且根本没有 `[..]` 下标操作。迭代器模式把这些细节抽象掉，使同一套 `for...of` 循环适用于各种不同集合。

包括 Python、C#、Ruby 在内的大多数现代语言都采用了迭代器概念。它是一种行之有效的**设计模式（design pattern）**——针对常见设计问题的成熟解决方案。`map` / `filter` / `reduce` 同样是设计模式。

### 可迭代对象 vs. 迭代器

分清 **迭代器（Iterator）** 和 **可迭代对象（Iterable）** 至关重要：

- **可迭代对象（`Iterable<T>`）** 表示一个**可以被遍历的完整元素序列**。TypeScript 的 `Iterable<T>` 接口要求类型提供一个方法（在课程约定与 JS Symbol 机制中用于获取迭代器）来为该序列返回一个全新的 `Iterator` 对象。Python 中对应的概念同样叫 iterable，要求实现 `__iter__` 方法。
- **迭代器（`Iterator<T>`）** 本身**不代表整个序列**，它的状态只代表遍历过程中的某个当前位置（即实际上只代表“尚未遍历的剩余部分”）。更重要的是，**迭代器是一个可变对象**：每次调用 `next()` 都会向前推进，先前越过的元素无法再通过该迭代器取回；一旦走到末尾，也无法重置回起点。

因此，当你在程序中存储序列、把序列传给函数或从函数返回序列时，应当使用**可迭代类型（`Iterable`）**，而不是直接使用 `Iterator`。具体实现通常是 `Array` 或 `Set` 等集合类型；如果你的函数并不依赖特定集合的操作、只需要用 `for...of` 遍历，则应优先在参数类型中使用更抽象的超类型 `Iterable<T>`。

::: example 阅读练习：迭代器的可变性与接口设计
**练习 1（迭代器的可变性）**：
给定如下函数签名与调用：

```ts
// Uses the strings in `sequence` to compute something
function doSomething(sequence: Iterator<string>): string;

doSomething(myStrings);
```

判断下列陈述哪些为真：
1. `doSomething()` 无法对 `sequence` 遍历超过一次。 -> **真**（`Iterator` 没有重置操作，耗尽即止）。
2. 如果 `doSomething()` 遍历完了 `sequence`，那么 `myStrings` 中就不再有任何剩余字符串。 -> **真**（`myStrings` 与 `sequence` 指向同一个可变的 `Iterator` 对象，其抽象值即“剩余元素序列”已被消耗殆尽）。
3. `doSomething()` 必须在处理前先对 `sequence` 做一份全新副本。 -> **假**（只有在需要多次遍历时才需复制到新数组，而且 `Iterator` 本身无法在不消耗自身的前提下被“复制”）。
4. 调用者在把 `myStrings` 传给 `doSomething()` 前应先做防御性复制。 -> **假**（根本解决之道是不要把 `Iterator` 当序列长期持有或传递，而应改用 `Iterable`）。

---

**练习 2（最便于修改的序列求和签名）**：
要编写一个对数字序列求和的辅助函数，哪种签名最符合 Ready for change？
- `function sum(sequence: Array<number>): number`
- **`function sum(sequence: Iterable<number>): number`**（**最佳**：接收 `Array`、`Set`、生成器等一切可迭代对象，不把调用方绑定死在具体集合类型上，也不会消耗调用方的序列）
- `function sum(sequence: Iterator<number>): number`
- `function sum(sequence: Set<number>): number`
:::

### 自定义迭代器 `MyIterator`

为了更直观地理解迭代器的内部机制，下面给出一个针对 `Array<string>` 的简化迭代器实现。为了让示例简单，我们让 `next()` 返回 `string | undefined`（到末尾时返回 `undefined`；标准 `Iterator<T>` 不能这样做，因为 `undefined` 本身可能就是集合类型 `T` 中的合法元素）。请重点观察下面代码中的抽象函数 `AF(array, index)` 与表示不变式 `RI`：前者将迭代器解释为当前位置到数组末尾的剩余元素切片，后者要求下标始终为非负整数。同时注意构造函数只是直接保存了对外部传入数组的引用，而没有复制一份新数组，这将在下一节引发一个经典的可变性陷阱。

```ts
/**
 * A MyIterator is a mutable object that iterates over
 * the elements of an Array<string>, from first to last.
 * This is just an example to show how an iterator works.
 * In practice, you should use the Array's own iterator
 * object, returned by its iterator() method.
 */
class MyIterator {

    private readonly array: Array<string>;
    private index: number;
    // AF(array, index) = the sequence of elements array[index]...array[array.length-1]
    // RI: index is a nonnegative integer

    /**
     * Make an iterator.
     * @param array array to iterate over
     */
    public constructor(array: Array<string>) {
        this.array = array;
        this.index = 0;
    }

    /**
     * Get the next element of the array.
     * Modifies: this iterator to advance it to the element
     *           following the returned element.
     * @returns the next element in the array,
     *          or undefined if there are no more elements
     */
    public next(): string | undefined {
        if (this.index >= this.array.length) {
            return undefined;
        } else {
            const value = this.array[this.index];
            ++this.index;
            return value;
        }
    }
}
```

注意这个类是如何把迭代进度封装成内部表示的：`array` 保存待遍历数组的引用，`index` 记录下一个待访问位置的非负整数下标（因此表示不变式为 `index` 是非负整数，抽象函数则把 `(array, index)` 解释为尚未访问的后缀子序列 `array[index]...array[array.length - 1]`）。每次调用 `next()` 时，如果尚未越界，就取出当前元素并将 `index` 向前推进一位，这正是迭代器不可逆、有状态的根源。

下面这张快照图展示了 `MyIterator` 运行时的典型状态：

![MyIterator 与底层可变数组共享引用的快照图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec10-iterator-snapshot.svg)

注意图中从 `array` 指向数组的箭头是双线箭头，表示字段 `array` 是 `readonly`——即这个引用本身不能再指向另一个数组。但是**它所指向的数组对象本身是可变的**，数组里的元素仍然可以被修改，`readonly` 对此毫无限制。

### 可变性破坏迭代器

现在尝试用 `MyIterator` 完成一个小任务：给定文件名数组 `["a.txt", "b.txt", "c.pdf"]`，编写 `removeFilesWithExtension` 从数组中原地删除所有指定后缀（如 `".txt"`）的文件名，留下 `["c.pdf"]`。

```ts
/**
 * Remove filenames with a given extension.
 * Modifies the filenames array by removing filenames that end with the extension.
 *
 * @param filenames array of filenames
 * @param extension must start with ".", e.g. ".txt"
 */
function removeFilesWithExtension(filenames: Array<string>, extension: string): void {
    let iter: MyIterator = new MyIterator(filenames);
    for (let filename = iter.next(); filename !== undefined; filename = iter.next()) {
        if (filename.endsWith(extension)) {
            // remove the filename from the array
            filenames.splice(filenames.indexOf(filename), 1);
        }
    }
}
```

运行测试时，大部分情况看似正常，但下面这个测试用例失败了：

```ts
// removeFilesWithExtension(["a.txt", "b.txt", "c.pdf"], ".txt")
//   expected ["c.pdf"], actual ["b.txt", "c.pdf"]
```

`removeFilesWithExtension` 居然漏删了一个匹配的文件名！为什么会这样？让我们用快照图逐步追踪执行过程。

::: example 阅读练习：逐步追踪迭代器在原地删除中的失效过程
执行 `removeFilesWithExtension(["a.txt", "b.txt", "c.pdf"], ".txt")`：

1. **进入函数体**：局部变量 `filenames` 指向 `Array<string>`（`[0] -> "a.txt", [1] -> "b.txt", [2] -> "c.pdf"`），`extension` 指向 `".txt"`。
2. **创建迭代器**：`let iter = new MyIterator(filenames)` 创建 `MyIterator` 对象，`iter.index = 0`，`iter.array` 与 `filenames` 成为指向**同一个数组对象**的别名。
3. **第一次调用 `iter.next()`**：返回 `array[0]` 即 `"a.txt"`，同时 `iter.index` 推进为 `1`。此时 `filename.endsWith(".txt")` 为 **`true`（因为 `filename` 指向 `"a.txt"`）**。
4. **原地删除**：`filenames.splice(0, 1)` 将 `"a.txt"` 从数组中删去。剩余元素向前移动，数组变为 `[0] -> "b.txt", [1] -> "c.pdf"`（长度变为 `2`），而 `iter.index` 依然停留在 `1`。
5. **下一次调用 `iter.next()`**：读取 `array[1]`——也就是已经前移到下标 `1` 的 **`"c.pdf"`**，并将 `iter.index` 推进为 `2`。此时 `filename.endsWith(".txt")` 为 **`false`（因为 `filename` 指向 `"c.pdf"`）**。
6. **下一次 `iter.next()`**：`iter.index`（`2`）已达数组新长度（`2`），返回 `undefined`，循环结束。

**原因分析**：
- 原数组中永远不会被 `MyIterator.next()` 返回的元素是 **`"b.txt"`**。
- 造成这一 Bug 的核心原因包括以下三点：
  1. `iter.array` 和 `filenames` 是指向同一个数组对象的别名；
  2. 程序通过一个别名原地修改了数组，而持有另一个别名的部分对此毫不知情；
  3. `MyIterator` 隐含假设在遍历期间数组中的元素位置不会发生移动。
  （注：该代码并非“固定跳过奇数下标”，只有发生删除导致元素左移时才会跳过紧随其后的那个元素。）
:::

请注意，这并非仅仅是我们手写 `MyIterator` 的问题。`Array` 内置迭代器及其语法糖 `for...of` 循环、Python 列表与 `for` 循环都有完全相同的问题：**在遍历一个列表的同时修改它，通常是不安全的。**

### 可变性会使简单契约变复杂

这正是可变类型的一个根本难题：对同一个可变对象的多个引用（别名）意味着程序中多个地方——甚至相距很远的地方——都在依赖该对象保持一致。

用规格的语言来说，契约再也无法仅在单一边界处（例如类的实现者与某一个客户端之间）强制执行；涉及可变对象的契约，现在取决于**所有持有该对象引用的每一方是否都表现良好**。

迭代器正是这种“非局部契约”现象的典型例证：试着在语言文档里找找“迭代数组时绝不应该修改数组”这条对客户端至关重要的要求——究竟该由谁来负责写明并守护它？是迭代器规格，还是 `Array` 规格？

需要推理这类全局性质，使可变数据结构程序的可理解性与正确性保证变得困难得多。出于性能与便利考虑，我们仍会经常使用可变数据结构，但代价是牺牲了避免 Bug 的安全性。

正因为如此，**函数式编程**在很大程度上避免可变状态。下面介绍的 `map` / `filter` / `reduce` 模式会生成新的元素序列，而不是修改原有序列；**传给 `map` / `filter` / `reduce` 的一等函数通常是纯函数——只根据输入计算输出，不修改任何输入**。

### TypeScript 中的生成器函数

在离开迭代器之前，顺便介绍一个你应该已经在 Python 中见过的序列处理特性：**生成器函数（generator functions）**。调用生成器函数会返回一个实现了 `Iterator` 的对象，函数通过 `yield` 语句逐个产出序列元素，并在调用者请求下一个元素时从上次暂停处恢复执行。

TypeScript/JavaScript 支持生成器函数，其 `yield` 语义与 Python 相同，但语法上要求显式使用 `function*` 声明（而不能只写 `function`）：

```ts
function* odds(): Generator<number> {
  for (let i = 1; true; i += 2) {
    yield i;
  }
}

function* addConstant(sequence: Iterable<number>, k: number): Generator<number> {
  for (const x of sequence) {
    yield x + k;
  }
}
```

调用生成器函数返回类型为 `Generator<T>`，它是前面两种接口的共同子类型：

- `Generator` 是 `Iterable`，当请求它的迭代器时会返回它自身；
- `Generator` 也是 `Iterator`，因此只能被遍历一次——`next()` 执行生成器体直到遇到下一个 `yield` 并暂停，等待下次调用 `next()` 再继续。

使用生成器函数时务必注意：**调用生成器函数得到的结果本质上是一个 `Iterator`**，这意味着它是可变的、用一次就会被消耗殆尽，除非重新调用生成器函数，否则无法回到起点重新遍历。因此不要把生成器返回值当成可反复使用的序列存进变量；若需要保存并复用序列，必须先将其元素拷贝到数据结构（如 `Array`）中。

## Map / Filter / Reduce 抽象

本节介绍的 `map` / `filter` / `reduce` 模式与迭代器解决类似的问题，但抽象层次更高：它们**把整个元素序列作为一个整体来操作**。在这种范式下，显式控制语句消失了——前面动机示例中的 `for` 语句、`if` 语句和中间 `return` 都不再出现，大多数临时变量（如 `filenames`、`f`、`result`）也不再需要，同时也不再对数组调用 `push` 或 `splice` 进行原地修改。

下面依次介绍针对可迭代序列的三种操作：`map`、`filter` 和 `reduce`，然后再看它们如何协同工作。由于 TypeScript 的 `Array` 原生提供了 `map`、`filter` 和 `reduce` 方法，以下示例重点以 `Array` 演示。

### Map

`map` 对序列中的每个元素应用一个一元函数，并按原顺序返回一个包含所有结果的新序列：

```text
map : Array<E> × (E → F) → Array<F>
```

例如：

```ts
const array: Array<number> = [1, 4, 9, 16];
const result = array.map(Math.sqrt);
```

该代码以 `[1, 4, 9, 16]` 为输入，对每个元素计算平方根，得到新数组 `[1.0, 2.0, 3.0, 4.0]`。在 `array.map(Math.sqrt)` 中：

- `map` 的签名为 `Array<number> × (number → number) → Array<number>`
- 输入 `array` 类型为 `Array<number>`
- 映射函数 `Math.sqrt` 类型为 `number → number`
- 返回值类型为 `Array<number>`

也可以直接写得更紧凑：

```ts
[1, 4, 9, 16].map(Math.sqrt);
```

再看一个调用对象方法的 `map` 示例：

```ts
["A", "b", "C"].map(s => s.toLocaleLowerCase());
// 返回 ["a", "b", "c"]
```

（注意：对于像 `Math.sqrt` 这样的独立函数可以直接传名；而调用 `toLocaleLowerCase` 这类方法时，需要用箭头函数包装方法调用。）

即使不关心函数返回值，`map` 背后的逐元素遍历模式也很有用。比如当你想对序列里的每个元素执行一个返回 `void` 的修改操作时，应使用 `forEach` 代替 `map`：

```ts
itemsToRemove.forEach(item => mySet.delete(item));
```

（这里同样必须用 lambda 包装：单独写 `mySet.delete` 无法把 `mySet` 绑定到 `this`，会导致运行时错误。）`map` 与 `forEach` 共同抽象了一种最常见的序列模式：对序列中的每一个元素执行相同的操作。

::: example 阅读练习：`map` 的类型与结果
1. `["1", "2", "3"].map((s: string) => s.length);` 的结果是什么？
   - **`[1, 1, 1]`**：输入是三个长度为 1 的字符串，映射为各自的长度 `number`。
2. `[1, 2, 3].map((s: string) => s.length);` 的结果是什么？
   - **`static error`（静态类型错误）**：数组元素类型为 `number`，与回调参数类型 `string` 不匹配，TypeScript 编译期即报错。
:::

### Filter

`filter` 用一个一元谓词函数 `E → boolean` 测试 `Array<E>` 中的每个元素，保留使谓词返回 `true` 的元素，丢弃返回 `false` 的元素，返回新序列且不修改原数组：

```text
filter : Array<E> × (E → boolean) → Array<E>
```

示例：

```ts
[1, 2, 3, 4].filter(x => x % 2 === 1);
// 返回 [1, 3]

["x", "y", "2", "3", "a"].filter(s => "abcdefghijklmnopqrstuvwxyz".includes(s));
// 返回 ["x", "y", "a"]

const isNonempty = (s: string) => s.length > 0;
["abc", "", "d"].filter(isNonempty);
// 返回 ["abc", "d"]
```

::: example 阅读练习：`filter` 的谓词调用
给定 `const s1 = "Abel"; const s2 = "Baker"; const s3 = "Charlie";` 与 `const isDigit = (s: string) => s.length === 1 && "0123456789".includes(s);`：

1. `[s1, s2, s3].filter(s => s.startsWith("A"))` 的结果是 **`["Abel"]`**。
2. `[s1, s2, s3].filter(s => s.startsWith("Z"))` 的结果是 **`[]`**（无匹配元素时返回空数组，而非 `["", "", ""]`）。
3. `["a", "1", "b", "2"].filter(isDigit)` 的结果是 **`["1", "2"]`**。
4. `["a", "1", "b", "2"].filter(!isDigit)` 的结果是 **`static error`（静态类型错误）**：`isDigit` 是函数而非布尔值，不能直接对其使用逻辑非 `!`；正确写法是传入新函数 `s => !isDigit(s)`。
:::

### Reduce

第三个操作 `reduce` 使用一个二元函数将序列中的所有元素组合成单个结果。除二元函数与数组外，它还接收一个初始值（当数组为空时直接返回该初始值）：

```text
reduce : Array<E> × (E × E → E) × E → E
```

`arr.reduce(f, init)` 按如下顺序逐一归约数组元素：

```text
result0 = init
result1 = f(result0, arr[0])
result2 = f(result1, arr[1])
...
resultn = f(resultn-1, arr[n-1])
```

对于长度为 $n$ 的序列，最终结果就是 `resultn`。加法是最直接的例子：

```ts
[1, 2, 3].reduce((x, y) => x + y, 0);
```

其计算树如下所示：

![数组 1, 2, 3 以 0 为初始值从左向右累加归约的树形步骤图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec10-reduce.svg)

```text
reduce([1, 2, 3], +, 0) = ((0 + 1) + 2) + 3 = 6
```

#### 初始值的选择

`reduce` 有三个重要的设计维度。第一个是**是否要求传入初始值**。在 TypeScript 中，初始值参数可以省略，此时 `reduce` 默认以序列的第一个元素作为初始值；但如果数组为空，`reduce` 无值可返，就会抛出 `TypeError`。当归约函数像 `Math.max` 这样没有自然单位元时，必须格外留意空数组情况：

```ts
[5, 8, 3, 1].reduce((x, y) => Math.max(x, y));
// 计算 max(max(max(5, 8), 3), 1)，返回 8

[].reduce((x, y) => Math.max(x, y));
// 抛出 TypeError！
```

#### 归约到另一类型

第二个设计维度是 **`reduce` 的返回类型**——返回值类型完全可以不同于原序列的元素类型。例如，可以把数字数组（类型 `E`）拼接成一个字符串（类型 `F`），此时：

- 初始值的类型为 `F`；
- 二元函数成为一个累加器，类型为 `F × E → F`，接收当前累计结果（类型 `F`）和序列中的下一个元素（类型 `E`），返回新的累计结果（类型 `F`）。

于是更通用的 `reduce` 类型签名是：

```text
reduce : Array<E> × (F × E → F) × F → F
```

当 `F` 与 `E` 相同时，就退化为前面的特殊情况。例如将数字序列拼接为字符串：

```ts
[1, 2, 3].reduce((s: string, n: number) => s + n, "");
// 返回 "123"
```

这里显式写出了参数类型标注以区分累加器两个参数的不同类型；当 `F` 与 `E` 相同时可以省略这些标注。

#### 归约方向与结合序

第三个设计维度是**元素累积的顺序**。TypeScript 的 `reduce` 从左向右（从首元素开始）结合：

```text
result0 = init
result1 = f(result0, arr[0])
result2 = f(result1, arr[1])
...
resultn = f(resultn-1, arr[n-1])
```

而另一个方法 `reduceRight` 则从右向左（从尾元素开始）结合：

```text
result0 = init
result1 = f(result0, arr[n-1])
result2 = f(result1, arr[n-2])
...
resultn = f(resultn-1, arr[0])
```

当运算符不满足交换律时（例如字符串拼接），左折叠与右折叠会产生截然不同的结果：

![从左向右归约 reduce(1, 2, 3) 拼接空字符串得到 "123" 的计算树](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec10-fold-left.svg)

```text
reduce([1, 2, 3], +, "") = (("" + 1) + 2) + 3 = "123"
```

![从右向左归约 reduceRight(1, 2, 3) 拼接空字符串得到 "321" 的计算树](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec10-fold-right.svg)

```text
reduceRight([1, 2, 3], +, "") = (("" + 3) + 2) + 1 = "321"
```

::: example 阅读练习：`reduce` 的类型推导、方向与边界值
**练习 1（跨类型归约）**：
```ts
[e1, e2, e3].reduce((x: boolean, y: string) => x && (y === 'true'), true);
```
1. `e1, e2, e3` 应当是什么类型？
   - **`string`**（对应累加器第二个参数 `y: string`）。
2. 该归约表达式的行为是什么？
   - **当且仅当 `e1, e2, e3` 全部都是字符串 `"true"` 时返回 `true`**。

---

**练习 2（计算结果追踪）**：
1. `[1, 2, 3].reduce((a, b) => a * b, 0)` 的结果是 **`0`**（误把加法单位元 `0` 当成了乘法初始值，导致 `((0 * 1) * 2) * 3 = 0`；乘法应以 `1` 为初始值）。
2. `["oscar", "papa", "tango"].reduce((a, b) => a.length > b.length ? a : b)` 的结果是 **`"tango"`**（`"oscar"` 与 `"papa"` 比较后保留 `"oscar"`，随后 `"oscar"` 长度 5 与 `"tango"` 长度 5 比较时 `5 > 5` 为 `false`，返回后者 `"tango"`）。

---

**练习 3（用 `Math.min` 求数组最小值的三种写法）**：
给定 `const array: Array<number> = [...];`，对比三种求最小值实现：
- **写法 A**：`const result = array.reduce((x, y) => Math.min(x, y));`
  - 对 `[1, 2, 3]` 和 `[-1, -2, -3]` 均返回正确答案；
  - 当数组为空时，**抛出未捕获的 `TypeError` 异常**。
- **写法 B**：`try { result = array.reduce((x, y) => Math.min(x, y)); } catch (e) { result = 0; }`
  - 对 `[1, 2, 3]` 和 `[-1, -2, -3]` 均返回正确答案；
  - 当数组为空时，**`result` 为 `0`**。
- **写法 C**：`const result = array.reduce((x, y) => Math.min(x, y), Number.POSITIVE_INFINITY);`
  - 对 `[1, 2, 3]` 和 `[-1, -2, -3]` 均返回正确答案；
  - 当数组为空时，**`result` 为 `Number.POSITIVE_INFINITY`（正无穷）**——从数学上讲，$+\infty$ 正是 $\min$ 运算的单位元。
:::

## 回到最初的单词统计示例

现在回到开头那个“找出项目中所有 TypeScript 文件里的全部单词”的任务。先为“按后缀过滤文件名”创建一个高阶抽象：

```ts
const endsWith = (suffix: string) => {
    return (filename: string) => filename.endsWith(suffix);
};
```

TypeScript 的 `string.endsWith` 类型是 `string × string → boolean`。而 `endsWith` 包装器接收后缀字符串（如 `".ts"`），动态生成并返回一个能直接传给 `filter` 的谓词函数。给定 `filenames: Array<string>`，现在可以直接写：

```ts
filenames.filter(endsWith(".ts"));
```

`endsWith` 与普通函数不同，它是一个**高阶函数（higher-order function）**——要么接收另一个函数作为参数，要么返回一个函数作为结果。`map`、`filter` 和 `reduce` 都是高阶函数，而这里的 `endsWith` 还是一个**函数生成器（creator of functions）**，其类型签名为：

```text
string → (string → boolean)
```

接下来用 `map` 和 `filter` 改写目录树的递归遍历：

```ts
function allFilesIn(folder: string): Array<string> {
    const children: Array<string> = fs.readdirSync(folder)
                                      .map(f => path.join(folder, f));
    const descendants: Array<string> = children
                                       .filter(f => fs.lstatSync(f).isDirectory())
                                       .map(allFilesIn)
                                       .flat();
    return [
        ...descendants,
        ...children.filter(f => fs.lstatSync(f).isFile())
    ];
}
```

第一行取出当前文件夹的所有直接子项路径，例如：

```text
["src/client", "src/server", "src/Main.ts", ...]
```

第二行是核心：先用 `isDirectory` 筛出子目录，再对每个子目录递归调用 `allFilesIn`，得到嵌套数组：

```ts
[["src/client/MyClient.ts", ...], ["src/server/MyServer.ts", ...], ...]
```

于是调用 `.flat()` 将二维数组拍平为一维数组：

```ts
["src/client/MyClient.ts", ..., "src/server/MyServer.ts", ...]
```

（这种先 `map` 再拍平的模式非常常见，数组还提供了 `flatMap` 方法把这两步合二为一。）最后把当前目录中非文件夹的普通文件并入结果返回。

任务的其余部分同样完全用 `map` / `filter` / `reduce` 完成。先过滤出 `.ts` 文件：

```ts
const filenames: Array<string> = allFilesIn(".").filter(endsWith(".ts"));
```

接着读取每个文件的内容并按行切分：

```ts
const fileContents: Array<Array<string>> = filenames.map(f => {
    try {
        const data = fs.readFileSync(f, { encoding: "utf8", flag: "r" });
        return data.split("\n");
    } catch (e) {
        console.error(e);
        return [];
    }
});
```

把二维行数组拍平为一维行数组：

```ts
const lines: Array<string> = fileContents.flat();
```

最后从每行拆出非空单词并拍平：

```ts
const words: Array<string> = lines.map(line => line.split(/\W+/).filter(s => s.length > 0))
                                  .flat();
```

（这里的 `split(/\W+/)` 使用了正则表达式来匹配连续的非单词字符分隔符，正则表达式将在 [Lec 12 文法与解析](./lec12.md) 中详细讨论。）

至此，我们已经拿到了项目中所有 TypeScript 文件的全部单词——正如承诺的那样，显式控制语句已彻底消失。这种把多次 `map` / `filter` / `reduce` 串联起来的方法链式调用（method chaining），正是函数式序列处理的常见模式。

## 抽象控制流的优势与跨语言对照

使用 `map`、`filter` 和 `reduce` 往往能使代码更简短清晰，让程序员把注意力集中在计算的核心逻辑上，而不是循环边界、分支和下标计数器等机械细节。这一模式极其有效，Google 正是以它为核心设计了在大规模计算机集群上处理海量数据的分布式系统 **MapReduce**。

::: example 阅读练习：用 `map/filter/reduce` 改写 `productOfOdds`
考虑用循环计算数组中所有奇数之积的函数：

```ts
function productOfOdds(array: Array<number>): number {
    let result = 1;
    for (let x of array) {
        if (x % 2 === 1) {
            result *= x;
        }
    }
    return result;
}
```

假设作用域内定义了如下辅助常量与函数：

```ts
const x: number = 5;
const y: number = 8;

function isOdd(x: number): boolean { return x % 2 === 1; }
const xIsOdd: boolean = x % 2 === 1;
function alwaysOdd(x: number): number { return isOdd(x) ? x : 1; }
function identityFunction(x: number): number { return x; }
function sum(x: number, y: number): number { return x + y; }
const identity = (x: number) => x;
function product(x: number, y: number): number { return x * y; }
function alwaysTrue(x: number): boolean { return true; }
```

判断以下五种链式写法能否替代 `productOfOdds` 中的返回值表达式：

1. `array.map(identityFunction).filter(isOdd).reduce(product, 1)`
   - **正确（correct）**：恒等映射保留原元素，过滤出 `x % 2 === 1` 的元素后以初值 `1` 连乘，结果完全等价。
2. `array.map(identity).filter(alwaysTrue).reduce(product, 1)`
   - **无报错但结果错误（no error but wrong answer）**：`alwaysTrue` 保留了偶数，把所有元素都乘进结果中。
3. `array.map(x).filter(alwaysOdd).reduce(product, 1)`
   - **静态错误（static error）**：`x` 是数字 `5` 而不是函数；且 `alwaysOdd` 返回 `number` 而非 `filter` 要求的 `boolean`。
4. `array.map(alwaysOdd).filter(alwaysTrue).reduce(product, 1)`
   - **正确（correct）**：`alwaysOdd` 把偶数替换成乘法单位元 `1`、奇数保持不变，因此全部相乘后的结果恰好等于所有奇数之积。
5. `array.map(identityFunction).filter(xIsOdd).reduce(x*y, 1)`
   - **静态错误（static error）**：`xIsOdd` 是布尔值、`x*y` 是数字，均不是函数。
:::

### 在 TypeScript 中避免显式循环

Python 通过列表推导式（list comprehension）非常方便地提供 `filter` 和 `map`：

```python
doubleOdds = [x * 2 for x in arr if x % 2 == 1]
```

这等价于 TypeScript 的：

```ts
const doubleOdds = arr.filter(x => x % 2 === 1).map(x => x * 2);
```

在 Python 中，推导式适用于任何可迭代源，并且还可以构造集合和字典：

```python
arr = [4, 7, 5, 6, 7, 4]
{x for x in arr if x > 5}
# => 集合 {6, 7}

input = {'apple': 'red', 'banana': 'yellow'}
{value: key for key, value in input.items()}
# => 键值反转的字典 {'red': 'apple', 'yellow': 'banana'}
```

在 TypeScript 中也能写出同样简洁的地道代码：

```ts
const arr = [4, 7, 5, 6, 7, 4];
new Set(arr.filter(x => x > 5));
// => Set { 6, 7 }

const input = new Map([['apple', 'red'], ['banana', 'yellow']]);
new Map([...input.entries()].map(entry => entry.reverse() as [string, string]));
// => Map { 'red' => 'apple', 'yellow' => 'banana' }
```

拆解一下上述反转 `Map` 的步骤：

1. `Map` 构造函数接收一系列二元数组（每个数组首元素为键、次元素为值）；
2. `Map.entries()` 返回一个遍历 `[key, value]` 二元数组的可迭代对象；
3. 由于 JS/TS 仅在 `Array` 上提供 `map` 和 `filter`（而不是所有可迭代对象上都有），我们用展开运算符 `...` 将条目收集进数组；
4. 对该数组调用 `map`，把每个 `[key, value]` 反转为 `[value, key]`，再传入 `new Map(...)`。

正如地道的 Python 会用推导式而非 `for` 循环去过滤和映射数据，地道的 TypeScript 也会配合 `Map.entries`、`Array.entries`、`.some`、`.every` 等方法使用 `map` 和 `filter`。每当想写循环和下标计数器时，请先考虑这些工具。

### 数据库查询对照示例

假设有一个包含数码相机对象的数组 `cameras`（每个对象有 `brand`、`pixels`、`cost` 等属性）。用 `map` / `filter` / `reduce` 可以直接表达如下查询：

```ts
// Nikon 销售的最高像素是多少？
cameras.filter(camera => camera.brand === "Nikon")
       .map(camera => camera.pixels)
       .reduce((x, y) => Math.max(x, y));
```

关系型数据库同样采用 `map` / `filter` / `reduce` 范式（在关系代数与 SQL 中分别对应投影 project、选择 select 和聚合 aggregate）：

```sql
select max(pixels) from cameras where brand = "Nikon"
```

其精确对应关系为：

- `cameras` 是数据行序列；
- `where brand = "Nikon"` 对应 `filter`；
- `pixels` 列投影对应 `map`；
- `max` 聚合对应 `reduce`。

## 总结与三大软件目标

拉远视角看，本讲的主题正是**函数式编程（functional programming）**：用不可变数据和纯函数操作来建模问题并构建系统，而非依赖可变状态和带副作用的操作。由于函数在 TypeScript 中是一等公民，编写能够抽象掉控制语句的高阶函数非常自然。Haskell、Scala、OCaml 等语言深度践行函数式编程，而 Swift、Ruby 等许多现代语言也广泛吸纳了它的思想。

函数式编程使代码全面贴合软件构造的三大目标：

- **避免 Bug（Safe from bugs）**：更多的不可变数据大大降低了代码产生意外副作用与别名冲突的风险。
- **易于理解（Easy to understand）**：用 `map`、`filter`、`reduce` 组成的链式管道替代层层嵌套的 `for` 与 `if`，让计算意图一目了然。
- **便于修改（Ready for change）**：函数式风格促使代码语法直接贴合问题语义，让开发者聚焦计算本质，代码结构也更容易随问题模型同步演进。

::: insight
`map`、`filter` 和 `reduce` 的真正价值不在于少写几行循环，而在于限制每一步能做的事情：变换、筛选与归约的意图被清晰拆开。只要传入的回调避免隐藏副作用，这种约束就能让数据流更容易组合、测试与并发化。
:::
