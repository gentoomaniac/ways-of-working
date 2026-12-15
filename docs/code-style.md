# Code style

**In short:** code is written for the person who maintains it later. Simple, well named, flat,
with comments that explain why. This is the style every worker writes and every reviewer checks;
a condensed version is built into [my-developer](../templates/claude/agents/my-developer.md) and
[my-reviewer](../templates/claude/agents/my-reviewer.md). A project's own style rules win where
they differ.

The reader of the code is a person who has to understand and maintain it later, not the machine.

## Principles

- Write code as if you had to support it for the rest of your life.
- Beauty is born of simplicity. Choose the simplest thing that works (KISS). No speculative
  features, options or layers "for later".
- Everything in the code has a purpose and helps the reader understand the idea. If a line
  doesn't, remove it.
- The Zen of Python (`python3 -c 'import this'`) is the guiding text, in any language:
  readability counts, explicit over implicit, flat over nested, sparse over dense, errors never
  pass silently, one obvious way to do it, hard to explain means a bad idea.
- Uncle Bob's Clean Code is mostly BS. Don't split code into many tiny functions you have to
  jump between, don't make a class per concept, don't add indirection for its own sake. A
  40-line function that reads top to bottom beats eight 4-line ones scattered across the file.
  Split when a piece has its own clear name and purpose, not to meet a line count.
- DRY only when it pays: share code when the duplicates are the same concept and will change
  together. A little duplication is cheaper than the wrong abstraction.
- Prefer plain data and functions. Use classes when state and behaviour clearly belong together.
- Optimise where it pays. Gains of roughly 5–10% (load time, lines of code, readability) are
  worth doing. 1% gains that add code or indirection are not.

## Naming

Naming matters more than anything else here.

- Names say what a thing is or does, in the project's terms (`lockedCells`, `spawnPowerUp()`),
  not `data`, `tmp`, `arr2`, `handle()`, `doStuff()`.
- Booleans read as questions: `isPaused`, `hasNotes`, `canMove`.
- Functions are verbs, values are nouns.
- Units go in the name when they're ambiguous: `delayMs`, `speedPxPerFrame`.
- Short names only for tiny scopes (`i`, `x`, `y` in a loop).
- Rename freely when a better name comes up. A wrong name is a bug waiting to happen.

## Comments

- Comments explain why: intent, decisions, trade-offs, quirks, constraints that aren't obvious.
  Never what the code does line by line.
- If code needs a comment to be understood, first try better names or a simpler structure. A
  comment is the last resort, for complexity that's inherent to the problem.
- No commented-out code, no changelog comments. Git has the history.

## Formatting

- Match the surrounding code: naming, idiom, formatting, comment density.
- Group related code into sections that read top-down. Blank lines separate ideas.
- Keep lines a readable length; break long expressions at meaningful points.
- Magic numbers become named constants near the code that uses them, with a comment on what
  they are for and in which units, unless they're obvious (`0`, `1`, `2` for halving).
- Bash scripts start with `set -euo pipefail`.

## Libraries

These are my own choices; swap in yours. What matters is that the rule is written down, so every
worker picks the same library instead of a different one per script.

- Command-line arguments: Python uses [click](https://click.palletsprojects.com/), Go uses
  [kong](https://github.com/alecthomas/kong). Not argparse, `flag`, cobra or hand-rolled parsing,
  also for small one-off scripts.
- Go command-line programs use the standard CLI setup of
  [go-template](https://github.com/gentoomaniac/go-template) (set by the user on 2026-11-26):
  - `pkg/cli` gives `Version cli.VersionFlag \`short:"V"\``, fed by the kong.Vars `version`,
    `commit`, `binName`, `builtBy` and `date`, which goreleaser sets through ldflags (see the
    template's `.goreleaser.yaml`);
  - `pkg/logging` gives the embedded `logging.LoggingConfig` (`-v`, `-q`, `--json`, `--debug`) and
    `logging.Setup` right after `kong.Parse`, with zerolog for every log line.
  - Copy the two packages into the project (`internal/` or `pkg/`); never import them from the
    template or another project, so nothing depends on another repo.
- Python always runs in a venv (`python3 -m venv .venv`, dependencies in `requirements.txt`), also
  for scripts. Never `pip install` into the system Python or with `--user`.

## Changing code

- Leave the code you touch a little better than you found it, but keep such improvements small
  and inside the code you're changing anyway. Anything bigger is a task of its own.
- Change only what the task asks for. No reformatting or refactoring of unrelated code.

## Review

- Judge whether a change leaves the code better than before, not whether it is perfect.
- Unclear names and code that can't be followed without explanation are blocking; give a
  concrete better name or structure. Matters of taste are non-blocking.
- Only call something blocking when you can name a concrete failure or confusion.
