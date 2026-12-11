
## 从核心架构、Attention 算法到大模型训练与工程优化

---

## 一、Transformer 的诞生背景与设计动机

### 1.1 为什么需要 Transformer？

在 Transformer 出现之前，处理自然语言序列的主流模型主要是 RNN、LSTM 和 GRU。

这类模型按照序列顺序逐步处理 Token，每一步将当前输入和上一时刻的隐藏状态结合，得到新的隐藏状态。

例如：

```
今天 → 天气 → 很 → 好
```

模型需要按照顺序处理每个 Token。

这种方式存在三个主要问题：

**问题一：难以并行计算**

RNN 的当前时刻依赖前一个时刻的隐藏状态，因此必须按照序列顺序计算，难以充分利用 GPU 的并行计算能力。

**问题二：长距离依赖建模困难**

虽然 LSTM 通过门控机制缓解了传统 RNN 的梯度消失问题，但当两个重要信息相距很远时，信息仍然需要经过多个时间步传递。

**问题三：信息交互路径较长**

如果一句话开头的 Token 需要与结尾的 Token 建立联系，RNN 通常需要通过中间多个时间步传递信息。

### 1.2 Transformer 带来了什么改变？

2017 年，Google 团队发表论文《Attention Is All You Need》，提出 Transformer 架构。

Transformer 的核心变化是：

**不再依赖循环结构逐步传递信息，而是通过 Attention 机制直接建立不同 Token 之间的信息交互。**

![](../images/RNN与Transformer对比图.png)

Transformer 训练时可以并行处理序列中的多个位置。

需要注意：

- 训练阶段：可以并行计算多个 Token 位置。
    
- 推理阶段：自回归生成通常仍然需要逐 Token 进行。
    

因此，Transformer 不只是让 RNN 运行得更快，而是改变了序列信息的组织和交互方式。

---

## 二、Transformer 整体架构

### 2.1 原始 Transformer 的整体结构

原始 Transformer 采用 Encoder-Decoder 架构。

Encoder 负责理解输入序列，Decoder 根据 Encoder 的输出生成目标序列。

原论文中，Encoder 和 Decoder 各自堆叠了 6 层。这是原论文的具体配置，并不是 Transformer 必须使用的固定层数。

![](../images/Trans架构.png)

### 2.2 Encoder 的内部结构

Encoder Layer 主要由两个核心子层组成：

1. Multi-Head Self-Attention
    
2. Feed Forward Network（FFN）
    
每个子层都包含残差连接和 LayerNorm。**Encoder 的 Self-Attention 是双向的：每个 Token 可以关注序列中其他位置的 Token，包括前面和后面的 Token。**

### 2.3 Decoder 的内部结构

原始 Transformer Decoder 包含三个核心子层：

1. Masked Multi-Head Self-Attention
    
2. Encoder-Decoder Attention（Cross-Attention）
    
3. Feed Forward Network
    

### 2.4 三种 Attention 的区别

这是理解 Transformer 架构最重要的知识点之一。

|Attention 类型|Q 来源|K 来源|V 来源|主要特点|
|---|---|---|---|---|
|Encoder Self-Attention|Encoder|Encoder|Encoder|双向关注上下文|
|Decoder Masked Self-Attention|Decoder|Decoder|Decoder|不能看到未来 Token|
|Cross-Attention|Decoder|Encoder 输出|Encoder 输出|Decoder 从输入表示中提取信息|

**Self-Attention：** Q、K、V 都来自同一个序列的表示。
![](../images/self-attention.png)

**Masked Self-Attention：** 在 Self-Attention 基础上增加因果掩码，限制当前位置只能关注自己及之前的 Token。
![](../images/causalmask-attention.png)

**Cross-Attention：** Q 来自 Decoder，K 和 V 来自 Encoder。Decoder 通过这种方式读取输入序列的信息。
![](../images/crossattention.png)

---

## 三、Transformer 核心算法：Attention

### 3.1 Q、K、V 分别是什么？

Attention 是 Transformer 的核心机制。通过 Query、Key、Value 三个向量完成信息匹配和聚合。可以从信息检索的角度理解：

