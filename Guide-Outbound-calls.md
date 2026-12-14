# Outbound calls

Enable requestLogger.outbound. CoreLogger is explicit; it does not wrap Axios/fetch or automatically instrument arbitrary clients. Example using fetch:

```ts
import { Injectable } from '@nestjs/common';
import { randomUUID } from 'node:crypto';
import { CoreLogger } from '@nest-infra/logger';

@Injectable()
export class MetadataClient {
  constructor(private readonly logger: CoreLogger) {}

  async read(url: string) {
    // url is a trusted service endpoint configured by the host.
    const requestId = randomUUID();
    const started = Date.now();
    let status: number | undefined;
    let error: string | undefined;
    try {
      const response = await fetch(url, { signal: AbortSignal.timeout(3000) });
      status = response.status;
      if (!response.ok) throw new Error('Metadata request failed');
      return await response.json();
    } catch (e) {
      error = e instanceof Error ? e.message : 'Metadata request failed';
      throw e;
    } finally {
      this.logger.log({
        requestId, method: 'GET', url,
        coreModule: 'metadata', operationType: 'query',
        operation: 'metadata.read', responseStatus: status,
        durationMs: Date.now() - started, error,
        timestamp: new Date().toISOString(),
      });
    }
  }
}
```

Pass requestBody/responseBody only when necessary and capture is enabled. Use a sanitized error message and configured endpoint, not arbitrary sensitive URL or user data. Inbound request context is used for correlation; background jobs need their own correlation strategy.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
