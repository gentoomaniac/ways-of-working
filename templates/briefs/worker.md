# Worker brief (my-developer)

Fill in the `<…>` parts and send it as the agent prompt. Delete lines that don't apply.
Why each line is there: [docs/briefs.md](../../docs/briefs.md).

```text
Task: <one sentence: what to build or fix>

Done when:
- <acceptance criterion>
- <acceptance criterion>
- `make check` passes.

Read first:
- AGENTS.md (project rules win over your agent file)
- <file or section>, <design doc>

Known so far:
- <finding, constraint or decision already taken>
- Ruled out: <what was tried or decided against, and why>

Scope:
- Change only what this task needs. Don't touch <files the coordinator owns>.
- One atomic commit per change, its docs included: <expected commits, if more than one>.

Setup:
- Worktree: <path>. Start with `cd <worktree> && git reset --hard main`.
- Start every git or make command with `cd <worktree> &&`. Never checkout, switch or rebase in
  the main checkout.
- Scratch directory: ~/.cache/<project>-work/dev-<task>/ (yours alone).

Checks:
- <command>, piped through `| tail -20`.
- Never against the user's real data; use absolute paths for <XDG_DATA_HOME, config dirs, ...>.

Rules:
- No agents or forks of your own.
- No background wait loops; run tests in the foreground with a timeout.
- Before reporting: `git diff main...HEAD` touches only intended lines; `ps` shows nothing of yours.

Report (at most ~15 lines): branch and commits, what changed and why, what you checked and what
you couldn't, assumptions and open questions.
```
