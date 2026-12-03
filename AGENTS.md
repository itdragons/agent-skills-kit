# 个人 Skill 维护约定

- 使用 `$skill-creator` 新建或更新个人 skill 时，在本仓库的 `skills/<skill-name>/` 中维护源文件。已有 skill 直接编辑仓库中的对应目录。
- 新建并校验 skill 后，在 `~/.agents/skills/<skill-name>` 创建指向仓库内对应目录的软链接，使用目标目录的绝对路径。
- 验证安装路径确实是软链接、解析后指向预期的仓库目录，并且通过链接可以读取 `SKILL.md`。更新已有 skill 后，也检查现有链接仍然有效。
- 如果安装路径已是正确的软链接，直接复用。如果它指向其他位置或是实体目录，保留现有内容并说明冲突。

新增或更新任何 skill 后，在提交前从仓库根目录运行 `./scripts/check-skills`，修正报告的问题并确认检查通过。

## 安装 Skill 到 Codex 或 Antigravity

使用绝对路径创建软链接，按使用范围选择安装位置：

- 仅在单个项目使用时，将该项目的 `.agents/skills/<skill-name>` 链接到仓库中的 skill 目录。两个平台都读取该路径。
- 全局安装时，将 [`~/.agents/skills/<skill-name>`](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills) 链接到仓库中的 skill 目录。需要在 Antigravity 使用时，再将 [`~/.gemini/config/skills/<skill-name>`](https://antigravity.google/docs/skills) 链接到 `~/.agents/skills/<skill-name>`。

按上面的维护约定复用正确链接、保留并报告冲突，验证安装路径最终指向预期的仓库目录且能读取 `SKILL.md`。

## 第三方 Skill 更新

1. 运行 `./scripts/check-upstreams`，检查来源记录、上游分支最新 commit，以及 skill 和许可证差异。
2. 向用户展示当前和目标 commit，以及相关文件的新增、修改和删除。重点指出指令、脚本和许可证的变化。若无相关差异，报告检查结果并结束。若有差异，等待用户明确确认目标 commit 后再导入。
3. 用户确认后，运行 `./scripts/update-upstream <skill-name> <confirmed-full-commit>`。使用用户确认的完整 commit。脚本保留许可证和版权声明，并更新 `upstreams.json` 中的 commit 记录。
4. 确认脚本已验证 `~/.agents/skills/<skill-name>` 的软链接，并通过 `./scripts/check-skills`，再提交更新。
