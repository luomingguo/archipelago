---
title: 主页 ｜ 6.5830 数据库系统（Spring 2026）
type: course
course: 6.5830 数据库系统（Spring 2026）
course_id: '6.5830'
tags: [关系数据库, 查询优化, 事务处理, 分布式数据库]
status: complete
source: 'https://dsg.csail.mit.edu/6.5830/'
---
# 6.5830 数据库系统（Spring 2026）

> MIT CSAIL 数据系统组（Data Systems Group）研究生/本科生高阶核心课程  
> 授课教授：Prof. Michael Cafarella、Prof. Tianyu Li、Prof. Sam Madden  
> 官方主页：[MIT 6.5830 / 6.5831 Official Site](https://dsg.csail.mit.edu/6.5830/) · 课程日历：[Spring 2026 Schedule](https://dsg.csail.mit.edu/6.5830/sched.php)

## TL;DR

- 系统讲授关系数据库内核从数据模型、存储与索引、查询执行与优化，到事务并发与 ARIES 恢复的全栈机制。
- 覆盖并行与分布式数据库、列式存储 OLAP、向量检索与存算分离云原生数据库（Snowflake / Aurora）架构。
- 结合 *Readings in Database Systems*（Red Book）经典论文精读与 GoDB 教学内核实践，面向系统级工程实现。

## 课程介绍

### 先修课程

- 6.1210 算法导论
- 6.1800 计算机系统导论

### 课程描述

本课程旨在系统介绍数据库系统的理论基石与工程实现，核心聚焦于**关系代数与数据模型、查询优化、查询物理执行、事务并发控制与故障恢复**。本课程不是一门关于数据库应用设计或 SQL 业务开发的入门课，而是一门关于**“如何从零工程实现一个工业级高性能数据库内核”**的系统系统级硬核课程。

课堂涵盖数据库工程设计领域的经典主题：数据模型；数据库与模式设计；范式规范化与完整性约束；查询物理执行与向量化引擎；查询编译优化与代价模型估计；事务并发处理（ACID）；故障恢复算法（预写日志与 ARIES）；隔离级别与最终一致性；分布式、并行与无共享（Shared-Nothing）数据库；列式存储与 OLAP 分析型架构；流式处理；高维向量数据库检索；以及云原生“存算分离”数据库架构服务。

### 参考教材

- **核心必读文献集**：*Readings in Database Systems*（俗称 **Red Book 红宝书**，Peter Bailis, Joseph M. Hellerstein, Michael Stonebraker 编著，第 5 版）；
- **现代内核参考**：Alex Petrov *Database Internals: A Deep Dive into How Distributed Data Systems Work*。

## 课程内容全景

| 讲次 | 讲义标题 | 核心知识体系与技术焦点 | 配套实验与资料 |
| :--- | :--- | :--- | :--- |
| [Lec 1](./lec1.md) | 关系模型与 SQL I | 逻辑谓词模型、Codd 关系代数与数据独立性 | [奠基: Codd 1970 关系模型](./paper/codd_relational_model_1970.md) |
| [Lec 2](./lec2.md) | SQL II | 窗口函数、公用表表达式（CTE）、GROUP BY 扩展 | [研读: SQL 基础与关系模型](./paper/practical_intro_to_databases.md)<br />[必读: What Goes Around Comes Around](./paper/what_goes_around_comes_around.md) |
| [Lec 3](./lec3.md) | 模式设计与递归查询 | 模式关系建模、递归查询、复杂聚合与高级分析 | [研读: E-R 建模与范式理论](./paper/data_modeling_and_normalization.md) |
| [Lec 4](./lec4.md) | 数据库内部架构：存储与缓冲池 | Slotted Page 物理页面布局、元组封装与时钟缓冲池 | [必读: Architecture of a DB System](./paper/architecture_of_a_database_system.md) |
| [Lec 5](./lec5.md) | 索引机制与访问路径 | B+ 树分裂合并、GiST 空间索引与访问代价计算 | [必读: R*-Tree 与 B+ 树外存索引](./paper/rtree_multidimensional_indexing.md)<br />[研读: 外存存储架构](./paper/architecture_of_a_database_system.md) |
| [Lec 6](./lec6.md) | 查询执行引擎与算子处理 | 火山迭代模型、物化 vs 流式、向量化与 JIT 编译 | [必读: 查询执行架构](./paper/architecture_of_a_database_system.md) |
| [Lec 7](./lec7.md) | 连接算法与物理执行 | 嵌套循环连接（NLJ/BNLJ）、Grace Hash Join、Sort-Merge | [必读: Join Processing 代价分析](./paper/join_processing_hash_sort_merge.md) |
| [Lec 8](./lec8.md) | 查询优化器：规则与代价 | 关系代数等价重写、Selinger 动态规划连接定序 | [必读: Selinger 查询优化奠基](./paper/selinger_query_optimization.md) |
| [Lec 9](./lec9.md) | 模式设计与范式理论 | 函数依赖（FDs）、无损分解、BCNF 与 3NF 判定 | [研读: 范式与列存投影](./paper/cstore_column_store.md) |
| [Lec 10](./lec10.md) | 分析型数据库：列式存储 | C-Store 架构、字典压缩、游程编码与延迟物化 | [必读: C-Store 列式存储](./paper/cstore_column_store.md) |
| [Lec 11](./lec11.md) | 事务处理与两阶段锁 | 冲突可串行化、优先图判定与严格两阶段锁（Strict 2PL） | [必读: 并发控制与恢复理论](./paper/concurrency_control_and_recovery.md) |
| [Lec 12](./lec12.md) | 乐观并发控制与快照隔离 | OCC 读/验证/写三阶段、快照隔离、写倾斜异常 | [必读: Kung OCC](./paper/optimistic_concurrency_control_kung.md) |
| [Lec 13](./lec13.md) | 故障恢复原理与日志体系 | 存储层次崩溃模型、预写日志（WAL）、Steal/No-Force | [必读: ARIES 恢复系统总览](./paper/aries_recovery_algorithm.md) |
| [Lec 14](./lec14.md) | 故障恢复精讲：ARIES 算法 | ARIES 三阶段分析、重做 Redo、撤销 Undo 与 CLR | [必读: ARIES 恢复系统精读](./paper/aries_recovery_algorithm.md) |
| [Lec 15](./lec15.md) | 并行与分布式数据库架构 | Shared-Nothing 架构、分片策略、Exchange 算子 | [研读: 分布式事务体系](./paper/rstar_distributed_2pc.md) |
| [Lec 16](./lec16.md) | 分布式事务与两阶段提交 | 协调者阻塞危机、2PC 提交状态机、Paxos 共识融合 | [必读: R* 分布式事务与 2PC](./paper/rstar_distributed_2pc.md) |
| [Lec 17](./lec17.md) | 向量数据库与高维向量检索 | 词向量嵌入、维数灾难、ANN 检索、HNSW 图索引 | [扩展: 分布式高维存储](./paper/amazon_dynamo_sosp2007.md) |
| [Lec 18](./lec18.md) | 最终一致性与去中心化架构 | CAP / PACELC 定理、Dynamo 一致性哈希、矢量时钟、逆熵 | [必读: Amazon Dynamo](./paper/amazon_dynamo_sosp2007.md) |
| [Lec 19](./lec19.md) | 大规模集群计算：Spark | MapReduce I/O 瓶颈、RDD 血统容错、Shuffle 洗牌 | [必读: Spark 弹性分布式数据集](./paper/spark_rdd_cluster_computing.md) |
| [Lec 20](./lec20.md) | 云原生数据库：Aurora 与 Snowflake | 存算分离架构、Aurora 存储下推、Snowflake 微分区 | [必读: Snowflake 云原生数仓](./paper/snowflake_elastic_data_warehouse.md) |
| [Lec 21](./lec21.md) | 高级基数估计与概率概要算法 | 等深直方图、HyperLogLog、Count-Min Sketch、布隆过滤器 | [研读: 基数估计与概率概要算法](./paper/selinger_query_optimization.md) |
| [Lec 22](./lec22.md) | 语义算子与数据库内置 AI | 大模型端到端推断下推、语义 Join、自然语言查询算子 |  |

### 阅读任务

本课程紧扣顶会与红宝书（*Red Book: Readings in Database Systems*）核心论文展开，知识库已完成全套核心文献的中文深度精读与课前思考题解答：

1. [A Practical Introduction to Databases：SQL 基础与关系模型数学基石 (Painter-Wakefield 2024)](./paper/practical_intro_to_databases.md) · 配套 Lec 1-2
2. [What Goes Around Comes Around：数据模型半个世纪的技术轮回 (Stonebraker & Hellerstein 2005)](./paper/what_goes_around_comes_around.md) · 配套 Lec 1-3
3. [A Relational Model of Data for Large Shared Data Banks：关系数据模型开山之作 (Codd 1970)](./paper/codd_relational_model_1970.md) · 配套 Lec 1-2
4. [A Practical Introduction to Databases：实体联系建模、关系代数与模式范式理论 (Painter-Wakefield 2024)](./paper/data_modeling_and_normalization.md) · 配套 Lec 3
5. [Architecture of a Database System：关系型数据库系统架构设计全景 (Hellerstein, Stonebraker, Hamilton 2007)](./paper/architecture_of_a_database_system.md) · 配套 Lec 4, 6
6. [The R*-Tree 与外存索引机制：高维空间检索与 B+ 树物理存储 (Beckmann et al. 1990)](./paper/rtree_multidimensional_indexing.md) · 配套 Lec 5
7. [Join Processing in Database Systems：大内存时代连接算法代价与演进 (Shapiro 1986)](./paper/join_processing_hash_sort_merge.md) · 配套 Lec 7
8. [Access Path Selection：Selinger 关系查询优化器奠基之作 (Selinger et al. 1979)](./paper/selinger_query_optimization.md) · 配套 Lec 8
9. [C-Store：列式存储数据库架构开山之作 (Stonebraker et al. 2005)](./paper/cstore_column_store.md) · 配套 Lec 9-10
10. [Concurrency Control and Recovery：事务并发控制与故障恢复理论基石 (Franklin 1997)](./paper/concurrency_control_and_recovery.md) · 配套 Lec 11
11. [Optimistic Concurrency Control：Kung-Robinson 乐观并发控制奠基之作 (Kung & Robinson 1981)](./paper/optimistic_concurrency_control_kung.md) · 配套 Lec 12
12. [ARIES：基于预写日志的细粒度崩溃恢复算法 (Mohan et al. 1992)](./paper/aries_recovery_algorithm.md) · 配套 Lec 13-14
13. [Distributed Transaction Management in R*：两阶段提交协议与优化变体 (Mohan et al. 1986)](./paper/rstar_distributed_2pc.md) · 配套 Lec 15-16
14. [Dynamo：亚马逊高可用去中心化键值存储系统 (DeCandia et al. 2007)](./paper/amazon_dynamo_sosp2007.md) · 配套 Lec 18
15. [Resilient Distributed Datasets：Spark 弹性分布式内存计算 (Zaharia et al. 2012)](./paper/spark_rdd_cluster_computing.md) · 配套 Lec 19
16. [The Snowflake Elastic Data Warehouse：云原生数仓存算分离架构 (Dageville et al. 2016)](./paper/snowflake_elastic_data_warehouse.md) · 配套 Lec 20
