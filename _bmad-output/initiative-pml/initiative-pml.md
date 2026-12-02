---
id:
type: initiative
title: "PML"
parent:
covers:
sources:
  - _bmad-output/initiative-pml/prd-PML-2026-06-18/prd-PML-2026-06-18.md
companions:
  - _bmad-output/initiative-pml/architecture/architecture.md
  - _bmad-output/initiative-pml/design_handoff_pml/design_handoff_pml.md
after: []
hitl: false
risk: low
---

# PML

## Description

PML is the open source of record for U.S. prediction-market litigation and a public demonstration of trustworthy autonomous AI. Live tracker content changes only after a Draft clears the approval gate.

## Outcome

Readers can see where the litigation stands, and anyone can inspect the governed daily loop on ops.

## Requirements

- R1 (FR-1): A reader can view an interactive map of the U.S. federal circuits and relevant states, color-coded by each region's current **posture** toward platforms (decided-for-platform · expected/decided-for-state · pending-skeptical · banned).
- R2 (FR-2): A reader can view, per tracked state, its **operational status** (go / restricted / banned), active case(s), posture, and last-updated — as both a synced interactive map and a sortable/filterable table.
- R3 (FR-3): A reader can browse the tracked cases — caption, court, legal track, posture, last docket event — and (phase-in) filter by circuit/state/track.
- R4 (FR-4): A reader can view a clearly-labeled signal of SCOTUS certiorari likelihood, with its basis disclosed.
- R5 (FR-5): A reader can view upcoming high-signal events (rulings, filing deadlines, arguments, ban effective dates) on a timeline/calendar.
- R6 (FR-6): A reader can view the key players — Kalshi, Polymarket, Robinhood, the CFTC, state AGs, tribes, other exchanges — with each party's role and current posture.
- R7 (FR-7): A reader can track non-litigation regulatory activity — CFTC rulemakings (NPRMs + comment deadlines), state legislation/bans, and enforcement actions.
- R8 (FR-8): The pipeline executes once per calendar day on a fixed schedule (default target: noon ET), including weekends and holidays.
- R9 (FR-9): The pipeline monitors **Tier-1** primary sources (citation of record) and **Tier-2** secondary sources (news/trade press for leads and corroboration).
- R10 (FR-10): When material litigation/regulatory changes are detected, the pipeline produces one or more Drafts proposing updates to F1 surfaces (and related tracker fields).
- R11 (FR-11): Every Run hands a structured package to F3: Drafts (0..N) + Evidence record stub + mode recommendation inputs.
- R12 (FR-12): Patrick can trigger, inspect, and (when safe) re-run the daily loop as a harness — not only wait for the schedule.
- R13 (FR-13): Anyone visiting the site can inspect harness Runs end-to-end — not only operators. Completeness of visibility is a product requirement of F2; F5 is the public surface that fulfills it.
- R14 (FR-14): In Human-in-the-Loop mode, every Draft requires Patrick's approve / edit / reject before it becomes live F1 content.
- R15 (FR-15): Pending Drafts — including **full draft body text** — are publicly readable on `ops.` / site harness surfaces (including party-naming and posture-flip Drafts). Patrick has an authenticated operator surface to take approve / edit / reject actions.
- R16 (FR-16): Autonomous ("YOLO") mode is off by default; only Patrick's operator identity can enable or disable it; enablement is an audited event.
- R17 (FR-17): In Autonomous mode, an approval agent may auto-approve only within policy; it must escalate the rest to human.
- R18 (FR-18): Every published item is labeled **human-approved** or **agent-approved**.
- R19 (FR-19): All model/tool calls for a Run go through a single front door with identity, logging, and spend controls.
- R20 (FR-20): Inputs/outputs pass configured safety/validation checks before Drafts can be offered for approval.
- R21 (FR-21): What an agent may *do* (tools/actions) is policy-bounded separately from what it may *say*.
- R22 (FR-22): Multi-step Runs maintain durable state across steps, retries, and human interrupts.
- R23 (FR-23): Each agent acts under a scoped identity and may use only information it is authorized to access.
- R24 (FR-24): Every Run emits traces and quality eval signals; the public system of record is a **full projection** onto `ops.`, not a link to a private vendor console.
- R25 (FR-25): Published outputs expose provenance from sources/context → Draft → approval → publish.
- R26 (FR-26): The system can package Run evidence into a reviewable compliance-oriented bundle.
- R27 (FR-27): Anyone can browse recent Runs with status, timestamp, origin flag, mode, spend, step summary, and approval outcome — on the `ops.` subdomain, no login.
- R28 (FR-28): Run detail is the **full projected** Evidence story (FR-13, FR-24): steps, tools, model/prompt versions, spend, evals, full Draft text, lineage/provenance, approver (human or approval-agent id+version), and mode.
- R29 (FR-29): When two agents disagree during a Run, the Evidence record flags it.
- R30 (FR-30): Current Approval Gate mode and recent mode-change audit events are visible on `ops.`.
- R31 (FR-31): A reader can explore all nine layers via an interactive diagram on `ops.` (keyboard-accessible).
- R32 (FR-32): Layers that have live enforcement expose a status affordance into recent Runs / evidence on the same `ops.` site.
- R33 (FR-33): Journal posts publish on milestones (layer shipped, fault line, bookends) — not on a fixed calendar cadence — with canonical URLs on `ops.`.
- R34 (FR-34): A journal post can attach or link the Run Evidence that motivated it (same `ops.` site).
- R35 (FR-35): The journal supports a navigable L1→L9 series plus fault-line and bookend posts.
- R36 (FR-36): Main-site F1 surfaces carry persistent "not legal advice," AI-built/governed disclosure, and visible last-updated. `ops.` carries complementary disclosure that Runs/Drafts are AI-produced and gate-controlled.
- R37 (FR-37): Readers can report discrepancies from **both the main site and `ops.`**; reports create a durable, reviewable item (GitHub issues/discussions acceptable v1 channel).
- R38 (FR-38): The project repository is public and discoverable from main site and `ops.`.
- R39 (FR-39): Donations ship at launch; ads are out of v1 pending neutrality review.
- R46 (FR-46): The operator can question a pending Draft conversationally and receive grounded answers about its basis.
- R47 (FR-47): The operator can instruct the agent to revise a pending Draft in natural language; the agent regenerates the Draft.
- R48 (FR-48): The operator can modify source and pipeline configuration by instruction — adding a docket to Tier-1, adjusting escalation categories, changing monitoring scope.
- R49 (FR-49): Operator corrections accumulate into durable guidance that agents consult on future Runs.
- R50 (FR-50): The steering channel is itself governed, bounded, and publicly projected.

