# Instructions for agents

<!--
Template from ways-of-working. Put a one-line CLAUDE.md next to it that says
"Read AGENTS.md." (or `@AGENTS.md`), so every agent tool finds the same rules.
Delete the sections you don't need. Keep it current in the same commit that makes it stale.
-->

<project> is <one or two sentences: what it is, who uses it, what it must never do>.

The goal of this file, the README and docs/ is that a person can take over the project at any
time without asking anyone. Keep them current in the same change that makes them stale.

## Where the knowledge lives

- Design: `design/` (one file per topic) or `docs/design.md`
- Open work: `TASKS.md`; open questions: `QUESTIONS.md`
- <other repos, people or agents to ask before guessing>

## Rules

- Language and style: <stack>. General style: `<docs>/code-style.md`.
- `make check` (<formatters, linters, tests>) must pass on every commit; the full suite runs
  once per batch or periodically.
- Layout: <the main directories and what each holds>.
- Atomic commits: one change with its code, tests and doc lines, never squashed into others.
- Helpers work in their own git worktree on their own branch and start with
  `git reset --hard main`. Only the coordinating agent merges to `main`.
- Pushing: <"the coordinator pushes to origin after each merge" | "never push; the user does">.
  Never force-push.
- Scratch files: `~/.cache/<project>-work/<task>/`.

## Private data

- <What must never be committed: secrets, personal data, logs, third-party assets.>
- <Where tests may read it from, and how they skip when it's missing.>

## Deliberate choices

Choices made on purpose; reviews don't report them as findings.

- <choice>: <why>
