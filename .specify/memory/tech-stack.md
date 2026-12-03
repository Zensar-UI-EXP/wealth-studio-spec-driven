# Tech Stack

Nov 03, 2026 


## Runtime & SDK

| Technology | Version | Role |
| --- | --- | --- |
| .NET | 10 (LTS) | Unified runtime for all backend and client projects |
| C# | 14 | Primary language; `decimal` mandatory for all monetary, FX and return values |

## Backend

### Deployable Services

| Service | Project | Responsibility |
| --- | --- | --- |
| Performance Engine | `InsightStudio.PerformanceEngine` | .NET Worker Service: ingest, validate, reconcile, snapshot, value, calculate, publish; consumes recalculation requests |
| Reporting API | `InsightStudio.API` | ASP.NET Core Web API (read side): published performance results, analytics tabs, report requests, report/export download, governed versioned read APIs for digital channels and WealthSpan |
| Admin API | `InsightStudio.Admin.API` | ASP.NET Core Web API (write side): reference data, benchmarks, SPL, Template Studio, content library, maker-checker approvals, operations actions (reprocess, rollback, manual recalc, exception resolution), users and access |
| Report Worker | `InsightStudio.ReportWorker` | .NET Worker Service: renders on-demand PDF / Excel / CSV from a queue to Blob storage so report load never blocks API threads (report generation SLA) |

### Solution Structure (modular Clean Architecture)

Business code is organised as **modules (bounded contexts)**. Each module has its own `Domain` and `Application` folders/projects and owns its database schema (see `docs/database/insightstudio.dbml`). Modules talk to each other through Application interfaces or integration events in `InsightStudio.Contracts`, never by reaching into another module's entities or tables.

| Module | DB schema | Scope sections | Web menu |
| --- | --- | --- | --- |
| ReferenceData | `ref` | 4, 7, 9 | 8 Reference Data, 11.3 Platform Configuration |
| ClientModel (incl. Household) | `client` | 8 | 2 Clients & Households |
| Spl | `client` (SPL tables) | 15 | 6 Strategic Portfolio Layer |
| Ingestion & DataQuality | `stg`, `ops` | 5, 6 | 9.2 Feed Management, 9.3 Exceptions |
| Operations (batch, recalc, reconciliation) | `ops` | 14, 22, 25 | 9.1, 9.4, 9.5 |
| Performance (valuation, TWR, MWR, contribution) | `core`, `perf` | 10–13 | 3 Performance Analytics |
| Benchmark | `bmk` | 16 | 7 Benchmarks |
| Analytics (attribution, risk) | `perf` | 17, 18 | 3 Performance Analytics (Attribution, Risk tabs) |
| Reporting & Templates | `rpt` | 19–21 | 4 Reports, 5 Template Studio |
| Security & Entitlements (incl. maker-checker) | `sec` | 2 | 11 Administration |
| Audit | `audit` | 3 | 10 Compliance & Audit |

### Clean Architecture Layers

