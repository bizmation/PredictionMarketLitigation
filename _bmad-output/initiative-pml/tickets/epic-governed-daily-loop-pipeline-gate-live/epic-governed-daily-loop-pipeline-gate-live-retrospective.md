<!-- source: epic-3-retro-2026-09-22.md -->

---
epic: 3
date: 2026-10-11
original_date: 2026-09-22
verdict: accepted-with-open-items
criteria: declared
headless: false
---

# Retrospective — Epic 3: Governed Daily Loop (Pipeline → Gate → Live)

Resumed 2026-09-24. The latest reassessment is appended below; original findings
remain historical evidence. Current acceptance is **rejected**, based on the reassessment against
5821605 and the deployed staging host below. Superseded by the 2026-10-11 section below, whose verdict is **accepted-with-open-items**.

## Epic summary

- **Epic:** 3 — Governed Daily Loop. `sprint_status.py detect-epic --epic 3`: `story_count: 21`, `pending_stories: []`, `retro_status` was `optional`. Every story key `3-1` through `3-21` is `done`.
- **Diff range:** `36c8abc^..36c91f8` (parent of `story 3.1` through the story 3.20 merge on `main`). `git_evidence.py`: 50 commits, 10 merges, `merges_measured: 10` (no unmeasured merges), 154 paths, non-merge churn **+41,328 / −1,805, net +39,523**, one binary revision. `merge_files` added no path that `files` did not already contain.
- **Story attribution** (non-merge commits whose subject names the id): 3.1×2, 3.2×2, 3.3×2, 3.4×2, 3.5×1, 3.6×1, 3.7×1, 3.8×1, 3.9×1, 3.10×1, 3.11×1, 3.12×1, 3.13×2, 3.14×1, 3.15×1, 3.16×2, 3.17×3, 3.18×3, 3.19×2, 3.20×2, 3.21×1. Two in-range fixes do not name a story id: `82f6974` (disagreement-flag write, PR #19) and `4cd66df` (keep `DailyRunWorkflow` a Workflow binding). Ten other non-merge commits are docs, planning, the Epic 2 staging stand-up, or the landing-page backup.
- **Evidence inventory:**
  - Epic goal and stories 3.1–3.13 acceptance criteria are **declared** in `_bmad-output/initiative-pml/archive-v6/epics.md` (goal at line 543; story 3.13 ends at line 760).
  - Stories 3.14–3.21 are declared in `epic-3-context.md` and the story specs, and in the 2026-08-09 / 2026-09-17 sprint change proposals. They are **not** in `epics.md`. That gap is already `epic-3-cc-item-1` (open).
  - All 21 `spec-3-*.md` files are `status: done`. `deferred-work.md` holds the per-story deferrals and the 2026-09-17 disposition block.
  - Previous retro: `_bmad-output/initiative-pml/tickets/epic-litigation-intelligence-tracker-apex/epic-litigation-intelligence-tracker-apex-retrospective.md`.
  - **Session logs were not reviewed.** Process notes below come from story specs, `deferred-work.md`, and the deploy runbook. A reader should treat process lessons as narrowed, not as a transcript audit.
- **Going-in concerns:** none supplied with the invocation.

## Findings

Dispositions: **fix now** (proposed, not applied) / **defer** / **accept**.

Code lenses (adversarial, edge-case, verification-gap) were applied **inline on a narrowed scope**: the cross-story seams and the live `pml-build` behavior, not a line-by-line read of the 42k-line diff. Findings without a source were dropped.

### Cross-story defects

| # | Finding | Source | Disposition |
|---|---------|--------|-------------|
| X-1 | **Every CourtListener docket returns HTTP 400, and the Run is `empty`.** On `build.`, `run-20260919-0000`, `run-20260920-0000`, `run-20260921-0000`, and `run-20260922-0000` are `status: "empty"` with `source.fetched` whose four dockets are all `{ error: "http_error", status: 400 }` and `itemCount: 1`. `http_error` is not a source-level failure, so `runConnector` returns `failed: false` and `completeDailyStep` finishes empty. Story 3.4 requires partial connector failure to be explicit on the Run and not marked fully successful (`epics.md` story 3.4). Story 3.21 says a zero-draft day that could not be read is `failed`, never `empty` (`spec-3-21` line 29) for 401/403/429/5xx/network; 400 was implemented as an isolated docket error (`courtListener.ts:243-251`, `512-529`). The live status is the one the matrix did not name, and four days of it look like “nothing changed.” The 400 body is not stored. `run-20260917-0000` and `run-20260918-0000` are the earlier all-`not wired` empties, before this worker revision. | Live `GET /api/runs/:id` on 2026-09-22; `src/pipeline/connectors/courtListener.ts:243-251`, `502-529`; `src/pipeline/connectors/connector.ts:173-222`; `src/pipeline/workflow/dailyRunSteps.ts:145-158`; `spec-3-21-first-live-connector.md:29` | **fix now** — if every polled docket errors, fail the source (`failed: true`) and keep a scrubbed response reason on the evidence |
| X-2 | **Apex still says the pipeline is not live,** on the same worker whose cron has been creating Runs since 2026-09-17. Observed on `https://build.predictionmarketlitigation.com/`: “No pending drafts yet — the daily pipeline is not live”, “ship in Epic 3 and are not live yet”, “once the pipeline ships.” | `src/surfaces/apex/orientation/Masthead.tsx:61-63`; `src/surfaces/apex/ApexShell.tsx:192-200`, `254-259`; browser snapshot of `build.` on 2026-09-22 | **fix now** — retire that copy; the pending-drafts line should follow the live draft list |
| X-3 | **The ops shell cannot be opened on the environment this epic deploys to.** `resolveSurface` returns `ops` only when the hostname starts with `ops.`. `?surface=` is dev-only. `https://build.predictionmarketlitigation.com/runs/run-20260922-0000` renders the apex tracker. There is no staging ops hostname. | `src/shared/lib/surface.ts:29-49`, `63-64`; browser on that URL | **fix now** — a staging hostname (or equivalent) that resolves to the ops shell |
| X-4 | **Public `budgetCents` is null on every staging Run** even though migration 0017 seeded a 500¢ default. Inserts pass `budgetCents: null`; the gateway falls back to the config default only at call time, so the public log does not show the ceiling. | `src/pipeline/workflow/dailyRun.ts:155-165`; `src/pipeline/ai/gateway.ts:219-227`; live run list, all six rows `budgetCents: null` | **fix now** — stamp the ceiling onto the Run at insert |
| X-5 | **`epics.md` still ends at story 3.13.** Stories 3.14–3.21 are the steering channel, hardening, OpenRouter, and the live connector. | `epics.md:760` then Epic 4; `epic-3-context.md:24-31`; `sprint-status.yaml` `epic-3-cc-item-1` | **fix now** — already tracked as `epic-3-cc-item-1`; do not open a second item |
| X-6 | **`epics.md` still says `awaiting-approval` / `budget-stopped`.** Story 3.1 locked `awaiting` / `stopped` / `run.stopped`. `epic-3-context.md` was corrected on 2026-09-17; `epics.md` was not. | `epics.md` story 3.1 (around line 555) and story 3.7 (around line 658); `deferred-work.md` disposition “3.1 epic-context stale identifiers — fixed 2026-09-17” | **fix now** — spec reconciliation of the locked identifiers |
| X-7 | **`run-daily-step` still passes no Workflow step timeout.** The 3.19 deferral asked 3.21 to set one. 3.21 did make docket polls concurrent, so four hung dockets no longer stack 60s deadlines, but a step that exceeds the platform default still bypasses `packageDailyRun`'s catch. | `src/pipeline/workflow/dailyRun.ts:237-243`; `deferred-work.md` 3.19 entry (step timeout); `courtListener.ts:502-507` | **defer** — concurrency removed the stacked-deadline case this story named; set an explicit step timeout when a second live connector lands |
| X-8 | **`withDeadline` still does not cancel `SourceCheck`.** The check type takes no `AbortSignal`. CourtListener times out inside `fetchWithTimeout`; OpenRouter uses `withAbortableDeadline`. A future connector that ignores both keeps running after the deadline. | `src/pipeline/connectors/connector.ts:54-56`, `91-95`; `deferred-work.md` 3.19 `withDeadline` entry; `src/pipeline/ai/gateway.ts:256-263` | **defer** — closed for the two live seams; widen `SourceCheck` with the next connector |
| X-9 | **Story 3.20 is not on `pml-build`.** Worker `modified_on` is `2026-09-18T22:22:32Z` (runbook version `e54cfc19`, main `b1273e6`, story 3.21). `main` HEAD is the 3.20 merge `36c91f8` (2026-09-22). The OpenRouter path `/openrouter/chat/completions` vs `/openrouter/v1/chat/completions` is still unverified. | Cloudflare `workers_list`; `docs/deploy-runbook.md:257`; `deferred-work.md` 3.20 entry; `src/pipeline/ai/gateway.ts` OpenRouter path | **fix now** — deploy current `main` after X-1, then one authenticated gateway call that records which path returned 200 |
| X-10 | **A non-running Run is refused with `GatewayError("budget_stopped")`.** That code is the budget-ceiling reason. This throw does not call `refuseBudget`, so it does not flip the Run to `stopped`, but callers can log the wrong cause. | `src/pipeline/ai/gateway.ts:245-253` | **defer** |

### Aggregate views

- **Architecture delta — clean on the layering rule.** No file under `src/surfaces` imports `pipeline`, `shared/db`, or `zod`. Pipeline modules own D1; surfaces talk to HTTP. Noon ET is the dual UTC cron plus an ET-hour guard (`wrangler.jsonc:126-131`), which is the option story 3.3 allowed.
- **Duplication — the Epic 2 hook copies were not multiplied.** Ops and apex GETs go through `fetchWithTimeout` (`useCircuitData.ts:125`, Evidence detail, pending drafts). Steering and the gate did not grow a second publish path: live F1 writes stay on the Approval Gate (`epic-3-context.md` technical decision; `f1Apply.ts`).
- **Size growth (current line counts, after the epic):** `ApprovalQueue.tsx` 1,026, `EvidenceDetail.tsx` 985, `submitTurn.ts` 879, `draftAndReview.ts` 865, `pml.css` 2,734 (2,321 at the Epic 2 retro). High churn in `git_evidence` `files` is mostly tests (`submitTurn.test.ts` net +2,839, `adminApi.test.ts` +2,557). The four source files are large single-purpose modules. **Defer** a split; they are not a mixed-responsibility class.
- **Pattern divergence — status words held inside the pipeline and drifted in the epic spec and the apex chrome.** Code and `epic-3-context.md` use `awaiting` / `stopped`. `epics.md` and the apex “not live” paragraphs do not (X-2, X-6).
- **Spec-to-implementation reconciliation:** steering stories 3.14–3.18 match `epic-3-context.md` (turns, revision chain, pipeline config, standing guidance cap 12 / 600). Recorded deviations already in `deferred-work.md` (no `gateway.config_changed` event; USD currency hardcoded; prompt-only gateway input) stay **accepted**. Unrecorded divergences are X-1, X-2, X-4, and X-6.

### Verification gaps

| # | Gap | Evidence | Disposition |
|---|-----|----------|-------------|
| V-1 | `DailyRunWorkflow.run` passing `sourceChecksFromEnv` has no executing test. Deleting the argument would make production report CourtListener as “not wired” with the suite green. Live evidence shows the argument is present today (`source.fetched`, not `not wired`). | `deferred-work.md` 3.21 entry; `dailyRun.ts:237-243`; live `run-20260922-0000` | **defer** — the live cron is the current pin; a fake-`step` test still belongs with the next workflow edit |
| V-2 | OpenRouter URL shape is pinned to the spec’s prose and not to a live POST. Same as X-9. | `deferred-work.md` 3.20 entry | **fix now** with the X-9 deploy |
| V-3 | Ops run log, evidence page, and pending-drafts band were not opened on a deployed host. jsdom mount tests exist (`evidenceDetail.mount.test.tsx`, `pendingDrafts.mount.test.tsx`, `approvalQueue.mount.test.tsx`). The deployed check was the JSON API on `build.` plus the apex shell in the browser. | This document’s Behavior verification | **fix now** with X-3, then re-check the three bands |

## Behavior verification

Checked 2026-09-22 against `https://build.predictionmarketlitigation.com` (Worker `pml-build`, last modified 2026-09-18) and the public hosts.

| Check | Observed |
|---|---|
| `GET /api/runs` | 200, six Runs, all `origin: scheduled`, all `status: empty`, `budgetCents: null`, `eventCount: 6`. Ids `run-20260917-0000` through `run-20260922-0000`. |
| `GET /api/runs/run-20260922-0000` (same shape on the 19th, 20th, and 21st) | `source.fetched` CourtListener, four dockets `http_error` 400, three other sources `source.skipped` reason `not wired`, `run.empty` drafts 0, `llmCalls: []`. |
| `GET /api/runs/run-20260917-0000` and `run-20260918-0000` | Four `source.skipped` / `not wired`, then `run.empty`. |
| `GET /api/drafts` | 200 `{"items":[]}`. |
| `GET /api/mode` | `{"mode":"hitl","threshold":70,"version":1,"audit":[]}`. |
| `POST /api/admin/runs` with no operator cookie | 403 `{"code":"forbidden","message":"Operator authorization required."}`. |
| Apex shell in the browser | Tracker settled: cases, docket feed, circuit map, “donations open soon” on both CTAs. Also the “pipeline is not live” copy in X-2. |
| `GET /runs/run-20260922-0000` on `build.` | Apex tracker, not Evidence detail. |
| `https://ops.predictionmarketlitigation.com/` | Landing page (“These will be the features of the website once it gets going”), not the run log. |
| Admin queue, steering, approve/publish | Not exercised. No pending Draft exists, and `/admin` is operator-gated. Unit tests cover those paths; this retro did not click them. |

## Previous-retro follow-through

Epic 2 retro (`epic-2-retro-2026-09-04.md`). Items already `done` in `sprint-status.yaml` were not re-opened. Open items:

| id | Landed? | Evidence | Proposed status |
|---|---|---|---|
| `epic-2-retro-item-3-decide-unknown-operational-status-ux-fil` | No evidence it landed | `StateFilters.tsx:5-7` is still Go / Restricted / Banned. No `unknown` chip. | leave `open` |
| `epic-2-retro-item-4-break-the-deferred-fragility-family-fail` | Partly | Client GET timeout is in `useCircuitData.ts:125` (`fetchWithTimeout`). A failed fetch still marks the slice ready and the board renders empty (`useCircuitData.ts:132-138`). Per-row `every()` drop and deep-link reconciliation were not changed in this reading. | `in-progress` |
| `epic-2-retro-item-6-decide-click-test-harness-jsdom-testing` | Partly | Decision recorded on the item: jsdom + Testing Library. Mount tests exist for Evidence detail, the approval queue, and steering. The seven apex fetch hooks named in the Epic 2 action are not covered by that decision’s “remaining hooks to follow.” | `in-progress` |
| `epic-2-retro-item-7-burn-down-the-patrick-decision-backlog-d` | Partly, the donation anchor only | `DONATE_URL` is still `#coffee` (`ApexShell.tsx:53`). Story 3.19 replaced the dead anchor with visible “donations open soon” (`shells.test.tsx:250-252`). The rest of the backlog (photo, issue family column, filter-in-URL, and the others named on the item) has no landing evidence in this retro. | leave `open` |

These proposed statuses were **not** written. `--set-action-status` waits for confirmation.

## Action items

Proposed — not applied. `epic-3-cc-item-1` (insert stories 3.14–3.21 into `epics.md`) stays as the existing open item; it is not repeated here.

1. **Fail a CourtListener poll when every docket errors, and store a scrubbed response reason.** The Run must be `failed`, not `empty`, and `itemCount` must not read as a successful fetch. Owner: agent. (X-1)
2. **Retire the apex “pipeline is not live” sentences** and drive the pending-drafts line from the draft API. Owner: agent. (X-2)
3. **Make the ops shell reachable on staging**, then open the run log, one evidence page, and the pending-drafts band on that host. Owner: agent + Patrick (hostname). (X-3, V-3)
4. **Stamp the configured budget ceiling onto each new Run** so public `budgetCents` is not null. Owner: agent. (X-4)
5. **Reconcile `epics.md` status words** to `awaiting` / `stopped` / `run.stopped`. Owner: agent. (X-6)
6. **Deploy current `main` to `pml-build` after item 1**, record the next Run id and status, and confirm which OpenRouter gateway path returns 200. Owner: agent + Patrick. (X-9, V-2)

Process lesson, not a code change: a later story that “closes” a failure mode has to name the status the live API returns. 3.21’s matrix listed 401/403/429/5xx/network and the implementation treated every other 4xx as healthy. The live API answered 400.

## Acceptance verdict

**rejected** — criteria **declared** (stories 3.1–3.13 in `epics.md`; stories 3.14–3.21 in their specs and `epic-3-context.md`). `pending_stories` is empty, so this is not an unfinished-story rejection.

Story 3.4’s acceptance criterion is not met on the running staging worker: four consecutive scheduled Runs record a total CourtListener failure and are marked `empty`. The epic’s closing loop (draft → gate → publish) has not happened on a real docket entry: `/api/drafts` is empty, mode is still the HITL default, and no live F1 row has moved through the gate. The pipeline, gate, steering, and public JSON APIs are otherwise present and the operator gate returns 403 anonymously.

A human decision overrides this verdict. Overriding to `accepted-with-open-items` would mean treating X-1 as a tracked defect against an epic whose coded acceptance tests passed, and recording that choice in this section.

## Open questions

- What does CourtListener’s authenticated 400 body say? Evidence stores only `http_error` / `400`. The unauthenticated probe of the same URL returns 401, so the query is at least recognized before auth. The token was not read for this retro.
- Should staging ops be `ops.build.predictionmarketlitigation.com`, a path on `build.`, or wait for the production cutover in `docs/deploy-runbook.md`? X-3 needs that choice before the hostname is created.
- Epic 2 item 3: should `unknown` operational status be a filter chip, or only a KPI cell? Still unanswered.

## Completion reconciliation — 2026-09-24

At Patrick's request, Epic 3 is marked done in sprint tracking under its defined
meaning: all 25 story implementations are complete. Story 3.12 was already done;
stale review statuses for 3.22 and 3.23 are now done. This does not replace the
historical rejected acceptance verdict with an unobserved success.

Stories 3.23, 3.24, 3.25 and 3.22 address the all-docket failure classification,
stale pipeline copy, Run budget snapshot and staging ops host respectively.
The 2026-09-24 staging deployment and browser checks are recorded in
`docs/deploy-runbook.md`. Status-word reconciliation is already present in
`epics.md`; its matching action is closed. The retired-copy action remains
partially open because the apex pending-draft count is still not API-driven.

Remaining closure work:
- Backfill stories 3.14–3.21 into epics.md (existing correct-course item).
- Wire the apex pending-draft count to live draft data.
- Inspect a post-deployment Run, including connector failure diagnostics and
  the new budget snapshot; confirm a successful authenticated OpenRouter
  gateway call and its URL shape.
- Demonstrate a real docket entry through draft → gate → publish, then update
  operational acceptance from observed evidence. No new Run or publish was
  performed as part of this tracking reconciliation.

Earlier explicitly deferred technical items remain deferred; marking story
implementation complete does not silently resolve them. Story 3.22 is committed
locally as 5821605 and deployed to staging; its push/PR/merge remains separate.

## 2026-09-24 reassessment — working record

### Epic summary and inventory

Explicit user request: retrospective on Epic 3. Script-backed completeness:
25 story keys, pending_stories [], all 25 spec frontmatters done. Sprint status
marks Epic 3 and the retrospective done; neither overrides the acceptance verdict.
Range: 36c8abc^..5821605, including the first story's parent through story 3.22.
Git evidence: 60 commits, 14 merges, 13 measured on the first-parent spine;
one merge is not independently measured. No merge churn is added to non-merge
churn. Story-number-free commits are mapped through their changed specs and PRs,
not falsely treated as absent implementations.

Available: original epic criteria, story specs 3.1–3.25, change proposals,
architecture/PRD, full staged epic diff, Git history, sprint actions, previous
Epic 2 retro, original Epic 3 retro, current-turn deployment/browser observations
and fresh read-only public APIs. Full historical session logs were not loaded;
process observations are limited to documented artifacts and this conversation.
Current uncommitted status reconciliation is retained separately from the code
range. This is a resumed reassessment, not a rewrite of the 2026-09-22 history.

### Findings and aggregate views

BMAD Review ran adversarial, edge-case-hunter and verification-gap lenses on
`36c8abc^..5821605` (full diff staged once). Three independent reviewers returned
12 adversarial observations, 12 edge cases and one verification gap. The parent
reopened each cited source and its guards/callers. Findings below consolidate
overlap; no production race or paid call was induced. Concurrency findings are
source-validated interleavings, not claims of observed production incidents.

| ID / lenses | Verified finding and source | Instance disposition | Prevention |
|---|---|---|---|
| R1 / edge | A root Draft with null evalSummary is considered ready (`draftsRepo.ts:73`); `approval.ts:143–155` does not exclude running Runs. Server decision route adds no readiness guard (`server.ts:202–270`). Evaluation selects null-eval Drafts without excluding decided rows (`draftAndReview.ts:673`) and review UPDATE is unconditional by ID (`draftsRepo.ts:340`). Approval can publish before evaluation, then the evaluator changes the sealed Draft. | fix now | Integration test pausing evaluation, attempting approval, and verifying approved text cannot mutate. |
| R2 / adversarial + edge | Final sibling decisions read `otherPending` before their batches (`approval.ts:248–273`). Two snapshots can each see the other sibling pending, so both decisions commit without terminalizing the Run. | fix now | Decide terminal state from transactional current state; overlap two decisions in a test. |
| R3 / adversarial + edge | Parent readiness/no-successor is checked before batch (`approval.ts:150–155`); publication SQL guards only pending outcome (`f1Apply.ts:160`, `323`). A child revision inserted between checks and batch allows a superseded parent to publish. | fix now | Serialize or atomically guard revision and approval per chain. |
| R4 / adversarial + edge | Docket state-patch from-values are read/validated before batch (`f1Apply.ts:234–245`) and absent from UPDATE predicates (`320–325`); generic updates ignore from-values entirely (`375–402`). Stale or concurrent proposals can overwrite a newer state. These are two variants of missing transactional state comparison. | fix now | Compare-and-set every accepted field and abort the complete publication batch on conflict. |
| R5 / adversarial + edge | Budget uses ledger read followed by provider call without reservation (`gateway.ts:226–261`). Concurrent requests can both pass the same remaining-budget check. | fix now | Atomic reservation and deterministic parallel-call test. |
| R6 / adversarial + edge | OpenRouter estimate covers input only and request has no output bound (`gateway.ts:425–439`), while recorded cost includes output (`462–469`). An admitted call can exceed the configured estimate/ceiling. Actual dollar charging is not validated by the heuristic either. | fix now | Bound/reserve output using an explicit cost policy; distinguish measured provider cost from estimates. |
| R7 / adversarial + edge | LLM ledger insert and Run spend bump are separate awaits (`gateway.ts:281–294`). Failure between them leaves displayed spend below the enforcement ledger. | fix now | Atomic accounting batch or derive display from authoritative ledger. |
| R8 / edge | On packaging replay after Draft insertion but before Workflow checkpoint, `seenEventIds` includes those Drafts (`courtListener.ts:233–251`); packaging counts only newly returned Drafts (`dailyRunSteps.ts:176–182`, `234–242`). Zero on replay can mark a material Run empty and skip review. | fix now | Resume from persisted Run Drafts and test replay at the persistence/checkpoint boundary. |
| R9 / adversarial | `run.started` captures pollSourcesVersion in attach (`dailyRunSteps.ts:83–95`), but packaging rereads effective sources (`176`). A config change between steps makes the receipt version differ from the sources actually consumed. | fix now | Pin the config or record its actual consumption version. |
| R10 / adversarial | `kickDailyRun` catches every create error as a duplicate (`dailyRun.ts:67–74`). An outage or permission failure is silently lost with no Run record. | fix now | Classify duplicate errors narrowly and surface other dispatch failures. |
| R11 / edge | Manual and catch-up admission reads date state before inserting origin-specific IDs (`dailyRun.ts:123–168`); no active-date uniqueness constraint exists in migrations. Concurrent differing origins can both pass and consume budget. | fix now | Atomic date admission across operator and scheduled paths. |
| R12 / edge | `fetchPage` attaches the token to its URL (`courtListener.ts:282–297`); pagination accepts next from response and follows it without an origin check (`359–363`). A foreign next URL would receive that credential. No such live response was observed. | fix now | Restrict pagination destinations to the intended HTTPS API origin before sending authorization. |
| R13 / adversarial + edge | Poll floor advances to latest published event (`courtListener.ts:430–443`, `457–460`). Late RECAP entries older than that floor are skipped even if unseen. The code deliberately avoids historical backfill; the unresolved product choice is how to accommodate delayed arrivals. | defer | Specify an overlap/backfill policy and test out-of-order arrival, without silently broadening historical scope. |
| R14 / adversarial | Failed child revision remains non-ready and blocks its chain (`submitTurn.ts:265–272`; prior spec-3-16 review records this decision). It is fail-closed but has no recovery transition. | defer | Explicit operator retry/abandon policy preserving attempted-revision evidence. |
| R15 / verification-gap | No test invokes DailyRunWorkflow.run (`dailyRun.ts:221–255`). Tests manually call packageDailyRun then reviewDailyRun (`dailyRun.test.ts:801–837`); test Wrangler omits workflow binding (`wrangler.test.jsonc:56`). Removing registry forwarding or draft-and-review dispatch can leave helper tests green. | fix now | Executing orchestration test with real helpers and deterministic fake external providers. |
| R16 / direct reconciliation | Apex Masthead always says no pending drafts (`Masthead.tsx:62`); ApexShell supplies no live draft count (`ApexShell.tsx:106`). Old action 13 is only partly closed by 3.24. | fix now, existing item | Make copy derive from the same public draft data readers inspect. |
| R17 / direct reconciliation | Stories 3.14–3.21 remain outside epics.md (`epics.md:763`). Original status-word defect is corrected at stories 3.1/3.7. | fix now, existing backfill item | Update canonical epic spec when expanding stories. |
| R18 / behavior | No post-deploy Run/gateway/draft/publish evidence exists in the current public records. Today's latest Run predates the deployment and draft list is empty. | fix now, existing deploy-verification item plus explicit end-to-end acceptance item | Separate implementation, deploy, and observed acceptance gates. |

Rejected review observation: staging apex links still point to production
(`surface.ts:112–116`). This is accurate behavior but not a violated 3.22 contract:
its host-aware change explicitly covers ops links and preserves apex origins.
Retain as an optional navigation product decision, not a blocking regression.

Aggregate measurements: 165 paths; non-merge additions 42,909, deletions 1,938,
net +40,971; one binary revision unmeasured. Merge evidence is separate, with
13 of 14 merges measured. Current large modules: ApprovalQueue 1,026 lines,
EvidenceDetail 993, submitTurn 879, draftAndReview 865, SteeringPanel 610,
CourtListener 582, draftsRepo 477, gateway 473. These sizes identify review seams;
size alone is not a defect or a demand to split them.

Architecture spot-check: no production surface imports pipeline, shared/db or
zod; source import search agrees with architecture.md:520–522. No full module
cycle graph was constructed, so this is a boundary check, not proof of absence
of cycles. Duplication review is narrowed to gate, workflow and gateway: the
shared gate remains the publication path, but invariant checks are repeated as
preflight reads instead of atomic transaction guards. Pattern divergence is
primarily read-then-write protection versus the atomic guarantees the stories
claim. No new broad duplication audit or historical-session process audit was
performed. Subagent slots were used for the three review lenses; aggregate
measurements and reconciliation were performed by the parent.

Prior fixes confirmed: X-1 is implemented by 3.23; X-2 stale copy by 3.24 (count
still open); X-3/V-3 by deployed 3.22; X-4 by 3.25 for new Runs; X-6 identifiers
are reconciled; X-9 deployment portion is complete. Historical records are not
rewritten to pretend they ran the new code. Deferred step timeout, SourceCheck
cancellation, and non-running budget_stopped error labeling remain as recorded
in the original retro and deferred ledger.

### Behavior verification

Fresh public APIs on ops-build returned eight scheduled Runs through
run-20260924-0000; all predate the staging update, are empty, have six events and
legacy null budgets. Draft list is empty; mode is HITL with threshold 70 and no
audit changes. These records cannot establish post-fix failure classification,
a new budget snapshot, or a successful new gateway/draft/publish cycle.

Additional browser check in this reassessment: opened the existing Evidence
page, followed Run log back to ops-build, observed eight loaded rows and the
empty pending-drafts band, and checked all row hrefs remain on ops-build.
Earlier same-session deploy evidence remains in docs/deploy-runbook.md: Worker
98ed45b4-f131-4d40-b5b7-944138869779, no migrations pending, 1,050 tests across
48 files passing, production domain ownership and response hashes unchanged,
admin API anonymous 403. Tests were not rerun just to write this retrospective;
no runtime source changed after those gates. Authenticated approval, paid
provider calls and live publishing were not exercised in this retrospective.

### Previous-retro follow-through (Epic 2)

Already-done items were not reopened. Remaining selectors and primary evidence:

| Exact item ID | Evidence and proposed status |
|---|---|
| epic-2-retro-item-3-decide-unknown-operational-status-ux-fil | StateFilters.tsx:3–9 still has All/Go/Restricted/Banned only; no evidence of a completed UX decision. Keep open. |
| epic-2-retro-item-4-break-the-deferred-fragility-family-fail | useCircuitData.ts:125 uses fetchWithTimeout, but catch at 132–135 still makes failure a ready empty slice. Partial; proposed in-progress. |
| epic-2-retro-item-6-decide-click-test-harness-jsdom-testing | Harness decision is recorded in the sprint action; Evidence/admin mount tests exist, but complete seven-hook + selection coverage is not established. Partial; proposed in-progress. |
| epic-2-retro-item-7-burn-down-the-patrick-decision-backlog-d | Story 3.19 documents donation placeholder repair; no evidence found of closing the full enumerated decisions. Keep open. |

No earlier-epic status transitions were applied by this retrospective. The
proposals above remain available for a separate tracking decision.

### Action items

Remediation is proposed, not implemented by the retrospective. Grouped work:

1. **Gate transaction safety** (R1–R4): prevent early approval and post-decision
   mutation; make readiness, revision tip, stale-field checks and Run finalization
   atomic; add overlapping-decision/revision tests. Owner: agent.
2. **Paid-budget/accounting safety** (R5–R7): reserve concurrent spend, bound
   output using explicit cost semantics and commit ledger/Run accounting
   together. Owner: agent; Patrick confirms cost policy if required.
3. **Workflow replay and admission safety** (R8–R11): recover persisted Drafts,
   consume recorded config, preserve dispatch failures and enforce cross-origin
   Run admission. Owner: agent.
4. **Connector credential boundary** (R12): validate pagination origin before
   authenticated fetch. Owner: agent.
5. **Executing Workflow regression test** (R15): run the actual entrypoint
   through material and failure paths, preserving connector forwarding and
   evaluated awaiting Drafts. Owner: agent.
6. **Live governed-loop acceptance** (R18): record the post-deploy Run and
   authenticated gateway outcome, then demonstrate a real docket Draft through
   named approval to published F1 with matching public evidence. Owner: agent +
   Patrick. Existing item 17 retains the first portion; the full acceptance
   demonstration is a distinct explicitly tracked item.

Existing items are reused, not duplicated: item 13 live pending-draft count;
correct-course item 1 epic-spec backfill; item 17 post-deploy Run/gateway check.
R13 delayed-arrival policy and R14 failed-revision recovery remain deferred,
with source and decision needed recorded above. No application fix, paid call,
Run trigger, approval, or publication was performed by this retrospective.

Process recommendations: include one interruption/replay scenario and one
concurrent caller scenario in cross-story acceptance for stateful operations;
label implementation done, deployed, and behavior accepted separately; require
public receipts to name configuration actually consumed, not merely observed
at Run creation. These derive from cited code/artifacts, not inferred motives
of earlier sessions.

### Acceptance verdict

**rejected** — criteria **declared**. All 25 stories are marked done and no
unfinished-story gate applies, but done is not operational acceptance. R1–R12
and R15 expose unclosed governance invariants across story boundaries; R18
leaves the real governed loop undemonstrated. Staging reachability, updated
copy and budget display are verified improvements over the original retro.
They do not settle publication atomicity, paid-budget enforcement or replay
correctness. No human override of this evidence-based verdict was requested.

### Open questions

- What output/cost policy should define a strict paid Run ceiling (versus the
  current token heuristic)? Resolve while implementing budget reservation.
- What delayed-RECAP overlap and failed-revision recovery behavior should be
  supported? Both need explicit product rules before implementation.
- The live authenticated CourtListener failure reason and gateway success path
  remain unobserved after the new deployment; a controlled operational check
  is still needed.

Review accounting: adversarial 12 + edge 12 + verification 1 = 25 reports;
24 retained reports consolidate into R1–R15 (R4 includes generic and docket
variants), one staging-apex observation rejected on explicit scope. R16–R18
are direct reconciliation/behavior findings. Full finding fields are captured
by the table's source, trigger, consequence, disposition and prevention columns.


### 2026-09-25 corrective closure — gate transaction safety

R1–R4 implementation remediation is complete through [3.28 / PR #44](https://github.com/bizmation/PredictionMarketLitigation/pull/44) and [3.29 / PR #45](https://github.com/bizmation/PredictionMarketLitigation/pull/45). Story 3.28 enforces persisted readiness and sealed evaluator writes; 3.29 commits current-head/snapshot validation, canonical prior-value comparison, decision ownership, revision admission and Run finalization atomically. Deterministic real-D1 tests cover both decision/revision orderings, duplicate and sibling decisions, stale generic/docket publication, whole-batch rollback and stopped human-review behavior; HTTP/public Evidence and mounted UI tests cover their exposed contracts.

Implementation commit `0d6c39b8c785405d8575255cd208f55a8fba0bd3` passed [required CI](https://github.com/bizmation/PredictionMarketLitigation/actions/runs/36147854656): 1148 passed, 6 environment-dependent skipped, 50 files; all 1154 passed locally. The linked sprint gate-safety action is done. Large-Run query performance remains an explicitly unverified follow-up in the 3.29 spec.

The Epic 3 acceptance verdict remains **rejected** until later corrective work, staging verification and the 3.37 reassessment. Migration 0019 is included but not remotely applied; this closure records reviewed implementation evidence, not deployment or live governed-loop acceptance.


<!-- source: epic-3-retro-2026-10-11.md -->

---
epic: 3
date: 2026-10-11
verdict: accepted-with-open-items
criteria: declared
headless: false
---

# Retrospective — Epic 3: Governed Daily Loop (Pipeline → Gate → Live)

Second dated record, 2026-10-11. The 2026-09-22 retrospective stays where it is, verdict **rejected**, including its 2026-09-24 reassessment and 2026-09-25 gate-safety closure. This file does not rewrite that history. `epics.md` was not edited. The Phase 5 sprint-status write is recorded below.

## Epic summary

- **Epic:** 3 — Governed Daily Loop. `sprint_status.py detect-epic --epic 3` re-run on `_bmad-output/initiative-pml/archive-v6/sprint-status.yaml` at `f531e4e`: `story_count: 38`, `retro_key: epic-3-retrospective`, `retro_status: done`. `pending_stories` is one key: `3-37-prove-the-live-governed-loop-and-reassess-epic-3` (`in-progress`). Every other Epic 3 story key is `done`, including `3-36-verify-the-corrected-staging-run-and-gateway` and `3-38-pace-courtlistener-requests-and-recover-from-http-429`. `epic-3` is `in-progress`. `epic-4` is `backlog`. `4-8-admin-approver-control-help` is `backlog`. No Epic 3 status token changed between `a0d4a31` and `f531e4e`.
- **Why this run continued:** Written before Patrick's 10:07 AM ET ruling: The invocation asked for the Epic 3 retrospective on `main` at or after `a0d4a31` and forbade any status edit. The checkout was then moved to `f531e4e` so story 4.8 is in the tree. That is the acceptance to retro an epic whose sprint-status still lists 3.37 as unfinished. It is not a human override of the machine verdict. The unfinished key is named here because Phase 4 has to reject on it.
  Applied after that ruling: Patrick accepted Epic 3 with open items. `3-37-prove-the-live-governed-loop-and-reassess-epic-3` and `epic-3` are `done`, and the document verdict is `accepted-with-open-items`.
- **Diff range:** `601999bdcacdacdefc538bec7de1a0d787a0d7f2..a0d4a31137f433bbb23d78155b0bce141c72cdc0` (`36c8abc^..a0d4a31`). Left endpoint is the parent of `36c8abc` (`story 3.1: run, draft & evidence data model (#13)`). Right endpoint is `a0d4a31` (`Story 3.37: prove the live governed loop and reassess Epic 3 (#76)`), the last Epic 3 story commit. `git_evidence.py`: 106 commits, 20 merges, `merges_measured: 19` (one merge is off the first-parent spine and was not measured). 315 paths. Non-merge churn **+77,140 / −7,261, net +69,879**. One binary revision (`package-lock.json`), unmeasured, not treated as zero. `merge_files` added no path that `files` did not already contain. Those sums are change volume, not file size. Checkout `HEAD` is `f531e4e` (`Add Epic 4 story 4.8 for admin approver control help (#77)`), one planning commit after `a0d4a31`. It is not folded into the Epic 3 churn: 5 files, +312 / −3, no application code. The two new `sprint-status.yaml` lines add `4-8-admin-approver-control-help: backlog` and a comment. Existing status values are unchanged.
- **Story attribution** (non-merge commits whose subject names the id): 3.1×2, 3.2×2, 3.3×2, 3.4×2, 3.5×1, 3.6×1, 3.7×1, 3.8×1, 3.9×1, 3.10×1, 3.11×1, 3.12×1, 3.13×2, 3.14×1, 3.15×1, 3.16×2, 3.17×3, 3.18×3, 3.19×2, 3.20×2, 3.21×1, 3.22×1, 3.23×1, 3.25×1, 3.26×1, 3.27×1, 3.28×1, 3.29×1, 3.30×1, 3.31×2, 3.32×1, 3.33×2, 3.35×1, 3.36×2, 3.37×2, 3.38×2. Non-merge subjects for story 3.24 (`fix(apex): retire pre-launch pipeline copy`, merge PR #39) and story 3.34 (`Test native DailyRun execution and orchestration mutation detection (#54)`) do not contain those ids, so the script does not count them. Thirty-nine other non-merge commits are docs, planning, provider fixes, or the Epic 2 staging stand-up. The live-loop lessons below are in that unnamed set: #74 short description, #73 DeepSeek-V4-Flash, #72 engine_overloaded, #71 reconcile, #70 traces, #69 chat diagnostics, #68 `redirect: "manual"`, #64 batch reject, #63 preflight, #62 timeout retry, #58 story 3.38, #55 DeepInfra GLM.
- **Evidence inventory:**
  - Declared epic goal and story acceptance criteria: `_bmad-output/initiative-pml/archive-v6/epics.md` (goal at the Epic 3 heading; stories 3.36–3.38; Epic 4 entry dependency and story 4.8 at the Epic 4 section, including the 2026-10-11 sentence that story 4.8 waits on the same gate).
  - Story specs: `spec-3-37-prove-the-live-governed-loop-and-reassess-epic-3.md` (`status: in-progress`), `spec-3-36-verify-the-corrected-staging-run-and-gateway.md`, `3-38-pace-courtlistener-requests-and-recover-from-http-429.md`, plus the earlier `spec-3-*.md` files. Open deferrals: `_bmad-output/initiative-pml/deferred-work.md`. The 2026-09-17 disposition block in that file closed or routed the entries above it; this retro treats that block as the closure record and does not re-open those rows.
  - Previous retrospectives: `epic-3-retro-2026-09-22.md` (this epic, kept) and `epic-2-retro-2026-09-04.md`.
  - **Session logs were not loaded.** Process lessons are narrowed to story specs, `deferred-work.md`, commit subjects, and the public reads in Behavior verification. A reader should not treat them as a transcript audit.
  - Story 4.8 is on this checkout. `f531e4e` (PR #77) adds `### Story 4.8: Admin approver control help` to `epics.md` and `4-8-admin-approver-control-help: backlog` to `sprint-status.yaml`. The story's Depends-on line says it uses the same Epic 4 entry gate as 4.1–4.7, does not change story 3.37 or any current story status, and does not block that gate. Undo and redraft stay out of its scope and stay in `deferred-work.md`. UX-DR26 is the matching design requirement. No story 4.8 implementation is in `src/`.
- **Going-in focus from the invocation:** CourtListener 429 and timeouts, the `skippedIncomplete` / `short_description` fallback, the DeepInfra `redirect: "error"` runtime bug, the GLM to DeepSeek-V4-Flash switch, uncertain-charge reconciliation, observability, the approval mix-up, and the undo/redraft gap. Each is a finding only where a file, commit, or live response shows it.
- **Story 3.37's own task** says to append the reassessment to `epic-3-retro-2026-09-22.md`. This run writes the skill's new dated file instead, because the invocation said to keep the September record and not overwrite it. The September file was not modified.

## Findings

Dispositions: **fix now** (proposed, not applied) / **defer** / **accept**.

Phase 3 (team discussion) did not run. The invocation did not ask for it.

Code lenses (adversarial, edge-case, verification-gap) ran **inline**. No sub-agents were available. The 2026-09-24 reassessment already ran those lenses on `36c8abc^..5821605`. This pass does not redo that range. It reads the unreviewed delta's governance seams — connector text and dedupe, DeepInfra redirect and accounting, the thin-text YOLO check, and the public 0005 record — and re-opens each cited line. Editorial lenses were not run; the content under review is code and evidence, not a prose edit. A claim that is only in `deferred-work.md` and was not re-read in the current file is not listed.

### Live-loop lessons

| # | Finding | Source | Disposition |
|---|---------|--------|-------------|
| L1 | **CourtListener HTTP 429 failed the Run before pacing existed.** `run-20261004-0002` failed in about eight seconds: `Rate limit exceeded: 5/min. Expected available in 59 seconds.` No drafts and no LLM calls. Story 3.38 then spaces requests and retries a bounded 429. Story 3.23's fail-on-first 429 clause is superseded only for that status. 401, 403, 5xx, network, timeout, unsafe URL, and redirect stay fail-on-first. | `spec-3-36` note on `run-20261004-0002`; `epics.md` story 3.38; `sprint-status.yaml` `3-38` `done` | **accept** — 3.38 is the fix. Remaining connector gaps are L2 and the action items |
| L2 | **A per-request timeout log cannot be tied to a Run, and a timeout fact can be dropped when pacing stops.** `logRequestTimeout` warns `courtlistener_request_timeout` with `docketId` and `attempt`, and no `runId`. The #62 review also records that a pace stop during a timeout retry drops `timeoutFact`, so the skip loses `requestKind`, `elapsedMs`, `timeoutMs`, and `attempt`. | `src/pipeline/connectors/courtListener.ts:640-648`; `deferred-work.md` "Deferred from: code review of PR #62" | **fix now** |
| L3 | **Blank CourtListener descriptions were skipped, then a short-description fallback was added.** `skippedIncomplete` is undated plus missing text. `resolveEntryText` uses the entry description, then `recap_documents.description`, then `short_description`. `run-20261010-0004` was empty because of the blank-description gap. On `run-20261010-0005`, 4 entries used `recap_description`, 2 used the entry, and 0 used `short_description`. | `courtListener.ts:47`, `214-237`, `926-1007`; commit `89d3d36` (#74); `spec-3-36` CourtListener paragraph | **accept** the fallback that let 0005 draft. **fix now** the follow-ups in L4–L6 |
| L4 | **Thin-text YOLO only matches `recap_short_description`.** On 0005, New York entries 174, 175, and 176, and Furcolo, carried one-line titles in `recap_documents.description`. The connector labelled those `recap_description`, so `isThinSourceText` did not flag them. | `src/pipeline/gate/yoloPolicy.ts:82-90`; `deferred-work.md` "Deferred from: code review via the 3.37 build" | **fix now** |
| L5 | **A short-description admission never gains full text, and the published row does not say the text was thin.** Id dedupe treats the entry as seen. `docket_events` and the public tracker do not carry `descriptionSource`. `src/shared/db` has no `descriptionSource` symbol. The #74 review calls the label a product decision before Epic 4 publishing. | `courtListener.ts:527-546` and `959`; `deferred-work.md` "Deferred from: code review of #74" | **fix now** — product decision, then the column or label |
| L6 | **Furcolo's unnumbered entry was judged uncitable.** Draft `de-case-ri-furcolo-480886814` has reviewer `citationCompleteness: 0`. CourtListener `entry_number` is null, the source link is the docket root, and the body says "docket unnumbered entry". Evals are `ok` and confidence is 100. The public `gate.decided` payload for that draft repeats "docket unnumbered entry". | `deferred-work.md` "Deferred from: 0005 acceptance"; public `gate.decided` for that draft id, this run | **fix now** |
| L7 | **`redirect: "error"` never leaves the Worker.** Workerd rejects that mode before send. DeepInfra catalog and chat now use `redirect: "manual"`. A 3xx, status 0, or opaque redirect is treated as refused. Commit #68 is the runtime fix. The OpenRouter endpoints preflight still fetches with an abort signal only. | `src/pipeline/ai/gateway.ts:64-88`, `1149-1168`; commit `17e7327` (#68); `deferred-work.md` OpenRouter endpoints bullet | **accept** for DeepInfra. **fix now** for the OpenRouter preflight that is still missing the same init |
| L8 | **The acceptance model changed from GLM-5.3-Flash to DeepSeek-V4-Flash, and `epics.md` still names the old model.** Patrick selected `zai-org/GLM-5.3-Flash` on 2026-10-04, then ruled `deepseek-ai/DeepSeek-V4-Flash` for every role at 8:05 PM ET on 2026-10-10. `run-20261010-0003` failed preflight with `cost_policy_invalid` and was later rejected with nothing published. `run-20261010-0005` is the 3.36 acceptance Run: 12 settled calls, all `deepseek-ai/DeepSeek-V4-Flash`, `cost_basis` `token_estimate`. Story 3.36 in `epics.md` still says to record success using `zai-org/GLM-5.3-Flash`. | `epics.md` story 3.36 bullet and the 2026-10-10 note under story 3.37; `spec-3-36` deploy and call table; public `llmCalls` on this run | **accept** the switch. **fix now** — spec reconciliation of the story 3.36 model sentence. Not applied here |
| L9 | **Settlement is a token estimate, not DeepInfra's charge.** Public `spendCents` is 12, `spendBasis` is `budget_accounting`, `reportedCostCents` is null, `unmeasuredCallCount` is 12, and every call's `costBasis` is `token_estimate`. `usage.estimated_cost` is not mapped to `reportedCostUsd`. | `deferred-work.md` "Deferred from: 0005 acceptance"; public run JSON, this run | **fix now** |
| L10 | **One open accounting issue blocks every new reservation in the period.** `reserve` asserts `llm_period_admission` with `EXISTS (... llm_operations.issue IS NOT NULL ...)` across the period, and the catch tells the caller only that "Run or shared period budget refuses this reservation." A revise refused with `accounting_uncertain` has also surfaced as HTTP 400 and left a NULL-eval child. Admin reconcile controls exist (#71) and do not by themselves narrow that CHECK. | `src/shared/db/repos/llmAccountingRepo.ts:100-139`; `deferred-work.md` #66 and the 3.37 create-story pointer | **fix now** — distinct refusal, and a decision on whether one issue blocks the period |
| L11 | **Staging observability is on; the timeout line still cannot be joined to a Run.** `env.build` replaces the inherited observability object with logs, invocation logs, and traces at head sampling rate 1. Production keeps the top-level `{ "enabled": true }`. That is the #70 change. It does not add `runId` to L2. | `wrangler.jsonc:31` and `222-227`; commit `c4ba0e0` (#70) | **accept** the staging traces. The log gap stays L2 |
| L12 | **Patrick approved Illinois entry 101 and rejected entry 102.** The frozen 9:01 AM ET plan named draft `de-case-il-cftc-481187549` (entry 102). He rejected that draft at `2026-10-11T13:03:34.656Z` and approved `de-case-il-cftc-481187548` (entry 101) at `2026-10-11T13:06:14.950Z`, unedited, `decided_by` Patrick. At 9:12 AM ET he ruled: accept entry 101 as the 3.37 publication, with an honest note on the mix-up. All five rejects use public reason `dev` and `reject_reason_private` null, so `dev` is on the staging evidence page. The story's acceptance criterion outside the frozen block was updated to name entry 101 and those five public reasons. Story 4.8, now `backlog`, requires the Approve label or its confirmation to name the entry number so 101 and 102 are distinguishable, and it records the same 9:12 AM ET ruling. It does not implement that help yet. | `spec-3-37` Spec Change Log and Evidence table; public drafts, this run; `epics.md` story 4.8, AC — Confirm the draft; `sprint-status.yaml` `4-8-admin-approver-control-help: backlog` | **accept** entry 101 as the publication he ruled. **fix now** is implementing story 4.8 after the Epic 4 entry gate, not inside this epic |
| L13 | **There is no undo and no redraft.** The Approval Gate has no unpublish path, so the published `docket_events` row `de-case-il-cftc-481187548` cannot be cleanly reverted. `seenEventIds` treats an event as seen when a `docket_events` row exists or any draft points at that id, whatever the outcome. A later Run skips entry 102 and the other four rejects. Story 4.8 says an undo or redraft path is out of its scope and points at this gap. | `deferred-work.md` "Deferred from: story 3.37 publication"; `courtListener.ts:519-546`; `epics.md` story 4.8 Out of scope | **fix now** |

### Aggregate views

Narrowed. No dependency-cruiser or madge graph was produced. The architecture check is an import search, not a cycle proof.

- **Architecture delta.** The only `src/surfaces` import of `pipeline` is the test file `src/surfaces/ops/evidenceDetail.test.tsx`, which imports `SHORT_DESCRIPTION_SOURCE_NOTE`. Production surface modules were not found importing `pipeline`, `shared/db`, or `zod`. Pipeline modules still own D1. This matches the boundary the 2026-09-24 retro checked; it is not a new cycle analysis.
- **Duplication.** Description-source rules live in `courtListener.ts` (`DescriptionSource`, `SHORT_DESCRIPTION_SOURCE_NOTE`) and are re-tested in `yoloPolicy.ts` by a single string compare. The #74 review asks for one shared module. No second publish path was added: `decide` remains the F1 writer (`spec-3-37` Code Map).
- **Size growth.** Current line counts, after the epic: `gateway.ts` 1,815, `EvidenceDetail.tsx` 1,221, `courtListener.ts` 1,182, `ApprovalQueue.tsx` 1,176, `LoopControls.tsx` 1,125, `submitTurn.ts` 1,061. `git_evidence` `files` ranks tests above those sources (`adminApi.test.ts` net +3,579, `submitTurn.test.ts` +3,207, `courtListener.test.ts` +2,744, `deepinfra.test.ts` +2,109, `gateway.test.ts` +2,105). The source files are large single-purpose modules. **Defer** a split. Size is not the defect.
- **Pattern divergence.** DeepInfra fetch init is `redirect: "manual"` with a comment that Workerd accepts only `follow` or `manual`. The OpenRouter endpoints fetch was not updated to that init (L7). Status words `awaiting` / `stopped` stay the locked set; `epics.md` stories 3.1 and 3.7 were reconciled in the September retro and that action is `done`.
- **Spec-to-implementation reconciliation.** The as-built acceptance Run and the published row match `spec-3-37`'s 2026-10-11 change log and the amended acceptance criterion (entry 101, five public `dev` rejects, Run `published`). They do not match the frozen 9:01 AM ET plan, which the spec says to keep verbatim. `epics.md` story 3.36 still names GLM-5.3-Flash (L8). Story 3.38's `epics.md` entry lacks the user-story form and the concrete limits the review recorded (15 s spacing, 3 attempts, 6-minute wait, 8-minute poll). R13 (late RECAP entries older than the poll floor) and R14 (a failed child revision blocks its chain) remain deferred from the September retro; this pass did not find a later story that closed them.

### Verification gaps

| # | Gap | Evidence | Disposition |
|---|-----|----------|-------------|
| V1 | No captured authenticated CourtListener docket-entries fixture with `recap_documents__` nested keys. Synthetic `short_description` cases exist. A parser drift against the live field names would not fail those cases. 0005's logs were the live check. | `deferred-work.md` #74 fixture bullet; `courtListener.test.ts` short-description cases | **fix now** — a scrubbed capture, when a token or a saved body is available |
| V2 | The 120 s DeepInfra abort test checks the abort signal and liability. It does not assert the `provider_call_failed` warn. Opaque-redirect tests use a hand-built response. | `deferred-work.md` #69 | **defer** — test-only, named in the action list |
| V3 | `DailyRunWorkflow.run` execution was the 3.21 gap (R15). Story 3.34 closed that action. This pass did not re-run the suite. The public 0005 record shows a real Run reached `published` with six evaluated drafts, so the "not wired" failure mode is not what staging did on that day. | `sprint-status.yaml` `epic-3-retro-executing-workflow-regression` `done`; public evidence counts above | **accept** as closed by 3.34 plus the live Run. Not re-opened |

## Behavior verification

Read-only GETs on 2026-10-11 UTC. No admin POST, no paid call, no D1 write. Log: `/opt/cursor/artifacts/epic3-public-read-2026-10-11.log`.

| Check | Observed |
|---|---|
| `GET https://ops-build.predictionmarketlitigation.com/api/runs/run-20261010-0005` | HTTP 200. `status` `published`, `spendCents` 12, `reservedCents` 0, `uncertainCents` 0, `budgetCents` 100, `accountingIssueCount` 0, `spendBasis` `budget_accounting`, `reportedCostCents` null, `unmeasuredCallCount` 12. 12 `llmCalls`, all `deepseek-ai/DeepSeek-V4-Flash`, `costBasis` `token_estimate`. |
| Drafts on that payload | Entry 101 `de-case-il-cftc-481187548` `approved`, `decidedBy` Patrick, `rejectReason` null. Entry 102 `481187549` and the three New York drafts and Furcolo are `rejected`, `decidedBy` Patrick, `rejectReason` `dev`. |
| Evidence events on that payload | 34 events: 6 `draft.created`, 6 `draft.evaluated`, 6 `guardrails.passed`, 6 `gate.decided`, 1 `run.completed`. Furcolo's `gate.decided` `approvedText` is the unnumbered-entry sentence. |
| `GET https://ops-build.predictionmarketlitigation.com/runs/run-20261010-0005` | HTTP 200. |
| `GET https://build.predictionmarketlitigation.com/api/cases/case-il-cftc` | HTTP 200. `docketEvents` is one id: `de-case-il-cftc-481187548`. `481187549` is absent. |
| `GET https://build.predictionmarketlitigation.com/api/developments` | HTTP 200. Seven items. The first is `de-case-il-cftc-481187548` / `case-il-cftc`. |
| Production brochures | Both `https://predictionmarketlitigation.com/` and `https://ops.predictionmarketlitigation.com/` HTTP 200, 49404 bytes, SHA-256 `bffcd5c604008e866cc2d71a0b9aa74478ba024167898f45fc910f3f0d41b270`. |

Authenticated queue clicks were not repeated. The spec records Patrick's clicks; this pass only read the public result. `npm test` was not re-run for this document. `npm run check` is the pre-push gate for the markdown add.

## Previous-retro follow-through

`sprint-status.yaml` `action_items` is readable. Rows already `done` were not re-opened. Selectors below are the ids a later `--set-action-status` would need. Written before Patrick's 10:07 AM ET ruling: Nothing was written.
Applied after that ruling: `sprint_status.py update` set item 17 and the live-loop row to `done`, and Epic 2 items 4 and 6 to `in-progress`.

### Epic 3 rows that are not `done`

| id | Landed? | Evidence | Proposed status |
|---|---|---|---|
| `epic-3-retro-item-17-deploy-current-main-to-pml-build-after-t` | The deploy-and-gateway half landed. The action text still says "confirm which OpenRouter gateway path returns 200". Patrick superseded OpenRouter with DeepInfra, then with DeepSeek-V4-Flash. | `spec-3-36`: revision `89d3d36` on `pml-build`, Worker `b47b37cd-9f5f-4fb2-a681-131c9f0df427`, `gateway_config` v4, all five roles on `deepseek-ai/DeepSeek-V4-Flash`. Public 0005: 12 calls, that model, HTTP 200 on the run API. | `done`. Applied after Patrick's 10:07 AM ET confirmation. The sprint note records that OpenRouter was superseded and that `run-20261010-0005` on `deepseek-ai/DeepSeek-V4-Flash` is the gateway evidence. |
| `epic-3-retro-live-governed-loop-acceptance` | The publication landed, on entry 101 rather than the 9:01 AM ET entry 102. | `spec-3-37` change log and evidence table; public case API and run JSON in Behavior verification. Patrick, 9:12 AM ET 2026-10-11: accept entry 101 as the 3.37 publication. | `done`. Applied after the same confirmation. The sprint note records that the published row is entry 101. |

The other Epic 3 action rows in the file are `done`, with notes pointing at stories 3.23, 3.24, 3.25, 3.26, 3.27, 3.28, 3.29, 3.30, 3.31, 3.32, 3.33, 3.34, and 3.35. This pass did not reopen them. `epic-3-cc-item-1-backfill-epics-md-stories-3-14-to-3-21` is `done` via story 3.26.

### Epic 2 rows that are not `done`

| id | Landed? | Evidence | Proposed status |
|---|---|---|---|
| `epic-2-retro-item-3-decide-unknown-operational-status-ux-fil` | No evidence of a completed UX decision | `src/surfaces/apex/states/StateFilters.tsx:5-7` is still Go / Restricted / Banned. `boardView.ts` still has an `unknown` rank, and `StateDetail.tsx` can render `StatusBadge status="unknown"`. There is still no filter chip. | left `open`, as confirmed. The product question is deferred to Epic 4 planning. |
| `epic-2-retro-item-4-break-the-deferred-fragility-family-fail` | Partial | `src/surfaces/apex/circuits/useCircuitData.ts:125` uses `fetchWithTimeout`. The `catch` at lines 132–136 still settles the slice so a failed fetch renders the empty board. | `in-progress`. Applied after Patrick's 10:07 AM ET confirmation. |
| `epic-2-retro-item-6-decide-click-test-harness-jsdom-testing` | Partial | The harness decision is in the sprint note (jsdom + Testing Library). Mount tests exist for Evidence, the approval queue, pending drafts, and loop controls. This pass did not prove the seven apex fetch hooks named on the item are covered. | `in-progress`. Applied after the same confirmation. |
| `epic-2-retro-item-7-burn-down-the-patrick-decision-backlog-d` | Partial, donation copy only | `DONATE_URL` is still `#coffee` (`src/surfaces/apex/ApexShell.tsx:53`) with `DONATIONS_OPEN_SOON`. The real donation URL is still Patrick's decision. The rest of the backlog on that row has no new landing evidence in this pass. | left `open`, as confirmed |

## Action items

Written before Patrick's 10:07 AM ET ruling: Proposed, not applied. No code, spec, or sprint-status edit goes with this list.
Applied after that ruling: the 37 items were appended to `sprint-status.yaml` as `open`.
Owner is a role. "Epic 4 entry" means the gate in `epics.md` (Epic 4 entry dependency, updated at `f531e4e`) and the sprint-status comment on `epic-4`: story 3.37 and an accepted Epic 3 retrospective. Story 4.8 waits on that same gate and does not open it. None of the deferred-work items below are that gate. Two of them gate a narrower later step, and the notes say so.

1. **Add an unpublish path, or an explicit operator procedure, for a published `docket_events` row.** The gate cannot revert `de-case-il-cftc-481187548` today. Owner: Patrick decides the contract; agent implements. Epic 4 entry: no. (L13)
2. **Let a rejected docket id be drafted again.** `seenEventIds` treats any draft outcome as seen. Owner: agent. Epic 4 entry: no. (L13)
3. **Implement story 4.8, admin approver control help.** The story is already `4-8-admin-approver-control-help: backlog` at `f531e4e` (PR #77). The Approve label, or its confirmation, names the entry number so Illinois 101 and 102 are distinguishable. Hover and keyboard focus state whether each listed control is paid, public, and undoable. Mark private is an explicit choice before submit. Owner: agent, after the Epic 4 entry gate. Epic 4 entry: no. The story text says it does not block that gate, and it does not add undo or redraft. (L12)
4. **Decide whether published `docket_events` and the public tracker carry `descriptionSource` or another thin-text label.** Owner: Patrick and the engineering manager. Epic 4 entry: no. Epic 4 publishing of short-text docket rows: yes, per the #74 review. (L5)
5. **Extend `isThinSourceText` beyond `descriptionSource === "recap_short_description"`** so a one-line `recap_description` cannot skip the thin-text block. Owner: agent. Epic 4 entry: no. (L4)
6. **Cite an unnumbered docket entry without a zero `citationCompleteness`.** Furcolo is the example: `entry_number` null, docket-root link, body "docket unnumbered entry". Owner: agent. Epic 4 entry: no. (L6)
7. **Allow a later full text to replace a short-description admission** instead of id-deduping it forever. Owner: agent. Epic 4 entry: no. (L5)
8. **Move `DescriptionSource` and `SHORT_DESCRIPTION_SOURCE_NOTE` into one shared module.** Owner: agent. Epic 4 entry: no.
9. **Reconcile `epics.md` story 3.38** to the user-story form and the concrete limits (15 s spacing, 3 attempts, 6-minute wait budget, 8-minute poll). Owner: agent. Spec reconciliation. Epic 4 entry: no.
10. **Correct `epic-3-context.md` so a timeout is described as retried**, not failed on the first response. Owner: agent. Epic 4 entry: no.
11. **Keep `timeoutFact` and the summary `timeouts` count when pacing stops during a timeout retry.** Owner: agent. Epic 4 entry: no. (L2)
12. **Add `runId` to the `courtlistener_request_timeout` log.** Owner: agent. Epic 4 entry: no. (L2, L11)
13. **Bound a CourtListener body that stalls after the headers.** `response.json()` is otherwise limited only by the 8-minute poll deadline. Owner: agent. Epic 4 entry: no.
14. **Read the first-fetch calendar date once per Run.** `pollDocket` calls `etCalendarDate` on every docket, so a poll that crosses midnight in America/New_York can apply two dates. Owner: agent. Epic 4 entry: no.
15. **Count an already-stored entry as seen when it is also before the cutoff.** The cutoff check runs before the seen check, so a stored row older than the cutoff never increments `seen`. Owner: agent. Epic 4 entry: no.
16. **Specify the delayed-arrival policy (R13), including first-fetch backfill and a skipped entry that a later-dated sibling publishes past.** `dated < baseline.date` drops the older unseen row once a newer one is published. Owner: Patrick decides the policy; agent implements. Epic 4 entry: no.
17. **Add a scrubbed authenticated CourtListener docket-entries fixture** with `recap_documents__` nested keys, and a test that fails if `short_description` is missing. Owner: agent, once a token or a saved body exists. Epic 4 entry: no. (V1)
18. **Treat `attachment_number` arriving as a numeric string as an attachment**, not the main document. Owner: agent. Epic 4 entry: no.
19. **Scrub a CourtListener error body that echoes the token in a non-exact form** (URL-encoded, prefixed, or different case). Today only the exact token string is redacted. Owner: agent. Epic 4 entry: no.
20. **Reconcile DeepInfra's actual charges for `run-20261010-0005`.** Map them onto `reportedCostUsd`. Public settlement is `token_estimate` and `reportedCostCents` is null on 12 calls. Owner: Patrick supplies the billing export; agent maps it. Epic 4 entry: no. This waits on Patrick's billing export. It was not done in this retrospective. (L9)
21. **Pointer only: renew the staging DeepInfra budget at $1 for 7 days on `deepseek-ai/DeepSeek-V4-Flash`.** Patrick ordered that renewal at 10:07 AM ET on 2026-10-11. It is handled in a separate pull request. This retrospective does not create the period, call DeepInfra, or edit gateway config. Owner: Patrick, in that separate pull request. Epic 4 entry: no. (L8, L9)
22. **Distinguish a period-issue refusal from a budget refusal, and decide whether one open `issue` blocks every Run in the period.** `reserve` folds both into one CHECK message. Owner: Patrick decides the scope; agent implements the message. Epic 4 entry: no. (L10)
23. **Stop a failed revise from stranding a NULL-eval child.** Gateway or provider failure, and `accounting_uncertain`, should be a 409/423 with a reason, without creating the child. Decide whether a failed child is terminal so the parent can be revised again (R14). Owner: agent; Patrick decides the terminal rule. Epic 4 entry: no. (L10)
24. **Bound DeepInfra error-body reads, reject an empty or four-character account id, and share the path-mask helper.** Owner: agent. Epic 4 entry: no.
25. **Size `STEERING_POST_TIMEOUT_MS` for catalog preflight plus prepare plus two chats, and scale the draft-and-review step timeout with `draftCount`.** The steering client timeout is 250 s against a worst case near 480 s. The review step timeout is a fixed 20 minutes. Owner: agent. Epic 4 entry: no.
26. **Reject non-integer and over-large `max_tokens`, reject a non-scalar priority or flex value, skip an unparseable span in `lastJsonObject`, and record a tool denial when a DeepInfra reply is prose or a think tag.** `parseConfigProposal` and `parseToolRequest` still parse strictly. Owner: agent. Epic 4 entry: no.
27. **Fix DeepInfra release evidence.** Keep `attempts` and every `aigLogId`. Do not mark an abort during the backoff sleep as uncertain. Log a later-attempt success at info, not `console.warn`. Owner: agent. Epic 4 entry: no.
28. **Send the catalog User-Agent and `redirect: "manual"` on the OpenRouter endpoints fetch.** Owner: agent. Epic 4 entry: no. Live acceptance no longer depends on OpenRouter. The unverified `/openrouter/v1/chat/completions` question is **accepted** as superseded by the DeepInfra path that returned the 0005 calls. (L7)
29. **Alias `currentHeadSql` inside `UPDATE drafts`** so the CTE's `FROM drafts` does not shadow the outer name. The result is correct and slow at scale. Same pattern in `READY_HEAD_SQL`. Owner: agent. Epic 4 entry: no.
30. **Tighten the awaiting-run reject route.** A 2xx with a missing or bad body should say the outcome is unknown and reload. Validate `rejectedCount` as a positive integer. Test that an unauthenticated caller is refused before the body is parsed. Owner: agent. Epic 4 entry: no.
31. **Finish the admin reconcile follow-ups from the #71 review.** Reuse `requestId` on an unchanged retry. Keep the form across a poll unmount. Derive validation from `ReconciliationInputSchema`. Use `ADMIN_POST_TIMEOUT_MS` in the timeout sentence. Add `aria-describedby` / `aria-invalid` and a "(public)" label on the evidence reference and note. Update `docs/llm-accounting.md` for the admin path and `accountingOperations`. Parallelize the loop GET and trim it to open operations. Give `version` its own schema. Owner: agent. Epic 4 entry: no.
32. **Assert the `provider_call_failed` warn in the 120 s abort test, and stub an opaque redirect with a runtime response.** Owner: agent. Epic 4 entry: no. (V2)
33. **Start the gateway seed budget test from a non-default budget and version, and pass the fixture rate string into the 19-cent `tokenCostCents` test.** Owner: agent. Epic 4 entry: no.
34. **Pass an `AbortSignal` into `SourceCheck` so `withDeadline` can cancel the fetch.** Closed for the two live seams that already time out internally. Still open for a connector that ignores both. Owner: agent, with the next connector. Epic 4 entry: no.
35. **Mount-test the PendingDrafts and RunLog hung-GET empty state, and pin migration 0017 idempotence by re-applying the migration text** from `env.TEST_MIGRATIONS` rather than a hand-written `INSERT … DO NOTHING`. Owner: agent. Epic 4 entry: no.
36. **Close the story 3.28 leftovers.** Prevent concurrent guardrail pass and failure receipts from contradicting each other. Distinguish revision eligibility from decision readiness on a stopped Run. Benchmark the readiness queries at a representative volume. Owner: agent. Epic 4 entry: no.
37. **Reconcile `epics.md` story 3.36 so the acceptance model is `deepseek-ai/DeepSeek-V4-Flash`.** The story body still requires `zai-org/GLM-5.3-Flash`. Owner: agent. Spec reconciliation. Epic 4 entry: no. Not applied in this document. (L8)

`withDeadline` not cancelling work, the explicit Workflow step timeout, and the non-running `budget_stopped` label remain as the September retro left them where a later story has not replaced them. Item 25 covers the fixed 20-minute review step. Item 34 covers `SourceCheck` cancellation. They are not a second copy of those rows.

## Acceptance verdict

### Machine verdict (history)

**rejected** — criteria **declared**. This is the verdict the evidence produced before a human spoke. It stays in this section so a later reader can see what was overridden.

The machine verdict was **rejected** because `pending_stories` contained `3-37-prove-the-live-governed-loop-and-reassess-epic-3`. Unfinished delivery is not an open finding about a finished epic. The publication evidence below was already on the record. It did not soften that rule.

- Epic goal (`epics.md`): a real docket change goes draft → gate → publish → evidence. `run-20261010-0005` did that for Illinois entry 101. Public Evidence, the staging case API, and the developments feed match. Production brochure hashes are unchanged.
- Story 3.37's amended acceptance criterion names entry 101 (`481187548`), five public `dev` rejects, a `published` Run, and the change-log note. The public read matches that criterion. The frozen 9:01 AM ET plan named entry 102. Patrick's 9:12 AM ET ruling accepts 101 and requires the mix-up to stay visible.
- Open items L2, L4–L6, L9, L10, and L13 were real. They are why an override, if given, would be **accepted-with-open-items** and not a clean **accepted**.

### Human override — 10:07 AM ET, 2026-10-11

Patrick ruled, verbatim:

> Accept Epic 3 with open items, mark 3.37 and Epic 3 done, apply the recommended action-item changes, and renew the staging DeepInfra budget at $1 for 7 days on V4-Flash.

**accepted-with-open-items** — criteria **declared**. A human decision overrides the machine verdict. The frontmatter `verdict` matches this override.

`3-37-prove-the-live-governed-loop-and-reassess-epic-3` and `epic-3` are `done`. The open items in this document stay open. **Epic 4 is unblocked**: story 3.37 is done and this retrospective is accepted with open items, which is the entry gate in `epics.md`. `epic-4` stays `backlog`. No story 4.x was started, including story 4.8.

The budget renewal in that quote is action item 21. It is a pointer to a separate pull request. This retrospective does not implement it.

## Open questions

1. **Answered.** Override the machine verdict to **accepted-with-open-items**. Applied above.
2. **Answered.** The four `--set-action-status` transitions in Previous-retro follow-through were confirmed and applied. Epic 2 items 3 and 7 stay `open`.
3. **Answered as a pointer.** Renew the staging DeepInfra budget at $1 for 7 days on `deepseek-ai/DeepSeek-V4-Flash`. Separate pull request. Not implemented here. (Item 21.)
4. **Deferred to Epic 4 planning.** The unpublish and redraft contract (items 1 and 2). Entry 101 remains the 3.37 publication.
5. **Deferred to Epic 4 planning.** Whether published docket rows carry a thin-text label (item 4).
6. **Deferred to Epic 4 planning.** Whether `unknown` operational status is a filter chip or only a KPI and detail badge. `epic-2-retro-item-3-decide-unknown-operational-status-ux-fil` stays `open`.
7. **Waiting.** Item 20, reconciling DeepInfra's actual charges for `run-20261010-0005`, waits on Patrick's billing export.

## Sprint-status update

`sprint_status.py update` is the Phase 5 write for the retrospective key, the confirmed action statuses, the appended open items, and the echoed verdict. That script does not set story or epic keys and does not write action-item notes. After it returns, the same comment-preserving YAML round-trip sets `3-37-prove-the-live-governed-loop-and-reassess-epic-3` and `epic-3` to `done`, and writes the two closure notes the confirmation required. `epic-4` is not touched. `epics.md` is not touched.

`sprint_status.py update` returned `ok: true`, `retro_key_found: true`, `retro_status_before: done`, `retro_status_after: done`, `action_items_added: 37`, `action_items_updated: 4`, `last_updated: 10-11-2026 14:12`, `verdict: accepted-with-open-items`. The follow-up round-trip then set the two development-status keys and the two closure notes. `detect-epic --epic 3` after that write reports `story_count: 38`, `pending_stories: []`, and `retro_status: done`. `epic-4` and `4-8-admin-approver-control-help` remain `backlog`.
