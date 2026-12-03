# Wealth Performance & Reporting Platform Constitution

Investec Wealth & Investment, Wave 1 (South Africa production, global-ready design).

## Article I – Spec First
1. No code without an approved spec.md in specs/NNN-feature/.
2. Every requirement has an ID; tests and code reference the FR ID.
3. Out-of-scope items are never built.

## Article II – Separation of Compute and Presentation
1. The Performance Engine is the single source of truth for every published return, contribution, risk and attribution figure. 
2. Eximius is not a source of published figures.
3. Reporting API, Report Studio, WealthSpan module and all future consumers (Investec Online, Ask Henry) only read engine results; they never calculate or adjust them.
3. On-demand figures (custom date ranges, money-weighted return toggled into a report) are produced by an engine service, never by the reporting layer or frontend.
4. Templates and report settings change presentation only, never calculation logic or results.
5. Frontend talks to backend only via the OpenAPI contract.

## Article III – Clean Architecture
1. Domain and Calculation projects have no framework dependencies.
2. Dependencies point inward only: 
   - API/Infrastructure → Application → Domain.
3. The calculation library is pure functions: same input, same output.
4. No jurisdiction, currency or entity is hard-coded; South Africa is configuration. 
5. New jurisdictions are onboarded by configuration, not code change.


## Article IV – Financial Correctness
1. `decimal` for all money, prices, exchange rates and returns. `double`/`float` forbidden.
2. Rounding only at presentation, never mid-calculation. 
3. Time-weighted return: daily valuations, geometrically linked, at eight levels (instrument, asset class, sector, account, portfolio, wealth component, client, household). Net of fees from account level upward; instrument level gross of client fees; embedded fees never deducted twice.
4. Money-weighted return: internal rate of return at client and household level only. When it does not converge, Modified Dietz is used and labelled as such; it is never shown as an internal rate of return.
5. Conventions: Actual/365; no annualising for periods under one year; income counts in the paying holding's return; corporate actions create no artificial flows. Cash-flow timing (proposed: inflows start of day, outflows end of day) is fixed in the methodology document.
6. Each view has one reporting currency for totals and returns; split views show local and offshore sub-totals in their own currency.
7. Client-controlled assets are excluded from performance and standard allocation.
8. Safety, Prosperity and Legacy: whole fund to one component, wealth-manager override wins, switches recorded as flows between components; no component money-weighted return or benchmark. 

## Article V – Data Integrity and Audit
1. Snapshots, published results and issued reports are immutable; changes create new versions. Issued reports are preserved exactly as issued. 
2. Every fact is bitemporal (as-of, as-at).
3. Classifications and wealth-component assignments are effective-dated and applied point in time; past returns are not restated on reclassification. 
4. Household composition changes trigger recalculation as a new result version; prior versions are kept. 
5. Every published number traces to run ID, data version, calculation version and configuration version. 
6. Missing or stale price, exchange rate or valuation: never defaulted or guessed. The figure is flagged and qualified (or marked unavailable) and does not block report generation. Carry-forward is allowed only where the approved methodology defines it (e.g. non-daily assets), and is always flagged. 
7. Source-data clean-up is Investec's; the platform validates, flags and reports gaps, it does not repair source data. 

## Article VI – Test-First
1. Tests are written from spec acceptance criteria before implementation.
2. Every calculation feature has golden-data tests from an independent source: hand-worked cases and the reference calculation harness. There is no parallel run; Eximius comparisons are used only where methods match. 
3. Integration tests use Testcontainers; no shared test databases.
4. Minimum coverage: Domain and Calculation 90%, others 70%.
5. Calculation tests cover edge cases explicitly: no-convergence internal rate of return, zero or negative values, partial periods, household composition change, reclassification, missing prices.

## Article VII – Security and Privacy
1. Client data access is entitlement-checked at the API on every request, by role and book of business. Identity source is [NEEDS CLARIFICATION]. 
2. Personal data is encrypted at rest and in transit; secrets only in Key Vault; workloads use managed identity.
3. No client data in logs, URLs or test fixtures. Masked production data is used only inside Investec environments, as approved. 
4. Hosting and data residency follow Investec's data-protection ruling. 

## Article VIII – Observability and Operations
1. Every batch step emits OpenTelemetry traces with run ID.
2. Every data-quality exception goes to the exception queue with rule, severity, reason and owner. 
3. Failures are isolated per account; one bad account never stops the run.
4. The nightly run processes previous-day (T-1) data; no intraday calculation in Wave 1. Recalculation is incremental. 
5. Environments, availability and recovery follow Investec Group standards. 

## Article IX – Simplicity
1. Use the approved tech stack (docs/tech-stack.md) on Investec's Azure tenant; new libraries need an ADR. Azure services stay indicative until the architecture session confirms them. 
2. Data is received through interfaces or event messaging only. 
3. Reuse existing WealthSpan capabilities; do not rebuild WealthSpan portfolio views. 
4. No speculative features or abstractions beyond the current spec. 
5. Prefer framework features over custom code.

## Governance
- The constitution overrides plans and tasks.
- Where this constitution and an Investec answer conflict, the latest written Investec answer wins and the constitution is amended.
- Amendments need architect approval, a version bump and a dated changelog.

Version: 1.1 | Ratified: [date] | Last amended: [date]

---
