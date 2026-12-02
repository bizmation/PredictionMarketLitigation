---
type: story
title: "Enable full Workers Observability on the build environment"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-wrangler-build-observability-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Enable full Workers Observability on the build environment

## Description

Staging (`env.build`, Worker `pml-build`) inherits top-level `observability: { enabled: true }`, which turns on Workers Logs and leaves traces and invocation logs unspecified. Operator diagnosis of the staging pipeline needs traces and invocation logs sampled at 100%, without changing production. Add an `observability` object on `env.build` only, using the keys already defined by installed Wrangler 4.120. Pin that shape, and the unchanged top-level object, in the existing Wrangler config test.

## Requirements

Verify: Put the block only under `env.build`. Keep top-level `observability` exactly `{ "enabled": true }`. Keep `env.build.vars` exactly `{ "FIRST_FETCH_WINDOW_DAYS": "3" }`. Use schema keys from `node_modules/wrangler/config-schema.json` `definitions.Observability` (Wrangler 4.120.0). Repeat `enabled: true` inside the build block, because an environment `observability` object replaces the inherited one. Update the env comment that still says observability inherits from the top level. JSON numbers for sampling rates (`1`, not `"1"`).

## References

- plan — _bmad-output/initiative-pml/backlog/feature-wrangler-build-observability-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