|组件|含义|直观理解|
|---|---|---|
|Query（Q）|查询向量|当前 Token 想获取什么信息|
|Key（K）|键向量|每个 Token 提供什么匹配特征|
|Value（V）|值向量|每个 Token 实际提供什么内容|

需要注意：Q、K、V 是模型通过可训练的权重矩阵，从输入向量中变换得到的。
### 3.2 Scaled Dot-Product Attention 的计算过程

Attention 的计算可以拆成四个步骤。

**计算 Q 和 K 的相似度** ：通过点积计算 Query 与各个 Key 的匹配程度。匹配分数越高，代表当前 Query 越倾向于关注对应的 Key。

**缩放（Scaling）**：将分数除以 Key 向量维度的平方根。目的是避免点积数值过大，导致 Softmax 进入过度饱和区域，影响梯度传播。

**Softmax**：将匹配分数转换为概率权重。同一行的注意力权重之和为 1。

**加权求和**：注意力权重与 Value 相乘，得到当前 Token 聚合后的信息。可以将整个过程理解为：**先计算应该关注谁，再决定从被关注的 Token 中提取多少信息。**

![](../images/attention计算.png)

### 3.3 Multi-Head Attention（多头注意力）

单个 Attention Head 只能通过一组投影表示学习一种信息交互模式。

Multi-Head Attention 则使用多组不同的 Q、K、V 投影，让多个 Head 并行学习不同的信息关系。

例如：

```
输入 X
  │
  ├── Head 1：学习一种信息关系
  ├── Head 2：学习另一种信息关系
  ├── Head 3：学习其他信息关系
  └── Head 8：学习其他信息关系
          │
       拼接结果
          │
       线性投影
          │
       最终输出
```

假设模型隐藏维度为 512，使用 8 个 Head，那么每个 Head 通常使用 64 维的表示。

需要注意：Multi-Head Attention 不是简单把输入向量切成 8 份，而是通过不同的可学习投影矩阵形成不同的表示子空间。

### 3.4 Mask：为什么 Attention 需要掩码？

Mask 用于限制 Attention 可以访问的位置。主要有两种：

**Padding Mask** ：用于忽略批次数据中为了对齐长度而添加的 PAD Token。

**Causal Mask** ：用于限制模型不能看到未来 Token。

例如：

|当前位置|可以关注的位置|
|---|---|
|今天|今天|
|天气|今天、天气|
|很|今天、天气、很|
|好|今天、天气、很、好|

Causal Mask 是 GPT 自回归生成的关键机制。

### 3.5 Attention 的计算复杂度

标准 Self-Attention 需要计算序列位置之间的两两关联。当序列长度为 n 时，注意力矩阵的大小与 n² 成正比。因此，序列越长，Attention 的计算量和中间数据存储需求通常越大。这也是长上下文大模型需要大量工程优化的重要原因。

---

## 四、Transformer 核心组件设计

### 4.1 Token Embedding

大模型无法直接处理人类语言，需要先将文本转换成 Token ID。Embedding 本质是一个随机初始化的可训练的参数矩阵。模型训练过程中，会不断调整其中的向量表示。注意：Token 不一定等于一个完整的词，也可能是一个字、子词或其他文本片段。

需要注意：**Embedding 不只是简单地给每个词分配一个固定数字，而是给每个 Token 学习一个高维、可训练的向量表示。**
![](../images/embedding.png)


### 4.2 Positional Encoding

Attention 本身不天然具备序列顺序概念。因此，Transformer 需要通过位置编码向模型提供位置信息。主要经历了以下演进：

|位置编码方式|主要特点|典型模型或应用|
|---|---|---|
|Sinusoidal PE|使用正弦、余弦函数表示位置|原始 Transformer|
|Learned PE|将位置表示作为可训练参数|GPT-2 等早期 GPT|
|Relative Position Bias|建模相对位置关系|T5|
|RoPE|对 Q、K 进行位置相关的旋转变换|LLaMA 等|

