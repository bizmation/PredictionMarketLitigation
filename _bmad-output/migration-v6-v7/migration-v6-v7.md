---
type: migration
title: "Move v6 planning and implementation artifacts into the v7 initiative layout"
status: done
created: 2026-12-01
---

# Move v6 planning and implementation artifacts into the v7 initiative layout

Module `method`, from `6` to `7`. This file is the plan. Status is `draft`. Nothing else has been moved or edited.

## Answers recorded

1. Planning content is `_bmad-output/planning-artifacts` (22 files: `epics.md`, `architecture.md`, `briefs/brief-PML-2026-06-17/`, `prds/prd-PML-2026-06-18/`, `implementation-readiness-report-2026-08-09.md`, seven `sprint-change-proposal-*` files, `ux-brief-pack.md`, and `ux-designs/design_handoff_pml/`). Implementation content is `_bmad-output/implementation-artifacts` (76 files: `sprint-status.yaml`, numbered story files, `spec-*.md` files, retrospectives, `epic-3-context.md`, `deferred-work.md`, and two `_review-*.diff` files). Answer: `Yes; none elsewhere`.
2. Workspace / other repositories or separate git history: `No`. The store stays `_bmad-output` inside this repository. No `git init`. No `output_folder` move.

## Source folders

Read from `.v6-v7-migration-backup-20261201-2100/_bmad/config.toml` because live `_bmad/config.toml` no longer has the `modules.bmm` keys. `_bmad/custom/` does not override them.

- `core.project_name` = `PML`
- `core.output_folder` = `_bmad-output`
- `modules.bmm.planning_artifacts` = `{project-root}/_bmad-output/planning-artifacts`
- `modules.bmm.implementation_artifacts` = `{project-root}/_bmad-output/implementation-artifacts`

## Backup

`.v6-v7-migration-backup-20261201-2100` already held `_bmad/`. `_bmad-output` was copied into that same folder. The copy has the same 98 files as the live output folder. Its `.gitignore` is `*`. The backup is not committed.

## Initiative

One PRD (`prd-PML-2026-06-18`) and one brief (`brief-PML-2026-06-17`). The initiative is named after `core.project_name`: `initiative-pml`.

The planning folder `_bmad-output/planning-artifacts` is renamed to `_bmad-output/initiative-pml/`. Everything in it moves with the folder. Grouping folders `prds/`, `briefs/`, and `ux-designs/` are removed after their run folders move up to the initiative.

`initiative-pml/`, `backlog/`, and `archive/` are created. `backlog/` and `archive/` get a `.gitkeep` if empty after the moves.

## Documents

| v6 path | v7 path |
|---|---|
| `planning-artifacts/prds/prd-PML-2026-06-18/` | `initiative-pml/prd-PML-2026-06-18/`; `prd.md` renamed to `prd-PML-2026-06-18.md`; `reconcile-brief.md` stays in the folder |
| `planning-artifacts/briefs/brief-PML-2026-06-17/` | `initiative-pml/brief-PML-2026-06-17/`; `brief.md` renamed to `brief-PML-2026-06-17.md` |
| `initiative-pml/architecture/architecture.md` | `initiative-pml/architecture/architecture.md` |
| `initiative-pml/ux-brief-pack/ux-brief-pack.md` | `initiative-pml/ux-brief-pack/ux-brief-pack.md` |
| `planning-artifacts/ux-designs/design_handoff_pml/` | `initiative-pml/design_handoff_pml/` with a router `design_handoff_pml.md` (no single main file) |
| `initiative-pml/implementation-readiness-report-2026-08-09.md` | `initiative-pml/implementation-readiness-report-2026-08-09.md` |
| `initiative-pml/sprint-change-proposal-2026-08-09.md` | `initiative-pml/sprint-change-proposal-2026-08-09.md` |
| `initiative-pml/sprint-change-proposal-2026-09-17.md` | `initiative-pml/sprint-change-proposal-2026-09-17.md` |
| `initiative-pml/sprint-change-proposal-2026-09-23.md` | `initiative-pml/sprint-change-proposal-2026-09-23.md` |
| `initiative-pml/sprint-change-proposal-2026-09-24.md` | `initiative-pml/sprint-change-proposal-2026-09-24.md` |
| `initiative-pml/sprint-change-proposal-2026-10-10.md` | `initiative-pml/sprint-change-proposal-2026-10-10.md` |
| `initiative-pml/sprint-change-proposal-2026-10-11.md` | `initiative-pml/sprint-change-proposal-2026-10-11.md` |
| `initiative-pml/sprint-change-proposal-2026-10-11T1823Z.md` | `initiative-pml/sprint-change-proposal-2026-10-11T1823Z.md` |
| `initiative-pml/archive-v6/epics.md` | `initiative-pml/archive-v6/epics.md` after the ticket tree is written |
| `initiative-pml/archive-v6/sprint-status.yaml` | `initiative-pml/archive-v6/sprint-status.yaml` |
| `initiative-pml/archive-v6/epic-3-context.md` | `initiative-pml/archive-v6/epic-3-context.md` |
| `initiative-pml/deferred-work.md` | `initiative-pml/deferred-work.md` |
| `initiative-pml/tickets/epic-litigation-intelligence-tracker-apex/epic-litigation-intelligence-tracker-apex-retrospective.md` | `initiative-pml/tickets/epic-litigation-intelligence-tracker-apex/epic-litigation-intelligence-tracker-apex-retrospective.md` |
| `initiative-pml/archive-v6/epic-3-retro-2026-09-22.md` and `epic-3-retro-2026-10-11.md` | combined into `initiative-pml/tickets/epic-governed-daily-loop-pipeline-gate-live/epic-governed-daily-loop-pipeline-gate-live-retrospective.md` |

