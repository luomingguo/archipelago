---
title: 关系模型与 SQL I
type: lecture
lecture: 1
tags: [关系模型, 关系代数, SQL]
status: complete
source: 'https://dsg.csail.mit.edu/6.5830/'
---
# Lec 1 关系模型与 SQL I

## TL;DR

- 数据库系统（DBMS）提供数据独立性与声明式查询抽象，使应用无需关心底层存储布局与并发控制细节。
- 层次模型（IMS）与网状模型（CODASYL）暴露物理指针与访问路径，导致模式变更与查询逻辑高度耦合。
- 关系模型（Codd）以无序集合与主键/外键组织实体关系，配合关系代数等价恒等式（如选择/投影下推）支撑逻辑优化。
- 视图（Views）在不修改旧应用代码的前提下将旧模式映射至新表结构，从而提供逻辑数据独立性。

## 一、什么是数据库系统？

数据库（*Database*）是有组织、有结构的数据记录与实体关系的集合。
而**数据库管理系统（*DBMS: Database Management System*）则是用于存储和查询数据库的软件系统。

> 为什么我应该学习数据库？

**1960年代：** 大型机 → 企业级记录处理 → IDS（集成数据存储）
**1970-80年代：** 关系模型、声明式查询、ACID、事务、基于代价的优化 → System R、Ingres 等
**2000年代：** 早期商业集群 → “Web 规模” → NoSQL 系统
**2015-2025年：** 公共云 → 弹性、实时处理与分析 → 云数据库（Cloud DBs）
**2025年-未来：** GPU/TPU 集群 → 智能体工作负载（Agentic Workloads） → 面向 AI 的数据库（DB for AI）
不管时代怎么变，数据库都是最底层的核心基础设施。

### 课程关注点

> 这门课程的关注点是什么？

本课程专注于数据管理系统中那些（可能）在我去世很久之后依然具有意义的主题；重点关注经典的关系型系统；阅读材料均选自经典文献。

**6.5830 的核心概念**

- 数据建模和布局
- 声明式查询
  - 查询处理
  - 用于访问和操作数据的算法
- 一致性/事务（“ACID”）
- 大数据——扩展到海量数据规模与多机环境
- 语义数据管理——管理和查询非结构化数据中的语义信息

## 二、数据建模实战

**实体（Entities）**：动物（Animals）、笼舍/围栏（Cages）、饲养员（Keepers）。

**关系（Relationships）**：

- 动物住在笼舍里（`kept in`，多对一：多只动物可住同一笼舍）。
- 饲养员照顾动物（`cares for`，多对多：一个饲养员可照顾多只动物，一只动物也可由多名饲养员照顾）。

**实体属性（Attributes）**：例如动物有 `Name`（名字）、`Species`（物种）、`Age`（年龄）、`FeedTime`（喂食时间）；笼舍有 `Location`（位置）、`Size`（大小）、`Type`（类型）；饲养员有 `Name`（姓名）、`Phone`（电话）。

![动物园实体及其关系](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126144800435.png)

### 实体关系图

![饲养员表以及“照看”多对多关联表](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126145636968.png)

上面的通过一张照看关系表（keeps）实现了多对多的关联。

> 除了用一组表格之外，还有其他方式来表示这些动物园数据吗？不同表示方式之间有哪些权衡？

在关系数据库统治世界之前，业界先后经历了**层次模型（*Hierarchical Model*）**与**网状模型（*Network Model*）**。理解它们的致命痛点，是深刻领悟关系模型伟大之处的前提。

**层次模型与网状模型**

![层次模型和网状模型](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126150001842.png)

存在多种表格表示方式

![将动物与笼舍字段合并到同一张宽表中](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126150240877.png)

>  这是一种好的表示方式吗？为什么是，或者为什么不是？

**结论：** **未经过“规范化（Normalized）”——存在数据重复**（例如笼舍 1 的喂食时间和建筑信息重复出现了两次）。后续课程会详细讲解！

**SQL——结构化查询语言**

```sql
SELECT field1, ..., fieldM
FROM table1, ...
WHERE condition1, ...

INSERT INTO table VALUES (field1, ...)

UPDATE table SET field1 = X, ...
WHERE condition1, ...
```

### 声明时查询

**声明式查询 vs 命令式查询**

查询长颈鹿的名字

```sql
/*声明式*/
SELECT r.name FROM animals
WHERE r.species = 'giraffe'

/*命令式*/
for each row r in animals
    if r.species = 'giraffe'
        output r.name
```

32 号楼里的笼舍/动物

```sql
/*声明式*/
SELECT a.name FROM animals AS a, cages AS c
WHERE a.cageno = c.no AND c.bldg = 32

/*命令式*/
for each row a in animals
    for each row c in cages  /*嵌套循环*/
        if a.cageno = c.no and c.bldg = 32
            output a
```

