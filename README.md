# Multi-brain AI workflow with Muse, ChatGPT, Codex, and a GitHub blackboard

I use this multi-agent workflow for a premarket brief, price monitoring, and syncing my kids’ learning progress. Each job runs on a schedule, and it works because no single model is asked to do everything.

## Architecture

| Participant | Job |
|---|---|
| Muse (orchestrator) | Assign work, read the results, and decide what needs another pass. |
| ChatGPT Plus | Design a solution or write a long-form draft. |
| Codex on my Mac mini | Implement the design and return the code change. |
| Claude | Review code changes against the original design. |
| Gemini | Give designs and prose an independent second read. |

## Task and result packets

Start with two Markdown files. Give the task one owner and use the same ID in both filenames. In this example, a satellite account collects the task, and Codex performs the implementation.

### Task packet · tasks/quote-status.md

```yaml
id: quote-status
owner: <assigned satellite>
worker: Codex
input: <monitor source path and base commit>
goal: Distinguish an unchanged price from a missing quote.
checks:
  - Two equal numeric prices must produce "unchanged".
  - A missing current quote must produce "unavailable".
deliverable: Diff and output for both checks.
```

### Result packet · results/quote-status.md

```yaml
id: quote-status
tested_revision: <commit>
diff: <link to the change>
replay: <test command or steps>
observed:
  equal_prices: <actual output>
  missing_quote: <actual output>
open_items: <failed or unrun checks, if any>
```

## Independent review

Give Claude the original task, the diff, and the raw output from the tested revision. Ask for a verdict on whether the change is correct, not for a rewrite. The result is accepted only when the same input produces the same verdict on a second run.

For a writing task, send the brief and draft straight to Gemini for review. This division leaves my free Muse allowance for assigning work and resolving disagreements.

## Support / Referral

Any referral tokens I receive will go toward running these Muse jobs. Each code can be redeemed up to 30 times in total, for 1B tokens per redemption.

My main code is JMXR5O. Next: NHFTQM, GCYBUA. Backups: IAEJZ7, XPR6ZB, PYFAZ8, H6R2U6, and NYZU39.
