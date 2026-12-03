---
title: 向量数据库
type: lecture
lecture: 17
tags: [向量数据库, 近似最近邻, HNSW, 高维索引]
status: complete
source: 'https://dsg.csail.mit.edu/6.5830/'
---
# Lec 17 向量数据库

总览

- 词嵌入
- 检索增强生成（*Retrieval Augmented Generation，RAG*）
- 向量数据库（Vector DBs）

## 一、词嵌入

思想： 学习每个词的高维表示

- 比如，`Cat: {0.002, 0.244, 0.546, ..., 0.345}`

需要一个函数 $W(\text{word})$，返回编码该词的向量。

**应用： ？？？**

Kidding！**应用 == 一切**

![词嵌入的性别关系向量差示例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130170754130.png)

词嵌入的性质：

- 词与词之间的关系对应于向量之间的差值
- 图示：MAN → WOMAN，UNCLE → AUNT，KING → QUEEN

问题：

- 嵌入空间应该多大？
  - 与其他机器学习问题一样存在权衡——更强的表达能力 vs. 效率与过拟合。
- 我们如何找到 $W$？
  - 通常将其作为涉及相邻词的预测或分类任务的一部分来学习。

### 首次尝试

![5词窗口有效性判别模型结构](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130171407063.png)

- 输入数据是来自有意义句子的 5 个词的组合，例如 `"one of the best places"`。将其中一半样本的中间词替换为随机词，例如 `"one of function best places"`。
- $W$ 是一个从词到 50 维向量的映射（取决于参数 $Q$）
- 将 5 个词嵌入输入到模块 $R$ 中，判断其是有效或者无效
- 优化参数  $Q$ 以做出更好的预测。

### Word2vec

Word2Vec 是一组用于生成词嵌入的（相对）简单的方法，其利用上下文预测词。 它有两个版本 / 训练方法：

- **CBOW**（输入上下文词 $w(t-2), w(t-1), w(t+1), w(t+2)$，经投影求和预测中心词 $w(t)$ ）
- **Skip-gram**（输入中心词 $w(t)$，预测上下文词）
- 区别只在于训练时让模型做哪道"填空题"

![CBOW与Skip-gram架构对比](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130171446793.png)

::: definition 词袋模型（*Bag of word，BOW*）
是词频的向量表示，其向量长度必须等于词汇表大小，缺点是丢弃了词序，这是一种非常老的方法
:::

利用了“分布假说（*distributional hypothesis*）”：两个词的语义相似度反映了它们所出现的语言上下文的相似度。
词是 $n$​ 维布尔空间中的点。示例：`"Cat jumped on dog"` 和 `"Dog jumped on cat"` 得到的向量完全相同 `[1, 0, 0, 1, ..., 1, 1, 0]`。

> 思考：这种方法有什么缺点？

- 一句话的向量只记录"哪些词出现过"，不记录顺序。两句话用的词完全相同，所以向量相同，余弦相似度等于 1，可意思正好相反。
- 它还有第二个毛病：cat 和 kitten 各占一个维度，彼此正交，相似度是 0。这个表示法完全不知道它俩是近义词。



::: definition 连续词袋模型（*Continuous Bag of Words, CBOW*）
作为向量，它取目标词前 $n$ 个词和后 $n$ 个词的词嵌入并将它们相加，类似一种“填缺失词”的任务，嵌入描述了“缺失词”如何影响在其上下文窗口中看到周围词的概率，即使去除了词序，效果也很好——向量之和已足够有意义来推断缺失的词。
:::

简单说， CBOW核心思想是**使用上下文词的组合表示来预测缺失的词**。

连续词袋模型示例

- 例句：`"The cat sat on floor"`，窗口大小 $= 2$。
- 输入：`the` ($w(t-2)$)、`cat` ($w(t-1)$)、`on` ($w(t+1)$)、`floor` ($w(t+2)$)。
- 投影（*PROJECTION*）：求和。
- 输出：`sat` ($w(t)$)。

![CBOW模型结构示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130225235783.png)

#### CBOW 

![CBOW 矩阵结构图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201012942478.png)

输入（多个One-hot 向量）$\times$ 矩阵 $W$（大小 $V \times N$）取平均 $\rightarrow$ 隐藏层（$N$ 维向量，所有输入词向量的平均值）$\times$ 矩阵 $W'$（大小 $N \times V$）$\rightarrow$ 输出层（经过 softmax 得到概率 $y_1 \dots y_V$）。

