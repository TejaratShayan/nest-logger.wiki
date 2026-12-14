# GraphQL Search | API reference

Guarded resolver factory, GraphQL input/output types and validation bounds.

**Source version:** `@nest-infra/logger@0.2.2`. 22 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## Symbols

- [createLogSearchResolver](#createlogsearchresolver) (function)
- [GetLogEntryInputDto](#getlogentryinputdto) (class)
- [LOG_DOCUMENT_ID_PATTERN](#log_document_id_pattern) (constant)
- [LOG_ID_VALUE_PATTERN](#log_id_value_pattern) (constant)
- [LOG_NAME_PATTERN](#log_name_pattern) (constant)
- [LogEntryAuthType](#logentryauthtype) (class)
- [LogEntryClientType](#logentryclienttype) (class)
- [LogEntryCoreType](#logentrycoretype) (class)
- [LogEntryPlatformType](#logentryplatformtype) (class)
- [LogEntrySummaryType](#logentrysummarytype) (class)
- [LogEntryType](#logentrytype) (class)
- [LogSearchPageType](#logsearchpagetype) (class)
- [LogSearchPaginationType](#logsearchpaginationtype) (class)
- [LogSearchResolverOptions](#logsearchresolveroptions) (interface)
- [MAX_LOG_CURSOR_LENGTH](#max_log_cursor_length) (constant)
- [MAX_LOG_ID_LENGTH](#max_log_id_length) (constant)
- [MAX_LOG_NAME_LENGTH](#max_log_name_length) (constant)
- [MAX_LOG_PATH_LENGTH](#max_log_path_length) (constant)
- [MAX_LOG_TEXT_LENGTH](#max_log_text_length) (constant)
- [NOT_BLANK_PATTERN](#not_blank_pattern) (constant)
- [SearchLogsInputDto](#searchlogsinputdto) (class)
- [toSearchLogsInput](#tosearchlogsinput) (function)

## createLogSearchResolver

Creates a GraphQL resolver class with an explicit privileged guard and validation decorator. Register the returned class as a provider.

```ts
export declare function createLogSearchResolver(options: LogSearchResolverOptions): Type<unknown>;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/presentation/resolvers/log-search.resolver.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## GetLogEntryInputDto

GraphQL input class with field validation metadata. Requires the host to enable validation.

```ts
export declare class GetLogEntryInputDto {
    id: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/get-log-entry.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LOG_DOCUMENT_ID_PATTERN

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const LOG_DOCUMENT_ID_PATTERN: RegExp;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/get-log-entry.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LOG_ID_VALUE_PATTERN

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const LOG_ID_VALUE_PATTERN: RegExp;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LOG_NAME_PATTERN

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const LOG_NAME_PATTERN: RegExp;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryAuthType

GraphQL output type describing the returned data; not a database model.

```ts
export declare class LogEntryAuthType {
    present: boolean | null;
    scheme: string | null;
    subject: string | null;
    username: string | null;
    clientId: string | null;
    issuer: string | null;
    roles: string[];
    issuedAt: string | null;
    expiresAt: string | null;
    tokenFingerprint: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/response/log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryClientType

GraphQL output type describing the returned data; not a database model.

```ts
export declare class LogEntryClientType {
    ip: string | null;
    forwardedFor: string | null;
    userAgent: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/response/log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryCoreType

GraphQL output type describing the returned data; not a database model.

```ts
export declare class LogEntryCoreType {
    app: string | null;
    operationType: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/response/log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryPlatformType

GraphQL output type describing the returned data; not a database model.

```ts
export declare class LogEntryPlatformType {
    productId: string | null;
    productSlug: string | null;
    chainId: string | null;
    chainSlug: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/response/log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntrySummaryType

GraphQL output type describing the returned data; not a database model.

```ts
export declare class LogEntrySummaryType {
    id: string;
    timestamp: string | null;
    indexedAt: string | null;
    level: string | null;
    service: string | null;
    environment: string | null;
    kind: string | null;
    stream: string | null;
    traceId: string | null;
    spanId?: string | null;
    messageFingerprint?: string | null;
    outcome?: string | null;
    requestId: string | null;
    correlationId: string | null;
    method: string | null;
    path: string | null;
    operation: string | null;
    statusCode: number | null;
    durationMs: number | null;
    message: string | null;
    coreApp: string | null;
    username: string | null;
    productSlug: string | null;
    chainSlug: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/response/log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryType

GraphQL output type describing the returned data; not a database model.

```ts
export declare class LogEntryType extends LogEntrySummaryType {
    requestBody: unknown;
    responseBody: unknown;
    client: LogEntryClientType | null;
    auth: LogEntryAuthType | null;
    platform: LogEntryPlatformType | null;
    core: LogEntryCoreType | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/response/log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchPageType

GraphQL output type describing the returned data; not a database model.

```ts
export declare class LogSearchPageType {
    items: LogEntrySummaryType[];
    pagination: LogSearchPaginationType;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/response/log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchPaginationType

GraphQL output type describing the returned data; not a database model.

```ts
export declare class LogSearchPaginationType {
    hasMore: boolean;
    nextCursor: string | null;
    limit: number;
    from: string;
    to: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/response/log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchResolverOptions

Configuration contract for LogSearchResolver. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface LogSearchResolverOptions {
    prefix: string;
    guard: Type<CanActivate>;
    validation: ClassDecorator;
    authorizationMetadata?: ClassDecorator;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/presentation/resolvers/log-search.resolver.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## MAX_LOG_CURSOR_LENGTH

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const MAX_LOG_CURSOR_LENGTH = 512;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## MAX_LOG_ID_LENGTH

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const MAX_LOG_ID_LENGTH = 128;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## MAX_LOG_NAME_LENGTH

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const MAX_LOG_NAME_LENGTH = 64;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## MAX_LOG_PATH_LENGTH

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const MAX_LOG_PATH_LENGTH = 512;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## MAX_LOG_TEXT_LENGTH

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const MAX_LOG_TEXT_LENGTH = 200;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## NOT_BLANK_PATTERN

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const NOT_BLANK_PATTERN: RegExp;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## SearchLogsInputDto

GraphQL input class with field validation metadata. Requires the host to enable validation.

```ts
export declare class SearchLogsInputDto {
    traceId?: string | null;
    requestId?: string | null;
    correlationId?: string | null;
    service?: string | null;
    environment?: string | null;
    level?: LogLevelFilter | null;
    kind?: LogKindFilter | null;
    stream?: LogStreamFilter | null;
    method?: LogHttpMethodFilter | null;
    path?: string | null;
    statusCode?: number | null;
    operation?: string | null;
    coreApp?: string | null;
    username?: string | null;
    productSlug?: string | null;
    chainSlug?: string | null;
    message?: string | null;
    search?: string | null;
    from?: string | null;
    to?: string | null;
    limit?: number | null;
    cursor?: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/dto/request/search-logs.input.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## toSearchLogsInput

Maps GraphQL DTO input to the application search input, including filters and pagination.

```ts
export declare function toSearchLogsInput(input: SearchLogsInputDto | undefined): SearchLogsInput;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/presentation/resolvers/log-search-input.mapper.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