熊的平均年龄

```sql
/*声明式*/
SELECT AVG(age) FROM animals
WHERE species = 'bear'

/*命令式*/
```

复杂查询：找出所有同物种、不同性别且年龄大于 1 岁的动物配对

```sql
SELECT a1.name, a2.name
FROM animals as a1, animals as a2
WHERE a1.gender = 'M' and a2.gender = 'F'
  AND a1.species = a2.species
  AND a1.age > 1 and a2.age > 1
```

找出养有蝾螈（salamanders）且喂食时间晚于所有笼舍平均喂食时间的笼舍（“嵌套查询 / nested queries”）

```sql
SELECT cages.cageid FROM cages, animals
WHERE animals.species = 'salamander'
  AND animals.cageid = cages.cageid
  AND cages.feedtime >
      (SELECT AVG(feedtime) FROM cages)
```

找出同时照看学生（student）和蝾螈（salamander）的饲养员：

```sql
SELECT keeper.name
FROM keeper, cages as c1, cages as c2,
     keeps as k1, keeps as k2, animals as a1, animals as a2
WHERE c1.cageid = k1.cageid AND keeper.keeperid = k1.keeperid
  AND c2.cageid = k2.cageid AND keeper.keeperid = k2.keeperid
  AND a1.species = 'student' AND a2.species = 'salamander'
  AND c1.cageid = a1.cageid AND c2.cageid = a2.cageid
```

![关联示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126161427476.png)

把条件重新分组后，逻辑会非常清晰：

**路径 1（证明他照看学生）：**

- `a1.species = 'student'`：先锁定一只学生 `a1`。
- `c1.cageid = a1.cageid`：找到这只学生住的笼舍 `c1`。
- `c1.cageid = k1.cageid`：在照看记录 `k1` 里找到负责这个笼舍的记录。
- `keeper.keeperid = k1.keeperid`：连到饲养员 `keeper`。

**路径 2（证明他也照看蝾螈）：**

- `a2.species = 'salamander'`：再锁定一只蝾螈 `a2`。
- `c2.cageid = a2.cageid`：找到这只蝾螈住的笼舍 `c2`。
- `c2.cageid = k2.cageid`：在照看记录 `k2` 里找到负责这个笼舍的记录。
- `keeper.keeperid = k2.keeperid`：连到**同一个**饲养员 `keeper`。

只有当某个 `keeper` **同时**满足路径 1 和路径 2 时，他的名字才会被 `SELECT` 出来。

**声明式查询**——只说“要什么”，不说“怎么做”   。一条查询可以对应多种不同的执行过程   除了逐行循环遍历之外，我们还能怎么做？

- **按字段排序**：按物种对 `animals` 表排序  
  - 对“查询熊”这类操作很有利
  - 但插入操作会变慢
- **建立索引**：将 `animals` 表存入哈希表或树结构（即**索引 / index**）

**SQL 的执行流水线**：SQL → 过程化计划 → 优化后计划 → 编译后的程序

![未优化的查询执行树](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126162130146.png)

以“查询 2 号楼里的动物”为例，对比优化前后的执行思路：

- **初始计划（先连后筛）**：先把 `Animals` 和 `Cages` 按 `cageno == cageid` 做全量 Join（连接时可考虑二分查找等具体算法），最后再对庞大的连接结果执行 `Select (Bldg == 2)`。
- **优化后计划（谓词下推 / Predicate push down）**：将 `Select (Bldg == 2)` 的过滤条件提前下推到 `Cages` 这一侧——先过滤掉不在 2 号楼的笼舍，只拿剩下极少量的笼舍去和 `Animals` 做 Join，大幅削减计算量。

正因为有查询优化器在背后处理物理结构和执行顺序，SQL 程序员只需要从“表操作”的逻辑层面思考业务需求，完全不必关心底层实现细节。

## 三、关系模型的历史教训

> *“忘记历史的人注定重蹈覆辙。”* —— George Santayana

这一名言引出了数据库数据模型长达半个世纪的演进史：

1. **1960s 层次模型 (Hierarchical Model, 代表作 IBM IMS)**：数据像一棵树（父子层级关系）；
2. **1970s 网状模型 (Network Model, 代表作 CODASYL DBTG)**：数据像一张网（复杂的有向图与指针环）；
3. **1970s 至今 关系模型 (Relational Model, 现代 SQL)**：数据是一张张纯平的二维表，实体间完全通过数据值动态关联。

贯穿这段历史的核心评估标准只有三个：**如何避免数据冗余**、**物理数据独立性**、**逻辑数据独立性**。

### 层次模型及其局限

![IMS 强制将所有数据组织成一棵层级树](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126164657899.png)

**难以表达多对多（M:N）关系**

