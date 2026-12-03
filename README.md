# 个人 Agent Skills

在这里维护可跨项目复用的个人 skill。

| Skill | 用途 |
| --- | --- |
| [`confirm-before-action`](skills/confirm-before-action/SKILL.md) | 动手前复述目标、卡点、计划和假设，等用户确认后再执行。 |
| [`find-skills`](skills/find-skills/SKILL.md) | 用 `$find-skills` 查找和评估可以安装的第三方 skill。 |
| [`karpathy-guidelines`](skills/karpathy-guidelines/SKILL.md) | 编写、审查或重构代码时，明确假设、简化方案、控制改动范围，并设定可验证的目标。 |

## 本机使用

将已有的本机安装目录迁移到仓库后，从仓库根目录创建软链接。

```bash
ln -s "$PWD/skills/confirm-before-action" "$HOME/.agents/skills/confirm-before-action"
```

在需求前加上 `$confirm-before-action` 即可调用。修改 skill 时直接编辑仓库里的 `SKILL.md`，用实际任务验证行为，再提交变更。
