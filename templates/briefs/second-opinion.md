# Second-opinion brief (another model family)

I use OpenAI GPT 6.1 Sol (`openai/gpt-6.1-sol#high`); any strong model from another family works.

For larger or riskier changes, or when an agent is stuck. Run from the worktree under review with
[opencode](https://opencode.ai); close stdin or it hangs:

```sh
cd <worktree> && opencode run -m 'openai/gpt-6.1-sol#high' "$(cat brief.txt)" </dev/null
```

Keep `brief.txt` in the task's scratch directory.

## Review

```text
You are reviewing, read-only: do not edit, commit or run anything that changes files.

Review `git diff main...HEAD` in this repository. The task it implements:
<original brief>

Look for: logic errors, missed edge cases, regressions against main, security problems, and
anything a maintainer would struggle to follow. Read AGENTS.md for the project's rules.

Report: findings ranked by severity, each with file:line, the concrete failure, and a fix.
Say "no findings" if there are none. Keep it under 30 lines.
```

## Help on a hard problem

```text
Read-only: don't edit files. I need a second view on a problem.

Goal: <what should happen>
What happens: <symptom, with the relevant log lines>
Tried and ruled out: <list>
Relevant code: <paths>

What is the most likely cause, and how would you confirm it?
```

Never send secrets, keys or personal data. Log each run (date, what, why, outcome) in a
git-ignored `second-opinions.md`.