每个节点是一条记录，记录之间只有严格的“父—子”包含关系（一对多）。把动物园数据（饲养员、笼舍、动物）放进 IMS 时，必须选定一个根节点向下展开，例如：
**方案 A**：`饲养员（Keepers）` → `笼舍（Cages）` → `动物（Animals）`
**方案 B**：`笼舍（Cages）` → `动物（Animals）` 与 `饲养员（Keepers）`
无论选哪种层级，只要业务里存在多对多关系（一个饲养员照看多个笼舍，一个笼舍也由多名饲养员照看），树状结构就会立刻捉襟见肘。

**物理数据独立性有限**

 IMS 配套的查询语言叫 **DL/1**。它不是声明式的，而是**面向记录的命令式语言**——程序员必须亲自写代码，沿着树形路径一步步“走”到目标数据：

- `GetUnique(seg type, pred)`
  - 获取满足条件 `pred` 的第一条记录
  - 仅受哈希或有序段支持
- `GetNext(seg type, pred)`
  - 按层次顺序获取第一条或下一条键
  - 从上一次 `GetNext` / `GetUnique` 调用的位置开始
- `GetNextParent(seg type, pred)`
  - 与 `GetNext` 相同，但不会向上跨层移动到下一个父节点
- `Delete`、`Insert`

示例： 找出 Jane 照看的笼舍

```pseudocode
/* 先隐式定位到 Keepers 中的 Jane 记录，再在其下遍历所有数据 */
GetUnique(Keepers, name = "Jane")
Until done:
    cageid = GetNextParent(cages).no
    print cageid
```

找出照看 6 号笼舍的饲养员

```pseudocode
keep = GetUnique(keepers)
Until done:
    cage = GetNextParent(cages, id = 6)
    if (cage is not null):
        print keep
    keep = GetNext(keepers)
```

这意味着，查询的难易度完全取决于查询方向是否顺着树的层级：

- 顺着树查（如“找某饲养员照看的所有动物”）：顺理成章，效率高。
- 逆着树查（如“找照顾某只动物的所有饲养员”）：必须扫描整棵树，代码繁琐且性能极差。

**逻辑数据独立性有限**
应用程序的代码写死了树的遍历路径（例如“先找饲养员，再找笼舍”）。如果因为业务变化需要重构树的层级结构（**schema 会因多种原因而改变**），所有依赖旧路径的业务代码都会直接失效。
假设为了削减成本，动物园管理层决定改为由一名饲养员负责一个笼舍——以及该笼舍里的所有动物。程序必须修改，因为调用 `GN` / `GNP` 后在数据库中所处的位置可能不再和以前一样了！

为了缓解冗余和单一入口的问题，IMS 后来引入了**逻辑指针**和**多逻辑树**等补丁机制（允许从不同视角构建虚拟树，用指针指向同一份物理数据）。但这些补丁让系统变得极其复杂，程序员不仅要维护物理树，还要操心各种逻辑指针的跳转——为了弥补数据模型的先天不足，付出了极高的开发与维护代价。

### 网状模型及其局限

数据系统语言会议/委员会（负责制定 COBOL），CODASYL 数据模型由大型企业联盟在 1970 年代开发，旨在解决 IMS / PL/1 的局限性，这是一种基于图或网状的数据模型

![网状模型示例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126170556422.png)

**模式定义：**

- `animals(name, species, age)`
- `cages(no, size, bldg)`
- `keepers(name, address)`
- 关系边：`livesin`、`caredforby`

**数据示例：**

- `animals`：`mike, moose`、`tim, giraffe`、`sally, student`
- `keepers`：`joe`、`jane`
- `cages`：`1`、`2`

记录既可以是哈希存储（支持等值查找），也可以按某个键排序存储（聚簇存储，支持范围查找）。

示例：找出 Joe 照看的笼舍。
编程方式就是先找到一个入口点，然后在多维空间中四处导航遍历：

- 每一行代码都隐式地处于这个网状结构的某个位置上
- 程序员必须时刻记住当前遍历到了哪里

```pseudocode
Find keepers (name = 'Joe')
Until done:
    Find next animal in caredforby
    Find cage in livesin
```

极其复杂 —— “导航式编程”（Navigational Programming），程序缺乏物理数据独立性和逻辑数据独立性：

- 不修改程序就无法修改模式
- 也无法修改物理存储表示，因为不同的索引类型可能支持或不支持某些特定操作

其中部分问题原本可以通过在 CODASYL 之上增加一种高级语言来解决，关系模型则采取了彻底推倒重来的方法来解决这些问题。

## 四、关系模型

所有数据都表示为记录（元组）构成的二维表，表是无序集合（没有重复项），数据库由一张或多张表组成。每个关系都有一个模式，用于描述各列/字段的类型，每个字段都是基本数据类型 —— 不能是集合或关系，不指定数据的物理表示/布局（没有索引类型、嵌套结构等）