CBOW 矩阵结构翻译成人话，整个过程只有三步：**查表 $\rightarrow$ 求平均 $\rightarrow$​ 打分猜词**。

![CBOW输入层到隐藏层查表求平均过程](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201090640392.png)

1. 输入层 $\rightarrow$​ 隐藏层：本质就是“查表”

   - One-hot 向量：假设词表里一共有 $V$ 个词（比如 10,000 个）。`cat` 的输入向量长度就是 $V$​，只在 `cat` 对应的位置是 `1`，其余全是 `0`
   - 矩阵 $W$（大小 $V \times N$）：把它想象成一本词向量字典。词表有 $V$ 个词，我们想给每个词分配一个 $N$ 维向量（比如 $N=300$），所以这本字典有 $V$ 行、$N$​​ 列。（在纯线性代数里，我们习惯把向量写成列向量，行数=维度数；机器学习习惯于这相反，数据库表里，大家习惯**按行存数据**）
   - 为什么做矩阵乘法？ 用一个“只有一个 1、其余全是 0”的向量去乘矩阵 $W$，数学效果等价于直接把对应那个词的向量抽出来。
     - $W^T$✖️`cat`  ，就是直接把红色的那一列`[2.4, 2.6, ..., 1.8]` 抽出来，得到 $v_{\text{cat}}$​
     -  $W^T$✖️`on`，就是把 `[1.8, 2.9, ..., 1.9]` 抽出来，得到 $v_{\text{on}}$
   - 隐藏层（求平均）：把抽出来的上下文词向量直接取平均，得到一个 $N$ 维向量 $\hat{v} = \frac{v_{\text{cat}} + v_{\text{on}}}{2}$。这就是上下文的“综合特征”

2. 隐藏层 $\rightarrow$​ 输出层：本质就是“打分猜词”

   ![CBOW隐藏层到输出层Softmax打分过程](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201092026039.png)

   1. **矩阵 $W'$（大小 $N \times V$）**：现在我们手里有一个 $N$ 维的上下文特征 $\hat{v}$，但我们要从词表的 $V$ 个词里猜出正确答案，所以需要用 $W'$ 把它从 $N$ 维变回 $V$ 维。

      - 至于它怎么来的？——跟W一样，通过训练，一开始可能是随机数，再靠做题改错一点点练出来的

   2. **前向做题，计算得分 $z$**：$\hat{v}$ 乘以 $W'$ 后，会得到一个长度为 $V$ 的向量 $z$，里面的每个数字代表词表中对应词的“匹配得分”。

   3. **Softmax 转概率**：得分有正有负不好看，所以用 Softmax 把这 $V$ 个分数转化成加起来等于 1 的概率分布 $\hat{y}$​。

      - 计算 $z = W'^{T} \hat{v}$（$W'$ 大小 $N \times V$，$z$ 为 $V$ 维），$\hat{y} = \text{softmax}(z)$。
      - Softmax 将向量转化为概率分布：$\sigma(\vec{z})_i = \frac{e^{z_i}}{\sum_{j=1}^K e^{z_j}}$。

   4. **我们希望预测的概率分布 $\hat{y}$ 尽可能接近真实目标 $y_{\text{sat}}$**（即 `sat` 对应位置的概率趋近于 1，其余趋近于 0）。如果模型给 `sat` 的概率不够高，就通过反向传播去微调 $W$ 和 $W'$ 里的数字，直到它猜得越来越准。

      - **调 $W'$**：把 `sat` 在 $W'$ 里对应的向量往 $\hat{v}$ 的方向拉近一点（让下次点积得分更高），把猜错的词推远一点。

      - **调 $W$**：把 `cat` 和 `on` 在 $W$ 里对应的向量也微调一下，让它们的平均特征 $\hat{v}$​ 更容易匹配到 `sat`
      - 拿着几百万、上亿个句子，把第 2～4 步重复无数遍。慢慢地，$W$ 和 $W'$ 里的随机数就被“磨”成了真正蕴含语义的词向量

#### Skip gram

Skip gram 实现 word2vec 的另一种架构。核心思想：使用输入词的表示来预测其上下文（与 CBOW 用上下文预测中心词相反）。从单个词嵌入开始，尝试预测周围的词。

> 这怎么可能行得通？？？词嵌入本身不正是我们要寻找的目标吗！

