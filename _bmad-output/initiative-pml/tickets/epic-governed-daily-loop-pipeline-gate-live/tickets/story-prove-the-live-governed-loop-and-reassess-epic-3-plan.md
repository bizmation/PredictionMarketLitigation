---
title: '3.37 — Prove the live governed loop and reassess Epic 3'
type: chore
created: '2026-10-11'
status: done
route: 'dispatch'
baseline_commit: '44afaf459976f9013635e9f6c52838e27c1c0b0e'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-pml/archive-v6/epic-3-context.md'
  - '{project-root}/_bmad-output/initiative-pml/tickets/epic-governed-daily-loop-pipeline-gate-live/tickets/story-verify-the-corrected-staging-run-and-gateway-plan.md'
  - '{project-root}/_bmad-output/initiative-pml/deferred-work.md'
  - '{project-root}/_bmad-output/initiative-pml/archive-v6/epic-3-retro-2026-09-22.md'
ticket: 37
baseline_revision: 44afaf459976f9013635e9f6c52838e27c1c0b0e
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Epic 3 is not accepted until a real docket change on staging goes from source through Patrick's named approval to exactly one published F1 row, with matching public Evidence, and a fresh retrospective judges that result. `run-20261010-0003` cannot serve: it was rejected, its drafts never received a model call, and nothing was published. `run-20261010-0004` was empty.

**Approach:** Reuse `run-20261010-0005` on `pml-build` (status `awaiting`, six undecided drafts, model `deepseek-ai/DeepSeek-V4-Flash` for every role). Patrick himself decides the named draft and the other five. No agent approves, rejects, or publishes. Then append an Epic 3 reassessment and close the nine action rows only with linked evidence.

## Boundaries & Constraints

**Always:** Staging only (`pml-build`, D1 `9e83494a-016e-4bff-9e07-7fca3a159a83`, hosts `build.predictionmarketlitigation.com` and `ops-build.predictionmarketlitigation.com`). Publish at most one of the six undecided `run-20261010-0005` heads, and only the draft Patrick names. Record his Access display name as `decidedBy`. Capture the evidence in the I/O matrix after he acts. The retrospective keeps the 2026-09-22/24 rejected verdict as history and draws open items from `deferred-work.md`, including R13, R14, the Furcolo citation tweak, and the thin-source deferral added with this spec.

**Never:** Approve or publish by an agent, YOLO, steering, or a scripted decision POST. Edit the draft body. Start another Run. Call DeepInfra again. Deploy, migrate, or touch production `pml`. Treat plan approval as approval of the legal text. Use `run-20261010-0003` or `0004`. Batch-reject after any head is approved. Silently close a retro action, mark Epic 3 done, or open Epic 4 without the publication evidence and an accepted verdict.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Named approval | Patrick clicks Approve on the Illinois draft in staging admin Review drafts, after the other five current heads are already rejected, default field checks left as loaded, body not edited | One staging `docket_events` row `de-case-il-cftc-481187549`, source `src-de-case-il-cftc-481187549`, case `updated_at` only, `kind`/`favors` follow the checks he left, provenance `human`. Run becomes `published` in that same batch. Public `gate.decided` names the draft, his display name, and `approvedText` | 409 conflict or not-ready: refresh, do not retry blindly, leave F1 unchanged |
| Five left awaiting | Illinois draft approved while any other current head is still undecided | That one F1 write still happens. Run stays `awaiting` because `finalizeDecidedRunStmt` requires zero undecided current heads | Do not claim a final published Run |
| Batch reject first | Manage runs → Reject this run, while every head is undecided | All six rejected with private reason `Rejected with the Run.` No `gate.decided`, no F1. Run becomes `rejected` | Cannot be combined with publishing the Illinois draft |
| Batch reject after approval | Same control after any approved or edited head | HTTP 409 `Run cannot be rejected.` (`reject_run_unpublished`). The approved row stays | Reject the other heads one by one from Review drafts |
| Steering revise | A steering turn on any 0005 draft | Paid drafter/reviewer calls. Not an approval and not this story | Do not do this. Period `acceptance-3-36-deepinfra-20261004` ends 2026-10-11T19:10:00Z; 12¢ of the 100¢ cap is already settled. Approval and per-draft reject make no model call |

## Decisions

Patrick chose option A for both questions at 9:01 AM ET on 2026-10-11, relayed by PML Eng Manager. He kept the full spec. His exact words:

