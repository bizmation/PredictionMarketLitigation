---
tracker_id: ""
type: epic
title: "Migrate the repo to cf"
parent:
covers:
sources: []
companions: []
after: []
refined: false
risk: high
---

# Migrate the repo to cf

## Description

The team uses Cloudflare's CLI, `cf`, on this repo. The user said `cf` is not Wrangler, and called `cf` Cloudflare's new CLI. The team migrates this repo to `cf`, and that migration comes first.

## Outcome

The team uses `cf` on this repo, and the migration of this repo to `cf` is done first.

## Constraints

- The CLI the team uses on this repo is Cloudflare's `cf`, not Wrangler.

## Done when

No check yet. The source names no measure.

## Boundaries

- Out: the PML product capabilities (the tracker, the daily loop, and the governance narrative). This epic is only the repo's move onto `cf`.

## References

- docs — https://developers.cloudflare.com/cf/ , Cloudflare CLI
- docs — https://developers.cloudflare.com/cf/wrangler/ , cf for Wrangler users

## Notes

- Assumption: This epic stands alone until the user confirms it belongs inside initiative PML. That initiative's epics are the product capabilities, and a new one is added only when the user confirms the need.
- Assumption: Reader and operator behavior on the PML sites stays as it is. This epic changes the CLI the repo uses.
- Open question: What proves this worked and how will we measure it?
- Open question: What does first come before?
