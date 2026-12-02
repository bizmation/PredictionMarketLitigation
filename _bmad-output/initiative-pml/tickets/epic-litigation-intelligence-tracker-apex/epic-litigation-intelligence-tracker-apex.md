---
id: 2
type: epic
title: "Litigation Intelligence Tracker (Apex)"
parent: initiative-pml
covers: [R1, R2, R3, R4, R18, R36, R38, R39, R40, R41, R42, R43, R44]
sources:
  - _bmad-output/initiative-pml/prd-PML-2026-06-18/prd-PML-2026-06-18.md
companions: []
after: []
status: done
hitl: false
risk: low
---

# Litigation Intelligence Tracker (Apex)

## Description

Readers can answer where the litigation stands and whether a platform is legal in a state, on the apex tracker.

## Outcome

Readers can answer where the litigation stands and whether a platform is legal in a state, on the apex tracker.

## Requirements

- R1 (parent R1): A reader can view an interactive map of the U.S. federal circuits and relevant states, color-coded by each region's current **posture** toward platforms (decided-for-platform · expected/decided-for-state · pending-skeptical · banned).
- R2 (parent R2): A reader can view, per tracked state, its **operational status** (go / restricted / banned), active case(s), posture, and last-updated — as both a synced interactive map and a sortable/filterable table.
- R3 (parent R3): A reader can browse the tracked cases — caption, court, legal track, posture, last docket event — and (phase-in) filter by circuit/state/track.
- R4 (parent R4): A reader can view a clearly-labeled signal of SCOTUS certiorari likelihood, with its basis disclosed.
- R6 (parent R18): Every published item is labeled **human-approved** or **agent-approved**.
- R7 (parent R36): Main-site F1 surfaces carry persistent "not legal advice," AI-built/governed disclosure, and visible last-updated. `ops.` carries complementary disclosure that Runs/Drafts are AI-produced and gate-controlled.
- R8 (parent R38): The project repository is public and discoverable from main site and `ops.`.
- R9 (parent R39): Donations ship at launch; ads are out of v1 pending neutrality review.
- R10 (parent R40): Rich case filtering on apex — free-text search plus filters by posture, issue tag, state, and circuit; Clear resets; list/detail stay in sync with active filters. `[v1 — elevates former FR-3 phase-in]`
- R11 (parent R41): Entity ledger — per-platform footprint (Kalshi, Polymarket US, Robinhood, etc.): role, matter list, and links into case records. `[v1 — UX promotion of FR-6 spirit]`
- R12 (parent R42): Issue map — interactive taxonomy visualizations (issue × posture matrix, emergence timeline, frequency strip, sunburst) that set an active issue, list matching matters, and filter the case record in sync. `[v1 — new from UX]`
- R13 (parent R43): Apex orientation chrome — credibility strip (numbered claims + founder card + repo), masthead with CTAs/meta/"Latest developments", KPI row (matters tracked, states, appeals pending, changed in 30 days), and executive summary plain-language brief. `[v1 — new from UX]`
- R14 (parent R44): Reader cert poll — thumbs up/down on cert plus OT term picker; results only after vote; labelled percentage bars; unscientific/not-evidence/not-market disclaimer verbatim; one vote per browser; durable tally endpoint (not localStorage-only in production). `[v1 — new from UX]`

## Constraints

- Safety + legal: general legal information only; HITL is the default.
- Autonomous mode is off by default and Patrick-only.
- Hard per-Run and per-period spend caps.

## Done when

- The requirements above are present on the live product or still listed as backlog entries.

## Boundaries

- Deferred post-v1 items FR-5 and FR-7 stay out of this epic. FR-6, the standalone player map, is also deferred. Its v1 footprint is FR-41 (R41), the entity ledger, not a covered R6.

## References

- parent — _bmad-output/initiative-pml/initiative-pml.md, section Requirements
- prd — _bmad-output/initiative-pml/prd-PML-2026-06-18/prd-PML-2026-06-18.md

## Notes

- Retrospective: epic-litigation-intelligence-tracker-apex-retrospective.md
