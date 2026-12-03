---
title: SQL II
type: lecture
lecture: 2
tags: [SQL, 窗口函数, 关系代数, 查询重写]
status: complete
source: 'https://dsg.csail.mit.edu/6.5830/'
---
# Lec 2 SQL II

## TL;DR

- 声明式 SQL 通过表别名消除自连接歧义，并以 `GROUP BY` 分组与 `HAVING` 组后过滤完成聚合计算。
- 外连接（`LEFT`/`RIGHT`/`FULL OUTER JOIN`）保留未匹配行并填充 `NULL`，`EXISTS` 与 `IN` 等嵌套子查询可等价重写为连接以利于优化。
- 公用表表达式（CTE）与 `WITH RECURSIVE` 借助基础情况与递归步迭代收敛至不动点，原生表达图与层次遍历。
- 窗口函数（`OVER (PARTITION BY ... ORDER BY ...)`）配合 `ROWS BETWEEN` 窗口帧，在不折叠分组行的前提下完成排名、跨行对比与滑动均值计算。

## 扩展版动物园示例与声明式查询

![扩展版动物园数据库](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6695ead864fcb.png)

加入饲养员（红色）和笼子（蓝色）的关系如上所示

Schema:

- Animals: (aid, name, age, species, acageno)
- Cages(no, feedtime, bldg)
- Keepers(id, name)
- keeps(kid, cageno)

**关系详情：**

- Jane (`Kid=1`) 照看：`Cage1`、`Cage2`
- Joe (`Kid=2`) 照看：`Cage1`、`Cage2`、`Cage3`
- Yuan (`Kid=3`) 照看：`Cage2`、`Cage4`
- Anant (`Kid=4`) 照看：`Cage5`
- `Cage6`：无人照看

**笼中的动物：**

- `Cage1`：1. 驼鹿 Mike（Mike the Moose）、2. 长颈鹿 Tianyu（Tianyu the Giraffe）
- `Cage2`：3. 学生 Sally（Sally the Student）
- `Cage3`：4. 熊 Barry（Barry the Bear）
- `Cage4`：5. 乌龟 Turdy（Turdy the Turtle）
- `Cage5`：6. 水貂 Mork（Mork the Mink）、7. 水獭 Ollie（Ollie the Otter）

示例： **找到 32 号建筑物中的所有笼子**

命令式

```pseudocode
for each row a in animals:
	for each row c in cages:
		if a.acageno = c.no and c.bldg = 32
			output a
```

声明式

```sql
SELECT name
FROM animals, cages
WHERE acageno = no AND bldg = 32;
```

另外一种声明式语法（显式 JOIN）

```sql
SELECT name
FROM animals JOIN cages on acageno = no
WHERE bldg = 32;
```

## 别名与歧义

![截屏 2024-02-18 21.30.26](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6695f062a140d.png)

**示例： 查找照看熊的所有饲养员**

```sql
SELECT name FROM keepers JOIN keeps ON id = kid
JOIN cages on cageno = no
JOIN animals on cageno = no
Where species = 'bear'
```

> 这个 sql 语句并不能使用，为什么？

不清楚这里的 `name` 指的是哪张表的列（`keepers` 和 `animals` 表都有 `name` 列）。

```sql
SELECT animals.name
FROM keepers JOIN keeps ON id = kid
  JOIN cages ON cageno = no
  JOIN animals ON acageno = no
WHERE species = 'bear'
```

**问题：** 这样改依然不对（它返回的是动物的名字，而不是饲养员的名字；应改为 `keepers.name`）

> 测验： 查找由 Jane 照看的笼子；
> ```
> SELECT no FROM ________ WHERE name = 'jane'
> ```
>
> 应该填什么？
>
> A. `keepers, cages`
>
> B. `keepers JOIN cages ON keepers.id = cages.no`
>
> **C.** `keepers JOIN keeps ON id = kid JOIN cages ON cageno = no`
>
> D. `cages JOIN keepers ON keepers.id = cages.no JOIN keeps ON cageno = no`

## 聚合

**示例： 找到每个笼子由多少个饲养员管理**

```sql
SELECT no, count(*)
FROM cages JOIN keeps ON on=cageno
GROUP BY no
```