No second PRD, brief, or architecture for a different product. No dated duplicate of one document name. `archive/` is created and left empty except `.gitkeep`.

## Ticket tree

Envelope: `initiative-pml/initiative-pml.md`. Title from the project name PML. Description and Outcome from the PRD section 1 Vision. Requirements are one line per FR in the PRD, `R<n> (FR-n)`. `Done when` from the PRD goals. `sources:` the PRD path. `companions:` `initiative-pml/architecture/` and `initiative-pml/design_handoff_pml/`.

`initiative-pml/tickets/tickets.toml` gets one `[[epic]]` per `## Epic N:` in `epics.md`, in order.

| id | slug | title | sprint epic status | v7 epic status |
|---|---|---|---|---|
| 1 | `epic-dual-site-platform-and-design-system` | Dual-Site Platform & Design System | done | done |
| 2 | `epic-litigation-intelligence-tracker-apex` | Litigation Intelligence Tracker (Apex) | done | done |
| 3 | `epic-governed-daily-loop-pipeline-gate-live` | Governed Daily Loop (Pipeline → Gate → Live) | in-progress | in-progress |
| 4 | `epic-governance-narrative-and-invited-check` | Governance Narrative & Invited Check | backlog | no status line |

Each epic file is `initiative-pml/tickets/<slug>/<slug>.md`. Description and Outcome come from that epic's goal in `epics.md`. Requirements are the coverage-map lines for that epic. `Done when` is written from those requirements. Epic 4 has no `status` line because its sprint status is `backlog`.

## Stories

Fold unstarted story files (`backlog`, `ready-for-dev`, `drafted`, `contexted`) into their entries: the migration file's default is yes. No story in those statuses has a file. `3.40` and Epic 4 stories are entries with no plan and no archived file.

A `done` build record moves to `story-<slug>-plan.md` beside that epic's `tickets/tickets.toml`, status `done`, `v6_key` the sprint key. `baseline_revision` is the file's `baseline_revision`, else `baseline_commit`, when that frontmatter key exists. No baseline is taken from HEAD.

Story `3.39` has two records added in the same commit `3cdf9dd5459d8e43bdbfc51efce2dbaf0695ea37`, with no `-<n>` suffix: `3-39-wire-seeded-cftc-scotus-and-legal-news-sources.md` and `spec-3-39-wire-seeded-cftc-scotus-and-legal-news-sources.md`. The migration rule does not name which file is the plan body.