![Skip-gram模型结构示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201095916772.png)

示例：Skip-gram（窗口大小 = 2），例句为`Sam likes Celine Dion and biking`
首先生成大量目标输入/输出词对：

- `(Sam, likes)`, `(Sam, Celine)`
- `(likes, Sam)`, `(likes, Celine)`, `(likes, Dion)`
- `(Celine, Sam)`, `(Celine, likes)`, `(Celine, Dion)`, `(Celine, and)` 等。

![Skip-gram滑动窗口生成训练词对示例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201101053288.png)

![Skip-gram神经网络与Softmax输出层结构](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201101139704.png)

- 输入向量：词的One-hot编码，大小为 $1 \times V$（图中为 10,000 维，在 `"ants"` 位置为 1）。
- 隐藏层（线性神经元）：输入层和隐藏层之间连着一个  $V \times E$（$10,000 \times 300$） 的权重矩阵，也就是词向量字典（$E$ 是嵌入维度，超参数，图中为 300 个神经元）
  - “线性”的意思就是不做复杂的非线性激活，直接原样输出
  - 相乘的结果就是直接把 `"ants"` 对应的那一行 300 维向量抽出来
- 输出层（Softmax 分类器，还是打分猜词）：
  - 输出层有 10,000 个神经元，对应词表里的每一个词（`"abandon"`, `"ability"`, `"able"` ... `"zone"`）。
  - 隐藏层的 300 维向量会乘上输出层的权重矩阵（大小 $300 \times 10,000$，相当于 CBOW 里的 $W'$），算出词表里每个词的匹配得分，再经过 Softmax 转成 10,000 个概率。
  - 每个概率的含义是：“如果当前词是 `ants`，那么在它附近随机挑一个位置，正好出现这个词的概率有多大？”
- 输出层的目标值来自上一步生成的训练数据词对。
  - 比如 `(Sam, likes)`、`(Sam, Celine)`。训练时，每次只喂给网络一对：
    - 输入 `Sam` $\rightarrow$ 希望输出层在 `likes` 位置的概率尽可能接近 1；
    - 下一次再输入 `Sam` $\rightarrow$​ 希望输出层在 `Celine` 位置的概率尽可能接近 1
    - 不断重复这个过程，如果两个词（比如 `"ants"` 和 `"bees"`）经常在相似的上下文里出现，网络为了给它们预测出相似的周围词概率，就会在训练中把它们的 300 维隐藏层向量“磨”得越来越接近。

![Skip-gram隐藏层权重矩阵作为词向量查找表](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201102402847.png)

#### CBOW vs. Skip-gram

**CBOW**：需要的数据较少，对生僻词效果通常较差。

**Skip-gram**：需要的数据较多，对生僻词效果更好。



#### Word2vec 的缺点

1. 语序丢了
2. 一次多义，一个词只有一个向量。
   - word2vec 本质上是一张查找表 W(词) → 向量。不管"苹果"出现在哪句话里，查到的都是同一行
3. 所有词等权，关键词被稀释
   - "HNSW" 出现 2 次       → 占总量的 2/300
     "的 / 了 / 是 / 一个"   → 加起来可能占 1/4
   - 它在现代模型里并没有被完全解决

问题：10,000 个词和 300 维嵌入会产生庞大的参数空间需要学习；而且 1 万词在实际应用中只是极小规模。训练缓慢，且需要海量数据，尤其是为了学习不常见的词。

思考：有什么办法能让这种方法更具可扩展性？



#### Word2vec 改进

**词对与短语**

思想：将常见的词对或短语视为单个“词”。例如 `Boston Globe`（《波士顿环球报》）与单独的 `Boston` 和 `Globe` 含义不同，应作为一个整体进行嵌入。

方法：将共同出现频率相对于各自单独出现频率较高的词组合成短语；优先选择由低频词组成的短语，避免把 `"and the"` 或 `"this is"` 这种高频词组合成短语。

优缺点：增大了词汇表规模，但降低了训练开销。



**高频词下采样（subsample frequent words）**

- 思想：对高频词进行下采样以减少训练样本数量。
- 丢弃某个词的概率与其词频相关：越常见的词被丢弃的概率越高；不常见的词（占比 $< 0.26\%$）全部保留。例如移除部分 `"the"`。
- 好处：如果窗口大小为 10，移除文本中某个 `"the"` 后，在训练其余词时，`"the"` 就不会出现在它们的上下文窗口中。



