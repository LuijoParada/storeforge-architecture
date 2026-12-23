# ADR-003: Integer-Cent Pricing, Order Snapshots, and Append-Only Accounting Ledger

- **Status:** Accepted
- **Date:** 2026

## Context
Standard e-commerce databases often compute financial reports on the fly by summing `Order` rows joined with current `Product` prices. This breaks as soon as product prices change, refunds occur, processing fees vary, or business expenses and owner draws need to be reported for LLC accounting.

## Decision
1. Represent and compute all monetary amounts strictly as **integer cents** (`toCents` / `fromCents`).
2. **Snapshot** item names, variant descriptions, unit prices, unit costs, and shipping addresses onto each order at checkout time.
3. Implement an **append-only accounting ledger (`LedgerEntry`)** where:
   - Sales, Stripe fees, and refunds are posted automatically using deterministic unique `sourceKey` constraints.
   - Manual expenses (with private receipt attachments) and owner contributions/draws live in the same ledger.
   - Entries are **never deleted**; corrections are recorded via explicit void/reversal entries.

## Consequences
### Positive
- **Auditability & accountant readiness:** Financial history remains immutable even when catalog prices or product structures evolve.
- **Zero floating-point errors:** Eliminates penny-rounding discrepancies in tax, fee, and margin calculations.
- **Idempotent financial posting:** Duplicate webhooks or retried reconciliation loops cannot create duplicate revenue or refund entries thanks to the unique `sourceKey` constraint.

### Trade-offs & Mitigations
- **Slightly larger schema and storage footprint:** Order snapshots duplicate small text/numeric fields per line item — negligible storage cost in exchange for strict historical correctness.
- **No "quick edit" on mistaken manual entries:** Admins must void and re-enter mistakes rather than overwriting rows. This is an intentional safeguard that preserves bookkeeping integrity.