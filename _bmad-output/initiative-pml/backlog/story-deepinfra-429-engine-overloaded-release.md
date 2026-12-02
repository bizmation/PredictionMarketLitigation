---
type: story
title: "Release a DeepInfra 429 engine_overloaded chat without blocking the LLM period"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-deepinfra-429-engine-overloaded-release-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Release a DeepInfra 429 engine_overloaded chat without blocking the LLM period

## Description

Staging worker `7d6851ff` (main `e2d0d3d`) revised `de-case-nv-assad-9th-457656684`. Drafter `bc41ae9d` settled. Reviewer `26ec8765` came back in 417ms as HTTP 429 `engine_overloaded` with headers. `complete()` stored `uncertain` / `provider_outcome_unknown`, and that 16-cent issue blocks `llm_period_admission` for the whole period. Retry only that refusal inside the DeepInfra chat closure, under the one reservation. If the closure gives up on that same refusal, release with no issue and evidence reason `provider_definite_refusal`. Patrick approved this exception at 7:51 PM ET on 2026-10-10. Every other failure stays uncertain.

## Requirements

Verify: Release (`issue` null, `liability_cents` 0) only when the chat response exists, `status` is 429, and `jsonApiError` `errorCode` is `engine_overloaded`. Evidence is `{ reason: "provider_definite_refusal", status, errorCode, aigLogId }` (`aigLogId` from `cf-aig-log-id` when present). New repo function, not `releaseBeforePaidInvocation`. Retry only this case, in the chat closure, on that same row. At most three HTTP attempts. Backoff 5s, then 15s, then 30s. Do not start an attempt when less than 80s of the 120s chat deadline would remain after that backoff. Log every attempt: attempt number, `elapsedMs`, `status`, `errorCode`, `aigLogId`. Both docs name this exception and Patrick's approval on 2026-10-10. The release is its own commit.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-deepinfra-429-engine-overloaded-release-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
