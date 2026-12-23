# ADR-004: Pragmatic Single-VPS Deployment & In-Process Scheduled Jobs

- **Status:** Accepted
- **Date:** 2026

## Context
Early-stage platforms frequently over-engineer infrastructure (Kubernetes, separate managed Redis clusters, distributed job queues, microservices) before having traffic that justifies the cost and operational burden — slowing down shipping and increasing failure modes for a solo engineer.

## Decision
1. Deploy the entire stack (Nginx, Astro SSR, Express API, PostgreSQL 15) on a single hardened **Hetzner ARM VPS** using Docker Compose behind Cloudflare.
2. Execute periodic jobs (1-minute order expiration/capture loop and daily unverified account cleanup) **in-process** within Express rather than introducing Redis + BullMQ initially.
3. Build clear escape hatches from day one: `ORDER_JOBS=off` flag, row-level locking on all job queries, and clean payment/storage interfaces.

## Consequences
### Positive
- **Predictable, ultra-low infrastructure cost** with sub-millisecond local network latency between Astro SSR, Express, and PostgreSQL.
- **Simple operations:** One server to harden, patch, monitor, and back up, leaving engineering bandwidth for security, financial reliability, and product polish.
- **Zero wasted abstractions:** Every external service (Cloudflare, R2, Resend, Stripe, Better Stack) is chosen where it removes real operational risk.

### Trade-offs & Mitigations
- **Single point of hardware failure:** Mitigated by daily offline-key encrypted backups to R2 with 30-day Object Lock, tested quarterly restoration, and documented server provisioning runbooks.
- **Horizontal scaling limit:** Running multiple API replicas would duplicate in-process job sweeps and split in-memory rate limits. Mitigated by documenting the exact decoupling checklist in [`docs/05-scaling-and-evolution.md`](../docs/05-scaling-and-evolution.md) and keeping `ORDER_JOBS=off` + row locking ready for multi-instance deployment.