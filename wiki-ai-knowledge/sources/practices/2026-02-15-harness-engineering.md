# AI Coding Harness Engineering

## 什么是 Harness

Harness（执行框架）是指围绕 LLM 构建的**执行环境和工具基础设施**，让 agent 能够在真实环境中可靠地完成任务。

类比：LLM 是发动机，harness 是车架、传动、仪表板和安全系统。没有好的 harness，再强的模型也跑不稳。

Harness 的三层：
1. **工具层**：agent 能调用哪些工具（文件、Shell、Web、API）
2. **约束层**：权限控制、沙箱隔离、危险操作拦截
3. **工作流层**：标准化任务流程（Skill/Plugin 系统）

## Claude Code Harness 架构

### 权限系统

Claude Code 的工具调用分三类权限级别：

**自动允许**：只读操作（Read、Glob、Grep）默认不需要用户确认。

**需要确认**：写操作（Write、Edit）、Shell 命令（Bash）、网络请求默认需要用户 approve。

**配置允许（allowlist）**：在 `.claude/settings.json` 中预先声明允许的命令，运行时不再弹出确认框：
```json
{
  "allowedTools": [
    "Bash(npm test)",
    "Bash(npm run lint)",
    "Bash(git diff)",
    "Bash(git log *)"
  ]
}
```

**最小权限原则**：只开放任务实际需要的权限。不要用 `Bash(*)` 全放开，除非在完全受信任的本地沙箱中。

### Hook 系统

Hook 是在特定事件前后自动执行的 Shell 脚本，用于：
- **PreToolUse**：工具调用前拦截（例如：拦截 `git push --force`）
- **PostToolUse**：工具调用后执行（例如：每次文件修改后自动运行 lint）
- **Stop**：agent 停止时执行（例如：生成任务完成报告）

配置示例（`.claude/settings.json`）：
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{"type": "command", "command": "npm run lint --fix"}]
      }
    ],
    "Stop": [
      {
        "hooks": [{"type": "command", "command": "echo 'Session ended' >> .claude/session.log"}]
      }
    ]
  }
}
```

### MCP（Model Context Protocol）

MCP 是 Anthropic 提出的标准化协议，让 agent 以统一方式接入外部工具和数据源。

**架构**：
```
Claude Code (MCP Client) ←→ MCP Server ←→ 外部系统
                                          (数据库、API、文件系统)
```

**MCP Server 类型**：
- `stdio`：本地进程，通过标准输入输出通信，安全性最高
- `SSE`：HTTP 服务端推送，适合远程服务
- `HTTP`：标准 REST，最通用

**常用 MCP Servers**：

| Server | 用途 |
|--------|------|
| `@modelcontextprotocol/server-filesystem` | 文件系统访问（可限定根目录） |
| `@modelcontextprotocol/server-github` | GitHub 操作（PR、Issues、代码搜索） |
| `@modelcontextprotocol/server-postgres` | PostgreSQL 查询（只读安全模式） |
| `mcp-server-fetch` | HTTP 请求，适合 API 调用 |
| `qmd` | 本地 markdown 搜索（wiki 系统必备） |

**安全注意**：MCP server 有完整工具权限，第三方 server 要审查代码再使用。

### Skill / Plugin 系统

Skill 是可复用的工作流模板，告诉 agent "如何处理这类任务"，而不只是"做什么"。

**Skill 结构**（`SKILL.md`）：
```markdown
---
name: systematic-debugging
description: 使用假设驱动的调试流程
---

# 系统性调试流程

1. 复现：确认问题可稳定复现
2. 假设：列出 3 个最可能的根因
3. 验证：设计最小实验验证/排除每个假设
4. 定位：找到具体文件:行号
5. 修复：最小改动修复
6. 验证：运行测试确认修复，检查无回归
```

**Plugin vs Skill 的区别**：
- Plugin：一组 Skill 的打包发布单元，有安装/版本管理
- Skill：单个可调用的工作流模板

## CLAUDE.md / AGENTS.md 设计

这是 harness 的"说明书"层，告诉 agent 如何在这个项目中工作。好的 agent 指引文件：

**必须包含**：
- 技术栈和核心依赖版本
- 构建/测试/lint 命令（精确到可执行的命令行）
- 代码边界（哪些目录是什么，不能乱改什么）
- 已批准的工具和权限范围

**不要包含**：
- 可以从代码直接读到的信息（文件结构、函数签名）
- 通用最佳实践（单元测试要写好...）
- 不确定的信息（可能是 X，也可能是 Y...）

**更新时机**：技术栈变更、新增重要约束、команд 变化。不要为了更新而更新，陈旧的信息比没有信息更危险。

## Harness 安全设计

### 沙箱隔离

高风险任务建议在 Docker 容器或 git worktree 中执行：
```bash
# git worktree 隔离（轻量，同一本地仓库）
git worktree add .claude/worktrees/feature-x -b feature-x

# Docker 隔离（强隔离，适合不信任的代码执行）
docker run --rm -v $(pwd):/workspace -w /workspace node:20 bash
```

### 危险操作拦截

通过 Hook 拦截危险命令：
```bash
# PreToolUse hook 示例：拦截 force push
if echo "$TOOL_INPUT" | grep -q "push --force\|push -f"; then
  echo "ERROR: Force push is not allowed" >&2
  exit 1
fi
```

### 凭证管理

- 不要把 API key 写在 CLAUDE.md 或 AGENTS.md 中
- 使用环境变量，在 `.env`（gitignore）中管理
- MCP server 访问外部服务时，使用最小权限的服务账号

## 可观测性

良好的 harness 应该让你知道 agent 做了什么：

**Session 日志**：记录 agent 执行的每个 tool call 及结果，存储在 `.claude/logs/` 或等价目录。

**Git 作为审计日志**：要求 agent 在重要节点 commit，commit message 说明做了什么、为什么。`git log --oneline` 就是执行历史。

**结构化输出**：关键操作要求 agent 输出结构化摘要（JSON 或 markdown 表格），便于程序解析或人工 review。
