# 05 — Scaling & Decoupling Strategy

StoreForge intentionally launches as a **modular single-VPS deployment**: low operational cost, minimal latency, and simple debugging. However, every tight coupling to the single-server topology has been explicitly mapped ahead of time so the platform can evolve toward **multi-store white-label tenancy** and **horizontal scaling** without a rewrite.

---

## Phased Evolution Path

```mermaid
flowchart LR
    P0["Current State<br/>Single VPS · Modular Monolith<br/>Astro + Express + Postgres + Local Disk"] --> P1["Phase 1: Object Storage<br/>Swap storage driver to R2/S3<br/>CDN-backed media domain"]
    P1 --> P2["Phase 2: Managed / Dedicated DB<br/>Move Postgres to Private Network<br/>(Zero Prisma code changes)"]
    P2 --> P3["Phase 3: Decoupled Compute<br/>Separate Frontend & API Hosts<br/>Private Network + Shared SSR Header"]
    P3 --> P4["Phase 4: Horizontal & Multi-Store<br/>Redis Rate-Limit Store · Leader-Only Jobs<br/>Tenant-Scoped storeId & Per-Brand Stripe"]
```

---

## Explicit Coupling Inventory & Migration Plan

| Area | Current Single-VPS Coupling | What Breaks When Separating | Engineered Resolution |
| :--- | :--- | :--- | :--- |
| **SSR → API Calls** | Astro calls Express over Docker's bridge (`http://ecommerce_backend:3000`) | Docker container DNS does not cross hosts | Point `BACKEND_URL` to API over a private network (Hetzner Private Network / WireGuard) or HTTPS with a Cloudflare Access Service Token |
| **Browser API Calls** | Relative `fetch('/api/...')` routed by Nginx under one domain | Moving API to `api.domain.com` impacts cookies & CORS | Keep `/api/` proxied at the frontend edge so browser behavior stays identical, or configure shared-domain cookies + `CORS_ORIGINS` |
| **Product Media** | Local volume shared between Express (writes) and Nginx (serves `/uploads/`) | Separate frontend host lacks backend disk | Implement R2/S3 driver behind the existing `storage/storage.ts` interface and serve via CDN domain |
| **Private Receipts** | Local private disk directory (`RECEIPTS_DIR`) | Multi-replica backends need shared access | Move to a private R2 bucket behind the same storage abstraction |
| **SSR Rate-Limit Bypass** | Express exempts private IPs from catalog rate limits (Docker SSR traffic) | Public or routed SSR calls would be throttled as a single visitor | Replace IP check with a shared internal secret header (`X-Internal-Token`) |
| **Rate-Limit State** | In-memory store inside `express-rate-limit` | Multiple API replicas maintain independent counters | Plug in a shared Redis/Valkey store |
| **Scheduled Jobs** | In-process `setInterval` workers for order capture/expiry | Multiple API replicas duplicate work (row locks already prevent double charges) | Run jobs on a single designated replica (`ORDER_JOBS=off` already implemented) or coordinate via `pg_try_advisory_lock` |
| **Brand & Payment Config** | Environment variables + `config/brand.ts` for one store | Multi-store needs per-tenant domains, themes, Stripe accounts, and ledgers | Scope tables by `storeId`, load store config dynamically, and resolve Stripe credentials per tenant via existing `paymentProvider` interface |

---

## Already Prepared in the Current Codebase
- **Strict API Authority:** The storefront owns zero pricing or state logic, allowing frontends to be replaced, duplicated, or themed freely.
- **Provider Interfaces:** Both payment processing (`paymentProvider.ts`) and file storage (`storage.ts`) sit behind clean TypeScript interfaces.
- **Worker Isolation Toggle:** `ORDER_JOBS=off` already allows disabling background workers on stateless API replicas.
- **Multi-Origin Ready:** `CORS_ORIGINS` already supports comma-separated origin lists.