> 如果某个笼子有 **0 个饲养员**怎么办？（普通内连接会把它漏掉）

看左连接

## 连接（Join）

### 左联

```sql
T1 LEFT JOIN T2 ON pred
```

- 所有满足 `pred` 条件的 `T1 x T2` 行。

- 以及 `T1` 中没有与 `T2` 中任何行匹配的所有行（这些行的 `T2` 列值将为空）。

```sql
ELECT no, COUNT(cageno)
FROM cages LEFT JOIN keeps ON no = cageno
GROUP BY no
```

结果：笼子 6 的 `COUNT` 正确显示为 **0**

> [!IMPORTANT]
>
> count(*)， 所有行都被统计（包括 NULL）
>
> count(col) ，只统计非空的值的行

### 右联

与左联类似，但是方向相反

```sql
T1 LEFT JOIN T2 ON pred
```

- 所有满足 `pred` 条件的 `T1 x T2` 行。

- 以及 `T2` 中没有与 `T1` 中任何行匹配的所有行（这些行的 `T1` 列值将为空）。

### 外联/全联

```sql
T1 OUTER JOIN T2 ON pred
```

即把左联结果表+右联结果表组合在一起，然后过滤掉重复的

### 内联（默认）

```sql
T1 INNER JOIN T2 ON pred
# 或者直接
T1 JOIN T2 ON pred
```

- 所有满足 `pred` 条件的 `T1 x T2` 行
- 如果某行在其中一个表中没有匹配的行，那么这行将不会出现在结果集中

### 自联

**需求：查找照顾熊和长颈鹿的所有管理员**

**思路：** 需要构建两张表——“照看熊的饲养员”和“照看长颈鹿的饲养员”，然后求它们的交集

```sql
SELECT bear_keepers.name
FROM keepers AS bear_keepers
  JOIN keeps AS bear_keeps ON bear_keepers.id = bear_keeps.kid
  JOIN cages AS bear_cages ON bear_keeps.cageno = bear_cages.no
  JOIN animals AS bear_animals ON bear_animals.acageno = bear_cages.no
  JOIN keepers AS giraffe_keepers
  JOIN keeps AS giraffe_keeps ON giraffe_keepers.id = giraffe_keeps.kid
  JOIN cages AS giraffe_cages ON giraffe_keeps.cageno = giraffe_cages.no
  JOIN animals AS giraffe_animals ON giraffe_animals.acageno = giraffe_cages.no
WHERE bear_animals.species = 'Bear'
  AND giraffe_animals.species = 'Giraffe'
  AND giraffe_keepers.id = bear_keepers.id
```

> 这个 SQL 并没有效果，为什么？

需要构建两个表，Bear keepers 和 Giraffe keepers，然后取交集

**先构建 Bear keepers 表**

![image-20240716175623140](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/669643ca5ca5f.png)

![image-20240716175718377](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/66964401c8d10.png)

**再构建 Giraffe keepers 表**

![截屏 2024-07-16 17.59.04](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6696447286c80.png)

**最后联接**

![截屏 2024-07-16 17.59.46](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/6696449ba2f3d.png)

## 嵌套查询

```sql
SELECT bear_keepers.name
FROM (
  SELECT id, keepers.name FROM
    keepers JOIN keeps ON id = kid
    JOIN cages ON cageno = no
    JOIN animals ON acageno = no
  WHERE species = 'Bear'
) AS bear_keepers
JOIN (
  SELECT id, keepers.name FROM
    keepers JOIN keeps ON id = kid
    JOIN cages ON cageno = no
    JOIN animals ON acageno = no
  WHERE species = 'Giraffe'
) AS giraffe_keepers
ON giraffe_keepers.id = bear_keepers.id
```

每个查询的结果本质上都是一张关系表（relation / table）。任何可以使用表的地方，都可以直接放一个查询！  

### 使用公共表表达式（CTEs）简化查询