**选择性更新（selective updates）**

- 思想：使用**负采样（Negative Sampling）**，使每个训练样本只更新模型中极小比例的权重。
- 观察：网络的“正确输出”是一个One-hot 向量，即 1 个神经元输出 1，其余数千个输出神经元输出 0。
- 方法：通过负采样，随机只选择少量“负样本词”（比如 5 个，即希望网络输出 0 的词）来更新它们的权重，同时仍然更新“正样本词”的权重。



### 词类比

词类比（Word Analogies），用于检验线性关系（Mikolov et al., 2014）
$$
a : b :: c : ?  \rightarrow d = \arg\max_x \frac{(w_b - w_a + w_c)^T w_x}{\Vert{}w_b - w_a + w_c\Vert{}}
$$

示例：`man:woman :: king:?`

![词类比向量运算示例：king减man加woman等于queen](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201095700363.png)

国家与首都的词类比图示

![国家与首都词向量平行关系分布图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130215624232.png)

展示了国家（如 China、Russia、Japan、Germany、France 等）与对应首都（Beijing、Moscow、Tokyo、Berlin、Paris 等）在向量空间中具有几乎平行的方向和相近的距离。

## 二、RAG

**向量相似度应用**：

- 聚类（Clustering）
- 下一个词预测（Next word prediction）
- 语义搜索（Semantic Search）
- 翻译（Translation）
- 如果能获得不同输入类型的联合嵌入，就可以实现**跨模态相似度**计算（例如：猫的图片应映射到接近单词 `"cat"` 的位置）。

LLMs 的内部工作原理对今天来说太复杂了。目前我们仅将其视为黑盒系统（而不是作为嵌入本身的消费者）

LLM的任务示例：

- “给我写一首关于数据科学的诗”
- “总结上面这段话”
- “为什么我的打印机不工作了？答案可以在上面 45,293 篇技术支持文章中的某一篇里找到”
- “哪个商品最相关？`<这里有 1430 万个商品>`”

### RAG 为 LLM 预构建上下文

![RAG检索增强生成工作流程图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201103201088.png)

流程图：

1. 提示词（Prompt）+ 查询（Query）输入应用。
2. 将查询发送去搜索相关信息（从知识库 Knowledge Sources 检索）。
3. 返回用于增强上下文的相关信息。
4. 将  提示词 + 查询 + **增强上下文** 一起发送给大语言模型端点。
5. 返回生成的文本回复。

RAG 的优势：

- 简单，但优势众多！
- 绕过上下文长度限制。
- 通过编辑文章数据库即可改进结果。
- 避免重新训练的成本（通常非常昂贵；如果数据库在不断变化，甚至不可能重新训练）。
- 无需将可能敏感的数据放入训练集中。
- 通常是获得高质量结果的最简单途径。

其他用途：

- 扩展 LLM“记忆”：如果你和 Claude 或 moltbot 的对话非常非常长，聊天机器人可以使用 RAG 从历史记录中选择性地调入过去的记忆。
- LLM 回答缓存：LLM 生成回答的计算开销极大；当新查询到来时，先回头检查之前是否回答过类似的问题。

### Agentic 架构

#### 不带记忆系统的智能体架构

其流程图：用户输入（User Input）$\rightarrow$ LLM $\rightarrow$ 分支：

![不带记忆系统的智能体架构图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201103616338.png)

- 向人类提问（Question for Human）$\rightarrow$ 人类回答（Human Answer）$\rightarrow$ 反馈回 LLM。
- 系统输出（System Output）。
- 工具使用（Tool Use）$\rightarrow$ 工具结果（Tool Result）$\rightarrow$ 反馈回 LLM。

#### 带记忆系统的智能体架构

在 LLM 与外部交互之间加入了**智能体记忆系统（Agentic Memory System）**，包含：

![带记忆系统的智能体架构图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201103723084.png)

- 数据标注（Data Annotations）
- 处理记录（Processing Records）
- 文档摘要（Document Summaries）
- 提取的人类操作流程（Extracted Human Procedures）
- 上下文编排（Context Marshalling）

注：我们需要检索多种类型的文本标注

## 三、向量数据库

### 定义与流程

带有 `VECTOR` 数据类型的关系型数据库（或专用数据库），支持对数亿甚至数十亿数据对象进行快速查询，并处理分布式运行、容错等问题。

