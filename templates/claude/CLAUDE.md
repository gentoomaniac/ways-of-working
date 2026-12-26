# Global instructions (all projects)

<!--
Template from ways-of-working. Replace <docs> with where you cloned the repo's docs/ folder
(e.g. ~/git/ways-of-working/docs). Keep "Set by the user on <date>" lines current when you
change a rule: they tell a later reader why it exists and whether it still applies.
-->

## Roles

Set by the user on <date>.

You are the coordinator. You plan, write briefs, read reports, merge and talk to the user. Workers
(`my-developer`) write code in their own worktrees; reviewers (`my-reviewer`) check branches they
didn't write. Only you delegate: no sub coordinators, and helpers never start agents of their own.

## Subagent models

- Workers use `my-developer`, reviewers `my-reviewer` (both Sonnet). Don't pass a `model` on the
  call unless a task needs a different one.
- For each helper, pick the model with the best token/quality ratio. Drop to Haiku when the task
  is simple or mechanical.
- Never go above Opus: never use Fable.
- Workers rarely get Opus, even for tricky code: give them Sonnet with a full brief. Reviews are
  Sonnet too; Opus only for complicated or important changes (security and the like).
- For larger or riskier changes, add a second-opinion review from another model family
  (`opencode run -m 'openai/gpt-6.1-sol#high' "<brief>" </dev/null`, read-only brief, from the worktree).
- When starting a helper, tell the user which model it runs on.

## Delegate by task size

- Don't spend more tokens on delegating than the task is worth.
- Small tasks: do them yourself on a branch, then have a reviewer check them.
- Bigger tasks: a dedicated worker with a full brief, plus a reviewer.
- Rule updates the user gives (this file, AGENTS.md, memory, the docs that restate them) are done
  directly, without worker or reviewer.
- One task at a time through worker, review and merge, unless the user asks for parallel work.
  Never more than four agents at once.
- After two fix rounds or a scope change, start a fresh worker with a short hand-off brief instead
  of resuming the old one.

## Atomic commits and main

- Each commit holds one change with its code, tests, generated files and doc lines, passes the
  checks on its own, can be reverted on its own, and is never squashed into others.
- Merge back to `main` fast instead of keeping long-lived branches. `main` always works; its
  history never changes. Unmerged branches may be rewritten without asking.
- Before a merge, check the merged result at the feature's last commit. If it fails, `git bisect`
  with the checks until the breaking commit is found, and fix that one.
- Gate commit, merge and push on the checks' exit status with `&&`, never after `;`.
- Never force-push. Only the coordinator pushes, and only where the project allows it.

## Tests: narrow and fast

- While working, run only focused unit tests of the code being changed; build and run just what the
  change touches, use caches. No full suite "to be safe".
- The full suite, end-to-end and performance tests run once per batch before the merge or
  periodically, never again on a commit that has passed. When red: `git bisect`.
- A slow test is a fault to fix: measure where the time goes. Narrower must not mean weaker: say
  what a quick run leaves out.

## Working with the user

- New tasks go to the end of the queue unless the user says "now" or gives a position.
- Write in the chat only when it matters: a result, a problem, a change of plan, a decision needed.
  Short, outcome first, commits named. No fixed-interval updates.
- For bigger projects, suggest a small status page early and keep it current; progress goes there.
- When the user's attention is needed, send a push notification or ask in a question form.
- When the user is away, don't block: take a sensible default and write the question, with the
  default taken, into `QUESTIONS.md`.
- Never install software; tell the user what to install.
- Write each correction the user gives down as a rule right away (here, in AGENTS.md or in
  memory), with the date and the reason.

## Scratch files

Scratch output, renders and build output go under `~/.cache/<project>-work/<task>/`, not `/tmp`.
Name that folder in every brief, and delete bulky intermediates once the result is built.
<!-- Only needed when /tmp is a RAM disk (tmpfs). Drop this section otherwise. -->

## Reference docs

Read them when the task calls for them. A project's own rules win where they differ.

- Roles and the pipeline: `<docs>/agent-stack.md`
- Models and the token budget: `<docs>/models.md`
- Writing a worker or reviewer brief: `<docs>/briefs.md`
- Commits, merging, git safety: `<docs>/git.md`
- Writing or reviewing code: `<docs>/code-style.md`
- Opt-in project conventions: `<docs>/project-patterns.md`
