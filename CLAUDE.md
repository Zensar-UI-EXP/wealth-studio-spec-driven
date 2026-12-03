# Wealth Studio

Investec Wealth & Investment **Wealth Performance & Reporting Platform** (InsightStudio), Wave 1: South Africa production, global-ready design. The performance engine calculates returns, contribution, risk and attribution; staff analyse them, build governed report templates and generate client reports.

**Users (staff only, no client login in Wave 1):** wealth managers, internal consultants, compliance, marketing (Portal); operations and administrators (Admin).

## Governing documents (read first)

| Document | What it fixes |
|---|---|
| `.specify/memory/constitution.md` | The rules. **It overrides this file, plans and tasks.** |
| `.specify/memory/tech-stack.md` | Approved stack. New libraries need an ADR |
| `docs/adr/` | Architecture decisions (ADR-001 solution structure, ADR-004 web apps) |

Constitution, tech stack and ADR-001 are copied from `wisapp-30102026` (2026-12-03). If they change there, copy them again.

Key rules from the constitution, in short:
- No code without an approved spec. Every requirement has an ID (`FR-NNN-xx`); tests and code reference it.
- Tests are written from the acceptance criteria **before** the code. Coverage: Domain and Calculation 90%, others 70%.
- `decimal` for all money, prices, rates and returns. Never `double` / `float`.
- The engine is the only source of figures. Frontend and reports never calculate; frontend uses the OpenAPI contract only.
- Nothing country-specific is hard-coded. No client data in logs, URLs or fixtures. Secrets only in Key Vault.
- Out-of-scope items are never built. No speculative features.

## Delivery workflow

Each feature lives in `specs/NNN-feature-name/`. **Stop after each stage and wait for the user to reply "approved".** Record each approval as a row in the spec's **Approvals** table (stage, approver, date, reference). A change to an approved stage is a new dated row.

| # | Stage | Agent | Output |
|---|---|---|---|
| 1 | Spec | `spec` | `spec.md`: summary, clarifications, user stories, FR / NFR with IDs, edge cases, acceptance criteria, out of scope |
| 2 | Design (UI features only) | `design` | Screens in `screens/`: HTML mock-up, PNGs, `screen-spec.md` |
| 3 | Plan | `planner` | `plan.md` (+ `data-model.md`, `contracts/` when needed), checked against the constitution |
| 4 | Tasks | `planner` | `tasks.md`: ordered, tests first, each task names its FR IDs and "done when" |
| 5 | Build | `developer` | Tests, then code, on `feature/NNN-short-name`; PR |
| 6 | QA + verification | `qa-frontend`, `qa-backend` | Test results, evidence, `verification.md` |
| 7 | Release | (user) | Sign-off for Dev release |

- QA failure → back to `developer` → fix → retest. Do not ask for approval until tests pass.
- Requirement change → update `spec.md`, then the affected screens, plan and tasks, then repeat the checks.
- Anything unclear is marked `[NEEDS CLARIFICATION]` and asked, never assumed.

## Screen library

Designs live in `screens/` (see `screens/README.md`), not in the feature folder, so screens are reused across features.
- Reuse an existing screen before creating a new one.
- A change to an approved screen creates a new version; never overwrite an approved version.

## Backend (per ADR-001 and tech-stack)

- .NET 10, C# 14. Modular monolith, Clean Architecture; modules talk only through Contracts.
- Four hosts: Reporting API (read), Admin API (write), Performance Engine, Report Worker. Aspire for local run.
- Controllers in each module's Presentation project. Pure `InsightStudio.Calculation` library for all maths.
- Tests: xUnit v3, Shouldly, NSubstitute, `WebApplicationFactory`, Testcontainers, golden-data calculation tests. Architecture tests enforce the layer rules.

## Frontend (per ADR-004, proposed)

Two Next.js apps, `web/portal` and `web/admin`, each on its own Node App Service. Read the guide bundled with the installed Next.js version (`node_modules/next/dist/docs/`) before using its APIs.

### Components (atomic + shadcn)

- shadcn components in `src/libs/shadcn`, styled with Tailwind. Set the `ui` alias in `components.json` to `@/libs/shadcn`. Wrap them; do not edit them for one-off needs.
- Custom components in `src/components/atoms`, `molecules`, `organisms`, one folder each:
  ```
  src/components/atoms/StatusBadge/
    StatusBadge.tsx
    StatusBadge.module.scss
    index.ts
  ```
- Every custom component has its own SCSS module. No Tailwind in custom components.
- Route pages compose components and stay thin. Page-only pieces stay next to the route.
- Server Components by default; small Client Components only where browser state or events are needed.
- Backend calls only through the TypeScript clients generated from the OpenAPI documents. No business logic in Next.js server code.

### Themes

- Light and dark, extensible to more named themes.
- Colours, spacing and radii are CSS variables in `src/styles/themes/`, read by both Tailwind and SCSS. Never hard-code colours.

### Translation

- next-intl with `en-GB` (default) and `en-ZA`. All user-facing text in `messages/en-GB.json` and `messages/en-ZA.json`.
- Dates, numbers and currency use the active locale. Rounding only at presentation.

### TypeScript

- Strict mode, no `any`.
- Types in `src/types/<feature>.types.ts`, interfaces in `src/interfaces/<feature>.interface.ts`, constants in `src/constants/<feature>.constants.ts` (shared: `common.constants.ts`). Never inside component files.

## Quality

- **Tests:** written first. Playwright for every user-visible behaviour (desktop / mobile, both themes, both locales); Vitest for frontend units; backend as above.
- **Lint:** ESLint + `eslint-plugin-sonarjs` + Prettier (no Sonar server yet). .NET builds with warnings as errors.
- **Code review** before asking for build approval:
  - lint, tests, coverage and production build pass
  - every FR ID has a test
  - follows the constitution, ADRs and the conventions above
  - accessibility (labels, keyboard, contrast in both themes)
  - security (entitlement checked, no secrets, no client data in logs / URLs)
  - performance (no unneeded client components or re-renders)
- **PRs:** one per feature from `feature/NNN-short-name`, linking the spec, with summary, FR IDs covered, test results and screenshots. Repo: `Zensar-UI-EXP/wealth-studio-spec-driven` on GitHub; base branch `main`.

## Folders

```
.specify/memory/    constitution, tech stack
docs/adr/           architecture decisions
specs/NNN-name/     spec, plan, tasks, verification per feature
screens/            versioned screen library
templates/          templates for the files above
src/                .NET: Hosts, Modules, Calculation, BuildingBlocks (ADR-001)
web/                Next.js apps: portal, admin
agents/             Python + LangGraph agents (ADR-001 row 12)
tests/              .NET test projects; e2e Playwright tests; evidence
deploy/             infrastructure and pipelines
```
