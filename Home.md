# Logger Wiki

Opt-in request and application logging, correlation, masking, bounded delivery, telemetry and authorized Elasticsearch search.

**Package:** `@nest-infra/logger` · **Documented version:** `0.2.2` · MIT

[npm package](https://www.npmjs.com/package/@nest-infra/logger) · [Source](https://github.com/TejaratShayan/nest-logger) · [Release tag](https://github.com/TejaratShayan/nest-logger/tree/v0.2.2)

## Start here

- [Install and choose features](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Install-and-choose-features)
- [Minimal REST integration (no Redis)](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Minimal-REST-integration-no-Redis)
- [Configuration reference](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Configuration-reference)
- [Delivery modes](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Delivery-modes)
- [Apollo GraphQL integration](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Apollo-GraphQL-integration)
- [Outbound calls](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Outbound-calls)
- [Application events and OpenTelemetry](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Application-events-and-OpenTelemetry)
- [Log search and detail](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Log-search-and-detail)
- [Correlation, masking and privacy](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Correlation-masking-and-privacy)
- [Troubleshooting and verification](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Troubleshooting-and-verification)
- [Development](https://github.com/TejaratShayan/nest-logger/wiki/Guide-Development)

## Architecture and internals

- [Deep dive](https://github.com/TejaratShayan/nest-logger/wiki/Deep-Dive)
- [Implementation scenarios and acceptance tests](https://github.com/TejaratShayan/nest-logger/wiki/Implementation-Scenarios)

## API reference

**116 public exports** (runtime and type-only).

- [Complete alphabetical API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
- [Module and Telemetry (6)](https://github.com/TejaratShayan/nest-logger/wiki/API-Module-and-Telemetry)
- [Request Context (15)](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context)
- [Records and Delivery (20)](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery)
- [Masking (7)](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking)
- [Request and Outbound Logging (10)](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging)
- [Search and Errors (36)](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors)
- [GraphQL Search (22)](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search)

## Related packages

- [exception](https://github.com/TejaratShayan/nest-exception/wiki)
- [workflow](https://github.com/TejaratShayan/nest-workflow/wiki)
- [prisma-generator](https://github.com/TejaratShayan/nest-prisma-generator/wiki)
- [Combined integration guide](https://github.com/TejaratShayan/nest-workflow/blob/main/docs/integration.md)

## Scope

These pages document the actual released contracts and important limitations. Host-specific infrastructure, authorization, persistence, deployment, and integration tests remain the consumer responsibility. API signatures are version-pinned; examples described as fragments require the surrounding application wiring.
