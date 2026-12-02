---
type: story
title: "Retry a CourtListener request timeout and narrow the docket window"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-courtlistener-request-timeout-retry-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Retry a CourtListener request timeout and narrow the docket window

## Description

Staging Run `run-20261010-0002` failed about 192s in because the CourtListener request for docket `73242633` hit the 12s per-request limit. That timeout fails the whole source, so zero drafts become Run `failed`. The 3.38 budgets did not fire, and Observability had no log. Retry that timeout through `pace`, record it in evidence and one structured log, and give CourtListener its own 20s request timeout. Add `date_filed__gte` only at the baseline date pagination already stops on.

## Requirements

Verify: Retry a `TimeoutError` through `pace(0)` up to 3 attempts. Pace keeps 15s start spacing, the 6-minute wait budget, and the 8-minute poll deadline. An exhausted timeout with no 429 on that request is `source.skipped` `reason: "timeout"` with no `status`. The skip and one console object include kind `docket-entries`, docket, elapsed ms, `timeoutMs`, and attempt. The CourtListener request timeout is 20000 and is the poll margin. The shared fetch timeout stays 12000. Set `date_filed__gte` to the baseline date `fetchEntries` already uses (`oldest >= baseline`; keep `date >= baseline`), taken from `MAX(occurred_at)` or `sources.published_at`. No new checkpoint and no shifted date. A null baseline sends no filter. Follow `next` and the 5-page cap.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-courtlistener-request-timeout-retry-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