## Constraints

- Safety + legal: general legal information only; HITL is the default.
- Autonomous mode is off by default and Patrick-only.
- No Kalshi/Robinhood market data ingestion for AI features in v1.
- Hard per-Run and per-period spend caps.
- No reader accounts in v1; operator auth for admin only.

## Done when

- Site, ops., and repo are public from launch.
- Published factual claims carry a Tier-1 citation or an explicit pending-primary label.
- A scheduled Run exists for every calendar day, including empty Runs.
- Approve, edit, and reject stay operator-authenticated.

## Boundaries

- Legal advice, real-time trading, v1 market-derived cert percentages, and v1 ads are out of scope.

## References

- prd — _bmad-output/initiative-pml/prd-PML-2026-06-18/prd-PML-2026-06-18.md, section 1
- architecture — _bmad-output/initiative-pml/architecture/architecture.md
- design — _bmad-output/initiative-pml/design_handoff_pml/design_handoff_pml.md

## Notes

- Decision: 2026-12-02 — Patrick approved this migration plan and said to proceed now, including in-progress and in-review specs.
- Action item: epic 2, owner Patrick decides, agent fixes, status open: Decide unknown operational-status UX (filter chips + KPI cell) then implement
- Action item: epic 2, owner agent, status in-progress: Break the deferred fragility family: failed-vs-empty in useCircuitData,
- Action item: epic 2, owner Patrick decides, agent implements, status in-progress: Decide click-test harness (jsdom/testing-library vs Playwright e2e) then
- Action item: epic 2, owner Patrick, status open: Burn down the Patrick decision backlog (donation URL, founder photo/LinkedIn,
- Action item: epic 3, owner Patrick decides the contract; agent implements, status open: Add an unpublish path, or an explicit operator procedure, for a published
- Action item: epic 3, owner agent, status open: Let a rejected docket id be drafted again. seenEventIds treats any draft
- Action item: epic 3, owner agent, status open: Implement story 4.8, admin approver control help, after the Epic 4 entry
- Action item: epic 3, owner Patrick and the engineering manager, status open: Decide whether published docket_events and the public tracker carry descriptionSource
- Action item: epic 3, owner agent, status open: Extend isThinSourceText beyond descriptionSource recap_short_description
- Action item: epic 3, owner agent, status open: Cite an unnumbered docket entry without a zero citationCompleteness.
- Action item: epic 3, owner agent, status open: Allow a later full text to replace a short-description admission instead
- Action item: epic 3, owner agent, status open: Move DescriptionSource and SHORT_DESCRIPTION_SOURCE_NOTE into one shared
- Action item: epic 3, owner agent, status open: Reconcile epics.md story 3.38 to the user-story form and the concrete
- Action item: epic 3, owner agent, status open: Correct epic-3-context.md so a timeout is described as retried, not failed
- Action item: epic 3, owner agent, status open: Keep timeoutFact and the summary timeouts count when pacing stops during
- Action item: epic 3, owner agent, status open: Add runId to the courtlistener_request_timeout log.
- Action item: epic 3, owner agent, status open: Bound a CourtListener body that stalls after the headers.
- Action item: epic 3, owner agent, status open: Read the first-fetch calendar date once per Run.
- Action item: epic 3, owner agent, status open: Count an already-stored entry as seen when it is also before the cutoff.
- Action item: epic 3, owner Patrick decides the policy; agent implements, status open: Specify the delayed-arrival policy (R13), including first-fetch backfill
- Action item: epic 3, owner agent, status open: Add a scrubbed authenticated CourtListener docket-entries fixture with
- Action item: epic 3, owner agent, status open: Treat attachment_number arriving as a numeric string as an attachment,
- Action item: epic 3, owner agent, status open: Scrub a CourtListener error body that echoes the token in a non-exact
- Action item: epic 3, owner Patrick supplies the billing export; agent maps it, status open: Reconcile DeepInfra actual charges for run-20261010-0005 onto reportedCostUsd.
- Action item: epic 3, owner Patrick, status open: Pointer only: renew the staging DeepInfra budget at $1 for 7 days on
- Action item: epic 3, owner Patrick decides the scope; agent implements the message, status open: Distinguish a period-issue refusal from a budget refusal, and decide
- Action item: epic 3, owner agent; Patrick decides the terminal rule, status open: Stop a failed revise from stranding a NULL-eval child, and decide whether
- Action item: epic 3, owner agent, status open: Bound DeepInfra error-body reads, reject an empty or four-character account
- Action item: epic 3, owner agent, status open: Size STEERING_POST_TIMEOUT_MS for catalog preflight plus prepare plus
- Action item: epic 3, owner agent, status open: Reject non-integer and over-large max_tokens, reject a non-scalar priority
- Action item: epic 3, owner agent, status open: Fix DeepInfra release evidence: keep every attempt aigLogId, do not mark
- Action item: epic 3, owner agent, status open: Send the catalog User-Agent and redirect manual on the OpenRouter endpoints
- Action item: epic 3, owner agent, status open: Alias currentHeadSql inside UPDATE drafts so the CTE does not shadow
- Action item: epic 3, owner agent, status open: Tighten the awaiting-run reject route: unknown outcome on a bad 2xx body,
- Action item: epic 3, owner agent, status open: Finish the admin reconcile follow-ups from the #71 review: stable requestId,
- Action item: epic 3, owner agent, status open: Assert the provider_call_failed warn in the 120 s abort test, and stub
- Action item: epic 3, owner agent, status open: Start the gateway seed budget test from a non-default budget and version,
- Action item: epic 3, owner agent, with the next connector, status open: Pass an AbortSignal into SourceCheck so withDeadline can cancel the fetch.
- Action item: epic 3, owner agent, status open: Mount-test the PendingDrafts and RunLog hung-GET empty state, and pin
- Action item: epic 3, owner agent, status open: Close the story 3.28 leftovers: concurrent guardrail receipts, revision
- Action item: epic 3, owner agent, status open: Reconcile epics.md story 3.36 so the acceptance model is deepseek-ai/DeepSeek-V4-Flash.
- Parked: FR-5, FR-6, and FR-7 are deferred post-v1 on the coverage map and have no epic entry.
