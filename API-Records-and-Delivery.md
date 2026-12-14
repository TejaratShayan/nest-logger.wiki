# Records and Delivery | API reference

Log record contracts, factories, shipping sinks, BullMQ consumer and queue constants.

**Source version:** `@nest-infra/logger@0.2.2`. 20 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## Symbols

- [API_LOG_JOB](#api_log_job) (constant)
- [API_LOG_QUEUE](#api_log_queue) (constant)
- [ApiLogAuth](#apilogauth) (interface)
- [ApiLogClient](#apilogclient) (interface)
- [ApiLogConsumer](#apilogconsumer) (class)
- [ApiLogCore](#apilogcore) (interface)
- [ApiLogHttp](#apiloghttp) (interface)
- [ApiLogInput](#apiloginput) (interface)
- [ApiLogKind](#apilogkind) (type)
- [ApiLogLevel](#apiloglevel) (type)
- [ApiLogPlatform](#apilogplatform) (interface)
- [ApiLogRecord](#apilogrecord) (interface)
- [ApiLogRecordFactory](#apilogrecordfactory) (class)
- [ApiLogStream](#apilogstream) (type)
- [FluentBitLogSink](#fluentbitlogsink) (class)
- [ILogSink](#ilogsink) (interface)
- [joinFluentEndpoint](#joinfluentendpoint) (function)
- [LOG_SINK](#log_sink) (constant)
- [LogShipper](#logshipper) (class)
- [NoopLogSink](#nooplogsink) (class)

## API_LOG_JOB

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const API_LOG_JOB = "ship-api-log";
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/queue/api-log.constants.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## API_LOG_QUEUE

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const API_LOG_QUEUE = "{api-log}";
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/queue/api-log.constants.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogAuth

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export interface ApiLogAuth {
    present: boolean;
    scheme: string | null;
    subject: string | null;
    username: string | null;
    clientId: string | null;
    sessionState: string | null;
    issuer: string | null;
    roles: string[];
    issuedAt: string | null;
    expiresAt: string | null;
    tokenFingerprint: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogClient

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export interface ApiLogClient {
    ip: string | null;
    forwardedFor: string | null;
    userAgent: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogConsumer

BullMQ consumer delivering queued API log records to the configured sink. Not a business job worker.

```ts
export declare class ApiLogConsumer extends WorkerHost {
    constructor(sink: ILogSink);
    process(job: Job<ApiLogRecord>): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/queue/api-log.consumer.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogCore

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export interface ApiLogCore {
    app: string;
    operationType: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogHttp

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export interface ApiLogHttp {
    method: string;
    url: string;
    operation: string | null;
    status: number | null;
    durationMs: number;
    requestBody: unknown;
    responseBody: unknown;
    error: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogInput

Input contract for the corresponding operation. The declaration specifies required fields and value types.

```ts
export interface ApiLogInput {
    requestId: string;
    kind: ApiLogKind;
    method: string;
    url: string;
    operation?: string | null;
    requestBody?: unknown;
    responseBody?: unknown;
    status?: number | null;
    durationMs: number;
    error?: string | null;
    timestamp: string;
    contentType?: string | null;
    core?: {
        app: string;
        operationType: string;
    } | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/application/api-log-record.factory.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogKind

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export type ApiLogKind = 'REST' | 'GRAPH' | 'CORE' | 'APP' | 'OPERATIONAL';
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogLevel

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export type ApiLogLevel = 'info' | 'warn' | 'error' | 'debug';
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogPlatform

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export interface ApiLogPlatform {
    productId: string | null;
    productSlug: string | null;
    chainId: string | null;
    chainSlug: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogRecord

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export interface ApiLogRecord {
    timestamp: string;
    service: string;
    env: string;
    level: ApiLogLevel;
    stream: ApiLogStream;
    kind: ApiLogKind;
    correlationId: string;
    traceId: string;
    spanId?: string;
    messageFingerprint?: string;
    outcome?: string;
    requestId: string;
    http: ApiLogHttp;
    client: ApiLogClient | null;
    auth: ApiLogAuth | null;
    platform: ApiLogPlatform | null;
    core: ApiLogCore | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogRecordFactory

Constructs the structured diagnostic record, including capture switches, body masking and optional request context.

```ts
export declare class ApiLogRecordFactory {
    constructor(config: ConfigService, telemetry?: NestInfraTelemetry | undefined);
    build(input: ApiLogInput, context: LogEnrichmentContext | null): ApiLogRecord;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/application/api-log-record.factory.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ApiLogStream

TypeScript contract used by api-log-record. Import as a type when no runtime value is needed.

```ts
export type ApiLogStream = 'inbound' | 'outbound' | 'internal';
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/domain/api-log-record.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## FluentBitLogSink

Posts JSON batches to the configured base URL and tag path; requires HTTP success, has bounded timeout and keeps HTTP agents for reuse.

```ts
export declare class FluentBitLogSink implements ILogSink, OnApplicationShutdown {
    constructor(config: ConfigService);
    onApplicationShutdown(): void;
    send(records: ApiLogRecord[]): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/http/fluent-bit-log-sink.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## ILogSink

TypeScript contract used by log-sink.port. Import as a type when no runtime value is needed.

```ts
export interface ILogSink {
    send(records: ApiLogRecord[]): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/application/ports/log-sink.port.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## joinFluentEndpoint

Joins the HTTP input URL and tag/prefix with one slash.

```ts
export declare function joinFluentEndpoint(url: string, prefix: string): string;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/http/fluent-bit-log-sink.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LOG_SINK

Exported constant or dependency-injection token. See the declared type and linked implementation for its exact value and usage.

```ts
export declare const LOG_SINK = "LogSink";
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/application/ports/log-sink.port.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogShipper

Forwards records through the selected delivery mechanism and telemetry bridge; logging is best effort.

```ts
export declare class LogShipper {
    constructor(queue?: Queue | undefined, direct?: DirectLogDelivery | undefined, telemetry?: NestInfraTelemetry | undefined, config?: ConfigService | undefined);
    ship(record: ApiLogRecord): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/application/log-shipper.service.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## NoopLogSink

Discards records when external shipping is disabled.

```ts
export declare class NoopLogSink implements ILogSink {
    constructor();
    send(_records: ApiLogRecord[]): Promise<void>;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/http/noop-log-sink.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
