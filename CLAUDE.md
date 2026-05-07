# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

请先阅读并遵守 @ai-coding-standard.md。

---

## 仓库用途

本仓库是团队 AI 辅助开发流程的规范仓库，不包含应用代码。核心文件：

- `ai-coding-standard.md`：团队 AI coding 开发规范（source of truth）
- `wiki-template/`：可复制到业务项目的 wiki 初始模板，含 `wiki-schema.md`
- `wiki-ai-knowledge/`：AI 应用领域知识库（LLM、Prompt、Agentic Coding 等），含 `wiki-ai-knowledge-schema.md`

## 文档维护命令

```bash
# 列出所有仓库文件，确认模板目录结构完整
rg --files

# 修改 schema 约定前，检查文档中的 wiki 路径引用
rg "wiki/pages|wiki/sources" *.md wiki-template wiki-ai-knowledge

# 从模板初始化项目 wiki（按实际项目路径调整目标目录）
cp -R wiki-template/ ../target-project/wiki/

# 验证 Claude 插件是否已安装
claude /plugin list
```

无构建流水线、无包管理器、无自动化测试。变更后用 `rg` 检查内部路径，并确认 `sources/` 与 `pages/` 的分类目录匹配。

## Wiki 模板结构

```
wiki-template/
  wiki-schema.md        # LLM wiki 操作协议（Ingest / Query / Lint）
  index.md              # wiki 入口索引（表格格式）
  log.md                # 操作日志（ingest / query / lint）
  sources/              # 不可修改的原始文档目录
    architecture/       # 架构设计文档、技术方案原文
    business/           # 业务逻辑说明、产品需求原文
    ops/                # 运维手册、事故报告、配置说明
    decisions/          # ADR、技术选型说明
  pages/                # LLM 生成的 wiki 页面（与 sources 分类对齐）
```

## Wiki AI Knowledge 结构

```
wiki-ai-knowledge/
  wiki-ai-knowledge-schema.md   # 领域知识库操作协议
  index.md
  log.md
  sources/
    concepts/           # AI/LLM 基础概念原文
    practices/          # 工程实践方法论原文
    tools/              # 具体工具使用指南
    decisions/          # 技术选型决策 ADR
  pages/                # LLM 生成的 wiki 页面（与 sources 分类对齐）
```

## 业务项目接入 Wiki

业务项目从模板初始化 wiki 后，在项目 `CLAUDE.md` 中加入：

```markdown
请先阅读并遵守 @ai-coding-standard.md。

Wiki 操作协议：@wiki/wiki-schema.md
```

agent 在开发流程中的 query / ingest 时机由 `ai-coding-standard.md` §8 约束。

## 新增 Skill / Plugin / MCP 流程

必须先提 PR，PR 描述使用 `ai-coding-standard.md` 第 7 节的模板，至少 1 人 review + approve 才能合入。合入后在团队群发通知。

## Commit 规范

使用 scope + imperative 形式，例如 `docs: clarify wiki ingest rules`。PR 必须说明流程影响，并标明已有项目 wiki 是否需要迁移。
