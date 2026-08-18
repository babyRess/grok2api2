# build-multi-agent Specification

## Purpose
TBD - created by archiving change fix-build-upstream-url-and-multi-agent. Update Purpose after archive.
## Requirements
### Requirement: Build OAuth sessions expose multi-agent model
Build account model capability normalization MUST ensure the multi-agent model id is available for Build OAuth sessions so routing can select it when clients request multi-agent.

#### Scenario: Multi-agent missing from sparse /models list
- **WHEN** a Build OAuth credential syncs models and the live `/models` list omits `grok-4.20-multi-agent-0309`
- **THEN** `NormalizeAccountModelCapabilities` includes `grok-4.20-multi-agent-0309` in the normalized capability list
- **AND** duplicate entries are not introduced if the model was already present

#### Scenario: Non-Build providers unchanged
- **WHEN** model capability normalization runs for a non-Build credential
- **THEN** multi-agent is not injected by the Build seed path

### Requirement: Build multi-agent rejects or strips client tools
Outbound Build requests for multi-agent models MUST NOT forward client-side tools that require upstream multi-agent beta access. Server tools the client explicitly requested MUST be retained. tool_choice that requires a stripped client tool MUST fail locally.

#### Scenario: Function tools stripped for multi-agent
- **WHEN** a Build request targets `grok-4.20-multi-agent-0309` (or multi-agent family) with `function`/`custom`/`shell`/`mcp` tools and tool_choice is `auto` or absent
- **THEN** those client tools are removed before the upstream call
- **AND** explicitly declared `web_search` / `x_search` tools remain when present

#### Scenario: Named tool_choice for stripped tool fails locally
- **WHEN** tool_choice requires a specific client tool that was stripped for multi-agent
- **THEN** the adapter returns a local `invalid_request_error` without calling upstream
- **AND** the failure is marked local validation for audit

#### Scenario: Non-multi-agent models keep client tools
- **WHEN** a Build request targets a non-multi-agent model such as `grok-4.5` with function tools
- **THEN** client tools are not stripped by the multi-agent filter

### Requirement: Build cache route does not inject tools for multi-agent
Prompt-cache route preparation MUST NOT inject `web_search`/`x_search` (or other tools) for multi-agent models.

#### Scenario: Cache key present on multi-agent plain text request
- **WHEN** `prepareBuildPromptCacheRoute` runs for a multi-agent model with a non-empty prompt cache key and no client tools
- **THEN** it does not inject cache-routing tools into the payload
- **AND** the request body tools list remains empty (or unchanged from the client)

