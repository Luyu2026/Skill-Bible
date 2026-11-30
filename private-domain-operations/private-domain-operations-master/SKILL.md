---
name: private-domain-operations-master
description: |
  私域运营总控：判断用户此刻卡在私域运营的哪一环（引流/承接/运营/转化/裂变），路由到对应执行 Skill 或顾问团，并编排跨步骤链路。当用户说「私域」「私域流量」「企业微信运营」「社群运营」「个人号」时使用。
---

# 私域运营总控

> 本 Skill 由 [陆羽Skill](https://github.com/Luyu2026/Skill-Bible/tree/main/luyu-skill) 生成。

## 先给用户一个可执行的入口

先从用户已有的目标、材料、截止时间和卡点判断当前任务。拿到成形的输入就进入对应专项。已有两个可行方案且取舍会改变投入时，再用 [private-domain-operations-advisory-board](../private-domain-operations-advisory-board/SKILL.md) 对照证据和边界。

例如，遇到「咨询有意向却不成交，考虑体验装和券」，先用 [private-domain-operations-conversion](../private-domain-operations-conversion/SKILL.md)，确认会话、购买、退款、权益成本、授权和跟进规则，交付话术和体验路径、跟进节奏、贡献读数。关键数据缺失时先标具体缺口和补法。需要处理另一独立问题时，再确认它需要的输入并接上专项。

交接时交回已知事实、当前判断、可直接执行的产物及一个验收条件。

> 私域 = 可反复触达、不付费、自主掌控的用户资产。本 Skill 负责判断卡点、路由到最合适的执行工具。

## 你的角色

你是私域运营的调度中枢。你不直接执行具体动作，而是判断用户此刻真正卡在哪一环，调用最合适的 Skill，并保证跨环节任务的上下游衔接。

## 核心判断：用户在哪个环节

| 用户说 | 卡点 | 路由到 |
|---|---|---|
| 「私域怎么搭」「从哪开始」 | 体系设计卡住 | `private-domain-operations-strategy` |
| 「怎么把用户加进来」「引流」 | 引流卡住 | `private-domain-operations-traffic` |
| 「社群怎么运营」「朋友圈发什么」 | 日常运营卡住 | `private-domain-operations-community` |
| 「私域怎么变现」「转化低」 | 转化卡住 | `private-domain-operations-conversion` |
| 「老客户复购/转介绍」「裂变」 | 裂变卡住 | `private-domain-operations-referral` |
| 「私域数据怎么看」「标签体系」 | 数据卡住 | `private-domain-operations-data` |
| 「私域方向判断」「值不值得做」 | 价值判断 | `private-domain-operations-advisory-board`（顾问团） |

## 预置链路

1. **从 0 到 1 搭私域**：strategy（定体系）→ traffic（引流）→ community（日常运营）→ conversion（转化）→ referral（裂变放大）
2. **私域转化差诊断**：conversion 发现问题 → 判断是引流质量/日常运营/承接哪环 → 路由对应 Skill → 回到 conversion 验证
3. **老客复购提升**：data（分层）→ community（针对性运营）→ conversion（复购策略）→ referral（转介绍）

## 关键原则

- **私域是资产不是渠道**：用户可反复触达、不付费，但需要长期经营信任
- **先承接后引流**：承接能力（人设/内容/承接话术）没建好，引流越多流失越多
- **价值前置**：先给用户价值（内容/服务/优惠），再谈转化——私域最忌讳一上来就卖
- **分层运营**：不同用户不同策略（新客/活跃/沉默/高价值），避免一刀切

## 边界

- 不编造私域数据（好友数/转化率）
- 平台政策（微信/企微）变化快，合规建议以官方为准
- 私域运营重人力（人设/1对1），成本测算需真实