| story | title | v6_key | sprint status | records | disposition |
|---|---|---|---|---|---|
| 1.1 | Scaffold Cloudflare Agents Starter | `1-1-scaffold-cloudflare-agents-starter` | done | 1-1-scaffold-cloudflare-agents-starter.md | plan `story-scaffold-cloudflare-agents-starter-plan.md` status mapped from sprint `done` |
| 1.2 | Design Tokens & Core Trust Components | `1-2-design-tokens-core-trust-components` | done | 1-2-design-tokens-core-trust-components.md | plan `story-design-tokens-and-core-trust-components-plan.md` status mapped from sprint `done` |
| 1.3 | Dual-Site Shells & Trust Chrome | `1-3-dual-site-shells-trust-chrome` | done | 1-3-dual-site-shells-trust-chrome.md | plan `story-dual-site-shells-and-trust-chrome-plan.md` status mapped from sprint `done` |
| 1.4 | Admin Access Protection | `1-4-admin-access-protection` | done | 1-4-admin-access-protection.md | plan `story-admin-access-protection-plan.md` status mapped from sprint `done` |
| 1.5 | Deploy Pipeline & Environments | `1-5-deploy-pipeline-environments` | done | 1-5-deploy-pipeline-environments.md | plan `story-deploy-pipeline-and-environments-plan.md` status mapped from sprint `done` |
| 2.1 | F1 Data Model, APIs & Case-Law Seed | `2-1-f1-data-model-apis-case-law-seed` | done | 2-1-f1-data-model-apis-case-law-seed.md | plan `story-f1-data-model-apis-and-case-law-seed-plan.md` status mapped from sprint `done` |
| 2.2 | Apex Orientation Chrome | `2-2-apex-orientation-chrome` | done | 2-2-apex-orientation-chrome.md | plan `story-apex-orientation-chrome-plan.md` status mapped from sprint `done` |
| 2.3 | Circuit-Split Heat Map | `2-3-circuit-split-heat-map` | done | 2-3-circuit-split-heat-map.md | plan `story-circuit-split-heat-map-plan.md` status mapped from sprint `done` |
| 2.4 | State Status Board (Synced with Map) | `2-4-state-status-board-synced-with-map` | done | 2-4-state-status-board-synced-with-map.md | plan `story-state-status-board-synced-with-map-plan.md` status mapped from sprint `done` |
| 2.5 | Case List, Detail & Rich Filters | `2-5-case-list-detail-rich-filters` | done | 2-5-case-list-detail-rich-filters.md | plan `story-case-list-detail-and-rich-filters-plan.md` status mapped from sprint `done` |
| 2.6 | Issue Map Synced to Cases | `2-6-issue-map-synced-to-cases` | done | 2-6-issue-map-synced-to-cases.md | plan `story-issue-map-synced-to-cases-plan.md` status mapped from sprint `done` |
| 2.7 | Entity Ledger | `2-7-entity-ledger` | done | 2-7-entity-ledger.md | plan `story-entity-ledger-plan.md` status mapped from sprint `done` |
| 2.8 | Qualitative Cert Signal | `2-8-qualitative-cert-signal` | done | 2-8-qualitative-cert-signal.md | plan `story-qualitative-cert-signal-plan.md` status mapped from sprint `done` |
| 2.9 | Reader Cert Poll & Tally API | `2-9-reader-cert-poll-tally-api` | done | 2-9-reader-cert-poll-tally-api.md | plan `story-reader-cert-poll-and-tally-api-plan.md` status mapped from sprint `done` |
| 2.10 | Trust Furniture, Donations & ops. Handoff | `2-10-trust-furniture-donations-ops-handoff` | done | 2-10-trust-furniture-donations-ops-handoff.md | plan `story-trust-furniture-donations-and-ops-handoff-plan.md` status mapped from sprint `done` |
| 3.1 | Run, Draft & Evidence Data Model | `3-1-run-draft-evidence-data-model` | done | spec-3-1-run-draft-evidence-data-model.md | plan `story-run-draft-and-evidence-data-model-plan.md` status mapped from sprint `done` |
| 3.2 | AI Gateway, Budget Envelope & Role→Model Config | `3-2-ai-gateway-budget-envelope-role-model-config` | done | spec-3-2-ai-gateway-budget-envelope-role-model-config.md | plan `story-ai-gateway-budget-envelope-and-role-model-config-plan.md` status mapped from sprint `done` |
| 3.3 | Daily Run Workflow & Empty Runs | `3-3-daily-run-workflow-empty-runs` | done | spec-3-3-daily-run-workflow-empty-runs.md | plan `story-daily-run-workflow-and-empty-runs-plan.md` status mapped from sprint `done` |
| 3.4 | Source Monitoring & Draft Packaging | `3-4-source-monitoring-draft-packaging` | done | spec-3-4-source-monitoring-draft-packaging.md | plan `story-source-monitoring-and-draft-packaging-plan.md` status mapped from sprint `done` |
| 3.5 | Drafter, Reviewer & Disagreement Flag | `3-5-drafter-reviewer-disagreement-flag` | done | spec-3-5-drafter-reviewer-disagreement-flag.md | plan `story-drafter-reviewer-and-disagreement-flag-plan.md` status mapped from sprint `done` |
| 3.6 | Guardrails, Action Policy & Scoped Context (Enforcement Layer) | `3-6-guardrails-action-policy-scoped-context` | done | spec-3-6-guardrails-action-policy-scoped-context.md | plan `story-guardrails-action-policy-and-scoped-context-enforcement-layer-plan.md` status mapped from sprint `done` |
| 3.7 | Public ops. Run Log | `3-7-public-ops-run-log` | done | spec-3-7-public-ops-run-log.md | plan `story-public-ops-run-log-plan.md` status mapped from sprint `done` |
| 3.8 | Evidence Detail Projection | `3-8-evidence-detail-projection` | done | spec-3-8-evidence-detail-projection.md | plan `story-evidence-detail-projection-plan.md` status mapped from sprint `done` |
| 3.9 | Public Pending Drafts (Not Live) | `3-9-public-pending-drafts-not-live` | done | spec-3-9-public-pending-drafts-not-live.md | plan `story-public-pending-drafts-not-live-plan.md` status mapped from sprint `done` |
| 3.10 | Admin HITL Approval Queue | `3-10-admin-hitl-approval-queue` | done | spec-3-10-admin-hitl-approval-queue.md | plan `story-admin-hitl-approval-queue-plan.md` status mapped from sprint `done` |
| 3.11 | Publish to Live F1 with Provenance & Diffs | `3-11-publish-to-live-f1-provenance-diffs` | done | spec-3-11-publish-to-live-f1-provenance-diffs.md | plan `story-publish-to-live-f1-with-provenance-and-diffs-plan.md` status mapped from sprint `done` |
| 3.12 | Operator Loop Controls | `3-12-operator-loop-controls` | done | spec-3-12-operator-loop-controls.md | plan `story-operator-loop-controls-plan.md` status mapped from sprint `done` |
| 3.13 | Autonomous Mode, YOLO Bounds & Mode Transparency | `3-13-autonomous-mode-yolo-bounds-mode-transparency` | done | spec-3-13-autonomous-mode-yolo-bounds-mode-transparency.md | plan `story-autonomous-mode-yolo-bounds-and-mode-transparency-plan.md` status mapped from sprint `done` |
| 3.14 | Steering Channel Foundation, Action Policy & Evidence | `3-14-steering-channel-foundation-action-policy-evidence` | done | spec-3-14-steering-channel-foundation-action-policy-evidence.md | plan `story-steering-channel-foundation-action-policy-and-evidence-plan.md` status mapped from sprint `done` |
| 3.15 | Draft Interrogation (Read-Only) | `3-15-draft-interrogation-read-only` | done | spec-3-15-draft-interrogation-read-only.md | plan `story-draft-interrogation-read-only-plan.md` status mapped from sprint `done` |
| 3.16 | Conversational Draft Revision | `3-16-conversational-draft-revision` | done | spec-3-16-conversational-draft-revision.md | plan `story-conversational-draft-revision-plan.md` status mapped from sprint `done` |
| 3.17 | Conversational Pipeline Steering | `3-17-conversational-pipeline-steering` | done | spec-3-17-conversational-pipeline-steering.md | plan `story-conversational-pipeline-steering-plan.md` status mapped from sprint `done` |
| 3.18 | Standing Corrections & Durable Guidance | `3-18-standing-corrections-durable-guidance` | done | spec-3-18-standing-corrections-durable-guidance.md | plan `story-standing-corrections-and-durable-guidance-plan.md` status mapped from sprint `done` |
| 3.19 | Epic 3 Hardening — Timeouts, Gateway Seed & Deferred Closure | `3-19-epic-3-hardening-timeouts-gateway-seed` | done | spec-3-19-epic-3-hardening-timeouts-gateway-seed.md | plan `story-epic-3-hardening-timeouts-gateway-seed-and-deferred-closure-plan.md` status mapped from sprint `done` |
| 3.20 | OpenRouter Provider via AI Gateway | `3-20-openrouter-provider-via-ai-gateway` | done | spec-3-20-openrouter-provider-via-ai-gateway.md | plan `story-openrouter-provider-via-ai-gateway-plan.md` status mapped from sprint `done` |
| 3.21 | First Live Connector | `3-21-first-live-connector` | done | spec-3-21-first-live-connector.md | plan `story-first-live-connector-plan.md` status mapped from sprint `done` |
| 3.22 | Staging ops host (`ops-build`) | `3-22-staging-ops-host` | done | spec-3-22-staging-ops-host.md | plan `story-staging-ops-host-ops-build-plan.md` status mapped from sprint `done` |
| 3.23 | Fail a total CourtListener outage | `3-23-fail-a-total-courtlistener-outage` | done | spec-3-23-fail-a-total-courtlistener-outage.md | plan `story-fail-a-total-courtlistener-outage-plan.md` status mapped from sprint `done` |
| 3.24 | Retire “pipeline is not live” copy | `3-24-retire-pipeline-not-live-copy` | done | spec-3-24-retire-pipeline-not-live-copy.md | plan `story-retire-pipeline-is-not-live-copy-plan.md` status mapped from sprint `done` |
| 3.25 | Stamp the budget ceiling onto each new Run | `3-25-stamp-run-budget-ceiling` | done | spec-3-25-stamp-run-budget-ceiling.md | plan `story-stamp-the-budget-ceiling-onto-each-new-run-plan.md` status mapped from sprint `done` |
| 3.26 | Reconcile canonical Epic 3 planning | `3-26-reconcile-canonical-epic-3-planning` | done | spec-3-26-reconcile-canonical-epic-3-planning.md | plan `story-reconcile-canonical-epic-3-planning-plan.md` status mapped from sprint `done` |
| 3.27 | Constrain connector pagination credentials | `3-27-constrain-connector-pagination-credentials` | done | spec-3-27-constrain-connector-pagination-credentials.md | plan `story-constrain-connector-pagination-credentials-plan.md` status mapped from sprint `done` |
| 3.28 | Enforce evaluation readiness and sealed Drafts | `3-28-enforce-evaluation-readiness-and-sealed-drafts` | done | spec-3-28-enforce-evaluation-readiness-and-sealed-drafts.md | plan `story-enforce-evaluation-readiness-and-sealed-drafts-plan.md` status mapped from sprint `done` |
| 3.29 | Make publication and Run finalization atomic | `3-29-make-publication-and-run-finalization-atomic` | done | spec-3-29-make-publication-and-run-finalization-atomic.md | plan `story-make-publication-and-run-finalization-atomic-plan.md` status mapped from sprint `done` |
| 3.30 | Define and enforce bounded provider cost | `3-30-define-and-enforce-bounded-provider-cost` | done | spec-3-30-define-and-enforce-bounded-provider-cost.md | plan `story-define-and-enforce-bounded-provider-cost-plan.md` status mapped from sprint `done` |
| 3.31 | Reserve and settle paid calls atomically | `3-31-reserve-and-settle-paid-calls-atomically` | done | spec-3-31-reserve-and-settle-paid-calls-atomically.md | plan `story-reserve-and-settle-paid-calls-atomically-plan.md` status mapped from sprint `done` |
| 3.32 | Recover durable packages and pin consumed configuration | `3-32-recover-durable-packages-and-pin-consumed-configuration` | done | spec-3-32-recover-durable-packages-and-pin-consumed-configuration.md | plan `story-recover-durable-packages-and-pin-consumed-configuration-plan.md` status mapped from sprint `done` |
| 3.33 | Make Run admission and dispatch failures explicit | `3-33-make-run-admission-and-dispatch-failures-explicit` | done | spec-3-33-make-run-admission-and-dispatch-failures-explicit.md | plan `story-make-run-admission-and-dispatch-failures-explicit-plan.md` status mapped from sprint `done` |
| 3.34 | Test the executing DailyRunWorkflow | `3-34-test-the-executing-dailyrunworkflow` | done | spec-3-34-test-the-executing-dailyrunworkflow.md | plan `story-test-the-executing-dailyrunworkflow-plan.md` status mapped from sprint `done` |
| 3.35 | Drive apex pending copy from public Draft data | `3-35-drive-apex-pending-copy-from-public-draft-data` | done | spec-3-35-drive-apex-pending-copy-from-public-draft-data.md | plan `story-drive-apex-pending-copy-from-public-draft-data-plan.md` status mapped from sprint `done` |
| 3.36 | Verify the corrected staging Run and gateway | `3-36-verify-the-corrected-staging-run-and-gateway` | done | spec-3-36-verify-the-corrected-staging-run-and-gateway.md | plan `story-verify-the-corrected-staging-run-and-gateway-plan.md` status mapped from sprint `done` |
| 3.37 | Prove the live governed loop and reassess Epic 3 | `3-37-prove-the-live-governed-loop-and-reassess-epic-3` | done | spec-3-37-prove-the-live-governed-loop-and-reassess-epic-3.md | plan `story-prove-the-live-governed-loop-and-reassess-epic-3-plan.md` status mapped from sprint `done` |
| 3.38 | Pace CourtListener requests and recover from HTTP 429 | `3-38-pace-courtlistener-requests-and-recover-from-http-429` | done | 3-38-pace-courtlistener-requests-and-recover-from-http-429.md | plan `story-pace-courtlistener-requests-and-recover-from-http-429-plan.md` status mapped from sprint `done` |
| 3.39 | Wire seeded CFTC, SCOTUS, and legal-news sources | `3-39-wire-seeded-cftc-scotus-and-legal-news-sources` | done | 3-39-wire-seeded-cftc-scotus-and-legal-news-sources.md, spec-3-39-wire-seeded-cftc-scotus-and-legal-news-sources.md | plan `story-wire-seeded-cftc-scotus-and-legal-news-sources-plan.md` status mapped from sprint `done` |
| 3.40 | Add further web and publication sources | `3-40-add-further-web-and-publication-sources` | backlog | none | entry only; no plan |
| 4.1 | Interactive Nine-Layer Explainer | `4-1-interactive-nine-layer-explainer` | backlog | none | entry only; no plan |
| 4.2 | Explainer Live Status Hooks | `4-2-explainer-live-status-hooks` | backlog | none | entry only; no plan |
| 4.3 | Build Journal List & Posts on ops. | `4-3-build-journal-list-posts-on-ops` | backlog | none | entry only; no plan |
| 4.4 | Evidence-Linked Journal Posts | `4-4-evidence-linked-journal-posts` | backlog | none | entry only; no plan |
| 4.5 | Correction & Feedback Form (Queued) | `4-5-correction-feedback-form-queued` | backlog | none | entry only; no plan |
| 4.6 | Admin Feedback Moderation → GitHub Issue | `4-6-admin-feedback-moderation-github-issue` | backlog | none | entry only; no plan |
| 4.7 | Trust Closure — Donations, Repo & Cross-Links | `4-7-trust-closure-donations-repo-cross-links` | backlog | none | entry only; no plan |
| 4.8 | Admin approver control help | `4-8-admin-approver-control-help` | backlog | none | entry only; no plan |

