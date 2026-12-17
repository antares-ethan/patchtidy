# PatchTidy

[English](README.md) · [交互演示](https://antares-ethan.github.io/patchtidy/#zh) · [下载 v0.1.0](https://github.com/antares-ethan/patchtidy/releases/tag/v0.1.0) · [MIT 许可](LICENSE)

**测试都过了，准备提交的那份代码也过了吗？**

你在编辑器里修好了日期筛选，却漏掉了最后一次暂存。工作区的两项测试都通过，真正要提交的版本却会多排一天。

<p align="center">
  <a href="https://antares-ethan.github.io/patchtidy/#zh"><img src="docs/patchtidy.gif" width="390" alt="对照 HEAD、暂存区和工作区，只有暂存版本多排了结束日" /></a>
</p>

[切换三个版本，看看哪一行出了问题 →](https://antares-ethan.github.io/patchtidy/#zh) 这个页面回放一组合成 Git 用例，不读取你的仓库。

PatchTidy 是一个供编程助手使用的 **交付前代码检查 Skill**。它聚焦本次改动，先复现错误，再确认哪些行为必须保留。你允许修改且有办法验证时，才逐项做小修复。

## 安装

在项目目录执行下面的命令，再选择要使用的编程助手。

```sh
npx skills add antares-ethan/patchtidy --skill patchtidy
```

需要固定版本时，下载 [patchtidy-0.1.0.zip](https://github.com/antares-ethan/patchtidy/releases/download/v0.1.0/patchtidy-0.1.0.zip) 和 [SHA256SUMS](https://github.com/antares-ethan/patchtidy/releases/download/v0.1.0/SHA256SUMS)。校验 ZIP 后解压，将整个 `patchtidy/` 文件夹放进助手的技能目录。Codex 可用 `$CODEX_HOME/skills/`，默认目录为 `~/.codex/skills/`。安装后新开会话。

## 试一试

**只审查要提交的内容**

```text
$patchtidy 只审暂存区，不改文件。列出本次引入的问题、最小复现输入和实际结果。
```

**交付前小步修复**

```text
$patchtidy 检查本次改动，保留新需求。只修能复现并验证的问题，给出修复前后的检查结果。
```

**不碰项目，先跑内置样例**

```text
$patchtidy 在内存里跑一遍订单消失的例子，给出最小修复和复测结果。别动我的项目。
```

## 什么问题值得动手修？

| 方向 | 怎么验证 |
| --- | --- |
| 代码细节 | 限额为零却送出三件。修好后还要确认省略限额时仍默认三件。 |
| 稳定性 | 模拟写入失败，检查资源是否只释放一次，原异常能否传给调用方。 |
| 性能 | 对同一批输入计数，核对读取次数、逐项审计、顺序、重复值与缺失值。 |
| 架构 | 顺着实际导入路径，检查后台任务是否违反了项目禁止依赖界面层的约定，再验证业务结果。 |

[复现记录](EXAMPLES.md) 包含暂存区回归、跨店退款漏单和批处理重复读取。数据来自合成项目，只说明这些用例的行为。

## 使用边界

- 明确指定要检查的改动。新引入的问题、刻意变更、已有缺陷和缺少证据的疑点分开说明。
- 只要求审查时不改文件。允许修复时，只做能验证的本地改动。Skill 本身不授予暂存、提交、推送、安装依赖或修改服务的权限。
- 跳过的测试记为未验证。修复时要用同一输入对照修复前后，并检查一项原本正确的相邻行为。
- 安装包只含指令和参考资料，无 Git 钩子、常驻进程或独立服务。实际执行仍受所用模型、助手权限和项目工具链影响。

可直接查看 [Skill 正文](skills/patchtidy/SKILL.md)、[检查范围](skills/patchtidy/references/scope.md) 和 [验证方法](skills/patchtidy/references/checks.md)。反馈时请用最小合成示例描述预期和实际结果，避免贴出私有代码或凭据。
