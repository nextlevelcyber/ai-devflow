# Prompt Engineering 实践指南

## 核心原则

Prompt engineering 本质是**与模型的沟通设计**，不是魔法咒语。好的 prompt 做三件事：
1. 给模型足够的上下文（它不知道你的背景）
2. 明确说明期望的输出格式和质量标准
3. 减少歧义（模型遇到歧义会脑补，脑补结果不可控）

## 基础技术

### Zero-shot vs Few-shot

**Zero-shot**：直接描述任务，不给示例。适合简单、通用任务。
```
将以下英文翻译成中文：{text}
```

**Few-shot**：给 2-5 个输入-输出示例，让模型学习格式和风格。示例质量比数量重要。
```
输入：The product arrived damaged.
输出：产品到达时已损坏。

输入：Please process my refund request.
输出：请处理我的退款申请。

输入：{text}
输出：
```

**何时用 few-shot**：任务格式特殊、风格有要求、zero-shot 质量不稳定。

### Chain-of-Thought (CoT)

在 prompt 末尾加 "Let's think step by step" 或者给出推理步骤示例，强制模型在输出答案前先推理。对数学、逻辑、多步推理任务效果显著。

```
Q: Roger 有 5 个网球。他买了 2 罐网球，每罐 3 个。他现在有多少个网球？
A: Roger 开始有 5 个球。2 罐各 3 个，共 6 个。5 + 6 = 11 个。答案是 11。

Q: {your_question}
A: 让我们一步一步思考。
```

**注意**：CoT 增加 token 消耗，对简单任务没有收益，甚至可能引入错误推理。

### System Prompt vs User Prompt

**System prompt**：设定角色、约束、输出格式、行为准则。在对话开始前注入，对整个对话生效。
**User prompt**：具体的任务指令和内容。

好的 system prompt 结构：
```
你是一个 {角色}，专注于 {领域}。
{核心能力或知识}

约束：
- {约束1}
- {约束2}

输出格式：{格式要求}
```

### 角色设定（Role Prompting）

给模型设定具体角色能提升专业领域表现：
```
你是一位有 10 年经验的 Python 后端工程师，熟悉分布式系统和性能优化。
```

但不要过度依赖角色设定——模型没有"记忆"，角色只是影响输出风格，不能真正赋予它没有的知识。

## 进阶技术

### Structured Output

要求模型以 JSON 或特定格式输出，便于程序解析：
```
以 JSON 格式返回结果，schema：
{
  "sentiment": "positive|negative|neutral",
  "confidence": 0~1,
  "key_points": ["..."]
}
```

现代模型 API 通常支持 `response_format: {type: "json_object"}` 或 JSON Schema 约束，比在 prompt 中要求更可靠。

### Self-Consistency

同一问题生成多个答案，取多数或最优。适合推理类任务，用 temperature > 0 生成多样性。实现简单，但 token 消耗是单次的 N 倍。

### ReAct（Reasoning + Acting）

交替进行推理（Thought）和工具调用（Action），根据工具返回结果继续推理。这是 agentic 系统的核心范式。

```
Thought: 我需要查询当前的 ETH 价格
Action: search("ETH current price")
Observation: ETH 当前价格为 $3,200
Thought: 现在我可以计算用户的持仓价值了
Action: calculate(100 * 3200)
Observation: 320000
Answer: 您持有 100 ETH，当前价值约 $320,000
```

## 常见陷阱

**负向指令无效**："不要做 X" 的效果远不如 "做 Y"。`不要输出代码` → `只输出文字解释`。

**过长 prompt 的中间遗忘**：把最重要的指令放在开头或结尾，不要埋在中间。

**歧义词**：`简短` 对模型来说没有量化标准，改为 `不超过 3 句话`。

**隐含假设**：你以为显而易见的背景信息，模型未必知道。把关键上下文显式写出来。

**过度工程**：prompt 不是越长越好。冗余指令会稀释核心意图，有时反而降低质量。

## Prompt 测试原则

- 建立小的 eval 集（10-20 个典型用例），修改 prompt 后跑一遍，不要靠感觉判断
- 一次只改一个变量，否则不知道哪个改动起了作用
- 在不同模型上测试，prompt 对不同模型的迁移性差异很大
- 记录好用的 prompt 版本，用 git 管理

## 工具推荐

- **PromptFoo**：开源 prompt 测试框架，支持批量 eval 和多模型对比
- **Anthropic Workbench** / **OpenAI Playground**：快速实验 prompt
- **LangSmith**：LangChain 生态的 prompt 追踪和评估平台
