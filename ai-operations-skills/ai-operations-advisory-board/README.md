# AI Operations advisory-board

给出需要拍板的方案、候选选项、各方顾虑、已有数据和截止时间。拿到各视角的判断后，用同一份证据比较。

| 可用视角 | 适合判断 | 评审动作 |
|---|---|---|
| [ai-operations-advisor-ng](../ai-operations-advisor-ng/SKILL.md) | 判断数据策略、数据闭环与转型路径 | 先找重复高价值任务，画可回收错误样本与改进的数据循环。 |
| [ai-operations-advisor-rachitsky](../ai-operations-advisor-rachitsky/SKILL.md) | 判断增长循环、激活与产品市场匹配 | 评估首个成功任务、重复使用和渠道信号，给扩大用户量的条件。 |
| [ai-operations-advisor-lijiariu](../ai-operations-advisor-lijiariu/SKILL.md) | 判断场景选择、对话体验与转化路径 | 从真实会话定位放弃处与澄清成本，评估可信兜底和转化。 |
| [ai-operations-method-prediction](../ai-operations-method-prediction/SKILL.md) | 用预测机器框架判断 AI 价值与分工 | 拆预测、判断与行动，按预测错误代价确定人工复核位置。 |
| [ai-operations-method-ageofai](../ai-operations-method-ageofai/SKILL.md) | 用 AI 工厂框架判断竞争优势 | 画数据到决策再到新数据的流向，核每次规模化能否带来学习。 |
| [ai-operations-method-humanmachine](../ai-operations-method-humanmachine/SKILL.md) | 判断人在回路、协作边界与组织设计 | 明确人全做、人机协作与自动化的准入，写清权责和升级路径。 |

## 调用模板

填写【】后，把整段复制给 Agent。已有的材料可直接贴在相应位置。

```text
请做一次「AI Operations advisory-board」方案评审。如果已安装 ai-operations-advisory-board，请调用它。

要拍板的事
【例如，是扩增长、改体验还是先修价格和用量成本。填实际问题、可决定的人和截止时间。】

候选方案与证据
【方案 A 和 B 各写目标、做法、成本及已掌握的证据。贴上与选择有关的材料，可参考用户任务、成功失败样本、模型和时延费用、使用量、留存分享、套餐与人工出口。】

评审约束
【填必须守住的指标或预算、各方顾虑，以及现有结论里最不确定的地方。】

请这样评审和交付
比较场景价值、数据可回流性、成本和人工兜底。挑与当前决策有关的视角，对每个方案写支持证据、核心风险和可能改变选择的条件。
最后给一条当前建议，列出关键分歧，以及本周能做的最小验证和验收标准。
先复用我已给的信息。会改变结论的关键材料缺失时，优先指出要补什么。先交付能完成的部分，标明假设和待确认项。
```

[查看评审流程](SKILL.md) · [来源档案](SOURCES.md)
