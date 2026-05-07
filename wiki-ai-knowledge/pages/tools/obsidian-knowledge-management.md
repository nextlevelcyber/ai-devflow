---
title: Obsidian + LLM 知识管理
category: business
tags: [obsidian, wiki, knowledge-management, llm-wiki, ingest]
updated: 2026-02-20
source_count: 2
sources:
  - sources/business/2026-02-20-obsidian-knowledge-management.md
  - sources/decisions/2026-04-29-llm-wiki-origin.md
---

# Obsidian + LLM 知识管理

Obsidian 作为本地优先 markdown 工具，与 LLM agent 配合实现**持久积累型知识库**：LLM 负责写和维护，人负责采集素材和提问。

核心差异：不是每次问答都从原始文档重新检索（RAG），而是 LLM 将知识**编译一次**后维护在 wiki 中，查询时直接利用已整理的结构化知识。

## Vault 目录结构

```
wiki/
  index.md          # LLM 维护，目录索引
  log.md            # LLM 维护，操作日志
  sources/          # 不可修改，原始资料
    architecture/   
    business/
    decisions/
    ops/
  pages/            # LLM 生成，wiki 正文
    architecture/
    business/
    decisions/
    ops/
```

## 核心操作

### Ingest（新素材进入 wiki）

```
sources/ 放入新文件
  → 告诉 agent "请 ingest {文件路径}"
  → agent 读取 → 更新 pages/ → 更新 index.md → 追加 log.md
  → Obsidian 刷新（Cmd+R）看图谱变化
```

一个 source 可以更新多个 pages 页面。新信息与现有页面矛盾时更新页面内容并在 log 注明。

### Query（知识检索）

```
向 agent 提问知识性问题（"为什么这样设计"、"历史上踩过什么坑"）
  → agent 读 index.md 定位相关页面
  → 综合回答 + 有新洞察时写回 wiki
```

纯代码操作（读文件、改逻辑）直接操作代码，不需要触发 Query。

### Lint（健康检查，手动触发）

```
告诉 agent "lint wiki"
  → 检查：孤立页面 / 内容矛盾 / 缺失独立页面的概念 / 未 ingest 的近期变更
  → 列出清单询问是否修复，不自动修改
```

## 素材采集工具

**Obsidian Web Clipper**：浏览器插件，一键将网页转为 markdown，保留来源 URL 和日期。

**图片本地化**：Settings → Files → Attachment folder 设为 `sources/_assets/`；绑定 "Download attachments" 快捷键（Cmd+Shift+D），防止外链失效。

## Obsidian 插件推荐

| 插件 | 用途 |
|------|------|
| **Dataview** | 查询 frontmatter，生成动态表格（需 LLM 写标准 frontmatter） |
| **Templater** | 素材模板，统一 frontmatter 格式 |
| **Graph View** | 可视化知识连接，识别孤立节点和核心概念 |

**Graph View 技巧**：过滤只显示 `pages/`，按目录分配颜色，用局部图谱（Cmd+Shift+G）看单个概念的关联。

## 保护 sources/ 不被修改

```bash
# git pre-commit hook
if git diff --cached --name-only | grep -q "^wiki/sources/"; then
  echo "ERROR: sources/ is immutable"
  exit 1
fi
```

## 扩展：大 wiki 的搜索

wiki 超过 100 页后 index.md 检索变慢，集成 `qmd` MCP server 替换为关键词搜索：参见 [[harness-engineering]] MCP 章节。

## 关联页面

- → [[harness-engineering]]：MCP server 支持 wiki 搜索（qmd）
- → [[agentic-coding]]：LLM wiki 是 agentic 知识管理的典型应用
