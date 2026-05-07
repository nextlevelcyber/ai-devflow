# AI Coding 工具链选型

## 背景

团队在 2026 Q1 评估了多个 AI coding 工具，决策目标：
1. 统一团队工作流，减少工具碎片化
2. 支持自动化和 CI/CD 集成
3. 保留灵活性，不锁定单一厂商

## 候选方案对比

| 工具 | 优势 | 劣势 | 适用场景 |
|------|------|------|----------|
| Claude Code | CLI 原生，Skill/MCP 生态，自动化能力强 | 无 GUI，学习曲线 | 中高级开发者，自动化流程 |
| Cursor | GUI 友好，AI 功能深度集成编辑器 | 精细控制差，插件系统弱 | 初级开发者，日常代码编辑 |
| Codex CLI | OpenAI 原生，AGENTS.md 标准 | Skill 生态弱，功能不如 Claude Code | GPT 重度用户 |
| GitHub Copilot | 无缝 IDE 集成，企业级支持 | 以补全为主，agentic 能力弱 | 代码补全，简单代码生成 |
| Devin | 全自动 agent | 价格高，可控性差，不透明 | 特定的高价值自动化任务 |

## 决策结果

**主力工具：Claude Code**（必装）

理由：
- Skill/Plugin 系统允许标准化团队工作流，这是其他工具没有的
- CLI 原生支持 Shell 管道，可以接入 CI/CD
- MCP 协议扩展性好，可以对接任意内部工具
- 与 Claude 模型的工具调用集成最稳定

**补充工具：Cursor**（可选）

适合不习惯命令行的团队成员，或者需要大量文件级编辑的场景。但必须遵守相同的团队规范（通过 `.cursor/rules/` 接入 ai-coding-standard.md）。

**保留：GitHub Copilot**（按个人习惯）

代码补全场景继续使用，不纳入团队统一规范管理范围。

## 工具链集成方案

```
开发者本地
  Claude Code / Cursor
       ↓
  git commit (pre-commit hooks: lint, test)
       ↓
  GitHub Pull Request
       ↓
  CI/CD Pipeline
    ├── Claude Code headless (自动化 review)
    ├── 单元测试 / 集成测试
    └── 构建 & 部署
```

**CI 中使用 Claude Code**：
```bash
# 在 CI 中运行 agent 自动化任务
claude -p "review the changes in this PR and output a JSON report" \
  --output-format json \
  --max-turns 10
```

## MCP Server 选型

团队批准的 MCP Server 列表：

| Server | 用途 | 权限级别 |
|--------|------|----------|
| `@mcp/server-filesystem` | 项目文件访问 | 限定项目根目录 |
| `@mcp/server-github` | PR、Issues 操作 | read + write PR comments |
| `mcp-server-fetch` | 外部文档获取 | 只读 HTTP |
| `qmd` | wiki 搜索 | 只读，本地文件 |

新增 MCP Server 必须经过 `ai-coding-standard.md` 第 7 节的评审流程。

## 未选方案说明

**Devin**：价格约 $500/月/席，可控性差（agent 操作不透明），不符合团队对 agent 行为可审计的要求。留作评估，高价值重复性任务（如自动化测试修复）可以 pilot。

**AutoGen / CrewAI**：框架级别的 multi-agent 系统，适合构建自定义 agent 产品，不适合作为日常开发工具。如果有 agent 产品开发需求，再单独评估。
