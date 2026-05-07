# Obsidian + LLM 知识管理工作流

## 为什么是 Obsidian

Obsidian 是一个**本地优先的 markdown 笔记工具**，所有数据存储为本地文件。这个特性使它成为 LLM 知识管理的理想前端：

- LLM 能直接读写 markdown 文件，无需 API 对接
- 文件系统天然支持 git 版本控制
- Obsidian 提供图谱视图，可视化知识连接
- 插件生态丰富（Dataview、Templater、Web Clipper 等）

## 核心工作流：LLM Wiki

参见 `sources/decisions/2026-04-29-llm-wiki-origin.md`，这里补充实操细节。

### Vault 结构

推荐将 wiki 作为 Obsidian vault 根目录的一个子目录：

```
my-project/
  wiki/
    index.md          # LLM 维护的目录
    log.md            # LLM 维护的操作日志
    sources/          # 原始资料（不让 LLM 修改）
      architecture/
      business/
      decisions/
      ops/
    pages/            # LLM 生成的 wiki 页面
      architecture/
      business/
      decisions/
      ops/
  src/                # 源代码
  CLAUDE.md           # 嵌入 wiki-schema.md 的引用
```

也可以把整个 wiki 作为独立 vault，适合个人知识管理场景（和项目代码分离）。

### 素材采集

**Obsidian Web Clipper**（官方浏览器插件）：
- 一键将网页转为 markdown 保存到 vault
- 自动去除导航栏、广告等噪音
- 支持自定义模板（添加来源 URL、采集日期等 frontmatter）

**本地图片下载**（避免外链失效）：
1. Settings → Files and links → 设置 Attachment folder 为 `sources/_assets/`
2. Settings → Hotkeys → 绑定 "Download attachments for current file"（推荐 Cmd+Shift+D）
3. 每次 clip 后按快捷键，图片下载到本地

**手动写入**：会议纪要、访谈记录、自己的分析 → 直接写 markdown 放入对应 sources/ 目录。

### Ingest 流程

```
1. 新文件放入 wiki/sources/{category}/YYYY-MM-DD-{title}.md
2. 告诉 agent："请 ingest wiki/sources/{category}/{文件名}"
3. Agent 执行：
   - 读取 source 文件
   - 在 wiki/pages/ 创建或更新相关页面
   - 更新 wiki/index.md 目录
   - 在 wiki/log.md 追加记录
4. 在 Obsidian 中 Cmd+R 刷新，看到更新后的页面和图谱
```

Obsidian 实时反映文件变化，可以一边 ingest 一边看 graph view 的连接增长。

### Query 流程

```
1. 问 agent 知识性问题
2. Agent 先读 wiki/index.md 定位相关页面
3. Agent 读对应页面，综合回答
4. 如果回答产生新洞察 → agent 将其写回 wiki/pages/
```

不要用 Obsidian 的搜索功能查知识，那是搜原始文本。用 LLM query wiki 是让它利用已经整理好的结构化知识来回答。

## Obsidian 核心插件配置

### Dataview

运行类 SQL 查询，展示动态表格。要求 LLM ingest 时在 frontmatter 加结构化字段：

```markdown
---
title: LLM 基础原理
category: architecture
tags: [llm, transformer, fundamentals]
updated: 2026-01-10
source_count: 3
---
```

然后在 index 或汇总页用 Dataview 查询：
```dataview
TABLE title, tags, updated
FROM "wiki/pages/architecture"
SORT updated DESC
```

### Templater

给不同类型的素材创建模板，确保 frontmatter 格式统一：

```markdown
---
title: <% tp.file.title %>
date: <% tp.date.now("YYYY-MM-DD") %>
source: 
category: 
tags: []
---

# <% tp.file.title %>

## 关键要点

## 相关概念

## 原文链接
```

### Graph View 使用技巧

- **过滤**：只看 pages/ 目录下的文件，排除 sources/（sources 一般连接少，会稀释图谱）
- **群组颜色**：按目录分配颜色（architecture=蓝，business=绿，decisions=橙）
- **局部图谱**：在某个页面按 Cmd+Shift+G 看该页面的关联图，识别核心概念节点

## 知识库健康维护

**每周 Lint**：告诉 agent "lint wiki"，它会检查：
- 孤立页面（无入链的节点）
- 内容矛盾
- 重要概念没有独立页面
- 最近 commit 有什么变更还没 ingest

**合并重复页面**：随着知识增长，相似主题可能产生多个页面。定期让 agent 检查并合并。

**归档过时内容**：source 文件保持不变（immutable），但 pages 可以加 `deprecated: true` frontmatter，让 Dataview 在主视图中过滤掉。

## 常见问题

**Q：LLM 修改了 sources/ 下的文件怎么办？**
在 wiki-schema.md 中明确禁止，同时可以用 git pre-commit hook 保护 sources/ 目录：
```bash
if git diff --cached --name-only | grep -q "^wiki/sources/"; then
  echo "ERROR: sources/ is immutable"
  exit 1
fi
```

**Q：多人协作时 wiki 冲突怎么处理？**
把 wiki 作为独立 git repo（或 git submodule），多人 PR 前先 pull + lint。pages/ 下的文件冲突通常可以 merge（LLM 在两边都做了更新），由一个人负责合并后再 lint 一遍。

**Q：wiki 太大了，LLM 读 index.md 太慢怎么办？**
集成 `qmd`（markdown 搜索 MCP server），让 LLM 用关键词搜索替代读全量 index。参见 harness-engineering.md 的 MCP 章节。
