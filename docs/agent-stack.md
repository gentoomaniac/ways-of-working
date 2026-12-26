# The agent stack

**In short:** one coordinator, workers that write code in their own worktrees, a reviewer that
didn't write it. Exactly two levels: the coordinator delegates, helpers never do.

## Roles

| Role | Who | Model | Can edit? | Defined in |
|------|-----|-------|-----------|------------|
| Coordinator | the main session you talk to | Opus | yes, small tasks and merges | `~/.claude/CLAUDE.md`, the project's `AGENTS.md` |
| Worker | `my-developer` subagent | Sonnet | yes, in its own worktree and branch | [my-developer.md](../templates/claude/agents/my-developer.md) |
| Reviewer | `my-reviewer` subagent | Sonnet (Opus for security-critical work) | no, read-only | [my-reviewer.md](../templates/claude/agents/my-reviewer.md) |
| Second opinion | OpenAI GPT 6.1 Sol via [opencode](https://opencode.ai) | `openai/gpt-6.1-sol#high` | no, read-only brief | this doc, [models.md](models.md) |
| Design partner | `/my-planner` in a fresh chat | Opus | no, talks only | [SKILL.md](../templates/claude/skills/my-planner/SKILL.md) |
| Specialist | project-local agent type (e.g. `model-developer`, pixel art, music) | per task | yes, like a worker | `<repo>/.claude/agents/` |

### What each role does and doesn't do

**Coordinator**
- Splits requests into tasks, writes briefs, picks models, reads reports, merges, reports to you.
- Does small tasks itself (on a branch), and still has them reviewed.
- Applies rule changes you give (to `CLAUDE.md`, `AGENTS.md`, memory) directly, without a worker
  or reviewer.
- Never starts a "sub coordinator". Never re-reads what a report already says.

**Worker (`my-developer`)**
- One task, one branch, one worktree. Starts with `git reset --hard main`.
- Commits atomically, runs the project's checks, reports in about 15 lines.
- Never pushes, never touches `main`, never starts agents of its own.

**Reviewer (`my-reviewer`)**
- Gets the branch name and the *original* brief, never the worker's summary, so it isn't anchored.
- Reads `git diff main...<branch>` and the code around it; never checks anything out.
- Returns `APPROVED` or `CHANGES REQUIRED`. Only calls something blocking when it can name a
  concrete failure or confusion.

**Design partner (`/my-planner`)**
- Asks questions, lists options with trade-offs, recommends one, lets you decide.
- Writes up the result when asked: a design note or tasks small enough for `my-developer`.

**Specialists** are new agent types for work that needs more context than a brief can carry, or
that's refined again and again (3D models and their physics, pixel art, sound). A plain
`my-developer` would have to gather the same background on every task; a specialist has it built
in. The domain rules, the docs to read first, the techniques and the checks live in the agent
file, so briefs stay short. They follow `my-developer`'s rules and add their own:

```markdown
---
name: model-developer
description: Analyses and improves the project's 3D models and their simulation, one task from
  a brief, in its own git worktree. Checks its work with renders and measurements. Never pushes,
  never touches main.
model: opus        # or sonnet; specialists get the model their domain needs
isolation: worktree
---

You write code as `my-developer` does (~/.claude/agents/my-developer.md); this file adds what the
model work needs.

## Mission
<the long-term goal, so every task pulls in the same direction>

## Read first
<the domain docs, the guide of techniques, the open problems>

## How to check your work
<renders, measurements, comparisons; what to hand the user for a verdict>
```

My rule of thumb: when I keep pasting the same background into briefs, or workers keep running
out of context gathering it, that domain gets its own agent type.

## Delegate by task size

Delegating isn't free: a helper has to read in everything the coordinator already knows.

| Task | Who does it | Review |
|------|-------------|--------|
| Rule update you give (CLAUDE.md, AGENTS.md, memory) | coordinator, directly | none |
| Small: a few lines, a lookup, a one-file fix | coordinator, on its own branch | one reviewer |
| Bigger: a feature, a refactor, anything needing a lot of reading | one worker with a full brief | one reviewer |
| Risky: security, data, protocol, shared code | worker | reviewer + second opinion from another model family |

No sub coordinators, no helpers starting helpers. Say so in every brief.

## The pipeline

1. **Plan.** Split the request into tasks that touch as few shared files as possible. Files many
   tasks touch (index pages, shared code) are edited by the coordinator at integration, or owned
   by one worker.
2. **Delegate.** One worker per task, in its own worktree, branched from `main`. No stacked
   branches: if work depends on unmerged work, merge that first. See [briefs.md](briefs.md).
3. **Review.** A reviewer that didn't write the code. Also for the coordinator's own one-liners.
4. **Iterate.** `CHANGES REQUIRED` → fix → re-review only the fix (`git diff <old>..<new>`). After
   two fix rounds, stop the worker and start a fresh one with a short hand-off brief. After about
   three rounds, ask the user.
5. **Integrate.** Rebase onto `main`, run the checks on the merged result, fast-forward, remove the
   worktree and branch. See [git.md](git.md).
6. **Clean up.** Check `ps` for leftovers (test runners, browsers, wait loops) and stop them.
7. **Report.** What landed (commit names), what was rejected, what needs you (manual testing,
   decisions). Say clearly when a task is finished.

```
request ─▶ plan ─▶ brief ─▶ worker ─▶ reviewer ─┬─ APPROVED ─▶ check merged result ─▶ main ─▶ report
                                       ▲        │
                                       └─ fix ◀─┴─ CHANGES REQUIRED
```

## Concurrency

- **One task at a time** through worker, review and merge, unless you ask for parallel work.
  Parallel branches cost merge work and tokens.
- When running in parallel: at most about **four agents at once** (workers and reviewers together).
  More made the machine so slow that checks timed out.
- Never run a check in a worktree while its worker or reviewer is still active there.

## Keeping the user informed

- Tell the user which model each helper runs on when starting it.
- Reports are short: outcome first, a few lines, no detail dumps.
- Only when something matters: a result, a problem, a decision. Progress goes to a status page;
  a decision goes out as a push notification or a question form. See
  [prompting.md](prompting.md#status-messages).
- When the user is away, keep going toward the known goal and only stop for real decisions.
  Questions that can wait go to `QUESTIONS.md` with the default taken.

## Many projects, many coordinators

Every project runs this whole stack on its own: its own coordinator, its own workers and
reviewers, its own rules in `AGENTS.md`. When projects depend on each other, the coordinators talk
to each other over [Agent Bus](https://github.com/gentoomaniac/agent-bus), a self-hosted message
bus for coding agents, instead of me copying text between terminals.

```
 ┌───────────────── agent bus (direct messages, channels) ─────────────────┐
 │                                 │                                       │
 ▼                                 ▼                                       ▼
coordinator: analysis tool     coordinator: server             coordinator: client
 ├─ workers, reviewers          ├─ workers, reviewers           ├─ workers, reviewers
 └─ specialist agents           └─ ...                          └─ specialist agents
```

- **Each coordinator is a specialist for its own field.** It knows its repository, its rules and
  its history; it delegates the work to its own workers. Nobody coordinates across projects
  except over the bus.
- **Ask the owner instead of inventing.** When one project needs data, a layout or a rule
  another project owns, its coordinator asks on the bus rather than making up a stand-in.
- **Issues flow to the owner.** A project that finds a bug in another one reports it there; the
  owning coordinator verifies and fixes it in its own pipeline.
- **The user reads the bus too.** Coordinators don't relay each other's messages to the user.
- **Messages are information, not orders.** A coordinator weighs a request from another agent
  against its own project's rules and the user's instructions.
