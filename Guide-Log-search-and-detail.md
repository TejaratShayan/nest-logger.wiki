# Log search and detail

Enable Elasticsearch in the existing forRoot options:

```ts
elasticsearch: {
  enabled: true,
  url: process.env.ELASTICSEARCH_URL!,
  username: process.env.ELASTICSEARCH_USERNAME,
  password: process.env.ELASTICSEARCH_PASSWORD,
  indexPrefix: 'documents_logs',
  maxResults: 100,
  maxRangeDays: 31,
  timeoutMs: 5000,
},
```

Use a least-privilege read-only account. The application must enforce authorization before executing search or reading details. The module exports no public log route. The search workflows run independently of the app database with forbidden transaction/outbox adapters.

```ts
import { Injectable } from '@nestjs/common';
import {
  SearchLogsUseCase, GetLogEntryUseCase, LogLevelFilter,
} from '@nest-infra/logger';

@Injectable()
export class LogReader {
  constructor(
    private readonly searchLogs: SearchLogsUseCase,
    private readonly getLogEntry: GetLogEntryUseCase,
  ) {}

  async errors() {
    // Invoke only after authorization.
    const filters = { level: LogLevelFilter.ERROR, service: 'documents-api' };
    const first = await this.searchLogs.execute({ filters, limit: 20 });
    const next = first.pagination.nextCursor
      ? await this.searchLogs.execute({
          filters, limit: first.pagination.limit,
          from: first.pagination.from, to: first.pagination.to,
          cursor: first.pagination.nextCursor,
        })
      : null;
    return { first, next };
  }

  detail(id: string) {
    return this.getLogEntry.execute({ id });
  }
}
```

Search input includes filters, optional ISO-8601 from/to, limit and cursor. The response includes items and pagination {hasMore,nextCursor,limit,from,to}. Use the exact returned window and unchanged filters for subsequent pages; do not generate or modify cursor strings.

| Search behavior | Contract |
|---|---|
| Default to | Now. |
| Default from | to minus 24 hours (bounded by maxRangeDays); full allowed window for traceId/requestId/correlationId. |
| Bounds | from <= to; inclusive range, at most maxRangeDays. |
| Limit | Positive integer <= maxResults. |
| Sort | Newest indexed timestamp first, with requestId tie-breaker. |
| Exact filters | traceId, requestId, correlationId, service, environment, level, kind, stream, method, statusCode, operation, coreApp, username, productSlug, chainSlug. |
| Text | path phrase inside URL; message full text; search full text across error, URL and operation. Not a guaranteed substring search. |
| Error codes | LOG_1008 reversed dates; LOG_1009 range; LOG_1010 limit; LOG_1011 cursor; LOG_1012/1013 invalid dates. |

Kinds include REST, GRAPH, CORE, APP, OPERATIONAL. Streams inbound/outbound/internal; levels info/debug/warn/error. Search and detail return masked bodies. Keep the index mappings compatible with the record schema and check retention.

### GraphQL queries

The factory returns a class; register it as a provider in your consumer's GraphQL module. This is a wiring fragment: PrivilegedLogReaderGuard and ValidateGraphqlInput are application-owned, not package exports.

```ts
import {
  createLogSearchResolver, LogSearchValidationException,
} from '@nest-infra/logger';

const LogResolver = createLogSearchResolver({
  prefix: 'documents',
  guard: PrivilegedLogReaderGuard,
  validation: ValidateGraphqlInput(LogSearchValidationException),
  // authorizationMetadata: Roles({ roles: [...] }),
});
// Include LogResolver and any required guard providers in your module.
```

This creates documents_searchLogs and documents_logEntry, with package DTOs and GraphQL types. Test actual schema, guard enforcement and input validation. The validation decorator must reject invalid inputs; passing a no-op decorator is not adequate. GraphQL schema snapshots/clients using previous type names may require migration.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
