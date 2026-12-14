# Module and Telemetry | API reference

Nest module configuration, telemetry bridge and explicit application logger.

**Source version:** `@nest-infra/logger@0.2.2`. 6 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## Symbols

- [NestInfraApplicationLogger](#nestinfraapplicationlogger) (class)
- [NestInfraApplicationLoggerOptions](#nestinfraapplicationloggeroptions) (interface)
- [NestInfraLoggerModule](#nestinfraloggermodule) (class)
- [NestInfraLoggerOptions](#nestinfraloggeroptions) (interface)
- [NestInfraTelemetry](#nestinfratelemetry) (class)
- [NestInfraTelemetryOptions](#nestinfratelemetryoptions) (interface)

## NestInfraApplicationLogger

Explicit application and operational events. Application messages become fingerprints, not raw text; operational event names and outcomes remain structured.

```ts
export declare class NestInfraApplicationLogger {
    constructor(service: string, environment: string, options: NestInfraApplicationLoggerOptions | undefined, shipper: LogShipper, telemetry: NestInfraTelemetry);
    log(message: unknown): void;
    warn(message: unknown): void;
    error(message: unknown): void;
    debug(message: unknown): void;
    operational(event: string, outcome: 'started' | 'ok' | 'error' | 'unknown', durationMs?: number): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/nest-application-logger.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## NestInfraApplicationLoggerOptions

Configuration contract for NestInfraApplicationLogger. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface NestInfraApplicationLoggerOptions {
    enabled?: boolean;
    level?: ApiLogLevel;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/nest-application-logger.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## NestInfraLoggerModule

Global Nest dynamic module; opts into source capture, transport, optional HTTP sink and search. Does not deploy dependencies or create the host telemetry SDK.

```ts
export declare class NestInfraLoggerModule implements NestModule {
    static forRoot(options: NestInfraLoggerOptions): DynamicModule;
    configure(consumer: MiddlewareConsumer): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/nest-logger.module.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## NestInfraLoggerOptions

Configuration contract for NestInfraLogger. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface NestInfraLoggerOptions {
    serviceName: string;
    environment: string;
    indexPrefix?: string;
    requestLogger?: {
        enabled?: boolean;
        rest?: boolean;
        graphql?: boolean;
        outbound?: boolean;
        requestBody?: boolean;
        responseBody?: boolean;
        includeContext?: boolean;
    };
    applicationLogger?: NestInfraApplicationLoggerOptions;
    telemetry?: NestInfraTelemetryOptions;
    masking?: {
        sensitiveKeys?: string[];
        maxBodyBytes?: number;
    };
    transport?: {
        type: 'direct' | 'bullmq';
        redis?: ConnectionOptions;
        prefix?: string;
        maxPending?: number;
    };
    fluentBit?: {
        enabled?: boolean;
        url?: string;
        prefix?: string;
        timeoutMs?: number;
    };
    elasticsearch?: {
        enabled?: boolean;
        url?: string;
        indexPrefix?: string;
        username?: string;
        password?: string;
        timeoutMs?: number;
        maxResults?: number;
        maxRangeDays?: number;
    };
    redis?: {
        connection: ConnectionOptions;
        prefix?: string;
    };
    maxBodyBytes?: number;
    sensitiveKeys?: string[];
    excludedPrefixes?: string[];
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/nest-logger.module.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## NestInfraTelemetry

Bridges records to existing OpenTelemetry providers; no SDK lifecycle or network instrumentation.

```ts
export declare class NestInfraTelemetry {
    constructor(options?: NestInfraTelemetryOptions);
    activeSpan(): SpanContext | undefined;
    observe(record: ApiLogRecord): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/nest-telemetry.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## NestInfraTelemetryOptions

Configuration contract for NestInfraTelemetry. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface NestInfraTelemetryOptions {
    enabled?: boolean;
    tracing?: boolean;
    metrics?: boolean;
    logs?: boolean;
    loggerProvider?: LoggerProvider;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/nest-telemetry.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
