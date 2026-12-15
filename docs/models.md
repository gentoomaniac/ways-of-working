# Choosing models

**In short:** Opus coordinates, Sonnet does the work and the reviews, Haiku does mechanical
checks, and a model from another family gives a second opinion on risky changes. Pick each
helper's model for the best balance of tokens and quality, and tell the user which one runs.

## The matrix

| Role / task | Default | Go up when | Go down when |
|-------------|---------|------------|--------------|
| Coordinator (main session) | Opus (my choice for the session I talk to; set with `/model`) | never higher | n/a |
| Design partner (`/my-planner`) | Opus | n/a | n/a |
| Worker: features, fixes, refactors | **Sonnet**, even for tricky code | rarely; prefer a full brief plus a second opinion | Haiku for mechanical edits (renames, moves, bulk text) |
| Worker: deep analysis (reverse engineering, large unfamiliar code) | Sonnet, or ask the other-family model first | Opus, as a per-project exception, after Sonnet workers ran out of context or skipped the hard parts | n/a |
| Reviewer: normal change | **Sonnet** | Opus for complicated or important changes (security, data loss, crypto) | n/a |
| Re-review of a fix round | Haiku or the second-opinion model, on the fix diff only | n/a | n/a |
| Second opinion | OpenAI GPT 6.1 Sol (`openai/gpt-6.1-sol#high`) via opencode | n/a | n/a |
| Lookups, file searches | the built-in Explore agent, or the coordinator itself | n/a | n/a |

Hard limits I use:

- **Never above Opus: never use Fable**, the tier above it, for anything.
- **Workers rarely get Opus.** A better brief buys more than a bigger model. When a worker
  struggles on Sonnet, write a better brief or add a second-opinion review instead.
- **Don't pass `model` on the agent call** unless the task needs a different one than the agent's
  default (`my-developer` and `my-reviewer` both default to Sonnet in their frontmatter).

Time-limited exceptions are fine ("until Friday, reverse engineering runs on Opus"). Write them
down with their end date, and drop them after it.

## Second opinions from another model family

Reviewers of the same model tend to agree with each other by habit. A model from another family
catches different things. I use OpenAI's GPT 6.1 Sol at high reasoning effort through
[opencode](https://opencode.ai) for that, run from the worktree
under review, with a read-only brief:

```sh
opencode run -m 'openai/gpt-6.1-sol#high' "<review brief>" </dev/null
```

- Find model ids with `opencode models | grep sol`; any strong model from another family works.
- **Always close stdin** with `</dev/null`, or a background run hangs forever with no output.
- Use it for larger or riskier changes, and also when an agent is stuck on a hard problem (send
  code, logs and a description; never keys or personal details).
- Its tokens run outside the Claude budget, which makes it the cheap way to add review depth.
- Tell the user when it runs, and log it (one row per run: date, what, why, outcome) in a
  git-ignored `second-opinions.md`.

## Token budget

Token use and worker context grow fast. These keep both small:

- **Fresh workers, short lives.** One task per worker. When the scope changes, or after two fix
  rounds, stop the worker and start a fresh one with a short hand-off brief (branch, what's done,
  what's left). A resumed worker re-reads its whole history every round.
- **Short output.** Helpers pipe long commands through `tail` or `grep`
  (`make check 2>&1 | tail -20`), read only the parts of files they need, never dump whole diffs
  or logs. Reports are at most about 15 lines.
- **No sub-sub-agents.** Only the coordinator delegates.
- **One Claude reviewer per change.** Critical paths get one Sonnet review plus the second
  opinion. Re-reviews look only at the fix.
- **A lean coordinator.** Small mechanical steps (rebases, merges, conflict fixes) it does itself
  with short commands. It batches your scope changes for a running worker into one message.
- **Don't spend more on delegating than the task is worth.** If writing the brief costs more than
  doing the task, the coordinator does it and gets it reviewed.
