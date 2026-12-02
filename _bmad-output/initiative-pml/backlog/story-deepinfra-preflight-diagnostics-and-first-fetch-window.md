---
type: story
title: "Diagnose DeepInfra cost-policy failures and cap the first docket fetch"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-deepinfra-preflight-diagnostics-and-first-fetch-window-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Diagnose DeepInfra cost-policy failures and cap the first docket fetch

## Description

Run `run-20261010-0003` (main `5ee23f6`) stored 335 drafts as `evals_not_run` with basis `Evaluation did not complete: cost_policy_invalid`, and spent $0. The DeepInfra policy is valid through `2026-10-11T19:10:00Z`, and a desktop `/models/list` fetch passes. The Worker catch hides the cause. With no stored events, `sources.published_at` reaches back to `2025-11-28`, so a later success still reserves about 16 cents a call against the USD 1 cap. Keep code `cost_policy_invalid`, name the stage, and record the failure on the error, the draft basis, and one log. Send a User-Agent and `Accept: application/json` on the catalog request. On the `source_published_at` path only, use the later of that baseline and `FIRST_FETCH_WINDOW_DAYS` (default 7) before the ET run date.

## Requirements

Verify: Stages are `policy_lookup`, `policy_model_mismatch`, `deepinfra_preflight`, `openrouter_preflight`, and `revalidate_before_inference`. Basis and `GatewayError` message are `cost_policy_invalid: <stage>`, plus ` (http <status>)` when a status exists. Example: `cost_policy_invalid: deepinfra_preflight (http 403)`. Siblings stopped by that error use the same basis. Detail and one `console.warn` object also include a caught error's name and message, HTTP status, a whitespace-collapsed body prefix of at most 180 characters, and the failed field. No secrets, keys, or headers. Catalog headers are `User-Agent: PredictionMarketLitigation/0.1.0 (+https://predictionmarketlitigation.com)` and `Accept: application/json`; `redirect: "error"` stays. `FIRST_FETCH_WINDOW_DAYS` is an optional Worker var, default 7. An integer from 1 through 30 is used, including a leading zero. A larger integer, or any other set value, falls back to 7 and the log includes that rejected text. Unset uses 7 with no log. `wrangler.jsonc` has no `vars` block, so the code default is the convention. The run date is the `America/New_York` date of `deps.now()`. The cutoff is the later of `published_at` and that date minus the window, inclusive for the client filter, pagination stop, and `date_filed__gte`. The summary adds `effectiveCutoff` and `olderEntriesNotRequested: true`. `date_filed__gte` is that cutoff, so older rows are not requested. A row that still comes back before the cutoff is not drafted. The `MAX(occurred_at)` path and a null baseline stay unchanged. A budget ceiling hit during evaluation marks the in-progress and remaining drafts `evals_not_run`, settles completed calls, opens no new reservation, leaves the run `stopped` rather than `failed`, and leaves reserved cents, uncertain cents, and accounting issues at zero.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-deepinfra-preflight-diagnostics-and-first-fetch-window-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
