# Minimal REST integration (no Redis)

```ts
import { Module } from '@nestjs/common';
import { NestInfraLoggerModule } from '@nest-infra/logger';

@Module({
  imports: [NestInfraLoggerModule.forRoot({
    serviceName: 'documents-api',
    environment: process.env.NODE_ENV ?? 'development',
    requestLogger: {
      enabled: true,
      rest: true,
      graphql: false,
      outbound: false,
      requestBody: false,
      responseBody: false,
      includeContext: false,
    },
    applicationLogger: { enabled: true, level: 'info' },
    masking: {
      maxBodyBytes: 32768,
      sensitiveKeys: ['nationalCode', 'accountNumber'],
    },
    transport: { type: 'direct', maxPending: 512 },
    fluentBit: {
      enabled: true,
      url: process.env.FLUENT_BIT_URL!,
      prefix: 'documents_logs',
      timeoutMs: 2000,
    },
    excludedPrefixes: ['/health', '/swagger'],
  })],
})
export class LoggingModule {}
```

Set FLUENT_BIT_URL to the HTTP input base URL in your environment. The sink posts a JSON array to URL/prefix and expects HTTP 2xx. Configure the receiving HTTP input and downstream routing to your Elasticsearch index prefix; the module does not configure Fluent Bit. Omit fluentBit (or set enabled: false) to disable shipping. Omit elasticsearch (or set enabled: false) to disable search. With shipping off and no telemetry provider, events have no external sink.

Register the module once. REST middleware supplies a correlation ID; the REST interceptor is registered only when enabled. The middleware also handles eligible failures before interceptors (e.g. guards). It sets x-request-id. Enable Nest shutdown hooks for graceful cleanup. Do not register another logger for the same event unless duplicate records are intentional.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