> I approve draft d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187549 by clicking Approve on https://build.predictionmarketlitigation.com/admin#queue, leaving the loaded field checks unchanged and not editing the body. I'll reject the other five privately first with 'Not the named 3.37 publication.'

The other five are `d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548`, `d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-480884781`, `d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-481007743`, `d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-481153828`, and `d:run-20261010-0005:CourtListener:docket_events:de-case-ri-furcolo-480886814`. Private means the checkbox that stores `reject_reason_private` and leaves the public reason null. Loaded checks at threshold 70 are `kind` and `favors`. Patrick performs every click. No agent calls the admin API.

</frozen-after-approval>

## Code Map

- `src/surfaces/admin/ApprovalQueue.tsx` — Review drafts. Approve posts `{ action: "approve", acceptedFields }`. Reject posts `{ action: "reject", rejectReason, private }`. Do not change this file.
- `src/surfaces/admin/LoopControls.tsx` — Manage runs. Reject this run posts `{}` to `/api/admin/runs/:id/reject`. Do not change this file.
- `src/pipeline/gate/approval.ts` — `decide` is the only F1 writer. `RUN_REJECT_PRIVATE_REASON` is `Rejected with the Run.` `rejectAwaitingRun` writes no F1 and no per-draft `gate.decided`, and asserts `reject_run_unpublished`.
- `src/shared/db/repos/runsRepo.ts` — `finalizeDecidedRunStmt` sets `published` only when no current head is undecided and at least one head is approved or edited; otherwise `rejected`.
- `src/pipeline/gate/f1Apply.ts` — approve inserts `sources` and `docket_events`. Empty `statePatch` updates `cases.updated_at` only. `kind` and `favors` publish only when accepted.
- `src/pipeline/gate/yoloPolicy.ts` — `isThinSourceText` matches only `recap_short_description`. Do not change it here; the deferral is in `deferred-work.md`.
- `src/pipeline/steering/submitTurn.ts` — revise path. It cannot publish. Do not call it.
- `_bmad-output/initiative-pml/archive-v6/epic-3-retro-2026-09-22.md` — append the reassessment. Do not rewrite the rejected history.
- `_bmad-output/initiative-pml/archive-v6/sprint-status.yaml` — nine rows. Eight are `done`. `epic-3-retro-item-17-deploy-current-main-to-pml-build-after-t` is still `in-progress` with a stale note. `epic-3-retro-live-governed-loop-acceptance` is `open`.
- `.agents/skills/bmad-retrospective/scripts/sprint_status.py` — use this script to record the verdict and action status. Do not hand-edit those keys.

## Tasks & Acceptance

**Execution:**
- [ ] `src/surfaces/admin/ApprovalQueue.tsx` -- no code change. After Patrick's answers are locked, he performs the recorded queue actions on `https://build.predictionmarketlitigation.com/admin#queue` while signed in. An agent does not click Approve or Reject.
- [x] `_bmad-output/initiative-pml/tickets/epic-governed-daily-loop-pipeline-gate-live/tickets/story-prove-the-live-governed-loop-and-reassess-epic-3-plan.md` -- append the evidence below under Implementation Notes: decision response outcome, `decidedBy`, public `gate.decided` ids, Run status, the new `docket_events` and `sources` ids, staging tracker and ops URLs with HTTP status, spend still 12¢, and production brochure hashes unchanged from `bffcd5c604008e866cc2d71a0b9aa74478ba024167898f45fc910f3f0d41b270`.
- [ ] `_bmad-output/initiative-pml/archive-v6/epic-3-retro-2026-09-22.md` -- append a 2026-10-11 reassessment with the retrospective sections (epic summary, findings sourced from `deferred-work.md` and this evidence, dispositions, action items, verdict). Keep prior findings. Do not auto-apply fixes.
- [ ] `.agents/skills/bmad-retrospective/scripts/sprint_status.py` -- `update --file` the sprint status `--epic 3 --set-action-status` for `epic-3-retro-item-17-deploy-current-main-to-pml-build-after-t` (close from the 3.36 `run-20261010-0005` record) and `epic-3-retro-live-governed-loop-acceptance` (close only from this publication). Pass `--verdict` and `--ref` pointing at the retro. The script does not store the verdict or change `epic-3`. Set `epic-3: done` in `sprint-status.yaml` only when that verdict is `accepted` or `accepted-with-open-items`. Leave `epic-4: backlog` and do not start a story 4.x. A rejected verdict leaves `epic-3: in-progress` and names the blocker in the retro.

