---
title: LLM 基础原理
category: architecture
tags: [llm, transformer, tokenization, training, inference]
updated: 2026-01-10
source_count: 1
sources:
  - sources/architecture/2026-01-10-llm-fundamentals.md
---

# LLM 基础原理

LLM 是基于 Transformer 架构、在海量文本上预训练的神经网络，核心能力是**下一个 token 预测**。所有"推理"、"理解"、"生成"都是这一基础能力的涌现结果。

## 关键概念速查

**Context Window**：模型一次能处理的 token 上限，超出部分物理不可见（不是遗忘，是截断）。Claude 3.7 = 200K，Gemini 1.5 Pro = 1M。

**Temperature**：控制输出随机性。0 = 确定性最高，适合代码生成；0.7~1.2 适合创意写作。

**Token**：模型处理的最小单位，英文约 1 词 = 1~2 token，中文约 1 字 = 1~2 token。

**KV Cache**：推理时缓存 attention 中间结果，避免重复计算。长上下文的主要显存瓶颈。

## 训练阶段对比

| 阶段 | 目标 | 关键技术 |
|------|------|----------|
| 预训练 | 学习语言规律和世界知识 | 下一 token 预测，万亿级数据 |
| SFT（指令微调） | 学会遵循指令 | 指令-回答对数据集 |
| RLHF / DPO | 对齐人类偏好 | 人类打分 → 奖励模型 → 强化学习 |

DPO 是当前 RLHF 的主流替代：不需要单独训练奖励模型，更稳定。

## 能力与局限

**擅长**：代码生成、文本摘要、翻译、问答、推理（配合 CoT）、格式转换。

**不擅长**：
- **幻觉**：以高置信度生成错误事实，无法自知
- **精确计算**：复杂数学应调用代码解释器
- **长上下文中段遗忘**（"lost in the middle"）：重要内容放开头或结尾
- **跨 session 记忆**：每次对话独立，需显式注入上下文

## 与其他概念的关系

- → [[prompt-engineering]]：如何有效地向 LLM 传达意图
- → [[agentic-coding]]：将 LLM 封装为可执行任务的 agent
- → [[model-selection]]：不同模型的能力和成本权衡
