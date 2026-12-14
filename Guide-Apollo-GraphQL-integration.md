# Apollo GraphQL integration

Enable requestLogger.graphql and register the exported plugin on the existing Apollo configuration:

```ts
// In the consumer's existing GraphQLModule.forRootAsync useFactory:
import { RequestLogger, createRequestLogPlugin } from '@nest-infra/logger';

// Include RequestLogger in the host factory's inject list.
export function graphqlLoggingOptions(requestLogger: RequestLogger) {
  return {
    plugins: [createRequestLogPlugin(requestLogger)],
    context: ({ req }: { req: unknown }) => ({ req }),
  };
}
```

Merge the returned plugin list into your existing ApolloDriver/Apollo Federation configuration, preserving context and other plugins. Import Logger in the root application (global provider) and inject RequestLogger. The plugin skips IntrospectionQuery and disabled capture. Add a custom GraphQL path to excludedPrefixes so REST logging does not duplicate it. GraphQL operation status and errors do not always correspond to HTTP status; errors are captured by the plugin. Body capture remains opt-in.

---
[Home](https://github.com/TejaratShayan/nest-logger/wiki/Home) · [API index](https://github.com/TejaratShayan/nest-logger/wiki/API-Index)
