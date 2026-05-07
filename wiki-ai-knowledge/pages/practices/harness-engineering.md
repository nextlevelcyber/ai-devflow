---
title: Harness Engineering
category: architecture
tags: [harness, claude-code, mcp, hooks, permissions, skill, agents-md]
updated: 2026-02-15
source_count: 1
sources:
  - sources/architecture/2026-02-15-harness-engineering.md
---

# Harness Engineering

围绕 LLM 构建的**执行环境和工具基础设施**。LLM 是发动机，harness 是车架、传动和安全系统。

三层架构：
1. **工具层**：agent 能调用哪些工具（文件、Shell、Web、API）
2. **约束层**：权限控制、沙箱隔离、危险操作拦截
3. **工作流层**：标准化任务流程（Skill/Plugin）

## Claude Code 权限系统

| 级别 | 行为 | 示例 |
|------|------|------|
| 自动允许 | 只读操作无需确认 | Read、Glob、Grep |
| 需确认 | 写操作和命令默认弹确认框 | Write、Edit、Bash |
| 预配置允许 | `.claude/settings.json` allowedTools | `Bash(npm test)` |

**最小权限原则**：按任务实际需求配置，不用 `Bash(*)` 全放开。

## Hook 系统

在事件前后自动执行 Shell 脚本：

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Write|Edit",
      "hooks": [{"type": "command", "command": "npm run lint --fix"}]
    }]
  }
}
```

常用场景：文件修改后自动 lint、拦截 `git push --force`、session 结束生成报告。

## MCP（Model Context Protocol）

标准化 agent-工具接口协议：`Claude Code ←→ MCP Server ←→ 外部系统`

团队批准的 MCP Server：

| Server | 用途 | 权限 |
|--------|------|------|
| `@mcp/server-filesystem` | 文件访问 | 限定项目根目录 |
| `@mcp/server-github` | PR/Issues | read + write PR comments |
| `mcp-server-fetch` | 外部文档 | 只读 HTTP |
| `qmd` | wiki 搜索 | 只读本地文件 |

新增 MCP Server 须经过评审流程（ai-coding-standard.md §7）。

## Skill 系统

可复用的工作流模板，告诉 agent "如何处理这类任务"：

```
Skill 文件（SKILL.md）→ /plugin install → 对话中调用 /skill-name
```

## CLAUDE.md / AGENTS.md 设计原则

**必须包含**：技术栈版本、构建/测试/lint 命令（精确可执行）、代码边界和工具权限范围。

**不要包含**：可以从代码直接读到的信息、通用最佳实践、不确定的信息。

**更新时机**：技术栈变更、新增重要约束、命令变化。陈旧信息比没有信息更危险。

## 安全设计

**沙箱隔离**：高风险任务用 `git worktree` 或 Docker 容器隔离执行。

**危险拦截**：PreToolUse hook 检查 `push --force`、`rm -rf` 等命令，发现即拒绝。

**凭证管理**：API key 存环境变量（`.env` gitignored），不写进 agent 指引文件。

## 可观测性

- Session 日志记录每个 tool call 及结果
- 要求 agent 在重要节点 commit，`git log --oneline` 即执行历史
- 关键操作输出结构化摘要，便于审计

## 关联页面

- → [[agentic-coding]]：harness 是 agent 的运行环境
- → [[toolchain-selection]]：工具选型决策和 MCP 清单
- → [[prompt-caching]]：defer_loading、Plan Mode 工具设计、compaction 都受 prefix cache 约束驱动
- → [[legacy-code-onboarding]]：独立 context repo 是 harness 设计在 legacy 项目的延伸
