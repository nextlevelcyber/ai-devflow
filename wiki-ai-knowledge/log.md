# Wiki Log

每条记录格式：`## [YYYY-MM-DD] {操作} | {标题}`
操作类型：ingest / query / lint

---

## [2026-01-10] ingest | LLM 基础原理
从 `sources/concepts/2026-01-10-llm-fundamentals.md` 创建 `pages/concepts/llm-fundamentals.md`。
涵盖：Transformer 架构、训练阶段（预训练/SFT/RLHF/DPO）、tokenization、推理机制（prefill/decode/KV Cache）、能力与局限。

## [2026-01-20] ingest | Prompt Engineering 实践指南
从 `sources/practices/2026-01-20-prompt-engineering.md` 创建 `pages/practices/prompt-engineering.md`。
涵盖：Zero-shot/Few-shot/CoT/Structured Output/ReAct，常见陷阱，测试原则。
更新 `pages/concepts/llm-fundamentals.md`：添加与 prompt-engineering 的关联链接。

## [2026-02-05] ingest | Agentic Coding 模式与工作流
从 `sources/practices/2026-02-05-agentic-coding.md` 创建 `pages/practices/agentic-coding.md`。
涵盖：Plan→Execute→Verify 工作流，文件所有权，Tool-Augmented/Supervisor-Worker/Critic-Agent 模式。
更新 `pages/practices/prompt-engineering.md`：添加 ReAct 与 agentic coding 的关联。

## [2026-02-15] ingest | AI Coding Harness Engineering
从 `sources/practices/2026-02-15-harness-engineering.md` 创建 `pages/practices/harness-engineering.md`。
涵盖：Claude Code 权限系统、Hook、MCP Server、Skill 系统、CLAUDE.md 设计、沙箱安全、可观测性。
更新 `pages/practices/agentic-coding.md`：添加与 harness-engineering 的关联链接。

## [2026-02-20] ingest | Obsidian + LLM 知识管理工作流
从 `sources/tools/2026-02-20-obsidian-knowledge-management.md` 和 `wiki-template/sources/decisions/2026-04-29-llm-wiki-origin.md` 创建 `pages/tools/obsidian-knowledge-management.md`。
涵盖：Vault 结构，Ingest/Query/Lint 操作流程，Web Clipper，Dataview/Templater，wiki 健康维护，sources/ 保护方案。

## [2026-03-01] ingest | 模型选型决策指南
从 `sources/decisions/2026-03-01-model-selection.md` 创建 `pages/decisions/model-selection.md`。
涵盖：决策框架、场景快查表、多模型路由策略、已执行决策（GPT-4o → Claude 3.7 迁移，DeepSeek-V3 批量 ingest）。

## [2026-03-10] ingest | AI Coding 工具链选型
从 `sources/decisions/2026-03-10-toolchain-selection.md` 创建 `pages/decisions/toolchain-selection.md`。
涵盖：Claude Code 为主力的决策理由、工具链集成方案、批准的 MCP Server 清单、未选方案说明。
更新 `pages/practices/harness-engineering.md`：添加与 toolchain-selection 的关联链接。

## [2026-04-28] ingest | Legacy Codebase Onboarding with Claude Code
从 `sources/practices/legacy-code-onboarding.md` 创建 `pages/practices/legacy-code-onboarding.md`。
涵盖：把 Claude 当新员工的方法论、独立 context repo 设计（pwiz-ai）、skill 体系（Reference Don't Embed）、MCP 打通测试基础设施、实战成果、屎山治理关键启示。
更新 `pages/practices/agentic-coding.md`：添加与 legacy-code-onboarding 的关联链接。
更新 `pages/practices/harness-engineering.md`：添加与 legacy-code-onboarding 的关联链接。

## [2026-04-28] ingest | Multi-Agent 对齐差距
从 `sources/practices/multi-agent-alignment-gap.md` 创建 `pages/practices/multi-agent-alignment-gap.md`。
涵盖：Anthropic ICLR 2026 实验设计与核心发现、代码与文档完全矛盾的典型案例、三个失败机制（Compartmentalization / Miscoordination / Helpfulness）、影响因素分析、企业实践建议。
更新 `pages/practices/agentic-coding.md`：添加 multi-agent 对齐风险的关联链接。

## [2026-04-30] ingest | Prompt Caching
从 `sources/concepts/prompt-caching-is-everything.md` 创建 `pages/concepts/prompt-caching.md`。
涵盖：cache 作为商业约束的因果链、prefix matching 机制、Claude Code 四层请求结构、五条反直觉设计原则（Tools 永不增删 / defer_loading / 不跨模型切换 / 动态信息走消息通道 / Cache-Safe Forking）、agent 开发 checklist。
更新 `pages/practices/agentic-coding.md`：添加与 prompt-caching 的关联链接。
更新 `pages/practices/harness-engineering.md`：添加与 prompt-caching 的关联链接。

## [2026-05-06] lint | 目录重构
重构分类目录：`architecture/` → `concepts/` + `practices/`，`business/` → `tools/`。
更新 index.md 和 log.md 中的所有路径引用。新增 wiki-ai-knowledge-schema.md。
