# Curated Pattern: Streamed Offline-Key Encrypted Backups & Restore Verification

This snippet illustrates the core pipeline used in production to back up PostgreSQL and uploaded media to Cloudflare R2 **without ever writing unencrypted dumps to disk or storing the decryption key on the server**.

## 1. Streamed Encryption & Verified Upload Pattern (Bash)

```bash
#!/usr/bin/env bash
set -Eeuo pipefail
umask 077

# Public key only (age1...); private key never exists on the production VPS.
# Loaded from root-only (0600) environment file.
: "${AGE_RECIPIENT:?missing AGE_RECIPIENT}"
: "${RCLONE_REMOTE:?missing RCLONE_REMOTE}"

STAMP="$(date -u +%Y-%m-%d_%H%M)"
WORK_DIR="$(mktemp -d /var/tmp/sf-backup.XXXXXX)"
trap 'rm -rf "$WORK_DIR"' EXIT

DB_FILE="${WORK_DIR}/db_${STAMP}.dump.age"
FILES_FILE="${WORK_DIR}/files_${STAMP}.tar.age"

# Stream compressed pg_dump directly into age encryption (zero plaintext on disk)
docker exec storeforge_db sh -c 'pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc --no-owner' \
  | age -r "$AGE_RECIPIENT" -o "$DB_FILE"

# Guard against silently truncated dumps
[[ $(stat -c %s "$DB_FILE") -gt 1024 ]]

# Stream product media + private receipts into age encryption
tar -C /var/www/storeforge-data -cf - uploads private \
  | age -r "$AGE_RECIPIENT" -o "$FILES_FILE"

upload_and_verify() {
  local src="$1" dest="$2" local_size remote_size
  local_size=$(stat -c %s "$src")
  rclone copyto "$src" "${RCLONE_REMOTE}/${dest}" --s3-no-check-bucket --retries 5
  remote_size=$(rclone lsf --format s "${RCLONE_REMOTE}/${dest}" --s3-no-check-bucket)
  [[ "$remote_size" == "$local_size" ]]
}

upload_and_verify "$DB_FILE" "db/daily/${STAMP}.dump.age"
upload_and_verify "$FILES_FILE" "files/daily/${STAMP}.tar.age"

# Dead Man's Switch heartbeat (alerts externally if backup stops running)
[[ -n "${HEARTBEAT_URL:-}" ]] && curl -fsS -m 15 --retry 3 "$HEARTBEAT_URL" >/dev/null
```

## 2. Isolated Restore Verification Pattern

To guarantee backups are genuinely restorable without risking production data, the quarterly drill script:
1. Reads the `age` private key into memory via `read -rs` (never saved to disk or history) and decrypts the latest R2 artifact via process substitution (`age -d -i <(printf '%s\n' "$AGE_KEY")`).
2. Launches an ephemeral PostgreSQL container matching production's exact image with `--network none`.
3. Runs `pg_restore --no-owner --exit-on-error` and prints a table-by-table row count comparison (`User`, `Product`, `ProductVariant`, `Order`, `Payment`, `Refund`, `LedgerEntry`) against live production before destroying the ephemeral container in an `EXIT` trap.