# PatchTidy

[中文](README.zh-CN.md) · [Interactive demo](https://antares-ethan.github.io/patchtidy/) · [Download v0.1.0](https://github.com/antares-ethan/patchtidy/releases/tag/v0.1.0) · [MIT](LICENSE)

**Your tests passed. Which version did they run?**

A developer fixes a date filter locally but forgets to stage the last edit. Both tests pass on disk. One fails on the code about to be committed.

<p align="center">
  <a href="https://antares-ethan.github.io/patchtidy/"><img src="docs/patchtidy.gif" width="390" alt="The same two tests on HEAD, the staged version and the working tree. Only the staged version includes an extra day." /></a>
</p>

[Step through the three snapshots →](https://antares-ethan.github.io/patchtidy/) The demo replays a synthetic Git case. It has no access to your repository.

PatchTidy is an **Agent Skill for reviewing a specific change before handoff**. It guides your coding agent to reproduce a problem, check what the change is supposed to preserve, and make a small repair when you ask. A review can end with zero edits.

## Install

With the [Skills CLI](https://github.com/vercel-labs/skills), run this from your project and choose your agent.

```sh
npx skills add antares-ethan/patchtidy --skill patchtidy
```

For a fixed version, download [patchtidy-0.1.0.zip](https://github.com/antares-ethan/patchtidy/releases/download/v0.1.0/patchtidy-0.1.0.zip) and [SHA256SUMS](https://github.com/antares-ethan/patchtidy/releases/download/v0.1.0/SHA256SUMS). Verify the ZIP, extract it, and copy the entire `patchtidy/` folder into your agent’s skills directory. For Codex, use `$CODEX_HOME/skills/` or the default `~/.codex/skills/`. Start a new session.

## Use it

**Review the exact staged snapshot.**

```text
$patchtidy Review only what is staged. Do not edit files. For each regression, show the input and the result.
```

**Repair a patch before handoff.**

```text
$patchtidy Check my current changes. Keep the new behavior. Fix only issues you can reproduce and verify. Show the before and after checks.
```

**Try it without a repository.**

```text
$patchtidy Run the built-in disappearing orders example in memory. Leave my project untouched.
```

## What earns a change?

| Question | Evidence to look for |
| --- | --- |
| Did a valid input change meaning? | With a limit of zero the new code sends three items. A missing limit should still default to three. |
| Does the failure path release what it acquired? | Force a write to fail. Check the release count and the exception seen by the caller. |
| Is a batch repeating work? | Count reads and audit calls for the same inputs. Verify order, duplicates, missing values and side effects. |
| Did a dependency cross a boundary? | Trace the live import path from a background worker to a UI module. Check the project’s rule and the consumer’s output. |

The [worked examples](EXAMPLES.md) show a staged-only regression, a SQL fix, and a performance check that counts operations. These are controlled examples. They do not measure how often a model will find bugs in other projects.

## Scope and trust

- Give the agent a diff, a branch comparison, staged changes or an explicit task. It should separate new regressions from intended behavior, old defects and unverified suspicions.
- Review stays read-only. A repair request permits narrow local edits. The skill itself grants no permission to stage, commit, push, install dependencies or change services.
- A skipped test stays unverified. For a repair, look for a failing example before the edit, the same check afterward, and a neighboring case that still works.
- The package contains instructions and references. It installs no Git hook, background process or hosted service. Your agent’s permissions, model settings and project toolchain still apply.

Read the [skill](skills/patchtidy/SKILL.md), [scope guide](skills/patchtidy/references/scope.md) and [checks](skills/patchtidy/references/checks.md). To report a problem, include a minimal synthetic diff, the expected behavior and the observed result. Omit private source and credentials.
