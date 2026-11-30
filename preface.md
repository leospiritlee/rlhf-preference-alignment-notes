## 序：对齐不是训练末尾的一道工序

监督微调把模型教会「照着指令回答」，却没有教会它「按人的偏好回答」。指令数据是任务到答案的映射，偏好是同一提示下两个答案之间的相对取舍；把前者当后者用，模型会流畅地答非所问。RLHF 的出发点正是补上这个缺口：不再只用单一目标分布监督模型，而是引入人或 AI 对候选回答的相对偏好，把它转成可优化的信号，再用强化学习或直接的偏好目标更新策略。这本专题精读写的是这条信号链的十二道工序：偏好数据怎么来、奖励模型怎么训、PPO 与 KL 怎么把策略往前推又拉住、DPO 怎么把强化学习改写成分类、无参考模型路线怎么省掉参考、反馈来源与奖励粒度怎么扩展、迭代自奖励怎么形成循环、奖励作弊与过优化怎么在拐点前停下，最后讨论什么时候根本不该启动 RLHF。

**分工**：与《主流AI技术精读》不同，那本讲模型方法地图；与《推理模型精读》不同，那本讲回答那一刻的推理算力；与《大模型可解释性精读》也不同，那本讲模型内部机制。这本只讲偏好信号从标注到策略更新的链路与判断：什么信号、经什么目标、付出什么代价、什么时候失效。

## 偏好对齐全景图

```text
+----------------------------------------------------------------------+
| PREFERENCE ALIGNMENT: FROM A LABELED PAIR TO AN HONEST POLICY        |
|                                                                      |
| [1] why-not-SFT -> [2] preference data -> [3] reward model           |
| [4] PPO + KL -> [5] actor-critic + GAE -> [6] DPO                    |
| [7] KTO/ORPO/SimPO -> [8] RLAIF + constitution                       |
| [9] GRPO + process reward -> [10] iterative self-reward              |
| [11] reward hacking -> [12] when not to use RLHF                     |
|                                                                      |
| SFT policy -> preference signal -> optimized policy -> honest limits |
+----------------------------------------------------------------------+
```

这张图不是模块调用顺序，而是「一个偏好判断变成策略更新时，新的问题依次落在哪里」：先问信号从哪来、怎么变成标量奖励，再问用什么优化器、拿什么约束拉住，随后问能不能绕开显式奖励与参考模型，最后问奖励本身会不会骗人、以及什么时候这条链路根本不该启动。越往后，问题越像判断而非算法。

## 十二章速查表

| 章 | 主题 | 一句话 |
|---|---|---|
| 1 | 为什么对齐不是微调尾巴 | `supervised fine-tuning` 学格式，`preference alignment` 学取舍 |
| 2 | 偏好数据与 Bradley-Terry | `Bradley-Terry` 把成对比较变成 `scalar reward` 的差 |
| 3 | 奖励模型怎么训 | `reward model` 的泛化 gap 决定后续优化的上限 |
| 4 | PPO 与 KL 惩罚 | `PPO` 裁剪 `probability ratio`，`KL penalty` 拉住 `reference model` |
| 5 | actor-critic 与 GAE | `actor-critic` 降方差，`GAE` 在偏差与方差之间折中 |
| 6 | DPO 把 RL 变分类 | `DPO` 用 `odds ratio` 把偏好目标写成分类损失 |
| 7 | 无参考模型路线 | `KTO`、`ORPO`、`SimPO` 分别省标签、省阶段、省参考 |
| 8 | RLAIF 与 Constitutional AI | `AI feedback` 加 `constitution` 把目标写成可审计原则 |
| 9 | GRPO 与过程奖励 | `GRPO` 省 critic，`process reward model` 给步骤级信号 |
| 10 | 迭代 DPO 与自奖励 | `iterative DPO` 与 `self-rewarding` 把对齐做成循环 |
| 11 | 奖励作弊与过优化 | `reward hacking` 与 `overoptimization` 让真实指标先升后降 |
| 12 | 对齐的边界 | 奖励不可验证或成本不划算时，不该启动这条链路 |

## 三层读法：机制、工程、判断

看到一个新方法，先问它属于哪一层。`Bradley-Terry`、`KL divergence`、`policy gradient`、`odds ratio`、`prospect theory`、`advantage function` 是机制层，论文讨论相对偏好怎么变成可优化目标；`PPO`、`DPO`、`GRPO`、`TRL`、`LLaMA-Factory`、`RewardBench`、`batch size`、`learning rate` 是工程层，给出可运行的训练与评测入口；`reward hacking`、`overoptimization`、`alignment tax`、`out-of-distribution`、`length bias`、`gold reward`、`proxy reward`、`Goodhart` 是判断层，告诉你什么时候这些方法根本不该上。

三层不能互相替代。机制漂亮不等于工程上跑得稳，工程能跑也不等于这笔账划算。综合报告口径建议按「先定奖励能不能验证、再选优化路径、最后看治理与成本」的顺序推进，每一步都用自己的提示集与模型做对照，而不是照搬别人的基准分数。

## 一个可验收的出口

读完十二章，出口标准不是记住某个算法名，而是能对着一个具体对齐任务回答四句话：你的偏好信号来自人还是 AI、是成对还是二元标签；奖励是显式训练出来的、隐式写进策略损失的，还是由可验证规则给出的；优化过程用什么约束拉住策略，`KL penalty` 系数或 `reward margin` 怎么定；代理奖励上去以后，有没有 `gold reward` 或人工抽检去确认真实目标也上去了。四句都答得出，说明这条链路已经能用于判断，而不只是读过一组方法名。

对做产品的人还要多一句：你的任务到底需不需要偏好对齐，还是把 `instruction tuning` 与数据清洗做好就够。这一句答不出来，前面四句答得再细也算不对账。

## 语料边界与口径

一手论文逐字留存，用于机制与术语的精确写法：Deep Reinforcement Learning from Human Preferences、Fine-Tuning Language Models from Human Preferences、Learning to summarize from human feedback、Training language models to follow instructions with human feedback、Training a Helpful and Harmless Assistant with Reinforcement Learning from Human Feedback、Scaling Laws for Reward Model Overoptimization、Constitutional AI: Harmlessness from AI Feedback、RRHF、RAFT、Direct Preference Optimization、Let's Verify Step by Step、RLAIF vs. RLHF、A General Theoretical Paradigm to Understand Learning from Human Preferences、Self-Rewarding Language Models、KTO、DeepSeekMath、ORPO、RewardBench、SimPO 与 Reward Models in Deep Reinforcement Learning: A Survey。官方文档给出接入形态：Hugging Face 的 TRL 与 alignment handbook、LLaMA-Factory、Anthropic 的 Constitutional AI 说明、OpenAI 的指令跟随说明、DeepSeek-R1 仓库与 HF 的 RLHF 博客。

综合报告只补工程判断，比例、成本与趋势一律标注「综合报告口径」。十二章的顺序、场景与速查表属于「延伸，非语料原文」，行内代码只用语料中确实出现的标识符。安全内容只作工程提示，不构成法律意见。