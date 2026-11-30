# 第9章 GRPO 与过程奖励

**一句话**：`GRPO` 用组内奖励的均值与标准差做相对优势、省掉 `critic`，`process reward model` 再把信号从最终答案下沉到 `step-by-step` 的每一步。

**为什么需要它**：你用 PPO 做数学推理对齐，显存被四个模型吃满，而且最终奖励只在答案末尾给一个对 / 错，中间几十步全靠 `advantage` 分摊，信用分配极粗。两个痛点：一是 `critic` 太贵，二是结果奖励太稀疏。`GRPO` 来自 `DeepSeekMath`，它的做法是对同一 `prompt` 采样一组回答，用组内奖励的均值与标准差归一化出相对优势，于是 `critic` 不必存在。`process reward model` 则从另一侧下手：在推理每一步给信号，用 `verifier` 或人工步骤标注把长链拆成可验证的子步骤。一个省模型，一个省信号稀疏性，正好配成推理对齐的主力路线。

**核心结构**：`GRPO`，全称 `group relative policy optimization`，对每个提示采样一组回答，用组内奖励的均值和标准差把绝对奖励转成相对优势，再类似 PPO 那样做裁剪更新。`advantage` 来自组内比较而非 `value function`，所以 `critic` 被省掉，显存与实现都简化。过程侧，`process reward model` 与 `process supervision` 给中间步骤打分，与只看结尾的 `outcome reward`、`outcome supervision` 相对。语料里 `Let’s Verify Step by Step` 是过程监督的代表，`DeepSeek-R1` 展示大规模强化学习在推理上的应用，`chain-of-thought`、`scratchpad`、`best-of-n` 与 `rejection sampling` 提供采样与验证的周边工具。

**关键设计**：组内相对优势成立的前提是「同一提示下的一组回答互相比」——它天然适合奖励可自动验证的任务，比如数学和代码。综合报告口径：`GRPO` 尤其适合可自动验证奖励的推理任务，此为判断。过程奖励的代价是步骤级标注或验证器更贵；综合报告口径：它在数学与逻辑推理上带来更稳定的 `credit assignment`，但标注成本更高。工程上要把 `process reward` 与 `outcome reward` 混合使用，防止模型只在单步好看而整链错误。`entropy` 与组内方差要一起看，防止采样塌缩成同一个答案。

**拆解**：
### 1. 组内归一化替代 critic
`GRPO` 对同一提示采一组回答，用组内均值与标准差归一化奖励，得到相对 `advantage`。没有 `value function`，也就没有 `critic`，账立刻轻了一大截。

### 2. 为什么适合可验证任务
数学、代码有对错的 `oracle`，组内奖励差异真实可靠。奖励若来自会出错的模型，组内归一化只会放大噪声。任务能不能自动验证，决定这条路走不走得通。

### 3. 过程奖励下沉信号
`process reward model` 在 `step-by-step` 的每一步给判断，把稀疏的最终奖励拆成密集的中间信号。`verifier` 与 `process supervision` 是它的两种落地形态。

### 4. 结果奖励仍不可少
只看步骤会奖励「每一步都像样但答案错」的链条。稳妥做法是把 `outcome reward` 与 `process reward` 叠加，让局部正确与全局正确同时成立。

**今天怎么做**：拿一百道可自动判分的数学题，对每题采八个回答，先算组内奖励标准差——如果多数题的标准差为零，说明模型答案高度一致，`GRPO` 的相对优势信号会很弱，先换更难的题或调 `temperature`。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 `GRPO` 只是「更省显存的 PPO」。它把优势来源从价值估计换成组内比较，前提是可验证奖励，不是无条件替代。

**记住这一句**：`GRPO` 用组内相对优势省掉 `critic`，过程奖励把信号下沉到步骤；两者都要求奖励可信。

</div>
