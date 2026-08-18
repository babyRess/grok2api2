## Context

Grok2API's Build path lives in `backend/internal/infra/provider/cli`. Failure attempts are recorded by `gateway.failureAttemptRecorder` and shown in the admin audit UI. Today:

1. `cli.Adapter.doResponseRequest` returns `("", err)` on `http.Do` failure even though `req.URL` is known. Gateway only extracts URL from `*url.Error`, so egress/preflight/wrapped errors leave `UpstreamURL` empty → UI shows `upstreamUrlUnavailable`.
2. Local protocol validation returns `invalidResponsesResponse` / `invalidConversationResponse` with no `UpstreamURL` and stage `upstream_response`, which looks identical to a missing URL parse failure.
3. Multi-agent models are Console-catalog-first. Build uses remote `/models` plus a small `NormalizeAccountModelCapabilities` seed (Composer, grok-4.5 with 4.6, Super video). Multi-agent is not seeded. Console PR #898 filters client tools for multi-agent; Build still forwards function tools and can inject cache-route `web_search`/`x_search`.

## Goals / Non-Goals

**Goals:**
- When a Build HTTP request object exists, failure audits MUST retain a sanitized upstream URL.
- Local validation failures MUST be distinguishable in audit stage (and UI copy) from transport failures with missing URLs.
- Multi-agent on Build MUST be catalog-routable for eligible sessions and MUST not send client tools that trigger the upstream beta gate; cache-route injection MUST not reintroduce those tools.
- Preserve existing sanitize rules (strip userinfo, query, fragment).

**Non-Goals:**
- Merging Console PR #898 into this change (port the contract to Build only).
- Web provider multi-agent.
- Changing successful-response streaming protocol or pricing.
- Fabricating upstream URLs when no request was ever constructed (credential decrypt before request, etc.).

## Decisions

### D1: Return URL alongside transport errors from CLI

**Choice:** Change `doResponseRequest` (and equivalent compaction call sites) so that once `http.NewRequestWithContext` succeeds, error returns include `req.URL.String()` even when `http.Do` fails. For gzip normalize failures after a successful Do, return a synthetic path that preserves `reqURL` (either wrap error with URL or return a partial `provider.Response` with status 0 / body nil is wrong — prefer returning `nil, reqURL, err` signature already has URL slot).

**Alternatives:** Only improve gateway string scraping — rejected because URL is known at the source and should not depend on error text format.

### D2: Gateway `errorUpstreamURL` remains primary; add optional request-URL on provider error responses

**Choice:** Prefer fixing the provider to always set `UpstreamURL` on error-adjacent responses. Additionally, when `captureResponse` receives `requestErr != nil` and `response != nil` with `UpstreamURL`, use `response.UpstreamURL`. Keep `*url.Error` extraction. Do not invent URLs from path alone without host.

**Local validation:** Set `Stage: "local_validation"` (and empty UpstreamURL) when status is 400 from adapter-local invalid responses. Detection: either explicit flag on `provider.Response` (`LocalValidation bool`) or status 400 + empty UpstreamURL + no Diagnostic from upstream. Prefer an explicit `provider.Response` field or Diagnostic source to avoid false positives on real upstream 400s that forgot URL (after D1, upstream 400s always have URL).

**Decision detail:** Add `provider.Response.LocalValidation bool` (or reuse a stage hint). Gateway `captureResponse` when `response.LocalValidation` → stage `local_validation`, empty URL OK. Frontend: if stage is `local_validation` and no URL, show `upstreamUrlNotApplicable` / "No upstream call (local validation)" instead of parse-failure copy.

### D3: Multi-agent catalog seed on Build

**Choice:** In `NormalizeAccountModelCapabilities`, when Build OAuth and the live catalog already includes any multi-agent family id OR billing/session indicates Super/paid access that historically lists multi-agent — prefer **seed when any grok-4.20* model is present** OR always seed `grok-4.20-multi-agent-0309` for Build OAuth similar to Composer.

**Rationale:** Issue #604 notes multi-agent is callable with OAuth even when sparse `/models` omits it. Mirror Composer seed pattern: if `credential.Provider == Build && AuthType == OAuth`, ensure `grok-4.20-multi-agent-0309` is present (idempotent). Effort aliases already work via domain reasoning map.

**Alternative:** Only seed when Super — rejected; multi-agent may appear on non-Super sessions per historical reports; OAuth seed is consistent with Composer.

### D4: Multi-agent client-tool filter on Build (port #898 contract)

**Choice:** Before outbound Build normalize/tools pipeline completes:
- Detect multi-agent models via slug prefix/exact id `grok-4.20-multi-agent` family (reuse domain helper or `strings.Contains` on external slug).
- Strip client tool types: `function`, `custom`, `shell`, `mcp`, `mcp_*`.
- Retain server tools: `web_search`, `x_search` (and other non-client types already allowed).
- If `tool_choice` requires a stripped client tool → local `invalid_request_error` (LocalValidation).
- Soft-strip optional tools without failing when tool_choice is auto/none/required-without-named-tool.

**Cache route:** In `prepareBuildPromptCacheRoute`, if model is multi-agent, skip tool injection entirely (return body unchanged for injection purposes) so cache affinity does not add tools multi-agent cannot accept. Multi-agent cache behavior may degrade; correctness > cache.

### D5: Frontend i18n

**Choice:** Add keys:
- `audits.upstreamUrlNotApplicable` (en/zh): local validation / no upstream call
- Keep `upstreamUrlUnavailable` for true missing/unparsed transport cases
Audit detail uses stage === `local_validation` (or missing URL + that stage) to pick the copy.

## Risks / Trade-offs

- [Risk] Seeding multi-agent for all Build OAuth may show a model some free accounts cannot call → Mitigation: upstream error still surfaces with URL; optional future entitlement fence; match Composer precedent.
- [Risk] Stripping client tools silently breaks agentic clients that need functions on multi-agent → Mitigation: only multi-agent; named tool_choice fails loud; document compatibility warning header if pattern exists.
- [Risk] Skipping cache injection for multi-agent reduces cache hits → Mitigation: acceptable; correctness first.
- [Risk] `LocalValidation` flag forgotten on some invalid paths → Mitigation: set in shared `invalidResponsesResponse` / `invalidConversationResponse` helpers only.

## Migration Plan

- Deploy backend + frontend together (stage label + i18n).
- No DB migration.
- Rollback: revert commit; no data rewrite.

## Open Questions

- None blocking — Super-only seed rejected in favor of OAuth seed (D3).
