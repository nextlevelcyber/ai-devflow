# LLM 基础原理

## 什么是 LLM

Large Language Model（大语言模型）是基于 Transformer 架构、在海量文本上预训练的神经网络。核心能力是**下一个 token 预测**：给定上下文，预测最可能出现的下一个词片段（token）。所有"理解"、"推理"、"生成"都是这个基础能力的涌现结果。

## Transformer 架构关键组件

**Self-Attention**：让模型在处理每个 token 时，能够关注序列中任意其他位置。注意力权重 = softmax(QKᵀ / √d_k) × V。这是 LLM 能够理解长距离依赖的根本原因。

**Context Window**：模型一次能"看到"的 token 数量上限。GPT-4 128K，Claude 3.5 200K，Gemini 1.5 Pro 1M。超出窗口的内容模型完全看不到，不是"记忆力差"，是物理限制。

**Temperature**：控制输出随机性的参数（0~2）。0 = 总是选概率最高的 token（确定性），1 = 按概率分布采样，>1 = 更随机。代码生成通常用 0~0.3，创意写作用 0.7~1.2。

**Top-p (nucleus sampling)**：只从概率累积达到 p 的最小 token 集合中采样，过滤掉长尾低概率选项。通常与 temperature 配合使用。

## 训练阶段

**预训练（Pre-training）**：在万亿级 token 上做下一 token 预测，学习语言规律、世界知识、推理模式。计算成本极高，GPT-4 级别约数千万美元。

**指令微调（Instruction Fine-tuning / SFT）**：在"指令-回答"对上继续训练，让模型学会遵循用户指令。这一步把"补全机器"变成"助手"。

**RLHF（Reinforcement Learning from Human Feedback）**：人类对输出打分，训练奖励模型，再用 PPO 等强化学习算法优化 LLM 向高分方向移动。让模型输出更符合人类偏好（有用、无害、诚实）。

**DPO（Direct Preference Optimization）**：RLHF 的简化替代，直接在偏好数据对上优化，不需要单独训练奖励模型。更稳定，计算更简单，当前主流。

## Tokenization

模型不处理字符或单词，处理的是 **token**。常用 BPE（Byte Pair Encoding）算法：
- 英文单词通常 1-2 个 token
- 中文每个字约 1-2 个 token
- 代码、数字的 tokenization 较碎，影响算术能力

实践影响：1000 个英文词约 750 token，计费和 context 限制都按 token 算。

## 推理阶段

**Prefill**：并行处理输入 prompt，生成 KV Cache（Key-Value 缓存），耗时主要取决于输入长度。

**Decode**：自回归逐 token 生成，每步都需要读取完整 KV Cache，吞吐量受内存带宽限制（不是算力）。这是为什么长输入+长输出很慢。

**KV Cache**：存储每一层 attention 的 K、V 矩阵，避免重复计算。显存占用与序列长度成正比，是长上下文的主要瓶颈。

## 常见模型系列

| 系列 | 厂商 | 特点 |
|------|------|------|
| GPT-4o / o3 | OpenAI | 多模态强，o 系列擅长复杂推理 |
| Claude 3.5 / 3.7 | Anthropic | 长上下文，代码和指令遵循优秀，安全对齐强 |
| Gemini 1.5 / 2.0 | Google | 原生多模态，1M context |
| Llama 3 / 4 | Meta | 开源，可本地部署，生态丰富 |
| Qwen 2.5 | Alibaba | 中英双语优秀，开源可商用 |
| DeepSeek-V3 / R1 | DeepSeek | 高性能低成本，R1 系列推理能力突出 |

## 能力与局限

**擅长**：文本生成、代码编写、摘要、翻译、问答、推理（带 CoT）、格式转换。

**局限**：
- **幻觉（Hallucination）**：以高置信度生成错误事实，无法自我察觉
- **知识截止**：训练数据有截止日期，不知道之后的事
- **数学计算**：复杂算术容易出错，应该调用代码解释器
- **长上下文遗忘**：超过一定长度后，中间内容的注意力权重下降（"lost in the middle"问题）
- **没有持久记忆**：每次对话独立，除非显式注入上下文

## 扩展阅读

- [Attention Is All You Need (2017)](https://arxiv.org/abs/1706.03762) — Transformer 原始论文
- [Language Models are Few-Shot Learners (GPT-3)](https://arxiv.org/abs/2005.14165) — 涌现能力的关键发现
- [Constitutional AI](https://arxiv.org/abs/2212.08073) — Claude 对齐方法
