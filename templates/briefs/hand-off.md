# Hand-off brief (fresh worker)

After two fix rounds or a scope change, stop the old worker and start a new one with this, rather
than resuming. A resumed worker re-reads its whole history on every round.

```text
Continue the work on branch <branch> in your own worktree.

Original task: <one or two sentences, or the original brief's "Task" and "Done when">

Done so far (commits):
- <sha> <subject>
- <sha> <subject>

Left to do:
- <open review finding, verbatim>
- <remaining part of the task>

Learned on the way (not in the original brief):
- <e.g. "the cache must be invalidated in two places: X and Y">

Setup: start with `cd <your worktree> && git reset --hard <branch>` (not main: the branch has
the work), then `git log --oneline main..HEAD` to confirm the state. Report your own branch name;
the coordinator merges from it and deletes the old one. Fixes for unmerged commits go in as
`git commit --fixup <sha>`.
Same rules as before: <scratch directory>, no agents of your own, no background loops, short report.
```