**RoPE 是现代 Decoder-only 模型中非常重要的位置编码方式。**

它不是简单地将位置向量加到 Embedding 上，而是通过位置相关的旋转变换作用于 Query 和 Key，使 Attention 的点积能够包含位置信息。RoPE 有助于建模相对位置关系，但并不意味着模型可以无限制地外推到任意长上下文。

### 4.3 Feed Forward Network（FFN）

Attention 负责 Token 之间的信息交互。FFN 则负责对每个 Token 的表示通过升维和降维进行特征变换。原始 Transformer 中，FFN 由两个线性层和一个 ReLU 激活函数组成。
![](../images/FFN.png)


FFN 通常对每个 Token 独立进行计算，但所有位置共享同一套 FFN 参数。
与Attention的区别：attention会计算不同token之间的交互，FFN会独立处理每个token向量而不直接进行token之间的信息交换。
现代模型常用 SwiGLU 等门控结构替代传统 ReLU FFN。

### 4.4 Residual Connection（残差连接）

残差连接的基本思想是：让子层输出与原始输入相加。它能够为梯度提供更直接的传播路径，有助于深层 Transformer 的训练稳定性。

```
输入 X
  │
  ├──────────────┐
  ↓              │
子层计算 F(X)     │
  ↓              │
  └── 相加 ←─────┘
         ↓
       输出
```

### 4.5 LayerNorm 与 RMSNorm

归一化用于改善模型训练的稳定性。

**LayerNorm：** 在单个样本的特征维度上进行归一化，通常包含均值和方差的计算，并具有可学习的缩放与偏移参数。

**RMSNorm：** 使用均方根进行缩放，不进行均值中心化，计算相对简单。
### 4.6 Pre-LN 与 Post-LN

这是 Transformer 归一化位置的两种常见设计。

**Post-LN：** 先经过子层计算，再进行残差相加和 LayerNorm。原始 Transformer 采用这种结构。

**Pre-LN：** 先对输入进行归一化，再进入 Attention 或 FFN 子层，最后与原始输入做残差相加。现代深层 Transformer 常使用 Pre-LN 或相关变体，因为它通常更有利于深层训练的稳定性。

---

## 五、Transformer 的训练方式

### 5.1 Next Token Prediction

GPT 主要通过 Next Token Prediction（下一个 Token 预测）学习语言规律。模型需要根据当前上下文预测下一个 Token。
### 5.2 为什么训练时可以并行？

这是 Transformer 学习过程中非常重要的问题。GPT 是逐 Token 生成的，为什么训练时却可以一次性处理整段文本？

原因是：训练时，整段真实文本已经存在。模型可以一次性把所有 Token 输入 Transformer，通过 Causal Mask 限制信息流动，再一次性计算所有位置的预测结果。

例如：

- 位置 0 预测“天气”
    
- 位置 1 预测“很”
    
- 位置 2 预测“好”
    

这些预测在训练时可以并行计算，不需要等位置 0 预测完成后，再计算位置 1。
### 5.3 Teacher Forcing

Teacher Forcing 指训练时使用真实数据中的历史 Token 作为上下文，而不是依赖模型自己生成的前缀。

例如：预测“很”时，使用真实的上下文：

```
今天 天气
```

而不是先让模型生成“天气”，再把生成结果作为下一步输入。这样可以避免早期预测错误持续影响后续训练过程。

### 5.4 Cross Entropy Loss

模型输出 Logits，即词表中每个 Token 对应的未归一化分数。经过 Softmax 后得到概率分布。例如：

|候选 Token|预测概率|
|---|---|
|天气|70%|
|阳光|15%|
|下雨|10%|
|其他|5%|

如果正确答案是“天气”，那么模型给“天气”分配的概率越高，交叉熵损失通常越低。训练的目标就是不断降低模型的预测损失。

### 5.5 大语言模型的主要训练阶段

**第一阶段：Pretraining（预训练）**

使用大规模文本、代码等数据进行自监督学习。主要目标是 Next Token Prediction。模型在这一阶段学习语言规律、知识关联和一定的推理模式。

