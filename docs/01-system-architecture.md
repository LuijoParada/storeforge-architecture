# 01 — System Architecture & CI/CD Pipeline

StoreForge is architected as **two independent applications** communicating strictly over HTTP behind a single origin:
- **Storefront & Admin UI (`Astro 7`, Hybrid SSR):** Fast HTML delivery, zero unnecessary client JS, bilingual UI, and admin views.
- **Core Commerce API (`Express 5` + `TypeScript`):** Single source of truth for pricing, order state transitions, Stripe payments, accounting, authentication, and background jobs.

---

## Request Routing Flow (SSR vs. Client-Side Requests)

Because both the storefront and the API are exposed under the same domain via Nginx, browser sessions work cleanly with `HttpOnly` + `SameSite=Lax` cookies without complex cross-origin cookie configurations.

```mermaid
flowchart TD
    User["User Browser"] -->|"HTTPS Request"| Edge["Cloudflare Edge Proxy"]
    Edge -->|"Verified Cloudflare IP Only"| UFW["UFW Firewall<br/>(Ports 80/443 restricted)"]
    UFW --> Nginx["Nginx Reverse Proxy"]

    Nginx -->|"GET /shop/*, /checkout, /admin"| Astro["Astro 7 (127.0.0.1:4321)<br/>Hybrid SSR"]
    Nginx -->|"/api/* (Browser fetch)"| Express["Express 5 API (127.0.0.1:3000)<br/>X-Forwarded-For replaced by Real IP"]
    Nginx -->|"/uploads/*"| Static["Static WebP Assets<br/>1-year immutable cache + nosniff"]

    Astro -->|"Prerendered Static Page<br/>(Home, FAQ, Policies, Cart)"| User
    Astro -->|"Dynamic SSR Page (21 routes)<br/>Internal Docker HTTP (BACKEND_URL)"| Express

    Express --> PG[("PostgreSQL 15<br/>Internal Docker Network Only")]
```

### Why Hybrid SSR?
- **Static by default (`output: 'static'`):** Marketing, FAQ, About, and Legal pages compile to pure HTML and are cached aggressively at the Cloudflare edge.
- **On-demand SSR (`export const prerender = false`):** Catalog, product details, checkout, customer profile, and `/admin` routes render fresh data on each request by calling Express over Docker's private bridge network.
- **Zero frontend trust:** Astro's middleware only checks for cookie *presence* to perform fast redirects. Every security and authorization decision (session validity, email verification, admin role) is strictly enforced by Express on every API call.

---

## Backend Layered Architecture

The Express 5 API enforces clear separation of concerns so domain logic can be invoked identically by HTTP endpoints, webhooks, and scheduled background jobs:

```text
Incoming HTTP Request
   │
   ▼
routes/         URL mapping + middleware chain (auth, admin guard, Turnstile, rate limits)
   │
   ▼
controllers/    HTTP translation layer (parses inputs, validates payloads, maps domain errors to 4xx)
   │
   ▼
services/       Pure business logic (pricing, order state machine, Stripe adapter, ledger, notifications)
   │            Zero knowledge of req/res — directly reusable by background jobs and tests
   ▼
config/db.ts    Prisma 7 client (pg adapter) ──► PostgreSQL 15
```

Supporting modules:
- `payment/paymentProvider.ts`: Provider-agnostic payment interface (Stripe is one implementation; adding alternative gateways does not modify order logic).
- `storage/storage.ts`: Storage abstraction (currently local disk volumes; ready for an R2/S3 driver without changing callers).
- `jobs/`: In-process scheduled runners (1-minute order expiration/capture loop; daily unverified account cleanup; toggleable via `ORDER_JOBS=off`).

---

## Safe CI/CD Deployment Pipeline

Deployments run automatically on pushes to `main` via GitHub Actions over SSH using a dedicated least-privilege `deployer` user. The pipeline is designed so **a failed build or failed database migration never disrupts the live site**.

```mermaid
flowchart TD
    Push["git push → main"] --> GHA["GitHub Actions SSH Deploy<br/>(Dedicated 'deployer' user)"]
    GHA --> Pull["git pull --ff-only origin main"]
    Pull --> Backup["Pre-Deploy pg_dump (.sql.gz)<br/>Atomic temp write · Retains last 10"]
    Backup --> Build["docker compose build<br/>(Live containers untouched)"]
    Build --> Migrate["Run Prisma Migrations on NEW Image<br/>docker compose run --rm express_backend pnpm db:migrate"]

    Migrate -->|"Migration Fails"| Abort["Abort Deploy (Exit != 0)<br/>Live Site Keeps Running Previous Version"]
    Migrate -->|"Migration Succeeds"| Swap["docker compose up -d<br/>Replace Running Containers"]

    Swap --> Health["Verify All 3 Containers Running<br/>(DB, Backend, Frontend)"]
    Health -->|"Any Container Unhealthy"| Logs["Dump Last 50 Logs & Fail Job"]
    Health -->|"All Running"| Prune["Prune Dangling Images &<br/>Build Cache > 7 Days"]
```

### Dependency Hygiene
- **Dependabot** runs monthly with grouped minor/patch PRs across backend npm, frontend npm, Docker base images, and GitHub Actions workflows — keeping noise low while security alerts fire immediately.