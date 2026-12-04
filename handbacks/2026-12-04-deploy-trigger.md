---
project: aemo-historical-prices
agent: claude
branch: docs/deploy-trigger
pr: cutout-z/aemo-historical-prices#23
status: merged cf0fffd1d
closes: [c74fbd0fc3a8a84c8, c02506439affa010a]
noticed:
  - "Scratch repo -> done: deleted by the owner"
  - "monthly-update deploy path still not run -> blocked: running it re-runs the data pipeline; test on its next real use"
outstanding: []
---

## What changed
The Deploy trigger row in AGENTS.md now lists both manual ways to start a deploy.

## Evidence
Row compared with deploy-pages.yml:3-11 and monthly-update.yml. Review: "Verdict: pass", claude-fable-5-2 high, full, round 1, head a0fbd5d. The later commit is lead-checked in a PR comment.

## Rulings
Ruling: naming monthly-update.yml in the row falls inside the owner's yes to make that row match reality; if wrong: one phrase to remove.
