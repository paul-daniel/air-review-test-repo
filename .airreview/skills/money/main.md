---
name: money
description: how amounts, percentages and rounding are computed
applyTo: "libs/shared/**, apps/api/src/**, apps/web/src/app/features/orders/**"
---
# Money

An amount is an integer number of **minor units** (cents). A percentage is a human percentage
(15 means 15 %). Both rules come from `docs/architecture.md`.

## Rules

- Compute amounts only with the helpers of `libs/shared/src/money.ts` (`add`, `subtract`,
  `multiply`, `multiplyRate`, `allocate`) and `libs/shared/src/pricing/discount.ts`
  (`percentDiscountAmount`). Rounding is half away from zero, done once, at the end.
- A result that can be a fraction of a minor unit is a defect. Applying a percentage with a
  plain `amount * rate / 100` gives `139.93` for an amount of `1999` at `7 %`. Use
  `percentDiscountAmount(amount, rate)`.
- Never format or parse an amount by hand. Use the shared `format` helper.
- Allocating an amount over several parts goes through `allocate`, so the parts add up exactly.

## How to check a change

1. Find every place the change multiplies or divides an amount.
2. Ask whether the result is always an integer. If not, it must go through a rounding helper.
3. A spec that uses only round numbers does not prove the rounding. A good spec uses a value such
   as `1999` at `7 %` and `1` at `50 %`.

## Bad and good

```ts
// bad: 1999 * 7 / 100 = 139.93
const feeMinor = baseMinor * ratePercent / 100;
// good
const feeMinor = percentDiscountAmount(baseMinor, ratePercent);
```

Severity: float or fractional result BLOCKER or CRITICAL. A missing rounding spec MINOR.
