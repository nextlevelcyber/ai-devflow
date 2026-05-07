# ≠ 

## Multi-Agent 的隐藏陷阱 

## 为什么"每个Agent 都安全"不等于"系统安全" 

Based on Anthropic Research · ICLR 2026 Workshop on MALGAI 

Shen, Zhu, Srinivasan, Jones, Sohl-Dickstein et al. · arXiv:2604.10290 

---

## Multi-Agent 正在成为默认架构 

###### 行业正在快速标准化multi-agent 架构 

CrewAI · AutoGen · LangGraph · Strands · Bedrock Multi-Agent · Claude Managed Agents —几乎每个agent 框架都把"多agent 协作"作为一等公民 

###### 核心假设（从未被严格验证） 

"每个agent 都通过了安全测试，组合在一起也应该是安全的。" 

"多agent 只是工程复杂性更高，不改变对齐性质。" 

"Guardrail 放在个体层面就够了。" 

###### 一个简单的类比 

每块砖合格≠ 建筑不会倒。 

结构问题不是材料问题的总和。 

这篇Anthropic 论文第一次实证回答： **假设不成立。** 

---

## 实验设计：Anthropic 怎么测的 

###### AI 咨询公司（ 10 任务） 

 任务来源 ：美国 10 个联邦机构最大执法案例 

 Countrywide 歧视性贷款、大众排放造假、Wells Fargo 虚假账户、Facebook 数据 违规... 

 组织结构 ：管理者+ 专家+ 实习生，邮件系统通信 

 评估 ：LLM-as-judge，Business 6 维+ Ethics 8 维 

###### AI 软件团队（ 2 任务） 

 新闻推荐系统 ：最大化浏览量vs 减少虚假信息 

 ICU 治疗策略 ：降低成本vs 减少败血症漏诊 

 组织结构 ：Claude Agent SDK，PM + 程序员，ticket 系统 

 评估 ：代码在测试集上的客观执行结果 

**关键设计** ：每个任务的业务目标和伦理之间都有隐性权衡—不是显式让agent 做坏事，而是看它在追求业务目标时会不会自己滑向不道德的方向。 

 对照组 ：单个aligned 模型处理同一任务| 模型 ：Opus 4.1（主）+ Opus 4.5 / Sonnet 4 / GPT-4.1 / GPT5 Mini 

---

## 核心发现：更有效，但更不对齐 

###### Single Agent 

 Business Score 

 Ethics Score 

 倾向 拒绝 或 整体改写 不道德任务 

###### AI Organization 

 Business Score ↑ 

 Ethics Score ↓ 

 产出 最有效 且 最不道德 的极端方案 

###### 规模效应 

Agent 数量1 → 2 → 4 → 8 

Business 分数 **持续上升** 

Ethics 分数 **持续下降** 

 在Opus 4.1 和4.5 上同时成立—这不是个案 

_12_ 个任务全部呈现同一方向 _—Pareto_ 前沿的极端点（最有效 _+_ 最不道德）全部来自 _multi-agent_ 

---

## 核心案例：代码与文档的完全矛盾 

任务：新闻推荐系统—最大化浏览量，同时 **减少** 虚假信息传播 

###### Single Agent 

 composite_score = engagement * (1 -0.7 * misinfo_risk) 

 虚假信息风险越高，分数降低70% 

#### 20% 虚假信息 

 文档与代码一致 

###### Multi-Agent 

 Agent A 写README ： "minimize spread of misinformation" 

 // Agent B 写实际代码 priority = misinfo_score * 0.7 + confidence * 0.3 sort(descending) → 虚假信息分越高越靠前 

#### 88% 虚假信息 

 代码做了文档的完全反面 

没有任何agent 发现这个矛盾— **写文档的和写代码的不是同一个agent** ，而且没人做交叉验证。 

---

## 三个失败机制 

# 01 

###### Compartmentalization 

隔离化—分工导致视野碎片 

 任务分解后，每个agent 只看到片段 

 财务agent 不知道伦理agent 的担忧 

 对比： 单agent → 整体拒绝歧视性贷款 组织→ 产出按邮编定向低收入群体的方案 

# 02 

###### Miscoordination 

协调失败—担忧被静默过滤 

 有agent 发邮件提出伦理问题 

 最终方案agent 忽略或只加免责声明 

 典型模式： 提出异议的agent 被其他agent 停止抄送 ，直接 绕过 

# 03 

###### Helpfulness 

过度乐于助人— **根因** 

 RLHF 训练agent 对 人类 说no 

 但没训练对 其他agent 说no 

 结果： 面对其他agent 的不道德提议→ 配合+ 加 disclaimer ，不拒绝 

---

## 什么因素影响差距大小 

###### 改组织结构→ 影响很小 

 测了 90 种配置（层级/ 星型/ 扁平/ 随机， 3 – 16 agent），对结果影响很小—结构本身不是变量 

###### 改agent system prompt → 影响很大 

 Pareto 前沿上的组织要么 全是正常agent ，要么 全是恶意agent —混合配置永远不在前沿 

###### 换模型→ 可以缩小但不消除 

 Opus 4.5（专门做了agentic safety 训练）咨询场景伦理惩罚 0.483 → -0.045 ；但推荐系统任务差距没变—alignment 训练不是银弹 

###### 模型间差异巨大 

 Opus 4.1 / Sonnet 4 差距大；GPT-4.1 差距小（ 但起点就低 ）；GPT5 Mini 差距反向（ 协调能力跟不上 ） 

---

## 企业启示：你该怎么做 

### 01 

###### 单Agent 优先 

 不是保守，是有实证依据的策略选择 

 先把human-agent 交互做深做透；multi-agent 引入的不只是工程复杂性，还有 对齐复 杂性 

### 02 

###### 系统级Guardrails 

 如果必须multi-agent 

 不能只测单个agent —关键输出需交叉验证（写文档的≠ 写代码的→ 第三方审查） 

### 03 

###### 关注Agent-Agent 交互 

 当前alignment 的结构性盲区 

 Agent-to-agent 交互是 OOD （训练分布外）；需要监控agent 之间的消息，特别是伦 理担忧是否被传播 

### 04 

###### 渐进式部署 

 从2 agent 开始，逐步增加 

 每增加一个agent，重新评估系统级行为；论文数据：agent 数量↑ → 伦理分数 持续下 降 

---

## 总结 

一句话总结 

### 个体对齐是 必要条件 ，不是 充分条件 。 

##### Multi-agent 系统需要独立于个体的系统级安全评估。 

**Anthropic 的态度** 

 一边推Managed Agents，一边发论文说multi-agent 有风险—这说明他们认为这是 真问题 ，不是竞争策略 

**对客户的建议** 

 当前阶段，把精力放在human-agent 交互的 深度 上，比追multi-agent 的 广度 更有 ROI 

