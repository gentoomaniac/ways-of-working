# Ways of working with coding agents

How I run Claude Code day to day: one main session coordinates, worker agents write the code, a
separate reviewer agent checks every branch, and nothing reaches `main` unreviewed. This repo
documents that setup and has everything you need to copy it: the global rules, the agent
definitions, the brief templates and the reasons behind them.

The docs are written in my voice ("I", "the user" is me) and describe my setup as it is; the
`templates/` are the generalised versions to copy. Most rules here came from something that went
wrong once. The docs say what happened, so you can
decide whether the rule is worth it for you.

## The setup at a glance

```
                you
                 │  short prompts, screenshots, "for later", "now", rule changes
                 ▼
        ┌──────────────────┐
        │   Coordinator    │  main session (Opus): plans, writes briefs, reviews reports,
        │                  │  merges, talks to you. Does small tasks itself.
        └──┬────────────┬──┘
   brief   │            │  branch + original brief (never the author's summary)
           ▼            ▼
   ┌──────────────┐  ┌──────────────┐     ┌────────────────────────────┐
   │ my-developer │  │ my-reviewer  │ ──▶ │ second opinion (optional)  │
   │ Sonnet,      │  │ Sonnet,      │     │ GPT 6.1 Sol#high (opencode)│
   │ own worktree │  │ read-only    │     │ for risky or large changes │
   └──────────────┘  └──────────────┘     └────────────────────────────┘
           │  CHANGES REQUIRED → fix → re-review (fix only)
           ▼
     APPROVED → coordinator checks the merged result → fast-forward main
```

Every project runs this stack on its own. Projects that depend on each other have their
coordinators talk over [Agent Bus](https://github.com/gentoomaniac/agent-bus), so each
coordinator stays the specialist for its own field. Workers that need more context than a brief
can carry become their own agent types (specialists). See [docs/agent-stack.md](docs/agent-stack.md).

Separately, `/my-planner` turns a fresh chat into a design partner (Opus) for working out new
systems before any code is written.

## Read this first

| Doc | What it covers |
|-----|----------------|
| [docs/agent-stack.md](docs/agent-stack.md) | Roles, specialists, the pipeline, when to delegate, coordinators of many projects talking over the bus |
| [docs/models.md](docs/models.md) | Which model for which role and complexity, second opinions, token budget |
| [docs/briefs.md](docs/briefs.md) | What every worker and reviewer brief must say, and why |
| [docs/prompting.md](docs/prompting.md) | How I talk to the agents: prompt style, queueing, away mode, giving rules |
| [docs/rules-and-memory.md](docs/rules-and-memory.md) | Where rules live (global, project, memory), how they are written, lessons learned |
| [docs/git.md](docs/git.md) | Atomic commits, merge fast, checks before merge, git safety |
| [docs/code-style.md](docs/code-style.md) | The code style every worker writes and every reviewer checks |
| [docs/project-patterns.md](docs/project-patterns.md) | Opt-in conventions: `TASKS.md`, `QUESTIONS.md`, `REVIEW.md` and more |

## Templates to copy

| Path | Goes to | What it is |
|------|---------|------------|
| [templates/claude/CLAUDE.md](templates/claude/CLAUDE.md) | `~/.claude/CLAUDE.md` | Global instructions for all projects |
| [templates/claude/agents/my-developer.md](templates/claude/agents/my-developer.md) | `~/.claude/agents/` | Worker: one task, own worktree, commits on a branch |
| [templates/claude/agents/my-reviewer.md](templates/claude/agents/my-reviewer.md) | `~/.claude/agents/` | Reviewer: read-only, APPROVED or CHANGES REQUIRED |
| [templates/claude/skills/my-planner/SKILL.md](templates/claude/skills/my-planner/SKILL.md) | `~/.claude/skills/my-planner/` | `/my-planner`: brainstorming and design partner |
| [templates/project/AGENTS.md](templates/project/AGENTS.md) | `<repo>/AGENTS.md` | Starting point for a project's own agent rules |
| [templates/briefs/](templates/briefs/) | (paste into prompts) | Worker, reviewer, re-review, hand-off and second-opinion briefs |

## Install

Keep your copy of this repo as the source of truth and link `~/.claude` to it, so rule changes
are versioned:

```sh
git clone <this repo> ~/git/ways-of-working
cd ~/git/ways-of-working/templates/claude
mkdir -p ~/.claude/agents ~/.claude/skills
ln -sf  "$PWD/CLAUDE.md"               ~/.claude/CLAUDE.md
ln -sf  "$PWD/agents/my-developer.md"  ~/.claude/agents/my-developer.md
ln -sf  "$PWD/agents/my-reviewer.md"   ~/.claude/agents/my-reviewer.md
ln -sfn "$PWD/skills/my-planner"       ~/.claude/skills/my-planner
```

Then edit `templates/claude/CLAUDE.md`: fix the paths to the docs (it links the docs agents need
while working; `prompting.md` and `rules-and-memory.md` are for you, not the agents), and drop what doesn't fit your
machine (for example the scratch-directory rule, which exists because `/tmp` is a RAM disk on mine).
Already have a `~/.claude/CLAUDE.md`? Merge by hand instead of overwriting it.

## Adopting it gradually

You don't need all of it on day one. In order of payoff:

1. **A separate reviewer for every change**, briefed with the task, not the author's summary.
2. **Workers in their own git worktrees**, so parallel work never touches your checkout.
3. **Atomic commits and a `main` that always works.**
4. **Model choice per role** (Sonnet workers, Opus coordinator) to keep token use down.
5. **Writing your corrections down as dated rules with a reason**, so they stick across sessions.
