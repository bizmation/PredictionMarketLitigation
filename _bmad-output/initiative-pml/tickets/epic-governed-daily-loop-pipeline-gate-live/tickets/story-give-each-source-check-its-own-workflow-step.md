---
id: 41
type: story
title: "Give each source check its own workflow step"
parent: epic-governed-daily-loop-pipeline-gate-live
covers: [R2, R15]
after: [39]
refined: true
hitl: false
risk: low
---

# Give each source check its own workflow step

## Description

Epic 3 still packages every source check in one shared workflow step. This story creates the per-source timeout and retry boundary and the durable step boundary. Story 3.40 adds further sources onto these steps.

## Requirements

1. **Per-source workflow step** (R2, R15)
   **Given** a daily Run whose snapshotted sources are CourtListener, CFTC press, SCOTUS docket, and Legal news leads
   **When** the Run packages those sources
   **Then** each source check is its own workflow step
   **And** the steps run in snapshot order
   **And** each step uses retries limit 0 and a timeout above that check's existing poll deadline

2. **One check does not spend another's step timeout** (R2, R15)
   **Given** those four source checks
   **When** one check reaches its existing poll deadline
   **Then** the existing DeadlineError still produces the timeout skip
   **And** any throw is caught into a scrubbed failed skip
   **And** the other checks still run in their own steps
   **And** that check does not consume their step timeouts

3. **Retries stay on that source** (R15)
   **Given** those four source checks
   **When** the Run packages those sources
   **Then** each source step uses retries limit 0
   **And** the step does not re-run that source's check or the other sources' checks
   **And** it does not create a second Draft for the same change

4. **The Run stays one record** (R15)
   **Given** a daily Run that packages the four seeded sources
   **When** packaging finishes
   **Then** the Run is still a single record
   **And** Drafts present finish the Run awaiting, including when another source failed
   **And** a timeout skip, an access skip, a scrubbed failed skip, or a run.failed error counts as a source failure
   **And** a not wired skip does not count as a source failure
   **And** zero Drafts and a source failure finish the Run failed
   **And** zero Drafts and no source failure finish the Run empty, including when the only skip is not wired

5. **Seeded sources stay consulted or explicitly skipped** (R2)
   **Given** the four seeded sources and a check that has not used up its step timeout
   **When** the Run packages that check
   **Then** CourtListener, CFTC press, SCOTUS docket, and Legal news leads are consulted, or skipped with a scrubbed access reason

6. **A name with no check stays not wired** (R2)
   **Given** a daily Run whose snapshotted sources include a name other than those four
   **When** the Run packages that source
   **Then** that source check is its own workflow step and is skipped as not wired
   **And** that skip does not stop the four seeded sources from being consulted or skipped with a scrubbed access reason

7. **This story stays off live services** (R2, R15)
   **Given** this story
   **When** it is carried out
   **Then** this story does not deploy, call staging or production, or make a paid model call

## Boundaries

- Must not change: CourtListener, CFTC press, and SCOTUS docket stay Tier-1, and Legal news leads stays Tier-2.
- Must not change: CourtListener request pacing, and an access failure on CourtListener still fails that source on the first response.
- Must not change: CFTC press, SCOTUS docket, and Legal news leads do not emit Drafts or write live tracker rows, including when the page contains a docket number.
- Must not change: the Run keeps its snapshotted sources, and each source step uses retries limit 0.
- Must not change: draft-and-review stays a separate step and does not run when the Run has zero Drafts.
- Must not change: a resumed Run keeps the same Run id.
- Must not change: this story adds no source beyond the four seeded names, and it does not add a queue.
- Touch point: public Run evidence — sources consulted and skipped, with reasons, stay on the Run; owner: epic-governed-daily-loop-pipeline-gate-live

## References

- parent — _bmad-output/initiative-pml/tickets/epic-governed-daily-loop-pipeline-gate-live/epic-governed-daily-loop-pipeline-gate-live.md, section Requirements
- parent — _bmad-output/initiative-pml/tickets/epic-governed-daily-loop-pipeline-gate-live/epic-governed-daily-loop-pipeline-gate-live.md, section Notes
- architecture — _bmad-output/initiative-pml/architecture/architecture.md, section Epic 3 corrective invariants — approved 2026-09-24
- architecture — _bmad-output/initiative-pml/architecture/architecture.md, section API & Communication Patterns

## Notes

- Waits on story 3.39 because: that story consults the four seeded sources, and it is done.