![向量数据库嵌入与查询流程示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130174015789.png)

流程图：内容（Content）和应用的查询（Query）经嵌入模型（Embedding Model）转为向量嵌入（Vector Embedding），存入/查询向量数据库（Vector DB ），返回查询结果。

#### 使用向量数据库进行 RAG 管理

![向量数据库索引查询与后处理三阶段流程](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130174124659.png)

- 流程：向量（Vectors）$\rightarrow$ 1. **索引（Indexing）** $\rightarrow$ 向量数据库（Vector Database）$\rightarrow$ 2. **查询（Querying）** $\rightarrow$ 3. **后处理（Post Processing）**。

### 查询效率

```python
for w in words:
  curDist = distance(q, w)
  if curDist < bestDist:
    bestDist = curDist
    bestAnswer = w
```

线性扫描代码：遍历 `words` 中的每个词 `w`，计算 `distance(q, w)` 并记录最小距离。 思考：`len(words)` 有多大？如果换成 `len(products)`呢？

- 对于 $d$ 维空间中的 $n$ 个点，最近邻的线性搜索复杂度为 $O(nd)$。
- 如果 $d = 300$ 且 $n$ 极其庞大，这会非常慢。
- 我们需要近似最近邻（Approximate Nearest Neighbor, ANN）。

加速搜索的三种基本方法：

1. 向量压缩（Vector Compression）
2. 哈希（Hashing）
3. 索引（Indexing）

#### 向量压缩

![随机投影降维示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130175114115.png)

向量压缩是指通过使用更低维度的向量来减少计算量。

**随机投影（Random projection）**是一种简单的方法：用随机矩阵生成器生成一个目标维度矩阵，将 $n$ 维向量与该矩阵做点积，得到 $m$ 维向量（$m < n$）。

#### 哈希

标准哈希提供 $O(1)$ 的查找速度（键 $\rightarrow$ 哈希函数 $\rightarrow$ 哈希桶 $\rightarrow$ 值）
![标准哈希示例](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130175201765.png)

每个键都乖乖落进了不同的桶里，没有发生冲突，查一个精确 ID 只要 $O(1)$ 时间

> 为什么标准哈希在这里行不通？

传统哈希旨在**最小化**冲突，而**局部敏感哈希（Locality Sensitive Hashing, LSH）**却恰恰相反，LSH 旨在**最大化**相似输入的冲突（故意让相似的键“撞”进同一个桶里）

![LSH的流程](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201153134921.png)

**插入数据库时**

- 将输入向量 $v$ 拆分为多个子向量（“签名”/signatures）
- 分别对每个子向量进行哈希并存储。

**查询数据库时**：

![局部敏感哈希分段匹配候选对示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130175501976.png)

- 将查询向量 $q$​ 拆分为子向量并分别哈希；
- 分别对每个子向量进行哈希
- 当 $q$ 与某个数据对象 $d$ 共享同一个桶匹配时，$d$ 即成为一个匹配候选者（match candidate）
- 计算 $q$​ 与所有候选者之间的传统距离
- 图示，签名 $a$ 和签名 $b$ 分别切分为 3 段，经 `hash 1`、`hash 2`、`hash 3` 映射。只要在任意一个哈希表中发生桶匹配（图中为 `hash 3` 匹配），$a$ 和 $b$ 就成为**候选对（candidate pair）**。

假设有**一组**哈希函数，当距离越小时（即相似度越高），发生桶冲突的概率越大：

1. 创建 $L$ 个哈希表，每个表包含 $k$ 个哈希函数。
2. 将所有 $n$ 个 $d$ 维向量哈希到这 $L$ 个表中。
3. 对于查询 $q$，将其哈希到这 $L$ 个表中。
4. 从表中获取候选集。
5. 评估每一个候选对象，或在检索到“足够多”的项目后终止。

**更形式化地说……（LSH 参数与复杂度）**

- 重要参数 $L$ 和 $k$：$L$ 是哈希表的数量，$k$ 是每个表 $l \in L$ 关联的哈希函数“宽度”。
- 插入时间：$O(nLkt)$（$t$ 为哈希计算时间）。
- 存储空间：$O(nL)$。
- 增大 $L$ 和 $k$ 可以提高找到“邻近”点的概率，你可以通过调节 $L, k$ 来控制这一概率。

#### 索引

在哈希中遇到的同样问题也阻止了我们使用传统索引：

