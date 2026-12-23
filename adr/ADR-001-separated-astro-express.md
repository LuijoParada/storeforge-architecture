# ADR-001: Separated Astro Hybrid SSR Storefront and Express 5 API

- **Status:** Accepted
- **Date:** 2026

## Context
StoreForge needed a fast, SEO-friendly storefront for product discovery alongside a robust, auditable backend capable of handling Stripe payments, webhooks, background workers, and LLC accounting — with a clear roadmap toward white-label multi-storefront deployments.

## Options Considered
1. **Single full-stack meta-framework (Next.js or Astro API routes):** Faster initial scaffolding and shared TypeScript types, but couples UI lifecycles, rendering runtimes, and financial backend jobs into one process.
2. **SPA (React/Vue) + Express API:** Clean backend boundary, but weaker SEO and higher client JavaScript payload for content-heavy e-commerce pages.
3. **Separated Astro 7 (Hybrid SSR) + Express 5 API (Chosen):** Two independent applications communicating over HTTP behind a single Nginx origin.

## Decision
Build the storefront/admin UI in **Astro 7 (`output: 'static'` + `@astrojs/node` standalone)** and the entire commerce engine in **Express 5 + TypeScript + Prisma 7**.

## Consequences
### Positive
- **Single financial authority:** All pricing, payment transitions, webhooks, and ledger rules live in one API process. Frontends cannot bypass or duplicate business logic.
- **Minimal client JS & strong SEO:** Public storefront pages ship minimal JavaScript, and static routes are edge-cacheable.
- **White-label ready:** Multiple storefronts or a dedicated standalone admin SPA can consume the same API without touching payment or accounting logic.
- **Independent deployment & redesigns:** Visual overhauls in Astro carry zero risk of regressing Stripe capture or ledger code.

### Trade-offs & Mitigations
- **Two build/runtime pipelines:** Mitigated by unified Docker Compose orchestration and a single GitHub Actions deploy workflow.
- **Cross-boundary type duplication:** DTO interfaces are maintained at the API client boundary (`shopApi.ts`); mitigated by keeping API contracts small and stable.
- **Complex interactive admin screens:** Highly dynamic admin views (product wizard, accounting) require more vanilla TypeScript DOM orchestration than React/Svelte. When the admin panel splits into a standalone app during multi-store evolution, adopting a UI framework exclusively for the admin panel becomes trivial while keeping the storefront lightweight.