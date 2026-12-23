# 03 — Security: Defense-in-Depth Architecture

StoreForge applies **defense in depth** across 6 independent layers. Every layer assumes the previous one could be misconfigured or bypassed.

---

## Request Security Inspection Flow

```mermaid
flowchart TD
    Req["Incoming Internet Traffic"] --> L1["Layer 1: Cloudflare Edge<br/>Proxy · WAF Rate Limit · TLS Full (Strict) · HSTS<br/>Turnstile (Auth) · Zero Trust OTP (/admin & /api/admin)"]

    L1 --> L2["Layer 2: VPS Network & OS<br/>UFW: Ports 80/443 Allow ONLY Cloudflare CIDRs<br/>Direct Origin IP Requests → Timeout<br/>SSH Key-Only (No Root) · Fail2ban · Auto Security Patches"]

    L2 --> L3["Layer 3: Nginx Reverse Proxy<br/>Trusted CF-Connecting-IP Extraction<br/>Replaces X-Forwarded-For (Anti-Spoofing)<br/>Strict Active CSP + Security Headers on Pages"]

    L3 --> L4["Layer 4: Express API & Application<br/>Helmet · Strict CORS · Per-Endpoint Rate Limits<br/>HttpOnly/Secure/SameSite=Lax Cookies · RBAC<br/>Stripe Signature Verification · Magic Bytes Upload Check"]

    L4 --> L5["Layer 5: Hardened Containers<br/>Non-Root UID (node) · cap_drop: ALL<br/>no-new-privileges · 127.0.0.1 Bind Only<br/>PostgreSQL Unexposed Outside Docker Bridge"]

    L5 --> L6["Layer 6: Data & Privacy Controls<br/>Centralized PII Redaction in Logs & Alerts<br/>Local SVG Data URI Avatars (Zero PII Leak)<br/>Offline-Key Encrypted R2 Backups (30-Day Lock)"]
```

---

## Layer-by-Layer Controls

### 1. Edge Layer (Cloudflare)
- **Origin Cloaking & Strict TLS:** All DNS records are proxied; Cloudflare communicates with Nginx using `Full (strict)` TLS backed by a Cloudflare Origin CA certificate, `Always Use HTTPS`, HSTS (6 months), and minimum TLS 1.2.
- **Zero Trust Access for Admin:** Both `/admin` and `/api/admin` sit behind Cloudflare Zero Trust Access (Email One-Time PIN with `HttpOnly`, `SameSite=Lax`, and browser Binding Cookie) — adding an infrastructure authentication wall *before* requests ever reach application code.
- **Bot & Abuse Mitigation:** Cloudflare Turnstile protects registration, login, and password recovery; Edge rate limiting throttles abusive traffic to `/api/` and `/shop` before it consumes VPS resources (excluding the Stripe webhook endpoint).

### 2. Server & Network Layer (Ubuntu 24.04 ARM)
- **Origin IP Lockdown:** UFW denies all incoming traffic by default. Ports `80/443` accept connections **exclusively from official Cloudflare IPv4/IPv6 ranges**. Direct probes against the VPS IP drop silently.
- **Automated Cloudflare IP Drift Monitoring:** A weekly cron job safely refreshes Nginx's `real_ip` list (with automatic `nginx -t` validation and rollback on failure), while a separate `systemd` timer audits UFW rules against Cloudflare's published ranges and alerts via Telegram if firewall updates are required.
- **SSH Hardening:** Configured via `/etc/ssh/sshd_config.d/00-hardening.conf` (lexicographically ordered before cloud-init defaults) enforcing `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, and `PermitRootLogin no`, reinforced by `fail2ban` (`sshd` + `recidive` jails) and unattended OS security updates.

### 3. Container Isolation Layer
- Both frontend and backend containers run as unprivileged user `node` (UID 1000) with `security_opt: [no-new-privileges:true]` and `cap_drop: [ALL]`.
- Application source code in `/app` is root-owned (read-only to the app runtime); only mounted upload/receipt directories are writable.
- Application ports bind strictly to `127.0.0.1`; PostgreSQL publishes **zero host ports** and is reachable only over Docker's internal bridge network.

### 4. Application & Browser Layer
- **Anti-Spoofing IP Chain:** Nginx overwrites `X-Forwarded-For` with the validated real client IP (`TRUST_PROXY_HOPS=1`), ensuring external attackers cannot spoof private IPs to bypass Express rate limiters (which exempt internal Docker SSR calls).
- **Active Strict CSP:** Enforced on storefront/admin HTML via Nginx (`Content-Security-Policy`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`), whitelisting only Stripe, Google Identity, Cloudflare Turnstile, and Cloudflare Web Analytics.
- **XSS Prevention Policy:** All user- or database-derived values in the frontend render via `textContent`, `createElement`, or strict HTML escaping; embedded JSON scripts escape `<` as `\u003c`.
- **Safe File Handling:** Uploads validate actual file signatures (*magic bytes*), not extensions. Product images are re-encoded to WebP via `sharp` to strip EXIF/GPS metadata and served with `X-Content-Type-Options: nosniff`.

### 5. Privacy & Observability Hygiene
- **Centralized Log Redaction (`safeLog`):** Before errors hit stdout or Telegram alerts, a redaction utility masks email addresses, phone numbers, JWTs, API keys (Stripe/Resend/Telegram), and embedded URL credentials.
- **Zero Third-Party Avatar Leaks:** User initial avatars are generated locally as inline SVG Data URIs instead of calling external avatar APIs with customer names.