动物园表

![关系表](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126175858077.png)

- **Animals 表**（`id` 为主键，`cageno`、`keptby` 为外键）：
  - `(1, Mike, 3, Moose, 1, 1, 10:00 am)`
  - `(2, Tianyu, 12, Giraffe, 1, 2, 11:00 am)`
  - `(3, Sally, 1, Student, 2, 1, 1:00 pm)`
- **Cages 表**（`no` 为主键）：
  - `(1, 1)`、`(2, 2)`
- **Keepers 表**（`id` 为主键）：
  - `(1, Jane)`、`(2, Joe)`
- **Animals 的模式定义：**`(id: int, name: string, age: int, species: string, cageno: int references cages.no, keptby: int references keepers.id, feedtime: time)`

### 关系代数

- **投影** $\pi(T, c_1, \dots, c_n)$：选出列的子集 $c_1 \dots c_n$
- **选择** $\sigma(T, \text{pred})$：选出满足条件 `pred` 的行的子集
- **笛卡尔积** $T_1 \times T_2$：合并两张表
- **连接** $T_1 \bowtie_{\text{pred}} T_2 = \sigma(T_1 \times T_2, \text{pred})$：根据条件合并两张表
- 外加集合运算（并集、差集等）
- “代数” —— 对自身运算具有封闭性：每一个关系表达式的计算结果仍然是一个关系

### 将连接视为笛卡尔积（Cross Product）

![关系表达式](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126175957592.png)

分3步展示，目标：找出 32 号楼里的动物

1. 生成全量笛卡尔积，共 6 行组合（实际数据库实现中绝不会真正物化生成笛卡尔积）
2. 筛选连接条件（`animals.cageno = cages.no`）
3. 筛选过滤条件（`bldg = 32`）

你认为DBMS实际上是这样执行连接的吗？

### 关系代数恒等式

- **连接重排序（Join reordering）：**
  - $A \bowtie B = B \bowtie A$
  - $(A \bowtie B) \bowtie C = A \bowtie (B \bowtie C)$
- **选择重排序（Selection reordering）：**
  - $\sigma_1(\sigma_2(A)) = \sigma_2(\sigma_1(A))$
- **选择下推（Selection push down）：**
  - $\sigma(A \bowtie_{\text{pred}} B) = \sigma(A) \bowtie_{\text{pred}} \sigma(B)$（其中 $\sigma$ 可能只作用于某一张表）
- **投影下推（Projection push down）：**
  - $\pi(\sigma(A)) = \sigma(\pi(A))$（前提是 $\pi$ 没有移除 $\sigma$ 中用到的字段；同样适用于连接操作）

![选择下推示例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261126180338368.png)

### 物理独立性

无需修改代码即可更改数据的底层表示方式

**示例：**

```SQL
SELECT a.name FROM animals AS a, cages AS c
WHERE a.cageno = c.no AND c.bldg = 32
```

- 查询语句中完全没有体现 `animals` 或 `cages` 表是如何存储表示的
  - 它们可以是排序存储、哈希表或树结构等
  - 改变物理存储表示不会改变 SQL 代码
  - SQL 中不包含任何底层实现细节的指定
- CODASYL 和 IMS 都在其查询 API 中暴露了依赖物理存储表示的操作

### 逻辑独立性

如果我想在不修改应用程序代码的前提下修改数据库模式该怎么办？

如果只是新增列或新增表，完全没有问题

**视图（Views）** 允许我们将旧模式映射到新模式，从而让旧程序继续正常运行，甚至在修改已有字段结构时也能做到

### 视图的概念

视图是基于其他表定义的逻辑表。 例如，定义一个统计每个笼舍中动物数量的视图：

```sql
CREATE VIEW cage_count AS (
    SELECT cageno, count(*)
    FROM animals JOIN cages ON cageno = no
    GROUP BY cageno
)
```

这个视图可以像普通表一样在其他查询中使用.

视图示例：原本每只动物只有一个喂食时间，假设我想为动物增加“多个喂食时间”的功能，该如何兼容旧程序？

1. 将现有的 `animals` 表重命名为 `animals2`
2. 创建新的 `feedtimes` 表（包含 `animalid` 和 `feedtime`）
3. 将喂食时间数据从 `animals2` 复制到 `feedtimes`
4. 从 `animals2` 中删除 `feedtime` 列
5. 创建一个名为 `animals` 的视图，它是对 `animals2` 和 `feedtimes` 的联合查询：

```sql
CREATE VIEW animals AS (
    SELECT name, age, species, cageno,
           (SELECT feedtime FROM feedtimes WHERE animalid = id LIMIT 1)
    FROM animals2
)
```

IMS vs. CODASYL vs. 关系模型

![截屏 2024-07-16 11.04.29](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6695e3445f009.png)
