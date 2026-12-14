# Logger architecture, record format and internals

## 1. Data path and feature ownership

```mermaid
flowchart LR
  A[REST middleware and interceptor] --> D[Record factory]
  B[Apollo plugin] --> D
  C[Explicit outbound call] --> D
  D --> E[Masking and correlation]
  F[Application event] --> G[LogShipper]
  E --> G
  G --> H[Existing OpenTelemetry providers]
  G --> I[Bounded direct sender]
  G --> J[BullMQ and Redis]
  J --> K[HTTP sink]
  I --> K
  K --> L[Host Fluent Bit pipeline]
  L --> M[Elasticsearch indexes]
  M --> N[Authorized search use cases]
```

Application, REST, GraphQL and outbound capture are separate features. No Redis is required for direct transport; no Elasticsearch is required for shipping; no Fluent Bit is required for a telemetry-only bridge. The host owns authentication, sink configuration, indexing and retention. The global module registers its own configuration provider; use the public forRoot options rather than relying on legacy internal keys.

## 2. Configuration semantics and defaults

serviceName and environment are required nonempty strings. Supplying a modern option group (requestLogger, applicationLogger, telemetry, transport, masking or explicit sink/search enable switches) enables modern opt-in defaults. In legacy configuration request capture, body and context can be enabled by default; do not use that mode inadvertently in new production apps.

In modern mode requestLogger.enabled is the master switch and rest/graphql/outbound must be explicitly enabled. requestBody, responseBody and includeContext are false unless explicitly enabled. The factory nulls disabled fields. ApplicationLogger has its own enabled flag and minimum level. Shipping is enabled by a supplied fluentBit object unless enabled=false, search similarly by elasticsearch. The default transport when unspecified is bullmq; shipping with it requires Redis configuration. Use direct explicitly for the minimal HTTP sender.

Required URLs/prefixes and numeric limits are checked at module registration. Valid prefixes begin with lowercase ASCII letter or digit and use lowercase letters, digits, dot, underscore and hyphen; surrounding slashes are removed when deriving the search pattern. The prefix-* pattern does not include unrelated indexes. Ship prefix and search prefix may differ when infrastructure routes accordingly.

## 3. Request correlation and capture

RequestContextMiddleware chooses a safe incoming x-request-id first, then x-correlation-id, otherwise generates a UUID. The input must match the middleware's allowed characters and length 1–128 after trimming. The response carries x-request-id. This is diagnostic identity, not proof of authorization. The context stores request reference, start time, correlation ID and optional span. Enrichment happens later because guards may populate request user/platform after middleware runs.

The normal REST interceptor emits one record; the finish fallback handles eligible requests that do not reach the interceptor. markRequestLogged prevents duplicate fallback emission. Default exclusions are /swagger, /queues and /graphql; additional prefixes are matched with startsWith. Exclude custom GraphQL endpoints too. GraphQL uses createRequestLogPlugin, registered explicitly in Apollo, and skips IntrospectionQuery. Enable its capture flag. Incremental response behavior, custom interceptors and streaming should be tested in the host.

CoreLogger.log is explicitly called by the outbound client. It builds a CORE event with a distinct requestId and inherited inbound correlationId; background work without inbound context uses its own requestId as correlation root. It does not patch fetch/Axios or automatically propagate headers.

## 4. Record fields and severity

| Group | Fields and meaning |
|---|---|
| identity | timestamp, service, env, requestId (hop), correlationId (request chain), traceId, optional spanId |
| classification | kind REST/GRAPH/CORE/APP/OPERATIONAL; stream inbound/outbound/internal; level debug/info/warn/error |
| http | method, sanitized url, operation, status, durationMs, requestBody, responseBody, error |
| context | client (IP/forwarding/agent), auth (decoded claims/fingerprint), platform (optional product/chain metadata) |
| core | app and operationType for an outbound call |
| application | optional messageFingerprint or outcome |

Factory severity: any supplied error or HTTP status >=500 produces error; otherwise status >=400 produces warn; otherwise info. Application logger chooses level explicitly and emits a fingerprint for text (non-string values are reduced to a type marker) rather than raw strings or stacks. Operational events are restricted to code-owned event names matching the implementation's lower-case letters, underscores and dots rule. Outcomes started/ok/error/unknown are typed; duration is normalized. These records are diagnostic, not legal/audit evidence.

traceId is the valid active OTel span's trace ID when tracing is enabled and a span is available; otherwise it equals correlationId. spanId is optional. Configure the Exception trace resolver with the request correlation ID; searching by correlationId remains useful when the OTel trace ID differs.

## 5. Privacy and bounded snapshots

The sanitizer detaches values before serialization, masks known secret keys and text, omits binary values and accessors and avoids traversal of unsupported object shapes. Snapshot limits include maximum encoded body 32768 bytes, traversal budget 28000, 1024 nodes, 100 object keys, 100 array items, depth 10 and per-string length 4096. The outer body masker also honors the configured maxBodyBytes. Increasing the configured limit does not remove all inner sanitizer bounds.

Known credentials (password/token/secret/authorization/cookie/API key and similar names), known bearer/JWT patterns, configured extra keys and sensitive query parameters are redacted. sanitizeUrl bounds URL text and masks query credentials; arbitrary path segments can still expose private identifiers. Diagnostic free text is bounded and pattern-redacted, not guaranteed free of all personal data. Use host-specific redaction and default-off body/context capture.

