# Identity card: atlas-shop

<!--
  Read by air-review before every review, from the TARGET branch (a pull request cannot
  change the rules that judge it). Keep it short, about 1,500 tokens. Detail belongs in a
  skill (.airreview/skills/<name>/main.md), loaded only when the change touches its files.
-->

## What this repository is

Back-office monorepo of the atlas-shop e-commerce platform:

- `apps/web`: Angular 19 client (standalone components, zoneless, signals).
- `apps/api`: Node 22 HTTP API without a framework. One module per domain.
- `libs/shared`: pure TypeScript domain library used by both. Money lives here.

Money is an integer number of minor units, never a float. Full architecture:
[docs/architecture.md](docs/architecture.md).

## Where to look when a change touches...

| Area | Paths | Read first | Why it matters |
| --- | --- | --- | --- |
| Orders and pricing | `apps/api/src/modules/orders`, `apps/api/src/modules/pricing`, `libs/shared/src/pricing`, `apps/web/src/app/features/orders` | `libs/shared/src/money.ts`, `libs/shared/src/pricing/discount.ts`, `apps/web/src/app/features/orders/orders.store.ts` | Totals round once, in minor units, with the shared helpers. The orders store is the reference store. |
| Authentication and roles | `apps/api/src/middleware`, `apps/api/src/modules/auth`, `apps/web/src/app/core/guards` | `apps/api/src/middleware/auth.middleware.ts` | Every API route is protected by `requireRole`. The web side never decides authorization alone. |
| Translations | `apps/web/src/assets/i18n/*.json`, `apps/web/src/app/core/i18n` | `apps/web/src/assets/i18n/en.json` | `en.json` is the source of truth. The three files keep the same keys. |
| API module structure | `apps/api/src/modules/<name>` | `apps/api/src/modules/customers` | controller, service, repository, each with dto, validation and spec files. |
| Pipeline and tooling | `azure-pipelines.yml`, `tsconfig.base.json`, `package.json` | `azure-pipelines.yml` | A change here affects every pull request. Ask for a second human reviewer. |

## Non-negotiable rules (short form, details in the skills)

- `libs/shared` imports nothing from `apps/*`. `apps/web` and `apps/api` never import each other.
- Web features follow the container / presenter split. Presenters never inject services.
- Every `subscribe(` in a component is scoped with `takeUntilDestroyed(this.destroyRef)`.
- Money goes through `@atlas/shared` helpers. No float arithmetic on amounts. See skill `money`.
- Stores expose read-only signals and replace state, never mutate it. See skill `angular-stores`.
- No user-visible string is hard-coded. See skill `i18n`.
- Every API route is guarded and validates its input. See skill `api-security`.

## How this team grades findings

| The team considers... | Severity |
| --- | --- |
| Money computed outside the shared helpers, authorization missing on a route, secret in code | BLOCKER |
| Fractional minor units in a result, input not validated on a public route | CRITICAL |
| Unscoped subscription, in-place store mutation, hard-coded string, i18n key missing in one language | MAJOR |
| Presenter injecting a service, missing spec for a new service or store | MINOR |
| Naming, import order, comment wording | NITPICK (never blocks) |

## Do not report

- `apps/api/src/lib/router.ts` uses `any` on purpose (generic route registry). Known and accepted.
- Formatting: prettier runs in CI.
- Anything under `dist/`, `scenarios/` or `scripts/`.

## Owners

- Orders, pricing, shared library: platform team.
- Web client: web team.
- Pipeline and air-review configuration: devops team.
