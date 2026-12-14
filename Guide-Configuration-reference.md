# Configuration reference

| Option | Meaning / default |
|---|---|
| serviceName, environment | Required nonempty service and deployment names. |
| requestLogger.enabled | Master request capture switch. |
| rest, graphql, outbound | Explicit opt-in capture by source in modern mode. |
| requestBody, responseBody, includeContext | Modern mode defaults false; opt in only after privacy review. |
| applicationLogger | enabled, level (debug/info/warn/error; default info). |
| masking | sensitiveKeys and maxBodyBytes (default 32768). |
| transport | type direct or bullmq, redis, prefix, maxPending (direct default 512). |
| fluentBit | enabled, url, prefix, timeoutMs (default 2000). |
| elasticsearch | enabled, url, indexPrefix, username, password, timeoutMs (5000), maxResults (100), maxRangeDays (31). |
| telemetry | enabled, tracing, metrics, logs, optional existing loggerProvider. |
| excludedPrefixes | Extra paths excluded from REST request logging. |
| indexPrefix, redis, maxBodyBytes, sensitiveKeys | Legacy flat options retained for compatibility. |

Supply nonempty valid prefixes when enabling a sink/search. Positive numeric limits must be safe positive integers. New option groups select modern explicit defaults; if using only old flat options, legacy request capture defaults apply. Prefer the explicit configuration above. Ship and search prefixes can differ, but the infrastructure must route to the indexes the search client actually reads.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
