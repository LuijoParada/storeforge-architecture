# 04 — Production Operations & Disaster Recovery

A backup that has never been tested is not a backup. StoreForge treats operational resilience as a core feature rather than an afterthought.

---

## Encrypted Offsite Backup & Verification Flow

Backups execute daily at `07:15 UTC` via a low-priority `systemd` timer (`Nice=10`, `IOSchedulingClass=idle`) so they never contend with storefront traffic.

```mermaid
flowchart LR
    subgraph VPS["Production VPS (No Private Key Present)"]
        PG[("PostgreSQL 15<br/>pg_dump -Fc")] -->|"Stream Pipe"| Age1["age Asymmetric Encryption<br/>(Public Key Only)"]
        Files["Uploads + Private Receipts<br/>tar stream"] -->|"Stream Pipe"| Age2["age Asymmetric Encryption<br/>(Public Key Only)"]
    end

    Age1 -->|"rclone copyto +<br/>Remote Size Verification"| R2["Cloudflare R2 Bucket<br/>Daily: 35d · Monthly: 400d<br/>30-Day Object Lock (Immutable)"]
    Age2 -->|"rclone copyto +<br/>Remote Size Verification"| R2

    R2 -->|"Success"| HB["Better Stack Heartbeat<br/>(Dead Man's Switch)"]
    VPS -.->|"Any Failure (trap ERR)"| TG["Instant Telegram Alert"]

    subgraph Drill["Quarterly Isolated Restore Drill"]
        R2 -->|"Download Latest Dump"| Decrypt["Prompt Offline Private Key<br/>(Memory-Only, Never Saved)"]
        Decrypt --> TempPG[("Ephemeral Postgres Container<br/>--network none")]
        TempPG --> Verify["Automated Row-Count Diff<br/>vs. Live Production Tables"]
    end
```

### Key Security Properties of the Backup Pipeline
1. **Zero Plaintext on Disk:** `pg_dump` and `tar` pipe directly into `age -r <public-key>`, writing only ciphertext to temporary working storage before upload and cleanup (`umask 077` + `EXIT` trap).
2. **Compromise-Resistant Confidentiality:** Only the `age` **public key** resides on the server. The private key is stored offline (password manager + physical backup). Even root compromise on the VPS cannot decrypt historical backups.
3. **Ransomware-Resistant Immutability:** The Cloudflare R2 bucket enforces a **30-day Object Lock** policy, and the server's R2 API token is IP-restricted and scoped strictly to that bucket. Even a stolen token cannot delete recent backups.
4. **Post-Upload Verification & Dead Man's Switch:** Every uploaded artifact is checked for exact byte-size parity against the local encrypted file. On success, the script pings a Better Stack heartbeat URL — if the job silently fails to start or the server dies, Better Stack raises an outage alert automatically.

---

## Automated Restore Verification

Every quarter, an automated restore test script validates end-to-end recoverability **without touching the live database**:
1. Downloads the latest encrypted database dump and file archive from R2.
2. Reads the `age` private key securely from interactive input (`read -rs`, unset on exit, never written to disk or shell history).
3. Spins up an ephemeral PostgreSQL container matching production's exact Docker image with `--network none`.
4. Restores the dump with `--exit-on-error` and prints a side-by-side row count comparison across core tables (`User`, `Product`, `ProductVariant`, `Order`, `Payment`, `Refund`, `LedgerEntry`) plus total restored file count.
5. Destroys the temporary container and temporary workspace automatically.

---

## Monitoring & Maintenance Cadence

| Mechanism | Purpose | Alert Channel |
| :--- | :--- | :--- |
| **Better Stack (External)** | Monitors public `/api/health` + daily backup heartbeat | Email / Incident Alert |
| **Uptime Kuma (Internal)** | Local service monitoring, accessible strictly over SSH local port forwarding (no public port) | Telegram |
| **Application 5xx Middleware** | Redacted runtime error notifications for unexpected backend failures | Telegram |
| **Cloudflare IP Drift Timer** | Weekly audit comparing official Cloudflare CIDRs vs. UFW and Nginx | Telegram |
| **Unattended Upgrades** | Automated OS security patches with scheduled `08:30 UTC` reboots and unused kernel cleanup | Local logs / Reboot check |