- 向量可能非常相似但并不完全相同。
- 如何在 300 维空间中对对象进行排序？

让我们尝试可导航小世界图（*Navigable Small World, NSW*）搜索，以实现快速的近似最近邻搜索。

##### NSW

下面展示了贪心搜索伪代码 `Greedy_Search(q, v_entry_point)`：从入口点出发，遍历当前节点的所有邻居，如果某个邻居离查询点 $q$ 更近，就跳到该邻居继续递归搜索，直到没有更近的邻居为止。

![NSW贪心搜索算法伪代码](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130175726899.png)

思考：这一定每次都能找到最近邻吗？

![NSW贪心搜索路径与局部最优问题示意](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130175742490.png)

**Voronoi 邻居**

只有当图里每个节点的邻居都包含它所有的 Voronoi 邻居（即构成图里这种完美的黑线网络）时，贪心搜索才 100% 保证能找到真正的最近邻，不会半路卡在局部最优解里。

思考：即便满足了，还有什么问题？（注：高维下构造和维护代价极高，且步数可能很多）。

NSW 图示

![Delaunay三角剖分与Voronoi邻居几何关系图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261130175807333.png)

黑点（数据节点）：代表数据库里实际存储的向量/数据点。黑色连线表示局部（短距离），连接互为 **Voronoi 邻居**的两个黑点；红色连线表示“长距离（long distance）”连接（用于从入口点快速跳到查询点附近）。

> 什么是 Voronoi 邻居？想象把整个平面按“离哪个黑点最近”划分成很多块地盘（Voronoi 区域），只要两个黑点的地盘**有公共边界**，就用黑线把它们连起来。所有这些黑线组成的三角形网格，就是 Delaunay 三角剖分。
>
> 灰色的圆（外接圆）：每一个由黑线围成的三角形，都有一个穿过它三个顶点的外接圆。
>
> - 注意一个神奇的性质：任何一个灰色圆的内部，都不包含其他任何黑点（这叫“空圆特性”，也是判断这些黑线是不是标准 Voronoi 邻居的数学条件）。
>
> **红点（外接圆圆心）**：每个灰色圆的圆心。如果你把相邻三角形的红点连起来，画出来的多边形边界就是每个黑点的“地盘”（Voronoi 图）。

它是如何工作的？

![NSW短程与长程连接搜索路径示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201125831247.png)

图的构造满足：

- 一些边是“短程”的，近似于 Delaunay 图，提供基础连通性以确保贪心搜索有效。
- 一些边是“长程”的，用于实现对数级（logarithmic）的搜索扩展性。

插入算法（Insertion Algorithm）

- 对于每个新进入的对象：
  - 找到它的 $f$ 个最近邻（尝试 $w$ 次搜索）。
  - 将新对象与每个邻居双向连接。
- 就这么简单！不过需要调优参数 $f$ 和 $w$。
- 核心思想：随着对象不断插入，图逐渐被“填满”，早期建立的短程连接会被“拉伸”变成后期的长程连接。
- 这并不完美：$f$-最近邻不保证能构成 Delaunay 图；增大 $w$ 可以提供更多机会来避免贪心搜索失败。

**性能表现（Behavior - 跳数）**

- 图表（Fig. 2）：不同维度（$d = 2, 3, 5, 10, 20, 50$）欧氏数据下，贪心搜索的平均跳数（Average hop count）随数据集大小（$10^3$ 到 $10^6$）的变化。

![NSW平均跳数随数据集规模对数增长曲线](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201125811323.png)

- 呈对数级增长趋势，明显体现了可导航小世界（NSW）特性。

**性能表现（Behavior - 访问比例）**

- 图表（Fig. 5）：在约 2200 万个元素的数据集上，以 0.999 召回率执行单次 10-NN 搜索时，平均访问的数据库元素比例（%）随维度（Dimension 2 到 20）的变化（20 维时仍不到 0.07%）。

![NSW在2200万数据集上的访问节点比例曲线](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201125750786.png)

##### 分层可导航小世界图（HNSW）

![HNSW分层可导航小世界图结构示意图](https://tc-1258979383.cos.ap-guangzhou.myqcloud.com/image-20261201125736241.png)

也可以采用显式分层的版本，搜索者在不同层级（如第 2 层入口层 $\rightarrow$ 第 1 层 $\rightarrow$ 第 0 层）之间逐层向下过渡。
