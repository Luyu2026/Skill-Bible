# AIGC Operations advisory-board

给出需要拍板的方案、候选选项、各方顾虑、已有数据和截止时间。拿到各视角的判断后，用同一份证据比较。

| 可用视角 | 适合判断 | 评审动作 |
|---|---|---|
| [aigc-operations-advisor-mollick](../aigc-operations-advisor-mollick/SKILL.md) | 判断协作边界与锯齿状能力 | 用同类真实样本对照人、AI、人机三种方式，标能力忽好忽坏的边界。 |
| [aigc-operations-advisor-renxin](../aigc-operations-advisor-renxin/SKILL.md) | 判断场景、工具与流程如何结合 | 从可验证环节嵌入工具，将输入、任务和人工交接画成流程。 |
| [aigc-operations-advisor-fanbing](../aigc-operations-advisor-fanbing/SKILL.md) | 判断工具组合、数据验证与实验 | 给两个工具组合设计相同输入和评分，用结果、费用与后续维护比较。 |
| [aigc-operations-method-cointelligence](../aigc-operations-method-cointelligence/SKILL.md) | 用 Co-Intelligence 设计协作方式 | 为人主导的决策保留审核，在单一可逆环节试一次人机协同。 |
| [aigc-operations-method-ai2041](../aigc-operations-method-ai2041/SKILL.md) | 用 AI 2041 识别真实可行场景 | 将愿景拆成今天可测试的输入、AI能力、人工依赖和失败后果。 |
| [aigc-operations-method-comingwave](../aigc-operations-method-comingwave/SKILL.md) | 用 The Coming Wave 判断治理与风险 | 在工作流列出数据权限、操作人和停止条件，优先限制高后果节点。 |

## 调用模板

填写【】后，把整段复制给 Agent。已有的材料可直接贴在相应位置。

```text
请做一次「AIGC Operations advisory-board」方案评审。如果已安装 aigc-operations-advisory-board，请调用它。

要拍板的事
【例如，先验证单点人机协作还是改整个流程。填实际问题、可决定的人和截止时间。】

候选方案与证据
【方案 A 和 B 各写目标、做法、成本及已掌握的证据。贴上与选择有关的材料，可参考原工作流、同类任务样本、工具、工时、审核返工、成本、质量和权限要求。】

评审约束
【填必须守住的指标或预算、各方顾虑，以及现有结论里最不确定的地方。】

请这样评审和交付
比较真实净工时、输出验收、数据访问和安全退出方式。挑与当前决策有关的视角，对每个方案写支持证据、核心风险和可能改变选择的条件。
最后给一条当前建议，列出关键分歧，以及本周能做的最小验证和验收标准。
先复用我已给的信息。会改变结论的关键材料缺失时，优先指出要补什么。先交付能完成的部分，标明假设和待确认项。
```

[查看评审流程](SKILL.md) · [来源档案](SOURCES.md)
