# PatchTidy

**Check the change you are about to ship. Keep the fixes you can prove.**

PatchTidy is an MIT-licensed agent skill for reviewing AI-generated or human-written changes. It checks values and control flow, failure handling, performance and dependency boundaries. It works with the host agent's existing tools and your project's own checks. It has no required runtime service, API key or background process.

## Quick start · 快速上手

Extract the ZIP and copy the single `patchtidy` folder into a skill directory supported by your agent. For Codex, the final path can be `$CODEX_HOME/skills/patchtidy/SKILL.md`, or `~/.codex/skills/patchtidy/SKILL.md` when CODEX_HOME is unset. Keep the references beside it. Avoid installing a second copy if it is already discoverable. Start a fresh session to test discovery.

解压后复制整个 `patchtidy` 文件夹。若已由 Orca 链接，直接在新会话使用。它在收到相关请求时运行，不会安装提交钩子，也不会自行改动暂存区或向远端发布。宿主模型和项目本身的运行环境仍由你选择。

| Task · 用途 | Example · 可复制到对话里 |
| --- | --- |
| Pre-delivery cleanup | `$patchtidy 交付前检查本次改动。能复现就小步修复，保留新需求，给出修复前后的验证结果。` |
| Review only | `$patchtidy 只审暂存区，不改文件。指出会影响用户的回归和最小复现步骤。` |
| Reliability | `$patchtidy 检查这次重试改动。用本地替身模拟写入成功但响应超时，确认不会重复写入。` |
| Performance | `$patchtidy Check whether this diff repeats database calls. Compare operation counts and outputs. Only keep a measured improvement.` |
| Architecture | `$patchtidy Review the new import path. Trace any runtime cycle or violated layer rule. Leave unrelated modules alone.` |
| Offline demo | `$patchtidy 跑内置演示，再比较两种正确写法的性能。别碰我的项目。` |

## How to read the result · 怎么看结果

A useful finding ties a changed location to a valid trigger and an observable consequence. For a repair, look for the old failure, the revised result, a nearby case that must still work, and the checks actually run. No evidence means no speculative cleanup.

“检查通过”只覆盖实际执行的范围。旧问题、故意改变的行为、未验证的怀疑会分别处理。若只要求审查，就只给证据和建议。若允许修复，先验证一个小改动，再决定是否保留。覆盖面、运行耗时和代码质量没有合成总分。

The [sample review](references/walkthrough.md) uses synthetic orders in memory. SQLite is optional for ordinary projects. The [optional workload](references/workload.md) compares two correct alternatives without making claims about your production system. The sample is not a test of your repository.

## License

[MIT](LICENSE) · Copyright 2026 antares-ethan
