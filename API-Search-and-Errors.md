# Search and Errors | API reference

Log search inputs/results, criteria, filters, cursors, use cases, errors and Elasticsearch gateway.

**Source version:** `@nest-infra/logger@0.2.2`. 36 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## Symbols

- [buildLogIndexPattern](#buildlogindexpattern) (function)
- [decodeLogSearchCursor](#decodelogsearchcursor) (function)
- [ElasticsearchLogConnection](#elasticsearchlogconnection) (class)
- [ElasticsearchLogSearchGateway](#elasticsearchlogsearchgateway) (class)
- [encodeLogSearchCursor](#encodelogsearchcursor) (function)
- [GetLogEntryInput](#getlogentryinput) (interface)
- [GetLogEntryResult](#getlogentryresult) (type)
- [GetLogEntryState](#getlogentrystate) (interface)
- [GetLogEntryUseCase](#getlogentryusecase) (class)
- [ILogSearchGateway](#ilogsearchgateway) (interface)
- [LOG_SEARCH_GATEWAY](#log_search_gateway) (constant)
- [LogEntryAuth](#logentryauth) (interface)
- [LogEntryClient](#logentryclient) (interface)
- [LogEntryCore](#logentrycore) (interface)
- [LogEntryDetail](#logentrydetail) (interface)
- [LogEntryPlatform](#logentryplatform) (interface)
- [LogEntrySummary](#logentrysummary) (interface)
- [LogHttpMethodFilter](#loghttpmethodfilter) (enum)
- [LogKindFilter](#logkindfilter) (enum)
- [LogLevelFilter](#loglevelfilter) (enum)
- [LogSearchCriteria](#logsearchcriteria) (interface)
- [LogSearchErrorCode](#logsearcherrorcode) (enum)
- [LogSearchErrorCodeMap](#logsearcherrorcodemap) (constant)
- [LogSearchException](#logsearchexception) (class)
- [LogSearchFilters](#logsearchfilters) (interface)
- [LogSearchPage](#logsearchpage) (interface)
- [LogSearchResult](#logsearchresult) (interface)
- [LogSearchValidationErrorCode](#logsearchvalidationerrorcode) (enum)
- [LogSearchValidationErrorCodeMap](#logsearchvalidationerrorcodemap) (constant)
- [LogSearchValidationException](#logsearchvalidationexception) (class)
- [LogSortValue](#logsortvalue) (type)
- [LogStreamFilter](#logstreamfilter) (enum)
- [SearchLogsInput](#searchlogsinput) (interface)
- [SearchLogsResult](#searchlogsresult) (interface)
- [SearchLogsState](#searchlogsstate) (interface)
- [SearchLogsUseCase](#searchlogsusecase) (class)

## buildLogIndexPattern

Validates the prefix and returns prefix-* or null. Rejects patterns that widen the search across arbitrary indexes.

```ts
export declare function buildLogIndexPattern(fluentPrefix: string): string | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/infrastructure/elasticsearch/log-index-pattern.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## decodeLogSearchCursor

Validates and decodes a cursor; invalid cursors return null. Not an authentication or authorization token.

```ts
export declare function decodeLogSearchCursor(cursor: string): LogSortValue[] | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-cursor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ElasticsearchLogConnection

Manages the configured read-side client and lifecycle. No client when search is disabled.

```ts
export declare class ElasticsearchLogConnection implements OnModuleDestroy {
    readonly client: Client | null;
    readonly indexPattern: string | null;
    readonly timeoutMs: number;
    constructor(config: ConfigService);
    onModuleDestroy(): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/infrastructure/elasticsearch/elasticsearch-log-connection.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ElasticsearchLogSearchGateway

Implements log search and detail reads using Elasticsearch mapping discovery and query construction.

```ts
export declare class ElasticsearchLogSearchGateway implements ILogSearchGateway {
    constructor(connection: ElasticsearchLogConnection, fields: LogFieldResolver, config: ConfigService);
    search(criteria: LogSearchCriteria): Promise<LogSearchResult>;
    findById(id: string): Promise<LogEntryDetail | null>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/infrastructure/elasticsearch/elasticsearch-log-search.gateway.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## encodeLogSearchCursor

Encodes the previous page sort values into an opaque cursor.

```ts
export declare function encodeLogSearchCursor(sort: LogSortValue[]): string;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-cursor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## GetLogEntryInput

Input contract for the corresponding operation. The declaration specifies required fields and value types.

```ts
export interface GetLogEntryInput {
    id: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/get-log-entry/get-log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## GetLogEntryResult

Result contract returned by the corresponding operation.

```ts
export type GetLogEntryResult = LogEntryDetail;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/get-log-entry/get-log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## GetLogEntryState

TypeScript contract used by get-log-entry.types. Import as a type when no runtime value is needed.

```ts
export interface GetLogEntryState {
    entry?: LogEntryDetail;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/get-log-entry/get-log-entry.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## GetLogEntryUseCase

Fetches a record detail by document ID through the configured gateway. Authorize the caller before invoking it.

```ts
export declare class GetLogEntryUseCase extends AbstractUseCase<GetLogEntryInput, GetLogEntryResult> {
    constructor(compiler: WorkflowCompiler, executor: WorkflowExecutor);
    execute(input: GetLogEntryInput): Promise<GetLogEntryResult>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/get-log-entry/get-log-entry.usecase.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ILogSearchGateway

TypeScript contract used by log-search.gateway. Import as a type when no runtime value is needed.

```ts
export interface ILogSearchGateway {
    search(criteria: LogSearchCriteria): Promise<LogSearchResult>;
    findById(id: string): Promise<LogEntryDetail | null>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/ports/log-search.gateway.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LOG_SEARCH_GATEWAY

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const LOG_SEARCH_GATEWAY = "LogSearchGateway";
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/ports/log-search.gateway.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryAuth

TypeScript contract used by log-entry. Import as a type when no runtime value is needed.

```ts
export interface LogEntryAuth {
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

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-entry.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryClient

TypeScript contract used by log-entry. Import as a type when no runtime value is needed.

```ts
export interface LogEntryClient {
    ip: string | null;
    forwardedFor: string | null;
    userAgent: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-entry.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryCore

TypeScript contract used by log-entry. Import as a type when no runtime value is needed.

```ts
export interface LogEntryCore {
    app: string | null;
    operationType: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-entry.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryDetail

TypeScript contract used by log-entry. Import as a type when no runtime value is needed.

```ts
export interface LogEntryDetail extends LogEntrySummary {
    requestBody: unknown;
    responseBody: unknown;
    client: LogEntryClient | null;
    auth: LogEntryAuth | null;
    platform: LogEntryPlatform | null;
    core: LogEntryCore | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-entry.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntryPlatform

TypeScript contract used by log-entry. Import as a type when no runtime value is needed.

```ts
export interface LogEntryPlatform {
    productId: string | null;
    productSlug: string | null;
    chainId: string | null;
    chainSlug: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-entry.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEntrySummary

TypeScript contract used by log-entry. Import as a type when no runtime value is needed.

```ts
export interface LogEntrySummary {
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

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-entry.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogHttpMethodFilter

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum LogHttpMethodFilter {
    GET = "GET",
    POST = "POST",
    PUT = "PUT",
    PATCH = "PATCH",
    DELETE = "DELETE",
    HEAD = "HEAD",
    OPTIONS = "OPTIONS",
    GRAPHQL = "GRAPHQL"
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-criteria.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogKindFilter

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum LogKindFilter {
    REST = "REST",
    GRAPH = "GRAPH",
    CORE = "CORE",
    APP = "APP",
    OPERATIONAL = "OPERATIONAL"
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-criteria.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogLevelFilter

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum LogLevelFilter {
    INFO = "info",
    DEBUG = "debug",
    WARN = "warn",
    ERROR = "error"
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-criteria.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchCriteria

TypeScript contract used by log-search-criteria. Import as a type when no runtime value is needed.

```ts
export interface LogSearchCriteria {
    filters: LogSearchFilters;
    from: Date;
    to: Date;
    limit: number;
    after: LogSortValue[] | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-criteria.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchErrorCode

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum LogSearchErrorCode {
    LOG_1001 = "LOG_1001",
    LOG_1002 = "LOG_1002",
    LOG_1004 = "LOG_1004",
    LOG_1005 = "LOG_1005",
    LOG_1006 = "LOG_1006",
    LOG_1007 = "LOG_1007",
    LOG_1008 = "LOG_1008",
    LOG_1009 = "LOG_1009",
    LOG_1010 = "LOG_1010",
    LOG_1011 = "LOG_1011",
    LOG_1012 = "LOG_1012",
    LOG_1013 = "LOG_1013",
    LOG_1014 = "LOG_1014",
    LOG_1015 = "LOG_1015",
    LOG_1016 = "LOG_1016",
    LOG_1017 = "LOG_1017",
    LOG_1018 = "LOG_1018",
    LOG_1019 = "LOG_1019"
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/enums/log-search-error-code.enum.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchErrorCodeMap

Export from log-search-error-code.enum. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare const LogSearchErrorCodeMap: Record<LogSearchErrorCode, {
    message: string;
    status: HttpStatus;
}>;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/enums/log-search-error-code.enum.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchException

Structured log search failure keyed by LogSearchErrorCode.

```ts
export declare class LogSearchException extends NestInfraBaseException {
    constructor(args: {
        devKey: LogSearchErrorCode;
        message?: string;
        data?: object;
    });
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/exceptions/log-search.exception.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchFilters

TypeScript contract used by log-search-criteria. Import as a type when no runtime value is needed.

```ts
export interface LogSearchFilters {
    traceId?: string;
    requestId?: string;
    correlationId?: string;
    service?: string;
    environment?: string;
    level?: LogLevelFilter;
    kind?: LogKindFilter;
    stream?: LogStreamFilter;
    method?: LogHttpMethodFilter;
    path?: string;
    statusCode?: number;
    operation?: string;
    coreApp?: string;
    username?: string;
    productSlug?: string;
    chainSlug?: string;
    message?: string;
    search?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-criteria.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchPage

Result contract returned by the corresponding operation.

```ts
export interface LogSearchPage {
    items: LogEntrySummary[];
    hasMore: boolean;
    nextCursor: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-criteria.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchResult

Result contract returned by the corresponding operation.

```ts
export interface LogSearchResult {
    items: LogEntrySummary[];
    nextSort: LogSortValue[] | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/ports/log-search.gateway.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchValidationErrorCode

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum LogSearchValidationErrorCode {
    VLD_LOG_1001 = "VLD_LOG_1001",
    VLD_LOG_1002 = "VLD_LOG_1002",
    VLD_LOG_1003 = "VLD_LOG_1003",
    VLD_LOG_1004 = "VLD_LOG_1004",
    VLD_LOG_1005 = "VLD_LOG_1005",
    VLD_LOG_1006 = "VLD_LOG_1006",
    VLD_LOG_1007 = "VLD_LOG_1007",
    VLD_LOG_1008 = "VLD_LOG_1008",
    VLD_LOG_1009 = "VLD_LOG_1009",
    VLD_LOG_1010 = "VLD_LOG_1010",
    VLD_LOG_1011 = "VLD_LOG_1011",
    VLD_LOG_1012 = "VLD_LOG_1012",
    VLD_LOG_1013 = "VLD_LOG_1013",
    VLD_LOG_1014 = "VLD_LOG_1014",
    VLD_LOG_1015 = "VLD_LOG_1015",
    VLD_LOG_1016 = "VLD_LOG_1016",
    VLD_LOG_1017 = "VLD_LOG_1017",
    VLD_LOG_1018 = "VLD_LOG_1018",
    VLD_LOG_1019 = "VLD_LOG_1019",
    VLD_LOG_1020 = "VLD_LOG_1020",
    VLD_LOG_1021 = "VLD_LOG_1021",
    VLD_LOG_1022 = "VLD_LOG_1022",
    VLD_LOG_1023 = "VLD_LOG_1023",
    VLD_LOG_1024 = "VLD_LOG_1024",
    VLD_LOG_1025 = "VLD_LOG_1025",
    VLD_LOG_1026 = "VLD_LOG_1026",
    VLD_LOG_1027 = "VLD_LOG_1027",
    VLD_LOG_1028 = "VLD_LOG_1028",
    VLD_LOG_1029 = "VLD_LOG_1029",
    VLD_LOG_1030 = "VLD_LOG_1030",
    VLD_LOG_1031 = "VLD_LOG_1031",
    VLD_LOG_1032 = "VLD_LOG_1032",
    VLD_LOG_1033 = "VLD_LOG_1033",
    VLD_LOG_1034 = "VLD_LOG_1034",
    VLD_LOG_1035 = "VLD_LOG_1035",
    VLD_LOG_1036 = "VLD_LOG_1036",
    VLD_LOG_1037 = "VLD_LOG_1037",
    VLD_LOG_1038 = "VLD_LOG_1038",
    VLD_LOG_1039 = "VLD_LOG_1039",
    VLD_LOG_1040 = "VLD_LOG_1040",
    VLD_LOG_1041 = "VLD_LOG_1041",
    VLD_LOG_1042 = "VLD_LOG_1042",
    VLD_LOG_1043 = "VLD_LOG_1043",
    VLD_LOG_1044 = "VLD_LOG_1044",
    VLD_LOG_1045 = "VLD_LOG_1045",
    VLD_LOG_1046 = "VLD_LOG_1046",
    VLD_LOG_1047 = "VLD_LOG_1047",
    VLD_LOG_1048 = "VLD_LOG_1048",
    VLD_LOG_1049 = "VLD_LOG_1049",
    VLD_LOG_1050 = "VLD_LOG_1050",
    VLD_LOG_1051 = "VLD_LOG_1051",
    VLD_LOG_1052 = "VLD_LOG_1052",
    VLD_LOG_1053 = "VLD_LOG_1053",
    VLD_LOG_1054 = "VLD_LOG_1054",
    VLD_LOG_1055 = "VLD_LOG_1055"
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/enums/log-search-error-code.enum.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchValidationErrorCodeMap

Export from log-search-error-code.enum. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare const LogSearchValidationErrorCodeMap: Record<LogSearchValidationErrorCode, {
    message: string;
}>;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/enums/log-search-error-code.enum.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSearchValidationException

Structured validation failure for the log query input.

```ts
export declare class LogSearchValidationException extends NestInfraBaseException {
    constructor(args: {
        message: string;
        devKey: LogSearchValidationErrorCode;
        propertyKey: string;
    });
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/exceptions/log-search-validation.exception.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogSortValue

TypeScript contract used by log-search-criteria. Import as a type when no runtime value is needed.

```ts
export type LogSortValue = string | number | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-criteria.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogStreamFilter

Named values used by the package contract. Use the declared members rather than inventing strings.

```ts
export declare enum LogStreamFilter {
    INBOUND = "inbound",
    OUTBOUND = "outbound",
    INTERNAL = "internal"
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/domain/log-search-criteria.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## SearchLogsInput

Input contract for the corresponding operation. The declaration specifies required fields and value types.

```ts
export interface SearchLogsInput {
    filters: LogSearchFilters;
    from?: string;
    to?: string;
    limit?: number;
    cursor?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/search-logs/search-logs.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## SearchLogsResult

Result contract returned by the corresponding operation.

```ts
export interface SearchLogsResult {
    items: LogEntrySummary[];
    pagination: {
        hasMore: boolean;
        nextCursor: string | null;
        limit: number;
        from: string;
        to: string;
    };
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/search-logs/search-logs.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## SearchLogsState

TypeScript contract used by search-logs.types. Import as a type when no runtime value is needed.

```ts
export interface SearchLogsState {
    criteria?: LogSearchCriteria;
    page?: LogSearchPage;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/search-logs/search-logs.types.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## SearchLogsUseCase

Validates/defaults search criteria and retrieves a bounded page via the search gateway without application database transactions.

```ts
export declare class SearchLogsUseCase extends AbstractUseCase<SearchLogsInput, SearchLogsResult> {
    constructor(compiler: WorkflowCompiler, executor: WorkflowExecutor);
    execute(input: SearchLogsInput): Promise<SearchLogsResult>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-search/application/search-logs/search-logs.usecase.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
