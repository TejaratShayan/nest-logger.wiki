# Install and choose features

```bash
npm install @nest-infra/logger@0.2.2 @nest-infra/exception@0.1.1 @nest-infra/workflow@0.1.1
```

Use Node.js >=24.21.0 <25, NestJS 12, Express 5, reflect-metadata and RxJS. The package includes Nest GraphQL/Apollo, BullMQ/ioredis, Elasticsearch client and OpenTelemetry API dependencies. No service is deployed automatically. Redis is required only for BullMQ shipping; Fluent Bit for HTTP log shipping; Elasticsearch for searching. A host OpenTelemetry SDK/provider is needed to export telemetry.

```text
HTTP request / Apollo operation / explicit CoreLogger / application event
  -> request context and record factory -> masking -> LogShipper
  -> direct bounded sender OR BullMQ/Redis -> Fluent Bit HTTP input
  -> configured Elasticsearch indexes (external deployment)
  -> authorized SearchLogsUseCase / GetLogEntryUseCase
  -> optional host OpenTelemetry metrics/log bridge
```

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
