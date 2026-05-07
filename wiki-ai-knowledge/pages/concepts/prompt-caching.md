---
title: Prompt Caching
category: concepts
tags: [prompt-caching, prefix-cache, claude-code, cost, architecture, agent-design]
updated: 2026-04-30
source_count: 1
sources:
  - sources/concepts/prompt-caching-is-everything.md
---

# Prompt Caching

基于 Anthropic · Thariq Shihipar (Claude Code Team) · 2026-04-30。

**核心论点**：Prompt caching 不是优化手段，是架构约束。Claude Code 每一个设计决策（工具定义、Plan Mode、compaction、模型选择）都服从于"不破坏前缀缓存"这一铁律。

## 为什么 Cache 是商业约束

Anthropic 内部对 cache hit rate 的态度：**跌破阈值 = 宣布 SEV（production incident）**。

因果链：Cache Miss → 全价重算 → API 成本暴涨 → Rate Limit 承压 → 订阅配额砍半 → 用户体验劣化 → 流失。

Cache hit rate 直接决定 Pro/Max 订阅能给多少配额，因此是可用性指标，不是成本指标。

## 核心机制：Prefix Matching

API 缓存从请求开头到每个 `cache_control` 断点之间的内容。**任何位置的任何变动 → 使其后的所有内容全部失效**。

一个字节的代价：system prompt 里放一个时间戳，就能让每一秒的请求全部 miss。

## Claude Code 的请求结构

```
1. Static System Prompt + Tools  ← GLOBALLY CACHED，跨所有用户共享
2. CLAUDE.md                     ← PROJECT CACHED，项目内共享
3. Session Context               ← SESSION CACHED，会话内共享
4. Conversation Messages         ← 每轮新增，动态增长
```

设计意图：最大化不同 session 之间的前缀共享。越稳定的内容越靠前。

## 五条反直觉设计原则

这些都是 Claude Code 团队踩坑后沉淀的反向原则：

### 01 Tools 永不中途增删

**直觉**：进入 Plan Mode 时移除写操作工具，权限最小化。  
**实际**：Tool set 变化 → cached prefix 变化 → 整个会话 cache 全部失效。

**Claude Code 做法**：所有工具始终在场，Plan Mode 本身是 `EnterPlanMode` / `ExitPlanMode` 两个 tool，用 tool call 建模状态转换。附加好处：模型可以自主进入 Plan Mode。

### 02 defer_loading 解决工具膨胀

**问题**：挂几十个 MCP 工具，全量加载 token 成本爆炸；中途删除破坏前缀稳定性。

**解法**：始终发送轻量 stub（仅 tool name + `defer_loading: true`），stub 顺序固定保证前缀稳定，模型通过 tool search 按需加载完整 schema。

### 03 不跨模型切换

**直觉**：简单问题切小模型（Haiku）省钱。  
**实际**：Cache 按模型分别保存。对话到 100K tokens 时切 Haiku，Haiku 需要为整个上下文冷启动重建 cache，总成本反而更高。

**正确做法**：留在当前模型，或开 Subagent（独立前缀链，主对话 cache 保持热）。Claude Code 的 Explore agents 用的就是这种方式。

### 04 动态信息走消息通道，不进 System Prompt

**直觉**：时间、文件变化 → 更新 system prompt。  
**实际**：prompt 变 = 整个前缀变 = cache 全丢。时间戳放 system prompt = 每秒全 miss。

**正确做法**：system prompt 保持不变作为锚点，动态信息塞入下一轮 user message 或 tool result。

### 05 Cache-Safe Forking（Compaction）

**直觉**：上下文窗口满了，开一个独立 API 调用做总结。  
**实际**：新 system prompt + 新工具集 → 前缀从第一个 token 就不同 → 全部 uncached。

**正确做法**：复用父对话的完整前缀（同 system prompt + 同 tools + 对话历史），API 视角 ≈ 父对话的下一轮，cache 命中，只有总结指令是新 token。

## Agent 开发者 Checklist

| 常见错误 | 正确做法 |
|---------|----------|
| 根据上下文动态增删工具 | 工具集固定，用消息/tool call 控制行为 |
| Compaction 用独立 prompt | 复用父对话完整前缀 |
| 简单问题切小模型 | 留在当前模型，或开 subagent |
| System prompt 放动态信息 | 动态信息塞 user message / tool result |
| 只监控 latency / error rate | 加入 cache hit rate 告警（SEV 级别） |
| Tool 定义顺序不固定 | 确保每次请求 tool 顺序完全一致 |

## 关联页面

- → [[harness-engineering]]：defer_loading、Plan Mode 实现、Hook 系统都受 cache 约束影响
- → [[agentic-coding]]：subagent forking、compaction 是 agentic 系统的 cache-safe 设计模式
- → [[llm-fundamentals]]：KV Cache 是推理侧的缓存机制，prompt caching 是 API 侧的前缀缓存，两者不同
