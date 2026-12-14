# Logger implementation scenarios and acceptance tests

## Scenario A: no external services

Import NestInfraLoggerModule.forRoot with serviceName, environment, requestLogger {enabled:true,rest:true,requestBody:false,responseBody:false,includeContext:false}, transport {type:'direct'} and fluentBit {enabled:false}. Start a local Nest app and call a REST endpoint. Verify x-request-id even though external shipping is disabled. This proves context wiring, not log delivery. The package does not emit a full record to console automatically when no sink/provider exists.

## Scenario B: direct HTTP sink

Use the [REST integration guide](Guide-Minimal-REST-integration-no-Redis) with an actual HTTP receiver or loopback test receiver. Set the sink base URL, a valid prefix, timeoutMs and direct maxPending. Enable request/response capture only for synthetic local test data. Submit a known fake password and verify the receiver gets a JSON array with masked data. Assert no raw secret appears. Test 400, 500, guard rejection, excluded route, valid inbound ID, malformed inbound ID, and a sink HTTP 500 response. Request behavior must not depend on diagnostic delivery. Test queue overflow and shutdown; dropped diagnostic records are expected under failure.

## Scenario C: Redis and BullMQ

Switch transport to bullmq and provide a test Redis endpoint. Exercise the package's [shipping integration test](https://github.com/TejaratShayan/nest-logger/blob/main/shipping.integration.cjs), which starts a disposable Redis container and verifies actual HTTP -> context -> masking -> BullMQ -> HTTP sink. Use a separate queue prefix in each test environment. Test enqueue failure, worker retry, terminal failure retention and recovery. For Redis Cluster, ensure compatible client configuration and hash-tagged prefix; the standalone Redis test does not validate cluster topology.

## Scenario D: Apollo and outbound correlation

Enable graphql and outbound capture. Register createRequestLogPlugin on the actual Apollo driver; keep existing context and plugins. Invoke a named operation and a mocked external request through the host's explicit CoreLogger.log path. Assert one GRAPH record and one CORE record, shared correlationId but different hop requestId where applicable. An introspection operation should not generate an ordinary GRAPH request record. Use your actual GraphQL path exclusion to prevent REST duplicates. Test inline arguments and variables with synthetic credentials; ensure both are redacted when capture is enabled.

## Scenario E: application logging and telemetry

Enable applicationLogger and the desired telemetry flags. Initialize the host's OTel SDK/provider before app startup. Inject NestInfraApplicationLogger into a service, call operational('document.completed','ok',12) and log a synthetic string. Verify the sink receives structured event and fingerprint, not the original application message. Confirm metric and log export through the host provider. With telemetry off, behavior should remain unchanged. Test active-span correlation and independent cron/worker correlation. Never use diagnostic records as the only evidence of a financial or other durable business operation.

## Scenario F: search and pagination

Use a test Elasticsearch index with actual emitted record mappings. Configure a separate read-only credential and allowed prefix. Index synthetic records with both event timestamp and indexed @timestamp; query by time and confirm the search uses indexed time. Configure the host's authorized route or GraphQL factory. Exercise search with no dates, ID filter, explicit from/to, invalid dates, reversed range, over-limit page size and malformed cursor.

```ts
import { Injectable } from '@nestjs/common';
import { SearchLogsUseCase, LogLevelFilter } from '@nest-infra/logger';
@Injectable()
export class AuthorizedLogReader {
  constructor(private readonly search: SearchLogsUseCase) {}
  // Call only after host permission checks and input validation.
  async firstTwoPages() {
    const filters = { service: 'documents-api', level: LogLevelFilter.ERROR };
    const first = await this.search.execute({ filters, limit: 10 });
    if (!first.pagination.nextCursor) return [first];
    const second = await this.search.execute({
      filters,
      from: first.pagination.from,
      to: first.pagination.to,
      limit: first.pagination.limit,
      cursor: first.pagination.nextCursor,
    });
    return [first, second];
  }
}
```

Assert pagination and order across multiple pages with static test records, then test changing indexes separately. Reuse the same filters and returned time window. Verify details are accessible only to authorized readers and that an unknown ID produces LOG_1001. Simulate Elasticsearch timeout, unreachable connection and malformed result. Keep the search service functional when the host application DB is unavailable.

## Scenario G: GraphQL validation and access policy

The DTO validation bounds are 128 characters for identifiers, 64 for names, 200 for free text, 512 for path/cursor, HTTP status 100–599 and positive integer limit. The identifier filter regex begins with a letter/digit; the inbound correlation middleware is slightly more permissive for its first character. Test such boundary values if clients supply IDs. ISO dates and max configured range/limit are checked at workflow level; validate every field at the host boundary.

Register createLogSearchResolver with a real privileged guard and validation decorator; never a permissive placeholder in production. Test unauthenticated, authenticated-but-unprivileged, wrong tenant/service, and authorized requests, including direct service use if it is exposed elsewhere. The package does not implement tenant isolation.

## Operational acceptance matrix

| Check | Expected |
|---|---|
| Body/context disabled | null body/context fields; no unnecessary personal data. |
| Known secret in synthetic JSON/URL | masked; no raw credential in sink. |
| Unrecognized path/free-text PII | host redaction must cover it; package alone is not a guarantee. |
| GraphQL and REST overlap | one intended record per captured operation. |
| Direct overflow / sink failure | diagnostic drops; request succeeds or fails for its own business reason. |
| BullMQ failure | observable retry/failure, no business rollback driven by logger. |
| Trace versus correlation | both fields understood and queried correctly. |
| Search disabled/unreachable | stable configured failure code, no public data exposure. |
| Pagination | same window/filters and opaque cursor, newest indexed records first. |
| Shutdown | bounded drain and client cleanup. |
| Access control | no unauthorized read of search/detail. |

The release has real local HTTP/BullMQ/Redis smoke coverage and package-level tests; real Fluent Bit, Elasticsearch, Redis Cluster and production telemetry/retention require host acceptance testing.

[Home](Home) · [API index](API-Index)
