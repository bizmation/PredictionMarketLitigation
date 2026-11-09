# Story 3.40: Add further web and publication sources

Status: ready-for-dev

<!-- Note: Validation is optional. Run validate-create-story for quality check before dev-story. -->

## Story

As an operator,
I want web and publication sources beyond the four seeded names,
so that Tier-2 leads are not limited to the single Legal news leads row.

## Acceptance Criteria

1. **Given** the named-source table in this story is empty, **when** this story is implemented, **then** no product file changes and `POLL_SOURCES` stays the four seeded rows. No display name, URL, or tier is inferred.
2. **Given** a list Patrick has named, each item with a display name, https URL, and tier, **when** that list is appended to `poll_sources`, **then** each named source is consulted on a Run, or skipped with a scrubbed access reason other than `not wired`.
3. **And** a web or publication lead that is not itself a primary document is Tier-2. The tier written on the row is the tier Patrick named, except that this rule forces `tier2` when he also says the URL is not a primary document.
4. **And** a Tier-2-only Draft stays ineligible for agent auto-approval (FR-9, FR-17). `yoloPolicy.eligible` already returns false for `tier2Only: true`. Do not weaken that.
5. **And** no URL is added that Patrick did not name. The four seeded rows stay byte-for-byte.
6. **And** this story does not deploy, call staging or production, or make a paid model call until a later approved story says so. Tests use `vi.stubGlobal("fetch")` only.

## Tasks / Subtasks

- [ ] **Task 1: Keep the named list empty until Patrick fills it** (AC: 1, 5, 6)
  - [ ] The table under **Named sources** is the only input. It is empty on 2026-11-09.
  - [ ] Do not add a row for Federal Register, a host from the PRD glossary, or the retired architecture names `federalRegister.ts` and `tier2News.ts`.
  - [ ] While the table has zero rows, do not edit `src/`, do not add a dependency, and do not change tests. Stop after reading this task.
- [ ] **Task 2: Append only the named rows to the version-0 seed** (AC: 2, 3, 5)
  - [ ] Append each named row to `POLL_SOURCES` in `src/pipeline/connectors/sources.ts`, after Legal news leads, in the table order. Copy `name`, `url`, and `tier` from the table. Do not edit the four existing objects.
  - [ ] A row Patrick marks as not a primary document is stored as `tier: "tier2"` even if the tier cell says `tier1`.
  - [ ] `loadSeedPollSources()` stays a copy of `POLL_SOURCES`. Do not add a migration, a D1 write, or a steering turn. Version 0 is the compile-time seed. A database that already stored an older list keeps it until an operator steers. This story does not steer and does not deploy.
- [ ] **Task 3: Register one seeded-page check per named row** (AC: 2, 5)
  - [ ] For each named display name, add a thin module under `src/pipeline/connectors/` that calls `createSeededPageCheck(origin)`. `origin` is `new URL(namedUrl).origin`. Derive the filename from the display name the way `cftcPress.ts` comes from "CFTC press": letters and digits, first character lower. If that filename is `courtListener.ts`, `publicSource.ts`, `connector.ts`, `sources.ts`, `cftcPress.ts`, `scotusDocket.ts`, or `legalNewsLeads.ts`, stop. Do not create `federalRegister.ts` or `tier2News.ts` unless that is the derived name of a row Patrick actually named.
  - [ ] Extend `SEEDED_NAMES` in `src/pipeline/connectors/publicSource.ts` with those display names only. `allowedOrigin` must keep resolving the origin from the matching `POLL_SOURCES` row. A name outside that set still returns null and the check throws `SourceUnavailableError("unsafe_url")`.
  - [ ] `sourceChecksFromEnv` returns CourtListener, the three story 3.39 checks, then one check per named row, in `POLL_SOURCES` order. Do not pass `COURTLISTENER_API_TOKEN`, `courtListenerWait`, `now`, or `db` into the new checks.
  - [ ] Reuse `createSeededPageCheck`. A 200 returns `entities: []` and `{ status: 200, contentType, bytes }`. Do not parse HTML, RSS, or Atom into entities. Do not add HTMLRewriter or an XML parser. A docket number in the body still inserts zero Drafts.
