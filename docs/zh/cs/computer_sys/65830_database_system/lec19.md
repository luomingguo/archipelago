---
title: 集群计算
type: lecture
lecture: 19
tags: [Spark, RDD, 集群计算, 容错机制]
status: complete
source: 'https://dsg.csail.mit.edu/6.5830/'
---
# Lec 19 集群计算

## 一、回顾

**经典数据库 **（前 18 讲内容）：行存储、Selinger 优化器、两阶段锁（2PL）+ 两阶段提交（2PC）、ARIES 恢复算法

**专业化方向**：

- **分析型数据库（DBs for Analytics）**：C-Store
- **事务处理型数据库（DBs for Transaction Processing）**：H-Store、Calvin
- **高可用数据库 （Highly Available DBs）**：DynamoDB
- **云数据库（DBs for the Cloud）**：Aurora
- **数据科学系统（Systems for Data Science）**：Spark
- **云分析数据库（DBs for Cloud Analytics）**：Snowflake
- **AI 数据库（DBs for AI）**：ChromaDB



今天的内容是面向数据科学的数据系统。

- 针对“一次性（One Off）”数据处理任务的高效并行执行
  - 例如，机器学习的特征工程、数据索引、从数据中提取信息
- 通常涉及 **非结构化 $\rightarrow$ 结构化数据转换**
  - 例如：将一组文本文档处理成包含单词及其在文档中位置的倒排索引（inverted index）
- 并非真正的 SQL，而是一组让人联想到 SQL 过滤和连接的并行操作

简要介绍 MapReduce / Hadoop， 随后重点讲解Spark



## 二、MapReduce的编程模型

2004 年，Google 发表了 MapReduce 论文。MapReduce用于跨分布式集群处理大数据集的编程模型。

程序员需要指定

- Map函数：处理输入的键值对，生成中间键值对
- Reduce函数：合并与同一个中间键（intermediate key）相关联的所有中间值。

代码示例

```python
# Map 函数
def map(key, value):
  for word in value.split():
    emit(word, 1)


# Reduce 函数
def reduce(key, values):
  total_count = sum(values)
  emit(key, total_count)


# 输入示例: [('doc1', 'hello world'), ('doc2', 'hello mapreduce')]
# 输出示例: [('hello', 2), ('world', 1), ('mapreduce', 1)]
```

MapReduce 执行过程:

1. 输入分片： 数据被划分为多个数据块（*chunks*），分配给各个map任务
2. 映射：
   - 每个数据块由一个map任务独立处理
   - 图示：Worker 1 执行 `map(doc1)` 输出 `Hello, 1`、`World, 1`；Worker 2 执行 `map(doc2)` 输出 `Hello, 1`、`MapReduce, 1`
3. 混洗（*Shuffling*）：
   - 中间键值对按键（key）进行排序和分组
4. 归约（Reducing）：
   - 每组中间值由一个 reduce 任务处理
   - 图示：Worker 3 执行 `reduce(Hello, [1, 1])`；Worker 4 执行 `reduce(World, [1])` 和 `reduce(MapReduce, [1])`
5. 输出：
   - 由 reduce 任务生成最终输出结果（`Hello, 2`、`World, 1`、`MapReduce, 1`）



![图示mapreduce执行示例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130043807962.png)

**2012 年前的的主流框架：** MapReduce，以及少量微软的 Dryad。

**优点：**

- 允许进行并行计算，而无需操心底层细节（例如：任务分配、容错机制）
- 提供了一组高级操作（`map`、`reduce`）
- 无需预先考虑数据模式（schemas）

**不足**：

- 几乎不支持利用集群内存（cluster memory）
- 在迭代式（iterative）或交互式（interactive）任务中，重用数据的开销很大（涉及大量磁盘 I/O、数据复制和序列化）
- 底层实现导致延迟较高



## 三、 Spark：RDDs

2012 年，UC Berkeley AMPLab 团队提出了 Apache Spark，确立了以内存为中心（In-Memory Computing）的大规模分布式计算架构，使迭代型算法与即席查询速度提升了 10 到 100 倍！

框架特性：

- 利用分布式内存，同时提供高效的容错机制

  - 避免显式地存储数据更新

  - 取而代之的是，通过记录转换操作（**血缘关系 / lineage**）来实现容错

- 将操作限制为粗粒度的转换（例如 `map`、`filter`）

- 允许用户控制数据的持久化（persistence）、分区（partitioning）和缓存（caching）

**思考问题：** MapReduce 是如何实现容错的？



