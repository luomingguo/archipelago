---
title: 软件构造基础
type: course
course: 6.1020 软件构造基础
course_id: '6.1020'
tags: [软件构造, 接口规格, 软件测试, 抽象数据类型, 并发编程]
status: complete
source: 'https://web.mit.edu/6.102/www/sp26/'
---
# 6.1020 软件构造基础（Elements of Software Construction）

## TL;DR

- 课程围绕“避免出错（SFB）、易于理解（ETU）、便于修改（RFC）”三项目标，系统建立现代软件构造工程方法。
- 前半程（Lec 0–5）以 TypeScript 为载体，用静态检查、系统化测试、代码审查与行为规格控制局部模块复杂度。
- 中段（Lec 6–12）围绕抽象数据类型、表示不变式、接口子类型、相等性、函数式编程、递归数据类型与文法解析构建可演进模块。
- 后半程（Lec 13–19）涵盖系统调试、并发模型、Promise、互斥、GUI 回调、网络消息传递与小语言设计，全套讲义已对照 Spring 2026 版本补全。

## 课程介绍

### 先修课程

- `6.100`（原 `6.0001`）程序设计导论与 `6.101`（原 `6.009`）程序设计基础（Python）——官方要求具备扎实的 Python 基础编程流畅度，且不接受无 `6.101` 前置的豁免。

### 官方对课程描述的翻译

6.1020（原 6.031）系统讲授软件开发的基本原理与工程技术——如何编写**避免出错（Safe from bugs, SFB）**、**易于理解（Easy to understand, ETU）**且**便于修改（Ready for change, RFC）**的软件。课程涵盖的核心主题包括：接口规格与表示不变式；系统化测试、测试用例划分与代码覆盖率；抽象数据类型与表示独立性；面向对象设计与子类型；函数式编程（不可变数据与高阶函数）；递归数据类型与文法解析；以及并发编程（消息传递与共享内存并发、Promise 与 `async/await`、互斥与死锁防范）。课程配套每周编程练习（Praxis Tutor）、五个大型个人编程作业（PS0–PS4）以及小组协作项目（Project）。

课程的所有概念与工程实践均围绕三大核心目标校准，官方明确的**具体培养目标**包括：

- **软件工程核心思想**：理解接口、表示独立性、接口规格、不变式、抽象数据类型（ADT）、设计模式与单元测试等关键概念。
- **中等规模系统实战能力**：能够综合运用上述思想设计、实现并测试数千行规模、多模块协同的软件系统，具体包括：
  - 定义抽象数据类型；
  - 编写操作规格说明；
  - 选择具体内部表示，并定义抽象函数（AF）与表示不变式（RI）；
  - 编写完备的自动化单元测试套件；
  - 设计用于解析输入的正则表达式与文法；
  - 编写遵守给定通信协议的客户端-服务端（C/S）程序；
  - 借助并发语言特性与库类型设计并发程序。
- **通用编程语言概念**：深入理解静态类型、异常、访问控制、接口、相等性等跨语言核心机制，并能以 TypeScript 作为代表语言熟练运用。
- **现代工程工具与团队协作**：熟练使用 VS Code、Git 等现代开发工具以及测试框架、正则表达式、Promise、网络通信、图形界面等开发技术，并积累项目团队协作经验。

### 参考书籍

#### 经典书籍

- Barbara Liskov and John Guttag. [Program Development in Java: Abstraction, Specification, and Object-Oriented Design](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/ejdckj/alma990011095490106761). Addison-Wesley, 2000.
  - 与课程中“接口规格”与“抽象数据类型”部分高度契合，是极佳的背景延展读物。
- Erich Gamma, Richard Helm, Ralph Johnson, and John Vlissides. [Design Patterns: Elements of Reusable Object-Oriented Software](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/ejdckj/alma990011094970106761). Addison-Wesley, 1995.
  - 俗称“四人帮（GoF）”设计模式奠基之作，系统收录解释器、访问者等模式目录。
- Martin Fowler. [Refactoring: Improving the Design of Existing Code, Second Edition](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/ejdckj/alma9935132911206761). Addison-Wesley, 2018.
  - 讲解如何在保持外部行为不变的前提下重构代码，使之更易理解（ETU）和更易修改（RFC），第二版示例采用 JavaScript。
- Steve McConnell. [Code Complete: A Practical Handbook of Software Construction, Second Edition](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/ejdckj/alma9935112460106761). Microsoft Press, 2004.
  - 体量厚实但极为经典的代码质量与软件构造指南。
