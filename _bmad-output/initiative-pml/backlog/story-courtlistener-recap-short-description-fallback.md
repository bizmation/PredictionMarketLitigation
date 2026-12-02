---
type: story
title: "Admit CourtListener entries whose only text is a RECAP short description"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-courtlistener-recap-short-description-fallback-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Admit CourtListener entries whose only text is a RECAP short description

## Description

Staging `run-20261010-0004` (cutoff 2026-10-07) counted four dated CourtListener entries as `skippedIncomplete` with `newEntries` 0: docket `73242633` / `case-ny-cftc` #174 (2026-10-07), #175 (2026-10-08), #176 (2026-10-09), and docket `73375343` / `case-ri-furcolo` on 2026-10-07. Each has a blank top-level `description` and text only on `recap_documents[].short_description`. Furcolo's `entry_number` is null. PACER RSS never fills the long text unless someone buys the docket. Select nested RECAP `description`, `short_description`, and `attachment_number` with v4 double-underscore fields, and omit `plain_text`. If the trimmed entry description is empty, use the first non-empty document description, then the first non-empty short description. Record `descriptionSource`. Short-description-only text is labeled in both prompts and in ops evidence. **Decision (2026-10-11):** Keep the full spec. Implement on the candidate `id,entry_number,date_filed,description,recap_documents__description,recap_documents__short_description,recap_documents__attachment_number`. No authenticated curl is coming. Nested field selection is documented at https://wiki.free.law/c/courtlistener/help/api/rest/v4/query-refinement and on `DocketEntrySerializer` in https://github.com/freelawproject/courtlistener/pull/5973. Parse `recap_documents[].description`, `short_description`, and `attachment_number` defensively. Switching to a plain `recap_documents` request is a one-line change to `COURTLISTENER_FIELDS`. Run `0005` logs are the live check. A short-description-only Draft does not auto-approve (`thin_source_text`). `skippedIncomplete` stays the sum of `skippedUndated` and `skippedNoText`.

## Requirements

Verify: Order is entry `description`, then document `description`, then `short_description`. Documents sort `attachment_number` null first, then ascending, stable for ties. `descriptionSource` is `entry` | `recap_description` | `recap_short_description`. Only `recap_short_description` adds `Source text is the CourtListener short description only; the full filing text is not available` to the drafter prompt, the reviewer prompt, and ops evidence, including `draft.evaluated` when evals do not run or a tool is denied. That source also blocks YOLO auto-approve with `thin_source_text`. `docketEventId(caseId, entry.id)` stays. Null `entry_number` yields a docket URL with no `?entry=`. Undated entries count as `skippedUndated`. Dated entries with no text count as `skippedNoText`. `skippedIncomplete` is their sum. Neither is inserted into `docket_events` or `drafts`. Each polled entry logs `courtlistener_entry` with counts and enums only.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-courtlistener-recap-short-description-fallback-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