Frontmatter `status` on these files differs from `sprint-status.yaml`:

- `spec-3-37-prove-the-live-governed-loop-and-reassess-epic-3.md` frontmatter `in-progress`; sprint key `3-37-prove-the-live-governed-loop-and-reassess-epic-3` is `done`.

## Loose implementation files

These `spec-<slug>.md` files have no epic and story number. The migration writes `backlog/story-<slug>.md` and moves the record beside it as `<type>-<slug>-plan.md` unless an existing epic is named for the file. No epic is named in the answers above.

- `spec-admin-latest-run-reconcile.md` frontmatter status `in-review`
- `spec-courtlistener-recap-short-description-fallback.md` frontmatter status `in-progress`
- `spec-courtlistener-request-timeout-retry.md` frontmatter status `done`
- `spec-deepinfra-429-engine-overloaded-release.md` frontmatter status `in-review`
- `spec-deepinfra-fetch-redirect-manual.md` frontmatter status `done`
- `spec-deepinfra-preflight-diagnostics-and-first-fetch-window.md` frontmatter status `done`
- `spec-deepinfra-provider-option.md` frontmatter status `done`
- `spec-gh-64-apply-approved-review-patches.md` frontmatter status `done`
- `spec-gh-68-deepinfra-provider-call-failed-diagnostics.md` frontmatter status `in-review`
- `spec-reject-awaiting-run-batch.md` frontmatter status `done`
- `spec-renew-staging-deepinfra-llm-budget.md` frontmatter status `done`
- `spec-switch-llm-roles-to-deepseek-v4-flash.md` frontmatter status `in-review`
- `spec-wrangler-build-observability.md` frontmatter status `done`

