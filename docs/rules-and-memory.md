# Rules and memory

**In short:** rules live in three layers: global, project, memory. The narrower one wins. Every
rule says when it was set and why, so a later reader (human or agent) can tell whether it still
applies.

## The three layers

| Layer | File | Holds | Loaded |
|-------|------|-------|--------|
| Global | `~/.claude/CLAUDE.md` | Models, delegation, commits, scratch dirs: how I work everywhere | every session |
| Global reference | `docs/*.md` in this repo | The long version: workflow, briefs, code style, patterns | when the task calls for it (linked from `CLAUDE.md`) |
| Agents and skills | `~/.claude/agents/`, `~/.claude/skills/` | Role rules for workers, reviewers, the planner | when that agent or skill runs |
| Project | `<repo>/AGENTS.md` (`CLAUDE.md` points to it) | What the project is, where knowledge lives, its checks, its push rules, its privacy rules | every session in that repo |
| Memory | Claude Code's per-project memory | Single facts and corrections: "DNS changes go into zones/*.db only" | recalled when relevant |

**A project's own rules win over the global ones.** Agent files say so too: "Project rules win
over this file."

Keep the global `CLAUDE.md` short and point to the long docs instead of loading everything into
every session. Keep this repo the source of truth and symlink `~/.claude` to it (see the
[README](../README.md#install)), so rule changes are versioned.

## How a rule is written

```markdown
# Delegate by task size (all projects)

Set by the user on 2026-11-03 (replaces the sub coordinator rule of the same day).

- Don't spend more tokens on delegating than the task is worth. No sub coordinators.
- Small tasks: do them yourself, then have a review worker check them.
```

- **Who set it and when.** "Set by the user on <date>." When it replaces an older rule, say which.
- **Why.** In memory files, a `**Why:**` line with what happened. In docs, a short reason next to
  the rule. A rule without a reason gets applied in the wrong places, or dropped.
- **How to apply.** Where it holds and where it doesn't.
- **Edit in place.** One consistent text per topic. No dated chapters appended at the end: git
  has the history.
- **Delete rules that turned out wrong**, and update instead of duplicating.

A memory file looks like this:

```markdown
---
name: max-four-agents
description: never run more than 4 agents (workers + reviewers) at the same time
metadata:
  type: feedback
---

Never run more than four agents at once.

**Why:** the owner said "don't do more than 4 things at a time" (2026-12-02), after ~9 agents
made the machine so slow that `make check` timed out.
**How to apply:** count workers and reviewers together; queue the rest.
```

## Promoting rules

A correction often starts in one project. When it shows up in a second one, move it up:

```
memory (one project)  ─▶  project AGENTS.md  ─▶  global CLAUDE.md / docs/
```

Trials work the same way: "try it in this project; promote to a global rule if it works."

## Lessons learned

The rules that came from incidents, in one place. Each one cost real time once.

| What happened | Rule now |
|---------------|----------|
| A failing `make check` printed `rc=2`, and the same command line still committed and pushed to `main` | Chain commit/merge/push on the check's exit status with `&&`, never after `; echo rc=$?` |
| A merge stopped on a conflict; the `;`-chained cleanup still removed the worktree | Chain cleanup only with `&&` after a verified merge |
| A worker's `cd` failed, and its `git reset --hard` ran in the main checkout | `cd <worktree> && …` on every command; merges happen in a dedicated merge worktree |
| 19 dead wait loops and stray headless browsers were found hours later | No background wait loops in helpers; the coordinator checks `ps` after each helper |
| A helper killed the "leftover" pid in a worktree lock: it was Claude Code itself | Stop the agent, then unlock and remove the worktree |
| A relative `XDG_DATA_HOME` fell back to the real save file and overwrote it | Tests never touch the user's real data; absolute paths |
| Workers waited most of their time for full test runs after small changes | Focused tests while working, everything once per batch or periodically, bisect when red |
| Status updates every few minutes hid the real problems | Chat only for what matters; progress on a status page; push notification or form when the user is needed |
| Calling a sync script directly (not via `make`) copied 29 GB | Use the `make` targets that carry the excludes |
| About 9 parallel agents: checks timed out, RAM ran out | At most four agents at once; heavy renders not in parallel |
| A visual fix was called good from one frame | Look at the output yourself before claiming it works |
| Workers drew placeholder UI that looked nothing like the original | Ask the owner of the data instead of inventing |
| A redesign quietly dropped a deliberate security choice of the original code | Find the original's deliberate choices first; flag any departure |
| A reviewer flagged choices the user had made on purpose, again and again | Keep a "deliberate choices" memory; reviewers don't report those |
| Review rounds kept hardening an internal tool | MVP first in trusted environments; tighten later |
| A user couldn't see a resumed worker in the app | Fresh worker per fix round, with a hand-off brief |
