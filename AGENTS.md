# Repository Guidelines

## Project Structure & Module Organization

本仓库维护 AI 辅助开发流程的规范和模板。根目录 Markdown 文件是主要文档：`ai-coding-standard.md` 面向团队流程。`wiki-template/` 是可复制到业务项目的 wiki 初始模板，含 `wiki-schema.md`（LLM wiki 操作协议）、`index.md`、`log.md`，以及不可变 source 目录 `sources/{architecture,business,ops,decisions}/` 和 LLM 生成页面目录 `pages/`。`wiki-ai-knowledge/` 是 AI 应用领域知识库，含独立的 `wiki-ai-knowledge-schema.md`，分类为 `concepts/practices/tools/decisions/`。`.claude/settings.local.json` 属于本地工具状态，不应作为共享规范维护。

## Build, Test, and Development Commands

本仓库没有包管理器、构建流水线或应用运行时。日常维护使用轻量文档检查：

```bash
rg --files
```

列出仓库文件，确认模板目录结构完整。

```bash
rg "wiki/pages|wiki/sources" *.md wiki-template wiki-ai-knowledge
```

修改 schema 约定前，检查文档中的 wiki 路径引用。

```bash
cp -R wiki-template/ ../target-project/wiki/
```

从模板初始化项目 wiki；按实际项目路径调整目标目录。

```bash
claude /plugin list
```

按 `ai-coding-standard.md` 接入时，验证 Claude 插件是否已安装。

## Coding Style & Naming Conventions

Markdown 应使用清晰标题、短段落，以及带语言标识的 fenced code block，例如 `bash`。除非明确翻译整篇文档，否则保持原文档语言。source 文件名使用 kebab-case，并遵守日期命名格式：`wiki/sources/{category}/{YYYY-MM-DD}-{title}.md`。路径示例必须准确，分类名需与 `wiki-schema.md` 保持一致。

## Testing Guidelines

当前没有自动化测试。变更后需阅读渲染后的 Markdown，用 `rg` 检查内部路径，并确认 `wiki-template/` 中 `sources/` 与 `pages/` 的分类目录仍然匹配。修改 schema 时，手动走查 Ingest、Query、Lint 三类操作，确保 `index.md` 和 `log.md` 格式仍兼容。

## Commit & Pull Request Guidelines

当前工作区没有可用 Git 历史，因此提交信息建议使用简洁的 scope + imperative 形式，例如 `docs: clarify wiki ingest rules`。PR 应说明流程影响、列出变更的文档或模板，并标明已有项目 wiki 是否需要迁移。新增 skill 或 plugin 时，必须按 `ai-coding-standard.md` 的评审模板说明用途、是否与现有工具重叠，以及文件写入、网络访问、命令权限等副作用。

## Security & Configuration Tips

不要把密钥、机器专属路径或私有项目内容提交到模板中。`wiki/sources/` 是 source of truth：可以追加新 source，但除非经过明确 review，不要重写历史 source。