## Left in place

- `_bmad-output/implementation-artifacts/_review-2-1.diff` and `_review-2-4.diff`: not a document, story, retrospective, or `deferred-work.md`. Left in the implementation folder. Reason: not recognized.
- `modules.tea.test_artifacts` is `{project-root}/_bmad-output/test-artifacts`, outside the planning folder. That path is not renamed. The folder does not exist.
- No `party-mode/`, `project-context.md`, `brainstorming/`, `specs/`, or `forge/` is in the output folder.
- `planning_artifacts` and `implementation_artifacts` are left as they are. `bmad setup` owns the rest of `_bmad/`.

## Action items

`open` and `in-progress` items in `sprint-status.yaml` `action_items` become `Action item:` lines on the initiative Notes, with owner and epic. `done` items are dropped. Counts in the file: 39 `open`, 2 `in-progress`, 19 `done`.

## Configuration

On approval, write `active_initiative = "initiative-pml"` under `[core]` in `_bmad/custom/config.user.toml`. Do not change `output_folder`. Do not edit `planning_artifacts` or `implementation_artifacts`.

## Repository

Answer `No` to a separate store repository. No `git init`. No second repository. Moves of tracked files use `git mv`. The backup is not staged.

## In progress or in review

No `development_status` story is `in-progress` or `review`. These files' frontmatter is:

