# StoreForge — E-Commerce Platform Architecture & Case Study

> **Live Interactive Demo:** [https://storeforge.space](https://storeforge.space) *(Stripe Sandbox enabled — test the full checkout and 30-minute free cancellation flow)*  
> **Note on Source Code:** StoreForge is a production-ready, white-label e-commerce platform whose source code lives in a private repository to protect intellectual property. This public repository documents the real system architecture, engineering trade-offs (ADRs), security defense-in-depth, and operational patterns running in production.

---

## Executive Summary

**StoreForge** is a full-stack, white-label e-commerce platform designed to support both **Print-on-Demand (POD)** and **in-house inventory** workflows. Built from scratch to handle real financial transactions safely, it pairs a fast, SEO-friendly hybrid SSR storefront with a layered TypeScript API, an internal double-traceability accounting ledger, and hardened self-hosted Linux infrastructure.

### Key Engineering Highlights
- **Financial Concurrency & Safety:** Stripe manual capture with a **30-minute free cancellation window**, integer-cent arithmetic, pessimistic row locking (`SELECT ... FOR UPDATE`), idempotent state transitions, and 3-point active reconciliation so lost webhooks never desync an order.
- **Append-Only Accounting Engine:** Automatic ledger entries for sales, payment fees, and refunds guarded by unique idempotency keys (`sourceKey`), void-instead-of-delete immutability, private receipt storage, US state sales-tax *nexus* alerts, and formula-injection-safe CSV exports.
- **Defense-in-Depth Infrastructure:** 6 distinct security layers — Cloudflare Edge (WAF, Turnstile, Zero Trust Access on `/admin`), UFW locked exclusively to Cloudflare IP ranges with automated drift monitoring, non-root Docker containers (`cap_drop: ALL`), strict active CSP, magic-bytes upload validation with EXIF stripping, and centralized PII log redaction.
- **Zero-Trust Encrypted Backups & DR:** Daily streamed `age` encryption to Cloudflare R2 with 30-day Object Lock (private key kept strictly offline), Dead Man's Switch heartbeats, and an automated isolated PostgreSQL restoration test script.
- **White-Label & Bilingual by Design:** Tokenized light/dark theme system, brand configuration isolated from business logic, and typed ES/EN internationalization with strict key parity.

---

## System Topology

```mermaid
flowchart LR
    Client["Browser / Customer"] -->|HTTPS| CF["Cloudflare Edge<br/>DNS · WAF · Origin CA<br/>Turnstile · Zero Trust (/admin)"]
    CF -->|"HTTPS Full (strict)<br/>Cloudflare IPs Only (UFW)"| Nginx["Nginx Reverse Proxy<br/>TLS · Real-IP · Strict CSP"]

    subgraph VPS["Hetzner ARM VPS (Ubuntu 24.04 LTS · Hardened SSH & Fail2ban)"]
        Nginx -->|"/"| Astro["Astro 7 Frontend<br/>Hybrid SSR · Non-Root Container<br/>127.0.0.1:4321"]
        Nginx -->|"/api/"| Express["Express 5 API<br/>TypeScript · Layered Architecture<br/>Non-Root Container · 127.0.0.1:3000"]
        Nginx -->|"/uploads/"| Disk["Static Media Volume<br/>WebP · EXIF-Stripped"]

        Astro -.->|"Internal Docker Network (SSR)"| Express
        Express -->|"Isolated Docker Network<br/>(No Published Ports)"| PG[("PostgreSQL 15<br/>Prisma 7 · Row Locking")]
        Express --> PrivateDisk["Private Receipts Volume<br/>API-Authenticated Admin Only"]
    end

    Express <-->|"Manual Capture & Webhooks"| Stripe["Stripe API"]
    Express -->|"Transactional Email (SMTP)"| Resend["Resend"]
    VPS -->|"Daily Streamed age Encryption"| R2["Cloudflare R2<br/>30-Day Object Lock"]
    VPS -->|"Heartbeats & Redacted Alerts"| Ops["Better Stack · Telegram<br/>Uptime Kuma (SSH Tunnel)"]
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Astro 7 (Hybrid SSR with `@astrojs/node`), TypeScript, Scoped CSS with white-label theme tokens, Typed ES/EN i18n |
| **Backend** | Node.js 22, Express 5, TypeScript, Prisma 7 (`pg` adapter), `sharp` (WebP + EXIF strip), `nodemailer` (SMTP), `helmet`, `express-rate-limit` |
| **Database** | PostgreSQL 15 (ACID transactions, `SELECT ... FOR UPDATE` row-level locking, versioned Prisma migrations) |
| **Payments & Auth** | Stripe Payment Element (manual capture + webhooks + reconciliation), `HttpOnly` JWT cookies, Google OAuth, Cloudflare Turnstile |
| **Infrastructure & Security** | Docker & Docker Compose (non-root containers, `cap_drop: ALL`), Nginx, Ubuntu 24.04 ARM (Hetzner), UFW, Fail2ban, Cloudflare (Proxy, WAF, Zero Trust Access) |
| **Operations & CI/CD** | GitHub Actions (pre-deploy DB backups + atomic migrations), Dependabot, `age` + `rclone` → Cloudflare R2 (Object Lock), Better Stack, Uptime Kuma, Telegram alerts |

---

## Documentation Index

### Architecture & Engineering Deep Dives
| Document | Focus |
| :--- | :--- |
| [01 — System Architecture & CI/CD](docs/01-system-architecture.md) | Network boundaries, hybrid SSR vs CSR request flow, layered backend design, and safe deployment pipeline |
| [02 — Payments, Concurrency & State Machine](docs/02-payments-and-state-machine.md) | Order lifecycle state machine, 30-minute manual capture flow, row locking, webhook reconciliation, and append-only ledger |
| [03 — Security Defense-in-Depth](docs/03-security-defense-in-depth.md) | All 6 security layers from Cloudflare Edge to browser CSP, PII redaction, and safe DOM rendering rules |
| [04 — Production Operations & Disaster Recovery](docs/04-operations-and-dr.md) | Offline-key `age` encrypted backups, R2 Object Lock, isolated PostgreSQL restore testing, and alerting |
| [05 — Scaling & Decoupling Strategy](docs/05-scaling-and-evolution.md) | Concrete inventory of current single-VPS couplings and the step-by-step path to multi-store and horizontal scale |

### Architecture Decision Records (ADRs)
- [ADR-001: Separated Astro SSR Storefront and Express 5 API](adr/ADR-001-separated-astro-express.md)
- [ADR-002: Stripe Manual Capture (30-Min Window) with Active Reconciliation](adr/ADR-002-manual-capture-and-reconciliation.md)
- [ADR-003: Integer-Cent Pricing, Order Snapshots, and Append-Only Accounting Ledger](adr/ADR-003-append-only-accounting-ledger.md)
- [ADR-004: Pragmatic Single-VPS Deployment & In-Process Scheduled Jobs](adr/ADR-004-in-process-jobs-and-single-vps.md)

### Curated Infrastructure & Security Patterns
- [`patterns/docker-compose.sanitized.yml`](patterns/docker-compose.sanitized.yml) — Hardened non-root container definitions and network isolation
- [`patterns/nginx-security-headers.conf`](patterns/nginx-security-headers.conf) — Active strict Content Security Policy and browser hardening headers
- [`patterns/backup-pipeline-overview.md`](patterns/backup-pipeline-overview.md) — Streamed zero-plaintext-on-disk backup and isolated restore verification pattern

---

## Try the Live Demo

1. Visit **[https://storeforge.space](https://storeforge.space)** — switch between **Light / Dark mode** and **EN / ES** in the navigation bar.
2. Browse products, select variants (cut, size, color), and add items to the cart.
3. Proceed to Checkout and complete a test order using Stripe's sandbox card (`4242 4242 4242 4242`, any future expiry, any 3-digit CVC).
4. Observe the **Authorized** state with the live **30-minute free cancellation window** before automatic capture occurs.

<!--
## Visual Walkthrough
Uncomment once screenshots are added to assets/screenshots/ (see assets/screenshots/README.md):

| Storefront (Dark Mode) | Checkout & Manual Capture |
| :---: | :---: |
| ![Storefront Dark](assets/screenshots/01-storefront-dark.png) | ![Checkout Flow](assets/screenshots/02-checkout-flow.png) |

| Admin Dashboard & Nexus Alerts | Append-Only Accounting Ledger |
| :---: | :---: |
| ![Admin Dashboard](assets/screenshots/03-admin-dashboard.png) | ![Accounting Ledger](assets/screenshots/04-accounting-ledger.png) |
-->

---

## Author & Contact

Designed, built, and operated end-to-end by **Luis Parada** (Full-Stack & DevOps/Cloud Engineer).

- **Live Project:** [storeforge.space](https://storeforge.space)
- **GitHub:** [github.com/\LuijoParada\>](https://github.com/LuijoParada)
- **LinkedIn:** [https://www.linkedin.com/in/luis](https://www.linkedin.com/in/luis-jos%C3%A9-parada-7091b9110/)