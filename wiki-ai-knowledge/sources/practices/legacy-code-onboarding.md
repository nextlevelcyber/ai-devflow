# 像带新人一样 

# 治理屎山代码 

## 一个 17 年屎山项目的Claude Code 实战 

###### 基于Anthropic 官方博客| 202604 28 

###### 700,000+ 行C# · 17 年维护· 200,000+ 夜间测试 

---

## 项目背景：Skyline 

#### 项目概况 

###### Skyline —开源蛋白质分析软件 

###### 华盛顿大学MacCoss Lab 

###### 用于血浆/组织蛋白检测与定量 

###### 生物标志物发现、疾病研究、药物 

###### 开发 

#### 规模指标 

###### 700,000+ 行C# 代码 

###### 200,000+ 自动化夜间测试 

###### 17 年 持续开发（ 2008 至今） 

###### 小团队维护，数十人次轮换 

#### 开发者 

###### Brendan MacLean 

###### 首席开发者，带队近 30 年 

###### Claude Developer Ambassador 

###### Claude for Open Source 计划成员 

---

## 屎山的核心痛点 

##### 知识随人流失 

###### 代码在、人走了、context 全丢。学生毕业、博后转岗，未 

###### 完成的工作永远搁置。 

##### 不可触碰区 

###### 某些模块因维护者离职停止更新三年。技术债只增不减。 

##### Onboarding 成本极高 

###### 新人面对700K 行代码无从下手，需要数月才能产出。每 

###### 次轮换重复投入。 

##### AI 工具初试失败 

###### Claude.ai 浏览器端每次从零开始，无法引用项目代码，改 

###### 动越多越吃力。 

---

## 核心方法论：把Claude 当新员工 

### 同一个Onboarding 问题 

### 不同类型的"开发者" 

###### 你不会让新人第一天就面对700K 行代码。你会给他一个有限 

###### 任务，带他走一遍，然后逐步扩展。 

###### Claude 也一样。 

 "I could introduce Claude through Claude Code to my large project as I would a trainee developer: by explaining enough to achieve a successful limited project and produce improved context for the next iteration." 

###### 1 限定Scope 

###### 找一个有限的、可描述的任务 

###### 2 提供Context 

###### 解释足够的背景让Claude 理解 

###### 3 完成任务 

###### 让Claude 在有限范围内交付 

###### 4 沉淀Context 

###### 把过程中学到的写回context 层 

###### 5 扩展Scope 

###### 基于积累的context 进入下一个任务 

---

## Context 架构：独立Repo 设计 

#### pwiz-ai 仓库结构 

###### pwiz-ai/ ← 独立 repo 

###### CLAUDE.md ← 地形图：环境 + 文档入口 

 skills/ 

###### debugging.md ← 强制 root cause 

###### version-control.md ← commit 规范 

###### skyline-development.md ← 项目导航 

###### docs/ ← 被 skills 引用的知识库 

###### mcp/ ← MCP server 集成 

###### 为什么独立Repo？ 

 Context 增长速度与代码不同。需跨所有分支和时间点 生效。放代码repo 里会被分支隔离。 

###### CLAUDE.md 只做地形图 

 环境设置+ 文档指引，不是专业知识本身。专业知识在 skills 和docs 里。 

###### Context = 工程产物 

 "Treat it like any other project artifact: version it, grow it, maintain it." 不是写一次就完事。 

---

## Skills 体系："Reference, Don't Embed" 

###### 核心原则Skill 指向中心知识库，不复制内容—轻量、可维护、单一信息源 

##### skyline-development 

 用途 项目全局导航，引导Claude 理解模块 关系和开发流程 

 效果 新会话启动时Claude 已知道代码结构 ，不需要从零探索 

##### debugging 

 用途 强制root cause analysis，杜绝"改一行 试一下"模式 

 硬性触发条件 

 "ALWAYS load when investigating bugs, failures, or unexpected behavior" 

##### version-control 

 用途 编码commit 和PR 规范，确保Claude 提交符合项目标准 

 效果 所有co-authored commit 自动遵循既定 格式 

---

## MCP 集成：让 Claude "看见" 基础设施 

 C# 

##### 截图Diff Server 

 2000+ 教程截图全自动复现 可重现率接近100% Diff-only 视图+ 像素变化放大 让Claude 直接"看到"UI 回归 

 Python 

##### 每日摘要Server 

 整合三个数据源： LabKey Server 关系型数据 团队邮件+ GitHub 代码及Release Tags 每日生成测试摘要邮件 

