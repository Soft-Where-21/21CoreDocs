# 第8讲-Transformer-Bert-笔记

> 讲师：张晶 | 2026年春季
> 
> 
> **参考资料**：
> - 吴飞，《人工智能导论：模型与算法》，高等教育出版社
> - 在线课程：[https://www.icourse163.org/course/ZJU-1003377027](https://www.icourse163.org/course/ZJU-1003377027)
> - 本部分参考：李宏毅，《机器学习》课程，台湾大学
> 

---

## 提纲

一、线性回归与梯度下降
二、前馈神经网络
三、卷积神经网络
四、序列数据模型
五、**大模型与智能体**（本讲重点）

---

## 一、大模型与智能体：概览

本讲聚焦于序列建模的四大核心概念：

| 概念 | 核心架构 | 核心任务/能力 | 主要特点 |
| --- | --- | --- | --- |
| **Transformer** | Encoder-Decoder | 序列建模 | 并行计算、全局依赖 |
| **BERT** | Encoder-only | 语言理解（MLM, NSP） | 双向上下文、理解能力强 |
| **GPT** | Decoder-only | 文本生成（自回归） | 单向生成、创作能力强 |
| **Agent** | LLM + 工具 + 规划 | 自主任务执行 | 闭环行动、工具调用 |

### 应用演进路线

```
Self-Attention → Transformer → BERT → GPT
     ↓             ↓            ↓       ↓
  全局依赖建模   序列架构    语言理解  文本生成
```

- **Transformer** 论文：[https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762)
- **BERT** 论文：[https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805)
- **GPT/ChatGPT**：[https://openai.com/blog/chatgpt](https://openai.com/blog/chatgpt)

> Widely used in Natural Language Processing (NLP)!
> 

---

## 二、Transformer — 序列建模的革命性架构

> Transformer 是序列建模的革命性架构，奠定了现代大模型的基础。
> 

### 2.1 Transformer 整体流程

输入一段自然语言，经过 Transformer Block 处理后得到输出：

```
输入语言 → 1.Tokenization → 2.Input Embedding → 3.Attention Layer → 4.Feed Forward Layer → 5.Output
           (文字转Token)  (理解Token语义)  (理解上下文)    (整合、思考)      (得到输出)
                          ↑_________________________________________↓
                        Transformer Block × N（反复思考）
```

### 2.2 第一步：Tokenization（把文字变成 Token）

语言模型是以 **Token** 作为单位来对文字进行处理。

```
大量文字 ───Tokenization───→ Token list
                                ↓
                     Tokens:    "introduction of artificial intelligence"
                                ↓
                     Token IDs: [491, 25726, 328, 27034, 22990]
```

- 常用分词算法：**Byte Pair Encoding (BPE)**
- 参考工具：
    - [https://huggingface.co/learn/nlp-course/chapter6/5](https://huggingface.co/learn/nlp-course/chapter6/5)
    - [https://platform.openai.com/tokenizer](https://platform.openai.com/tokenizer)
- **注意**：这一步没有需要训练的参数。

### 2.3 第二步：理解每个 Token 的语义与位置

#### 2.3.1 Token Embedding（语义嵌入）

原本每一个 Token 都是独立的符号，需要转换为向量表示：

```
Token (符号)  →  Embedding (向量)
──────────────────────────────────
apple          →  [1.2, -3.5, ..., 7.2]ᵀ
cat            →  [-1.9, ...]
...            →  ...
```

- Embedding 是通过查表（Lookup Table）得到的
- 查表中的参数是在训练时得到的
- 关键特性：意思相近的 Token 会有接近的 Embedding
- **局限**：Token Embedding **没有考虑上下文**
    
    > 例：“bank” 在 “河岸” 和 “银行” 两种含义，但静态 Embedding 无法区分
    > 

#### 2.3.2 Positional Embedding（位置嵌入）

Transformer 本身没有递归结构，无法感知顺序，需要显式注入位置信息：

```
位置1    位置2    位置3    位置4    位置5
  +        +        +        +        +
Token Embedding
```

- 每一个位置有一个独特的向量
- Positional Embedding 同样通过查表获得，参数在训练时得到
- 将 Token Embedding 与 Positional Embedding **逐元素相加**，作为后续层的输入

### 2.4 第三步：Attention 考虑上下文

Self-Attention 机制让每个位置的表示融合序列中所有其他位置的信息。

#### 输入输出结构：

```
输入：a₁, a₂, a₃, a₄   （输入特征或隐层特征）
        ↓ Self-Attention
输出：b₁, b₂, b₃, b₄
```

#### 核心思想：在序列中找到与当前 token 相关的向量：

```
        b₁ = Σ α₁,ⱼ · vⱼ
         (相关度加权求和)

a₁ ──→ relevant? ──→ α₁,₂ (与a₂的相关度)
                    α₁,₃ (与a₃的相关度)
                    α₁,₄ (与a₄的相关度)
```

> 示例：“苹 果 电 脑 来 吃 苹 果” 中，两个”苹”字会分别注意到不同的上下文词。
> 

---

### 2.5 Encoder 结构

#### 2.5.1 Encoder 整体输入输出：

```
输入序列：x¹, x², x³, x⁴
        ↓
     Encoder
        ↓
输出序列：h¹, h², h³, h⁴
```

> You can use RNN or CNN. （但 Transformer 使用 Self-Attention）
> 

#### 2.5.2 Encoder Block 内部结构：

每个 Encoder Block 包含两个核心子层：

```
x ──→ Self-Attention ──→ [+残差连接──→ Layer Norm ──→ FC (前馈网络) ──→ [+残差连接──→ Layer Norm ──→ h
         ↑                    ↑                                    ↑                    ↑
         └────── 残差连接 ──────┘                                    └────── 残差连接 ──────┘
```

即：
1. **Self-Attention 层**：建模全局依赖
2. **残差连接 (Residual Connection)**：$a + b$
3. **Layer Normalization**：归一化
4. **Feed Forward (FC) 层**：逐位置非线性变换
5. 再次残差连接 + Layer Norm

#### 2.5.3 Layer Norm 详解

Layer Norm 对每个样本的特征维度做归一化：

$$
\hat{x}_i = \frac{x_i - \mu}{\sigma}
$$

其中：
- $\mu$：当前样本特征的均值（mean）
- $\sigma$：当前样本特征的标准差（standard deviation）

> 论文参考：[https://arxiv.org/abs/1607.06450](https://arxiv.org/abs/1607.06450)
> 

> BERT 与 Transformer Encoder 使用相同的网络架构：
**Residue + Layer norm** 结构
> 

**延伸阅读**：
- On Layer Normalization in the Transformer Architecture：[https://arxiv.org/abs/2002.04745](https://arxiv.org/abs/2002.04745)
- PowerNorm: Rethinking Batch Normalization in Transformers：[https://arxiv.org/abs/2003.07845](https://arxiv.org/abs/2003.07845)

---

### 2.6 Decoder 结构

#### 2.6.1 Encoder-Decoder 整体架构

```
输入序列 → Encoder → 编码表示
                         ↓ Cross-Attention
输出序列 ← Decoder ← (结合编码表示)
```

#### 2.6.2 自回归解码器 (Autoregressive Decoder, AT)

**工作方式**：逐个生成 token，每次生成的结果作为下一步的输入。

以语音识别（Speech Recognition）为例：

```
第1步：输入 START
          ↓
      Decoder → softmax → 分布：人(0.8)、工(0.0)、智(0.1)、能(0.0)、...
          ↓ max
        输出 "人"

第2步：输入 START 人
          ↓
      Decoder → softmax → ...
          ↓ max
        输出 "工"

... 依次类推 ...

最终输出：START → 人 → 工 → 智 → 能
```

> **思考题（主观题 10分）**：请思考，自回归解码器能否直接通过自注意力机制建模输入token之间的关系？为什么？
> 

#### 2.6.3 Masked Self-Attention（掩码自注意力）

Decoder 中的自注意力与 Encoder 不同，它使用 **Masked Self-Attention**：

```
Self-Attention（Encoder用）：
  b² 可以关注 a₁, a₂, a₃, a₄ 全部位置

Masked Self-Attention（Decoder用）：
  b² 只能关注 a₁, a₂ （当前位置及之前的位置，不能看未来）
```

$$
\underbrace{q_1, k_1, v_1, \quad q_2, k_2, v_2, \quad q_3, k_3, v_3, \quad q_4, k_4, v_4}_{a_1 \quad a_2 \quad a_3 \quad a_4}
$$

> Why masked? Consider how does decoder work.
因为解码是按顺序生成的，生成第 i 个 token 时，第 i+1 及之后的 token 还不存在，所以不能”偷窥”。
> 

#### 2.6.4 Stop Token（停止标记）

自回归模型有一个问题：**输出长度未知，可能永不停止**。

解决方案：在字表中增加一个特殊的 **END token**。

```
字表大小 Size V：
    ...
    智: 0.0
    人: 0.8
    工: 0.0
    能: 0.1
  END: 0.0   ← 特殊停止标记
    ...
```

当模型预测出 END token 时，生成停止：

```
人 → 工 → 智 → 能 → END
                 ↑
            Stop at here!
```

#### 2.6.5 非自回归解码器 (Non-autoregressive Decoder, NAT)

**AT vs NAT**：

```
AT Decoder（自回归）：
  START → w₁ → w₂ → w₃ → END
  （串行，一个接一个生成）

NAT Decoder（非自回归）：
  START START START START
    ↓      ↓      ↓      ↓
   w₁     w₂     w₃    END
  （并行，一次性全部生成）
```

**NAT 如何确定输出长度？**
- 方案1：额外的预测器来预测输出长度
- 方案2：输出一个足够长的序列，取 END token 前的部分

**NAT 优劣对比**：

| 优势 | 劣势 |
| --- | --- |
| 并行计算，速度快 | 通常效果比 AT 差 |
| 可控生成长度 |  |
| 生成稳定（如 TTS 语音合成） |  |

---

### 2.7 Cross-Attention（交叉注意力）

Encoder 和 Decoder 之间通过 **Cross-Attention** 连接：

```
Encoder 输出：a¹, a², a³  → 提供 k, v（键、值）

Decoder 自注意力输出：q（查询）
        ↓
Cross Attention：用 Decoder 的 q 去"查询" Encoder 的 k,v
        ↓
输出 v'（加权后的上下文向量）
```

详细流程：

1. **第1步**（生成第一个token）：
    
    ```
    Encoder: a¹ a² a³ → k₁v₁ k₂v₂ k₃v₃
             ↓
    Decoder输入: START → q → Cross Attention → v' = α₁v₁+α₂v₂+α₃v₃ → FC
    ```
    
2. **第2步**（生成第二个token）：
    
    ```
    Encoder: a¹ a² a³ → k₁v₁ k₂v₂ k₃v₃
                            ↓
    Decoder输入: START 人 → q' → Cross Attention → v'' → FC → 输出下一个词
    ```
    

> 图片来源参考：[https://arxiv.org/abs/2005.08081](https://arxiv.org/abs/2005.08081)
> 

---

### 2.8 Transformer 的训练

#### 2.8.1 训练目标：最小化交叉熵

```
输入：( 人 工 智 能 )  → Encoder
                        ↓
解码器输入：<BOS>（Begin of Sentence）
                        ↓
Decoder → softmax → 概率分布
         人: 0.7
         工: 0.1
         智: 0.1
         能: 0.1
         ...
         ↓ minimize cross entropy（与 Ground Truth 比较）
Label: 人 工 智 能
```

#### 2.8.2 Teacher Forcing（教师强迫）

**训练策略**：使用真实标注（Ground Truth）作为 Decoder 的输入，而不是使用上一步的预测输出。

```
Ground Truth：人 工 智 能 <EOS>

训练时：
  Encoder 输入：( 人 工 智 能 )
  Decoder 输入：<BOS> 人 工 智 能   ← 直接用 Ground Truth，不是模型预测的！
  Label：        人 工 智 能 <EOS>
        ↓ minimize cross entropy
```

**Teacher Forcing 存在的问题**：
1. **Error Propagation（误差传播）**：推理时如果前面的输入错了，后面会越来越错（Exposure Bias）
2. **Distribution as input?**：训练时输入的是 one-hot 分布，但推理时是采样/贪心选择，存在分布不匹配问题

> 典型场景：chatbot、TTS（语音合成）等生成任务
> 

**延伸阅读（高效 Transformer）**：
- Long Range Arena: A Benchmark for Efficient Transformers：[https://arxiv.org/abs/2011.04006](https://arxiv.org/abs/2011.04006)
- Efficient Transformers: A Survey：[https://arxiv.org/abs/2009.06732](https://arxiv.org/abs/2009.06732)

---

## 三、BERT — 双向理解的自监督学习模型

> **BERT** = **B**idirectional **E**ncoder **R**epresentations from **T**ransformers
> 
> 
> 双向理解的自监督学习模型，突破语言理解瓶颈。
> 

---

### 3.1 自监督学习 (Self-Supervised Learning)

#### 3.1.1 三种主要的学习范式对比

| 学习范式 | 反馈强度 | 描述 |
| --- | --- | --- |
| **强化学习 (RL)** | 弱反馈 (weak) | 机器偶尔预测一个标量奖励 |
| **有监督学习 (SL)** | 中等反馈 (medium) | 每个输入预测一个类别或几个数字 |
| **无（自）监督学习 (USL)** | 强反馈 (a lot) | 机器从输入的任意观测部分预测其他任意部分 |

> 类比（Yann LeCun）：
- **强化学习** = Cherry（樱桃，少量）
- 每个样本只有几个比特的反馈
- **有监督学习** = Icing（糖霜，中等）
- 每个样本 10 — 10000 bits，预测人类标注的数据
- **自监督学习** = Cake（蛋糕主体，海量）
- 每个样本数百万比特的反馈
- 例：预测视频的未来帧
> 

**自监督学习 = Filling the Blanks（填空）**

---

### 3.2 自监督学习框架

两阶段范式：

```
┌─────────────────────────────────────────────────────────────┐
│ 阶段 1：预训练 (Pre-training)                                │
│   根据无需标注的 Pretext Task（前置任务）预训练网络            │
│   （使用海量无标注数据）                                      │
└──────────────────────────┬──────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│ 阶段 2：微调 (Fine-tuning)                                   │
│   基于预训练的特征，根据少量下游数据微调网络                    │
│   （使用少量标注数据）                                        │
└─────────────────────────────────────────────────────────────┘
```

#### 类比：《龙威小子》(The Karate Kid, 1984)

- **Mr. Miyagi** = Deep Learning Practitioner（深度学习实践者）
- **Daniel LaRusso** = ConvNet/Transformer（模型）
- **阶段1（练肌肉记忆）**：
    - Daily Chores（日常杂活：擦车、涂篱笆…） = Pretext Tasks（前置任务）
- **阶段2（快速学空手道）**：
    - Learning Karate = Downstream Task（下游任务）

---

### 3.3 BERT 的预训练任务

#### 3.3.1 任务一：掩码语言模型 (Masked Language Model, MLM)

随机掩盖一些 tokens，让模型预测被掩盖的词：

```
原始输入：人 工 智 能
              ↓
     随机掩盖一些 tokens
              ↓
掩码输入：人 [MASK] 智 能
              ↓
        BERT Encoder (Transformer Encoder)
              ↓
        Linear + softmax → 预测被 MASK 的位置
              ↓
概率分布：
  工: 0.7  ← 预测正确
  人: 0.1
  智: 0.1
  能: 0.1
  ...
              ↓
     minimize cross entropy（与 Ground Truth "工" 比较）
```

**掩码策略**（15% 的 tokens 被选中做预测）：
- **80%** 的概率替换为 `[MASK]`（特殊 token）
- **10%** 的概率替换为随机词（如”一、天、大、小…“）
- **10%** 的概率保持原词不变

> 论文参考：[https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805)
> 

#### 3.3.2 任务二：下一句预测 (Next Sentence Prediction, NSP)

判断两个句子是否是连续的：

```
输入格式：<[BOS_never_used_51bce0c785ca2f68081bfa7d91973934]> w₁ w₂ [SEP] w₃ w₄ w₅
         ↑                ↑
     Sentence 1       Sentence 2

<[BOS_never_used_51bce0c785ca2f68081bfa7d91973934]> token 的输出 → Linear → Yes/No（二分类）
```

**NSP 的后续改进**：
- **RoBERTa**（Robustly optimized BERT approach）指出：NSP 实际上帮助不大
- 论文：[https://arxiv.org/abs/1907.11692](https://arxiv.org/abs/1907.11692)
- **ALBERT** 使用 **SOP** (Sentence Order Prediction)：预测句子顺序
- 论文：[https://arxiv.org/abs/1909.11942](https://arxiv.org/abs/1909.11942)

---

### 3.4 BERT 整体流程：预训练 → 微调

```
┌──────────────────────────────────────────────────────────┐
│           预训练 (Pre-train)                              │
│                                                          │
│  自监督学习 (Self-supervised Learning)                    │
│    • Masked token prediction (掩码预测)                   │
│    • Next sentence prediction (下一句预测)                │
│                                                          │
│                 BERT 模型                                │
└──────────────────────────┬───────────────────────────────┘
                           ↓
┌──────────────────────────┴───────────────────────────────┐
│           微调 (Fine-tune)                               │
│                                                          │
│  下游任务 (Downstream Tasks)                              │
│    • The tasks we care（我们真正关心的任务）               │
│    • We have a little bit labeled data（少量标注数据）    │
│                                                          │
│  Model for Task 1    Model for Task 2   Model for Task 3 │
└──────────────────────────────────────────────────────────┘
```

---

### 3.5 语言理解评测基准：GLUE

- *GLUE = General Language Understanding Evaluation

[https://gluebenchmark.com](https://gluebenchmark.com/)

GLUE 包含以下9个子任务：

| 任务缩写 | 全称 | 任务类型 |
| --- | --- | --- |
| CoLA | Corpus of Linguistic Acceptability | 语言可接受性判断 |
| SST-2 | Stanford Sentiment Treebank | 情感分析 |
| MRPC | Microsoft Research Paraphrase Corpus | 释义检测 |
| QQP | Quora Question Pairs | 问题对匹配 |
| STS-B | Semantic Textual Similarity Benchmark | 语义相似度 |
| MNLI | Multi-Genre Natural Language Inference | 自然语言推理 |
| QNLI | Question-answering NLI | 问答式推理 |
| RTE | Recognizing Textual Entailment | 文本蕴含识别 |
| WNLI | Winograd NLI | Winograd 模式推理 |

> 中文版 GLUE：CLUE Benchmark — [https://www.cluebenchmarks.com/](https://www.cluebenchmarks.com/)
> 

---

### 3.6 BERT 家族与性能

BERT 及其衍生模型在 GLUE 上的性能持续提升：

- **BERT-base** vs **ALBERT-base** 等
- 图片来源参考：[https://arxiv.org/abs/1905.00537](https://arxiv.org/abs/1905.00537)

---

### 3.7 如何使用 BERT：四种典型下游任务

#### Case 1：单句分类 (Single Sentence Classification)

**输入**：一个序列（句子）
**输出**：一个类别

示例：**情感分析 (Sentiment Analysis)**

```
输入句子：this is good
           ↓
     <[BOS_never_used_51bce0c785ca2f68081bfa7d91973934]> w₁ w₂ w₃
           ↓
         BERT
           ↓
      <[BOS_never_used_51bce0c785ca2f68081bfa7d91973934]> 输出 → Linear（随机初始化）
           ↓
       分类结果：positive
```

- BERT 部分由预训练参数初始化（比随机初始化好得多）
- 最后的 Linear 分类层随机初始化，和 BERT 一起微调
- 这就是要学习的模型。

> 预训练初始化 vs 随机初始化（从头训练）的效果对比，参考：[https://arxiv.org/abs/1908.05620](https://arxiv.org/abs/1908.05620)
> 

#### Case 2：序列标注 (Token 级分类)

**输入**：一个序列
**输出**：和输入等长的标签序列（每个token一个标签）

示例：**词性标注 (POS Tagging)**

```
输入句子：I  saw  a  saw
           ↓
     <[BOS_never_used_51bce0c785ca2f68081bfa7d91973934]> w₁  w₂  w₃  w₄
           ↓
         BERT
           ↓
 每个位置的输出 → Linear Linear Linear Linear
           ↓
 标注结果：  N   V  DET   N
 (名词 动词 冠词 名词)
```

#### Case 3：句子对分类 (Sentence Pair Classification)

**输入**：两个序列（句子对）
**输出**：一个类别

示例：**自然语言推理 (Natural Language Inference, NLI)**

```
前提 (Premise):
  A person on a horse jumps over a broken down airplane.

假设 (Hypothesis):
  A person is at a diner.

推理关系：Contradiction（矛盾）
```

其他标签：
- **Entailment**（蕴含）：前提为真则假设必为真
- **Neutral**（中立）：前提和假设无关
- **Contradiction**（矛盾）：前提和假设矛盾

模型结构：

```
Sentence 1: w₁ w₂    Sentence 2: w₃ w₄ w₅
               ↓                    ↓
        <[BOS_never_used_51bce0c785ca2f68081bfa7d91973934]> w₁ w₂ [SEP] w₃ w₄ w₅
                        ↓
                      BERT
                        ↓
        <[BOS_never_used_51bce0c785ca2f68081bfa7d91973934]> 输出 → Linear → Class
```

---

### 3.8 训练 BERT 的挑战

训练 BERT 非常具有挑战性！

- **训练数据**：超过 **30亿词**，相当于《哈利波特》系列的 **3000倍**
- **计算资源**：
    - Google’s BERT-base：需要大量算力
    - Google’s ALBERT-base：使用 TPU v3 需要 **8天**
    - 参考：[https://arxiv.org/abs/2010.02480](https://arxiv.org/abs/2010.02480)

> **思考题（主观题 10分）**：请思考，通过掩码输入预测的方式训练的模型，直觉上为什么能够学到有意义的信息？
> 

---

### 3.9 为什么 BERT 有效？

#### 3.9.1 上下文相关的词表示 (Contextualized Word Embedding)

传统的静态 Embedding：同一个词不管上下文如何，表示都是相同的。

**BERT 的 Embedding**：考虑上下文，同一个词在不同上下文中有不同的表示。

示例：“果” 字

```
吃苹果 → "果" 的 Embedding（和水果相关）

苹果手机 → "果" 的 Embedding（和电子产品相关）
```

含义相近的 token 会有相似的 Embedding：

```
草
鸟
鱼  ← 这些词（生物/食物类）在 "吃苹果" 上下文中的 "果" 附近
电  ← 这个词（电子类）在 "苹果手机" 上下文中的 "果" 附近
```

#### 3.9.2 余弦相似度验证

计算 BERT 输出的 Embedding 之间的余弦相似度（cosine similarity）：

```
喝 苹 果 汁          苹 果 电 脑
    ↓                    ↓
  BERT                 BERT
    ↓                    ↓
  Embedding₁          Embedding₂
    ↓                    ↓
    └────── 计算 cosine similarity ──────┘
```

同一个词 “苹果” 在不同上下文中的 Embedding 相似度会反映上下文的语义关联。

#### 3.9.3 分布式假说

> **You shall know a word by the company it keeps.**
> 
> 
> — John Rupert Firth
> 

BERT 通过掩码预测任务，天然地学习到了 **Contextualized word embedding**（上下文化的词向量）：

```
传统 word embedding：
  w₂（静态，不随上下文变化）

BERT contextualized embedding：
  w₁ w₂ w₃ w₄ → BERT → w₂ 的表示取决于 w₁,w₃,w₄（融合了周围词的信息）
```

---

## 总结

本讲从 Transformer 和 BERT 的核心要点：

1. **Self-Attention**：让每个位置关注序列中所有位置的信息，解决长距离依赖问题
2. **Transformer Encoder**：Self-Attention + FFN + 残差 + Layer Norm，可堆叠多层
3. **Transformer Decoder**：Masked Self-Attention + Cross-Attention + FFN，自回归生成
4. **BERT**：Encoder-only 架构，通过 MLM + NSP 两个自监督任务做预训练
5. **Fine-tuning**：在预训练好的 BERT 上接不同的下游任务头，用少量标注微调
6. **Contextualized Embedding**：BERT 的核心优势，词表示随上下文动态变化

---

## 延伸阅读与论文索引

| 主题 | 论文 | 链接 |
| --- | --- | --- |
| Transformer 原文 | Attention Is All You Need | [https://arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762) |
| BERT 原文 | BERT: Pre-training of Deep Bidirectional Transformers | [https://arxiv.org/abs/1810.04805](https://arxiv.org/abs/1810.04805) |
| Layer Norm | Layer Normalization | [https://arxiv.org/abs/1607.06450](https://arxiv.org/abs/1607.06450) |
| RoBERTa | A Robustly Optimized BERT Pretraining Approach | [https://arxiv.org/abs/1907.11692](https://arxiv.org/abs/1907.11692) |
| ALBERT | A Lite BERT for Self-supervised Learning | [https://arxiv.org/abs/1909.11942](https://arxiv.org/abs/1909.11942) |
| 高效 Transformer 综述 | Efficient Transformers: A Survey | [https://arxiv.org/abs/2009.06732](https://arxiv.org/abs/2009.06732) |
| Long Range Arena | A Benchmark for Efficient Transformers | [https://arxiv.org/abs/2011.04006](https://arxiv.org/abs/2011.04006) |
| Layer Norm in Transformer | On Layer Normalization in the Transformer | [https://arxiv.org/abs/2002.04745](https://arxiv.org/abs/2002.04745) |
| PowerNorm | PowerNorm: Rethinking Batch Norm in Transformers | [https://arxiv.org/abs/2003.07845](https://arxiv.org/abs/2003.07845) |
| 预训练 vs 从头训练 | 对比研究 | [https://arxiv.org/abs/1908.05620](https://arxiv.org/abs/1908.05620) |
| BERT 家族综述 | BERT and Its Family | [https://arxiv.org/abs/1905.00537](https://arxiv.org/abs/1905.00537) |
| Cross-Attention 图示 | 相关引用来源 | [https://arxiv.org/abs/2005.08081](https://arxiv.org/abs/2005.08081) |
| ALBERT 训练 | ALBERT 训练细节 | [https://arxiv.org/abs/2010.02480](https://arxiv.org/abs/2010.02480) |