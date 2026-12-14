# Public API index

Every name exported by `@nest-infra/logger@0.2.2` is listed here. This includes runtime values, type-only contracts and compatibility aliases. Not every exported helper is intended as the recommended entry point. Use the implementation guides first.

**116 public names** · [Source at v0.2.2](https://github.com/TejaratShayan/nest-logger/tree/v0.2.2)

- [Module and Telemetry (6)](https://github.com/TejaratShayan/nest-logger/wiki/API-Module-and-Telemetry)
- [Request Context (15)](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context)
- [Records and Delivery (20)](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery)
- [Masking (7)](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking)
- [Request and Outbound Logging (10)](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging)
- [Search and Errors (36)](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors)
- [GraphQL Search (22)](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search)

| Symbol | Kind | Reference |
|---|---|---|
| `API_LOG_JOB` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#api_log_job) |
| `API_LOG_QUEUE` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#api_log_queue) |
| `ApiLogAuth` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogauth) |
| `ApiLogClient` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogclient) |
| `ApiLogConsumer` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogconsumer) |
| `ApiLogCore` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogcore) |
| `ApiLogHttp` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apiloghttp) |
| `ApiLogInput` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apiloginput) |
| `ApiLogKind` | type | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogkind) |
| `ApiLogLevel` | type | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apiloglevel) |
| `ApiLogPlatform` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogplatform) |
| `ApiLogRecord` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogrecord) |
| `ApiLogRecordFactory` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogrecordfactory) |
| `ApiLogStream` | type | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#apilogstream) |
| `BodySnapshot` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking#bodysnapshot) |
| `buildLogIndexPattern` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#buildlogindexpattern) |
| `CoreApiLogEvent` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#coreapilogevent) |
| `CoreLogger` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#corelogger) |
| `CoreOperationType` | type | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#coreoperationtype) |
| `createLogSearchResolver` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#createlogsearchresolver) |
| `createRequestLogPlugin` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#createrequestlogplugin) |
| `currentActorId` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#currentactorid) |
| `currentRequestContext` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#currentrequestcontext) |
| `decodeLogSearchCursor` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#decodelogsearchcursor) |
| `diagnosticText` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking#diagnostictext) |
| `ElasticsearchLogConnection` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#elasticsearchlogconnection) |
| `ElasticsearchLogSearchGateway` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#elasticsearchlogsearchgateway) |
| `encodeLogSearchCursor` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#encodelogsearchcursor) |
| `enrichFromRequest` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#enrichfromrequest) |
| `errorDetails` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking#errordetails) |
| `extractAuth` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#extractauth) |
| `extractClientIp` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#extractclientip) |
| `extractForwardedFor` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#extractforwardedfor) |
| `extractUserAgent` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#extractuseragent) |
| `fingerprintToken` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#fingerprinttoken) |
| `FluentBitLogSink` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#fluentbitlogsink) |
| `GetLogEntryInput` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#getlogentryinput) |
| `GetLogEntryInputDto` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#getlogentryinputdto) |
| `GetLogEntryResult` | type | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#getlogentryresult) |
| `GetLogEntryState` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#getlogentrystate) |
| `GetLogEntryUseCase` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#getlogentryusecase) |
| `GraphqlSelection` | type | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#graphqlselection) |
| `ILogSearchGateway` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#ilogsearchgateway) |
| `ILogSink` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#ilogsink) |
| `joinFluentEndpoint` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#joinfluentendpoint) |
| `LOG_DOCUMENT_ID_PATTERN` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#log_document_id_pattern) |
| `LOG_ID_VALUE_PATTERN` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#log_id_value_pattern) |
| `LOG_NAME_PATTERN` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#log_name_pattern) |
| `LOG_SEARCH_GATEWAY` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#log_search_gateway) |
| `LOG_SINK` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#log_sink) |
| `LogEnrichmentContext` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#logenrichmentcontext) |
| `LogEntryAuth` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logentryauth) |
| `LogEntryAuthType` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logentryauthtype) |
| `LogEntryClient` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logentryclient) |
| `LogEntryClientType` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logentryclienttype) |
| `LogEntryCore` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logentrycore) |
| `LogEntryCoreType` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logentrycoretype) |
| `LogEntryDetail` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logentrydetail) |
| `LogEntryPlatform` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logentryplatform) |
| `LogEntryPlatformType` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logentryplatformtype) |
| `LogEntrySummary` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logentrysummary) |
| `LogEntrySummaryType` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logentrysummarytype) |
| `LogEntryType` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logentrytype) |
| `LoggableRequestLike` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#loggablerequestlike) |
| `LogHttpMethodFilter` | enum | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#loghttpmethodfilter) |
| `LogKindFilter` | enum | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logkindfilter) |
| `LogLevelFilter` | enum | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#loglevelfilter) |
| `LogSearchCriteria` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearchcriteria) |
| `LogSearchErrorCode` | enum | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearcherrorcode) |
| `LogSearchErrorCodeMap` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearcherrorcodemap) |
| `LogSearchException` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearchexception) |
| `LogSearchFilters` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearchfilters) |
| `LogSearchPage` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearchpage) |
| `LogSearchPageType` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logsearchpagetype) |
| `LogSearchPaginationType` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logsearchpaginationtype) |
| `LogSearchResolverOptions` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#logsearchresolveroptions) |
| `LogSearchResult` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearchresult) |
| `LogSearchValidationErrorCode` | enum | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearchvalidationerrorcode) |
| `LogSearchValidationErrorCodeMap` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearchvalidationerrorcodemap) |
| `LogSearchValidationException` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsearchvalidationexception) |
| `LogShipper` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#logshipper) |
| `LogSortValue` | type | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logsortvalue) |
| `LogStreamFilter` | enum | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#logstreamfilter) |
| `markRequestLogged` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#markrequestlogged) |
| `maskLogBody` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking#masklogbody) |
| `MaskLogBodyOptions` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking#masklogbodyoptions) |
| `MAX_LOG_CURSOR_LENGTH` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#max_log_cursor_length) |
| `MAX_LOG_ID_LENGTH` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#max_log_id_length) |
| `MAX_LOG_NAME_LENGTH` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#max_log_name_length) |
| `MAX_LOG_PATH_LENGTH` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#max_log_path_length) |
| `MAX_LOG_TEXT_LENGTH` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#max_log_text_length) |
| `NestInfraApplicationLogger` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Module-and-Telemetry#nestinfraapplicationlogger) |
| `NestInfraApplicationLoggerOptions` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Module-and-Telemetry#nestinfraapplicationloggeroptions) |
| `NestInfraLoggerModule` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Module-and-Telemetry#nestinfraloggermodule) |
| `NestInfraLoggerOptions` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Module-and-Telemetry#nestinfraloggeroptions) |
| `NestInfraTelemetry` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Module-and-Telemetry#nestinfratelemetry) |
| `NestInfraTelemetryOptions` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Module-and-Telemetry#nestinfratelemetryoptions) |
| `NoopLogSink` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Records-and-Delivery#nooplogsink) |
| `normalizeIp` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#normalizeip) |
| `NOT_BLANK_PATTERN` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#not_blank_pattern) |
| `parseStructuredGraphqlQuery` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#parsestructuredgraphqlquery) |
| `RequestApiLogEvent` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#requestapilogevent) |
| `requestContext` | constant | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#requestcontext) |
| `RequestContextMiddleware` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#requestcontextmiddleware) |
| `RequestContextStore` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-Context#requestcontextstore) |
| `RequestLogger` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#requestlogger) |
| `RequestLogInterceptor` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#requestloginterceptor) |
| `sanitizeUrl` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking#sanitizeurl) |
| `SearchLogsInput` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#searchlogsinput) |
| `SearchLogsInputDto` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#searchlogsinputdto) |
| `SearchLogsResult` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#searchlogsresult) |
| `SearchLogsState` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#searchlogsstate) |
| `SearchLogsUseCase` | class | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Search-and-Errors#searchlogsusecase) |
| `snapshotBody` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Masking#snapshotbody) |
| `StructuredGraphqlQuery` | interface | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-Request-and-Outbound-Logging#structuredgraphqlquery) |
| `toSearchLogsInput` | function | [Signature](https://github.com/TejaratShayan/nest-logger/wiki/API-GraphQL-Search#tosearchlogsinput) |
