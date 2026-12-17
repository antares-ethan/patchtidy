# Identify the exact change

The task may name a patch, a branch, the index, a path, or only the edits made in this conversation. The named scope wins. State the comparison in a sentence. A dirty tree is evidence of edits, not evidence that every edit belongs to this task.

## Inspect without changing the checkout

Use these examples with Git when suitable. Respect repository policies and local tooling. Run in the intended repository. Add `--` and the selected literal paths to limit a comparison. For unusual filenames, use argument arrays, `--literal-pathspecs` and NUL-delimited name lists. Avoid interpreting paths as shell code.

| User target | Relevant view | Trap |
| --- | --- | --- |
| Current edits | `git --no-optional-locks status --short --untracked-files=all`, then `git diff --no-ext-diff --no-textconv --cached --` and `git diff --no-ext-diff --no-textconv --` | The first diff is HEAD to index and the second index to worktree. They may cancel. |
| Result on disk | `git diff --no-ext-diff --no-textconv HEAD --` plus relevant untracked files | The net tracked diff alone misses new files and partial staging. |
| Staged only | `git diff --no-ext-diff --no-textconv --cached --` | Tests run in the working tree may include an unstaged repair or a different test. |
| Branch or PR | Resolve the intended base and head to local commits. Compare with `git diff --no-ext-diff --no-textconv BASE...TIP --` for changes since the common ancestor. | A two-endpoint comparison answers a different question. A committed diff excludes local edits. |
| Supplied patch or snippet | Use the provided hunks and contract. Ask for the missing caller only if it changes the verdict. | Do not assume a partial patch describes all call sites or a green build. |

- No first commit yet? Inspect the index against the empty tree using the cached diff with no commit argument, plus the relevant local edits. When Git is unavailable use a supplied snapshot, patch, or clearly identified before/after pair. With only a candidate and a stated contract you can show a violation, but attribution may remain unknown.
- For new or renamed files check the actual path, provenance, and callers. Do not follow symlinks outside the target. Do not open secrets, traverse ignored trees, or rewrite generated output. Locate the generator or call out the gap. Treat binary objects and submodule pointers as boundaries.
- If the requested version is not what is on disk, use an isolated, disposable copy of the exact inputs when feasible. Verify dependencies and relevant test data match. Otherwise review the appropriate diff and label runtime checks as unavailable for that version. Do not mutate the index to make a test convenient.
- A staged-only request never silently becomes a working-tree repair. If that file also has unstaged edits, leave both layers intact. Provide a proposed hunk or use a separate safe copy. Even an explicitly authorized working-tree fix does not change what is staged.
- In a live workspace, retain the incoming hunk contents for surgical comparison. Re-read the target before each write. On overlapping concurrent edits or conflicts, stop touching that hunk. Never reset, stash, clean, check out over edits, or overwrite a file from an old snapshot. Discard a disposable trial, or reverse just your own unchanged hunks.

## Smallest useful question

If several plausible targets would give different answers, name the exact ambiguity, for example “The staged version and the working copy differ. Which one will ship?” If the target is clear, proceed. An empty target is a valid result.