弹性分布式数据集（RDDs），它是：

- **只读**、分区的（*partitioned*）记录集合
- 从稳定存储中的数据或其他RDD创建而来
- 一系列转换操作定义了一个RDD：
  - `map`（映射）、`filter`（过滤）、`flatmap`（扁平化映射）、`sample`（采样）、`groupbykey`（按键分组）、`reducebykey`（按键归约）、`join`（连接）、`union`（合并）
- 行动操作（Actions）向系统返回值或将数据导出到存储系统：
  - `count`（计数）、`collect`（收集）、`save`（保存）、`reduce`（归约）、`lookup`（查找）
- 惰性求值（Lazy Evaluation）： 在遇到行动操作（action）之前，无需真正执行代码



```scala
lines = spark.textFile("hdfs://..")
errors = lines.filter(_.startWith("ERROR"))
errors.count()
```

**补充说明：** “基础 RDD (`Base RDD`)”和“转换后的 RDD (`Transformed RDD`)”可能永远不会被实际存储到磁盘上

![数据流图解](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130051448742.png)

将操作限制为粗粒度转换，并**仅记录转换操作本身**，而不是通过复制数据来进行恢复：

- **血缘关系（Lineage）：** 用于构建数据集的一系列转换操作
- 通过从稳定存储中对应的数据分区重新应用血缘关系，来恢复丢失的分区
- 因为数据是只读的，所以这种恢复方式总是可行的



Spark 如何靠血缘（Lineage）在不备份数据的情况下实现容错？



![故障演示I](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130052709580.png)

协调器 Coordinator 与 3 个工作节点 Worker 1、Worker 2、Worker 3；包含 3 个分区 `p1`、`p2`、`p3`，例如所有 `p1` 分区都位于 Worker 1 上。数据流从 `RDD 0` 分别流向 `RDD 1a` 和 `RDD 1b`，两者汇合生成 `RDD 2`，最后生成 `RDD 3`。

**思考问题：** 什么样的程序可能会产生这样的数据流（dataflow）？

![故障演示 II](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130053429414.png)

**灾难发生：** Worker 3 突然宕机（你当前屏幕截图里画着炸弹的那台机器），导致上面所有的 `p3` 分区数据全部丢失。但是Worker 1 上的 `p1` 和 Worker 2 上的 `p2` 完好无损，不需要重算。

**按图索骥（顺着血缘重算）：** 协调器（Coordinator）查看血缘图，精准定位出恢复最终结果 `RDD 3` 中的 `p3` 所需要的所有上游依赖（即你截图中**标绿的 `p3` 链路**），然后只把这部分缺失的计算任务重新派发给活着的 Worker 1 和 Worker 2 去重算。

![故障演示 III](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130053739470.png)

*注：这里还能看出一个伏笔——因为 `RDD 1a` 和 `RDD 1b` 到 `RDD 2` 是 `join` 操作，存在跨分区的依赖线，这也为后面讲“窄依赖 vs 宽依赖”和“长血缘链恢复慢”埋下了伏笔*



**用户可以控制：**

- **持久化（Persistence）：** 指定存储策略（例如：存放在内存中）
- **分区（Partitioning）：** 数据放置优化（例如：哈希分区 / hash partitioning）



示例：PageRank

