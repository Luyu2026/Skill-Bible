# AI Operations master

适合问题横跨多个环节或当前卡点还不明确的时候。把目标、已有材料、时间和最急的决策交过来。

| 你卡在哪里 | 从哪个 Skill 开始 | 会交付什么 |
|---|---|---|
| 判断产品做什么场景、服务谁、是否接近 PMF  | [ai-operations-positioning](../ai-operations-positioning/SKILL.md) | 产品定位卡 + 人机分工方案 |
| 需要测试 Prompt、功能效果或关键假设 | [ai-operations-experiment](../ai-operations-experiment/SKILL.md) | 实验设计 + 决策规则 |
| 回答质量差、出现幻觉或需要设计兜底 | [ai-operations-chatbot](../ai-operations-chatbot/SKILL.md) | 体验诊断 + 调优与兜底方案 |
| 搭建模板库、Prompt 库或用户共创机制 | [ai-operations-content](../ai-operations-content/SKILL.md) | 内容生态方案 |
| 获客困难、激活低或新鲜感衰减 | [ai-operations-growth](../ai-operations-growth/SKILL.md) | 增长循环 + 激活方案 |
| 设计收费、定价、成本与增值路径 | [ai-operations-monetization](../ai-operations-monetization/SKILL.md) | 商业化方案 + 成本核算 |
| 需要同时复盘质量、留存与 Token 成本 | [ai-operations-review](../ai-operations-review/SKILL.md) | 三角复盘报告 + 行动项 |

遇到方案取舍可走 [顾问团](../ai-operations-advisory-board/SKILL.md)。先从手里已有的证据出发，按上表路由。

## 调用模板

填写【】后，把整段复制给 Agent。已有的材料可直接贴在相应位置。

```text
请做这次「AI Operations master」的任务分诊。如果已安装 ai-operations-master，请调用它。

我最急着解决的问题
【填业务对象、当前卡点、要做的决定和截止时间。】

现状和手头材料
【填用户任务、成功失败样本、模型和时延费用、使用量、留存分享、套餐与人工出口。已有文档或数据直接贴进来。】

当前条件
【填已经尝试过的做法、可用人手和预算、哪些环节可以调整、哪些环节已经定了。】

请这样推进
先查场景价值、任务质量、实验、增长或商业化，用每个成功任务成本帮助排序。说明你为什么从这一步开始，给一个优先专项和选择理由。
已有材料够用时直接完成第一份可交付的结果。跨环节时列后续顺序，以及每步产物交给谁。
先复用我已给的信息。会改变结论的关键材料缺失时，优先指出要补什么。先交付能完成的部分，标明假设和待确认项。
```

[查看总控判断与链路](SKILL.md) · [来源档案](SOURCES.md)