```sql
WITH bear_keepers AS (
  SELECT id, keepers.name FROM
    keepers JOIN keeps ON id = kid
    JOIN cages ON cageno = no
    JOIN animals ON acageno = no
  WHERE species = 'Bear'
),
giraffe_keepers AS (
  SELECT id, keepers.name FROM
    keepers JOIN keeps ON id = kid
    JOIN cages ON cageno = no
    JOIN animals ON acageno = no
  WHERE species = 'Giraffe'
)
SELECT bear_keepers.name
FROM bear_keepers JOIN giraffe_keepers
  ON giraffe_keepers.id = bear_keepers.id
```

优势：当同一个子查询结果需要在多个地方被引用时，CTE 比嵌套查询更清晰好用。  

SQL 可以变得非常复杂。需求：编写一条 SQL 查询，找出由“照看长颈鹿的饲养员”所照看的（其他）动物

```sql
WITH giraffe_keepers AS (
  -- 第 1 步：找出照看长颈鹿的饲养员 ID
  SELECT id
  FROM keepers JOIN keeps ON id = kid
    JOIN cages ON cageno = no
    JOIN animals ON acageno = no
  WHERE species = 'Giraffe'
), giraffe_keeper_cages AS (
  -- 第 2 步：找出这些饲养员照看的所有笼子编号
  SELECT cageno
  FROM giraffe_keepers JOIN keeps ON kid = id
)
-- 第 3 步：找出这些笼子里非长颈鹿的动物
SELECT name, species
FROM animals JOIN giraffe_keeper_cages
  ON cageno = acageno
WHERE species != 'Giraffe'
```

### 5.2 核心窗口函数分类对照表

| 函数分类         | 典型函数           | 核心功能与应用场景                              |
| :--------------- | :----------------- | :---------------------------------------------- |
| **排名函数**     | `ROW_NUMBER()`     | 无论并列，按行严格连续编号（1, 2, 3, 4）        |
|                  | `RANK()`           | 遇到并列跳跃编号（1, 2, 2, 4）                  |
|                  | `DENSE_RANK()`     | 遇到并列连续编号（1, 2, 2, 3）                  |
| **跨行位移函数** | `LAG(col, n)`      | 获取当前行之前第 $n$ 行的字段值（环比增长计算） |
|                  | `LEAD(col, n)`     | 获取当前行之后第 $n$ 行的字段值                 |
| **分布与切片**   | `NTILE(k)`         | 将分区内记录均匀分入 $k$ 个桶中（分位数分析）   |
| **累积聚合**     | `SUM() OVER (...)` | 计算分区内的累计流水总和（Running Total）       |

---

## 递归查询

递归的`WITH`子句可以与自身进行连接。示例， 定义一张只有一列 `n` 的表 `t`，迭代地与自身结合（计算 1 到 100 的和）

```sql
WITH RECURSIVE t(n) AS (
  SELECT 1 AS n             -- 非递归项（Non-recursive term，即普通基础表）
  UNION
  SELECT n + 1              -- 递归项（Recursive term，可引用查询自身的输出）
  FROM t WHERE n < 100
)
SELECT sum(n) FROM t;
```

系统如何执行递归查询？

1. 执行非递归项，将所有结果行加入最终输出表，同时也加入工作表（working table）
2. 当**工作表不为空**时，循环执行：
   1. 将当前工作表的内容作为 `t`，执行**递归项**。将产生的所有结果加入**最终输出表**以及一个**临时中间表（intermediate table）**。
   2. 用临时中间表的内容**替换**工作表，并删除临时中间表。

第 0 步迭代展示（展示上述 `WITH RECURSIVE t(n)` 的初始状态）：

- 执行非递归项 `SELECT 1 AS n`，得到初始状态 $n_0$：表中只有一行数据 `1`

第 1 轮迭代，用 `n_0` 执行 `SELECT n + 1`，得到 `2`，合并后 $n_1$ 包含 `{1, 2}`，工作表更新为 `{2}`。

第 2 轮迭代，用 `{2}` 得到 `3`，合并后 $n_2$ 包含 `{1, 2, 3}`，工作表更新为 `{3}`。

依此类推，经过 $n_3$、$n_4$​ 等不断迭代（`1, 2, 3, 4, 5 ...`），直到满足终止条件 `n < 100` 为止。

一些逻辑问题用递归表达起来出奇地简单，例如：数独求解器：

