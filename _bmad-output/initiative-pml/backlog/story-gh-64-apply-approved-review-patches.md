---
type: story
title: "Apply approved review patches for awaiting-run reject"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-gh-64-apply-approved-review-patches-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Apply approved review patches for awaiting-run reject

## Description

The squash-merged awaiting-run reject still swallows unrelated D1 constraint failures as 409, and its route and confirm-step tests stay green if the body guard or the timeout clear is deleted. Count copy is always plural, and a 404 tells the operator to confirm again. Map only a failed gate assertion and a duplicate `evidence_events.id` to conflict. Pin the bad-body and refusal tests. Use singular copy when the count is 1. On 404, close the confirm step and reload. Record the head-SQL shadowing note; do not change that SQL.

## Requirements

Verify: - `rejectAwaitingRun`'s batch catch returns `{ status: "conflict" }` only when `String(error)` contains `gate_assertion_failed` or the SQLite unique-failure text `UNIQUE constraint failed: evidence_events.id`. Every other error is rethrown. The route already maps conflict to 409 and a throw to 500 (`src/server.ts` ~476–498). Leave that mapping. - `POST /api/admin/runs/:id/reject` with body `"{not json"` or `"[]"`, from a verified operator, returns 400 and writes nothing. `{}` and an empty body stay accepted. - A 409 confirm shows `This run cannot be rejected.` and closes the confirm step. A 500 shows `Reject did not complete. The run is unchanged until you confirm it again.` and leaves the confirm step open, with the retry button enabled and no loop reload. A timeout that reloads the same run id also closes the confirm step. A 404 closes the confirm step, refetches loop status, and replaces any earlier notice with `Run ${runId} was not found. Status refreshed.` - When the count is 1, the confirm question is `Reject 1 undecided draft in {id}?`, the button is `Reject 1 draft`, and success is `Run {id} rejected. 1 draft was rejected.` Any other count stays plural.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-gh-64-apply-approved-review-patches-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