- David Thomas and Andrew Hunt. [The Pragmatic Programmer: Your Journey to Mastery, Second Edition](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/1jdn9l1/alma9935113260306761). Pearson, 2020.
  - 简明易读、语言无关的软件工程师常青实践准则。

#### 编程语言

- Joshua Bloch. [Effective Java, Third Edition](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/1jdn9l1/alma9935036629206761). Addison-Wesley, 2017.
- David Herman. [Effective JavaScript](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/ejdckj/alma9935084702506761). Addison-Wesley, 2012.
- Dan Vanderkam. [Effective TypeScript](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/ejdckj/alma9935096645306761). O'Reilly, 2019.
  - 三本书并非语法入门教程，而是面向 SFB / ETU / RFC 的专家级工程实践指南。

#### 调试技术

- Andreas Zeller. [Why Programs Fail](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/sjd9fk/cdi_safari_books_v2_9780123745156). Morgan Kaufmann, 2009.
  - 本课程“系统调试”一讲的主要思想来源。
- David Agans. [Debugging: The Nine Indispensable Rules for Finding Even the Most Elusive Software and Hardware Problems](https://mit.primo.exlibrisgroup.com/permalink/01MIT_INST/sjd9fk/cdi_skillsoft_books24x7_bks00002516). AMACOM, 2006.
  - 通俗实用的通用排障指南，覆盖软硬件乃至工程物理系统中的隐蔽缺陷定位。

## 课程知识体系

### 模块全景架构

课程 20 篇讲义（Lec 0–19）以 Spring 2026（sp26）官方教学顺序为准，划分为四个递进模块：

```mermaid
flowchart LR
    M1["模块一：语言基础与局部质量<br/>Lec 0–5（TS基础/静态检查/测试/审查/规格）"] --> M2["模块二：数据抽象与模块演进<br/>Lec 6–10（ADT/AF与RI/接口/相等性/函数式）"]
    M2 --> M3["模块三：递归结构与语言解析<br/>Lec 11–12 & 19（递归数据类型/文法解析/DSL）"]
    M2 --> M4["模块四：调试、异步与并发系统<br/>Lec 13–18（调试/并发/Promise/互斥/GUI/网络）"]
```

### 讲义全景清单

| 讲次 | 讲义笔记 | 英文原题（sp26） | 核心主题 |
|---|---|---|---|
| Lec 0 | [TypeScript 基础](./lec0.md) | Basic TypeScript | 快照图、不可变值 vs 不可重赋值引用、`Array`/`Map`/`Set`、类型推断与 `enum` |
| Lec 1 | [静态检查](./lec1.md) | Static Checking | 静态/动态/无检查边界、`number` 精度陷阱、`ReadonlyArray`、SFB/ETU/RFC |
| Lec 2 | [测试](./lec2.md) | Testing | 测试优先编程、等价类划分、边界值、黑盒/白盒测试、覆盖率与回归测试 |
| Lec 3 | [代码审查](./lec3.md) | Code Review | DRY、注释与来源、Fail Fast、魔法数字、命名规范、全局变量与安全重构 |
| Lec 4 | [接口规格](./lec4.md) | Specifications | 行为等价、前置/后置条件逻辑蕴涵、TypeDoc、避开 `null`、异常与联合类型 |
| Lec 5 | [设计规格](./lec5.md) | Designing Specifications | 确定性 vs 欠定规格、声明式 vs 操作式、规格强度比较与四项设计准则 |
| Lec 6 | [抽象数据类型](./lec6.md) | Abstract Data Types | 操作四分类、表示独立性、ADT 概念测试与 Java/TypeScript 内置 ADT |
| Lec 7 | [抽象函数与表示不变式](./lec7.md) | Abstraction Functions & Rep Invariants | 不变式、表示暴露防范与防御性拷贝、AF/RI、`checkRep()` 与仁慈的副作用 |
| Lec 8 | [接口、子类型与泛型](./lec8.md) | Interfaces & Subtyping | 接口与工厂函数、行为子类型（LSP）与规格加强、多态与泛型约束 |
| Lec 9 | [相等性](./lec9.md) | Equality | 等价关系、不可变类型观察相等 vs 引用相等、可变类型行为相等、`hash`/驻留 |
| Lec 10 | [函数式编程](./lec10.md) | Functional Programming | 一等函数、迭代器与生成器、`map`/`filter`/`reduce` 管道与高阶函数抽象 |
| Lec 11 | [递归数据类型](./lec11.md) | Recursive Data Types | 结构递归、`ImList`、代数数据类型（ADT）、哨兵对象、判别联合与布尔公式回溯 |
| Lec 12 | [文法与解析](./lec12.md) | Grammars & Parsing | 上下文无关文法、解析树、正则表达式、`ParserLib` 与具体语法树转 AST |
| Lec 13 | [调试](./lec13.md) | Debugging | 复现缺陷、二分缩减、科学调试法、差异调试、审计日志与假设检验 |
| Lec 14 | [并发](./lec14.md) | Concurrency | 共享内存 vs 消息传递、进程/线程/Worker、交错执行、竞态条件与线程安全 |
| Lec 15 | [Promise 与异步编程](./lec15.md) | Promises | Promise 三态、`async`/`await` 控制流、协作式并发、`Promise.all`/`any`/`race` |
| Lec 16 | [互斥与并发控制](./lec16.md) | Mutual Exclusion | 异步 ADT 竞态与死锁、无 `await` 互斥临界区、安全（Safety）与活性（Liveness） |
| Lec 17 | [回调函数与图形用户界面](./lec17.md) | Callbacks & Graphical User Interfaces | 同步 vs 异步回调、事件循环、监听器（Listener）与 DOM/Canvas 编程 |
| Lec 18 | [消息传递与网络](./lec18.md) | Message-Passing & Networking | Worker 消息协议、TCP/IP/DNS/HTTP 基础、服务端路由与异步请求处理 |
| Lec 19 | [小语言与领域特定语言](./lec19.md) | Little Languages | 代码即数据、内部/外部 DSL、解释器模式、双重分派与访问者模式（Visitor） |

补充概念沉淀：
- [抽象数据类型的表示不变式与表示暴露防范](./concept/representation-invariants.md)

## 官方资源

### 课程主页与环境指南

- **Spring 2026 官方课程主页**：[MIT 6.102: Software Construction (sp26)](https://web.mit.edu/6.102/www/sp26/)
- **开发环境配置（[Getting Started](https://web.mit.edu/6.102/www/sp26/tools/getting-started/)）**：
  - 安装 **Node.js 24.x.y LTS**（避免使用 Bleeding-Edge Current 版本，多版本环境可用 `nvm` 管理）；
  - 全局安装 **TypeScript 5**：macOS / Linux 执行 `sudo -H npm install -g typescript@5`，Windows 执行 `npm install -g typescript@5`；
  - 辅助指南：[Git 1: Version Control](https://web.mit.edu/6.102/www/sp26/tools/git-1-version-control/)、[Git 2: Disaster Recovery](https://web.mit.edu/6.102/www/sp26/tools/git-2-disaster-recovery/)、[Git 3: Team Version Control](https://web.mit.edu/6.102/www/sp26/tools/git-3-team-version-control/)、[Technical tips & FAQ](https://web.mit.edu/6.102/www/sp26/tools/faq/)。

### 编程作业与课程项目（sp26）

- [PS0: Turtle Graphics](https://web.mit.edu/6.102/www/sp26/psets/ps0/)
- [PS1: Specific Graphics](https://web.mit.edu/6.102/www/sp26/psets/ps1/)
- [PS2: Multi-Startup Set](https://web.mit.edu/6.102/www/sp26/psets/ps2/)
- [PS3: Memely](https://web.mit.edu/6.102/www/sp26/psets/ps3/)
- [PS4: Memory Scramble](https://web.mit.edu/6.102/www/sp26/psets/ps4/)
- [Project: Star Battle (⭐️⚔️)](https://web.mit.edu/6.102/www/sp26/project/starb/)

### 历年考试与题库

- **Spring 2026**：[Exam 1](https://web.mit.edu/6.102/www/sp26/exams/archive/exam1.pdf)（[参考解答](https://web.mit.edu/6.102/www/sp26/exams/archive/exam1-solutions.pdf)）、[Exam 2](https://web.mit.edu/6.102/www/sp26/exams/archive/exam2.pdf)（[参考解答](https://web.mit.edu/6.102/www/sp26/exams/archive/exam2-solutions.pdf)）、[完整考试归档](https://web.mit.edu/6.102/www/sp26/exams/archive/)
- **往期归档（6.102 / 6.031）**：[Previous semesters](https://web.mit.edu/6.102/www/sp26/general/previous-semesters.html)（含 Spring 2023、Spring 2022、Fall 2021、Spring 2021 等 TypeScript 期考题与解答）
