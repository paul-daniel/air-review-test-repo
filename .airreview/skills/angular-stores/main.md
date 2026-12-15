---
name: angular-stores
description: how feature stores hold and expose state
applyTo: "apps/web/**/*.store.ts, apps/web/**/*.store.spec.ts, apps/web/**/*.container.ts"
---
# Feature stores (Angular)

The reference implementation is `apps/web/src/app/features/orders/orders.store.ts`. Compare
every store in the change with it before judging.

## Rules

- A store is an `@Injectable({ providedIn: 'root' })` class built on signals.
- It keeps its writable signals **private** and exposes read-only views: `computed(...)` or
  `signal.asReadonly()`. Exposing a public `signal()` lets any component overwrite the state.
- State is replaced, never mutated. `this.rows.update((list) => [row, ...list])`, not
  `list[index] = row`, `list.push(x)` or `list.unshift(x)`. In-place changes are invisible
  to signal equality and to `OnPush` components.
- It exposes `async` methods for loading and saving. It never calls the router and never shows a
  notification. The container does both.
- A new store comes with a spec file.

## Bad and good

```ts
// bad: public writable signal, in-place mutation
readonly rows = signal<Row[]>([]);
save(row: Row) { const list = this.rows(); list[0] = row; list.unshift(row); }

// good: private signal, read-only view, new array
private readonly rowsState = signal<Row[]>([]);
readonly rows = this.rowsState.asReadonly();
save(row: Row) { this.rowsState.update((list) => [row, ...list.filter((r) => r.id !== row.id)]); }
```

Severity: MAJOR. A missing spec for a new store: MINOR.