- [ ] **Task 4: Stay inside the default step budget** (AC: 2, 6)
  - [ ] `monitorAndPackage` walks sources in series inside `step.do("run-daily-step")`, which has no `StepConfig`. Cloudflare's default step timeout is 10 minutes.
  - [ ] `COURTLISTENER_POLL_TIMEOUT_MS` is 480000. `SEEDED_PAGE_POLL_TIMEOUT_MS` is 20000. The three seeded page checks make the sum 540000. The test requires that sum to be strictly less than 600000.
  - [ ] Two additional 20-second checks sum to 580000 and still pass. A third sums to 600000 and fails `toBeLessThan`. If the named table would make `COURTLISTENER_POLL_TIMEOUT_MS + (3 + namedCount) * SEEDED_PAGE_POLL_TIMEOUT_MS >= 10 * 60 * 1000`, stop. Do not drop a named row to fit, do not lower a budget, do not pass a `StepConfig` to `run-daily-step`, and do not rename that step.
- [ ] **Task 5: Tests** (AC: 2, 3, 4, 5, 6)
  - [ ] `sourceChecksFromEnv` keys stay `POLL_SOURCES.map((source) => source.name)`. That assertion already exists. Do not special-case a fifth name.
  - [ ] The token-absent package test fetches the three seeded URLs plus each named URL, in `POLL_SOURCES` order, and still does not fetch CourtListener. A stubbed 200 on a named URL is `source.fetched`, `itemCount: 0`, and zero Drafts. A stubbed 403 is `source.skipped` with a scrubbed reason other than `not wired`.
  - [ ] Update the poll-budget test so it includes every new check and still expects the sum to be less than 10 minutes. Do not change the assertion to `<=`.
  - [ ] Leave `expect(eligible(draft({ tier2Only: true }), 70)).toBe(false)` in `src/pipeline/gate/yoloPolicy.test.ts` as it is. Do not edit `yoloPolicy.ts` unless a test proves `tier2_only` is no longer added.
  - [ ] `npm run check` and `npm test` exit 0. No live HTTP. No `npm run deploy` or `npm run deploy:build`.
- [ ] **Task 6: Leave the rest alone** (AC: 4, 5, 6)
  - [ ] Do not edit `courtListener.ts` pacing, retry, or poll deadline. Do not edit `connector.ts`. Do not add a D1 table, a migration, a secret, or a dependency.
  - [ ] Do not deploy, call staging or production, or make a paid model call.

### Named sources

Patrick has not named any source. Approved story 3.40 does not start until each additional source is named, and it adds no URL he did not name.

| Display name | HTTPS URL | Tier | Primary document |
| --- | --- | --- | --- |

Zero rows. Implementation of Tasks 2–5 waits on rows in this table.

## Dev Notes

### Story selection

Create-story auto-discover read `_bmad-output/implementation-artifacts/sprint-status.yaml` from start to end. The first `number-number-name` key whose status is `backlog` is `3-40-add-further-web-and-publication-sources`. Epic 3 already has `3-1-run-draft-evidence-data-model`, so this is not story 3.1. `epic-3` is already `in-progress`. The workflow does not change that status. Stories 4.1–4.8 stay `backlog`.

Resolved customization: `activation_steps_prepend`, `activation_steps_append`, and `persistent_facts` are empty. `on_complete` is empty. Config: project PML, user Patrick, English, intermediate. Planning artifacts `_bmad-output/planning-artifacts`. Implementation artifacts `_bmad-output/implementation-artifacts`. Date of this story file: 2026-11-09.

Discovery: sharded PRD `prds/prd-PML-2026-06-18/prd.md` (FR-9, FR-17). Whole architecture `architecture.md` (external integrations; connector tree). Whole epics `epics.md` (Epic 3, story 3.40). Sharded UX `ux-designs/design_handoff_pml/README.md` is a handoff pointer and is not production code. The UX requirement used here is whole-file `ux-brief-pack.md` B1–B3. No new screen.

### What is true today

`POLL_SOURCES` in `src/pipeline/connectors/sources.ts` has four rows: CourtListener (`tier1`), CFTC press (`tier1`), SCOTUS docket (`tier1`), Legal news leads (`tier2`). `loadSeedPollSources()` copies that array. `pipelineConfig.ts` says version 0 is the compile-time seed, not a D1 row.

