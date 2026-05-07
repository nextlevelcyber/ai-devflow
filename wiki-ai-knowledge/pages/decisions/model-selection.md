---
title: 模型选型决策
category: decisions
tags: [model, llm, claude, gpt, gemini, deepseek, cost, benchmark]
updated: 2026-03-01
source_count: 1
sources:
  - sources/decisions/2026-03-01-model-selection.md
---

# 模型选型决策

## 决策框架（5 个维度）

任务类型 → 上下文需求 → 延迟要求 → 成本预算 → 数据合规

## 场景快查

| 场景 | 推荐模型 | 理由 |
|------|----------|------|
| AI Coding Agent | **Claude 3.7 Sonnet**（+ extended thinking） | 代码质量+指令遵循最优，工具调用稳定 |
| 批量文档处理/ingest | **DeepSeek-V3** | 成本约 Claude 的 1/10，wiki ingest 质量满足需求 |
| 长上下文（>100K） | **Gemini 2.0 Flash** | 原生 1M context，价格低 |
| 高并发/实时对话 | **Claude Haiku 3.5** | 低延迟、低成本、结构化任务质量够用 |
| 数据不能出境 | **Llama 3.3 70B**（本地） | 完全本地，满足合规要求 |
| 复杂推理任务 | **o3** 或 **Claude 3.7 + extended thinking** | 最强推理能力 |

## 多模型路由策略

```python
def route_to_model(task):
    if task.requires_vision:         return "gpt-4o"
    if task.context_tokens > 100_000: return "gemini-2.0-flash"
    if task.type == "reasoning":     return "claude-3-7-sonnet"
    if task.type in ("classification", "extraction"): return "claude-haiku-3-5"
    return "claude-3-7-sonnet"  # default
```

## 已执行决策

**2026-03-01**：agentic coding 主力从 GPT-4o 迁移到 Claude 3.7 Sonnet
- 工具调用更稳定，指令遵循 eval 胜出；成本略高但 agent 重试减少，综合持平
- 保留 GPT-4o 用于图像分析任务

**2026-02-10**：批量 ingest 切换 DeepSeek-V3
- 成本降 90%，wiki ingest 场景质量 eval 无显著差异
- 注意：DeepSeek API 在中国大陆，数据出境合规需评估

## 关联页面

- → [[toolchain-selection]]：工具选型（Claude Code vs Cursor 等）
- → [[llm-fundamentals]]：各模型对比的技术基础（context window、架构等）
