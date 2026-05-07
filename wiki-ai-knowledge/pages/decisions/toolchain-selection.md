---
title: AI Coding 工具链选型
category: decisions
tags: [toolchain, claude-code, cursor, codex, mcp, decision]
updated: 2026-03-10
source_count: 1
sources:
  - sources/decisions/2026-03-10-toolchain-selection.md
---

# AI Coding 工具链选型

## 决策结果

**主力：Claude Code**（必装）
- Skill/Plugin 系统标准化团队工作流，是其他工具没有的差异化能力
- CLI 原生，可接 CI/CD 管道
- MCP 协议扩展性好，可对接任意内部工具

**补充：Cursor**（可选，针对不习惯命令行的成员）
- 必须通过 `.cursor/rules/` 遵守相同团队规范

**保留：GitHub Copilot**（个人习惯，不纳入统一管理）

## 工具链集成

```
本地开发（Claude Code / Cursor）
  → git commit（pre-commit: lint + test）
  → GitHub PR
  → CI: Claude Code headless review + 自动化测试 + 构建部署
```

CI 中调用 agent：
```bash
claude -p "review the changes and output JSON report" \
  --output-format json --max-turns 10
```

## 批准的 MCP Server

| Server | 用途 | 权限 |
|--------|------|------|
| `@mcp/server-filesystem` | 项目文件 | 限项目根目录 |
| `@mcp/server-github` | PR/Issues | read + write PR comments |
| `mcp-server-fetch` | 外部文档 | 只读 HTTP |
| `qmd` | wiki 搜索 | 只读本地 |

新增须经评审（ai-coding-standard.md §7）。

## 未选方案

**Devin**：$500/月/席，操作不透明，不满足可审计要求。留作高价值自动化场景的 pilot 候选。

**AutoGen / CrewAI**：框架级 multi-agent 系统，适合构建 agent 产品而非日常开发工具。

## 关联页面

- → [[harness-engineering]]：Claude Code harness 详细配置（权限、Hook、MCP）
- → [[model-selection]]：工具背后的模型选型逻辑
- → [[agentic-coding]]：工具链支撑的 agentic 工作流
