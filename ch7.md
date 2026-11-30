# 第7章 KTO、ORPO 与 SimPO：无参考模型路线

**一句话**：`KTO` 省成对标签，`ORPO` 省训练阶段，`SimPO` 省 `reference model`——三者从不同方向拆掉直接偏好优化的剩余负担。

**为什么需要它**：`DPO` 简化了链路，但仍留着两个前提：要成对的 `preference pair`，要有冻结的 `reference model`。现实里这两条都未必成立。你手里可能只有「这条好 / 这条不好」的二元反馈，凑不出严格配对；你也可能没有显存再放一个参考模型。更麻烦的是，偏好优化和 `supervised fine-tuning` 被分成两段，数据分布一换就要重跑前一段。以 `KTO`、`ORPO`、`SimPO` 为代表的一条路线，正是分别从标签形态、训练阶段和参考模型三个角度，把 `DPO` 剩下的依赖一一拆掉。

**核心结构**：`KTO` 从 `prospect theory` 出发，借用 `loss aversion` 的非对称权重，对期望与非期望样本分别设价值函数，因此只需二元标签，不必成对。`ORPO` 把偏好对齐并进监督微调阶段，在传统监督损失上叠加一个基于 `odds ratio` 的偏好正则项，做成 `monolithic` 单阶段训练，从而不再需要单独的参考模型。`SimPO` 改用 `length-normalized` 的序列平均对数概率作隐式奖励，并引入 `target reward margin`，在完全无参考的情况下拉开偏好差距、规避 `length bias`。三者都落在 `reference-free` 或弱参考的谱系里，是第六章 `DPO` 之后最活跃的变体群。

**关键设计**：省掉的东西总会以另一种形式回来。`KTO` 不再比较成对样本，代价是要仔细设非对称权重与价值函数尺度；`ORPO` 不再单独训参考，代价是偏好正则与监督损失的权重需要重新平衡；`SimPO` 不再用参考模型，代价是 `target reward margin` 与归一化方式成了新的敏感旋钮。综合报告口径：这些直接对齐方法共同的工程收益是省去在线强化学习与显式奖励模型，代价是对数据质量与超参更敏感。选择哪一条，要看你缺的是标签、阶段还是显存，而不是看谁在论文里分数更高。

**拆解**：
### 1. KTO：把配对拆成二元
`prospect theory` 的核心洞察是人对损失更敏感。`KTO` 用 `loss aversion` 给非期望样本更高权重，只需要「好 / 不好」标签就能优化。适合只有点赞点踩、没有严格配对的场景。

### 2. ORPO：把两阶段合成一阶段
`ORPO` 在监督损失上加基于 `odds ratio` 的偏好项，让 `supervised fine-tuning` 同时学会遵循指令和区分偏好。`monolithic` 单阶段省掉参考模型，也省掉一段训练流水。

### 3. SimPO：无参考也要拉开差距
`SimPO` 用 `length-normalized` 的序列对数概率当隐式奖励，再加 `target reward margin` 直接拉开 `chosen response` 与 `rejected response` 的差距。去掉参考的同时，也去掉了长度偏置的一个来源。

### 4. 没有免费午餐
`reference-free` 不是「没有约束」，而是把约束搬进了损失设计。`reward margin`、非对称权重、归一化方式都是新的 `hyperparameters`。省下来的模型要花在调参和数据清洗上。

**今天怎么做**：先盘你的资产：有严格 `preference pair` 吗？有显存放 `reference model` 吗？偏好信号能和指令数据合并吗？三问的答案决定你走 `DPO`、`KTO`、`ORPO` 还是 `SimPO`，而不是论文榜单。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `reference-free` 等于无约束。约束只是从独立模型搬进了损失项，旋钮还在，只是换了名字。

**记住这一句**：`KTO` 省标签、`ORPO` 省阶段、`SimPO` 省参考；省下的依赖都会在数据质量与边际参数上要回去。

</div>
