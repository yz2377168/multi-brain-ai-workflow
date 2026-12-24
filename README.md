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

Disclosure: if you redeem one of my codes, we both get 1B Muse tokens, which I put toward running these jobs.

Update (Dec 24, 2026): newer Muse referral codes appear to be capped at just 3 redemptions, while older codes like mine were issued with a 30-redemption cap and still have slots left. If you are new to Muse, redeem within 48 hours of signing up (Settings → Redeem referral code); each account can redeem once.

My main code is **JMXR5O**. If it is full, try NHFTQM, then GCYBUA.
