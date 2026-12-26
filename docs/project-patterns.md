# Project patterns

**In short:** conventions that started in one project and proved worth reusing. Each is opt-in:
a project uses it when its `AGENTS.md` says so.

## Files that keep the work visible

| Pattern | What it is | Use it when |
|---------|------------|-------------|
| `TASKS.md` + `docs/tasks-done.md` | Open task queue (new tasks at the end, a "Later" section below). A merged task moves with its full text to the done file, in its last commit. | You queue more than a handful of tasks |
| `QUESTIONS.md` | Questions asked while the user was away, with the default taken. Answered ones move to the design doc. | The agents work while you're away |
| `design/` | Living design document, one file or folder per topic, updated and committed with each decision | A project with many design decisions |
| `REVIEW.md` | Numbered review findings with a status (open, done, dropped with reason), updated in the commit that finds or fixes one | Audits, or findings that outlive one branch |
| `TO-TEST.md` (git-ignored) | After each merge: what the user should try by hand | UI, games, anything tests can't fully cover |
| Status page (`STATUS.md` or a small web page) | A page the agents keep current: needed from the user, in work, problems, next, done lately, key numbers | Work that runs for days or with several workers |
| `docs/invented.md` | Everything the code had to guess or invent, per component | Reimplementing something without a spec |
| Deliberate choices (memory) | Choices the user made on purpose, so reviews stop flagging them | Long-lived repos with opinionated setups |
| `second-opinions.md` (git-ignored) | One row per other-family review: date, what, why, outcome | You use second opinions regularly |
| Upstream feedback file (git-ignored) | Notes for a library's authors: each workaround, dated, newest first | You work around a library's bugs |

## Process and tooling

| Pattern | What it is |
|---------|------------|
| Specialist agents | Project-local agents (pixel art, music, sound, 3D models) carrying the domain rules, so briefs stay short. Same base rules as `my-developer`. |
| Everything via `make` | Every script gets a Makefile target, and agents use the targets, not the scripts (the targets carry excludes and settings). |
| Repeatable analysis | Findings from analysis or reverse engineering are produced by scripts or `make` targets, so they can be re-verified after the next upstream version. |
| Merge worktree | The coordinator rebases and checks in a dedicated merge worktree; the main checkout only fast-forwards. |
| Integration branches | The coordinator integrates into `<you>/<task>`, workers branch as `claude/<task>`; the user merges to `main` and does all pushes. For repos where you want the final say. |
| Version commit after merge | `make version` after each merge, committed alone, so a deployed page shows which commit it contains. |
| Force-push deny | `.claude/settings.json` denies force-push commands as a safety net. |
| Headless browser check | A small puppeteer script that loads a page, reports console errors and failed requests, saves a screenshot. Kept to one quick run. |
| Audit mode | A reviewer on an existing file instead of a diff: findings by severity, with how to fix and what not to break. |
| "We don't break userspace" | No regressions for users: controls, settings, saved data, links. Unavoidable breaks need a migration or the user's OK. |
| Private data stays out | Captures, recordings, logs with personal data are read from outside the repo, never copied into fixtures, docs or commit messages. |
| Own test instances | Tests run against their own server instance and scratch database, never the user's live one. |
| Scratch outside `/tmp` | When `/tmp` is a RAM disk: scratch goes to `~/.cache/<project>-work/<task>/`, `make` exports `TMPDIR` there. |
