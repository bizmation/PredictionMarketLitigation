---
type: story
title: "DeepInfra provider option for 3.36"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-deepinfra-provider-option-plan.md
after: []
hitl: false
risk: low
refined: false
---

# DeepInfra provider option for 3.36

## Description

Patrick now wants DeepInfra instead of OpenRouter for 3.36, specifically `zai-org/GLM-5.3-Flash`, and authorizes only USD 1 total for acceptance. The production provider registry cannot select DeepInfra. Add DeepInfra as another selectable role provider through Cloudflare AI Gateway, preserving existing Workers AI and OpenRouter options, central reservations/settlement and truthful public cost evidence. Implement and test provider capability now; live acceptance remains incomplete until a DeepInfra key is securely provisioned and actual inference succeeds.

## Requirements

Verify: Use exact selected model; seven-day reviewed cost validity; 2,048 maximum output tokens; text-only standard service (no paid tools, media, priority, flex or automatic retries). Disable reasoning via documented `reasoning_effort: none` for bounded structured output and never use reasoning text as content. Use undiscounted rates for the conservative bound. Live campaign must be capped at 100 cents across Runs by real D1 period accounting before activation; per-Run default also 100 cents. Preserve existing provider policies unchanged, including their expiry. Missing/invalid response usage retains liability; DeepInfra token-based costs must remain labeled estimates, never claim its `estimated_cost` is an actual charge. Secret-free public evidence and fail-closed registration/preflight.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-deepinfra-provider-option-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
