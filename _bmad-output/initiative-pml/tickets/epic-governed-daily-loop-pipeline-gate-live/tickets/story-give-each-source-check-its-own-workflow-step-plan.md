---
title: '3.41 — Give each source check its own workflow step'
type: feature
ticket: 41
created: '2026-12-11'
status: draft
baseline_revision: c53264205b76bfa22ef944fe12ffb486b1fbdd45
route: full
route_source: auto
risk: low
review: ''
review_source: ''
lenses_ran: []
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/initiative-pml/architecture/architecture.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** A daily Run still polls every snapshotted source inside one `step.do("run-daily-step")` with no step config. That step's timeout and default retries are shared, so one check can spend the budget the others need.

**Approach:** Poll each snapshotted source in its own workflow step, in snapshot order, with retries limit 0 and a timeout above that check's existing poll deadline. The Run stays one record. `draft-and-review` stays a later step and does not run when there are zero Drafts.

## Boundaries & Constraints

**Always:** Steps follow snapshot order. Each source step uses retries limit 0 (one attempt) and `delay: 0`. Its timeout is above that check's poll deadline and at most 30 minutes. `DeadlineError` stays a timeout skip. Any other check throw stays a scrubbed `run.failed` `{ reason: "error" }` inside the step. Timeout, access, scrubbed failed, and `run.failed` count as source failures. `not wired` does not. Drafts finish `awaiting` even when another source failed. Zero Drafts plus a source failure finish `failed`. Zero Drafts and no source failure finish `empty`. CourtListener, CFTC press, and SCOTUS docket stay Tier-1. Legal news leads stays Tier-2. Consulted and skipped sources, with reasons, stay on the Run.

**Never:** Do not deploy, call staging or production, or make a paid model call. Do not add a queue. Do not add a source; Story 3.40 does that. Do not change CourtListener pacing or fail-on-first. Do not emit Drafts or write tracker rows from CFTC press, SCOTUS docket, or Legal news leads. Do not change poll deadlines or `CONNECTOR_TIMEOUT_MS`. Do not change the snapshot or the Run id. Do not run `draft-and-review` with zero Drafts. Do not let a check error escape its step. Do not call `step.sleep`. Do not create a second Draft.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Four seeded sources | CourtListener, CFTC press, SCOTUS docket, Legal news leads | One step each, in that order, retries limit 0, timeout above that poll | Later steps still run |
| Poll deadline | One check hits its `pollTimeoutMs` | That source skips `timeout`; siblings keep their own timeouts | `DeadlineError` stays in the step |
| Thrown check | One check throws | Scrubbed `run.failed` for that source; siblings run | The throw stays in the step |
| Drafts and a failure | One Draft, another source fails | One Run, status `awaiting` | The failure stays on the Run |
| Zero Drafts, failure | Timeout, access, scrubbed failed, or `run.failed` | Run `failed` | Not `empty` |
| Zero Drafts, clean | Consulted, or only `not wired` | Run `empty` | No `draft-and-review` |
| Unknown name | A name with no check | Its own step, skip `not wired`; seeded sources still run | `not wired` is not a failure |
| Replay | Same instance | Same Run id; a cached step does not call the check; no second Draft | First observation wins |

</frozen-after-approval>

## Open Questions

1. **What timeout does each source step use?** The story requires a timeout above that check's existing poll deadline and does not name the duration. CourtListener's poll is 8 minutes (`480_000` ms). Each seeded page's poll is 20 seconds. A name with no `pollTimeoutMs` uses the 60-second connector deadline. A custom Workflow step timeout must be 30 minutes or less. The platform default, when no retry config is passed, is 10 minutes.
   - **10 minutes on every source step.** The current default ceiling. Above 8 minutes, 20 seconds, and 60 seconds. Each source gets the budget the shared step has today, and one check can no longer spend it for the others.
   - **One duration per check, just above that check's poll.** CourtListener above 8 minutes, each seeded page above 20 seconds, and a name with no check above 60 seconds. The story does not say the margin. Zero margin lets the step timeout race the poll deadline.
   - **30 minutes on every source step.** The longest custom timeout the platform allows, above every current poll. A check that misses its poll deadline can occupy the step until that cap.

## Code Map

