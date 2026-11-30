# AIGC Operations master

适合问题横跨多个环节或当前卡点还不明确的时候。把目标、已有材料、时间和最急的决策交过来。

| 你卡在哪里 | 从哪个 Skill 开始 | 会交付什么 |
|---|---|---|
| 写提示词、选工具或解决 AI 不好用 | [aigc-operations-prompt](../aigc-operations-prompt/SKILL.md) | Prompt 库 + 工具选型方案 |
| 用 AI 提升文案、图片或内容生产效率 | [aigc-operations-content](../aigc-operations-content/SKILL.md) | AIGC 内容生产 SOP |
| 设计 AI 客服或对话式获客 | [aigc-operations-chatbot](../aigc-operations-chatbot/SKILL.md) | 智能客服方案 + 人机切换规则 |
| 用 AI 做数据分析或生成经营报告 | [aigc-operations-analysis](../aigc-operations-analysis/SKILL.md) | AI 分析 SOP + 报告框架 |
| 改造团队工作流、找到 AI 嵌入点 | [aigc-operations-workflow](../aigc-operations-workflow/SKILL.md) | 工作流改造方案 |
| 检查产出质量、幻觉与合规边界 | [aigc-operations-evaluation](../aigc-operations-evaluation/SKILL.md) | 评估与合规检查清单 |
| 衡量 AI 提效值不值得、下一步如何迭代 | [aigc-operations-review](../aigc-operations-review/SKILL.md) | 提效复盘报告 + 行动项 |

遇到方案取舍可走 [顾问团](../aigc-operations-advisory-board/SKILL.md)。先从手里已有的证据出发，按上表路由。

## 调用模板

填写【】后，把整段复制给 Agent。已有的材料可直接贴在相应位置。

```text
请做这次「AIGC Operations master」的任务分诊。如果已安装 aigc-operations-master，请调用它。

我最急着解决的问题
【填业务对象、当前卡点、要做的决定和截止时间。】

现状和手头材料
【填原工作流、同类任务样本、工具、工时、审核返工、成本、质量和权限要求。已有文档或数据直接贴进来。】

当前条件
【填已经尝试过的做法、可用人手和预算、哪些环节可以调整、哪些环节已经定了。】

请这样推进
把现有流程拆成可验证节点，在提示、内容、问答、工作流和评估之间选先手。说明你为什么从这一步开始，给一个优先专项和选择理由。
已有材料够用时直接完成第一份可交付的结果。跨环节时列后续顺序，以及每步产物交给谁。
先复用我已给的信息。会改变结论的关键材料缺失时，优先指出要补什么。先交付能完成的部分，标明假设和待确认项。
```

[查看总控判断与链路](SKILL.md) · [来源档案](SOURCES.md)