| Layer | Project | Purpose | What goes here | Example classes | Can reference | Must NOT contain / do | How to test |
|---|---|---|---|---|---|---|---|
| **Shared Kernel** | `InsightStudio.SharedKernel` | Tiny set of primitives used by every module | Value objects and base types only | `Money`, `Currency`, `Rate`, `DateRange`, `LegalEntityId`, `Entity<TId>`, `IDomainEvent`, `Result<T>` | Nothing | Business rules of any module, frameworks, I/O | Unit tests |
| **Domain** (per module) | `InsightStudio.Modules.<Module>.Domain` | Business concepts and rules in plain C# | Entities, aggregates, value objects, domain events, repository **interfaces**, enums, business rule exceptions, effective-dating rules | `Account`, `Household`, `HouseholdMembership`, `Position`, `Valuation`, `DailyReturn`, `Benchmark`, `BenchmarkComponent`, `TemplateVersion`, `ChangeRequest`, `ValuationCompleted`, `IPositionRepository` | SharedKernel only | EF Core, SQL, HTTP, JSON attributes, logging, DTOs, any NuGet framework, other modules' Domain | Unit tests, no mocks needed |
| **Calculation** | `InsightStudio.Calculation` | Pure, versioned performance maths | Stateless calculators taking inputs and returning results; methodology version registry selecting the calculator set for a `MethodologyVersionId` | `TwrCalculator`, `ReturnLinker`, `XirrCalculator`, `ModifiedDietzCalculator` (IRR fallback), `Annualiser` (Actual/365, sub-year not annualised), `HouseholdPoolingAggregator`, `ContributionCalculator`, `BrinsonAttributionCalculator`, `VolatilityCalculator`, `SharpeCalculator`, `BlendedBenchmarkCalculator`, `FxConverter`, `FeeTreatment` (net above account, gross at instrument), `MethodologyRegistry` | SharedKernel only | Database, repositories, logging, `DateTime.Now`, `double`/`float`, any I/O, data preparation | Golden-data unit tests (known input → expected output from an independent source) |
| **Application** (per module) | `InsightStudio.Modules.<Module>.Application` | Runs use cases; coordinates Domain + Calculation | Commands, queries, handlers, batch step orchestration, validators, DTOs, mappings, pipeline behaviours, service **interfaces** for external things | `RunDailyPerformanceCommand`, `RequestRecalculationCommand`, `GetPortfolioReturnsQuery`, `GetMwrQuery`, `SubmitBenchmarkChangeCommand`, `ApproveChangeRequestCommand`, `GenerateReportCommand`, `ValuationStep`, `TransactionFeedValidator`, `PortfolioReturnDto`, `IFeedReader`, `IReportRenderer`, `ICurrentUserContext`, `IAuditWriter`, `IClock` | Own module Domain, SharedKernel, Calculation, Contracts | SQL, EF `DbContext`, HTTP calls, file paths, Redis, controllers | Unit tests with mocked interfaces (NSubstitute/Moq) |
| **Cross-cutting pipeline behaviours** | `InsightStudio.Application.Common` | Rules every request must pass through | MediatR (or in-house dispatcher) behaviours | `EntitlementBehaviour` (team, delegated, emulated access), `MakerCheckerBehaviour` (commands marked `IRequiresApproval` become a `ChangeRequest` instead of being applied; maker ≠ checker), `AuditBehaviour` (logon, report, download, entitlement and configuration events), `ValidationBehaviour`, `LegalEntityContextBehaviour` (multi-entity / jurisdiction), `ExportEntitlementBehaviour` | SharedKernel, Contracts | Module business rules | Unit tests per behaviour |
| **Contracts** | `InsightStudio.Contracts` | Messages shared between services and modules | Integration events, queue messages, public API contracts | `FeedPromoted`, `BackdatedChangeDetected`, `RecalculationRequested`, `CalcRunPublished`, `ReportRequested`, `ReportCompleted` | Nothing | Logic of any kind | Contract / serialisation tests |
| **Infrastructure** | `InsightStudio.Infrastructure.Persistence` | Database implementation | EF `DbContext` per module schema + configurations, temporal tables, repository implementations, Dapper bulk paths, read-replica query connections, RLS `SESSION_CONTEXT` setter, audit interceptor | `PerformanceDbContext`, `ReferenceDataDbContext`, `PositionRepository`, `BulkPositionWriter`, `ReadReplicaConnectionFactory`, `RlsSessionContextInterceptor`, `AuditSaveChangesInterceptor` | Application, Domain, SharedKernel | Business rules, return calculations, controller code | Integration tests with Testcontainers (SQL Server) |
|  | `InsightStudio.Infrastructure.Ingestion` | Feeds from golden sources | File / API / event feed readers, parsers, Blob raw archive, hash duplicate check | `CustodianCsvFeedReader`, `WealthSpanRelationshipReader`, `FxRateApiReader`, `BlobFeedArchive` | Application, Domain, SharedKernel | Business rules, calculations | Integration tests with sample files |
|  | `InsightStudio.Infrastructure.Messaging` | Reliable events | MassTransit transport, **transactional outbox**, idempotent consumers | `ServiceBusPublisher`, `OutboxConfiguration`, `RecalculationRequestedConsumer` | Application, Contracts | Business rules | Integration tests with Testcontainers (RabbitMQ / Service Bus emulator) |
|  | `InsightStudio.Infrastructure.Reporting` | Documents and exports | PDF rendering from template layout JSON, Excel / CSV export, immutable Blob storage | `QuestPdfReportRenderer`, `TemplateLayoutInterpreter`, `ClosedXmlExporter`, `CsvExporter`, `WormBlobReportStore` | Application, Domain, SharedKernel | Business rules, calculations | Verify snapshot tests |
|  | `InsightStudio.Infrastructure.Identity` | Identity and secrets | Entra ID / WealthSpan SSO token validation, Investec Identity System sync, Key Vault, current-user resolution | `EntraTokenValidator`, `WealthSpanTokenExchange`, `IdentitySystemSyncService`, `HttpCurrentUserContext`, `KeyVaultSecretProvider` | Application, SharedKernel | Business rules | Integration tests |
|  | `InsightStudio.Infrastructure.Caching` | Hot read cache | Redis cache for precomputed periods, invalidated on `CalcRunPublished` | `RedisReturnCache`, `CalcRunPublishedCacheInvalidator` | Application, Contracts | Business rules | Integration tests |
| **API** (read) | `InsightStudio.API` | HTTP entry point for read side | Minimal API endpoints / controllers, middleware, auth and entitlement policies, API versioning (`Asp.Versioning`), OpenAPI, CSP / frame-ancestors for WealthSpan embedding, DI registration | `PerformanceEndpoints`, `ReportEndpoints`, `ExceptionHandlingMiddleware`, `ClientEntitlementHandler`, `Program.cs` | Application, Infrastructure (only in `Program.cs` for DI) | Business logic, calculations, direct `DbContext` use, SQL, PDF rendering | API integration tests (`WebApplicationFactory`) |
| **Admin API** (write) | `InsightStudio.Admin.API` | HTTP entry point for write side | Command endpoints for configuration, approvals, operations and Template Studio; same middleware and policies as API | `ReferenceDataEndpoints`, `BenchmarkEndpoints`, `SplEndpoints`, `TemplateEndpoints`, `ApprovalEndpoints`, `OperationsEndpoints`, `UserAccessEndpoints`, `Program.cs` | Application, Infrastructure (DI only) | Business logic, calculations, direct `DbContext` use, SQL | API integration tests (`WebApplicationFactory`) |
| **Performance Engine** | `InsightStudio.PerformanceEngine` | Entry point for nightly batch and recalculation | Worker host, job schedules, dependency gating, recalc consumers, DI registration | `Program.cs`, `NightlyRunJob`, `RecalculationWorker` | Application, Infrastructure (DI only) | Business logic, calculations | Batch end-to-end test on sample data |
| **Report Worker** | `InsightStudio.ReportWorker` | Entry point for report rendering | Queue consumer, DI registration | `Program.cs`, `ReportRequestedConsumer` | Application, Infrastructure (DI only) | Business logic, calculations | End-to-end test: request → PDF in Blob → `rpt.GeneratedReport` row |
| **Architecture Tests** | `InsightStudio.ArchitectureTests` | Enforce the rules in this table | NetArchTest / ArchUnitNET rules run in CI | `DomainHasNoFrameworkDependencies`, `CalculationIsPure`, `ModulesDoNotReferenceEachOther`, `EndpointsDoNotUseDbContext` | All | — | Build fails on violation |

