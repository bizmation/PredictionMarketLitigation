---
type: story
title: "Reject every undecided draft in an awaiting Run"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-reject-awaiting-run-batch-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Reject every undecided draft in an awaiting Run

## Description

Admin can reject only one draft (`POST /api/admin/drafts/:id/decision`). Run `run-20261010-0003` is `awaiting` with 335 drafts, and it stays there until `finalizeDecidedRunStmt`, so admission refuses that date. A run-level reject. One D1 batch rejects every undecided current-head draft, writes one public evidence row, and moves the Run to `rejected` through the existing terminal path. Nothing is published.

## Requirements

Verify: - `POST /api/admin/runs/:id/reject` only, behind `requireOperator`. Cookie-only `CF_Authorization` must not authorize it. No public or token path. - Only while the Run is `awaiting`. Same decision columns as a per-draft reject. `reject_reason` stays null. `reject_reason_private` is the fixed sentence `Rejected with the Run.` That sentence stays off every public payload. Exactly one public evidence row: run id, rejected count, operator display identity, time. A repeat writes no second row. - After reject, a finished settled admission lets a new Run through for that date: the check at `dailyRun.ts:270-282` does not return conflict. `reservedCents`, `uncertainCents`, or `accountingIssueCount` above zero still block (`dailyRun.ts:274-279`; `settled` and `date_admission` in `runAdmissionRepo.ts:27-28` and `:66-70`). Batch reject does not clear them. Story 3.36 stays `in-progress`.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-reject-awaiting-run-batch-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
