# 02 — Payments, Concurrency & Financial Accounting

Handling money in e-commerce introduces race conditions that simple CRUD tutorials ignore: webhooks can arrive out of order, be duplicated, or fail completely; a customer might click "Cancel" at the exact millisecond a background worker attempts to capture funds.

StoreForge addresses this with **pessimistic row locking, idempotent state transitions, active reconciliation, and an append-only ledger**.

---

## Order Lifecycle State Machine

Every order transition passes through a single centralized service (`orderStateService`) that:
1. Opens a PostgreSQL transaction and locks the target order row (`SELECT ... FOR UPDATE`).
2. Validates that the requested transition is legal from the current state.
3. Treats repeated identical transitions as **idempotent no-ops**.
4. Appends an immutable audit entry (`OrderEvent`) recording the actor, reason, and timestamp.

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: Checkout Created (PaymentIntent: manual capture)

    PENDING_PAYMENT --> AUTHORIZED: Bank Authorizes Funds (30-min Free Cancel Window Opens)
    PENDING_PAYMENT --> EXPIRED: Unpaid After 15 min (PaymentIntent Canceled in Stripe)

    AUTHORIZED --> CANCELED: Customer Cancels Within 30-min Window (Void Authorization)
    AUTHORIZED --> PAID: Background Job Captures Funds After 30 min

    PAID --> IN_PRODUCTION: Sent to Fulfillment (POD / In-House Stock)
    PAID --> REFUNDED: Admin Full Refund

    IN_PRODUCTION --> SHIPPED: Tracking Number Added (Notification Email Sent)
    SHIPPED --> DELIVERED: Fulfillment Confirmed

    IN_PRODUCTION --> REFUNDED: Exception / Dispute Refund
    DELIVERED --> REFUNDED: Post-Delivery Refund
```

---

## Manual Capture & Active Reconciliation Flow

Webhooks are **never treated as the sole source of truth**. If a Stripe webhook is delayed or lost during a network blip, `paymentSync` proactively reconciles state directly against Stripe's API at three trigger points: when viewing the order, when resuming payment, and immediately before expiring an unpaid order.

```mermaid
flowchart TD
    Checkout["Customer Submits Checkout"] --> Calc["Backend Calculates Totals in Integer Cents<br/>Snapshots Prices, Costs, Variant & Address"]
    Calc --> PI["Create Stripe PaymentIntent<br/>capture_method = manual"]
    PI --> Pay["Customer Pays via Stripe Payment Element<br/>(Card Data Never Touches Backend)"]

    Pay --> AuthEvent{"Payment Authorized"}
    AuthEvent -->|"Primary Path"| Webhook["Signed Stripe Webhook<br/>payment_intent.amount_capturable_updated"]
    AuthEvent -->|"Fallback Path (Lost Webhook)"| Reconcile["paymentSync Active Reconciliation<br/>(On Order View / Resume / Pre-Expiry)"]

    Webhook --> Lock["PostgreSQL Transaction<br/>SELECT ... FOR UPDATE (Row Lock)"]
    Reconcile --> Lock

    Lock --> Idem{"Already in Target State?"}
    Idem -->|"Yes"| NoOp["Safe No-Op (Idempotent)"]
    Idem -->|"No"| Transition["Update Order → AUTHORIZED<br/>Write OrderEvent Audit Log"]

    Transition --> Window{"30-Minute Window"}
    Window -->|"Customer Cancels"| Cancel["Cancel PaymentIntent in Stripe<br/>Order → CANCELED (Zero Fee)"]
    Window -->|"Window Elapses"| Worker["1-Min Scheduler Captures Payment<br/>Order → PAID"]

    Worker --> Ledger["Auto-Post Accounting Entries<br/>Sales + Stripe Fees (Unique sourceKey)"]
```

---

## Financial Integrity & Accounting Engine

StoreForge includes an internal accounting module designed for real LLC bookkeeping rather than ad-hoc order sums:

- **Integer-Cent Arithmetic:** All currency calculations execute strictly in integer cents (`toCents` / `fromCents`) to eliminate IEEE-754 floating-point drift (`0.1 + 0.2 !== 0.3`).
- **Immutable Order Snapshots:** When an order is placed, product titles, variant attributes, retail prices, unit costs, and shipping addresses are snapshotted onto the order. Editing catalog prices later never alters historical orders or margins.
- **Append-Only Ledger:** Accounting entries (`LedgerEntry`) are never hard-deleted. Corrections are recorded as explicit void/reversal entries, preserving a complete audit trail.
- **Idempotent Auto-Posting:** Automated entries for captured sales, Stripe processing fees, and refunds carry a deterministic unique `sourceKey`. Retried webhooks or reconciliation jobs can never double-book revenue or refunds.
- **US State Nexus Monitoring:** The admin dashboard aggregates sales thresholds by destination state to trigger proactive sales-tax *nexus* alerts.
- **Safe Accounting Exports:** Accountant CSV/ZIP exports escape spreadsheet formula prefixes (`=`, `+`, `-`, `@`) to prevent CSV Formula Injection in Excel/Sheets, and uploaded expense receipts live in a private disk volume served exclusively through authenticated admin endpoints.