**第二阶段：SFT（监督微调）**

使用指令和高质量回答组成的数据集，让模型学会按照用户要求完成任务。

例如：

```
指令：解释什么是 Transformer。

回答：Transformer 是一种基于 Attention 的神经网络架构……
```

**第三阶段：偏好对齐与强化学习**

进一步优化模型的回答质量、行为偏好和任务表现。

常见方法：

|方法|核心思路|
|---|---|
|RLHF|利用人类偏好和奖励模型进行强化学习|
|DPO|直接使用偏好数据优化模型|
|RL|利用奖励信号优化策略|
|基于可验证奖励的 RL|利用可自动验证的任务结果提供奖励|

需要注意，DPO 并不要求显式训练一个独立的奖励模型；强化学习也不等同于 RLHF。

---

## 六、Transformer 的架构演进

### 6.1 三种主要架构

Transformer 后续发展出了三条主要架构路线：

1. Encoder-only
    
2. Decoder-only
    
3. Encoder-Decoder
    

它们使用相似的 Transformer 基础组件，但信息流动方式和训练目标不同。

### 6.2 Encoder-only：以 BERT 为代表

Encoder-only 主要用于理解任务。特点：

- 使用双向 Self-Attention。
    
- 每个 Token 可以利用左右两侧上下文。
    
- 适合文本分类、实体识别和语义表示等任务。
    

BERT 的经典训练目标包括： **Masked Language Modeling（MLM）**

随机遮盖一部分 Token，让模型根据左右文预测被遮盖的内容。

例如：

```
苹果 发布 了 一款 [MASK]
```

模型需要根据上下文预测被遮盖的 Token。原始 BERT 还使用 Next Sentence Prediction（NSP），判断两个句子是否具有连续关系。

### 6.3 Decoder-only：以 GPT 为代表

Decoder-only 主要用于生成任务。特点：

- 使用 Causal Self-Attention。
    
- 每个 Token 只能关注自己及之前的 Token。
    
- 使用 Next Token Prediction 进行自回归语言建模。
    
- 能够自然地进行连续文本生成。
    

GPT 的序列概率可以理解为：整个文本的概率由每个 Token 在之前上下文条件下的预测概率共同决定。

### 6.4 Encoder-Decoder：以 T5 为代表

Encoder-Decoder 适合输入到输出的转换任务。例如：

```
输入：I love artificial intelligence.

Encoder：理解完整英文句子。

Decoder：结合 Encoder 输出生成中文。

输出：我喜欢人工智能。
```

其中：
- Encoder 使用双向 Self-Attention。
    
- Decoder 使用 Causal Self-Attention。
    
- Decoder 通过 Cross-Attention 读取 Encoder 输出。
    

### 6.5 三种架构对比

|维度|Encoder-only|Decoder-only|Encoder-Decoder|
|---|---|---|---|
|代表模型|BERT|GPT、LLaMA|T5、原始 Transformer|
|Attention|双向|因果|双向、因果、Cross|
|主要任务|理解|生成|输入到输出转换|
|经典训练目标|MLM|Next Token|Seq2Seq|
|典型应用|分类、实体识别|对话、代码、推理|翻译、摘要|

### 6.6 为什么 Decoder-only 成为通用大模型主流？

主要有以下原因：

1. 训练目标统一：不同类型的数据都可以转换成 Token 序列进行 Next Token Prediction。
    
2. 生成能力天然契合：模型训练目标就是预测后续 Token。
    
3. 训练和应用接口相对统一：预训练、指令微调和推理都围绕自回归机制展开。
    
4. 规模化经验丰富：研究者在数据、模型规模、分布式训练和推理优化方面积累了大量经验。

但这不意味着 Decoder-only 在所有任务中都优于其他架构。架构选择仍然需要结合任务需求。

---

## 七、Transformer 工程优化与大模型推理

当模型规模扩大到几十亿、几百亿甚至更多参数时，工程优化变得非常重要。

主要瓶颈包括：

- 模型参数占用大量显存。
    
- Attention 计算和显存访问开销大。
    
- 长上下文需要大量 KV Cache。
    
