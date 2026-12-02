---
type: story
title: "Switch every LLM role to DeepSeek-V4-Flash"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-switch-llm-roles-to-deepseek-v4-flash-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Switch every LLM role to DeepSeek-V4-Flash

## Description

Staging revises fail because `zai-org/GLM-5.3-Flash` has no `can-disable-reasoning` tag, so reasoning-off is ignored and `parseJson` cannot read the JSON after the thinking text. Patrick ruled at 8:05 PM ET on 2026-10-10 that every role uses `deepseek-ai/DeepSeek-V4-Flash`. Add a reviewed DeepInfra policy from the live catalog, point preflight and `gateway_config` at that model, and parse DeepInfra replies by dropping complete `<think>` blocks and taking the last JSON object.

## Requirements

Verify: Leave the GLM policy row in place. `inputTokens` is the live catalog `max_tokens`. Each rate is the highest of the listed price and the cache-read/write prices on that side. `verifiedAt`/`validUntil` are a fresh seven-day window, and `sources` includes the catalog URL. Preflight checks the catalog row against the policy for the configured model and fails closed when a compared price is above the policy or `max_tokens` is below `inputTokens`. Null or absent `pricing.discount`, and non-null priority, flex, or cache fields, are allowed. Migration `0024` updates `gateway_config` only when `roles_json` already contains `zai-org/GLM-5.3-Flash`, so production's 0017 Workers AI seed no-ops. Tolerant parsing is DeepInfra-only. `provider_call_degraded` still fires when `finish_reason` is not `stop`. Append the 2026-10-10 note; do not change 3.37's acceptance bullets or older migrations.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-switch-llm-roles-to-deepseek-v4-flash-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
