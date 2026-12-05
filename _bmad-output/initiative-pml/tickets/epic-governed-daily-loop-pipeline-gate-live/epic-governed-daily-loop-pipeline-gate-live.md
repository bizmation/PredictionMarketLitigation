---
id: 3
type: epic
title: "Governed Daily Loop (Pipeline → Gate → Live)"
parent: initiative-pml
covers: [R8, R9, R10, R11, R12, R13, R14, R15, R16, R17, R18, R19, R20, R21, R22, R23, R24, R25, R26, R27, R28, R29, R30, R46, R47, R48, R49, R50]
sources:
  - _bmad-output/initiative-pml/prd-PML-2026-06-18/prd-PML-2026-06-18.md
companions: []
after: []
status: in-progress
hitl: false
risk: low
---

# Governed Daily Loop (Pipeline → Gate → Live)

## Description

Patrick can run the daily harness, and anyone can inspect Runs, Evidence, and pending Drafts on ops.

## Outcome

Patrick can run the daily harness, and anyone can inspect Runs, Evidence, and pending Drafts on ops.

## Requirements

- R1 (parent R8): The pipeline executes once per calendar day on a fixed schedule (default target: noon ET), including weekends and holidays.
- R2 (parent R9): The pipeline monitors **Tier-1** primary sources (citation of record) and **Tier-2** secondary sources (news/trade press for leads and corroboration).
- R3 (parent R10): When material litigation/regulatory changes are detected, the pipeline produces one or more Drafts proposing updates to F1 surfaces (and related tracker fields).
- R4 (parent R11): Every Run hands a structured package to F3: Drafts (0..N) + Evidence record stub + mode recommendation inputs.
- R5 (parent R12): Patrick can trigger, inspect, and (when safe) re-run the daily loop as a harness — not only wait for the schedule.
- R6 (parent R13): Anyone visiting the site can inspect harness Runs end-to-end — not only operators. Completeness of visibility is a product requirement of F2; F5 is the public surface that fulfills it.
- R7 (parent R14): In Human-in-the-Loop mode, every Draft requires Patrick's approve / edit / reject before it becomes live F1 content.
- R8 (parent R15): Pending Drafts — including **full draft body text** — are publicly readable on `ops.` / site harness surfaces (including party-naming and posture-flip Drafts). Patrick has an authenticated operator surface to take approve / edit / reject actions.
- R9 (parent R16): Autonomous ("YOLO") mode is off by default; only Patrick's operator identity can enable or disable it; enablement is an audited event.
- R10 (parent R17): In Autonomous mode, an approval agent may auto-approve only within policy; it must escalate the rest to human.
- R11 (parent R18): Every published item is labeled **human-approved** or **agent-approved**.
- R12 (parent R19): All model/tool calls for a Run go through a single front door with identity, logging, and spend controls.
- R13 (parent R20): Inputs/outputs pass configured safety/validation checks before Drafts can be offered for approval.
- R14 (parent R21): What an agent may *do* (tools/actions) is policy-bounded separately from what it may *say*.
- R15 (parent R22): Multi-step Runs maintain durable state across steps, retries, and human interrupts.
- R16 (parent R23): Each agent acts under a scoped identity and may use only information it is authorized to access.
- R17 (parent R24): Every Run emits traces and quality eval signals; the public system of record is a **full projection** onto `ops.`, not a link to a private vendor console.
- R18 (parent R25): Published outputs expose provenance from sources/context → Draft → approval → publish.
- R19 (parent R26): The system can package Run evidence into a reviewable compliance-oriented bundle.
- R20 (parent R27): Anyone can browse recent Runs with status, timestamp, origin flag, mode, spend, step summary, and approval outcome — on the `ops.` subdomain, no login.
- R21 (parent R28): Run detail is the **full projected** Evidence story (FR-13, FR-24): steps, tools, model/prompt versions, spend, evals, full Draft text, lineage/provenance, approver (human or approval-agent id+version), and mode.
- R22 (parent R29): When two agents disagree during a Run, the Evidence record flags it.
- R23 (parent R30): Current Approval Gate mode and recent mode-change audit events are visible on `ops.`.
- R24 (parent R46): The operator can question a pending Draft conversationally and receive grounded answers about its basis.
- R25 (parent R47): The operator can instruct the agent to revise a pending Draft in natural language; the agent regenerates the Draft.
- R26 (parent R48): The operator can modify source and pipeline configuration by instruction — adding a docket to Tier-1, adjusting escalation categories, changing monitoring scope.
- R27 (parent R49): Operator corrections accumulate into durable guidance that agents consult on future Runs.
- R28 (parent R50): The steering channel is itself governed, bounded, and publicly projected.

## Constraints

- Safety + legal: general legal information only; HITL is the default.
- Autonomous mode is off by default and Patrick-only.
- Hard per-Run and per-period spend caps.

## Done when

- The requirements above are present on the live product or still listed as backlog entries.

## Boundaries

- Deferred post-v1 items FR-5, FR-6, and FR-7 stay out of this epic.

## References

- parent — _bmad-output/initiative-pml/initiative-pml.md, section Requirements
- prd — _bmad-output/initiative-pml/prd-PML-2026-06-18/prd-PML-2026-06-18.md

## Notes

- Retrospective: epic-governed-daily-loop-pipeline-gate-live-retrospective.md
- Decision: 2026-12-02 — The daily Run's source checks move from one shared workflow step to one workflow step per source, so each source has its own timeout and retries. Story 3.41 follows Story 3.39 and owns that split. Story 3.40 adds further sources after Story 3.41. R2 parts: Story 3.4 keeps tier labels; Story 3.41 keeps the per-source timeout and retry boundary; Story 3.40 keeps sources beyond the four seeded names. R15 parts: Story 3.16 keeps same-Run draft revision; Story 3.41 keeps durable per-source step timeouts and retries. R10 part: Story 3.40 keeps a Tier-2-only Draft ineligible for agent auto-approval.
- Decision: 2026-12-05 — Patrick deferred the uncovered Epic 3 requirement lines for this re-slice: R1, R3, R4, R5, R6, R8, R11, R19, R20, R21, R22, R23, R17, R9, and the remaining part of R10. Done entries stay as written.