- `input(sud)`：题目编码（用 `.` 代表空格）。
- `digits(z, lp)`：生成数字 `1-9` 的表。
- `x(s, ind)`：在位置 `ind` 处为 `.` 寻找一个满足数独约束（行、列、3×3 宫格均不重复）的数字 `z`，不断递归填满所有空格，直到 `ind = 0` 输出最终解。

递归查询（传染病追踪完整 SQL），需求——找出所有曾与可能生病的饲养员或动物有过接触的动物。

```sql
WITH RECURSIVE sick_keepers AS (
  -- 基础情况（Base case）：照看生病动物 Mike 的饲养员（注：无需连接 cages 表）
  SELECT kid AS sick_id
  FROM keeps
  JOIN animals ON acageno = cageno
  WHERE animals.name = 'Mike'
  UNION
  -- 每一轮迭代：与可能生病的饲养员照看同一个笼子的其他饲养员
  SELECT k1.kid
  FROM keeps k1
  JOIN keeps k2 ON k2.cageno = k1.cageno
  JOIN sick_keepers ON k2.kid = sick_id
)
-- 最终查询：找出由这些可能生病的饲养员所照看的所有动物
SELECT DISTINCT(name)
FROM animals
JOIN keeps ON cageno = acageno
JOIN sick_keepers ON sick_id = kid
```

**背景：** Mike 在 1 号笼子，由 1 号和 2 号饲养员照看。

列出 `keeps` 表和 `animals` 表的具体数据。

执行**基础情况（Base case）**，得到初始 `sick_id`：`{1, 2}`。

将 `sick_keepers` 与 `keeps k1`、`keeps k2` 连接，查找与 1 号或 2 号饲养员照看相同笼子的其他饲养员（发现 1 号饲养员还照看 2 号笼，而 3 号饲养员也照看 2 号笼）。

第 1 轮迭代后，$t_0 = \{1, 2\}$ 扩展为 $t_1 = \{1, 2, 3\}$。

第 2 轮迭代后，$t_2 = \{1, 2, 3\}$，没有发现新的饲养员，递归终止。

## 窗口函数

假设我想创建一张表，计算每个笼子动物数量的累计总和（running sum）

| **笼子编号 (CageID)** | **动物数量 (Animal_Count)** | **累计总和 (Running_Sum)** |
| --------------------- | --------------------------- | -------------------------- |
| 1                     | 2                           | 2                          |
| 2                     | 1                           | 3                          |
| 3                     | 1                           | 4                          |
| 4                     | 1                           | 5                          |
| 5                     | 2                           | 7                          |

- 表结构：`times (hour int, minute int, animalid int)`
- 用常规 SQL 来写非常棘手，思路是：按 `hour, minute` 排序，对每一行 `X`，统计 `hour <= X.hour` 且 `minute <= X.minute` 的行数：

SQL

```sql
SELECT hour, minute,
  (SELECT count(*)
   FROM times t2
   WHERE (t.hour = t2.hour AND t.minute >= t2.minute)
      OR (t.hour > t2.hour))
FROM times t
ORDER BY hour, minute
```

- **标注：** 这是一个**相关子查询（Correlated subexpression）**，引用了外层表，外层表每有一行就要执行一次！
- **进阶难题：**
  - 如果我们想按动物分组，分别为每只动物计算 CDF 呢？
  - 如果我们想计算喂食时间的 **7 天移动平均值（7 day moving average）** 呢？
  - 结论：在常规 SQL 中处理有序数据通常非常痛苦……

窗口函数（基本语法与 `RANK()`）

SQL

```sql
SELECT x, y, ..., window_func(params)
  OVER (PARTITION BY alist1 ORDER BY alist2)
```

- **语法拆解：**

  - `PARTITION BY alist1`：按 `alist1` 将行划分为多个分区（partitions）。
  - `ORDER BY alist2`：在每个分区内部按 `alist2` 对行进行排序。
  - `window_func(params)`：为每个分区中的每一行计算窗口函数的值。

- **示例：**

  SQL

  ```sql
  SELECT hour, minute, RANK() OVER (ORDER BY hour, minute) FROM times
  ```

  - 计算每一行的排名（如 `1:15 -> 1`，`2:00 -> 2`，`4:30 -> 3`）。

