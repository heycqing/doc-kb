# doc-kb

文档型知识库的通用建库/核验/复用模板（"穷人版 RAG"）——不依赖向量数据库，靠文件系统读取 + 可见的交叉核验 + 幂等合并建库。同时覆盖两类场景：个人背景知识库（内置预设，直接可用）与任意非个人背景领域（项目决策记录、产品规格、竞品资料等，先定义字段 schema）。完整方法论见 [SKILL.md](SKILL.md)。

## 支持的工具

本 skill 遵循开放的 [Agent Skills 规范](https://agentskills.io/specification)（YAML frontmatter + Markdown 正文 + `references/` 按需加载），不是 Claude 专属格式，**文件本身不用为不同工具改内容**。已知原生支持加载这套格式的工具包括 Claude Code、OpenAI Codex、Gemini CLI、Cursor、GitHub Copilot / VS Code 等，完整名单见 [agentskills.io/clients](https://agentskills.io/clients)。不同工具之间的区别只在于"去哪个目录下找 skill"，见下方安装说明。

## 安装

先克隆本仓库：

```bash
git clone https://github.com/heycqing/doc-kb.git
cd doc-kb
```

### Claude Code

```bash
# 用户级，任意项目可用
ln -s "$(pwd)" ~/.claude/skills/doc-kb
# 或项目级，只在某个项目里生效
ln -s "$(pwd)" <项目路径>/.claude/skills/doc-kb
```

### OpenAI Codex

```bash
# 用户级，任意项目可用
ln -s "$(pwd)" ~/.agents/skills/doc-kb
# 或仓库级，只在某个仓库里生效
ln -s "$(pwd)" <仓库根目录>/.agents/skills/doc-kb
```

Codex 支持显式调用（对话里 `$doc-kb` 或直接提及）和隐式匹配（根据 `description` 自动触发）两种方式，SKILL.md 里的触发词已经写进 description 字段，两种调用都能命中。

### 其他工具（Gemini CLI / Cursor / GitHub Copilot 等）

把整个仓库目录放进对应工具要求的 skills 路径即可，格式通用；具体路径见 [agentskills.io/clients](https://agentskills.io/clients) 里该工具条目下的 Setup instructions。

## 使用

对着已加载本 skill 的工具说："建一个XX知识库""整理XX资料库""帮我核验这些文档里的XX信息""整理/更新我的背景资料""根据这个知识库写XX"。完整触发条件见 SKILL.md 的 `description` 字段。

## 数据存放位置

doc-kb 本体不存放任何数据——知识库文件永远落在你使用它的项目里，由你在首次 setup 时和 Agent 一起确认路径。这一点在 Claude Code、Codex 或其他任何工具下行为一致，不因加载它的工具不同而变化；本仓库里也不会出现任何真实的知识库数据文件。

## License

[MIT](LICENSE)
