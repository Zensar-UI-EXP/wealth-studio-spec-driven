# Wealth Studio

Wealth Studio is where wealth managers build client wealth reports. AI agents help with layout, covers and content; designers set up the templates; compliance approves each version before release. Clients view their approved reports.

**Users:** wealth managers, report designer, compliance, operations (period close), clients.

Built from scratch. Do not use or reference other project folders (e.g. `wealth-insights-studio-*`); requirements come only from the stories.

## Stack (Dev)

- Frontend: Next.js + React + TypeScript, on its own Node App Service
- Backend: C# / .NET Web API, on its own App Service
- Data: Azure SQL, Blob Storage, Storage Queues
- Workers: Python Azure Functions
- Auth: Microsoft Entra ID

Read the guide bundled with the installed Next.js version (`node_modules/next/dist/docs/`) before using its APIs. It may differ from what you know.

Azure DevOps is not used. Stories are given in chat and saved under `stories/`. The GitHub repo is not created yet: work locally and skip PR creation until it exists.

## Delivery workflow

Every story goes through six stages. **Stop after each stage and wait for the user to reply "approved".** Never start the next stage without it.

| # | Stage | Agent | Output |
|---|---|---|---|
| 1 | Story | (main session) | `stories/STORY-xxx.md` with acceptance criteria |
| 2 | Design | `design` | HTML mock-up + PNG per affected screen |
| 3 | Spec | `spec` | One `spec.md` per affected screen |
| 4 | Develop | `developer` | Code + tests on a feature branch |
| 5 | QA | `qa-frontend`, `qa-backend` | Test results + evidence |
| 6 | Acceptance | (user) | Final sign-off for Dev release |

- After an approval, record it in the story's **Approvals** table (stage, date, approver).
- QA failure → back to `developer` → fix → retest. Do not ask for approval until tests pass.
- Requirement changes → update the story, then the affected designs and specs, then repeat the checks.

## Frontend conventions

### Components (atomic + ShadCN)

- ShadCN components live in `src/libs/shadcn`, styled with Tailwind. Set the `ui` alias in `components.json` to `@/libs/shadcn`. Do not edit them for one-off needs; wrap them instead.
- Custom components live in `src/components/atoms`, `molecules` and `organisms`, one folder per component:
  ```
  src/components/atoms/StatusBadge/
    StatusBadge.tsx
    StatusBadge.module.scss
    index.ts
  ```
- Every custom component has its own SCSS module. No Tailwind in custom components.
- Route pages compose components; keep them thin. Page-only pieces stay next to the route.
- Server Components by default. Use Client Components only where browser state or events are needed, and keep them small.

### Themes

- Light and dark, built so more named themes can be added.
- Colours, spacing and radii are CSS variables in `src/styles/themes/`. Tailwind (ShadCN) and SCSS modules both read the same variables. Never hard-code colours.

### Translation

- next-intl with locales `en-GB` (default) and `en-ZA`.
- All user-facing text goes in `messages/en-GB.json` and `messages/en-ZA.json`. No hard-coded strings in components.
- Dates, numbers and currency use the active locale's formatting.

### TypeScript

- Strict mode. No `any`.
- Types in `src/types/<feature>.types.ts`.
- Interfaces in `src/interfaces/<feature>.interface.ts`.
- Constants in `src/constants/<feature>.constants.ts`; shared ones in `src/constants/common.constants.ts`.
- Never define types, interfaces or constants inside component files.

## Quality

- **Tests:** Playwright for every user-visible behaviour, including desktop/mobile, both themes and both locales. Backend tests per `qa-backend`.
- **Lint:** ESLint with `eslint-plugin-sonarjs` (no Sonar server yet), plus Prettier.
- **Code review** before asking for implementation approval:
  - lint, tests and production build all pass
  - follows the conventions above
  - accessibility (labels, keyboard, contrast)
  - security (no secrets, input validated, auth checked)
  - performance (no unneeded client components or re-renders)
- **PRs:** once the GitHub repo exists, one PR per story from `feature/STORY-xxx-short-name`, with the story link, a summary, the test results and screenshots.

## Folders

```
stories/            one file per story
screens/            versioned screen library (design + spec)
templates/          story and spec templates
src/web/            Next.js app
src/api/            .NET API
src/workers/        Python Azure Functions
tests/              Playwright + backend tests, evidence
```

## Rules

- Dev only. No real client data; use generated test data.
- No secrets in code or files. Use placeholders that point to Key Vault.
- External integrations not yet confirmed are stubbed behind interfaces.