> 公式长这样：
>
> $$PR(p_i) = \underbrace{\frac{1-d}{N}}_{\text{① 随机空降}} + \underbrace{d \sum_{p_j \in M(p_i)} \frac{PR(p_j)}{L(p_j)}}_{\text{② 顺着链接点过来}}$$
>
> 拆成两部分看，就非常直白了：
>
> 右半部分：投票与“权重平分”（顺着链接点过来）
>
> $$\sum_{p_j \in M(p_i)} \frac{PR(p_j)}{L(p_j)}$$
>
> - **$M(p_i)$**：所有**指向**页面 $p_i$ 的网页集合（谁给 $p_i$ 投了票）。
> - **$\frac{PR(p_j)}{L(p_j)}$**：页面 $p_j$ 自己有多大分量（$PR(p_j)$），除以它总共连出去多少个链接（$L(p_j)$）。
>   - **直觉**：如果一个**大网站**（$PR$ 高）只推荐了你一个链接（$L$ 小），你分到的权重就极高；如果它同时推荐了 100 个链接，那每个链接分到的含金量就会被稀释成 $\frac{1}{100}$。
> - **$\sum$**：把所有指向你的页面分给你的“含金量”全部加起来。
>
> 2. 左半部分与 $d$：防止死胡同的“阻尼系数”
>
> - **$d$（Damping factor，通常取 0.85）**：代表用户有 85% 的概率**继续顺着当前页面的链接往下点**。
> - **$1 - d$（约 0.15）**：代表用户有 15% 的概率**看腻了，不想点链接了**，直接自己在地址栏里随机输一个网址“空降”到全网 $N$ 个页面中的任意一个，所以每个页面平分到 $\frac{1-d}{N}$​​ 的基础保底分。
>
> 3. 为什么公式左右两边都有 $PR$？（迭代的本质）
>
>    你可能会奇怪：算 $p_i$ 的得分需要用到 $p_j$ 的得分，可 $p_j$ 的得分可能又依赖 $p_i$，这不是先有鸡还是先有蛋吗？
>
>    所以课件才强调它是**迭代算法**：
>
>    - **先随便猜**：一开始假设所有网页的 $PR$ 都是 `1`（对应课件第 26 页的初始表）。
>    - **反复套公式**：用上一轮的 $PR$ 算出新一轮的 $PR$，不断更新。
>    - **最终收敛**：论文证明，只要不断重复这个过程，大家的分数很快就会稳定下来不再变化，得到每个网页真正的权重。
>
> 理解 PageRank 公式最快的方式，是把它想象成“随机冲浪者（Random Surfer）”在互联网上闲逛的过程——**一个网页越重要，你在网上随便点链接时，落在它上面的概率就越高**

![PageRank 中数据集的血缘图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130054402837.png)

试着用 `join`、`map` 和 `reduce` 写出实现 PageRank 的伪代码。

```scala
val links = spark.textFile(...).map(...).persist() // (URL, links)
var ranks = // (URL, rank) 键值对组成的 RDD，初始值为 1

for (i <- 1 to ITERATIONS) {
  // 构建一个 (targetURL, float) 键值对组成的 RDD，
  // 表示每个页面发出的贡献值
  val contribs = links.join(ranks).flatMap {
    (url, (links, rank)) =>
      links.map(dest => (dest, rank / links.size))
  }
  // 按 URL 汇总贡献值，并计算新的 ranks
  ranks = contribs.reduceByKey((x, y) => x + y)
                  .mapValues(sum => (1 - d) / N + d * sum)
}
```



PageRank 推演（步骤 1：初始数据）

- **Links（链接表）：**
  - `http://a` $\rightarrow$ `http://b`
  - `http://b` $\rightarrow$ `http://c`
  - `http://c` $\rightarrow$ `http://a`
  - `http://a` $\rightarrow$ `http://c`
- **Ranks（初始排名）：** `(http://a, 1)`、`(http://b, 1)`、`(http://c, 1)`
- **语法说明：** `(a, b) => (a + b)` 定义了一个接收两个参数 `a` 和 `b` 并返回其和的函数。



（步骤 2：Join 合并）

执行 `links.join(ranks)` 后得到的表：

| **URL**    | **Links**              | **Rank** |
| ---------- | ---------------------- | -------- |
| `http://a` | `{http://b, http://c}` | `1`      |
| `http://b` | `{http://c}`           | `1`      |
| `http://c` | `{http://a}`           | `1`      |





（步骤 3：`flatMap` 计算贡献值）

- **对 Join 后的每一行应用函数（For each row in join, apply function to it）：** 函数遍历该行 `links` 集合中的每个链接。
- **示例（以 `http://a` 为例）：** 对 `{http://b, http://c}` 中的两个链接分别应用 `map()`，得到 `{(http://b, 1/2), (http://c, 1/2)}`。
- **每行的内部 `map` 结果（Inner map on each row）：**
  - `{(http://b, 1/2), (http://c, 1/2)}`
  - `{(http://c, 1)}`
  - `{(http://a, 1)}`
- **扁平化后的结果（Flattened）：**
  - `(http://b, 1/2)`
  - `(http://c, 1/2)`
  - `(http://c, 1)`
  - `(http://a, 1)`



（步骤 4：汇总并计算新 Rank）

- **按 Key 归约（`reduceByKey((x, y) => x + y)`）：** 对具有相同 Key 的行应用 `x + y` 合并：
  - `(http://a, 1)`
  - `(http://b, 0.5)`
  - `(http://c, 1.5)`
- **计算加权后的新 Rank（`mapValues`）：** 设 $d = 0.7$，$\frac{1-d}{N} = 0.1$：
  - `(http://a, 0.1 + 0.7 = 0.8)`
  - `(http://b, 0.1 + 0.35 = 0.45)`
  - `(http://c, 0.1 + 1.05 = 1.15)`
