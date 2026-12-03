# ADR-001: Solution structure (per-module template)

**Status:** Proposed, not approved | **Date:** 2026-11-19 | **Proposed by:** Gaurav (template), adapted by Srinivas Seela |
**Approver:** architect, [NEEDS CLARIFICATION: name] | **Affects:** `.specify/memory/tech-stack.md`, `docs/architecture.md`

## Context

Gaurav proposed a .NET solution layout: a modular monolith in which every module has five projects, hosts are empty
shells, and modules talk only through Contracts. His example uses Ledger and Portfolios modules.

Three documents describe the structure today, and they do not agree:

| Document | Says |
|---|---|
| `tech-stack.md` | Modular monolith. Four deployable services: Performance Engine, Reporting API (read), Admin API (write), Report Worker. Domain and Application per module; Infrastructure shared by concern (Persistence, Ingestion, Messaging, Reporting, Identity, Caching) |
| `docs/architecture.md` §1.1 | "Each module is a separately deployable service" (microservices) |
| Gaurav's template | Modular monolith. One API host and one worker host. Five projects per module, including Infrastructure and Presentation |

The constitution fixes these points, and the structure must respect them:
- II.1: one source for every published figure;
- III.1 and III.3: Domain and Calculation are framework-free, and calculation is pure functions;
- III.4: no hard-coded jurisdiction;
- I.3: out-of-scope items are never built.

## Decision (proposed)

Adopt Gaurav's per-module template, with the changes below for this project's scope and constitution.

| # | Topic | Gaurav's template | Proposed for InsightStudio | Why |
|---|---|---|---|---|
| 1 | Module shape | Domain, Application, Infrastructure, Presentation, Contracts | **Adopt** | More concrete than `tech-stack.md`. Contracts-only access between modules, enforced by architecture tests |
| 2 | Architecture style | Modular monolith | **Adopt.** Correct `architecture.md` §1.1 to "each module can be split out later" | Agrees with the `tech-stack.md` decisions table |
| 3 | Hosts | `Host.Api` and `Host.Workers` | **Keep our four hosts** (decided 2026-11-19, Srinivas Seela), each an empty shell in Gaurav's style: `Host.ReportingApi` (read), `Host.AdminApi` (write), `Host.PerformanceEngine`, `Host.ReportWorker` | Independent scaling of read, write, batch and rendering (`tech-stack.md` decisions table). Each host registers only the module endpoints it serves |
| 4 | Calculation | Calculators inside module Domain (`DriftCalculator`) | **Keep `InsightStudio.Calculation`** as one pure project. The Performance and Analytics modules' Application projects reference it. No calculators in module Domains | II.1, III.3. One versioned methodology (`MethodologyRegistry`) |
| 5 | Infrastructure | One project per module | **Per module** for that module's database context, repositories and queries. **Shared** technical pieces go in `BuildingBlocks/Infrastructure.Core` (SQL and row-level security, outbox and inbox, caching, telemetry, identity) and in edge projects (feed readers, QuestPDF renderer) | Each module owns its schema (agrees with `tech-stack.md`); shared code is written once |
| 6 | Modules | Ledger, Portfolios and about 20 planned modules (Orders, Fees, KYC, Brokers…) | **Our 11 modules** from `tech-stack.md`: ReferenceData, ClientModel, Spl, Ingestion & DataQuality, Operations, Performance, Benchmark, Analytics, Reporting & Templates, Security & Entitlements, Audit. **Drop** Ledger, Transactions, Fees, Orders, Rebalancing, KYC/AML, Brokers, Notifications | I.3 (out of scope); scope statement |
| 7 | Isolation context | `ITenantContext` | **`ILegalEntityContext`** (legal entity and jurisdiction) | III.4; `LegalEntityContextBehaviour` in `tech-stack.md` |
| 8 | Read models | Projections for read-heavy modules | **Adopt** for Reporting and Performance reads, together with Redis | `architecture.md` §1.4 |
| 9 | Deployment | Regional stamps in, eu, us, sg | **South Africa only.** Keep the stamp layout ready, but build no other regions | Wave 1 scope; global-ready design (constitution header) |
| 10 | Gateway | Later (YARP or APIM) | **Later** (decided 2026-11-19, Srinivas Seela). Added for the real project once more than one public host is exposed; product (YARP or APIM) chosen then. `architecture.md` §1.8 to say "later" | Matches Gaurav's growth path |
| 11 | API style | Controllers | **Controllers** (decided 2026-11-19, Srinivas Seela). Endpoints live in each module's Presentation project, registered with `AddApplicationPart`. `tech-stack.md` to drop "Minimal API endpoints" | One style across modules |
| 12 | AI agents | Not covered | A top-level `agents/` folder, outside the .NET solution: Python + LangGraph hosted agents in Foundry (decided 2026-11-18). They call only the hosts' public APIs, never module internals | `docs/ai-agents-discovery.md` §10.3a |

### Proposed tree (collapsed)

```
InsightStudio/
├── InsightStudio.sln, Directory.Build.props, Directory.Packages.props
├── src/
│   ├── Hosts/            Host.ReportingApi, Host.AdminApi, Host.PerformanceEngine, Host.ReportWorker, AppHost (Aspire)
│   ├── Modules/          <Module>/{Domain, Application, Infrastructure, Presentation, Contracts} × 11
│   ├── Calculation/      InsightStudio.Calculation (pure, versioned)
│   └── BuildingBlocks/   SharedKernel, Application.Abstractions, Infrastructure.Core, ServiceDefaults
├── tests/                Architecture.Tests, <Module>.UnitTests, <Module>.IntegrationTests, Calculation.GoldenTests, Scenarios.Tests
├── agents/               Python + LangGraph (own tests, own pipeline)
├── web/                  Portal, Admin (React)
└── deploy/               bicep, pipelines
```

Dependency rules: Gaurav's §9, plus:
- only Performance and Analytics Application reference `Calculation`;
- `Calculation` references SharedKernel only;
- `agents/` references nothing in `src/`.

## Consequences

- `tech-stack.md`: replace the solution structure and layers tables, and add the `agents/` and `web/` folders.
- `architecture.md` §1.1: correct it to a modular monolith that can be split later. §1.8: the API gateway is added later.
- `tech-stack.md` API layers: Controllers only.
- Architecture tests gain new rules: the five-project shape, Contracts-only access between modules, no calculators outside `Calculation`.
- POC code (`poc/`) is not restructured. It is never promoted (POC constitution P-I.2).
- Implementation starts with a spec, and its tests come first (SDD and TDD).

## Decisions needed before approval

1. The architect approver.
2. ~~The hosts.~~ Decided 2026-11-19 (Srinivas Seela): our four hosts, not Gaurav's two. (row 3)
3. ~~Controllers or Minimal APIs.~~ Decided 2026-11-19: Controllers. (row 11)
4. ~~The gateway.~~ Decided 2026-11-19: later, for the real project. (row 10)
5. Gaurav to confirm the changes in rows 3 to 7.

## Notes

- Numbering: no ADRs existed before this one. The parked UI ADRs (Next.js, shadcn/ui, frontend tests) and the agent
  ADRs will take the next numbers.