JWT claims are decoded for diagnostics, not signature verified. The token fingerprint is a truncated hash, not the token itself. IP/forwarding fields may be influenced by headers; configure trusted proxies and never authorize based on logs. Avoid passing raw log records directly to LogShipper as a substitute for masking through the factory.

## 6. Delivery internals

### Direct delivery

DirectLogDelivery is internal (not a package-root public export). It has a bounded pending array (default 512), a single active sender, batches up to 64 and no polling timer. It begins a drain when a record arrives. On overflow, close or failed send it drops records. Warnings are throttled to around one per 30 seconds; drop count accumulates. There is no retry of failed direct batches. The pending bound excludes a batch already in flight.

On application shutdown it stops accepting records, races the active drain against 3500 ms and clears pending records afterward. This is best-effort graceful delivery, not a guarantee of persistence. Enable Nest shutdown hooks and test real process termination.

### BullMQ delivery

LogShipper first calls the telemetry bridge, then checks whether shipping is enabled. If direct delivery is absent and a queue exists, it enqueues API_LOG_JOB with the record. Queue settings: 3 attempts, exponential backoff starting at 1000 ms, removeOnComplete=true, retain up to 1000 failed jobs. Queue add failure is caught and warned. The consumer passes queued records to the HTTP sink. This is not a durable business outbox, even though Redis queueing can improve diagnostic reliability. Use a valid hash-tagged prefix and test actual Redis Cluster behavior separately.

The FluentBitLogSink joins configured URL and prefix, sends an array as application/json, accepts 2xx, disables redirects, uses reusable HTTP(S) agents and default timeout 2000 ms. It destroys agents on application shutdown. The host must configure TLS, restricted ingress, routing and an appropriate HTTP input.

## 7. OpenTelemetry bridge

The package does not instantiate a tracer/meter/log SDK. telemetry.enabled gates the bridge; tracing finds an active valid span or request-context span, metrics increments nest-infra.logger.records and records nest-infra.logger.duration (ms) except for APP duration. Attributes include service, log kind and level. The metadata-only logger uses the supplied provider or global provider; it includes request/correlation/trace IDs, optional span ID, status, duration, fingerprint and outcome. No request or response body is included by this telemetry bridge. Provider exceptions are caught. Initialize the host SDK early and avoid overlapping logging exporters.

## 8. Elasticsearch search internals

SearchLogsUseCase uses an independent read-only workflow: criteria resolution followed by search gateway. No app DB/outbox is used. GetLogEntryUseCase reads the detail by ID. Elasticsearch client/mapping resolution is enabled only with search configuration. The gateway discovers available field mappings and builds compatible clauses rather than assuming one exact index mapping.

The search range uses indexed @timestamp, not necessarily event timestamp. Bounds are inclusive (gte/lte); default to is now, default from is one day earlier (limited by maxRangeDays), or the whole allowed range for trace/request/correlation ID searches. Default maxResults 100 and maxRangeDays 31. Provided filters are AND-combined. Exact filters differ from path phrase and full-text search; analyzed fields do not guarantee arbitrary substring matching. Use returned pagination.from/to/limit and unchanged filters on the next request. Cursor is an opaque representation of previous sort values, not a security token. Sort newest first by indexed timestamp and requestId tie-breaker. Do not assume snapshot isolation across changing Elasticsearch indexes.

GraphQL factory requires a guard class with canActivate and a validation decorator function; these checks do not prove that the provided implementations enforce authorization or validation. Register the returned resolver as a provider. The supplied prefix changes the query names; GraphQL type names are defined in the package DTO decorators (some legacy names remain), not dynamically prefixed. Inspect actual generated schema. Direct use cases do not run GraphQL DTO validation automatically; validate all direct input at the host boundary.

## 9. Log search error catalog

| devKey | HTTP | Meaning |
|---|---:|---|
| LOG_1001 | 404 | Entry not found. |
| LOG_1002 | 502 | Elasticsearch error response. |
| LOG_1004 | 503 | Search not configured / invalid index pattern. |
| LOG_1005 | 503 | Elasticsearch unreachable. |
| LOG_1006 | 504 | Client timeout. |
| LOG_1007 | 502 | Invalid search result shape. |
| LOG_1008 | 400 | from after to. |
| LOG_1009 | 400 | Range exceeds configured maximum. |
| LOG_1010 | 400 | Invalid/out-of-bounds limit. |
| LOG_1011 | 400 | Invalid cursor. |
| LOG_1012 | 400 | Invalid from date. |
| LOG_1013 | 400 | Invalid to date. |
| LOG_1014 | 504 | Elasticsearch search timed out. |
| LOG_1015 | 500 | Missing resolved criteria. |
| LOG_1016 | 500 | Missing search result. |
| LOG_1017 | 500 | Missing entry detail. |
| LOG_1018 | 502 | More results but missing sort values. |
| LOG_1019 | 502 | Unreadable/non-Elasticsearch response. |

Input DTO validation uses VLD_LOG_1001 through VLD_LOG_1055, each a distinct rule, HTTP 400 through LogSearchValidationException. See the [complete error-code enums and maps](API-Search-and-Errors) and [GraphQL input reference](API-GraphQL-Search). Do not expose raw upstream error bodies or private log detail to unauthorized callers.

[API index](API-Index) · [Records and delivery](API-Records-and-Delivery) · [Masking](API-Masking)
