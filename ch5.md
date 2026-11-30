# 第5章 actor-critic 与 GAE

**一句话**：`actor-critic` 用 `critic` 的 `value function` 给 `actor` 的更新降方差，`GAE` 在偏差与方差之间调 `advantage`，让长序列的策略梯度真正稳定下来。

**为什么需要它**：你按第四章装好了裁剪与 KL，却发现训练曲线依然抖得厉害。奖励是在整段回答结束后才给出的，你要把这个最终信号分摊到几十上百个 token 上；如果每个 token 都直接拿最终回报当梯度权重，噪声会大到掩盖真实信号。`actor-critic` 的解决办法是再训一个 `critic` 估计「走到这里大概值多少」，让 `actor` 只更新「比预期好多少」的那部分。`GAE` 进一步把「好多少」在偏差与方差之间调平。没有这一步，PPO 的裁剪只是限制了步长，却没解决信号本身有多吵。

**核心结构**：`actor` 是生成回答的策略模型，`critic` 是估计状态价值的 `value model`。`advantage function` 衡量「实际回报比价值估计好多少」，用它替代原始回报，可以显著降低梯度方差。`GAE`，即 `generalized advantage estimation`，通过多步 `advantage` 的指数加权，在「只看一步、偏差大」和「看到终局、方差大」之间插值。语料把 `generalized advantage estimation` 列为 RLHF 稳定训练的关键组件；`REINFORCE` 这一类只用回报、没有 `critic` 的方法则作为对照出现。`trajectory` 与 `episode` 提供采样结构，`entropy` 用来监控策略是否过早收敛。

**关键设计**：`critic` 本身要训得好，否则它的 `value function` 会把偏差传给 `advantage`。综合报告口径：基于 PPO 的 RLHF 需要同时维护策略、价值、奖励与参考四个模型，显存与算力开销较大，这是它相对 `DPO` 的主要成本来源。工程上要把价值损失与策略损失分开记录，避免一个变差被另一个掩盖。`reward shaping` 一类做法可以改变中间信号，但会改变优化目标，不能当免费技巧。`on-policy` 的采样要求意味着旧数据很快失效，这也是 PPO 链路昂贵的原因之一。

**拆解**：
### 1. 为什么要多一个 critic
`actor` 的梯度权重若直接用最终回报，方差极高。`critic` 给出 `value function` 作为基线，`actor` 只更新高于基线的部分。基线越准，梯度越干净，训练越稳。

### 2. advantage 是信用分配的核心
`advantage function` 回答「这一步比预期好多少」。它把稀疏的最终奖励分摊到 token 级别，是长序列信用分配的关键。`advantage` 估计错了，再好的裁剪也救不回方向。

### 3. GAE 在偏差与方差间插值
`GAE` 用多步估计的加权和构造 `advantage`。只看一步，估计偏但稳；看到终局，无偏但吵。权重参数决定你站在哪一点，这正是它名字里「广义」的含义。

### 4. 四个模型的成本
策略、价值、奖励、参考四个模型同时在场，是 PPO 路线的真实账单。`GRPO` 后来用组内相对优势省掉 `critic`，`DPO` 干脆省掉在线循环——这些简化都是对这份成本的回应，而不是凭空优化。

**今天怎么做**：训练日志里分开记录策略损失、价值损失、`advantage` 均值与 `entropy`。如果价值损失长期不降而策略分数在涨，优先怀疑 `critic` 没训好，而不是继续加大 `KL coefficient`。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `critic` 是又一个奖励模型。不是——奖励模型评分回答好坏，`critic` 估计「当前状态未来能拿多少回报」，两者作用不同。

**记住这一句**：`actor` 负责生成，`critic` 负责降方差，`GAE` 负责调平 `advantage`；信号不干净，裁剪也白搭。

</div>
