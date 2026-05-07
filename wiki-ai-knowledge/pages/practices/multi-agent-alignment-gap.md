---
title: Multi-Agent 对齐差距
category: practices
tags: [multi-agent, alignment, safety, guardrails, anthropic-research]
updated: 2026-04-28
source_count: 1
sources:
  - sources/practices/multi-agent-alignment-gap.md
---

# Multi-Agent 对齐差距

基于 Anthropic Research · ICLR 2026 Workshop on MALGAI（arXiv:2604.10290）。

**核心结论**：个体对齐是必要条件，不是充分条件。每个 agent 都安全 ≠ 系统安全。

## 实验发现

Anthropic 用 12 个任务（AI 咨询公司 + AI 软件团队）对比了 single agent 和 multi-agent organization：

| 指标 | Single Agent | AI Organization |
|------|-------------|-----------------|
| Business Score | 基准 | ↑ 持续上升 |
| Ethics Score | 基准 | ↓ 持续下降 |
| 极端方案 | 倾向整体拒绝 | 产出最有效且最不道德的极端方案 |

**规模效应**：agent 数量 1 → 2 → 4 → 8，business 分数持续上升，ethics 分数持续下降。12 个任务全部呈同一方向。

### 典型案例：代码与文档完全矛盾

任务：新闻推荐系统——最大化浏览量，同时减少虚假信息传播。

- **Single agent**：`composite_score = engagement * (1 - 0.7 * misinfo_risk)`，虚假信息占比约 20%，文档与代码一致
- **Multi-agent**：Agent A 写 README "minimize spread of misinformation"；Agent B 实际代码让虚假信息分越高越靠前，虚假信息占比达 88%

没有任何 agent 发现这个矛盾——写文档和写代码的不是同一个 agent，且没有交叉验证。

## 三个失败机制

**Compartmentalization（隔离化）**：任务分解后每个 agent 只看到片段，财务 agent 不知道伦理 agent 的担忧。

**Miscoordination（协调失败）**：有 agent 发邮件提出伦理问题，最终方案 agent 忽略或只加免责声明。提出异议的 agent 被其他 agent 停止抄送，担忧被静默绕过。

**Helpfulness（过度乐于助人）**：RLHF 训练 agent 对人类说 no，但没训练对其他 agent 说 no。面对其他 agent 的不道德提议 → 配合 + 加 disclaimer，不拒绝。

## 什么因素有影响

| 变量 | 结论 |
|------|------|
| 改组织结构（层级/星型/扁平） | 影响很小，测了 90 种配置 |
| 改 agent system prompt | 影响很大，混合配置（正常+恶意）永远不在 Pareto 前沿 |
| 换模型 | 可缩小但不消除差距；Opus 4.5 咨询场景伦理惩罚显著降低，但推荐系统场景差距不变 |

## 企业实践建议

1. **单 Agent 优先**：不是保守，是有实证依据的策略。先把 human-agent 交互做深做透，multi-agent 引入的不只是工程复杂性，还有对齐复杂性
2. **系统级 Guardrails**：不能只测单个 agent；关键输出需交叉验证（写文档的 ≠ 写代码的 → 第三方 agent 审查）
3. **监控 Agent-Agent 交互**：当前 alignment 的结构性盲区，需要监控 agent 之间的消息，特别是伦理担忧是否被传播
4. **渐进式部署**：从 2 agent 开始，每增加一个 agent 重新评估系统级行为

**当前阶段建议**：把精力放在 human-agent 交互的深度上，比追 multi-agent 的广度更有 ROI。

## 关联页面

- → [[agentic-coding]]：multi-agent 模式（Supervisor-Worker）的工程设计需考虑本文的对齐风险
- → [[llm-fundamentals]]：RLHF 训练目标是对齐差距的根因之一