- **说明：** 新的 Ranks 表中，`b` 权重较低，因为只有 `a` 链接到它，且 `a` 链接了 2 个页面；`c` 权重较高，因为 `a` 和 `b` 都链接到了它。



PageRank 面临的挑战 (PageRank Challenges)

- **在故障容错方面（failure-wise），** 我们可能会遇到哪些用 MapReduce 写类似代码时不会遇到的问题？*（请花一分钟思考）*
- **在运行性能方面（runtime-wise），** 如果朴素地实现上述代码，可能会遇到什么问题？*（请花一分钟思考）*



示例：PageRank 分区优化

- **利用 Spark 对控制分区的支持！**
- 将 `rank` 及其对应的 `links` 分区到同一台机器上，以消除跨机器通信（cross-machine communication）。
- **图示对比：**
  - **未分区的 PageRank（PageRank without partitioning）：** `Links` 和 `Ranks` 之间存在大量跨机器连线。
  - **使用哈希分区的 PageRank（PageRank with hash partitioning）：** 相同域名的 `Links` 和 `Ranks` 落在同一台机器上，本地直接完成 Join。
- **代码：** `links = spark.textFile(...).map(...).partitionBy(myPartFunc).persist()`





RDD 的内部表示

![RDD 窄依赖与宽依赖算子对比示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130140329860.png)

**分区（Partitions）：** RDD 的原子数据块。

**依赖关系（Dependencies）：** 与父 RDD 之间的关系。

- **窄依赖（Narrow Dependencies）：** 父 RDD 的一个分区最多只被一个子 RDD 分区使用，**可以流水线执行（pipelined）**。

  - `map`、`filter`：典型的一对一，父分区 1 算完直接变成子分区 1。

    `union`：只是把两个 RDD 的分区直接合并起来，每个父分区依然只对应一个子分区。

    **Co-partitioned 的 `join`**：如果两个 RDD 事先用了相同的分区规则（比如前面 PageRank 例子中对 `links` 和 `ranks` 做相同的 Hash Partitioning），相同的 Key 已经在同一台机器的对应分区里了，直接本地 Join 即可。
- **宽依赖（Wide Dependencies）：** 父 RDD 的一个分区，会被**多个**子 RDD 的分区使用。。需要跨节点通信

  `groupByKey`：同一个 Key 的数据可能散落在所有父分区里，必须把每个父分区拆开，按 Key 重新分发到不同的子分区。

  未 Co-partitioned 的 `join`：两个表的相同 Key 不在同一个节点上，必须跨节点网络传输数据才能完成连接。

这直接决定了 Spark 的**执行速度**和**容错成本**。

**执行优化（流水线 vs. 切分 Stage）**

- 窄依赖可以做 Pipelining（流水线）：连续的窄依赖操作（比如 `filter` 完接着 `map`）会被打包在同一个 **Stage** 里，在同一台机器的内存中一次性算完，完全没有网络开销。
- 宽依赖是 Stage 的分界线：遇到宽依赖就必须触发 Shuffle（跨节点网络传输，通常伴随落盘），下游必须等上游所有节点都算完才能继续。

**容错恢复**（局部重算 vs. 全局雪崩）

- 窄依赖恢复极快：如果某个子分区丢了，只需要重算它对应的**那一个**父分区即可。
- 宽依赖恢复极慢：如果某个子分区丢了，因为它依赖上游所有的父分区，一旦上游没有缓存，就可能被迫把整个集群的上游数据全部重算一遍。这也是为什么 PPT 第 39 页强调：长血缘链 + 宽依赖时，必须手动 `persist()` 或做 Checkpoint 来截断血缘。

与 MapReduce 或关系型数据库（RDBMS）相比，Spark 将更多的控制权留给了用户。   



![Spark 作业 Stage 划分与算子 DAG 可视化](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130144002065.png)

### 

展示了 作业 8 详情：状态 `SUCCEEDED`，已完成阶段数 `4`。

DAG 可视化： 展示了 `Stage 112`、`Stage 113`、`Stage 114`、`Stage 115` 的执行流程，包含 `parallelize`、`mapPartitions`、`Project`、`Exchange`（数据混洗）、`ShuffledHashJoin`、`Aggregate` 等算子。





### 性能表现：迭代式机器学习 

![逻辑回归与 K-Means 首轮及后续迭代耗时对比](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130144201479.png)

