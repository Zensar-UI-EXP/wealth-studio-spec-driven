# ADR-004: Web apps in Next.js with shadcn/ui

**Status:** Proposed, not approved | **Date:** 2026-12-03 | **Proposed by:** Mohamed P |
**Approver:** architect, [NEEDS CLARIFICATION: name] | **Affects:** `.specify/memory/tech-stack.md` (Client Applications, Testing, Developer Tooling)

## Context

- `tech-stack.md` lists both web apps (`InsightStudio.Portal`, `InsightStudio.Admin`) as ReactJS, with no framework, component library, styling, translation or frontend test tooling decided.
- ADR-001 parked the UI decisions (Next.js, shadcn/ui, frontend tests) for later ADRs.
- Constitution IX.1: new libraries need an ADR. II.5: the frontend talks to the backend only through the OpenAPI contract.

## Decision (proposed)

| # | Topic | Choice | Why |
|---|---|---|---|
| 1 | Framework | **Next.js** (React, TypeScript strict) for Portal and Admin | Routing, server rendering, streaming and layouts out of the box (IX.5) |
| 2 | Hosting | Each app on its **own Node App Service**, separate from the .NET hosts | Full Next.js features; scales apart from the APIs |
| 3 | Backend access | Only through TypeScript clients **generated from the OpenAPI documents** of the Reporting API and Admin API. No business logic or calculation in Next.js server code | II.3, II.5 |
| 4 | Components | **shadcn/ui** in `src/libs/shadcn` (Tailwind). Custom components in an atomic structure: `atoms`, `molecules`, `organisms` | Accessible primitives we own as source; one place for custom reuse |
| 5 | Styling | Custom components use **SCSS modules**, one per component. shadcn keeps Tailwind | Clear split between generated and custom code |
| 6 | Themes | Light and dark from shared **CSS variables** (design tokens), read by Tailwind and SCSS; more named themes can be added without code changes | III.4 spirit: configuration, not code |
| 7 | Locale | **next-intl** with `en-GB` and `en-ZA`. All copy in message files; dates, numbers and currency formatted per locale | Regional formatting for South Africa; global-ready |
| 8 | Code layout | `src/types`, `src/interfaces`, `src/constants` as separate files per feature | Consistency across both apps |
| 9 | Tests | **Playwright** (end to end, responsive, themes, locales) and **Vitest** (units; already chosen in ADR-002 for the POC) | Same JavaScript test runner as the POC |
| 10 | Quality | **ESLint** with `eslint-plugin-sonarjs`, Prettier. SonarQube to be connected when available | No Sonar server yet |

## Consequences

- `tech-stack.md`: Client Applications become Next.js + shadcn/ui; add the rows above to Testing and Developer Tooling.
- Two more deployables (Portal and Admin Node App Services) in `deploy/`.
- Team needs Next.js, Tailwind and SCSS skills.
- The installed Next.js version may differ from what people know: read its bundled docs before using an API.

## Open questions

1. Scope statement lists "Multi Language: excluded unless confirmed". `en-GB` / `en-ZA` is regional formatting of English only; confirm this is acceptable.
2. Shared UI between Portal and Admin: one shared package (e.g. `web/packages/ui`) or copies per app? Proposed: shared package once the second app starts (IX.4).
3. Approver name.

## Approval

| Decision | By | Date |
|---|---|---|
| – | – | – |