窗口函数（带 `PARTITION BY` 的 `RANK()`）

- **示例：**

  SQL

  ```sql
  SELECT animalid, hour, minute,
    RANK() OVER (PARTITION BY animalid ORDER BY hour, minute)
  FROM times
  ```

- **执行过程：** 先按 `animalid` 拆分成不同分区（动物 1 一组，动物 2 一组），在各自分区内按 `hour, minute` 排序，然后分别计算每行的排名（1, 2, 3）。

其他常用窗口函数（Other Window Functions）**

- `cume_dist()`：当前行在整体排序中的累积位置（取值范围在 0 到 1 之间）。
- `lag(value, offset)`：返回当前行之前第 `offset` 条记录的 `value` 值。
- `sum() / count() / avg()`：分区内所有行的总和 / 计数 / 平均值。
  - 对于这类聚合函数，`OVER` 子句还可以包含一个**窗口帧（frame）**，用于定义参与计算的分区子集（见下一页示例）。

###

需求： 基于带有喂食量 `qty` 的 `times` 表：

![窗口函数示例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261127122048941.png)

1. **累积分布 `cume_dist()`：**

   SQL

   ```sql
   SELECT hour, min, cume_dist() OVER (ORDER BY hour, min) AS c FROM times
   ```

   *(输出 `0.25, 0.5, 0.75, 1`)*

2. **获取上一行的值 `lag()`：**

   SQL

   ```sql
   SELECT hour, min, qty, lag(qty, 1) OVER (ORDER BY hour, min) AS lag FROM times
   ```

   *(每行的 `lag` 列显示上一行的 `qty`，第一行为空)*

3. **滑动窗口平均值（Frame Clause）：**

   SQL

   ```sql
   SELECT hour, min, avg(qty)
     OVER (ORDER BY hour, min ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)
     AS rolling_avg
   FROM times
   ```

   - **标注：** `ROWS BETWEEN 2 PRECEDING AND CURRENT ROW` 称为**窗口帧子句（Frame Clause）**，它定义了一个包含“前 2 行到当前行”的滑动窗口（sliding window）。

**题目：** 编写一条使用窗口函数的 SQL 查询，计算今天与一周前销售额之间的差值（假设每天 1 行数据）。

![题目表](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261127122216304.png)

```sql
SELECT date, sales, sales - lag(sales, 7) OVER (ORDER BY date) AS difference
FROM sales
```

**结果示例：** `1/1/2022` 为 `5540`；`1/8/2022` 为 `7000`（差值 `+1460`）；`1/15/2022` 为 `9000`（差值 `+2000`）。

## 阅读资料阅读

1、 [完成 SQL 的练习]([1. SQL — A Practical Introduction to Databases (runestone.academy)](https://runestone.academy/ns/books/published/practical_db/PART1_SQL/index.html))

2、 [完成关系模型（3.1 节）的练习]([3. RELATIONAL DATABASE THEORY — A Practical Introduction to Databases (runestone.academy)](https://runestone.academy/ns/books/published/practical_db/PART3_RELATIONAL_DATABASE_THEORY/index.html))

3、 阅读参考书上的 Michael Stonebraker 和 Joseph Hellerstein 的文章《What Goes Around Comes Around》中的第 1 至 4 节

4、（可选）关系模型的开山鼻祖论文； E.F. Codd. A relational model of data for large shared data banks. Communications of the ACM, 1970.[[PDF](http://portal.acm.org/ft_gateway.cfm?id=362685&type=pdf&coll=GUIDE&dl=GUIDE&CFID=1781172&CFTOKEN=98614393)].

回答以下问题：

- 哪些类型的程序在 SQL 中编写起来容易？哪些类型的程序较难？
- 您觉得声明式编程比命令式编程更容易还是更难？
- 什么是数据独立性的概念？为什么它很重要？
- 关系模型背后的关键思想是什么？它们为何优于之前的模型？关系模型在哪些方面具有限制性？
- “分层”模型（如 IMS 系统）与 Codd 提出的关系模型之间最重要的区别是什么？