- 多用户并发时显存管理复杂。
    
- 单张 GPU 无法容纳整个模型。
    

### 7.1 MHA、MQA、GQA

这三种结构主要用于优化 Attention 中 Key 和 Value 的头数量。

**Multi-Head Attention:** 每个 Query Head 都有对应的 Key Head 和 Value Head。
**Multi-Query Attention**: 多个 Query Head 共享一组 Key 和 Value。
**Grouped-Query Attention**: 多个 Query Head 分成若干组，每组共享一组 Key 和 Value。
![](../images/MHA-MQA-GQA.png)
在其他条件相同的情况下，KV Head 数量越少，KV Cache 存储量通常越低。GQA 是 MHA 与 MQA 之间的一种折中设计。

### 7.2 KV Cache

KV Cache 是大模型推理的重要优化机制。在自回归生成中，每一步都需要利用之前 Token 的 Key 和 Value。如果没有缓存，模型可能需要重复计算历史 Token 的 K、V。

KV Cache 将已经计算过的 K、V 保存起来，后续生成时直接复用。

```
flowchart TD
    A["输入历史 Token"] --> B["计算 K、V"]
    B --> C["保存到 KV Cache"]
    C --> D["生成新 Token"]
    D --> E["只计算新 Token 的 K、V"]
    E --> F["读取历史 Cache"]
    F --> G["继续 Attention 计算"]
    G --> D
```

注意：

KV Cache 缓存的是各层历史 Token 的 Key 和 Value，而不是 Attention Score 矩阵，也不是最终生成的文本。

KV Cache 可以减少重复计算，但仍然需要读取历史 K、V 来完成 Attention。

### 7.3 Prefill 与 Decode

大模型推理通常分成两个阶段。

**Prefill：提示词处理** 
模型一次性处理用户输入的 Token 序列，计算各层 K、V，并写入 KV Cache。
特点：

- 输入 Token 已经全部给定。
    
- 可以并行处理多个输入位置。
    
- 通常具有较高的计算密集度。
    

**Decode：逐 Token 解码**
模型根据已经处理的上下文，逐步生成新的 Token。
特点：

- 每一步通常生成一个 Token。
    
- 新 Token 依赖之前生成的结果。
    
- 读取历史 KV Cache。
    
- 通常比较容易受到显存带宽限制。
    

两个重要性能指标：

|指标|含义|
|---|---|
|TTFT|从提交请求到收到第一个输出 Token 的时间|
|TPOT|生成阶段平均每个输出 Token 所需时间|

TTFT 主要受到 Prefill 等环节影响，TPOT 反映持续生成速度。

### 7.4 FlashAttention

标准 Attention 在计算过程中可能会产生完整的注意力矩阵，并将大量中间数据写入 GPU 显存。FlashAttention 通过分块计算（Tiling）和在线 Softmax 等方法，减少显存访问和中间结果存储。

```
标准 Attention：

QKᵀ → 写入显存 → Softmax → 乘 V

FlashAttention：

Q、K、V 分块
      ↓
利用 GPU 片上高速存储
      ↓
分块计算 Attention
      ↓
在线合并输出
```

核心目标：

**不是改变 Attention 的数学含义，而是优化计算过程和内存访问方式。**

### 7.5 量化（Quantization）

量化通过低精度数据表示模型参数，减少显存占用。

以 70B 参数模型为例：

|精度|每个参数理论存储|权重容量估算|
|---|---|---|
|FP32|4 Byte|280 GB|
|FP16/BF16|2 Byte|140 GB|
|INT8|1 Byte|70 GB|
|INT4|0.5 Byte|35 GB|

以上只估算模型权重，不包含 KV Cache、激活值和其他运行时开销。

量化的主要代价是：精度降低可能影响模型效果，因此需要在显存占用、推理速度和模型质量之间取得平衡。

### 7.6 PagedAttention

PagedAttention 是 vLLM 推理系统中的关键技术之一。借鉴操作系统虚拟内存分页的思想，将 KV Cache 切分成固定大小的 Block，按需分配和管理。