`sourceChecksFromEnv` returns those four names. Any other snapshotted name uses `stubCheck`, and `observe` records `source.skipped` / `not wired` / `failed: false` only for that stub. A real check that returns `[{ entities: [], fetched }]` is `source.fetched`.

`createSeededPageCheck` allows only `CFTC press`, `SCOTUS docket`, and `Legal news leads`. `allowedOrigin` reads the origin from the matching `POLL_SOURCES` row. Any other name throws `SourceUnavailableError("unsafe_url")` before `fetch`. Registering a new factory without extending `SEEDED_NAMES` does not consult the source.

`monitorAndPackage` (`src/pipeline/workflow/dailyRunSteps.ts`) loops the snapshotted sources one at a time. `runConnector` sets `tier2Only: source.tier === "tier2"` and does not write F1. `reasonsFor` in `src/pipeline/gate/yoloPolicy.ts` adds `tier2_only` when `draft.tier2Only` is true, and `eligible` is false when any reason is present. The pin is `src/pipeline/gate/yoloPolicy.test.ts`: `expect(eligible(draft({ tier2Only: true }), 70)).toBe(false)`.

`publicSource.test.ts` expects `COURTLISTENER_POLL_TIMEOUT_MS + 3 * SEEDED_PAGE_POLL_TIMEOUT_MS` to be less than `10 * 60 * 1000`. That sum is 540000. Two more 20-second checks are 580000. Three more are 600000, which fails the assertion. `dailyRun.ts` calls `step.do("run-daily-step")` with no `StepConfig`. `dailyRunRecovery.test.ts` still requires `configs.has("run-daily-step") === false`.

### Current files this story updates, only after the table has rows

Update:

- `src/pipeline/connectors/sources.ts` — append named rows
- `src/pipeline/connectors/publicSource.ts` — `SEEDED_NAMES` only
- `src/pipeline/workflow/dailyRun.ts` — register the new checks
- `src/pipeline/connectors/publicSource.test.ts` — poll-budget sum includes the new checks
- `src/pipeline/workflow/dailyRun.test.ts` — token-absent fetch list includes the named URLs in poll order

New, one per named row:

- `src/pipeline/connectors/<derivedName>.ts` — `createSeededPageCheck(origin)` only

Do not add a file while the table is empty.

### What must keep working

- The four seeded names, URLs, and tiers.
- CourtListener token-absent path: `unconfigured`, no fetch, `failed: true`.
- `stubCheck` and `not wired` for a name that is still not registered.
- `redirect: "manual"`, no `authorization` header, no second request, scrubbed error detail, `SEEDED_PAGE_MAX_BYTES` 1_000_000, `SEEDED_PAGE_ERROR_BODY_MAX_BYTES` 8192, `SOURCE_FETCH_TIMEOUT_MS` 12 seconds, `SEEDED_PAGE_POLL_TIMEOUT_MS` 20 seconds.
- `packageDailyRun` still skips the provider when `draftCount` is 0.
- F1 writes stay in `f1Apply`. These checks return no entities, so they insert no Draft and no `docket_events` row.

### Libraries

No new dependency. Do not upgrade Zod. `package.json` has `zod` `^4.4.3`. Context7's published Zod 4 docs checked on 2026-11-09 list v4.0.1, v4.3.6, v4.6.5, and v4.6.7, not v4.4.3. `PollSourceSchema` is `z.object({ name, url, tier }).strict()` with `url: z.string().min(1)`. Leave it. Do not switch the seed to `z.url()` or `z.httpUrl()`. Zod 4.6's URL helpers are not this story. Do not parse page bodies with Zod.

HTMLRewriter is the Workers HTML transform API. Do not use it. These checks do not extract anchors.

Cloudflare Workflows default `step.do` config, checked 2026-11-09 from [Sleeping and retrying](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/): `retries.limit` 5, `delay` 10000, `backoff` `"exponential"`, `timeout` `"10 minutes"`. An example custom timeout of `"30 minutes"` exists. This story does not set one.

### Previous story intelligence

Story 3.39 (`3-39-wire-seeded-cftc-scotus-and-legal-news-sources.md`, status done) is the previous Epic 3 story file. Its review is closed. Use these lessons:

