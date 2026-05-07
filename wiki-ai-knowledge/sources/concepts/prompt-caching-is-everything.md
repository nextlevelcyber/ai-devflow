 CLAUDE CODE · ENGINEERING LESSONS 

# Prompt Caching is Everything 

## Claude Code 的架构第一原则 

 Prompt caching 不是优化手段，是 Claude Code 的 架构约束 ——整个系统的每一个设计决策（工具定 义、Plan Mode、compaction、模型选择）都服从于"不破坏前缀缓存"这一条铁律。 

Source: Anthropic · Thariq Shihipar (Claude Code Team) · 2026-04-30 

---

##### Why It Matters — Cache Miss = 生产事故^02 

Anthropic 内部对 cache hit rate 的态度： **跌破阈值 = 宣布 SEV（production incident）** 。这不是"能省则省"的优 

化心态，是商业模型的硬约束。 

**因果链 · WHY IT MATTERS** 

 STEP 1 Cache Miss 任何前缀变动 → 失效 

#### → 

 STEP 2 

**全价重算** 

 每轮 API 成本大 幅增加 

#### → 

 STEP 3 Rate Limit 承压 

 订阅计划配额必 须砍半 

#### → 

 STEP 4 

**用户体验劣化** 

 Pro / Max 能跑的 轮次变少 

#### → 

 STEP 5 

**流失** 

 觉得 Claude "贵" → 弃用 

 结论： Cache hit rate 直接决定 Pro/Max 订阅能给多少配额。因此 Anthropic 对 cache miss 设告警、宣 SEV——把 它当可用性指标，而不是成本指标。 

---

##### 核心机制 · Prefix Matching^03 

**WORKING PRINCIPLE** 

### 从第一个 token 

### 开始逐字节匹配 

API 缓存所有 **从请求开头** 到每个 **cache_control** 

断点之间的内容。 

任何位置的任何变动 → 使其后的所有内容 **全部失** 

**效** 。 

 CACHED PREFIX 完全命中，大幅降低成本 

 BREAK 改动点 

 INVALIDATED 后续全量重算 

 TOKEN 0 → 请求末尾 → 

 设计第一优先级： 什么东⻄绝对不变——越稳定的内容越靠前。 

 一个字节的代价： system prompt 里一个时间戳，就能让每一秒的 请求全部 miss。 

---

##### Claude Code 的请求结构 · 静态前置，动态后置^04 

 1 

 Static System Prompt + Tools GLOBALLY CACHED · 跨所有用户共享 

 2 CLAUDE.md PROJECT CACHED · 项目内共享 

 3 Session Context SESSION CACHED · 会话内共享 

 4 Conversation Messages GROWS TURN BY TURN · 每轮新增 

 DESIGN INTENT 

##### 最大化不同 session 之间 

##### 的前缀共享 

 团队踩过的坑 

- System prompt 里放详细时间戳 

- To o l 定义顺序非确定性 shuffle 

- 动态修改 Agent tool 参数 

---

##### 5 Counter-Intuitive Design Decisions · 五条反直觉设计^05 

这些决策的共同点：直觉上看"更精简、更省"，但实际 **破坏了 cache 前缀稳定性** ，最终成本更高。Claude Code 

团队把每一条都踩过一遍，才沉淀出反向原则。 

## 01 

 Tools 永不中途增 删 用 tool call 建模状态转 换，而非改 tool set。 

 直觉：只给当前需要的 

## 02 

 defer_loading 代 替移除 发送 stub 占位，需要时 再加载 schema。 

 直觉：工具多就删掉 

## 03 

 不跨模型切换 简单问题留在当前模 型，或开 subagent。 

 直觉：切小模型省钱 

## 04 

 消息传递更新 动态信息塞 user message / tool result。 

 直觉：改 system prompt 

## 05 

 Cache-Safe Forking Compaction 复用父对话 的完整前缀。 

 直觉：独立总结调用 

---

##### 原则 01 · Tools 永不中途增删^06 

#### CASE Plan Mode 的设计——反直觉在哪？ 

 ✗ INTUITIVE APPROACH 

###### 进入 Plan Mode 时 

###### 移除写操作工具 

 只保留只读工具，似乎更安全、更符合权限最小化。 

- Tool set 物理变化 

- Cached prefix 里的 tool 定义段变了 

 代价： 整个会话的 cache 全部失效。上下文越⻓，重建成本越 高。 

 ✓ CLAUDE CODE WAY 

###### 所有工具始终在场 

###### 用 tool call 表达状态 

 Plan Mode 本身是 EnterPlanMode / ExitPlanMode 两 个 tool。 

- To o l 定义从不变化 

- System message 告知模型"当前在 Plan Mode" 

 附加好处： 模型可 自主 进入 Plan Mode——因为它就是个它能 调用的 tool，遇到硬问题会自己规划。 

---

##### 原则 02 · defer_loading 解决工具膨胀^07 