传统连续分配方式可能产生：

- 显存碎片。
    
- 空间预留浪费。
    
- 请求长度变化导致的内存管理问题。
    

PagedAttention 通过 Block Table 管理逻辑顺序和物理存储位置，不要求每个请求的 KV Cache 在物理显存中连续。

主要作用：

- 提高显存利用率。
    
- 减少显存碎片。
    
- 支持动态增长的请求。
    
- 改善多用户并发推理能力。
    

注意：PagedAttention 并不是减少每个 Token 的 KV 数据量，而是优化 KV Cache 的存储管理方式。

### 7.7 分布式并行

当模型过大，无法放入单张 GPU 时，可以将模型或数据拆分到多张 GPU 上。

常见方式：

**Data Parallelism（数据并行）**

每张 GPU 保存完整模型，但处理不同的数据批次，再同步梯度。主要解决训练数据吞吐量问题。

**Tensor Parallelism（张量并行）**

将大矩阵运算拆分到多张 GPU 上协同完成。主要解决单层模型计算和参数存储压力。

**Pipeline Parallelism（流水线并行）**

将不同 Transformer 层分配到不同 GPU。

例如：

```
GPU 0：Transformer 第 1～10 层
GPU 1：Transformer 第 11～20 层
GPU 2：Transformer 第 21～30 层
```

实际大模型训练通常会组合多种并行方式。

---

## 常见问题解析

### Q1：Transformer 和 GPT 是什么关系？

Transformer 是一种神经网络架构。GPT 是基于 Transformer Decoder-only 架构构建的大语言模型系列。因此，Transformer 不等于 GPT，GPT 只是 Transformer 的一种重要应用路线。

### Q2：GPT 训练时可以并行，为什么推理时还要逐 Token 生成？

训练时，完整的真实文本已经存在，模型可以并行计算多个位置的预测结果。推理时，后续 Token 依赖前面已经生成的 Token，因此常规自回归解码需要逐步生成。

### Q3：Causal Mask 和 Padding Mask 有什么区别？

Causal Mask 用于防止模型看到未来 Token。Padding Mask 用于忽略补齐序列长度时添加的 PAD Token。两者的目的不同。

### Q4：Attention 和 FFN 分别做什么？

Attention 负责不同 Token 之间的信息交互。FFN 负责对每个 Token 的表示进行特征变换。可以理解为：

- Attention：Token 与 Token 之间交流。
    
- FFN：每个 Token 对接收到的信息进行进一步处理。
    

### Q5：RoPE 与传统位置编码有什么区别？

传统 Sinusoidal PE 通常将位置向量加到 Token Embedding 上。RoPE 则对 Query 和 Key 进行位置相关的旋转变换，使 Attention 的点积包含位置信息。

### Q6：Pretraining、SFT、RLHF 是什么关系？

Pretraining 主要让模型学习语言规律和知识。SFT 让模型学习遵循指令。RLHF 等偏好对齐方法进一步优化模型的回答行为和偏好。它们解决的是不同阶段的问题。

### Q7：GQA 和 FlashAttention 是不是同一种优化？

不是。GQA 改变 Attention 中 Query Head 与 KV Head 的组织方式，主要减少 KV Cache 开销。FlashAttention 优化 Attention 的计算实现和显存访问方式。它们处于不同技术层次，可以同时使用。

### Q8：KV Cache 和 PagedAttention 有什么区别？

KV Cache 是缓存历史 Key 和 Value 的机制。PagedAttention 是管理 KV Cache 存储空间的一种方式。前者解决重复计算问题，后者解决显存分配和管理效率问题。

### Q9：量化之后模型效果一定会下降吗？

不一定。量化会降低数值表示精度，但实际效果取决于量化方法、模型结构、校准数据、量化位宽和任务类型。需要通过实际评测判断质量损失是否可接受。

### Q10：FlashAttention 能解决所有大模型显存问题吗？

不能。它主要优化 Attention 计算过程中的中间结果存储和显存访问。它不能直接消除模型权重和 KV Cache 的全部存储开销。

---



