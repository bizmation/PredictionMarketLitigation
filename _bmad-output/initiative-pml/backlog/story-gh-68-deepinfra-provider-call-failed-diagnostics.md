---
type: story
title: "Log DeepInfra chat failures and bound the draft step"
parent:
covers: []
sources: []
companions:
  - _bmad-output/initiative-pml/backlog/feature-gh-68-deepinfra-provider-call-failed-diagnostics-plan.md
after: []
hitl: false
risk: low
refined: false
---

# Log DeepInfra chat failures and bound the draft step

## Description

On staging, the DeepInfra chat POST in `createDeepInfraProvider` hangs until the provider deadline. The chat closure turns abort, non-OK, bad JSON, and a refused redirect into the generic "DeepInfra gateway request failed." The outer catch then `markUncertain(..., "provider_outcome_unknown")` and logs nothing. The same call can also spend the whole window on reasoning, the chat deadline is still 60s, and `draft-and-review` still uses the Workflows default of 5 retries and a 10-minute attempt timeout. Before that same rethrow, emit one `console.warn`. Add `reasoning: { enabled: false }` beside `reasoning_effort: "none"`, keep `max_tokens` at 2048, give only the DeepInfra chat dispatch 120s, and run `draft-and-review` once with a 20-minute attempt timeout.

## Requirements

Verify: One warn object, same style as `cost_policy_invalid` (`diagnosticText`, `errorFacts`): `event: "provider_call_failed"`, `provider: "deepinfra"`, `stage`, `elapsedMs`, `model`, `gatewayId` (`AI_GATEWAY_ID`), `accountIdLast4` (last 4 of `CLOUDFLARE_ACCOUNT_ID` only), `urlHost`, `urlPath` with the account segment masked (`/v1/****3c16/default/custom-deepinfra/v1/openai/chat/completions`), `hasAuthorization`, `hasGatewayAuth`, `dispatchedAt`, `headersReceived`. Optional when known: `status`, `responseType`, `bodyPrefix` (180, whitespace-collapsed, bearer redacted), `errorName`, `errorMessage`, `aigLogId` (`cf-aig-log-id` only). Stages: `timeout` for `AbortError` or `TimeoutError`; `network` when fetch throws otherwise; `redirect_refused` for status 0, `opaqueredirect`, or 3xx (status and `response.type`, body not read); `http` for other non-OK; `invalid_body` when JSON parse throws; `unknown` otherwise. A parsed body adds `finishReason` (`choices[0].finish_reason`), `completionTokens` (`usage.completion_tokens`), and `reasoningTokens` (`usage.completion_tokens_details.reasoning_tokens` when present). No message or reasoning text. Scrub the resolved key, gateway token, and full account id from every logged string. Chat body adds `reasoning: { enabled: false }` and still sends `max_tokens: policy.outputTokens` (2048). `DEEPINFRA_CHAT_TIMEOUT_MS` is `120_000` and is the `withAbortableDeadline` at the `complete` dispatch only when `mapping.provider === "deepinfra"`. Catalog preflight, `prepare`, and every other provider stay on `PROVIDER_TIMEOUT_MS` (60s). `STEERING_POST_TIMEOUT_MS` is `2 * DEEPINFRA_CHAT_TIMEOUT_MS + 10_000`. `step.do("draft-and-review", { retries: { limit: 0, delay: 0 }, timeout: "20 minutes" }, ...)` only; other steps stay default. The thrown error remains `provider_error` / `DeepInfra gateway request failed.` A chat failure still `markUncertain`s with `provider_outcome_unknown` and does not release or settle. A parsed HTTP 200 whose `choices[0].finish_reason` is not `"stop"`, or whose message content is not a non-empty string, emits one `provider_call_degraded` warn (`provider`, `model`, `finishReason`, `completionTokens`, `reasoningTokens` when present, `elapsedMs`, `aigLogId`, and the same routing facts). No content. The returned completion is unchanged. `finish_reason: "stop"` with non-empty content emits no warn. A parsed non-OK JSON body omits `bodyPrefix` and adds scrubbed, capped `errorType`, `errorCode`, and `errorMessage` from `error.*` or `errors[0].*`. Logged strings are scrubbed before the 180-character cut. A `SyntaxError` logs `errorName` only. Stage `timeout` uses `isAbortError` and `isTimeoutError`, including an abort while reading a non-OK body.

## References

- plan — _bmad-output/initiative-pml/backlog/feature-gh-68-deepinfra-provider-call-failed-diagnostics-plan.md

## Notes

- Decision: 2026-12-02 — no existing epic was named for this standalone spec, so it stays in backlog.