### 把 MCP 工具变成 "按需加载的 stub" 

Claude Code 可挂 **几十个 MCP 工具** ——全量放入每次请求 → token 成本爆炸；中途删除 → cache 全失效。这是个两难。 

 问题 · DILEMMA 全量加载工具 schema：太贵。 中途移除工具：破坏前缀稳定性。 

 解法 · DEFER_LOADING 

 始终发送 轻量 stub （仅 tool name + defer_loading: true ）。 Stub 顺序固定 → 前缀稳定 → cache 不破。 模型通过 tool search 按需加载完整 schema。 

 REQUEST LAYER · 始终存在的 stub 列表 

 github_create_issue STUB · deferred 

 slack_send_message STUB · deferred 

 postgres_query LOADED via tool search 

 jira_create_ticket STUB · deferred 

**↑ 顺序固定 · 前缀从不变化 · cache 持续命中 ↑** 

---

##### 原则 03 · 不跨模型切换^08 

#### Prompt Cache 与模型一一绑定 

Cache 按模型分别保存——切模型 = 为新模型重建整个上下文 cache。数学反直觉。 

 "如果你在 Opus 对话到 100k tokens 时想问个简单问题，切到 Haiku 反而 更贵 ——要为 Haiku 重建整个 prompt cache。" 

 ✗ NAIVE COST SWITCH 主对话直接切 Haiku 直觉：Haiku 单价更低 → 更便宜。 实际： 100k tokens 必须在 Haiku 上从零 encode，cache 冷启动 成本 > Opus 继续回答的成本。 

 Opus cache (hot) → 抛弃 Haiku cache (cold) → 全量重建 总成本反而更高 

 ✓ SUBAGENT FORK 开 Subagent 用 Haiku 由 Opus 准备 hand-off 消息 传给 subagent；主对话 cache 保持 热。 Claude Code 的 Explore agents 就是用这种方式——以 Haiku 运 行独立前缀链。 

 Opus cache (hot) → 保留 Subagent (Haiku) → 独立前缀 主对话返回后继续命中 

---

##### 原则 04 · 消息传递更新^09 

#### 动态信息不要进 System Prompt 

时间、文件、项目切换——直觉是 **更新 system prompt** 。但 prompt 变 = 整个前缀变 = cache 全丢。 

 ✗ TEMPTING APPROACH 修改 System Prompt 

 [SYSTEM] 你是 Claude Code... ... 当前时间：2026-05-06 14:23:17 

 每更新一次 → cached prefix 变化 → 后续消息全量重算。时间戳放 system prompt = 每秒全 miss。 

 ✓ CLAUDE CODE WAY 在下一轮 Message 中传递 

 [SYSTEM] 稳定内容不变 ... [USER] 下一条消息 <ctx> 文件已修改 </ctx> 

 前缀完全不变 → cache 持续命中，只有本轮消息是新 token。 

 核心转变： 不把 prompt 当"配置"更新，把它当 不可变的系统锚点 ——动态信息都走消息通道。 

---

##### 原则 05 · Cache-Safe Forking^10 

#### Compaction 必须"伪装成父对话的延续" 

上下文窗口满了需要总结。 **怎么写这个总结请求** 决定了这一步是全价重算还是几乎免费。 

 ✗ 独立 API 调用 新 system prompt + 无工具 "请总结以下对话..." 

 [SYSTEM] 你是总结助手... [NO TOOLS] [对话历史 ~100k] 

 结果： 前缀从第一个 token 就和父对话不同 → 全部 uncached → 对话越 ⻓代价越大。 

 ✓ CACHE-SAFE FORK 

 复用父对话的完整前缀 

 [SYSTEM] 同父对话 [TOOLS] 同父对话 [对话历史 ~100k] [USER] 请总结上述对话 

- API 视⻆ ≈ 父对话的下一轮 

- Cache 命中 → 只有指令是新 token 

 附加约束 · COMPACTION BUFFER 必须预留空间容纳 compact 指令 + 输出。Anthropic 已将 compaction 内 置到 API，开发者可直接使用。 

---

##### Agent 开发者 · 实操 Checklist^11 

#### 把 5 条原则落到具体行为 

构建 Agent 时把下表打印出来，每次架构评审过一遍。 

 常⻅错误 正确做法 影响 

 根据上下文动态增删工具 工具集固定，用消息 / tool call 控制行为 避免 cache 全失效 

 Compaction 用独立 prompt 复用父对话的完整前缀 避免全量重算 

 简单问题切小模型省钱 留在当前模型，或开 subagent 避免 cache 冷启动 

 System prompt 放动态信息 动态信息塞 user message / tool result 保持前缀不变 

 只监控 latency / error rate 加入 cache hit rate 告警 · SEV 级别 成本 & 可用性先行指标 

 To o l 定义顺序不固定 确保每次请求 tool 顺序完全一致 前缀稳定 