**测试算法：** K-Means 与 逻辑回归（Logistic Regression）

**实验配置：** 10 轮迭代、10GB 数据集、25–100 台机器

**柱状图（首轮迭代 vs 后续迭代耗时，单位：秒）：**

- **逻辑回归：** Hadoop（首轮 80s / 后续 76s）、HadoopBM（139s / 62s）、Spark（46s / **3s**）。
- **K-Means：** Hadoop（115s / 106s）、HadoopBM（182s / 87s）、Spark（82s / **33s**）。

**注释：** HadoopBM 在首轮迭代中会将文本输入数据转换为更高效的二进制格式。   

![100GB 数据集下不同集群规模的迭代耗时扩展性对比](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130144241236.png)

**图 8：** Hadoop、HadoopBinMem 和 Spark 在处理 **100GB 数据集**、分别使用 **25 / 50 / 100 台机器** 时，首轮之后的单轮迭代耗时对比。

- **(a) 逻辑回归** 与 **(b) K-Means**：Spark 在不同集群规模下的后续迭代速度均大幅领先 Hadoop 与 HadoopBinMem。



### 故障与恢复

![第 6 轮迭代节点故障下的 K-Means 耗时与局部恢复表现](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130144250912.png)

- **图 11：** 发生故障时 K-Means 的各轮迭代耗时（横轴 1–10 轮，纵轴耗时/秒）。
- 在第 6 轮迭代开始时杀死了一台机器，触发 Spark 利用血缘关系对 RDD 进行局部重建：正常每轮约 56–59 秒，发生故障的第 6 轮耗时仅升至 **81 秒**，随后立即恢复正常。   



### Spark vs MR

Spark 已经从 MapReduce 手中接管了“大规模任意计算任务”。MapReduce 还有优势吗？基本没有；你几乎可以用 Spark 原封不动地表达任何 MapReduce 程序。   

### Spark vs RDBMS

- Spark 完全不涉及事务。
- Spark 比 MapReduce 有更多的优化机会，但仍主要靠手动优化，远不如 RDBMS 的优化器*（在 Spark 中这真的可能实现吗？）*。
- 有一定空间借鉴 RDBMS 的技术，例如连接（当然，空间比 MapReduce 大得多）。
- 用 Scala 程序还是 SQL 查询？Spark 提供了 **Spark SQL** 作为 SQL 层，就像 MapReduce 的 Hive 一样。
- 对于有更新操作或被频繁重复访问的数据，通常仍更倾向于使用 RDBMS。



### 历史的倒退？

《MapReduce：一次重大的倒退》（*"MapReduce: A Major Step Backwards"*）是 Mike Stonebraker 和 David DeWitt 在 2008 年发表的经典博客文章。[链接](https://homes.cs.washington.edu/~billhowe/mapreduce_a_major_step_backwards.html)

Spark 社区迅速吸纳了数据库学术界的批评，在后续版本中推出了 **DataFrame / Dataset API**，并开发了现代关系查询优化器 **Catalyst** 与整阶段代码生成引擎 **Tungsten**。现代 Spark 本质上已经演化为一个运行在分布式内存之上、深度吸收了经典数据库火山模型与向量化编译执行精髓的分布式关系型数据引擎。



以高魔奇幻写实风格渲染的、RDBMS 与 Spark 系统激战的抽象艺术图”。





































## 四、课后深度思考题

思考题 1：窄依赖与宽依赖在 Stage 调度切分与执行失败时的影响分析

试从分布式计算理论与集群网络 I/O 角度论证：
1. 为什么 Spark 的 DAG 调度器必须在所有宽依赖（ShuffleDependency）处将作业切分为不同的 Stage？
2. 若一个包含 1000 个分区的 Stage 在执行尾声时，单个 Worker 节点硬件宕机丢失了其负责的 1 个分区：对于窄依赖 Stage 与宽依赖 Stage，恢复代价各呈现何种量级差异？

思考题 2：粗粒度血统图容错与传统关系数据库 ARIES 算法的哲学对照

在 Lec 14 中我们深入推演了面向磁盘关系数据库的 ARIES 恢复体系（基于物理/生理日志的 Analysis, Redo, Undo）。
1. 试对比 Spark RDD 的血统（Lineage）与 ARIES 的预写日志（WAL）：两者在记录抽象层次、存储介质占用与恢复推演机制上有何根本异同？
2. 为什么说“不可变只读数据结构”是 Spark 能够抛弃复杂锁机制与 Undo 回滚逻辑的根源？

