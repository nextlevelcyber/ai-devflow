# Agentic Coding 模式与工作流

## 什么是 Agentic Coding

Agentic coding 是指让 LLM 以**自主 agent 模式**参与软件开发：不只是回答问题或生成代码片段，而是持续执行计划——读取文件、运行命令、修改代码、运行测试、根据结果调整——直到完成目标。

区别于传统 AI 辅助编程（你问它答）的核心差异：
- **主动执行**：agent 能调用工具（文件读写、shell 命令、浏览器、API）
- **多步规划**：将复杂任务分解为步骤，按序执行，根据中间结果调整
- **上下文持久**：在整个任务周期内维护状态，不是无状态问答

## 核心工具链（Harness）

### Claude Code

Anthropic 官方 CLI，当前 agentic coding 最成熟的工具之一。

**核心特性**：
- 原生文件系统访问（Read、Write、Edit）
- Shell 命令执行（Bash）
- 内置 git 集成
- Skill/Plugin 系统（可扩展工作流）
- MCP（Model Context Protocol）支持

**工作模式**：
- 交互模式：逐步确认，适合探索性任务
- 自动模式（`--auto`）：减少确认，适合已定义好流程的任务
- Headless 模式（`-p`）：无交互，适合 CI/CD 集成

### Cursor

IDE 级别的 agentic coding 工具，集成在 VS Code 界面内。

**特点**：Composer Agent 能跨文件编辑，Cursor Rules 可定制 agent 行为，UI 体验更直观，适合不熟悉命令行的开发者。

**局限**：对 agent 行为的精细控制不如 Claude Code，复杂自动化流程较难实现。

### Codex CLI

OpenAI 的命令行 agent，GPT-4o 驱动，支持 AGENTS.md 配置。与 Claude Code 理念类似，工具生态和 skill 系统相对较少。

## Agentic 工作流设计原则

### 任务分解

大任务必须先分解，原因：
1. 长任务中间容易偏离目标
2. 单 agent session 的 context window 有限
3. 分解后可以并行执行独立子任务

分解维度：按模块（前后端分离）、按层（数据层/业务层/接口层）、按测试类型（单测/集成测试分开执行）。

### Plan → Execute → Verify

成熟的 agentic coding 流程不是直接让 agent 写代码，而是：

1. **Plan**：agent 读取需求和代码库，产出实现计划（涉及哪些文件、改动思路、风险点）。**人工确认计划再继续**。
2. **Execute**：按计划执行，agent 可以提出问题但不能偏离计划范围。
3. **Verify**：运行测试、lint、构建，agent 自动修复失败，直到全部通过。

跳过 Plan 阶段直接 Execute 是最常见的失败模式：agent 在错误方向上走很远才被发现。

### 文件所有权（File Ownership）

多 agent 并行时，每个 agent 必须有明确的文件边界，不能同时修改同一文件。原则：
- 按模块目录划分所有权
- 共享接口文件由一个 agent 负责，其他 agent 只读
- 集成点（API 契约）在执行前先定义好，agent 各自实现

### 检查点（Checkpoint）设计

长任务必须有检查点，检查点要求 agent 暂停并报告：
- 已完成的内容及验证结果
- 遇到的问题或偏离
- 接下来的步骤

检查点间隔：建议每完成 1-2 个逻辑模块，或每 30 分钟（以先到为准）。

## 常见 Agentic 模式

### Tool-Augmented Agent

agent 通过工具调用扩展能力，最基础的模式：

```
用户指令 → LLM 推理 → 选择工具 → 执行工具 → 观察结果 → 继续推理
```

工具类型：文件操作、Shell 命令、Web 搜索、数据库查询、外部 API。

### Supervisor-Worker

一个 supervisor agent 负责规划和协调，多个 worker agent 负责执行具体任务。适合大型 feature 或需要多专业角色（前端、后端、测试）的工作。

Supervisor 职责：任务分解、分配所有权边界、合并结果、处理冲突。
Worker 职责：在自己边界内专注执行，遇到边界外的问题上报 supervisor。

### Critic-Agent

生成 agent + 评审 agent 的组合：
- Generator 完成实现
- Critic 以代码审查视角检查：bug、边界条件、测试缺口、安全问题
- Generator 根据 Critic 反馈修改
- 循环直到 Critic 没有新发现

比单 agent 自我检查可靠，因为两个 agent 的注意力焦点不同。

## 实践建议

**上下文管理**：session 开始时让 agent 先读取 CLAUDE.md、当前 git diff、相关测试结果，建立工作上下文。长任务中途要定期压缩上下文（记录已完成/待完成/关键决策）。

**拒绝"猜测性修改"**：如果 agent 不确定根因就修改代码，是危险信号。要求 agent 先定位根因（能引用到具体文件:行号），再修改。

**测试作为 agent 的反馈机制**：让 agent 在修改后立即运行相关测试，失败结果直接反馈进下一步推理。不要等到最后才验证。

**版本控制作为安全网**：让 agent 在大改动前先 commit 一个检查点，方便回滚。

## 工具与生态

| 工具 | 类型 | 用途 |
|------|------|------|
| Claude Code | CLI agent | 主力 agentic coding 工具 |
| Cursor | IDE agent | UI 友好，适合日常编辑 |
| MCP | 协议 | 标准化 agent-工具接口 |
| Superpowers plugin | Skill 系统 | 标准化开发工作流 |
| LangGraph | 框架 | 构建自定义 multi-agent 系统 |
| AutoGen | 框架 | 微软的 multi-agent 对话框架 |
