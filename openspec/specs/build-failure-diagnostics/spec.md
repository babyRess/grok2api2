# build-failure-diagnostics Specification

## Purpose
TBD - created by archiving change fix-build-upstream-url-and-multi-agent. Update Purpose after archive.
## Requirements
### Requirement: Build transport failures retain sanitized upstream URL
When the Grok Build adapter has constructed an outbound HTTP request, any transport or post-request local I/O failure that is returned to the gateway MUST include the request URL so failure audits can store a sanitized upstream URL.

#### Scenario: http.Do fails after request construction
- **WHEN** Build `doResponseRequest` builds a valid request and `http.Do` returns an error
- **THEN** the adapter returns that error together with the request URL string
- **AND** the gateway failure attempt stores a sanitized UpstreamURL (userinfo, query, and fragment removed)

#### Scenario: Response body preprocess fails after successful Do
- **WHEN** Build receives an HTTP response and a subsequent local step (for example gzip normalize) fails before a provider.Response is fully returned
- **THEN** the failure path still exposes the original request URL to the gateway audit recorder

### Requirement: Local validation failures use a distinct audit stage
Adapter-local protocol validation failures that never call upstream MUST be recorded with stage `local_validation` and MUST NOT reuse the empty-URL “unparsed transport error” presentation.

#### Scenario: Invalid Build request rejected locally
- **WHEN** the Build adapter rejects a request via local invalid Responses/Chat/Messages helpers without performing an upstream HTTP call
- **THEN** the provider response is marked as local validation
- **AND** the gateway failure attempt stage is `local_validation`
- **AND** UpstreamURL may be empty

#### Scenario: Admin UI distinguishes local validation from missing URL parse
- **WHEN** an audit attempt has stage `local_validation` and no upstream URL
- **THEN** the admin UI shows copy that no upstream call was made (local validation)
- **AND** it does not show the “No upstream URL was generated or parsed from the error” string

#### Scenario: Real upstream HTTP error still shows URL
- **WHEN** Build receives a non-2xx upstream response after a successful request
- **THEN** the failure attempt stage remains an upstream response stage
- **AND** UpstreamURL is the sanitized request URL

