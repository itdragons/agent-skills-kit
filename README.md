# 个人 Agent Skills

在这里维护可跨项目复用的个人 skill。

| Skill | 用途 | 作者 / 来源 |
| --- | --- | --- |
| [`confirm-before-action`](skills/confirm-before-action/SKILL.md) | 动手前复述目标、卡点、计划和假设，等用户确认后再执行。 | [itdragons](https://github.com/itdragons/agent-skills-kit) |
| [`grill-me`](skills/grill-me/SKILL.md) | 手动启动 grilling 访谈，逐轮澄清方案和设计决策。 | [Matt Pocock](https://github.com/mattpocock/skills) |
| [`grill-with-docs`](skills/grill-with-docs/SKILL.md) | 手动启动 grilling 访谈并同步进行领域建模，实时沉淀术语表和 ADR。 |  |
| [`grilling`](skills/grilling/SKILL.md) | 通过分轮提问检验方案，理清决策依赖并给出建议。 |  |
| [`domain-modeling`](skills/domain-modeling/SKILL.md) | 在设计过程中统一领域术语、挑战边界场景并维护 `GLOSSARY.md` 与 ADR。 |  |
| [`handoff`](skills/handoff/SKILL.md) | 将当前会话整理成交接文档，供新会话继续工作。 |  |
| [`teach`](skills/teach/SKILL.md) | 在工作区维护跨会话的学习目标、资料和学习记录。 |  |
| [`to-questionnaire`](skills/to-questionnaire/SKILL.md) | 将需要向他人确认的问题整理成 Markdown 问卷。 |  |
| [`wait-what`](skills/wait-what/SKILL.md) | 补充背景，并用简明措辞和项目术语重讲上一条回复。 |  |
| [`writing-for-agents`](skills/writing-for-agents/SKILL.md) | 编写和改进面向 Agent 的 skill 与项目指令文档。 |  |
| [`karpathy-guidelines`](skills/karpathy-guidelines/SKILL.md) | 编写、审查或重构代码时，明确假设、简化方案、控制改动范围，并设定可验证的目标。 | [Multica](https://github.com/multica-ai/andrej-karpathy-skills) |
| [`find-skills`](skills/find-skills/SKILL.md) | 用 `$find-skills` 查找和评估可以安装的第三方 skill。 | [Vercel Labs](https://github.com/vercel-labs/skills) |
| [`code-tour`](skills/code-tour/SKILL.md) | 按执行路径和关键节点生成代码导览，梳理具体模块实现。 | [Everything Claude Code](https://github.com/affaan-m/ecc) |
| [`codebase-onboarding`](skills/codebase-onboarding/SKILL.md) | 分析陌生代码库，生成架构地图、核心入口和规范指南。 |  |
| [`prompt-engineering-patterns`](skills/prompt-engineering-patterns/SKILL.md) | 掌握高级提示词工程模式，包括 System Prompt 设计、思维链、Few-shot 与结构化输出。 | [wshobson/agents](https://github.com/wshobson/agents) |
| [`ponytail`](skills/ponytail/SKILL.md) | 在编写、修复或审查代码时优先复用现有能力，用最小改动完整解决问题。 | [Dietrich Gebert](https://github.com/DietrichGebert/ponytail) |

## 本机使用

在仓库根目录运行以下命令，将仓库中的 skill 批量链接到 `~/.agents/skills`。脚本使用 POSIX sh。

```bash
./scripts/link-skills
```

脚本会复用正确的软链接。遇到同名目录、文件或指向其他位置的链接时，会报告冲突并保留该路径，同时继续处理其余 skill。有冲突时退出状态为非零。

在需求前加上 skill 名即可调用，例如 `$confirm-before-action`。修改 skill 时直接编辑仓库中的 `SKILL.md`。

## 仓库校验

在仓库根目录运行以下命令。脚本使用 Ruby 自带的 YAML 和 JSON 库。

```bash
./scripts/check-skills
```

脚本检查 skill 的 YAML frontmatter、README 表格和 `upstreams.json` 中的目录对应关系。

## 检查第三方 skill 更新

在仓库根目录运行以下命令。脚本需要 Ruby、Git 和上游仓库的访问权限。

```bash
./scripts/check-upstreams
```

脚本读取 `upstreams.json`，展示记录的 commit、上游分支最新 commit，以及 skill 目录和许可证的相关差异。检查在临时目录进行，不会导入文件或修改来源记录。发现差异后，按 AGENTS.md 的流程确认目标 commit 再导入。

确认差异后，用 skill 名和已确认的完整 commit 导入：

```bash
./scripts/update-upstream <skill-name> <confirmed-full-commit>
```

脚本要求该 skill 和来源记录没有本地改动，且已有正确的本机软链接。导入会保留许可证和版权声明，更新 `upstreams.json`，验证软链接并运行 `./scripts/check-skills`。验证失败时恢复原副本和来源记录。