- One shared `createSeededPageCheck`. Thin modules pass an origin. A 200 returns `entities: []` and discards the body.
- `fetchWithTimeout` uses `setTimeout`, not `AbortSignal.timeout`.
- `redirect: "manual"`. Do not follow redirects or read `Location`.
- Do not rename `run-daily-step`. Do not call `step.sleep` inside it.
- Do not add Cloudflare Queues.
- Scrub response text before it reaches evidence. Do not put the body in evidence.
- Inject `fetch` in tests. Do not call CourtListener, CFTC, SCOTUS, Bloomberg, staging, or production.
- `npm run check` and `npm test` must both exit 0. Story 3.39 recorded 1,671 passed and 6 skipped. Do not treat that count as this story's baseline.
- Story 3.39 said not to implement 3.40 and not to edit `POLL_SOURCES`. This story is the one that may edit `POLL_SOURCES`, and only with rows Patrick has written into the table above.
- The deferred 3.39 note about no custom User-Agent stays deferred. Do not add a User-Agent header here.

### Git intelligence

Latest `main` commits at story creation (`3cdf9dd` is HEAD):

- `3cdf9dd` Wire seeded CFTC, SCOTUS, and legal-news checks (#83)
- `31ed902` Apply approved Tier-1 and Tier-2 source monitoring stories (#81)
- `4dba6b5` Renew the staging DeepInfra V4-Flash budget period (#79)
- `a8634e6` Epic 3 retrospective: accepted with open items (#78)
- `f531e4e` Add Epic 4 story 4.8 for admin approver control help (#77)

#83 is the story 3.39 implementation. Follow `publicSource.ts` and the three thin modules. Do not reopen the #79 budget change.

### Project context

`project-context.md` is not in the repo. UX: `ux-brief-pack.md` B1 (run status), B2 (sources consulted and skipped with reasons), B3 (Tier-2-only on pending Drafts). A new source name shows up on the existing evidence payload (`source`, `url`, `tier`, `reason` or `itemCount`). No new component.

### References

- [Source: _bmad-output/planning-artifacts/epics.md] Story 3.40
- [Source: _bmad-output/planning-artifacts/sprint-change-proposal-2026-10-11T1823Z.md] no hosts named; no URL Patrick did not name; no deploy
- [Source: _bmad-output/planning-artifacts/prds/prd-PML-2026-06-18/prd.md] FR-9, FR-17
- [Source: _bmad-output/planning-artifacts/architecture.md] further sources are added only when named
- [Source: _bmad-output/planning-artifacts/ux-brief-pack.md] B1–B3
- [Source: src/pipeline/connectors/sources.ts] `POLL_SOURCES`
- [Source: src/pipeline/connectors/publicSource.ts] `SEEDED_NAMES`, `createSeededPageCheck`
- [Source: src/pipeline/workflow/dailyRun.ts] `sourceChecksFromEnv`
- [Source: src/pipeline/workflow/dailyRunSteps.ts] `monitorAndPackage`
- [Source: src/pipeline/connectors/connector.ts] `tier2Only: source.tier === "tier2"`
- [Source: src/pipeline/gate/yoloPolicy.ts] `tier2_only`
- [Source: Cloudflare Workflows sleeping and retrying](https://developers.cloudflare.com/workflows/build/sleeping-and-retrying/)

## Dev Agent Record

### Agent Model Used

Grok 4.7

### Debug Log References

### Completion Notes List

- Ultimate context engine analysis completed - comprehensive developer guide created

### File List

- `_bmad-output/implementation-artifacts/3-40-add-further-web-and-publication-sources.md`
- `_bmad-output/implementation-artifacts/sprint-status.yaml`

## Change Log

- 2026-11-09: Created story 3.40 from sprint auto-discover. The named-source table is empty. Status ready-for-dev.

## Saved question

Which additional sources should this story add? For each one, name the display name, the https URL, the tier (`tier1` or `tier2`), and whether the URL is itself a primary document. A web or publication lead that is not a primary document is Tier-2. No URL is added until you name it. If the poll budgets would no longer fit under 10 minutes, the story stops instead of dropping a name.
