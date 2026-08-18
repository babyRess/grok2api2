## 1. Build failure URL preservation

- [x] 1.1 Update `cli.Adapter.doResponseRequest` so once the HTTP request is constructed, transport errors return the request URL string alongside the error
- [x] 1.2 Preserve request URL when post-Do local failures occur in `ForwardResponse` (e.g. gzip normalize) and equivalent compaction forward paths
- [x] 1.3 Add/adjust CLI adapter tests covering Do failure and post-Do local failure URL retention ← (verify: URL present on error paths; secrets stripped by sanitize)

## 2. Gateway + audit local validation stage

- [x] 2.1 Mark local invalid Responses/Chat/Messages provider responses (shared helpers) so gateway can detect local validation
- [x] 2.2 Update `failureAttemptRecorder.captureResponse` to record stage `local_validation` for those responses and prefer `response.UpstreamURL` when transport err is paired with a response URL
- [x] 2.3 Extend gateway attempt tests for local_validation stage and URL-on-transport-error behavior ← (verify: stage/URL scenarios match build-failure-diagnostics spec)

## 3. Admin UI copy for local validation

- [x] 3.1 Add en/zh i18n keys distinguishing local validation (no upstream call) from missing/unparsed upstream URL
- [x] 3.2 Update request audit detail dialog to use the new copy when attempt stage is `local_validation` and URL is empty ← (verify: UI string selection by stage)

## 4. Build multi-agent catalog seed

- [x] 4.1 Seed `grok-4.20-multi-agent-0309` in `NormalizeAccountModelCapabilities` for Build OAuth (idempotent, no duplicates)
- [x] 4.2 Add adapter tests for seed present/absent/non-Build cases ← (verify: build-multi-agent catalog scenarios)

## 5. Build multi-agent client-tool filter + cache route

- [x] 5.1 Implement multi-agent client-tool strip/reject on Build outbound normalize/tools path (function/custom/shell/mcp*; keep web_search/x_search; named tool_choice → local invalid_request)
- [x] 5.2 Skip prompt-cache tool injection for multi-agent models in `prepareBuildPromptCacheRoute`
- [x] 5.3 Add unit tests for tool strip, tool_choice failure, non-multi-agent unchanged, and cache-route no-inject ← (verify: build-multi-agent tool + cache scenarios end-to-end in unit tests)

## 6. Regression verification

- [x] 6.1 Run targeted Go tests for `cli` and `gateway` packages affected by this change
- [x] 6.2 Confirm frontend typecheck/lint for touched audit files if project scripts exist ← (verify: no regressions in sanitize/existing multi-agent effort normalize tests)
