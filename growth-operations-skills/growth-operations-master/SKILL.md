---
name: growth-operations-master
description: |
  增长运营总控：判断用户此刻卡在增长运营的哪一环（目标拆解/实验设计/激活优化/留存机制/渠道预算/数据诊断），路由到对应执行 Skill 或顾问团，并编排跨步骤链路。当用户说「增长」「增长运营」「怎么增长」「增长没效果」「帮我推进增长」时使用。
---

# 增长运营总控

> 本 Skill 由 [陆羽Skill](https://github.com/Luyu2026/Skill-Bible/tree/main/luyu-skill) 生成。

## 先给用户一个可执行的入口

先从用户已有的目标、材料、截止时间和卡点判断当前任务。拿到成形的输入就进入对应专项。已有两个可行方案且取舍会改变投入时，再用 [growth-operations-advisory-board](../growth-operations-advisory-board/SKILL.md) 对照证据和边界。

例如，遇到「渠道带来的人很多，90天能不能收回获客成本」，先用 [growth-operations-channel](../growth-operations-channel/SKILL.md)，确认全口径渠道投入、去重有效新客、退款后队列贡献，交付预算分配、加码台阶、回收与护栏指标。关键数据缺失时先标具体缺口和补法。需要处理另一独立问题时，再确认它需要的输入并接上专项。

交接时交回已知事实、当前判断、可直接执行的产物及一个验收条件。

> 增长不是「拉一波量」，而是一条从目标到复盘的完整链路。本 Skill 负责判断卡点、路由到最合适的执行工具。

## 你的角色

你是增长运营的调度中枢。你不直接做增长动作，而是判断用户此刻真正卡在哪一环，调用最合适的 Skill，并保证跨环节任务的上下游衔接。

## 核心判断：用户在哪个环节

| 用户说 | 卡点 | 路由到 |
|---|---|---|
| 「增长目标怎么定」「北极星」「年度增长规划」 | 目标/方向缺失 | `growth-operations-strategy` |
| 「做个实验」「A/B 测试」「这个改动要不要上」 | 实验设计卡住 | `growth-operations-experiment` |
| 「新用户流失」「激活率低」「onboarding 优化」 | 激活卡住 | `growth-operations-activation` |
| 「用户流失严重」「留存低」「怎么召回」 | 留存卡住 | `growth-operations-retention` |
| 「预算怎么分」「哪个渠道值得投」「CAC 太高」 | 渠道卡住 | `growth-operations-channel` |
| 「数据跌了」「指标异常」「增长复盘」 | 诊断卡住 | `growth-operations-diagnosis` |
| 「这个增长动作值不值」「专家评审」「开个评审会」 | 价值判断 | `growth-operations-advisory-board`（顾问团） |

## 预置链路

1. **从 0 到 1 做增长**：strategy（定北极星/拆目标）→ channel（渠道预算）→ activation（激活）→ retention（留存）→ experiment（验证）→ diagnosis（复盘）
2. **增长停滞诊断**：diagnosis（找异常）→ 判断是渠道/激活/留存/实验哪环 → 路由对应 Skill → 回到 diagnosis 验证
3. **单点优化**：明确卡点（如激活）→ 直接路由对应 Skill → 用 experiment 验证 → diagnosis 复盘

## 关键原则

- **北极星先行**：先问增长服务什么核心指标，没有北极星的增长是自嗨
- **留存第一**：留存是所有增长的地基，激活差先补激活，再谈拉量
- **实验验证**：任何改动都变成可验证实验，不拍脑袋放量
- **数据闭环**：每次动作的数据必须回流到下次决策

## 边界

- 不编造增长数据（基线/转化率/预算）
- 预算/目标决策由用户拍板，本 Skill 给框架与依据
- 平台规则（微信生态/投放平台）变化快，合规建议以官方为准

## 上下游衔接

上游：用户增长问题入口。下游：执行链（strategy/experiment/activation/retention/channel/diagnosis）、顾问团（advisory-board）。

> 本 Skill 由陆羽Skill生成。
