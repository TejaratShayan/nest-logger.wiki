# Request and Outbound Logging | API reference

REST interceptor, GraphQL plugin/parser, request logger and explicit outbound logger.

**Source version:** `@nest-infra/logger@0.2.2`. 10 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## Symbols

- [CoreApiLogEvent](#coreapilogevent) (interface)
- [CoreLogger](#corelogger) (class)
- [CoreOperationType](#coreoperationtype) (type)
- [createRequestLogPlugin](#createrequestlogplugin) (function)
- [GraphqlSelection](#graphqlselection) (type)
- [parseStructuredGraphqlQuery](#parsestructuredgraphqlquery) (function)
- [RequestApiLogEvent](#requestapilogevent) (interface)
- [RequestLogger](#requestlogger) (class)
- [RequestLogInterceptor](#requestloginterceptor) (class)
- [StructuredGraphqlQuery](#structuredgraphqlquery) (interface)

## CoreApiLogEvent

TypeScript contract used by core-api-log.event. Import as a type when no runtime value is needed.

```ts
export interface CoreApiLogEvent {
    requestId: string;
    method: string;
    url: string;
    coreModule: string;
    operationType: CoreOperationType;
    operation?: string;
    requestBody?: unknown;
    responseStatus?: number;
    responseBody?: unknown;
    durationMs: number;
    error?: string;
    timestamp: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/infrastructure/core/logging/core-api-log.event.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## CoreLogger

Explicit outbound event logger. The consumer calls log; does not intercept fetch or Axios automatically.

```ts
export declare class CoreLogger {
    constructor(shipper: LogShipper, factory: ApiLogRecordFactory, config?: ConfigService | undefined);
    log(event: CoreApiLogEvent): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/infrastructure/core/logging/core-logger.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## CoreOperationType

TypeScript contract used by core-api-log.event. Import as a type when no runtime value is needed.

```ts
export type CoreOperationType = 'query' | 'command';
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/infrastructure/core/logging/core-api-log.event.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## createRequestLogPlugin

Apollo plugin factory. Register explicitly in the existing Apollo configuration and enable GraphQL capture.

```ts
export declare function createRequestLogPlugin(requestLogger: RequestLogger): ApolloServerPlugin<GatewayGraphqlContext>;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/request-logger/infrastructure/adapters/graphql/request-log.graphql-plugin.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## GraphqlSelection

TypeScript contract used by graphql-query.parser. Import as a type when no runtime value is needed.

```ts
export type GraphqlSelection = string | Record<string, GraphqlSelection[]>;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/request-logger/infrastructure/adapters/graphql/graphql-query.parser.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## parseStructuredGraphqlQuery

Parses GraphQL source into structured operation/selection data for optional request capture.

```ts
export declare function parseStructuredGraphqlQuery(query: string | undefined): StructuredGraphqlQuery | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/request-logger/infrastructure/adapters/graphql/graphql-query.parser.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## RequestApiLogEvent

TypeScript contract used by request-api-log.event. Import as a type when no runtime value is needed.

```ts
export interface RequestApiLogEvent {
    requestId: string;
    method: string;
    url: string;
    requestType: RequestType;
    operation?: string;
    requestBody?: unknown;
    responseStatus?: number;
    responseBody?: unknown;
    durationMs: number;
    error?: string;
    timestamp: string;
    contentType?: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/request-logger/infrastructure/queue/request-api-log.event.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## RequestLogger

Receives REST/GraphQL events and delegates construction and delivery; exposes capture flags.

```ts
export declare class RequestLogger {
    constructor(shipper: LogShipper, factory: ApiLogRecordFactory, config?: ConfigService | undefined);
    isEnabled(kind: 'REST' | 'GRAPH'): boolean;
    get capturesRequestBody(): boolean;
    get capturesResponseBody(): boolean;
    log(event: RequestApiLogEvent, context: LogEnrichmentContext | null): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/request-logger/application/request-logger.service.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## RequestLogInterceptor

Nest REST interceptor logging request completion; configured automatically only when REST capture is enabled.

```ts
export declare class RequestLogInterceptor implements NestInterceptor {
    constructor(requestLogger: RequestLogger, config?: ConfigService | undefined);
    intercept(context: ExecutionContext, next: CallHandler): Observable<unknown>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/request-logger/infrastructure/adapters/rest/request-log.interceptor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## StructuredGraphqlQuery

TypeScript contract used by graphql-query.parser. Import as a type when no runtime value is needed.

```ts
export interface StructuredGraphqlQuery {
    query: string;
    selected: GraphqlSelection[];
    input: Record<string, unknown>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/request-logger/infrastructure/adapters/graphql/graphql-query.parser.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
