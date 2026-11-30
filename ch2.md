# 第2章 偏好数据与 Bradley-Terry

**一句话**：`Bradley-Terry` 把 `preference pair` 里「谁更好」的相对判断，变成两个 `scalar reward` 之差经 `sigmoid` 的概率，这是整条奖励链路的数学起点。

**为什么需要它**：你手里有一批 `preference data`，每条是同一 `prompt` 下的 `chosen response` 与 `rejected response`。问题来了：标注者只给了「A 比 B 好」这一个比特，怎么把它变成能反向传播的梯度？直接给 A 打 1、给 B 打 0 会把「相对偏好」误读成「绝对正确」，而两段答案可能都合格。你需要一个模型，先给每个回答一个标量分数，再让「A 的分数高于 B」这件事的概率尽可能大。`Bradley-Terry` 正是完成这一步的经典工具，它让「相对比较」第一次有了可优化的数学形式。

**核心结构**：给定提示与回答，奖励模型输出一个 `scalar reward`。两个回答的偏好概率由奖励差经 `sigmoid` 得到：分差越大，被偏好的概率越接近 1。训练目标是最大化被选中回答的对数似然，也就是最小化对应的 `binary cross-entropy` 损失。这一步把「成对比较」变成「标量打分」，等价于一个 `pairwise` 的 `binary classification` 问题。语料里 `Bradley-Terry model` 的表述在偏好学习论文中反复出现，是 InstructGPT 式流程与 `Direct Preference Optimization` 推导共同的地基。没有这个形式，后面的奖励模型与策略损失都无从写起。

**关键设计**：`sigmoid` 的选择不是随意的——它把无界的奖励差压缩到概率区间，使对数似然有良好梯度。`log-likelihood` 的形式还暗含一个假设：偏好是传递且无噪声的。真实 `labeler` 并不总是如此，分歧本身就是信号。综合报告口径：偏好数据质量比数量更关键，标注一致性需要单独统计。数据侧还要防 `length bias`：如果标注者系统性偏爱更长答案，奖励模型会把长度当成质量代理，这个偏差会在第六章和第十一章反复出现。

**拆解**：
### 1. 成对比较为什么不能直接当标签
`chosen` 与 `rejected` 是相对概念。把它们当 1/0 绝对标签，等于假设「被拒绝的答案一定差」，而事实往往只是「相对没那么好」。这种误读会让模型对两段都合格的答案给出过度自信的分数，破坏后续的 `reward signal` 校准。

### 2. 奖励差与 sigmoid 做了什么
奖励模型先给每个回答一个 `scalar reward`，两者相减得到分差，再经 `sigmoid` 变成偏好概率。分差越大，概率越接近 1，训练就让被选中回答的分差往正方向走。这一步把不可微的「谁更好」变成可微的概率目标。

### 3. 对数似然与二元交叉熵
最大化 `chosen response` 的 `log-likelihood`，等价于最小化 `binary cross-entropy`。这个 `loss function` 形式简单、梯度稳定，是后续所有直接偏好方法的前身。`DPO` 的本质就是把这里的奖励差替换成策略与参考的对数概率差。

### 4. 标注分歧与长度偏差
`labeler` 之间不一致时，简单地取多数会把分歧抹平。更稳妥的做法是保留置信度或做 `ensembling`。另一个陷阱是 `length bias`：若标注偏好长度，奖励模型会学到长度代理，优化阶段就会出现「越长分越高」的退化输出。

**今天怎么做**：抽查一批 `preference pair`，统计两件事：`labeler` 一致率，以及 `chosen response` 的平均长度是否显著大于 `rejected response`。如果长度差明显，先把长度偏差从数据里剥掉，再谈训练奖励模型。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `chosen` 就是「正确答案」、`rejected` 就是「错误答案」。它们只是相对偏好，两个都可能合格。

**记住这一句**：偏好是相对判断，`Bradley-Terry` 用奖励差加 `sigmoid` 把它变成可优化的概率；标签只是起点，不是答案。

</div>
