## Why

Grok Build failure audits often show "No upstream URL was generated or parsed from the error" even when a request URL was known, because Build drops the URL on transport and post-Do local errors and the gateway only recovers URLs from `*url.Error`. Separately, multi-agent models (`grok-4.20-multi-agent-*`) are unusable end-to-end on Build: the remote catalog seed does not ensure multi-agent availability, and client tools (plus cache-route tool injection) hit upstream beta gates that Console already addresses in PR #898.

## What Changes

- Preserve the intended Build request URL on all post-construction failure paths in the CLI adapter (transport errors, gzip normalize failures, compaction equivalents).
- Improve gateway audit capture so transport failures without `*url.Error` still surface a sanitized URL when available, and local validation attempts use a distinct stage (`local_validation`) instead of looking like a parse failure.
- Update admin audit UI copy so empty-URL local validation is labeled differently from missing/unparsed upstream URL.
- Seed/normalize Build account model capabilities so multi-agent remains routable for eligible Build OAuth sessions when upstream allows it.
- Apply multi-agent client-tool filtering on Build (mirror Console #898): strip `function`/`custom`/`shell`/`mcp*`; keep explicit server tools; reject tool_choice that requires a stripped client tool with local `invalid_request_error`.
- Skip or guard Build prompt-cache tool injection for multi-agent models so cache routing does not reintroduce forbidden tools.

## Capabilities

### New Capabilities

- `build-failure-diagnostics`: Build/gateway audit diagnostics preserve upstream URL and distinguish local validation from transport failures.
- `build-multi-agent`: Build provider multi-agent model availability and client-tool contract.

### Modified Capabilities

- (none — no existing openspec/specs baseline)

## Impact

- Backend: `backend/internal/infra/provider/cli/` (adapter, normalize, tools/cache route), `backend/internal/application/gateway/attempt.go` (+ tests).
- Frontend: audit detail dialog + i18n strings for clearer empty-URL labeling.
- No public API contract break for successful multi-agent text requests; requests that previously failed upstream with beta tool errors become local validation or stripped-tool success.
- Out of scope: Console PR #898 merge itself, Web provider multi-agent, pricing changes.
