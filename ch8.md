# 第8章 RLAIF 与 Constitutional AI

**一句话**：`RLAIF` 用 `AI feedback` 替换部分 `human feedback` 以规模化偏好信号，`Constitutional AI` 再把目标写成可审计的 `constitution`，让对齐从隐含标注变成显式原则。

**为什么需要它**：你把人类标注流程跑通了，却发现扩大规模的成本高得离谱：每个 `preference pair` 都要人读两段长回答再判断，标注者还会疲劳、分歧。能不能让 AI 来打偏好标签？`RLAIF` 给出的答案是能，而且在某些维度上和人类标签相当。但紧接着是个更深的问题：AI 凭什么判断「哪个更好」？`Constitutional AI` 的回答是写一组自然语言 `principles`，让模型按 `constitution` 做 `self-critique` 与 `revision`，再用这些 AI 反馈完成无害性对齐。这样一来，对齐目标不再藏在标注者的脑子里，而是一份可以读、可以改、可以审计的文本。

**核心结构**：`RLAIF` 让一个 AI 模型对 `preference pair` 打分，产出 `AI-generated feedback`，再把它当成偏好信号训练奖励模型或直接优化策略。`Constitutional AI` 分两阶段：监督阶段让模型依据 `constitution` 对回答做 `critique` 并产出 `revision`，用修订后的回答做监督微调；强化阶段用 AI 反馈做偏好优化，目标明确指向 `harmlessness`。语料里 `helpful and harmless` 与 `HHH` 提供目标框架，`Constitutional AI` 论文把无害性对齐与 AI 反馈绑在一起。综合报告口径：AI 反馈与人类反馈之间的一致性并非完全，二者在价值敏感议题上可能出现系统性分歧，此为判断。

**关键设计**：把目标写成 `constitution` 的最大收益是可审计——你终于能指着一段文本说「模型按这条原则改了回答」。但这也把责任转移给了写原则的人：原则的措辞、顺序、覆盖缺口，都会变成模型行为的边界。`self-critique` 与 `revision` 的质量上限受制于基础模型自身的判断力，模型看不出的问题不会自己冒出来。综合报告口径：`RLAIF` 能显著扩展反馈规模，但必须保留人工抽检去发现系统性分歧。安全与合规内容只作工程提示，不构成法律意见。

**拆解**：
### 1. 为什么要用 AI 反馈
`human feedback` 昂贵、慢、难扩。`RLAIF` 用 `AI feedback` 替代部分标注，让偏好信号规模跟上模型规模。它解决的是信号供给，不是价值定义。

### 2. constitution 把目标显形
`Constitutional AI` 用一组 `principles` 写明「什么算无害」。模型据此 `self-critique` 再 `revision`，对齐目标从隐含判断变成可审计文本。这是它相对纯标注方法最大的差别。

### 3. 批评与修订的两阶段
监督阶段用 `critique` 加 `revision` 造数据，强化阶段用 AI 反馈做偏好优化。两阶段共用同一套 `constitution`，保证目标表述前后一致。

### 4. 一致性不等于正确
AI 与人的反馈高度相关，不代表它们在价值敏感议题上一致。系统性分歧要靠人工抽检和 `constitution` 审计去发现，不能由 AI 自己裁决。

**今天怎么做**：把你的 `constitution` 初稿写给三个人读，让他们各自标出「这条会怎么被误用」。再拿 `RLAIF` 标注与人工标注做一次对照，重点看价值敏感子集的分歧率，而不是总体一致率。

<div class="chapend" markdown="1">

**容易误解的地方**：以为 AI 反馈只是便宜的人类反馈。它继承基础模型的偏见，价值敏感议题上可能与人类系统性分歧。

**记住这一句**：`RLAIF` 扩信号，`Constitutional AI` 写目标；规模能靠 AI，对错仍要靠人审计。

</div>
