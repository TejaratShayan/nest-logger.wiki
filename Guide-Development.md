# Development

```bash
npm ci --legacy-peer-deps --ignore-scripts
# POSIX shell; use equivalent directory creation on Windows
mkdir -p node_modules/@nest-infra/{exception,workflow}
npm pack @nest-infra/exception@0.1.1
npm pack @nest-infra/workflow@0.1.1
tar -xf nest-infra-exception-0.1.1.tgz -C node_modules/@nest-infra/exception --strip-components=1
tar -xf nest-infra-workflow-0.1.1.tgz -C node_modules/@nest-infra/workflow --strip-components=1
npm run build
npm test
node shipping.integration.cjs
npm pack
```

The lockfile is currently based on legacy-peer-deps. For development, after npm ci install the exact peer archives as shown below. This workaround is not required in the independently verified consumer installation. CI builds pinned dependency sources and the publish workflow uses published peer archives; normal peer resolution in a consumer should be validated separately. The Docker integration test creates a disposable loopback Redis container. See [module options](https://github.com/TejaratShayan/nest-logger/blob/main/src/nest-logger.module.ts), [source exports](https://github.com/TejaratShayan/nest-logger/blob/main/src/index.ts), [integration test](https://github.com/TejaratShayan/nest-logger/blob/main/shipping.integration.cjs) and [LICENSE](https://github.com/TejaratShayan/nest-logger/blob/main/LICENSE) (MIT).

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
