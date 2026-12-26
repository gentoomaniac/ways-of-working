# How I talk to the agents

**In short:** short, informal prompts to the coordinator, often with a screenshot. The coordinator
turns them into tasks, briefs and reviews. Corrections become written rules. The setup is built
so that this style works: the agents carry the process, not the prompt.

## Prompt style

I write like I'd message a colleague: short, lowercase, typos left in. The coordinator is
expected to fill the gaps from the code, the docs and earlier rules, and to ask only when a
decision is really mine.

| Kind | Example | What the coordinator does |
|------|---------|---------------------------|
| Observation as bug report | "dismissing items didn't free up space" | Reproduce, find the cause, fix via worker + review |
| Screenshot + one line | "[image] looks chaotic, we need a proper table here" | Treat the screenshot as the spec of what's wrong |
| Feature in one sentence | "add a subcommand to check a folder against a snapshot" | Brief a worker; ask only about real design choices |
| Design pushback | "IMO the tool is used by humans and they need to know what they are doing" | Take the decision, drop the extra machinery |
| Quick confirmation | "secret created", "closed", "ok, worked, thanks" | Continue from where it was waiting |
| How-to question | "how do i run that?" | Give the exact command, ready to paste |
| Ask for a command I run myself | "give me the force push command" | Give it; agents never run certain things themselves (see below) |

## Managing the queue

Requests arrive faster than tasks finish. So:

- **New tasks go to the end of the queue**, not started at once. A burst of messages otherwise
  became a worker per message.
- **"now"** means start it right away. **"put that on place 1"** moves it to the front.
- **"for later: …"** goes into the queue (or a "Later" section) without starting.
- Finishing a running task (review, fixes, merge) needs no extra OK. Starting the next one does,
  unless I approved the queue.
- Projects with a longer queue keep it in `TASKS.md` (see [project-patterns.md](project-patterns.md)).

## When I'm away

- **"Continue, you know the big goal."** The coordinator keeps working and only stops for
  decisions. Progress goes to a status page, not into the chat (see
  [Status messages](#status-messages)).
- Questions that can wait get a sensible default; the question and the default taken go into
  `QUESTIONS.md` for me to confirm later.
- I often follow sessions from my phone (`/remote-control`), so reports have to be short and
  readable on a small screen: outcome first, a few lines.

## Status messages

I tried frequent updates while many workers ran in parallel. A new number every few minutes cost
tokens and buried the real problems. Now:

- **The chat is for what matters**: a result, a problem, a change of plan, a decision. No "nothing
  new", no acknowledging every worker's report, no fixed interval. Small things wait for the next
  real message.
- **Progress lives on a status page.** For bigger projects the agent suggests a small one early and
  keeps it current: needed from me, in work, problems, next, done lately, key numbers.
- **When I'm needed**, the agent sends a push notification or asks in a question form. A question
  inside a status message gets missed.

## Giving rules

When I correct something, I want it to stick:

- "always keep X in parity with Y", "don't do more than 4 things at a time", "keep your reports
  briefer". The coordinator writes each one down right away: global rules into `CLAUDE.md`,
  project rules into `AGENTS.md`, narrower ones into memory. Each has a date and the reason. See
  [rules-and-memory.md](rules-and-memory.md).
- Rule updates are done directly by the coordinator, without a worker or reviewer.
- A rule can be a trial ("try a fresh worker per fix round; make it global if it works") or
  time-limited ("until Friday …"). Write that down too.

## Things agents leave to me

Some actions stay with the human, even when asked:

- **Installing software**: agents tell me what to install, I do it.
- **Force pushes and rewriting pushed history**: agents give me the command; I run it.
- **Pushing**, where a project says so. Some projects let the coordinator push, some never do.
- **Killing processes** the permission check blocks: agents give me a ready `kill` command.
- **Manual testing**: after a merge, agents say what I should try by hand.

## Feedback I give often

Worth putting into your rules from the start:

- **Too verbose, too often.** Reports short, outcome first, only when there is something to say.
- **Over-engineering.** MVP first, tighten later. Review rounds kept adding hardening to an
  internal tool on a trusted network; that was stopped.
- **Tests too heavy for the change.** "That's a long test for an html render": one quick check,
  not a multi-scenario suite.
- **Claims without looking.** Inspect the render, the screenshot or the output yourself before
  calling a visual fix good.
- **Inventing instead of asking.** When data, a layout or a rule is missing, ask the agent or
  person who owns it instead of making up a stand-in.
- **Walls of text in docs.** Summary first, short sections, tables and lists.
