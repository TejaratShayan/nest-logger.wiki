# Application events and OpenTelemetry

```ts
import { Injectable } from '@nestjs/common';
import { NestInfraApplicationLogger } from '@nest-infra/logger';

@Injectable()
export class DocumentEvents {
  constructor(private readonly logger: NestInfraApplicationLogger) {}

  completed(durationMs: number) {
    this.logger.log('Document processing finished');
    this.logger.operational('document.completed', 'ok', durationMs);
  }
}
```

log, debug, warn and error emit message fingerprints rather than raw strings or SQL. operational(event, outcome, durationMs?) accepts started/ok/error/unknown; event names must be code-owned lower-case names using letters, underscore or dot. This does not replace Nest's ConsoleLogger or durable audit records.

Set telemetry: { enabled: true, tracing: true, metrics: true, logs: true } in forRoot. The bridge uses already configured host OpenTelemetry providers; it does not create/start/shut down an SDK or instrument network calls. It links an active valid span or request-context span, records log count/duration metrics and emits metadata-only log records. Pass telemetry.loggerProvider for a dedicated existing provider. Initialize instrumentation and propagation in the host before importing instrumented modules; avoid duplicate exporters.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