**Acceptance Criteria:**
- Given `run-20261010-0005` was `awaiting` with six undecided drafts and no matching `docket_events` row, when the 2026-10-11 queue actions are read back, then staging has exactly one new docket event for entry 101 (`481187548`), the other five heads are rejected with the public reason `dev`, the Run is `published`, and production hashes are unchanged. The 2026-10-11 change-log entry records this publication and the mix-up against the frozen 9:01 AM ET wording.
- Given that evidence, when the reassessment is appended, then each of the nine action rows is `done` only with a linked note, or stays open with the blocker named, and Epic 4 does not start unless the verdict accepts Epic 3.

## Implementation Notes

Read-only checks after Patrick's clicks, 2026-10-11. No admin API call was made. The 9:01 AM ET plan stays in the frozen Decisions section. What published is entry 101, recorded in the change log and the Observed column. Spend is 12¢. `llm_calls` for this Run is 12.

**Staging D1** `pml-build` `9e83494a-016e-4bff-9e07-7fca3a159a83`, read-only. These are the post-ruling reads for entry 101 (`481187548`). The 9:01 AM ET plan had named `481187549`.

```sql
SELECT id, outcome, decided_by, reject_reason, reject_reason_private, decided_at
  FROM drafts WHERE run_id = 'run-20261010-0005' ORDER BY id;
SELECT id, status, spend_cents, completed_at FROM runs WHERE id = 'run-20261010-0005';
SELECT id, case_id, occurred_at, kind, favors, provenance_kind, source_id
  FROM docket_events WHERE id = 'de-case-il-cftc-481187548';
SELECT id, owning_table, owning_id, tier FROM sources WHERE id = 'src-de-case-il-cftc-481187548';
SELECT id, seq, event, created_at, json_extract(payload_json, '$.draftId') AS draft_id
  FROM evidence_events
  WHERE run_id = 'run-20261010-0005' AND event IN ('gate.decided','run.completed')
  ORDER BY seq;
SELECT COUNT(*) AS llm_calls FROM llm_calls WHERE run_id = 'run-20261010-0005';
SELECT id, event, created_at FROM evidence_events
  WHERE run_id = 'run-20261010-0005'
    AND event IN ('steering.turn','steering.applied');
SELECT id, role, created_at FROM llm_calls
  WHERE run_id = 'run-20261010-0005' AND created_at > '2026-10-11T13:01:00.000Z';
SELECT id, role, state, created_at FROM llm_operations
  WHERE run_id = 'run-20261010-0005' AND created_at > '2026-10-11T13:01:00.000Z';
SELECT d.outcome, d.edited_body,
       d.body = e.description AS published_equals_full_body,
       e.description = json_extract(d.diff_json, '$.description') AS published_equals_diff_description,
       d.body = (
         json_extract(d.diff_json, '$.context.caption') || ' — docket entry ' ||
         json_extract(d.diff_json, '$.entryNumber') || ', filed ' ||
         json_extract(d.diff_json, '$.occurredAt') || ': ' || e.description
       ) AS body_equals_caption_plus_published
  FROM drafts d
  JOIN docket_events e ON e.id = d.target_entity_id
 WHERE d.id = 'd:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548';
SELECT json_extract(payload_json, '$.approvedText') = (
         SELECT body FROM drafts
          WHERE id = 'd:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548'
       ) AS approved_text_equals_body
  FROM evidence_events
 WHERE run_id = 'run-20261010-0005' AND event = 'gate.decided'
   AND json_extract(payload_json, '$.draftId')
       = 'd:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548';
```

**Public surfaces** (GET only):

- `https://ops-build.predictionmarketlitigation.com/api/runs/run-20261010-0005` — status, spend, drafts, `gate.decided`, `run.completed`, `llmCalls` length.
- `https://ops-build.predictionmarketlitigation.com/runs/run-20261010-0005` — HTTP status of the ops page.
- `https://build.predictionmarketlitigation.com/api/cases/case-il-cftc` — `docketEvents` contains `de-case-il-cftc-481187548`.
- `https://build.predictionmarketlitigation.com/api/developments` — the seven newest events. Entry 101 is present when it is among them.
- `https://ops-build.predictionmarketlitigation.com/api/drafts` — the five rejects may appear with a null public reason; the approved draft is not in this list.
- Production `https://predictionmarketlitigation.com/` and `https://ops.predictionmarketlitigation.com/` — SHA-256 of each body.

### Evidence table

Expected is the 9:01 AM ET plan. Observed is the read-only result.

