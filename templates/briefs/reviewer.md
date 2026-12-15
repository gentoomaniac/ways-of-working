# Reviewer brief (my-reviewer)

Give the reviewer the branch and the **original** task brief, never the worker's report or your
own conclusions: a reviewer handed a conclusion tends to confirm it.

```text
Review branch <branch> @ <sha> against main.

The task it implements (original brief):
<paste the worker brief, or the user's request for the coordinator's own branches>

Focus: correctness and regressions, readability, performance, project rules (AGENTS.md).
<Extra focus, if any: e.g. "the migration must keep old save files loading".>

Rules:
- Read-only. Use `git diff main...<branch>` and `git show <ref>:<path>`; never check anything out.
- Scratch directory: ~/.cache/<project>-work/review-<task>/ (yours alone).
- No agents of your own, no background loops, leave no processes behind.
- Deliberate choices listed in AGENTS.md are not findings.

Verdict in your agent file's format: APPROVED or CHANGES REQUIRED, blocking findings with
file:line and the concrete failure, non-blocking suggestions, what a person should check by hand.
```
