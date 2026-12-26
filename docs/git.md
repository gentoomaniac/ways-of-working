# Git: commits, merging, safety

**In short:** atomic commits, merged to `main` fast, `main` always works, nobody force-pushes.

## Atomic commits

- One change per commit, with its code, tests, generated files and doc lines.
- Each commit passes the checks on its own, can be reverted on its own, and is never squashed
  into others.
- The message says what changed and why, in the project's format.
- Commit each change as soon as it's complete and checked. The coordinator names the commits in
  its report.

## Merge fast

Long-lived parallel branches cost a lot of merge work. Trunk-style instead:

- Every commit keeps `main` working.
- A worker can report each commit as soon as it passes on top of the current `main`; a quick
  reviewer reads just `git show <sha>` while the worker goes on. On approval, fast-forward.
- No stacked branches. If work depends on unmerged work, merge that first, then branch.
- Shared code others depend on goes in first.
- Unmerged branches may be rewritten freely (fixup + autosquash, rebase, reorder) without asking.
  **`main`'s history never changes**: later fixes are new commits.

## Checking before merge

- Check the **merged result**, not only the branch: rebase onto `main`, then run the checks.
  Green → fast-forward.
- Check the feature's **last commit**, not every commit. If it passes, that's enough. If it
  fails, `git bisect run <checks>` finds the breaking commit; fix that one.
- Expensive suites: check the branch tip, run the full suite every few merges, bisect when red.
  See "Tests: narrow and fast" below.
- Fold review fixups in before the expensive check, not after.
- Gate everything on the check's exit status:

  ```sh
  make check && git switch main && git merge --ff-only <branch> && git branch -d <branch>
  ```

## Tests: narrow and fast

**In short:** going back and bisecting beats waiting for tests.

- **While working**, run focused unit tests of the code being changed. Build and run only what the
  change touches, and use caches. No full suite "to be safe".
- **Everything** (full suite, end-to-end, performance) runs once per batch before the merge, or
  periodically. Nobody repeats what the same commit has already passed, reviewers included.
- **When a periodic run is red**, `git bisect` finds the commit. That is why commits are atomic.
- **A slow test is a fault to fix.** Measure where the time goes before adding machines or
  waiting. One tool spent 70 % of its time in system calls that weren't testing anything; a fix of
  a few lines made it four times faster with identical output.
- Narrower must not mean weaker: a quick run says what it leaves out.

## `main`

- Always runnable and shippable. Only reviewed, complete work lands there; no work in progress,
  no "fix in the next commit".
- Never edited directly. Work happens on branches, also the coordinator's.
- If something broken reaches `main`, fix forward right away (revert or fix commit) and tell the
  user, so they don't deploy it.

## Worktrees

- Every worker gets its own worktree (`isolation: worktree` in the agent file) on its own branch.
- The main checkout stays on `main`. Helpers never run `checkout`, `switch` or `rebase` there.
- Read other revisions with `git show <ref>:<path>`, not by checking them out.
- After merging: remove the worktree and the branch.

## Safety

- **Never force-push** (`--force`, `-f`, `--force-with-lease`, `+refspec`), to any branch, even when
  asked. If one is really needed, the user runs it. A `.claude/settings.json` deny rule for
  force-push commands is a good safety net.
- **Who pushes is set per project.** Only the coordinator pushes; helpers never do. Some projects
  push after every merge, some never.
- **No secrets in repos.** Deploy keys, passwords and API keys stay git-ignored and are never
  printed. For deploy keys, use an absolute path so it works from worktrees:
  `GIT_SSH_COMMAND="ssh -i /abs/path/deploy_key -o IdentitiesOnly=yes" git push`.

## Documentation

- Update README, `AGENTS.md` and technical docs in the same commit that makes them stale. The goal:
  a person can take over the project at any time without asking anyone.
- Living docs (design notes, task lists, review findings) are committed as each decision is made.
