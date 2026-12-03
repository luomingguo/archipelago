---
title: 用接口、泛型、枚举与函数定义 ADT
type: lecture
lecture: 8
tags: [接口, 子类型, 泛型, 枚举, 抽象数据类型]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/classes/08-interfaces-subtyping/'
---
# Lec 8 用接口、泛型、枚举与函数定义 ADT（Defining ADTs with Interfaces, Generics, Enums, and Functions）

## TL;DR

- 接口（`interface`）只声明 ADT 的公开操作签名与规格，将抽象边界从具体实现类剥离，使多种表示得以在同一程序中共存。
- 行为子类型要求子类型规格至少与父类型一样强（不加强前置条件、不削弱后置条件）；TypeScript 结构子类型只检查形状，无法自动校验语义或不可变性。
- 类继承会连带继承私有表示并引发表示耦合，应优先使用接口；方法调用按动态类型派发，静态检查则依据静态类型。
- 泛型支持参数化定义一族 ADT，枚举适合有限不可变常量集，Getter/Setter 与工厂函数可进一步隐藏实现类。

## ADT 的多样化定义方式与学习目标

本讲系统梳理在 TypeScript（以及软件工程通用语境）中定义抽象数据类型的多种语言机制，包括：

- **接口（Interfaces）**：将 ADT 的公开接口与其具体实现彻底分离；
- **泛型（Generic types）**：借助类型参数定义一整族参数化的 ADT；
- **枚举（Enumerations）**：定义只有少数有限不可变值的 ADT；
- **操作不透明类型的全局函数（Global functions on an opaque type）**：在 TypeScript 中较少见，但在非面向对象语言（如 C）中十分常见。

同时，我们还会探讨**子类型（subtyping）**——一种完全由规格强弱决定的类型关系，并将其与涉及内部表示继承的**子类化/继承（subclassing）**严格区分开来。

完成本讲学习后，你应当能够：

- 熟练使用类、接口、泛型和枚举定义 ADT；
- 准确判断一个类型是否是另一个类型的行为子类型。

## 接口

TypeScript 的 `interface` 是表达抽象数据类型的有力语言机制。接口是一份**不含方法体的方法签名列表**；当某个类在其 `implements` 子句中声明该接口并为其中全部方法提供实现体时，即实现了该接口。