#### Cross-cutting rules every layer follows

| Rule | Where it is enforced | Scope reference |
| --- | --- | --- |
| Every user request runs as the signed-in user (real user, effective user, emulation session) | `ICurrentUserContext` → `EntitlementBehaviour` → SQL `SESSION_CONTEXT` + Row-Level Security | 2 |
| Configuration changes need approval by a different user | `MakerCheckerBehaviour` + `sec.ChangeRequest` | 2 |
| Logon, report, download, entitlement and configuration events are audited, append-only | `AuditBehaviour`, `AuditSaveChangesInterceptor`, `audit.AuditEvent` | 3 |
| No hardcoded country logic; legal entity and jurisdiction flow through every request and batch run | `LegalEntityContextBehaviour`, `ref` configuration | 4 |
| Only published results are visible (`IsCurrent = 1`); every report records its `CalcRunId` | Read query handlers, `rpt.GeneratedReport` | 3, 14 |
| Every calculation run records its methodology version; old runs are reproducible | `MethodologyRegistry`, `perf.CalcRun` | 1, 10 |
| No event is lost between DB commit and broker | Transactional outbox | 5, 14 |
| Read traffic goes to the read replica | `ReadReplicaConnectionFactory` (`ApplicationIntent=ReadOnly`) | 25 |
| Time comes from `IClock`, never `DateTime.Now` | Architecture tests | 10 |



### Frameworks & Libraries

