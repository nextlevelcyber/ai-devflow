---
title: Prompt Engineering
category: architecture
tags: [prompt, few-shot, chain-of-thought, structured-output, react]
updated: 2026-01-20
source_count: 1
sources:
  - sources/architecture/2026-01-20-prompt-engineering.md
---

# Prompt Engineering

与 LLM 沟通的设计工作。好的 prompt 做三件事：提供足够上下文、明确输出格式和质量标准、消除歧义。

## 技术选择速查

| 场景 | 推荐技术 |
|------|----------|
| 简单通用任务 | Zero-shot |
| 格式/风格要求高 | Few-shot（2-5 个示例） |
| 数学、逻辑、多步推理 | Chain-of-Thought |
| 程序解析输出 | Structured Output + JSON Schema |
| 工具调用 + 推理交替 | ReAct |
| 提升推理稳定性 | Self-Consistency（多次采样取多数） |

## 关键实践

**负向指令无效**：`不要做 X` → 改为 `做 Y`。

**量化模糊词**：`简短` → `不超过 3 句话`；`快速` → `在 2 步内完成`。

**重要指令放两端**：LLM 对 prompt 中段注意力弱，核心要求放开头或结尾。

**System prompt 结构**：
```
角色定义 → 核心能力/知识 → 约束 → 输出格式
```

**CoT 适用范围**：推理和多步骤任务有效，简单任务反而引入噪音。

## ReAct 模式（agentic 核心）

```
Thought: 推理当前状态，决定下一步
Action: 调用工具
Observation: 工具返回结果
Thought: 基于结果继续推理
...
Answer: 最终回答
```

这是 [[agentic-coding]] 中工具调用循环的基础范式。

## Prompt 测试原则

- 建立小 eval 集（10-20 个用例），改动后跑一遍，不靠感觉判断
- 一次只改一个变量
- 用 git 管理 prompt 版本

## 工具

- **PromptFoo**：开源批量 eval 框架，支持多模型对比
- **Anthropic Workbench / OpenAI Playground**：快速实验

## 关联页面

- → [[llm-fundamentals]]：temperature、top-p 等参数影响 prompt 效果
- → [[agentic-coding]]：ReAct 是 agent 工具调用的基础范式
