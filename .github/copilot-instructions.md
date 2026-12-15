# Review instructions: atlas-shop

Monorepo: Angular 19 web client (`apps/web`, standalone, signals), Node 22 API without a
framework (`apps/api`), shared TypeScript library (`libs/shared`). Full rules:
`docs/architecture.md`. Comment only on real defects in the changed lines. Never comment on
formatting (prettier runs in CI). Ignore `dist/`, `scenarios/`, `scripts/`.

Start every comment with a severity tag: [BLOCKER], [MAJOR], [MINOR] or [NITPICK].

## Security (BLOCKER)

- Flag any secret, key or token committed in source, even if it looks like a test value.
- Every API route must be guarded with `requireRole`. A route without it is a BLOCKER.
- Every API handler that reads a body or query must run the module's `*.validation.ts` in the
  controller before calling the service. Compare with the sibling routes of the same controller.

## Money (BLOCKER)

- Money is an integer number of minor units. Never use floating point on amounts.
- Amounts are computed with the helpers in `libs/shared/src/money.ts` and
  `libs/shared/src/pricing/discount.ts` (`add`, `multiply`, `allocate`, `percentDiscountAmount`,
  rounding half away from zero). A percentage applied with a plain `* value / 100` is a defect,
  because it can return a fraction of a minor unit.
- Tests that only use round numbers do not prove rounding. Ask for a case such as 1999 at 7%.

## Angular web (MAJOR)

- Container / presenter split: containers inject services and stores, presenters use
  `input()` / `output()` only and never inject a service. A component that injects a service
  and renders its own template inside a feature that uses this split is a MAJOR finding.
- Every `subscribe(` in a component or container is scoped with
  `takeUntilDestroyed(this.destroyRef)`, wherever it is called.
- Stores follow `apps/web/src/app/features/orders/orders.store.ts`: expose read-only signals
  (`asReadonly()` or `computed`), never the writable `signal()`, and update state with a new
  array or object (`update`), never by mutating in place (`list[i] = x`, `push`, `unshift`).
  Stores never call the router or show notifications.
- No user-visible string is hard-coded in a template or a component. Use the `translate` pipe
  with a key. The three dictionaries `en.json`, `fr.json`, `de.json` must keep the same keys.

## Tests (MAJOR)

- A new service or store without a spec file is MAJOR. A missing test for a one-line change is
  a NITPICK.

## Do not report

- `apps/api/src/lib/router.ts` uses `any` on purpose.
- Naming, import order and comment wording are NITPICK at most.