##### 效果 

 200,000+ 夜间测试的失败报告、异常日志、support threads 直接喂给Claude，不再需要人肉筛选。Brendan 每天早上收到Claude 生成的摘要 邮件，坐下来就能开始工作。 

---

## 实战成果 

 搁置功能复活 

 2 周 

##### Files View 面板 

 历时一年开发的功能，开发者离职后搁置 Claude Code 两周完成交付 所有final commits co-authored 

 停更模块重启 

 < 1 天 

##### 夜间测试管理 

 Java/LabKey 模块停更三年 LabKey 开发者先用CC 写setup 文档 Brendan 不到一天加了多年想要的功能 含CSS 布局（以前只能请设计师） 

 怀疑者转变 

 独立交付 

##### Mobilogram 面板 

 持怀疑态度的团队成员 独立用Claude Code 完成 离子迁移率数据可视化 

 "I am seeing almost everyone taking on fun new features that they might have felt too buried in other work to attempt." 

---

## 屎山治理的关键启示 

##### 1 Scope 隔离是前提 

 屎山不能一把梭。必须切片喂给Claude，每次一个contained project，逐步扩展。 

##### 2 Debugging Skill 必须硬约束 

 700K 行代码里盲改一行可能连锁爆炸。强制root cause analysis，杜绝"guess and test"。 

##### 3 Context 必须独立于代码分支 

 屎山常有多分支并行。认知基线不能被分支隔离，否则每个分支上Claude 是不同的"人"。 

##### 4 MCP 打通测试基础设施 

 让Claude 直接消费200K 夜间测试的结果，把人从"筛选失败报告"中解放出来。 

---

## 适用场景与总结 

###### 大规模Legacy Codebase （ 50 万行+） 

###### 高人员流动团队 （学术/ 外包/ 初创） 

###### 多长期分支并行维护 

###### 有测试基础设施但人力不足 

#### 关键前提 

 需要有人投入维护Context 层 

 不是"装上就能用"的银弹 

 渐进式推进，不期望一步到位 

 把Context 当工程产物对待 

 结论： 方法论本身不新，但在"最不适合AI 的场景"（700K C# + 17 年技术债+ 高流动团队）跑通了，给了这类项目可复制的信心。 



# 像带新人一样 

# 治理屎山代码 

## 一个 17 年屎山项目的Claude Code 实战 

###### 基于Anthropic 官方博客| 202604 28 

###### 700,000+ 行C# · 17 年维护· 200,000+ 夜间测试 

---

## 项目背景：Skyline 

#### 项目概况 

###### Skyline —开源蛋白质分析软件 

###### 华盛顿大学MacCoss Lab 

###### 用于血浆/组织蛋白检测与定量 

###### 生物标志物发现、疾病研究、药物 

###### 开发 

#### 规模指标 

###### 700,000+ 行C# 代码 

###### 200,000+ 自动化夜间测试 

###### 17 年 持续开发（ 2008 至今） 

###### 小团队维护，数十人次轮换 

#### 开发者 

###### Brendan MacLean 

###### 首席开发者，带队近 30 年 

###### Claude Developer Ambassador 

###### Claude for Open Source 计划成员 

---

## 屎山的核心痛点 

##### 知识随人流失 

###### 代码在、人走了、context 全丢。学生毕业、博后转岗，未 

###### 完成的工作永远搁置。 

##### 不可触碰区 

###### 某些模块因维护者离职停止更新三年。技术债只增不减。 

##### Onboarding 成本极高 

###### 新人面对700K 行代码无从下手，需要数月才能产出。每 

###### 次轮换重复投入。 

##### AI 工具初试失败 

###### Claude.ai 浏览器端每次从零开始，无法引用项目代码，改 

###### 动越多越吃力。 

---

## 核心方法论：把Claude 当新员工 

### 同一个Onboarding 问题 

### 不同类型的"开发者" 

###### 你不会让新人第一天就面对700K 行代码。你会给他一个有限 

###### 任务，带他走一遍，然后逐步扩展。 

###### Claude 也一样。 

 "I could introduce Claude through Claude Code to my large project as I would a trainee developer: by explaining enough to achieve a successful limited project and produce improved context for the next iteration." 

###### 1 限定Scope 

###### 找一个有限的、可描述的任务 

###### 2 提供Context 

###### 解释足够的背景让Claude 理解 

###### 3 完成任务 

