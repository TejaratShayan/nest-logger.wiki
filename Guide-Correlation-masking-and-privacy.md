# Correlation, masking and privacy

```ts
import { currentRequestContext } from '@nest-infra/logger';
import { configureExceptionTraceIdResolver } from '@nest-infra/exception';

configureExceptionTraceIdResolver(() => currentRequestContext()?.correlationId);
```

Configure once during startup. This links exception traceId to the request correlation ID; an active OpenTelemetry trace can have a separate trace ID. Keep both when investigating.

- Do not enable body or context capture by default in production. Masking limits size/depth and removes known credentials, binary data and sensitive fields. Custom PII, free text and path segments may still need redaction.
- Logged JWT claims are decoded, not verified; raw JWTs are not stored by the claim extractor. Never use logged claims, forwarded headers or correlation IDs as proof of identity.
- Configure trusted proxies, TLS, restricted HTTP ingress, retention, Elasticsearch read-only access and access audits. Do not expose log detail publicly.
- Test with real redacted inputs; never log database passwords, financial secrets or full personal identifiers.
- Diagnostic logging is best effort, not a financial/audit ledger; do not make business commits depend on it.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
