# 模型选型决策指南

## 决策框架

选模型不是选"最好的"，而是选**在约束条件下最合适的**。约束维度：

| 维度 | 关键问题 |
|------|----------|
| 任务类型 | 代码、推理、多模态、长文档、实时对话？ |
| 上下文需求 | 需要多少 context window？ |
| 延迟要求 | 交互式（<3s）还是批处理（可等待）？ |
| 成本预算 | 每 1M token 的输入/输出价格 |
| 部署方式 | 云 API、私有部署、本地运行？ |
| 数据合规 | 能否将数据发送给第三方 API？ |

## 主流模型横向对比（截至 2026 Q1）

### 旗舰模型

| 模型 | 厂商 | Context | 代码 | 推理 | 多模态 | 成本（输入/输出 per 1M） |
|------|------|---------|------|------|--------|------------------------|
| Claude 3.7 Sonnet | Anthropic | 200K | ★★★★★ | ★★★★★ | ★★★★☆ | $3 / $15 |
| GPT-4o | OpenAI | 128K | ★★★★★ | ★★★★☆ | ★★★★★ | $2.5 / $10 |
| o3 | OpenAI | 200K | ★★★★★ | ★★★★★ | ★★★★☆ | $10 / $40 |
| Gemini 2.0 Flash | Google | 1M | ★★★★☆ | ★★★★☆ | ★★★★★ | $0.1 / $0.4 |
| DeepSeek-V3 | DeepSeek | 64K | ★★★★★ | ★★★★☆ | ✗ | $0.27 / $1.1 |

### 轻量/快速模型

| 模型 | 用途 | 成本 |
|------|------|------|
| Claude Haiku 3.5 | 高频任务、流式输出 | $0.8 / $4 per 1M |
| GPT-4o-mini | 结构化输出、分类 | $0.15 / $0.6 per 1M |
| Gemini 2.0 Flash Lite | 超高并发、简单任务 | $0.075 / $0.3 per 1M |

### 开源/本地模型

| 模型 | 参数量 | 用途 | 备注 |
|------|--------|------|------|
| Llama 3.3 70B | 70B | 通用，质量接近闭源旗舰 | 需要 A100 级 GPU |
| Qwen2.5-Coder-32B | 32B | 代码专用 | 中英双语优秀 |
| DeepSeek-R1-Distill | 7B~70B | 推理任务 | 蒸馏版本性价比高 |
| Phi-4 | 14B | 消费级 GPU 可跑 | 数学和推理超出体积预期 |

## 典型场景推荐

### AI Coding Agent（首选）

**Claude 3.7 Sonnet** + 思维扩展（extended thinking）模式

理由：
- 代码质量和指令遵循是当前最优
- 200K context 够用于大多数中型项目
- 与 Claude Code harness 原生集成，工具调用稳定
- 思维扩展模式在复杂重构和 debug 上效果显著

备选：GPT-4o（如果需要多模态或 OpenAI 生态深度集成）

### 批量文档处理 / ingest

**Gemini 2.0 Flash** 或 **DeepSeek-V3**

理由：
- Gemini 的 1M context 可以一次处理整个代码库
- DeepSeek-V3 成本极低（约为 Claude 的 1/10），批量任务首选
- 质量满足 wiki ingest 需求（不需要旗舰级别）

### 数据合规敏感场景

**本地部署 Llama 3.3 70B** 或 **Qwen2.5**

理由：数据不出本地，满足金融、医疗、政府等合规要求。
要求：至少 2× A100 80GB 或等价算力。

### 实时对话 / 高并发 API

**Claude Haiku 3.5** 或 **GPT-4o-mini**

理由：延迟低、成本低、质量足够处理结构化任务（JSON 提取、分类、摘要）。

## 多模型策略

单一模型不能满足所有需求，成熟的 AI 应用通常使用路由策略：

```python
def route_to_model(task: Task) -> str:
    if task.requires_vision:
        return "gpt-4o"
    if task.context_tokens > 100_000:
        return "gemini-2.0-flash"
    if task.type == "reasoning" and task.complexity == "high":
        return "claude-3-7-sonnet"  # with extended thinking
    if task.type in ("classification", "extraction"):
        return "claude-haiku-3-5"
    return "claude-3-7-sonnet"  # default
```

**路由维度**：任务类型、输入长度、延迟要求、成本预算。

## 决策记录

**2026-03-01**：将团队 agentic coding 主力模型从 GPT-4o 迁移到 Claude 3.7 Sonnet。
- 原因：Claude Code 与 Claude 模型的工具调用集成更稳定，指令遵循质量在多组 eval 中胜出
- 代价：成本略高（约 1.5x），但 agent 任务减少了重试次数，综合成本持平
- 保留：GPT-4o 用于需要图像分析的任务

**2026-02-10**：批量 ingest 任务切换到 DeepSeek-V3。
- 原因：成本降低 90%，质量 eval 在 wiki ingest 场景中没有显著差异
- 注意：DeepSeek API 在中国大陆服务器，如有数据出境合规要求需重新评估
