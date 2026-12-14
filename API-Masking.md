# Masking | API reference

Bounded diagnostic snapshot, URL and body sanitization.

**Source version:** `@nest-infra/logger@0.2.2`. 7 exported names. Import from the package root. The signatures are extracted from its actual compiled declarations, not hand-written approximations. Private implementation members are omitted; protected extension points remain. The blocks are reference signatures, not standalone programs.

[API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## Symbols

- [BodySnapshot](#bodysnapshot) (interface)
- [diagnosticText](#diagnostictext) (function)
- [errorDetails](#errordetails) (function)
- [maskLogBody](#masklogbody) (function)
- [MaskLogBodyOptions](#masklogbodyoptions) (interface)
- [sanitizeUrl](#sanitizeurl) (function)
- [snapshotBody](#snapshotbody) (function)

## BodySnapshot

TypeScript contract used by request-sanitizer. Import as a type when no runtime value is needed.

```ts
export interface BodySnapshot {
    json: string;
    truncated: boolean;
    reason?: string;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/masking/request-sanitizer.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## diagnosticText

Bounds and sanitizes diagnostic strings. Do not send sensitive free text.

```ts
export declare function diagnosticText(value: unknown): string;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/masking/request-sanitizer.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## errorDetails

Converts errors to bounded diagnostic metadata. Avoid exposing raw exceptions or arbitrary user data.

```ts
export declare function errorDetails(error: any): Record<string, string>;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/masking/request-sanitizer.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## maskLogBody

Produces a bounded, masked body representation. Does not guarantee removal of all domain-specific PII.

```ts
export declare function maskLogBody(body: unknown, options: MaskLogBodyOptions): unknown;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/masking/log-body.masker.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## MaskLogBodyOptions

Configuration contract for MaskLogBody. Optional fields are marked with ?; the runtime guide covers defaults and validation.

```ts
export interface MaskLogBodyOptions {
    maxBytes: number;
    sensitiveKeys?: readonly string[];
    contentType?: string | null;
}
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/masking/log-body.masker.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## sanitizeUrl

Redacts known credential query parameters and credential text; path identifiers may still require host redaction.

```ts
export declare function sanitizeUrl(rawUrl: unknown, sensitiveKeys?: readonly string[]): string;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/masking/request-sanitizer.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)

## snapshotBody

Builds a detached bounded JSON snapshot, redacts known secret keys and text, omits binary/accessor values and reports truncation.

```ts
export declare function snapshotBody(input: unknown, sensitiveKeys?: readonly string[]): BodySnapshot;
```

[Implementation](https://github.com/TejaratShayan/nest-logger/blob/v0.2.2/src/common/modules/log-shipper/infrastructure/masking/request-sanitizer.ts) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
