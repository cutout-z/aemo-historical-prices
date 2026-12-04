# Handback: settled-guard-exact (2026-12-04)

PR: cutout-z/aemo-historical-prices#24, merged 31ae744. Review: claude-fable-5-2, effort high, full, round 1 (see the PR's review-record comment).

## Done
_assert_settled_history_unchanged compares exactly (rtol=0, atol=0).

## Verified
Gate 61 passed; 2 fail with the fix reverted; committed outputs/summary.csv passes; tests/validate_outputs.py exit 0 (reviewer run).

## noticed:
- L3: only pandas 2.3.3 exercised (tracked: OPEN_LOOPS "Agent backlog batch 1 review leftovers")
- L4: AGENTS.md test baseline still says 54 passed (tracked: same loop)

## outstanding:
- none
