---
type: story
title: "Admin latest-run reconcile"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-admin-latest-run-reconcile-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Admin latest-run reconcile

## Description

Operators can reconcile an open accounting issue only by calling `POST /api/admin/llm-calls/:id/reconcile`. The admin latest-run card's accounting disclosure is read-only, and `GET /api/admin/loop` does not return operation id or version. Add a Reconcile form inside that disclosure for each operation with an open `issue`, posting the existing body through the existing admin fetch helper. Expose the evidence operation rows on the loop GET. Do not change reconciliation rules.

## Requirements

Verify: Match `ReconciliationInputSchema` exactly. Actor stays the Access operator (`credentials: "same-origin"`, `content-type` and `accept` JSON, `fetchWithTimeout`, `ADMIN_POST_TIMEOUT_MS`), same as `rejectRun`. `requestId` is a fresh `crypto.randomUUID()` per submit. `expectedVersion` is that row's numeric `version`. `originalUsd` is sent only for `confirmed_charge` and must match `/^\d+(?:\.\d+)?$/`. `confirmed_no_charge` omits the key. `evidenceReference` and `note` are required, trimmed, and labeled public in visible text. Confirm step names the operation id, the decision, and the charge amount (no-charge states that no USD amount is sent). Failure shows the JSON `message` and leaves the form open with values kept. Success shows a confirmation and reloads `GET /api/admin/loop`. Buttons are `type="button"` with no `accesskey`. Base the branch on `origin/main` `78542383c7b32dffa33272e9d9f91f4a4ca44420`.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-admin-latest-run-reconcile-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
