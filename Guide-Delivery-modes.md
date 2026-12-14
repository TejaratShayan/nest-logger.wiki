# Delivery modes

### Direct delivery

transport: { type: 'direct', maxPending: 512 } avoids Redis. A bounded in-memory queue batches records and sends one batch at a time. Overflow and permanently failed batches can be dropped, with bounded shutdown drain. Suitable for best-effort diagnostics; not durable audit or financial records.

### BullMQ delivery

Replace the transport option in the module configuration:

```ts
transport: {
  type: 'bullmq',
  redis: {
    host: process.env.REDIS_HOST!,
    port: Number(process.env.REDIS_PORT ?? 6379),
    password: process.env.REDIS_PASSWORD,
    maxRetriesPerRequest: null,
  },
  prefix: '{nest-log:documents-api:production}',
},
```

The package registers a BullMQ queue and consumer when shipping is enabled. Existing retry/backoff behavior applies. For Redis Cluster, provide a compatible connection configuration and hash-tagged queue prefix; test cluster routing and ownership in the real deployment. Queue failures are best effort and should not break requests. Protect the Redis endpoint, bound retention, monitor failed jobs and verify shutdown behavior. Do not use the log queue as a business outbox.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