| Check | Expected | Observed |
|---|---|---|
| IL 101 `d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548` | `rejected`; private reason `Not the named 3.37 publication.` | `approved` at `2026-10-11T13:06:14.950Z`; `decided_by` Patrick; `edited_body` null; `reject_reason` null; `acceptedFields` `kind`, `favors` |
| NY 174 `d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-480884781` | private reject | `rejected` at `2026-10-11T13:03:28.652Z`; public `reject_reason` `dev`; `reject_reason_private` null |
| NY 175 `d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-481007743` | private reject | `rejected` at `2026-10-11T13:03:21.810Z`; public `reject_reason` `dev`; `reject_reason_private` null |
| NY 176 `d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-481153828` | private reject | `rejected` at `2026-10-11T13:03:16.449Z`; public `reject_reason` `dev`; `reject_reason_private` null |
| Furcolo `d:run-20261010-0005:CourtListener:docket_events:de-case-ri-furcolo-480886814` | private reject | `rejected` at `2026-10-11T13:03:04.239Z`; public `reject_reason` `dev`; `reject_reason_private` null |
| IL 102 `d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187549` | `approved`; `acceptedFields` `kind`, `favors`; body not edited; `decidedBy` Patrick | `rejected` at `2026-10-11T13:03:34.656Z`; public `reject_reason` `dev`; `reject_reason_private` null; `edited_body` null |
| `docket_events` | one row `de-case-il-cftc-481187549`; `kind` `procedural-order`; `favors` `none` | one new row among the six ids: `de-case-il-cftc-481187548`; `kind` `other`; `favors` `none`; `provenance_kind` `human`; `published_at` `2026-10-11T13:06:14.950Z` |
| `sources` | `src-de-case-il-cftc-481187549` | `src-de-case-il-cftc-481187548`; `owning_table` `cases`; `owning_id` `case-il-cftc`; `tier` `tier1` |
| `gate.decided` and `run.completed` | ids for the entry 102 approval and run completion | six `gate.decided` rows, all `decidedBy` Patrick, then `run.completed`. Furcolo `gate-decided-d:run-20261010-0005:CourtListener:docket_events:de-case-ri-furcolo-480886814` seq 27 at `2026-10-11T13:03:04.239Z`. NY 176 `gate-decided-d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-481153828` seq 28 at `2026-10-11T13:03:16.449Z`. NY 175 `gate-decided-d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-481007743` seq 29 at `2026-10-11T13:03:21.810Z`. NY 174 `gate-decided-d:run-20261010-0005:CourtListener:docket_events:de-case-ny-cftc-480884781` seq 30 at `2026-10-11T13:03:28.652Z`. IL 102 `gate-decided-d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187549` seq 31 at `2026-10-11T13:03:34.656Z`. IL 101 `gate-decided-d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548` seq 32 at `2026-10-11T13:06:14.950Z`. `run.completed` id `run-completed-run-20261010-0005` seq 33 at `2026-10-11T13:06:14.950Z` |
| Staging `/api/developments` | entry 102 only if it is among the seven newest | `GET https://build.predictionmarketlitigation.com/api/developments` HTTP 200, 7 items. First item `de-case-il-cftc-481187548` (`case-il-cftc`, occurredAt `2026-10-08`). `481187549` is absent |
| Run `run-20261010-0005` | `published`; spend 12; `llm_calls` 12 | `published`; `spend_cents` 12; `llm_calls` 12 |
| Public tracker | case API lists entry 102; ops run page HTTP 200 | `GET https://build.predictionmarketlitigation.com/api/cases/case-il-cftc` has `de-case-il-cftc-481187548` and not `481187549` (1 docket event). Ops run page HTTP 200 |
| Production isolation | both brochure hashes `bffcd5c604008e866cc2d71a0b9aa74478ba024167898f45fc910f3f0d41b270` | both `https://predictionmarketlitigation.com/` and `https://ops.predictionmarketlitigation.com/` HTTP 200, 49404 bytes, SHA-256 `bffcd5c604008e866cc2d71a0b9aa74478ba024167898f45fc910f3f0d41b270` |
| Steering and paid calls after 13:01Z | zero `steering.turn` and `steering.applied`; zero `llm_calls` and `llm_operations` after `2026-10-11T13:01:00.000Z` | steering events 0; `llm_calls` after the cutoff 0; `llm_operations` after the cutoff 0 |
| Published text vs approved draft body | `approved`; `edited_body` null; published description equals the description inside `drafts.body`; `approvedText` equals `drafts.body` | See the body check below. `published_equals_full_body` 0; `published_equals_diff_description` 1; `body_equals_caption_plus_published` 1; `approved_text_equals_body` 1 |

