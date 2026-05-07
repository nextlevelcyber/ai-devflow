---
title: Legacy Codebase Onboarding with Claude Code
category: practices
tags: [legacy-code, onboarding, context-engineering, mcp, skills, scope-isolation]
updated: 2026-04-28
source_count: 1
sources:
  - sources/practices/legacy-code-onboarding.md
---

# Legacy Codebase Onboarding with Claude Code

基于 Anthropic 官方博客 Skyline 项目实战（700K 行 C# · 17 年技术债）的方法论总结。

## 核心方法论：把 Claude 当新员工

不要让 Claude 第一天面对 700K 行代码。和带新人一样：给一个有限任务 → 建立 context → 完成交付 → 沉淀知识 → 扩展 scope。

```
限定 Scope → 提供 Context → 完成任务 → 沉淀 Context → 扩展 Scope
```

每次迭代积累的 context 是下一次的起点，不是重来。

## Context 架构：独立 Repo 设计

**为什么 context 要独立于代码 repo？**

Legacy 项目常有多分支并行。context 放代码 repo 里会被分支隔离，导致每个分支上 Claude 是不同的"人"。独立 repo 让认知基线跨所有分支和时间点生效。

```
pwiz-ai/               ← 独立 context repo
  CLAUDE.md            ← 地形图：环境 + 文档入口，不是知识本身
  skills/
    debugging.md       ← 强制 root cause analysis
    version-control.md ← commit 规范
    skyline-development.md ← 项目导航
  docs/                ← 被 skills 引用的知识库
  mcp/                 ← MCP server 集成
```

**CLAUDE.md 只做地形图**：指向 skills 和 docs，不直接嵌入专业知识。知识在 skills 里，CLAUDE.md 是索引。

**Context = 工程产物**：版本管理、持续更新，不是写一次就完事。

## Skills 体系："Reference, Don't Embed"

Skill 指向中心知识库，不复制内容。三个核心 skill：

| Skill | 用途 | 触发条件 |
|-------|------|----------|
| `skyline-development` | 项目全局导航，模块关系和开发流程 | 新会话启动时 |
| `debugging` | 强制 root cause analysis，杜绝"改一行试一下" | ALWAYS，遇到 bug/failure |
| `version-control` | commit 和 PR 规范 | 提交代码时 |

**`debugging` skill 必须硬约束**：700K 行代码里盲改一行可能连锁爆炸，强制 root cause，禁止 guess-and-test。

## MCP 打通测试基础设施

两个 MCP server 把 Claude 接入现有基础设施：

**截图 Diff Server（C#）**：2000+ 教程截图全自动复现，可重现率接近 100%，让 Claude 直接"看到" UI 回归，无需人工对比。

**每日摘要 Server（Python）**：整合 LabKey 关系型数据 + 团队邮件 + GitHub Release Tags，自动生成测试摘要邮件。200,000+ 夜间测试的失败报告直接喂给 Claude，Brendan 每天早上打开邮件就能开始工作。

## 实战成果

| 案例 | 耗时 | 背景 |
|------|------|------|
| Files View 面板 | 2 周 | 历时一年开发，开发者离职后搁置，CC 完成交付 |
| Java/LabKey 模块重启 | < 1 天 | 停更三年，加了多年想要的功能（含 CSS 布局） |
| Mobilogram 面板 | 独立交付 | 持怀疑态度的成员独立用 CC 完成离子迁移率数据可视化 |

## 关键启示

1. **Scope 隔离是前提**：屎山必须切片，每次一个 contained project，逐步扩展
2. **Debugging skill 必须硬约束**：大代码库里禁止猜测性修改
3. **Context 独立于代码分支**：认知基线不能被分支隔离
4. **MCP 打通测试基础设施**：把 Claude 从"筛选失败报告"中解放出来

**适用场景**：50 万行以上 legacy codebase、高人员流动团队（学术/外包/初创）、多长期分支并行维护。

**关键前提**：需要有人持续投入维护 context 层，不是"装上就能用"的银弹。

## 关联页面

- → [[agentic-coding]]：Context 架构和 skill 体系是 agentic coding 的具体实例
- → [[harness-engineering]]：MCP server 集成、CLAUDE.md 设计原则
- → [[prompt-engineering]]：skill 的"Reference, Don't Embed"原则与 system prompt 设计相通
