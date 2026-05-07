# Wiki AI Knowledge Schema

本文档定义 `wiki-ai-knowledge` 的操作协议，供 LLM 读取。将本文件路径嵌入项目 CLAUDE.md 后即生效。

与 `wiki-template/wiki-schema.md` 的区别：wiki-schema 面向项目 wiki（绑定代码变更周期），本 schema 面向**领域知识库**（AI 应用技术，独立于任何具体项目的代码变更）。

---

## 目录约定

| 路径 | 用途 |
|------|------|
| `sources/concepts/` | AI/LLM 基础概念原文：原理、架构、术语解释 |
| `sources/practices/` | 工程实践原文：Prompt Engineering、Agentic Coding、Harness 设计等方法论 |
| `sources/tools/` | 具体工具的使用指南：Obsidian、Claude Code、MCP Server 等 |
| `sources/decisions/` | 技术选型记录：模型选型、工具链选型等决策 ADR |
| `pages/{category}/` | LLM 生成的 wiki 页面，与 sources 分类对齐 |

**文件命名：**
- sources：`sources/{category}/{YYYY-MM-DD}-{title}.md`
- pages：`pages/{category}/{topic}.md`

**分类判断：**
- 新概念/原理类 → `concepts/`
- 方法论/操作模式类 → `practices/`
- 工具使用/配置类 → `tools/`
- 选型比较/已做决策类 → `decisions/`

---

## 操作一：Ingest

**触发时机：**
- 读完新文章、论文、工具文档，想把知识沉淀进来
- 对话中讨论了某个 AI 技术概念，有值得保留的洞察
- 工具或模型有重要更新，已有页面需要修订

**两种来源：**

```
外部文档（先放 sources/）：
  sources/ 新增文件 → 读取内容 → pages/ 写入或更新 → 更新 index.md + log.md

对话上下文（直接 ingest，不落 sources/）：
  当前对话内容 → pages/ 写入或更新 → 更新 index.md + log.md
```

**执行步骤：**
1. 读取 source（文件路径或对话上下文）
2. 判断分类（concepts / practices / tools / decisions）
3. 在 `pages/{category}/{topic}.md` 写入或更新页面，frontmatter 包含：
   ```yaml
   ---
   title: {标题}
   category: {concepts|practices|tools|decisions}
   tags: [tag1, tag2]
   updated: {YYYY-MM-DD}
   source_count: {引用的 source 数量}
   sources:
     - sources/{category}/{文件名}
   ---
   ```
4. 更新 `index.md`：新增条目或修改对应行的摘要和日期
5. 在 `log.md` 末尾追加：`## [YYYY-MM-DD] ingest | {标题}`，说明涵盖的主要内容和更新了哪些页面

**约束：**
- 一个 source 可以更新多个 pages 页面
- 新信息与现有页面矛盾时：更新页面内容，在 log.md 条目中注明"修订：{原因}"
- 禁止修改 `sources/` 下的任何文件
- pages 之间用 `[[双链]]` 格式标注关联概念（Obsidian 兼容）

---

## 操作二：Query

**何时跳过：** 工具配置、代码操作等具体操作任务直接执行，不需要查 wiki。

**何时触发：** 问题涉及概念解释、方法论、选型理由、历史决策、工具对比等知识性问题。

**执行步骤：**
1. 读 `index.md`，定位相关页面路径
2. 读对应页面，综合回答
3. 如果回答产生新洞察或发现新连接，执行 Ingest 将其写入 wiki

---

## 操作三：Lint

**触发时机：** 用户手动触发（"lint wiki" 或等价表达）。

**检查项（逐一执行）：**

1. **孤立页面**：列出 `pages/` 下所有文件，找出 `index.md` 中未记录的条目
2. **内容矛盾**：读同一 category 下的页面，检查对同一概念的描述是否一致
3. **缺失页面**：扫描 pages/ 中被多处 `[[双链]]` 引用但没有独立文件的概念
4. **覆盖度**：对比 `log.md` 最近 10 条 ingest 记录与领域内近期重要进展（新模型发布、工具重大更新），判断是否有重要知识未 ingest
5. **过时内容**：检查 pages/ 中涉及具体版本号、价格、API 的内容，标记可能已过时的页面

发现问题后，列出清单询问用户是否修复，不自动修改。
