# Re-review brief (fix rounds)

After `CHANGES REQUIRED` and a fix, review only the fix. Run it on Haiku
(`model: haiku` on the `my-reviewer` call) or the second-opinion model, not as a full new review.

```text
Re-review a fix on branch <branch>: only `git diff <old-sha>..<new-sha>`.

The blocking findings it should address (verbatim from the last review):
1. <file:line: finding>
2. <file:line: finding>

Check: is each finding fixed, and did the fix break anything nearby? Nothing else.
Read-only; never check anything out. Verdict: APPROVED or CHANGES REQUIRED, with the
finding numbers.
```
