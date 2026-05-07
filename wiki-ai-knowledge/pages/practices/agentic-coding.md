---
title: Agentic Coding
category: architecture
tags: [agent, agentic, claude-code, cursor, multi-agent, tool-use]
updated: 2026-02-05
source_count: 1
sources:
  - sources/architecture/2026-02-05-agentic-coding.md
---

# Agentic Coding

让 LLM 以自主 agent 模式参与软件开发：读取文件、运行命令、修改代码、运行测试、根据结果调整，直到完成目标。

与传统 AI 辅助编程的区别：**主动执行**（调用工具）+ **多步规划**（维护目标状态）+ **上下文持久**（整个任务周期）。

## 核心工作流

### Plan → Execute → Verify（不可跳过）

```
1. Plan：agent 读取需求和代码库 → 产出实现计划（文件、改动思路、风险点）
         人工确认计划 ← 跳过这步是最常见失败模式
2. Execute：按计划执行，遇到边界外问题上报，不擅自偏离
3. Verify：运行测试/lint/构建，agent 自动修复失败直到全部通过
```

### 固定开发流程（按任务类型）

| 任务类型 | 必需流程 |
|----------|----------|
| Feature | brainstorming → writing-plans → executing-plans → requesting-code-review → verification-before-completion |
| Bugfix | systematic-debugging → dev → requesting-code-review → verification-before-completion |
| 小调整 | dev → requesting-code-review → verification-before-completion |

## 常用 Agentic 模式

**Tool-Augmented Agent**：LLM + 工具调用循环（ReAct），最基础的模式。

**Supervisor-Worker**：Supervisor 规划协调，多个 Worker 并行执行。适合大 feature，需要定义清晰的文件所有权边界。

**Critic-Agent**：Generator 实现 + Critic 审查，循环直到 Critic 无新发现。比单 agent 自我检查可靠。

## 实践建议

**文件所有权**：多 agent 并行时每个 agent 有明确文件边界，共享接口文件由一个 agent 负责，其他只读。

**拒绝猜测性修改**：agent 不知道根因就修改是危险信号，要求先定位到具体 `文件:行号` 再改。

**测试作为反馈机制**：修改后立即运行相关测试，失败结果直接进入下一步推理。

**检查点**：长任务每完成 1-2 个逻辑模块暂停报告，检查是否偏离目标。

## 工具链

- **Claude Code**：主力，Skill/MCP 生态，CLI 可接 CI/CD → [[harness-engineering]]
- **Cursor**：GUI 友好，日常编辑补充
- **LangGraph / AutoGen**：构建自定义 multi-agent 系统

## 关联页面

- → [[harness-engineering]]：工具调用的执行环境和权限控制
- → [[prompt-engineering]]：ReAct 范式和 CoT 是 agent 的核心推理机制
- → [[toolchain-selection]]：团队工具选型决策
- → [[legacy-code-onboarding]]：context 独立 repo + skill 体系是 agentic coding 在大型 legacy 项目的具体落地
- → [[multi-agent-alignment-gap]]：Supervisor-Worker 等 multi-agent 模式存在系统级对齐风险
- → [[prompt-caching]]：subagent forking 和 compaction 是 cache-safe 的 agentic 设计模式
