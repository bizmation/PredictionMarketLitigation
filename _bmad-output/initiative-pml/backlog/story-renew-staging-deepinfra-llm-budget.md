---
type: story
title: "Renew the staging DeepInfra LLM budget period"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-renew-staging-deepinfra-llm-budget-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Renew the staging DeepInfra LLM budget period

## Description

Staging period `acceptance-3-36-deepinfra-20261004` ends at `2026-10-11T19:10:00.000Z`. After that, `pml-build` has no reviewed DeepInfra budget. Patrick ruled at 10:07 AM ET on 2026-10-11, verbatim: "Accept Epic 3 with open items, mark 3.37 and Epic 3 done, apply the recommended action-item changes, and renew the staging DeepInfra budget at $1 for 7 days on V4-Flash." One append-only migration inserts `staging-deepinfra-v4flash-20261011` at 100 cents for `deepseek-ai/DeepSeek-V4-Flash`. Start `2026-10-11T19:10:00.000Z` (old end, not earlier). End `2026-10-18T00:10:57.000Z`, `min(start + 7 days, validUntil)` in `COST_POLICIES` (`src/pipeline/ai/costPolicy.ts`). That is 18h 59m 3s (about 19 hours) short of 7 days. After `validUntil`, runs fail with `cost_policy_invalid` until a reviewed V4-Flash refresh.

## Requirements

Verify: Insert only. Leave the old period unchanged. Bounds are 24-character UTC (`YYYY-MM-DDTHH:mm:ss.sssZ`); start inclusive, end exclusive, so `19:10:00.000Z` belongs only to the new row. Insert only when `gateway_config.id = 'current'` already names `deepseek-ai/DeepSeek-V4-Flash` (staging does; a production catch-up stays on the Workers AI seed and this insert no-ops). Replay is a no-op (`NOT EXISTS` on the new id). Ruling quote and 10:07 AM ET timestamp go in the migration comment and here. Log the refresh in `deferred-work.md` before 2026-10-17.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-renew-staging-deepinfra-llm-budget-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