- `spec-3-37-prove-the-live-governed-loop-and-reassess-epic-3.md`: `in-progress`
- `spec-admin-latest-run-reconcile.md`: `in-review`
- `spec-courtlistener-recap-short-description-fallback.md`: `in-progress`
- `spec-deepinfra-429-engine-overloaded-release.md`: `in-review`
- `spec-gh-68-deepinfra-provider-call-failed-diagnostics.md`: `in-review`
- `spec-switch-llm-roles-to-deepseek-v4-flash.md`: `in-review`

The migration file says: ask whether to finish them in v6 first (the default).

## Approval

Patrick approved this plan on 2026-12-02 and answered: proceed with the migration now (do not stop to finish in-progress or in-review specs in v6 first).

## Report

`uv run _bmad/method/scripts/tickets.py --project-root /workspace status _bmad-output/initiative-pml` exited 0.

Story 3.39's two records share commit `3cdf9dd5459d8e43bdbfc51efce2dbaf0695ea37` and have no `-<n>` suffix. The `spec-` file is the plan body. The numbered file is under `## Prior builds` and in `archive-v6/`.

In-progress and in-review specs were migrated with their mapped statuses. They were not left for a v6 finish.

Files outside the store that still name the old folders, left unchanged:

- `README.md:62` — `_bmad-output/planning-artifacts/architecture.md`
- `docs/deploy-runbook.md:7` — `_bmad-output/implementation-artifacts/spec-3-36-verify-the-corrected-staging-run-and-gateway.md`
- `src/shared/ui/tokens.css:5` — `_bmad-output/planning-artifacts/ux-designs/design_handoff_pml/`
- `src/shared/ui/pml.css:6` — `_bmad-output/planning-artifacts/ux-designs/design_handoff_pml/pml.css`

`_bmad-output/implementation-artifacts/_review-2-1.diff` and `_review-2-4.diff` stayed in place.

Backup: `.v6-v7-migration-backup-20261201-2100`. It is not in git.

No `specs/spec-<slug>/` folder and no pre-release `spec-<slug>/` folder were present. `migrate_v6.py --fold-specs` was not run.