###### 让Claude 在有限范围内交付 

###### 4 沉淀Context 

###### 把过程中学到的写回context 层 

###### 5 扩展Scope 

###### 基于积累的context 进入下一个任务 

---

## Context 架构：独立Repo 设计 

#### pwiz-ai 仓库结构 

###### pwiz-ai/ ← 独立 repo 

###### CLAUDE.md ← 地形图：环境 + 文档入口 

 skills/ 

###### debugging.md ← 强制 root cause 

###### version-control.md ← commit 规范 

###### skyline-development.md ← 项目导航 

###### docs/ ← 被 skills 引用的知识库 

###### mcp/ ← MCP server 集成 

###### 为什么独立Repo？ 

 Context 增长速度与代码不同。需跨所有分支和时间点 生效。放代码repo 里会被分支隔离。 

###### CLAUDE.md 只做地形图 

 环境设置+ 文档指引，不是专业知识本身。专业知识在 skills 和docs 里。 

###### Context = 工程产物 

 "Treat it like any other project artifact: version it, grow it, maintain it." 不是写一次就完事。 

---

## Skills 体系："Reference, Don't Embed" 

###### 核心原则Skill 指向中心知识库，不复制内容—轻量、可维护、单一信息源 

##### skyline-development 

 用途 项目全局导航，引导Claude 理解模块 关系和开发流程 

 效果 新会话启动时Claude 已知道代码结构 ，不需要从零探索 

##### debugging 

 用途 强制root cause analysis，杜绝"改一行 试一下"模式 

 硬性触发条件 

 "ALWAYS load when investigating bugs, failures, or unexpected behavior" 

##### version-control 

 用途 编码commit 和PR 规范，确保Claude 提交符合项目标准 

 效果 所有co-authored commit 自动遵循既定 格式 

---

## MCP 集成：让 Claude "看见" 基础设施 

 C# 

##### 截图Diff Server 

 2000+ 教程截图全自动复现 可重现率接近100% Diff-only 视图+ 像素变化放大 让Claude 直接"看到"UI 回归 

 Python 

##### 每日摘要Server 

 整合三个数据源： LabKey Server 关系型数据 团队邮件+ GitHub 代码及Release Tags 每日生成测试摘要邮件 

##### 效果 

 200,000+ 夜间测试的失败报告、异常日志、support threads 直接喂给Claude，不再需要人肉筛选。Brendan 每天早上收到Claude 生成的摘要 邮件，坐下来就能开始工作。 

---

## 实战成果 

 搁置功能复活 

 2 周 

##### Files View 面板 

 历时一年开发的功能，开发者离职后搁置 Claude Code 两周完成交付 所有final commits co-authored 

 停更模块重启 

 < 1 天 

##### 夜间测试管理 

 Java/LabKey 模块停更三年 LabKey 开发者先用CC 写setup 文档 Brendan 不到一天加了多年想要的功能 含CSS 布局（以前只能请设计师） 

 怀疑者转变 

 独立交付 

##### Mobilogram 面板 

 持怀疑态度的团队成员 独立用Claude Code 完成 离子迁移率数据可视化 

 "I am seeing almost everyone taking on fun new features that they might have felt too buried in other work to attempt." 

---

## 屎山治理的关键启示 

##### 1 Scope 隔离是前提 

 屎山不能一把梭。必须切片喂给Claude，每次一个contained project，逐步扩展。 

##### 2 Debugging Skill 必须硬约束 

 700K 行代码里盲改一行可能连锁爆炸。强制root cause analysis，杜绝"guess and test"。 

##### 3 Context 必须独立于代码分支 

 屎山常有多分支并行。认知基线不能被分支隔离，否则每个分支上Claude 是不同的"人"。 

##### 4 MCP 打通测试基础设施 

 让Claude 直接消费200K 夜间测试的结果，把人从"筛选失败报告"中解放出来。 

---

## 适用场景与总结 

###### 大规模Legacy Codebase （ 50 万行+） 

###### 高人员流动团队 （学术/ 外包/ 初创） 

###### 多长期分支并行维护 

###### 有测试基础设施但人力不足 

#### 关键前提 

 需要有人投入维护Context 层 

 不是"装上就能用"的银弹 

 渐进式推进，不期望一步到位 

 把Context 当工程产物对待 

 结论： 方法论本身不新，但在"最不适合AI 的场景"（700K C# + 17 年技术债+ 高流动团队）跑通了，给了这类项目可复制的信心。 

