# Request Context | API reference

Async request context, middleware, IP/auth enrichment and correlation helpers.

**Source version:** `@nest-infra/logger@0.2.2`. 15 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## Symbols

- [currentActorId](#currentactorid) (function)
- [currentRequestContext](#currentrequestcontext) (function)
- [enrichFromRequest](#enrichfromrequest) (function)
- [extractAuth](#extractauth) (function)
- [extractClientIp](#extractclientip) (function)
- [extractForwardedFor](#extractforwardedfor) (function)
- [extractUserAgent](#extractuseragent) (function)
- [fingerprintToken](#fingerprinttoken) (function)
- [LogEnrichmentContext](#logenrichmentcontext) (interface)
- [LoggableRequestLike](#loggablerequestlike) (interface)
- [markRequestLogged](#markrequestlogged) (function)
- [normalizeIp](#normalizeip) (function)
- [requestContext](#requestcontext) (constant)
- [RequestContextMiddleware](#requestcontextmiddleware) (class)
- [RequestContextStore](#requestcontextstore) (interface)

## currentActorId

Reads actor identity from the current request context. Not an authentication method.

```ts
export declare function currentActorId(): string | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/infrastructure/request-context.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## currentRequestContext

Reads the current request AsyncLocalStorage context, or undefined for work outside an inbound request.

```ts
export declare function currentRequestContext(): RequestContextStore | undefined;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/infrastructure/request-context.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## enrichFromRequest

Extracts diagnostic client/auth/platform metadata from a request-like value. Context fields require privacy review.

```ts
export declare function enrichFromRequest(req: LoggableRequestLike, correlationId: string): LogEnrichmentContext;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/request.enricher.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## extractAuth

Decodes diagnostic claims and token fingerprint; never authorizes or verifies a JWT.

```ts
export declare function extractAuth(authorizationHeader: string | undefined): ApiLogAuth | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/jwt-claims.extractor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## extractClientIp

Export from client-ip.extractor. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function extractClientIp(headers: IncomingHttpHeaders, reqIp?: string, remoteAddress?: string): string | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/client-ip.extractor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## extractForwardedFor

Export from client-ip.extractor. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function extractForwardedFor(headers: IncomingHttpHeaders): string | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/client-ip.extractor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## extractUserAgent

Export from client-ip.extractor. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function extractUserAgent(headers: IncomingHttpHeaders): string | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/client-ip.extractor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## fingerprintToken

Generates a token fingerprint rather than persisting the raw token. Not a verifier.

```ts
export declare function fingerprintToken(token: string): string;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/jwt-claims.extractor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LogEnrichmentContext

TypeScript contract used by request.enricher. Import as a type when no runtime value is needed.

```ts
export interface LogEnrichmentContext {
    correlationId: string;
    client: ApiLogClient;
    auth: ApiLogAuth | null;
    platform: ApiLogPlatform | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/request.enricher.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## LoggableRequestLike

TypeScript contract used by request.enricher. Import as a type when no runtime value is needed.

```ts
export interface LoggableRequestLike {
    headers?: IncomingHttpHeaders;
    ip?: string;
    socket?: {
        remoteAddress?: string;
    };
    platform?: PlatformLike;
    user?: {
        sub?: unknown;
        uid?: unknown;
    };
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/request.enricher.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## markRequestLogged

Marks the active request as logged so fallback logging does not duplicate it.

```ts
export declare function markRequestLogged(): void;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/infrastructure/request-context.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## normalizeIp

Export from client-ip.extractor. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare function normalizeIp(raw: string): string | null;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/enrichment/client-ip.extractor.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## requestContext

Export from request-context. The exact callable or constructible contract is below; consult the linked implementation for behavior beyond the signature.

```ts
export declare const requestContext: AsyncLocalStorage<RequestContextStore>;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/infrastructure/request-context.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## RequestContextMiddleware

Creates request context and response correlation header and observes eligible requests that failed before normal interception.

```ts
export declare class RequestContextMiddleware implements NestMiddleware {
    constructor(requestLogger: RequestLogger, config?: ConfigService | undefined, telemetry?: NestInfraTelemetry | undefined);
    use(req: Request, res: Response, next: NextFunction): void;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/middleware/request-context.middleware.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## RequestContextStore

TypeScript contract used by request-context. Import as a type when no runtime value is needed.

```ts
export interface RequestContextStore {
    correlationId: string;
    span?: SpanContext;
    startedAt: number;
    req: LoggableRequestLike;
    logged?: boolean;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/infrastructure/request-context.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
