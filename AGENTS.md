# 个人 Skill 维护约定

- 使用 `$skill-creator` 新建或更新个人 skill 时，在本仓库的 `skills/<skill-name>/` 中维护源文件。已有 skill 直接编辑仓库中的对应目录。
- 新建并校验 skill 后，在 `~/.agents/skills/<skill-name>` 创建指向仓库内对应目录的软链接，使用目标目录的绝对路径。
- 验证安装路径确实是软链接、解析后指向预期的仓库目录，并且通过链接可以读取 `SKILL.md`。更新已有 skill 后，也检查现有链接仍然有效。
- 如果安装路径已是正确的软链接，直接复用。如果它指向其他位置或是实体目录，保留现有内容并说明冲突。

新增或更新任何 skill 后，在提交前从仓库根目录运行 `./scripts/check-skills`，修正报告的问题并确认检查通过。

## 第三方 Skill 更新

1. 从 `upstreams.json` 读取上游仓库、跟踪分支、skill 路径和当前导入的 commit。获取分支最新 commit，对比两个 commit 中的 skill 目录及适用的许可证声明。
2. 向用户展示当前和目标 commit，以及相关文件的新增、修改和删除。重点指出指令、脚本和许可证的变化。若无相关差异，报告检查结果并结束。若有差异，等待用户明确确认目标 commit 后再导入。
3. 用户确认后，从已确认的 commit 更新仓库中的 skill 副本，保留适用的许可证及版权声明，并同步更新 `upstreams.json` 中的 commit 记录。
4. 验证 `~/.agents/skills/<skill-name>` 仍是指向仓库内对应目录的软链接，且通过链接读取的 `SKILL.md` 与仓库副本一致。