| Library | Layer | Purpose |
| --- | --- | --- |
| ASP.NET Core 10 | API | HTTP pipeline, routing, middleware |
| MediatR (commercial licence) *or* in-house dispatcher | Application | CQRS mediator |
| FluentValidation | Application | Declarative, spec-traceable validation, including feed data rules |
| Mapperly (replaces AutoMapper) | Application | Compile-time source-generated mapping; no licence cost, no reflection |
| Entity Framework Core 10 | Infrastructure | ORM; temporal table support for as-at history |
| Dapper | Infrastructure | High-volume bulk reads/writes in the nightly run |
| CsvHelper | Infrastructure | Custodian and price feed file parsing |
| MassTransit + RabbitMQ / Azure Service Bus | Infrastructure | Run-step events, late-feed rerun, restatement triggers, report queue; transactional outbox |
| Hangfire or Quartz.NET | Performance Engine | Scheduled nightly batch, retries, dependency gating (not used for scheduled reports - out of scope) |
| Polly | Infrastructure | Retry and circuit breaker for external feeds |
| Microsoft.AspNetCore.Authentication.JwtBearer | API, Admin API | JWT validation (Entra ID / WealthSpan SSO); policy-based staff entitlements |
| Asp.Versioning.Http | API | Versioned governed APIs |
| NetArchTest or ArchUnitNET | Architecture Tests | Enforce layer and module rules in CI |

## Data & Storage

| Technology | Purpose |
| --- | --- |
| SQL Server 2022 / Azure SQL (temporal tables) | Performance store; as-of + as-at history; versioned snapshots |
| Redis | Cache for pre-computed periods and hot API reads |
| Azure Blob Storage | Raw feed archive, generated statements |
| Azure Key Vault | Secrets, keys; Always Encrypted for client PII |

## Reporting

| Technology | Purpose |
| --- | --- |
| QuestPDF | On-demand client and household PDF reports, rendered by the Report Worker (check licence tier by revenue) |
| ClosedXML | Excel exports (entitlement based) |
| CsvHelper | CSV exports (entitlement based) |

Scheduled report runs and email distribution are **out of scope** (scope section 26).

## Orchestration & Observability

| Technology | Project | Purpose |
| --- | --- | --- |
| .NET Aspire | `InsightStudio.AppHost` | Orchestrates Engine, API, DB, Redis, broker locally |
| Aspire ServiceDefaults | `InsightStudio.ServiceDefaults` | OpenTelemetry tracing with run ID per calculation, metrics, health checks |
| Serilog | All services | Structured logs for exceptions and audit events |

## Client Applications

| Technology | Projects | Purpose |
| --- | --- | --- |
| ReactJS | `InsightStudio.Portal` | Staff web app (Wealth Manager, Internal Consultant, Compliance, Marketing): Home, Clients & Households, Performance Analytics, Reports, Template Studio; embeddable in WealthSpan. No client login (out of scope) |
| ReactJS | `InsightStudio.Admin` | Operations / admin app: Reference Data, Benchmarks, SPL, Operations, Audit, Administration, Approvals |

TypeScript API clients are generated from the OpenAPI documents of `InsightStudio.API` and `InsightStudio.Admin.API`.


## Testing

| Library | Test Project | Purpose |
| --- | --- | --- |
| xUnit v3 | All | Test runner |
| FluentAssertions 8 (commercial) *or* Shouldly | All | Readable assertions |
| NSubstitute or Moq | Unit | Mocking at boundaries |
| Microsoft.AspNetCore.Mvc.Testing | Integration | In-process API tests |
| Golden-file calculation tests | Calculation | Known portfolios with expected TWR/MWR from an independent source |
| Verify | Reporting | Snapshot tests for statements and API responses |
| NBomber | Performance | Nightly run volume and restatement timing |

## Developer Tooling

| Tool | Purpose |
| --- | --- |
| Visual Studio 2026 / VS Code with C# Dev Kit | IDE with .NET 10, Aspire support |
| VS Code with ReactJS | IDE with ReactJS support |
| Aspire Dashboard | Local traces, logs, metrics |
| Swagger | API documentation |


## Architecture Decisions

| Decision | Rationale |
| --- | --- |
| Clean Architecture | Domain and calculation logic framework-agnostic and unit-testable |
| Modular monolith (modules per bounded context) | Keeps a large scope manageable; each module owns its schema; can be split into services later |
| Separate Engine, read API, Admin API and Report Worker | One source of truth; independent scaling of batch, read, write and report-rendering load |
| Maker-checker as a pipeline behaviour | Approval rule applied the same way to every configuration change |
| Transactional outbox | Recalculation and publish events are never lost |
| Architecture tests in CI | Layer rules are enforced, not just documented |
| Pure calculation library | Methodology is versioned and golden-tested in isolation |
| Temporal tables for bitemporal data | Native as-at history; supports restatement and frozen statements |
| CQRS | Write path (batch) and read path (reporting) clearly separated |
| `decimal` everywhere | Avoids floating-point drift in returns and money |
| FluentValidation | Validation rules mirror spec vocabulary |
| .NET Aspire | One-command local environment with observable proof of spec behaviour |
| ReactJS | Web for Investec staff roles (no client login in Wave 1) |

