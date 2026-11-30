# 第6章 DPO 把 RL 变分类

**一句话**：`DPO` 对 KL 约束下的最优策略做变量代换，把 `Bradley-Terry` 里的奖励差写成策略与 `reference model` 的对数概率差，于是强化学习变成一个简单的分类损失。

**为什么需要它**：你已经体会过 PPO 链路的代价：四个模型、在线采样、敏感超参。有没有办法不要 `reward model`、不要在线循环，直接拿 `preference pair` 训策略？`DPO` 给出的答案是「有」。它的洞察是：KL 约束下的最优策略与奖励函数之间存在一一对应，奖励可以被写成最优策略与参考模型的对数概率比。把这个表达式代回 `Bradley-Terry` 的偏好概率，奖励项就消掉了，只剩策略与 `reference model` 在两个回答上的 `log probability` 之差。原来的强化学习问题，就这样被改写成一个 `binary classification` 式的损失。

**核心结构**：`DPO` 的损失提高 `chosen response` 相对 `reference model` 的对数概率，降低 `rejected response` 的相对对数概率，整体经 `sigmoid` 变成偏好概率的 `log-likelihood`。它不训练 `reward model`，也不运行在线采样循环，因此只需要策略与参考两个模型。`odds ratio` 是理解这一步的关键：偏好概率的赔率等于策略与参考的概率比之比。语料里 `Direct Preference Optimization` 明确把「语言模型本身就是奖励模型」写成标题，这正是变量代换的直觉表达。综合报告口径：DPO 相比 PPO 在训练稳定性与实现复杂度上通常更具优势，但在需要在线探索与精细信用分配的任务上，基于奖励模型的强化学习仍可能更强，此为判断而非普适结论。

**关键设计**：`DPO` 并没有消灭参考模型——它把参考模型写进了损失，而不是删掉。系数 `beta` 仍然控制策略偏离参考的力度，作用类似第四章的 `KL coefficient`。数据质量变得更重要，因为没有了在线探索去纠正偏差：`chosen` 与 `rejected` 的区分度决定梯度信号强度，`reward margin` 太小会让训练几乎不动。综合报告口径：直接方法对数据质量与边际更敏感。工程上 `TRL`、`LLaMA-Factory` 都提供 DPO 入口，但默认参数不等于最佳配置。

**拆解**：
### 1. 变量代换消掉了奖励
KL 约束下的最优策略隐含一个奖励函数。`DPO` 把它写成策略与参考的对数概率比，再代回偏好概率，奖励模型这一层就从链路里消失了。这是整篇文章最关键的一步。

### 2. 分类损失长什么样
损失提高 `chosen response` 的相对对数概率、降低 `rejected response` 的相对对数概率，经 `sigmoid` 后取 `log-likelihood`。形式与 `binary cross-entropy` 高度相似，所以叫「把 RL 变分类」。

### 3. 参考模型没有消失
`reference model` 从独立模块变成损失里的一个项，仍然冻结、仍然必需。想彻底去掉它，要等到第七章的 `ORPO` 与 `SimPO`。

### 4. 省掉的与付出的
省掉显式奖励与在线循环，换来稳定性与实现简单；付出的是对数据质量和 `beta`、`reward margin` 等边际的敏感。没有在线探索，数据里的偏差会直接被学进去。

**今天怎么做**：拿一批 `preference pair`，先统计 `chosen response` 与 `rejected response` 的对数概率差分布。如果大量样本差值为零附近，说明偏好对区分度不够，直接上 `DPO` 收益有限，先补数据。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 DPO 完全不需要参考。它只是把 `reference model` 写进了损失，模型仍在场，仍在冻结。

**记住这一句**：`DPO` 用变量代换把奖励差换成对数概率差，强化学习就成了分类；省掉的是循环，不是参考。

</div>