**Body check** on the approved draft `d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548`, joined to `docket_events` on `target_entity_id`. Read-only D1 `pml-build` `9e83494a-016e-4bff-9e07-7fca3a159a83`:

```sql
SELECT d.outcome, d.edited_body IS NULL AS edited_null,
       d.body = e.description AS published_equals_full_body,
       e.description = json_extract(d.diff_json, '$.description') AS published_equals_diff_description,
       d.body = (
         json_extract(d.diff_json, '$.context.caption') || ' — docket entry ' ||
         json_extract(d.diff_json, '$.entryNumber') || ', filed ' ||
         json_extract(d.diff_json, '$.occurredAt') || ': ' || e.description
       ) AS body_equals_caption_plus_published
  FROM drafts d
  JOIN docket_events e ON e.id = d.target_entity_id
 WHERE d.id = 'd:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548';
```

Result: `outcome` `approved`, `edited_null` 1, `published_equals_full_body` 0, `published_equals_diff_description` 1, `body_equals_caption_plus_published` 1. `docket_events` has no `body` column. `description` is the entry text. `drafts.body` is the caption line plus that text, and that concatenation matches byte for byte. A second read of `gate.decided` for this draft has `json_extract(payload_json, '$.approvedText')` equal to `drafts.body` (`approved_text_equals_body` 1), `decidedBy` Patrick, and `acceptedFields` `["kind","favors"]`.

## Spec Change Log

**2026-10-11.** Patrick meant to approve Illinois entry 102, draft `d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187549`. He rejected that draft at `2026-10-11T13:03:34.656Z` and approved Illinois entry 101, draft `d:run-20261010-0005:CourtListener:docket_events:de-case-il-cftc-481187548`, at `2026-10-11T13:06:14.950Z`. The approval is unedited. `decided_by` is Patrick. All five rejects use the public reason `dev` and `reject_reason_private` null, so `dev` is on the staging evidence page. At 9:12 AM ET (13:12Z) he ruled: "Accept entry 101 as the 3.37 publication, with an honest note on the mix-up."

The evidence table records that publication: one new `docket_events` row `de-case-il-cftc-481187548` (`kind` `other`, `favors` `none`, `published_at` `2026-10-11T13:06:14.950Z`). The Run is `published`. Period spend is unchanged at 12 cents. No steering events and no `llm_calls` after `2026-10-11T13:01:00Z`. Both production hashes are `bffcd5c604008e866cc2d71a0b9aa74478ba024167898f45fc910f3f0d41b270`.

This note avoids treating entry 102 as the published row and avoids hiding the public reject reason. KEEP the 9:01 AM ET frozen wording verbatim. The Epic 3 retrospective and `epic-3: done` stay out of this pull request; they run after it merges.

**2026-10-11, code review.** AC1, outside the frozen block, now names entry 101 (`481187548`) and the five public `dev` rejects, and points at the change-log entry above. The Implementation Notes queries for `docket_events`, `sources`, the body compare, and `approvedText` filter on `481187548`. Added the `sources` row (`owning_id` `case-il-cftc`, `tier` `tier1`), the `gate.decided` and `run.completed` evidence ids, and the staging `/api/developments` result. `epic-3-context.md` is restored to the `main` copy. The frozen 9:01 AM ET wording is unchanged.

## Review Triage Log

## Design Notes

Patrick adopted reject-then-approve on Review drafts on 2026-10-11. Batch reject and a single publication cannot both happen: the batch endpoint refuses as soon as one head is approved, and using it first rejects the Illinois minute order too. Leaving the five undecided publishes the row but strands the Run in `awaiting`. No further paid call is required. A revise before 2026-10-11T19:10:00Z would spend more of the 100¢ period; after that instant the period is closed.

The nine rows are the 2026-09-24 corrective set: `epic-3-cc-item-1`, items 13 and 17, gate transaction safety, paid-budget accounting, workflow replay/admission, connector pagination, executing-workflow regression, and live governed-loop acceptance.

## Verification

**Commands:**
- `npm run check` -- expected: exit 0, only if a file under `src/` or tests changed. This plan changes none.
- Read-only staging D1 and `GET https://ops-build.predictionmarketlitigation.com/runs/run-20261010-0005` -- expected: one published docket event, Run status per the locked choice, spend 12, no new `llm_calls`.

**Manual checks (if no CLI):**
- Patrick performs the queue actions. The agent records the public ops page, the staging tracker case, and the production homepage hash. The agent does not sign in as Patrick to decide a draft.
