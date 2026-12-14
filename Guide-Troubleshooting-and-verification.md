# Troubleshooting and verification

| Symptom | Check |
|---|---|
| No REST logs | requestLogger.enabled/rest, excludedPrefixes and configured sink. |
| No GraphQL logs | Enabled flag and actual Apollo plugin registration. |
| No outbound logs | Invoke CoreLogger.log and enable outbound. |
| Module requires Redis | BullMQ transport with shipping enabled requires a Redis connection; use direct or disable shipping. |
| Fluent Bit receives nothing | Check URL/prefix, HTTP input, timeout, network, queue failure and sink response. |
| Elasticsearch search empty | Compare actual index mappings/prefix, time window and filters; inspect @timestamp. |
| Logs duplicated | Remove overlapping host exporters/interceptors/plugins. |
| 0.0.0-stage package | Install the explicit version 0.2.2. |

422 tests passed across 33 suites, including real Apollo execution, direct HTTP integration, telemetry-provider bridges, and HTTP -> BullMQ/Redis -> mock Fluent Bit integration. Real Fluent Bit, Elasticsearch, Redis Cluster and production host deployment still need separate acceptance tests.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
