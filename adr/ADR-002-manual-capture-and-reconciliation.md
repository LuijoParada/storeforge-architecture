# ADR-002: Stripe Manual Capture (30-Min Window) with Active Reconciliation

- **Status:** Accepted
- **Date:** 2026

## Context
In Print-on-Demand and made-to-order e-commerce, customer mistakes (wrong size, wrong shipping address, buyer's remorse within minutes) are expensive once a charge settles and fulfillment starts — standard refunds still incur non-refundable payment processing fees. Additionally, relying solely on Stripe webhooks introduces silent failure modes if a webhook is dropped or delayed during deployments.

## Decision
1. Create Stripe `PaymentIntent` objects with `capture_method: 'manual'`.
2. When authorized, transition the order to `AUTHORIZED` and grant a **30-minute free cancellation window**. If the customer cancels within the window, the authorization is voided in Stripe with zero processing fee.
3. After 30 minutes, a background worker captures the authorized payment and transitions the order to `PAID`.
4. Guard every transition with PostgreSQL row-level locking (`SELECT ... FOR UPDATE`) and idempotent state checks.
5. Implement `paymentSync` **active reconciliation** against Stripe's API whenever an order is viewed, payment is resumed, or before the 15-minute unpaid expiration job runs.

## Consequences
### Positive
- **Better UX & lower fee loss:** Customers can self-cancel mistakes effortlessly without support tickets or lost Stripe fees.
- **Resilience to webhook failures:** Even if every webhook fails temporarily, orders self-heal on read or before expiry.
- **Race-condition safety:** Simultaneous webhook delivery, customer cancellation, and scheduled capture serialize safely on the locked order row without double-charging or corrupting state.

### Trade-offs & Mitigations
- **Higher state complexity:** Adds `AUTHORIZED` and `EXPIRED` states compared to direct immediate capture. Mitigated by centralizing all transitions in a single audited state machine (`orderStateService` + `OrderEvent`).
- **Background worker dependency:** Delayed capture requires a reliable scheduler. Mitigated by running the capture sweep every minute with row-level idempotency and alerting on runtime 5xx errors.