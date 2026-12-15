# Writing briefs

**In short:** a helper knows only what its brief says. A good brief states the goal, what to
read, what's already known, the scope, how to check, and what to report. Copy-ready templates are
in [templates/briefs/](../templates/briefs/).

Most rules below came from something that went wrong once; the reason is noted with each.

## Every worker brief

| Item | Why |
|------|-----|
| **Goal and acceptance criteria**: what done looks like | Without it, workers stop early or keep polishing. |
| **What to read**: files, sections, the project's `AGENTS.md`/`CLAUDE.md`, design docs | Saves the worker from searching, which costs tokens. |
| **What's known and ruled out**: findings, constraints, decisions already taken | Otherwise the worker re-derives or re-litigates them. |
| **Scope**: change only what the task asks; files the coordinator owns stay untouched | Keeps merges clean. |
| **Atomic commits**, one per change, docs included | See [git.md](git.md). |
| **Start with `git reset --hard main`** | Worktrees can be created from `origin/main`, which lags behind the local `main`. Workers once reported "based on main" when they weren't. |
| **Check the diff touches only intended lines** (`git diff main...HEAD`) | A file-wide replace once changed an unrelated line. |
| **Stay in your worktree**: start every git or make command with `cd <worktree> &&` | A worker whose shell fell back to the repo root switched the main checkout to its branch; the coordinator's next commits landed there. |
| **Own scratch directory**, named in the brief | Parallel agents overwrote each other's test scripts in a shared one. |
| **No background wait loops** (`while pgrep …`, `until … sleep`) | A `pgrep -f` pattern matches the loop's own command line, so it never ends. Dozens were left running for hours. |
| **Leave no processes behind**: check `ps` before reporting | Headless browsers and test servers survive scripts that exit early. |
| **The checks to run**, quietly and never against the user's real data | A relative `XDG_DATA_HOME` once fell back to the real save file and overwrote it. Use absolute paths. |
| **No agents of your own** | Only the coordinator delegates. |
| **Report format**: branch and commits, what changed and why, what was checked and what wasn't, assumptions, open questions; about 15 lines | Long reports cost the coordinator context. |

## Every reviewer brief

- The **branch name** (or commit sha) and the **original task brief**, never the worker's summary
  or the coordinator's conclusions: a reviewer handed a conclusion tends to confirm it.
- The **focus**: correctness and regressions, readability, performance, project rules.
- **Read-only**: read with `git show`/`git diff`, never check anything out. Reviewers have left the
  main checkout detached at a branch tip "while reading files".
- Own scratch directory, no background loops, no leftover processes, no agents of its own.

## Re-review briefs

Only the fix: `git diff <old-tip>..<new-tip>`, plus the blocking findings it addresses. Run it on
Haiku or the second-opinion model, not as a full new review.

## Hand-off briefs (fresh worker)

After two fix rounds or a scope change, stop the worker and start a new one with: branch, what's
done (commits), what's left (the open findings, verbatim), and anything learned that the original
brief didn't say. It is cheaper than resuming a worker whose history keeps growing.

## Coordinator, after each helper finishes

- Check `ps` for leftovers. If killing is blocked by permissions, give the user a ready `kill`
  command.
- The pid in an agent worktree's lock file is Claude Code itself, not a leftover. Don't kill it:
  that once killed the session. Stop the agent, then `git worktree unlock` and
  `git worktree remove --force`.
- Check the branch really is on top of `main`: `git merge-base --is-ancestor main <branch>`.
- Before committing or merging on `main`, guard with
  `[ "$(git branch --show-current)" = main ] && …`.