- `src/pipeline/workflow/dailyRun.ts` `DailyRunWorkflow.run` (314–379) — `attach-run`, then `run-daily-step` with no config (358–359), then `draft-and-review` only when `draftCount > 0` (374–377) with `{ retries: { limit: 0, delay: 0 }, timeout: "20 minutes" }`. Replace the shared poll with one step per snapshot source. Keep attach, the Run id checks, and `draft-and-review`.
- `src/pipeline/workflow/dailyRunSteps.ts` `monitorAndPackage` (207–221), `packageDailyRun` (275–303), `completeDailyStep` (191–205), `reviewDailyRun` (309–324) — one loop polls `checks[name] ?? stubCheck`. Awaiting or stopped does not poll. Zero Drafts complete here; Drafts stay `running` for review. Extract the one-source body. Do not finish the Run inside it.
- `src/pipeline/connectors/connector.ts` `observe` (132–176), `runConnector` (217–269) — reuse the skip and first-observation behavior. `SourcePersistenceError` still rethrows. Do not change it.
- `src/pipeline/connectors/sources.ts` `POLL_SOURCES` (5–26) — do not edit. Polls: `COURTLISTENER_POLL_TIMEOUT_MS` 8 minutes (`courtListener.ts` 335, 1180); `SEEDED_PAGE_POLL_TIMEOUT_MS` 20 seconds (`publicSource.ts` 16, 222); `CONNECTOR_TIMEOUT_MS` 60 seconds (`timeouts.ts` 38, `connector.ts` 122–129).
- `src/pipeline/workflow/dailyRunRecovery.test.ts` `Checkpoints` (56–76) caches by step name. The test at 250–258 expects no config on `run-daily-step`. Retarget `lose` / `values.delete("run-daily-step")` to the source step under test.
- `src/pipeline/workflow/runAdmission.test.ts` (105–118, 400–406) — same name cache. Cache the per-source acks so the old replay throws before the check runs.
- `src/test/nativeWorkflow.ts` `gatewayDeps` (41–42) — `dailyRun.native.test.ts` (122–129) waits for that increment inside a checkpoint. Call it from the zero-Draft finish callback and from `draft-and-review`, not from source steps.
- `dailyRun.test.ts` and `gatewaySeed.test.ts` call `packageDailyRun` in-process. Keep that path on the same one-source function.

## Tasks & Acceptance

**Execution:**
- [ ] `src/pipeline/workflow/dailyRunSteps.ts` — `packageOneSource` for one snapshot source. Awaiting or stopped returns the stored outcome and does not call the check. Any other non-`running` status returns `skip`. `running` calls `runConnector`. `packageDailyRun` loops it. The one-source function does not finish the Run.
- [ ] `src/pipeline/workflow/dailyRun.ts` — one `step.do` per snapshot source, name `source-check:` plus the source name, retries `{ limit: 0, delay: 0 }`, timeout from Boundaries. All-skip finishes admission and returns. Zero Drafts call `finish-sources`, which runs `afterPackaging`. Drafts call the existing `draft-and-review`. Do not call `packageDailyRun` here.
- [ ] `src/pipeline/workflow/dailyRunRecovery.test.ts` — one configured step per source, in order; a timeout or throw still runs later steps; a lost source checkpoint does not call that check twice or insert a second Draft.
- [ ] `src/pipeline/workflow/runAdmission.test.ts` — cache the per-source acks in the old-replay test.
- [ ] `src/pipeline/workflow/dailyRun.native.test.ts` — re-run as-is. Change it only if restart no longer sees `gatewayConstructions` inside a checkpoint.

**Acceptance Criteria:**
- Given the four seeded sources, when a Run packages them, then each check is its own step, in snapshot order, with retries limit 0 and a timeout above that check's poll deadline.
- Given a poll deadline or a thrown check, when that step finishes, then the other steps run and the failure is the existing scrubbed skip.
- Given zero Drafts, when packaging finishes, then `draft-and-review` does not run; a source failure finishes `failed`, and no source failure finishes `empty`.
- Given a resumed instance, when cached source steps return, then the Run id is unchanged and the check is not called again.
- Given `npm run check` and `npm test`, when they run, then both exit 0. No deploy and no live or paid call.

## Implementation Notes

## Plan Change Log

## Review Triage Log

## Design Notes

Replay must call the same step names as the first run. Branch on the cached acks, not a fresh status. The test doubles cache one value per name, so names are `source-check:` plus the source name.

```text
attach-run
source-check:<each snapshot source, in order>
finish-sources      # ack draft counts sum to 0
draft-and-review    # that sum is greater than 0
```

`finish-sources` only runs today's zero-Draft `afterPackaging`. It is not a source step. With no retry config, Workflows default to retries limit 5 and timeout `"10 minutes"` ([Sleeping and retrying](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/)). Custom timeouts must be 30 minutes or less ([Rules of Workflows](https://developers.cloudflare.com/workflows/build/rules-of-workflows/)). `env.d.ts` `WorkflowStepConfig` has optional `timeout` as `` `${number} ${unit}` `` or a number. `draft-and-review` already passes retries and timeout together. The duration is the open question. Do not choose it in code before it is in Boundaries.

## Verification

**Commands:**
- `npm run check` — expected: exit 0
- `npm test` — expected: exit 0