用接口定义 ADT 的显著优势有两点：
1. **彻底的契约隔离**：接口只包含客户端需要知道的规格，里面根本不存在内部表示（甚至没有私有字段）。客户端只需阅读接口即可理解 ADT，绝不会无意中依赖任何内部实现细节。
2. **多实现共存**：同一个程序中可以同时存在实现同一接口的多个不同表示类。而在 [Lec 6](./lec6.md#示例用不同表示实现-mystring) 中仅用单个类定义 `MyString` 时，两种表示无法在同一个程序里共存。

TypeScript 静态检查会自动拦截不少实现错误（例如漏写接口方法或返回值类型不匹配），但**编译器无法替你检查方法体是否遵守注释中写明的语义规格**。

### TypeScript 接口的语法规则

- 语法上，接口只声明 ADT 的公开方法签名与公开成员签名，每条方法签名以分号结束；
- 接口**不能包含任何表示信息**——不能声明 `private` 字段，也不能包含方法体；
- 接口**不应包含**抽象函数（AF）、表示不变式（RI）或防表示暴露论证，因为这些都依赖于具体的内部表示；
- 因为接口没有内部表示，TypeScript 禁止直接用 `new` 实例化接口（例如 `new ArrayLike<number>()` 是静态错误），必须实例化具体实现类（如 `new Array<number>()`）。

::: example 阅读练习：TypeScript interfaces（审查 `Curve` 与 `ArrayCurve`）
考察下面表示平面上不可变曲线的接口与实现类：

```ts
      /** Represents an immutable curve in the plane. */
      interface Curve {

          /** @returns true if the point (x,y) lies on this curve */
          contains(x: number, y: number): boolean;

          /** @returns a curve formed by connecting this with that */
/* A */   join(that: Curve): ArrayCurve;

      }

      /** Implementation of Curve. */
      class ArrayCurve implements Curve {

          /** make a one-point curve */
          public constructor(x: number, y: number) { ... }

          /** @returns a curve formed by connecting this with that */
          public join(that: Curve): ArrayCurve { ... }

          /** @returns the total path length of this curve */
          public pathLength(): number { ... }

      }
```

逐条判断下列陈述真伪：

1. **标记 `A` 的那一行有问题，因为 `Curve` 提到了 `ArrayCurve`，而 `ArrayCurve` 又提到了 `Curve`，构成了循环依赖。**
   - **答案**：**False**。TypeScript 完全允许类和接口之间互相引用（递归或互递归类型非常常见且合法）。
2. **标记 `A` 的那一行有问题，因为它不具备表示独立性。**
   - **答案**：**True**。`Curve` 接口把返回类型写死成了具体实现类 `ArrayCurve`，迫使所有客户端知晓并依赖 `ArrayCurve` 这一特定实现；正确做法是返回 `Curve`。
3. **`ArrayCurve` 没有正确实现 `Curve`，因为它缺少 `contains()` 方法。**
   - **答案**：**True**。`ArrayCurve` 声明了 `implements Curve`，却没有提供 `contains` 的实现，这会直接触发静态编译错误。
4. **`ArrayCurve` 没有正确实现 `Curve`，因为它包含了一个 `Curve` 中没有的方法 `pathLength`。**
   - **答案**：**False**。实现类可以自由提供接口之外的额外方法，只要完整实现了接口要求的所有方法且满足规格即可。
:::

## 子类型

回顾类型的基本定义：类型是一组值及与之关联的操作。以 TypeScript 内置接口 [`ArrayLike`](https://typhonjs-typedoc.github.io/ts-lib-docs/2023/esm/interfaces/ArrayLike.html) 为例，它定义了 `length` 和 `[..]` 索引操作。没有任何对象本身的运行时类型是 `ArrayLike`，所有合法的 `ArrayLike` 值要么是 `string`，要么是 `Array`，要么是其他实现了这些操作的类的实例。

::: definition 子类型（Subtype）与行为替换原则
**子类型**本质上是**父类型（supertype）**的子集，例如 `string` 和 `Array` 都是 `ArrayLike` 的子类型。“**`B` 是 `A` 的子类型**”的含义是：**每一个 `B` 都是一个 `A`**；从规格角度看，即**每一个 `B` 都满足 `A` 的规格要求**。

因此，只有当 **`B` 的规格至少和 `A` 一样强**（前置条件不比 `A` 更强，后置条件不比 `A` 更弱）时，`B` 才能成为 `A` 的真正子类型。
:::

当类 `B` 实现接口 `A` 时，TypeScript 编译器会自动强制满足其中一部分要求——检查 `A` 中的每个方法是否都在 `B` 中以[兼容的类型签名](https://www.typescriptlang.org/docs/handbook/type-compatibility.html#comparing-two-functions)出现。但编译器**无法**检查我们是否在逻辑上削弱了规格（比如收紧方法的前置条件、放宽后置条件，或违背接口承诺的不可变性）。因此，在 TypeScript 中声明子类型时，程序员必须亲自确保子类型规格至少与父类型一样强。

### 显式声明子类型：`implements` 与 `extends`

类实现接口使用 `implements`：

```ts
class MyArray<Element> implements ArrayLike<Element> {
    ...
}
```

即使不能用 `new` 实例化 `ArrayLike`，我们依然可以用 `ArrayLike` 作为变量、参数或返回值类型，只要最终用具体实现类对象（如 `MyArray`）初始化即可。

接口继承另一个接口成为其子类型则使用 `extends`：

```ts
interface ReversibleArrayLike<Element> extends ArrayLike<Element> {
    // 继承 ArrayLike 已有操作的签名与规格，并新增操作：

    /** Reverse this array, mutating it in place. */
    reverse(): void;
}
```

子接口同样不提供实现体，但它可以通过收紧已有操作规格或添加新操作（如这里的 `reverse()`）来加强类型规格。

### TypeScript 的结构子类型

TypeScript 还支持另一种隐式的子类型机制——[**结构子类型（structural subtyping）**](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)。使用结构子类型时，`B` 不必在声明中写 `implements A` 或 `extends A`；只要 `B` 至少提供了 `A` 所要求的全部公共方法和公共属性且类型兼容，TypeScript 就把 `B` 视为 `A` 的子类型。

```ts
interface A {
    foo(): void;
}

class B {
    foo(): void { console.log("ok"); }
}

const a: A = new B(); // 合法：B 结构上满足 A
```

结构子类型在 TypeScript 中非常便利，但它也在类型安全上留了一道**漏洞**：只要结构形状匹配，哪怕 `B` 的行为规格与 `A` 冲突，编译器也放行。[`ReadonlyArray`](https://typhonjs-typedoc.github.io/ts-lib-docs/2023/esm/interfaces/ReadonlyArray.html) 与 `Array` 的关系就是经典例子：

- `ReadonlyArray` 拥有 `Array` 的全部观察者和生成者方法，只是省略了修改者方法；因此 `Array` 是 `ReadonlyArray` 的结构子类型：
  ```ts
  const readonlyArr: ReadonlyArray<number> = [1, 2, 3];
  readonlyArr.push(5);
  // 静态错误：property 'push' does not exist on type 'readonly number[]'
  ```
- 反过来则不允许，`ReadonlyArray` 不是 `Array` 的子类型：
  ```ts
  const arr: Array<number> = readonlyArr; // 静态错误！缺少 mutator 方法
  ```

::: pitfall 结构子类型与别名导致的“假不可变”漏洞
如果先创建一个可变数组并保留其别名，再赋给 `ReadonlyArray`：
```ts
const arr: Array<number> = [1, 2, 3];
const readonlyArr: ReadonlyArray<number> = arr;
arr.push(4);
console.log(readonlyArr); // 打印 1,2,3,4
```
尽管 `Array` 是 `ReadonlyArray` 的**结构子类型**，它却**不是真正的行为子类型**——因为 `Array` 契约并不保证不可变性！因此，构造可变集合后转为 `ReadonlyArray`/`ReadonlyMap`/`ReadonlySet` 时，务必丢弃所有指向原可变集合的别名。
:::

::: example 阅读练习：不可变形状 vs. 可变形状子类型（Immutable shapes & Mutable shapes）

1. **Immutable shapes（不可变正方形是不可变矩形的子类型吗？）**：
   ```ts
   /** An immutable rectangle. */
   interface ImmutableRectangle {
       /** @returns the width of this rectangle */
       getWidth(): number;
       /** @returns the height of this rectangle */
       getHeight(): number;
   }

   /** An immutable square. */
   class ImmutableSquare implements ImmutableRectangle {
       private readonly side: number;
       public constructor(side: number) { this.side = side; }
       public getWidth(): number { return this.side; }
       public getHeight(): number { return this.side; }
   }
   ```
   - `ImmutableSquare.getWidth()` 是否满足 `ImmutableRectangle.getWidth()` 规格？**Yes**。
   - `ImmutableSquare.getHeight()` 是否满足 `ImmutableRectangle.getHeight()` 规格？**Yes**。
   - 整个 `ImmutableSquare` 规格是否满足 `ImmutableRectangle` 规格？**Yes**。每个不可变正方形都有确定的宽高且永不改变，完全满足不可变矩形的契约。

2. **Mutable shapes（可变正方形是可变矩形的子类型吗？）**：
   现在为可变矩形增加修改者方法 `setSize(width: number, height: number): void`（把矩形尺寸设为 `width × height`）。考察 `MutableSquare.setSize` 的三种候选规格，判断哪一种能合法加强 `MutableRectangle.setSize()`：
   - **候选 1**：`Set this square's dimensions to width x height. Requires width = height.`
     - **答案**：**No – stronger precondition（非法：加强了前置条件）**。父接口允许 `width != height`，子类型不能额外限制输入。
   - **候选 2**：`Set this square's dimensions to width x height. @throws Error if width != height`
     - **答案**：**No – specifications are incomparable（非法：规格不可比较）**。父接口在 `width != height` 时保证成功修改尺寸；候选 2 却在此情况下抛出异常而不修改尺寸，两者的允许结果集互不包含。
   - **候选 3**：`If width = height, set this square's dimensions to width x height. Otherwise, new dimensions are unspecified.`
     - **答案**：**No – weaker postcondition（非法：削弱了后置条件）**。前置条件相同，但在 `width != height` 时不再保证最终尺寸等于 `width × height`，违背了父接口的承诺。

   结论：**可变正方形不是可变矩形的行为子类型！** 数学上的继承关系一旦遇到可变状态（mutability）往往不再成立。
:::

## 示例：用接口重构 `MyString`

回到 [Lec 6](./lec6.md#示例用不同表示实现-mystring) 的 `MyString`。把 `MyString` 改写为接口后，我们就能在同一个程序中共存多个实现：

```ts
/**
 * MyString represents an immutable sequence of characters.
 */
interface MyString {

    /**
     * @returns number of characters in this string
     */
    length(): number;

    /**
     * @param i character position (requires 0 <= i < string length)
     * @returns character at position i
     */
    charAt(i: number): string;

    /**
     * Get the substring between start (inclusive) and end (exclusive).
     * @param start starting index
     * @param end ending index. Requires 0 <= start <= end <= string length.
     * @returns string consisting of charAt(start)...charAt(end-1)
     */
    substring(start: number, end: number): MyString;
}
```

简单实现 `SimpleMyString` 与共享底层数组的优化实现 `FastMyString` 都可以声明 `implements MyString`（并使用 TypeDoc 的 [`@inheritdoc`](https://typedoc.org/documents/Tags.__inheritdoc_.html) 标记继承接口方法上的规格文档）。注意看两个类如何在统一接口下采用截然不同的内部表示策略：`SimpleMyString` 每次调用 `substring` 时都通过 `slice` 分配一块独立的新数组，逻辑简单直观；而 `FastMyString` 则多维护了 `start` 和 `end` 两个边界索引，使 `substring` 无需拷贝字符数组就能在 $O(1)$ 时间内构造新视图：

```ts
class SimpleMyString implements MyString {

    private a: Uint16Array;

    public constructor(s: string) {
        this.a = new Uint16Array(s.length);
        for (let i = 0; i < s.length; ++i) {
            this.a[i] = s.charCodeAt(i);
        }
    }

    /** @inheritdoc */
    public length(): number {
        return this.a.length;
    }

    /** @inheritdoc */
    public charAt(i: number): string {
        return String.fromCharCode(this.a[i]);
    }

    /** @inheritdoc */
    public substring(start: number, end: number): MyString {
        const that = new SimpleMyString("");  // make a temporarily-empty object
        that.a = this.a.slice(start, end);    // ... and immediately replace its array
        return that;
    }
}

class FastMyString implements MyString {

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

    /** @inheritdoc */
    public length(): number {
        return this.end - this.start;
    }

    /** @inheritdoc */
    public charAt(i: number): string {
        return String.fromCharCode(this.a[this.start + i]);
    }

    /** @inheritdoc */
    public substring(start: number, end: number): MyString {
        const that = new FastMyString(""); // make a temporarily-empty object
        that.a = this.a;                   // ... and immediately replace its instance variables
        that.start = this.start + start;
        that.end = this.start + end;
        return that;
    }
}
```

如果客户端直接通过构造函数创建实例：

```ts
const s: MyString = new FastMyString("good morning");
console.log("The first character is: " + s.charAt(0));
```

这就打破了我们辛辛苦苦建立的抽象屏障：由于接口不能包含构造函数，客户端不得不指名道姓地写出具体类 `FastMyString`，且接口无法在静态层面保证所有实现都提供相同的构造函数。解决办法是改用**工厂函数（factory function）**作为创建者：

```ts
/**
 * @param s
 * @returns MyString representing the sequence of characters in s
 */
function makeMyString(s: string): MyString {
    return new FastMyString(s);
}

const s: MyString = makeMyString("good morning");
console.log("The first character is: " + s.charAt(0));
```

当然，完全隐藏实现类是一种权衡——有时客户端确实需要根据性能特征显式挑选不同的实现类。例如在对大量短文本做频繁拼接或解析的场景里，调用方可能需要显式选用面向切片优化的 `FastMyString`（其内部 `substring` 只记录新的起止下标而不复制底层 `Uint16Array`，从而避免产生大量临时字符数组拷贝），而在对内存局部性或极简调试更敏感的模块里则可以选用 `SimpleMyString`。不管底层如何选择或替换，只要工厂函数和客户端变量都统一声明为 `MyString` 接口类型，就能在不改动调用逻辑的前提下自由切换实现；这同时意味着：客户端代码依然只依赖接口契约，而具体的性能调优决策则集中在创建对象的少数工厂位置，从而兼顾了抽象隔离与运行效率——这正是面向接口编程在大型系统演进中最核心的工程收益。更进一步来看，接口还允许在同一个程序运行期混用不同实现的对象（例如一个 `SimpleMyString` 与一个 `FastMyString` 同时存入同一个 `Array<MyString>` 数组中），调用方只需统一针对接口方法编程而完全无感底层差异；而对于所有只面向 `MyString` 接口编写的单元测试套件来说，同一组测试用例无需改动一行代码就可以同时验证 `SimpleMyString` 和 `FastMyString` 两个截然不同的底层实现是否都忠实履行了接口契约。

::: example 阅读练习：Code review（审查 `FastMyString`）
逐一判断针对上面 `FastMyString` 代码的五条代码审查意见是否有道理：

1. **应当编写抽象函数（AF）文档注释**：**True**。未说明如何用 `a`、`start`、`end` 解释出字符序列。
2. **应当编写表示不变式（RI）文档注释**：**True**。未写明 `0 <= start <= end <= a.length` 等合法范围约束。
3. **rep 字段应当声明为 `readonly` 防止被重新赋值**：**True**。`FastMyString` 是不可变 ADT，将字段标为 `readonly` 能静态防止误修改（为配合 `readonly`，可改为通过带默认/可选参数的构造函数或内部辅助方法初始化 `that`，避免构造空对象后再重新赋值字段）。
4. **`charAt` 的规格暴露了 rep 中存储着单个字符，不应该这样写**：**False**。`charAt` 谈论的是抽象字符串中第 `i` 个位置的字符，完全没有提及底层 `Uint16Array` 表示。
5. **`charAt` 实现在 `i` 大于字符串长度时应该表现得更友好**：**False**。`MyString.charAt` 的规格明确将 `0 <= i < length` 列为前置条件，不保证越界调用时的行为。
:::

## 为什么要用接口

即使并非每个类都必须配套接口，在真实工程中引入接口通常出于以下五项充分理由：

1. **同时面向编译器与人类读者的文档**：接口既帮编译器捕捉签名漏实现错误，也让人类读者直接聚焦“做什么”而不被私有字段与方法体干扰；
2. **支持按性能权衡替换实现**：不同场景需要不同复杂度权衡，面向接口编程允许通过局部改动无缝替换底层数据结构；
3. **支持欠定规格下的多样化实现**：例如有限集合的接口不规定迭代顺序，允许某些实现内部保持有序以加速有序导出，而另一些实现用哈希追求 $O(1)$ 查询；
4. **同一个类的多重视角**：一个类可以 `implements` 多个接口（如下拉列表 UI 控件既实现 `Widget` 接口又实现 `List` 接口）；
5. **不同可信度/复杂度的实现分层**：可以先保留一份简单、极易验证正确的参考实现，再按风险需求选用更复杂的高性能实现。

::: example 阅读练习：Interface + implementation 1–6（拆分 `Rational` 为接口与实现类）
假设原本有一个有理数类 `class Rational`，现在拆分为 `interface Rational` 和实现类 `class IntFraction implements Rational`。判断下面 6 个代码片段在 ADT 中的角色，以及拆分后应当放在哪里：

1. `private readonly numerator: number; private readonly denominator: number;`
   - **角色**：**rep（内部表示）**；**放置位置**：**仅实现类 `IntFraction`**。
2. `//   denominator > 0` 与 `//   numerator and denominator are relatively prime`
   - **角色**：**rep invariant（表示不变式）**；**放置位置**：**仅实现类 `IntFraction`**。
3. `//   AF(numerator, denominator) = numerator / denominator`
   - **角色**：**abstraction function（抽象函数）**；**放置位置**：**仅实现类 `IntFraction`**。
4. `/** @param that another Rational @returns a Rational equal to (this / that) */`
   - **角色**：**specification（规格）**（描述一个 **producer** 操作）；**放置位置**：**接口 `Rational`**（实现类可使用 `@inheritdoc` 继承该规格）。
5. `isZero(): boolean`
   - **角色**：**observer（观察者）**、**specification（规格签名）**；**放置位置**：**接口与实现类两者都有（both）**（接口声明签名，实现类声明公开方法头并附带方法体）。
6. `return this.numerator === 0;`
   - **角色**：**observer（观察者方法体的实现）**；**放置位置**：**仅实现类 `IntFraction`**。
:::

## 继承（Subclassing）

实现接口是构建子类型的一种途径；另一种你或许在 Python 中见过（`class SpottedTurtle(Turtle): ...`）的技术叫做**继承/子类化（subclassing）**。在 TypeScript 中写作 `class SpottedTurtle extends Turtle { ... }`，它意味着子类会：

- 自动继承父类的所有实例方法**及方法体**；
- 可以**重写（override）**继承来的方法体；
- **同时继承父类的私有内部表示（rep）**；
- 可以添加新的实例方法和表示字段。

与 `implements` 接口一样，继承 `extends` 也蕴含子类型关系：子类规格必须至少与父类一样强。然而，由于子类同时继承了父类的内部表示，多年 API 设计实践揭示了继承的严重隐患（详见 [6.005 关于 subclassing 的讨论](http://web.mit.edu/6.005/www/fa14/classes/14-inheritance/#subclassing)）：

- **表示暴露**：父类与所有子类共享内部表示；
- **表示依赖**：父类与子类实现相互耦合；
- **不变式破坏**：父类与子类可能无意间破坏对方依赖的 rep 不变式。

要让继承安全且可维护，父类必须同时维护两份契约——一份给外部客户端，另一份给子类继承者。使用接口则完全不存在这些问题。

### 方法重写与动态派发

尽管工程上应尽量避免自己设计类继承体系，但在 TypeScript 中我们依然离不开一个基本事实：**每个类都隐式继承自 `Object`**，从而自动继承了 `toString()` 等方法。默认的 `Object.toString()` 对调试毫无帮助：

```ts
const fms: FastMyString = new FastMyString("hello");
fms.toString(); // "[object Object]"
```

重写 `toString()` 后：

```ts
class FastMyString implements MyString {
    ...
    public toString(): string {
        let s = "";
        for (let i = 0; i < this.length(); ++i) {
            s += this.charAt(i);
        }
        return s;
    }
}
```

`fms.toString()` 会返回 `"hello"`。现在考虑把对象存进父类型变量 `obj: Object`：

![快照图：变量 fms（静态类型 FastMyString）与变量 obj（静态类型 Object）均指向同一个 FastMyString("hello") 对象](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6102-lec8-snap-dynamic-dispatch.svg)

```ts
const obj: Object = new FastMyString("hello");
obj.toString(); // 返回什么？
```

表面上看有歧义：`Object` 自己也有 `toString()`，究竟调哪个？**动态派发（dynamic dispatch）**规则给出了明确答案——**运行时调用的方法实现取决于对象实际的动态类型，而不是引用的静态类型**。因为 `obj` 在运行时指向 `FastMyString` 实例，所以 `obj.toString()` 依然调用 `FastMyString` 的实现并返回 `"hello"`。

### 静态检查依赖静态类型

反过来，如果调用一个 `Object` 上不存在的方法：

```ts
const obj: Object = new FastMyString("hello");
obj.charAt(0); // 静态错误！
```

尽管运行时 `obj` 指向的对象确实有 `charAt`，但由于 `obj` 的**静态类型**是 `Object`（它完全可能在运行时指向 `Set` 或 `Date`），TypeScript 编译器会拒绝编译 `obj.charAt(0)`。静态类型检查必须保证：任何通过编译的方法调用，在运行时对所有可能的动态类型都一定存在。

::: example 阅读练习：静态类型、动态派发与类型赋值

1. **Static vs. dynamic types**：
   ```ts
   let arr: ReadonlyArray<string> = ["abc"];
   let obj: Object = arr;
   ```
   - `arr` 的静态类型：`ReadonlyArray<string>`；动态类型：`Array<string>`。
   - `obj` 的静态类型：`Object`；动态类型：`Array<string>`。

2. **Static typing vs. dynamic dispatch**：
   在上述代码后分别接下列 4 个表达式，结果如何？
   - `arr.toString()` → **returns `"abc"`**（`Array.toString()` 将单个元素转为 `"abc"`）。
   - `obj.toString()` → **returns `"abc"`**（`Object` 声明了 `toString()`，通过静态检查；运行时动态派发到 `Array.toString()`）。
   - `arr.length` → **returns `1`**（`ReadonlyArray` 声明了 `length`）。
   - `obj.length` → **static error – won't compile**（`Object` 类型上不存在 `length` 属性）。

3. **Assignment**：
   在同样声明（`let arr: ReadonlyArray<string> = ["abc"]; let obj: Object = arr;`）后分别执行：
   - `arr = obj;` → **static error – won't compile**（`Object` 不是 `ReadonlyArray<string>` 的子类型）。
   - `arr = obj as ReadonlyArray<string>;` → **legal but no effect – arr and obj are aliases**（`as` 类型断言通过编译，且运行时 `obj` 确实指向该数组，赋值后两者依然指向同一对象）。
   - `obj = "abc";` → **obj now points to a string object**（`string` 是 `Object` 的子类型）。
   - `arr = "abc";` → **static error – won't compile**（`string` 虽然是 `ArrayLike<string>`，但不包含 `ReadonlyArray<string>` 的 `map`、`slice` 等方法）。
:::

## 泛型

**泛型类型（generic type）**指规格中使用了占位类型参数、由客户端在后续使用时填入具体类型的参数化类型。以集合为例，我们不必分别为 `Set<string>`、`Set<number>` 编写重复代码，只需定义一套泛型接口 `MySet<Element>`（按惯例，类型参数首字母大写，也可命名为 `T` 或更具描述性的 `Element`）：

```ts
/**
 * A mutable set.
 * @template Element type of elements in the set
 */
interface MySet<Element> {

    /**
     * Get size of the set.
     * @returns the number of elements in this set
     */
    size(): number;

    /**
     * Test for membership.
     * @param e an element
     * @returns true iff this set contains e
     */
    has(e: Element): boolean;

    /**
     * Modifies this set by adding e to the set.
     * @param e element to add
     */
    add(e: Element): void;

    /**
     * Modifies this set by removing e, if found.
     * If e is not found in the set, has no effect.
     * @param e element to remove
     */
    delete(e: Element): void;
}
```

注意规格完全用抽象集合语义编写，不涉及任何具体实现细节。对应的创建者操作可以用泛型工厂函数实现：

```ts
/**
 * Make an empty set.
 * @template Element type of elements in the set
 * @returns a new set instance, initially empty
 */
function makeMySet<Element>(): MySet<Element> { ... }
```

调用时如 `const strings: MySet<string> = makeMySet();`，TypeScript 会自动推断 `Element` 为 `string`。语法上，独立函数需要在函数名后显式声明 `<Element>`，而接口内部的方法无需重复声明，因为外层 `interface MySet<Element>` 已经引入了该类型参数。

泛型同样适用于普通辅助函数。例如将 [Lec 4](./lec4.md) 中的空值合并断言封装成泛型函数 `assertDefined`：

```ts
/**
 * Assert that a value isn't undefined
 * @template T type to be narrowed
 * @param val value that may be undefined
 * @param message information to display if error is thrown
 * @returns the defined value
 * @throws error if the value is undefined
 */
function assertDefined<T>(val: T | undefined, message?: string): T {
    return val ?? assert.fail(message);
}

const temperatures = [99.4, 95.2, 100];
const firstTemp: number = assertDefined(temperatures[0]); // temperatures[0] 类型为 number | undefined
```

### 实现泛型接口的两种方式

1. **泛型接口 + 非泛型实现**：用具体类型替换 `Element`。例如只表示数字 `0..9` 集合的 `DigitSet`：
   ```ts
   /** represents a mutable set drawn from the digits {0...9} */
   class DigitSet implements MySet<number> {
       private readonly digitInSet: Array<boolean> = [
           false, false, false, false, false,
           false, false, false, false, false
       ];
       public has(e: number): boolean {
           this.checkRep();
           return this.digitInSet[e];
       }
       public add(e: number): void {
           this.digitInSet[e] = true;
           this.checkRep();
       }
       ...
   }
   ```
   显然，这种基于布尔数组下标的表示无法直接推广到 `MySet<string>`。
2. **泛型接口 + 泛型实现**：实现类本身继续保留类型参数：
   ```ts
   class HashSet<Element> implements MySet<Element> {
       ...
   }
   ```
   在 `HashSet` 内部代码对 `Element` 的具体类型一无所知，只能依赖泛型约束或通用于所有类型的基本操作。

::: example 阅读练习：泛型实现、子类型规格调整与隐藏实现类

1. **Implementing generics（诊断三段泛型代码）**：
   - 代码 1：`class IntSet implements MySet<number> { public has(e: Element): boolean { ... } }`
     - **答案**：**第 2 行报错——`Element` 未定义（`error on line 2 – Element is not defined`）**。`IntSet` 已将 `MySet` 实例化为 `MySet<number>`，`has` 的参数应为 `e: number`。
   - 代码 2：`interface GrowingSet<Z> extends MySet<Element> { has(z: Z): boolean; }`
     - **答案**：**第 1 行报错——`MySet<Element>` 应当为 `MySet<Z>`（`error on line 1 – MySet<Element> should be MySet<Z>`）**。`GrowingSet` 的类型参数名是 `Z`，`Element` 未声明；改为 `MySet<Z>` 后第 1 行与第 2 行一致。
   - 代码 3：`class OrderedSet<Element> implements MySet<Element> { public has(e: Element): boolean { ... } }`
     - **答案**：**无错误（`no error`）**。这是标准的泛型类实现泛型接口写法。

2. **Changing the spec（`SimpleSet.pick()` 能否加强接口规格）**：
   已知 `MySet<Element>` 有欠定操作：
   ```ts
   /**
    * Picks an element from the set.
    * @returns an element in the set
    * @throws NoSuchElementError if set is empty
    */
   pick(): Element;
   ```
   `SimpleSet<Element> implements MySet<Element>` 内部使用 `private readonly elementList: Array<Element> = [];`，并希望改写 `SimpleSet.pick()` 的规格：
   - **新规格与 `MySet.pick()` 的强弱关系可以是**：**stronger than `MySet.pick()`** 或 **the same as `MySet.pick()`**（子类型规格必须至少与父类型一样强）。
   - **哪些 `@returns` 子句适合写入 `SimpleSet.pick()` 的规格？（多选）**
     - `@returns the element at the end of elementList` ❌（暴露了私有字段 `elementList`！）
     - `@returns the element at the end of the set` ❌（数学集合没有“末尾”概念！）
     - `@returns the element most recently added but not yet removed` ✅（用抽象行为历史加强后置条件，合法！）
     - `@returns the smallest element in the set` ❌（任意泛型 `Element` 不一定有大小序！）
     - `@returns an element in the set` ✅（与父接口保持相同后置条件，合法！）
   - **哪些 `@throws` 子句适合写入 `SimpleSet.pick()` 的规格？（多选）**
     - `@throws TypeError if the set is empty` ❌（抛出了与 `NoSuchElementError` 不兼容的异常类型）。
     - `@throws NoSuchElementError if the set is empty` ✅（保持不变）。
     - `@throws SetIsEmptyError if the set is empty`（其中 `SetIsEmptyError` 是 `NoSuchElementError` 的子类型）✅（更强的异常保证：任何 `SetIsEmptyError` 都是 `NoSuchElementError`）。

3. **Hiding the implementation class（隐藏实现类 `SimpleSet` 的 `emptySet` 创建者）**：
   - **如何声明 `emptySet` 操作？**
     - **答案**：在 `MySet` 接口**外部**声明泛型工厂函数 **`function emptySet<Element>(): MySet<Element>`**（接口不能包含构造函数或静态方法）。
   - **其函数体应当如何实现？**
     - **答案**：**`return new SimpleSet<Element>();`**（不能 `new MySet()`，也不能用 `return this` 或硬编码 `SimpleSet<string>`）。
:::

## 枚举

当一个 ADT 只包含**一组小而有限的不可变值**时——例如月份、星期几、罗盘方向或[线条端点样式](https://www.w3.org/TR/svg-strokes/#LineCaps)（`butt`、`round`、`square`）——最自然的做法是将全部取值定义为具名常量，即[**枚举（enumeration）**](https://www.typescriptlang.org/docs/handbook/enums.html)：

```ts
enum Month { JANUARY, FEBRUARY, MARCH, ..., DECEMBER }
const thisMonth = Month.MARCH;
```

`enum` 像 `class` 和 `interface` 一样定义一个新的类型名 `Month`，并定义一组等效于 `public static readonly` 的全大写常量值。枚举值可直接用 `===` 比较或放进 `switch` 语句：

```ts
if (day === Day.SATURDAY || day === Day.SUNDAY) {
    console.log("It's the weekend");
}

switch (direction) {
    case Direction.NORTH: return "polar bears";
    case Direction.SOUTH: return "penguins";
    case Direction.EAST:  return "elephants";
    case Direction.WEST:  return "llamas";
}
```

相比直接用魔数或普通字符串，枚举拥有更强的静态类型检查：

```ts
const firstMonth: Month = Day.MONDAY; // 静态错误：MONDAY 的类型是 Day，不是 Month
```

TypeScript 提供两种枚举：
- **[数值枚举（numeric enum）](https://www.typescriptlang.org/docs/handbook/enums.html#numeric-enums)**（默认）：底层 rep 为数字，从 `0` 开始递增（`JANUARY` 为 `0`，`FEBRUARY` 为 `1`，依此类推）；
- **[字符串枚举（string enum）](https://www.typescriptlang.org/docs/handbook/enums.html#string-enums)**：为每个成员显式初始化不同的字符串：
  ```ts
  enum Direction {
      NORTH = "north",
      SOUTH = "south",
      EAST = "east",
      WEST = "west"
  }
  ```
  虽然底层 rep 属于实现细节，但它会影响自动生成的 `toString()` 输出：打印 `Month.FEBRUARY` 得到 `1`，而打印 `Direction.EAST` 得到 `"east"`，因此字符串枚举在调试时往往更直观。

::: example 阅读练习：枚举安全性与枚举中的表示暴露

1. **Semesters（对比三种表示学期的方法）**：
   比较①直接传字符串字面量 `"Fall"`、②传 `const FALL = "Fall"`（参数类型仍为 `string`）、③使用 `enum Semester { IAP, SPRING, SUMMER, FALL }`（参数类型为 `Semester`）：
   - 字符串字面量无法快速失败，拼错成 `"FAll"` 不会触发静态错误 → **True**。
   - 命名字符串常量不安全，因为 `FALL = "Spring"` 可以重新赋值 → **False**（`const` 禁止重新赋值）。
   - 命名字符串常量无法快速失败，因为调用方仍可直接传入 `"Autumn"` 而无静态错误 → **True**（参数类型仍是 `string`）。
   - 枚举不安全，因为客户端可用 `new Semester("Autumn")` 造出新学期 → **False**（`enum` 无法用 `new` 实例化）。
   - 枚举不安全，因为客户端可传入另一个枚举 `Month.JANUARY` 而无静态错误 → **False**（不同枚举类型互不兼容，会报静态错误）。

2. **Rep exposure in enums（警惕 TypeScript 枚举的隐式 rep 泄露）**：
   - `function isStartOfYear(month: Month): boolean { return month === 0; }`
     - **编译与暴露判定**：**TypeScript 允许且不报错（allowed with no error）**，但**利用了表示暴露（exploits rep exposure）**——硬编码依赖 `Month.JANUARY` 的底层数字表示是 `0`。
   - `let x: number = Month.JANUARY + 1;`
     - **编译与暴露判定**：**TypeScript 允许且不报错（allowed with no error）**，但**利用了表示暴露（exploits rep exposure）**——把枚举值当数字做算术运算，一旦改用字符串枚举就会失效。
   - `let s: number = Direction.NORTH.length;`
     - **编译与暴露判定**：**TypeScript 允许且不报错（allowed with no error）**，但**利用了表示暴露（exploits rep exposure）**——直接把字符串枚举当成 `string` 访问 `.length`，依赖了底层表示。
:::

## Getter 与 Setter

无参观察者操作（如 `length(): number`）有时在语法上写成属性访问（如 `Array.length`、`Set.size`）会更符合习惯：

```ts
interface MyString {
    /**
     * the number of characters in this string
     */
    readonly length: number;
    ...
}
```

注意必须加上 `readonly`，防止客户端直接给 `s.length` 赋值。你可能会担心：这会不会强迫实现类必须拥有一个公开的 `length` 实例字段，从而破坏表示独立性？

在支持[**getter 与 setter**](https://www.typescriptlang.org/docs/handbook/2/classes.html#getters--setters) 的 TypeScript 中完全不会！借助 `get` 关键字，一个实现类可以动态计算，而另一个实现类可以直接存为字段，客户端代码完全无感知：

```ts
class FastMyString implements MyString {
    public get length(): number {
        return this.end - this.start;
    }
    ...
}

class SimpleMyString implements MyString {
    public readonly length: number;
    ...
}
```

对于允许看起来可重新赋值的可变属性，则可以成对定义 `get`（观察者）与 `set`（修改者），由 `setter` 在赋值时维持其他字段一致性并在输入非法时抛出异常。

## 非面向对象语言中的 ADT

定义 ADT 还有一种方式：一组作用于不透明数据类型的**全局函数**。这在 C 等非面向对象语言中非常典型，例如 C 标准库的文件 I/O：

```c
FILE* f = fopen("out.txt", "w"); // open a file for writing
fputs("hello", f);               // write to the file
fclose(f);                       // close the file
```

这里的 ADT 是不透明类型 `FILE`，`fopen`、`fputs` 和 `fclose` 是它的操作。尽管 C 没有类、方法和 `private` 访问控制，它依然实现了表示独立性：客户端只能通过这组函数操纵 `FILE*`，无法直接依赖其内部结构体布局。可见，**数据抽象是一种超越具体编程语言特性的通用设计模式**。

## TypeScript 中的 ADT 完整工具箱

至此我们补齐了在 TypeScript 中表达 ADT 各个概念的完整工具箱：

| ADT 概念 | TypeScript 中的实现方式 | 示例 |
| --- | --- | --- |
| 抽象数据类型 | 类（Class） | [`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date) |
| | 接口 + 实现类（Interface + class(es)） | [`ArrayLike`](https://typhonjs-typedoc.github.io/ts-lib-docs/2023/esm/interfaces/ArrayLike.html) 与 [`Array`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) |
| | 枚举（Enum） | [`PenColor`](https://web.mit.edu/6.102/www/sp26/psets/ps0/doc/enums/turtle.PenColor.html) |
| 创建者操作 | 构造函数（Constructor） | [`Array()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Array) |
| | 静态/工厂方法（Static/factory method） | [`Array.of()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/of) |
| | 常量（Constant） | [`Number.POSITIVE_INFINITY`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/POSITIVE_INFINITY) |
| 观察者操作 | 实例方法（Instance method） | [`String.charAt()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/charAt) |
| | 静态方法（Static method） | [`Object.entries()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries) |
| | Getter | [`Map.size`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/size) |
| 生成者操作 | 实例方法（Instance method） | [`String.trim()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/Trim) |
| | 静态方法（Static method） | [`Math.floor()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/floor) |
| 修改者操作 | 实例方法（Instance method） | [`Array.push()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/push) |
| | 静态方法（Static method） | [`Object.assign()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) |
| | Setter | 负责维持不变式的属性赋值器 |
| 内部表示 | `private` 字段 | 类内部私有状态 |

## 接口、枚举与软件质量目标

TypeScript 接口将“ADT 由其操作定义”形式化，枚举则把小规模有限不可变值集封装为静态可检的具名类型。它们共同支撑了软件的三大目标：

- **避免错误（Safe from bugs）**：客户端持有接口类型时，静态检查保证其只能调用接口定义的方法而触及不到实现类的私有字段或额外辅助方法；多实现时接口自动检查签名一致性；枚举则杜绝越界魔数或跨类型混用。
- **易于理解（Easy to understand）**：客户端和维护者能直奔接口查看纯净规格，不被实现代码干扰；具名枚举常量远比裸数字或普通字符串更具自解释性。
- **便于修改（Ready for change）**：配合工厂函数完全隐藏实现类名称，可在零客户端改动下切换不同底层实现；搜索枚举类型名即可精准定位所有依赖处并借助 IDE 安全重构。

::: insight
TypeScript 的接口证明“这个值具有哪些成员”，却不能证明“这些成员遵守什么行为契约”。因此结构子类型适合轻量组合，但涉及可变性、前后置条件或安全边界时，仍需行为规格、测试与封装来补足编译器无法表达的语义。
:::
