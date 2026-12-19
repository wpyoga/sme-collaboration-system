# 16 — Deployment, Operations and Maintenance

**Status:** Proposed engineering handover; not an executed deployment.  
**Audience:** Implementers, system operators and company owner.  
**Dependencies:** Documents 01–15, especially 03, 04, 11, 12, 14 and 15.  
**Scope:** Single-company, self-hosted installation; production pilot and subsequent extensions.

## 1. Purpose and operating principles

The system is intended to become the daily communication and durable technical knowledge repository of an industrial service company. Loss of the system must not imply loss of years of customer history. Operations therefore prioritize recoverability, confidentiality, simplicity and predictable maintenance over theoretical availability or infrastructure sophistication.

Confirmed product direction: self-hosted, open-source core; mobile-friendly browser/PWA; informal technician discussions and curated articles; historical evidence preservation; AI optional and post-MVP. The exact host, hosting location, access model, retention, recovery objectives and operator staffing are not confirmed. Defaults in this document are proposals, not purchase or service commitments.

Operational requirements:

| ID | Requirement |
|---|---|
| OPS-001 | Install from documented, reproducible release artifacts on a clean supported Linux host. |
| OPS-002 | Keep database and file storage private; authenticate every protected resource. |
| OPS-003 | Persist business data independently of container lifecycle. |
| OPS-004 | Recover a coherent database and attachment set from encrypted off-host backup. |
| OPS-005 | Detect failed backups, storage exhaustion, service degradation and incompatible schema. |
| OPS-006 | Upgrade with a tested migration plan and explicit rollback boundary. |
| OPS-007 | Operate core functionality without AI, push or external object storage. |
| OPS-008 | Document administrative operations without direct ad hoc database editing. |
| OPS-009 | Preserve authorship, identifiers, audit and article history through restoration. |
| OPS-010 | Restrict production access and keep secrets out of logs, source and frontend bundles. |

Do not confuse container restart with disaster recovery, replication with backup, or HTTPS with authorization. A single server is a single failure domain. Planned maintenance downtime is acceptable initially only if the owner approves it.

## 2. Reference deployment topology

```text
 Technician phone / desktop browser / installed PWA
                 | HTTPS / WSS
       Private VPN or public DNS + TLS
                 |
          Caddy reverse proxy
                 |
       private application network
                 |
       Fastify API + static SPA
          |                 |
    PostgreSQL        Private file volume
          |                 |
          +--- backup operator --- encrypted off-host repository
          |
    Optional background worker (same release image)
          | optional restricted egress
    Media processing / push / AI provider
```

One Linux host, one application instance, one PostgreSQL instance, and one proxy are sufficient for the initial architecture. Serve the built React/Vite frontend from the application or proxy under the same origin as the API. No development server in production. Use a worker process only when durable background jobs exist. Do not introduce Kubernetes, Redis, Kafka, a separate vector database or object-store cluster merely to support the pilot.

The host may be on premises or rented. On-premises offers physical control but depends on power, cooling, connectivity and operator availability. A VPS offers convenient public connectivity but introduces provider trust, storage/egress costs and jurisdiction considerations. Neither location automatically satisfies customer confidentiality. Obtain approval for actual data residency and external backup location.

Remote access decision: private VPN is preferable if technicians can reliably enroll devices and connect without friction; otherwise use public HTTPS with explicit exposure review, authentication throttling and an appropriate administrator MFA policy (Document 11). Never expose PostgreSQL, Docker API, SSH password authentication, or attachment directory to the public internet. A VPN does not replace application authentication. Test mobile carrier NAT, reconnect and certificate trust on actual devices. Do not assume an on-premises connection has a public IPv4 address or usable port forwarding.

## 3. Capacity planning and host selection

Illustrative starting point, not a measured minimum: 2–4 vCPU, 4–8 GiB RAM, SSD, supported Linux distribution, reliable network and an independent backup destination. Media conversion or local AI inference can require a separate worker host; do not size the core host for hypothetical GPU workloads.

Estimate workload from measured pilot activity. Example: 30 employees × 50 messages × 250 working days = 375,000 messages/year. At 1 KiB average text, raw text is about 366 MiB, excluding database row/index/WAL overhead. Ten 2 MiB photos per employee per working day yield 150,000 MiB (~146 GiB) annually. Five 30-second audio messages per day at 32 kbit/s add approximately 4.2 GiB annually. Video can dominate both bandwidth and storage: 1 minute at 4 Mbit/s is approximately 30 MB before overhead. These are assumptions, not retention promises.

Budget storage separately for PostgreSQL data, WAL, original attachments, derivatives, temporary uploads, logs, backup staging, and upgrade headroom. Example: 150 GiB originals + 30 GiB derivatives + 20 GiB database/WAL + 20 GiB temporary/log space = 220 GiB before reserve. A 30% free-space target implies at least 315 GiB usable capacity; actual filesystem overhead and backup staging may require more. Avoid storing the only backup on that disk.

Track weekly growth and estimate days until exhaustion from a rolling trend. Alert before capacity becomes critical. Proposed thresholds: warning below 25% free or 30 days projected headroom; critical below 10% or 7 days; suspend nonessential processing earlier if it threatens core writes. Absolute free-space floors must reflect the largest allowed upload and backup/maintenance needs. Check inode exhaustion as well as bytes. Never automatically delete referenced originals or old article revisions to recover space.

Database connection budget: reserve capacity for administration and migrations; set application and worker pools explicitly. Example initial pool of 10 API and 4 worker connections is a tuning starting point, not a throughput guarantee. Measure pool wait, query latency and CPU before increasing. More connections can worsen contention. Monitor memory and avoid unrestricted per-query work_mem settings. Set job concurrency based on measured CPU and memory, not employee count.

## 4. Release artifacts and filesystem layout

Proposed release structure:

```text
release/
  compose.yaml
  Caddyfile
  env.example
  release-manifest.json
  operations/README.md
  operations/backup.sh
  operations/restore.md
  operations/preflight.sh
  operations/smoke-test.sh
```

Host layout example:

```text
/opt/km/releases/<release-id>/    immutable release configuration
/opt/km/current                  operator-controlled symlink
/etc/km/                         protected environment and secret files
/srv/km/attachments/             private originals, derivatives, staging
/var/lib/km-backup/               temporary backup staging (restricted)
```

PostgreSQL data may use a named volume; record its exact identity in the inventory. Set a stable Compose project name (`km`) across release directories so a new release does not accidentally create a new database volume. Never use `docker compose down -v` on production. A named volume is not a backup. Prefer explicit mount paths or documented named volume recovery; do not copy live database files with ordinary tar.

Build immutable OCI images from a locked dependency tree, compile frontend and backend in CI, run tests, record source commit and migration range, and publish versioned images with digest. Do not use `latest` in production. Pin compatible PostgreSQL major version; upgrade minor releases through tested maintenance. A PostgreSQL major upgrade requires a distinct procedure (logical dump/restore or supported pg_upgrade workflow), not merely replacing the image tag. Confirm all extensions and backup tooling compatibility.

Release manifest should record app image digest, proxy/database image digests, source commit, build timestamp, schema compatibility, required feature flags, migration IDs/checksums, supported upgrade origins and known limitations. Maintain SBOM and license inventory. Verify provenance/signatures where supported; pin and verify trusted build sources. No production secrets in build arguments or image layers.

## 5. Reference Compose configuration

The following is an illustrative deployment contract, not a tested Compose file. Image variables must be populated with approved pinned image references. Application entrypoints, health endpoints, secret-file support and CLI commands must be implemented and verified. The database role bootstrap is a separate step; the application must never use the database superuser.

```yaml
name: km
services:
  proxy:
    image: ${CADDY_IMAGE:?required}
    restart: unless-stopped
    ports:
      - '80:80'
      - '443:443'
    environment:
      APP_DOMAIN: ${APP_DOMAIN:?required}
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    networks: [edge]
    depends_on:
      app:
        condition: service_healthy
  db:
    image: ${POSTGRES_IMAGE:?required}
    restart: unless-stopped
    environment:
      POSTGRES_DB: km
      POSTGRES_USER: km_bootstrap
      POSTGRES_PASSWORD_FILE: /run/secrets/db_bootstrap_password
    secrets: [db_bootstrap_password]
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks: [data]
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U km_bootstrap -d km']
      interval: 10s
      timeout: 5s
      retries: 6
  app:
    image: ${APP_IMAGE:?required}
    restart: unless-stopped
    init: true
    user: '10001:10001'
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ['no-new-privileges:true']
    environment:
      NODE_ENV: production
      PUBLIC_ORIGIN: https://${APP_DOMAIN}
      DATABASE_URL_FILE: /run/secrets/app_database_url
      CSRF_KEY_FILE: /run/secrets/csrf_key
      ATTACHMENT_ROOT: /srv/attachments
      AI_ENABLED: 'false'
    secrets: [app_database_url, csrf_key]
    volumes:
      - /srv/km/attachments:/srv/attachments
    networks: [edge, data]
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ['CMD', 'node', '-e', "fetch('http://127.0.0.1:3000/health/ready').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]
      interval: 15s
      timeout: 5s
      retries: 4
    stop_grace_period: 45s
networks:
  edge: {}
  data:
    internal: true
volumes:
  pgdata: {}
  caddy_data: {}
  caddy_config: {}
secrets:
  db_bootstrap_password:
    file: /etc/km/db_bootstrap_password
  app_database_url:
    file: /etc/km/app_database_url
  csrf_key:
    file: /etc/km/csrf_key
```

The database mount target shown assumes an image whose documented data directory is `/var/lib/postgresql/data`; verify the chosen major version, especially newer image layouts. Do not adopt the example blindly. Compose secrets are host files mounted into containers, not an encrypted secret vault. Verify actual file ownership/mode and readability by UID 10001; file-backed Compose secrets may not honor requested uid/gid/mode remapping. The application needs no Docker socket. The proxy must be able to write its certificate state. The app's attachment directory must be provisioned with the correct ownership, not world writable.

The `edge` network in this example is not an egress firewall. Enforce outbound policy at the host/network layer if confidentiality requires it; allow only required destinations. A future worker should have distinct credentials and explicitly controlled egress. Database healthcheck proves server responsiveness, not successful migrations or application authorization. Compose startup ordering is not runtime dependency recovery. Application must reconnect with bounded backoff. An unhealthy container is not automatically restarted by Compose merely because a healthcheck fails.

Set bounded container log rotation and resource limits after load testing; verify the selected Compose implementation actually enforces them. Leave memory for OS page cache and PostgreSQL. Avoid tight CPU limits that cause transaction or heartbeat timeouts.

## 6. Proxy, TLS and network configuration

Illustrative Caddyfile:

```caddyfile
{$APP_DOMAIN} {
    encode zstd gzip
    header {
        X-Content-Type-Options nosniff
        Referrer-Policy no-referrer
        -Server
    }
    reverse_proxy app:3000
}
```

The application owns routing, CSP and cache headers. Serve content-hashed assets with immutable caching, HTML shell with revalidation, protected API and media with appropriate private/no-store policy per Documents 08 and 11. SPA fallback must never intercept API errors, socket requests or protected attachment routes. WebSocket upgrades must survive proxy routing. Test large uploads and HTTP Range playback through the proxy, not only directly against Fastify. Set request size and timeout policies consistently across layers; avoid short global timeouts that truncate uploads or idle sockets. Do not log authorization headers, cookies, query tokens or sensitive filenames. Restrict or disable access logs where URL paths contain sensitive identifiers.

For public TLS, verify DNS, ACME reachability and renewal. For private TLS, use a certificate trusted by all client devices; self-signed warning bypass is not an operational strategy. Enable HSTS only after HTTPS and recovery are verified; do not blindly enable preload or includeSubDomains. Persist Caddy certificate state and protect private keys. Trust forwarded client IP only from the actual proxy, not arbitrary incoming headers. Ensure direct access to app ports is impossible from outside the intended network.

Host firewall: allow only required HTTPS/HTTP (if ACME/redirect requires it), restricted SSH or VPN access. Verify Docker-published ports with an external scan because Docker networking can bypass simplistic host firewall assumptions. Disable unused services. Synchronize clock via NTP; use UTC for server timestamps and Asia/Jakarta or user-selected timezone for presentation. Clock drift affects TLS, session expiry, leases and audit interpretation.

## 7. Configuration, secrets and administrative roles

Separate ordinary configuration from secrets. Validate required values at startup and reject unknown or incompatible feature combinations. Do not silently default production to insecure mode.

| Setting | Purpose |
|---|---|
| PUBLIC_ORIGIN | Exact trusted HTTPS origin for cookies/CSRF |
| DATABASE_URL_FILE | Restricted runtime database role |
| MIGRATION_DATABASE_URL_FILE | Deployment-only schema owner credentials |
| CSRF_KEY_FILE | Session CSRF signing material if required by implementation |
| ATTACHMENT_ROOT | Private filesystem root |
| LOG_LEVEL | Structured logging verbosity |
| DB_POOL_MAX | Bounded API pool |
| WORKER_CONCURRENCY | Optional job concurrency |
| AI_ENABLED | Off by default; backend and worker enforcement |
| PUSH_ENABLED | Off until configured and tested |
| BACKUP_REPOSITORY | Off-host destination, operator-only |

Use separate database roles for schema ownership/migration, runtime access and backup operations, as in Document 11. A backup role needs sufficient read access for complete dumps, including all protected rows; verify privileges rather than assuming a restricted app role can produce a complete backup. Revoke unnecessary PUBLIC privileges. Keep bootstrap superuser credentials offline or restricted to operator access. Avoid placing migration credentials in the long-running app container. Rotate credentials with documented restart and session implications. Never print database URLs or provider keys in logs. Protect backup encryption keys separately from the backup repository; loss of key means loss of recovery.

Maintain an operator inventory: host access, domain registrar, DNS, TLS, VPN, repository credentials, backup recovery key custody, emergency contacts, release version, data locations and restoration procedure. At least two authorized people should know how to recover service if feasible; do not share everyday application accounts. Record access changes and revoke departed operators promptly. Restrict Docker group membership: Docker control is effectively privileged host access.

## 8. Initial installation runbook

1. Confirm visibility policy, deployment location, remote access, approved release and recovery objectives. Use synthetic data until security gates pass.
2. Provision Linux, patch packages, configure time synchronization, firewall, SSH keys and restricted operator accounts. Install supported Docker Engine and Compose from approved sources.
3. Create private attachment and secret directories, provision file permissions, prepare encrypted off-host backup destination and recovery key custody.
4. Install release manifest, Compose file and proxy configuration. Populate pinned image references and configuration. Validate with `docker compose config --quiet` without printing secrets.
5. Start database only; verify actual volume, major version and connectivity. Run explicit role provisioning and schema migrations using deployment-only credentials. Bootstrap scripts must be safe to rerun and must not reset existing passwords or recreate production data.
6. Start application and proxy; verify readiness, TLS, correct origin and static assets. Create first administrator using a local CLI or one-time enrollment flow; never ship a default password or publicly accessible bootstrap endpoint.
7. Provision individual test accounts; test login/logout, permissions, hierarchy, message submission, article save, search, socket reconnect and attachment upload/download if enabled. Verify unauthorized access fails.
8. Create first encrypted off-host backup and restore into an isolated environment. Verify data and attachment references before accepting real customer data.
9. Record release ID, schema, host inventory, backup ID, restore-test result and operator signoff. Only then enable pilot users.

Illustrative commands (CLI names are proposed contracts):

```sh
cd /opt/km/current
docker compose config --quiet
docker compose pull
docker compose up -d db
# Run approved one-shot role provisioning and migration job here.
# km-admin bootstrap --interactive (implementation required)
docker compose up -d app proxy
docker compose ps
```

Never run a destructive initialization script against a nonempty database. Preflight should distinguish clean install, supported upgrade and unexpected schema; abort on ambiguous state. Check disk capacity, required secrets, image digest, backup repository access and network connectivity before starting.

## 9. Health, readiness and graceful shutdown

`GET /health/live` indicates process/event loop is responsive; it must not fail merely because PostgreSQL is temporarily unavailable. `GET /health/ready` indicates the process can serve core requests: compatible schema, database connection and required local storage access if enabled. Return minimal status without version, credentials or internal topology to untrusted clients. Expose detailed diagnostics only to operators. Optional AI/provider outage must not make core readiness fail.

Readiness is not a comprehensive integrity check. A missing individual file may coexist with healthy core service; alert and return a controlled error for that file. Avoid expensive full-database checks every few seconds. Use bounded health timeouts. Do not repeatedly restart a process on database outage and create a reconnect storm.

Shutdown sequence: mark not ready, stop accepting new work, stop claiming jobs, drain in-flight database transactions within deadline, close WebSockets with reconnect indication, release pool and exit. Uploads interrupted before publication remain staging objects subject to reconciliation. Jobs use durable lease/fencing semantics (Documents 14–15); a killed worker must not commit stale results after another worker reclaims its lease. Clients reconcile committed state over HTTP after reconnect. Do not rely on socket delivery for durability.

## 10. Backup policy and recovery objectives

Proposed pilot objectives: RPO 24 hours, RTO 4 hours after replacement infrastructure and recovery credentials are available. These are targets to validate, not guarantees. A daily successful backup can lose nearly 24 hours of committed work; failed backup extends exposure. If that is unacceptable, increase backup frequency or implement WAL archiving and coordinated file recovery. Define whether RTO includes hardware procurement, DNS changes and staff response; actual business downtime may exceed technical restore time.

Use a 3-2-1-style strategy: production data, separate backup copy, and off-host copy in an independent failure domain; prefer an immutable or separately credentialed copy against ransomware. Multiple directories on the same disk are not independent. Proposed retention: daily 14 days, weekly 8 weeks, monthly 12 months, subject to storage budget, customer agreements and redaction obligations. Retention applies to backup sets, not automatic deletion of live evidence. Encrypt before transfer, verify repository integrity and protect keys. Backup credentials should not allow the ordinary app to delete backup history.

A complete recovery set includes database dump, original attachments, required derivatives or regeneration metadata, release manifest, configuration needed to rebuild, schema/version metadata, storage adapter information and checksum manifest. Secrets and encryption keys may be escrowed separately; document which must be restored versus regenerated. Include database roles/grants via reviewed bootstrap definitions or protected globals export; pg_dump alone does not recreate cluster roles. Avoid unnecessarily exporting superuser password hashes. Include Caddy state if desired, or document certificate reissuance. Do not back up transient caches as authoritative state.

### 10.1 Consistency boundary

PostgreSQL and filesystem are separate durability domains. A live SQL snapshot and unrelated file copy can disagree: a newly committed attachment may not exist in the copy, or cleanup may remove bytes referenced by the snapshot. Initial safe approach is a maintenance window with all writers stopped, including workers, cleanup, migration jobs and administrative commands. Proxy serves a maintenance response; block writes at the service boundary, drain transactions and uploads, then stop app and worker. Keep database running for logical dump. Ensure no external scripts write the attachment root. Capture database and file set while quiescent. A backup is not successful until both are durable off-host and verified.

For larger installations, pre-copy immutable objects before the window, then perform final synchronized copy and manifest validation while quiescent. Do not assume rsync alone establishes consistency. A future online backup design needs an explicit snapshot/retention barrier protecting referenced objects for the database recovery point; WAL PITR alone does not recover file bytes. Do not claim zero downtime until tested.

### 10.2 Backup procedure

```text
Acquire exclusive maintenance lock
  -> check disk and remote repository
  -> enter maintenance mode / stop all writers
  -> confirm no active upload or mutation transactions
  -> capture pg_dump custom-format archive
  -> copy attachment tree and required configuration
  -> generate manifest and checksums
  -> release maintenance after coherent local set exists
  -> encrypt and upload complete set off-host
  -> verify remote snapshot and record success
  -> apply retention only after successful backup
```

If local staging is used, ensure capacity and protect plaintext with filesystem permissions/encryption; delete staging only after remote verification. A crash during backup must leave the previous valid set intact. Use unique backup IDs and a completion marker written only after all checks pass. Monitor maintenance mode independently so failed scripts do not leave service offline indefinitely. If quiescence cannot be established, abort rather than label a potentially inconsistent copy valid.

Example database capture, executed under an approved backup identity with credentials supplied through a protected mechanism:

```sh
umask 077
# BACKUP_DIR is a new restricted staging directory.
pg_dump --format=custom --no-owner --no-acl \
  --file="$BACKUP_DIR/km.dump" --dbname=km
pg_restore --list "$BACKUP_DIR/km.dump" > "$BACKUP_DIR/km.dump.toc"
sha256sum "$BACKUP_DIR/km.dump" > "$BACKUP_DIR/km.dump.sha256"
```

This fragment assumes pg_dump runs in an environment with network access to PostgreSQL and correct credentials. It is not a complete script. `--no-owner --no-acl` does not replace role/grant reconstruction; restore using a reviewed schema ownership and privilege procedure. Test exact dump/restore flags against selected PostgreSQL version. Listing the archive is a structural check, not proof of restorability. Use a maintained encrypted backup tool such as restic or Borg after reviewing compatibility and licensing; verify repository access, integrity and restore behavior. Never pass secrets as command-line arguments if avoidable.

Manifest example:

```json
{
  "backupId": "2026-12-19T000000Z-example",
  "releaseId": "example-release",
  "schemaVersion": "example-migration",
  "databaseMajor": "record-actual-version",
  "storageAdapter": "filesystem",
  "consistencyMode": "all-writers-quiesced",
  "databaseSha256": "actual-digest-required",
  "attachmentManifest": "objects.sha256",
  "completedAt": "record-actual-time"
}
```

Record counts of referenced originals, missing objects, bytes, backup duration and remote snapshot ID. Derivatives may be excluded only if regeneration is proven and metadata can represent missing derivatives safely. Include originals referenced by historical article revisions and migrated messages. Verify attachment keys and checksums against database metadata, not merely filesystem manifest. Do not follow untrusted symlinks outside storage root.

## 11. Disaster recovery runbook

Recovery is a controlled operation, not an automatic failover. Preserve the damaged system for investigation if safe; prevent split-brain by fencing the old instance before reopening a restored instance. Choose the newest known-good coherent backup, not simply the newest timestamp. If corruption or compromise predates the latest backup, select a verified earlier point and document loss.

1. Declare incident, assign operator, record last known good state and expected data loss. Disable ingress to failed system.
2. Provision clean supported host, private network, storage, pinned compatible database and application release. Do not expose restored service publicly yet.
3. Retrieve encrypted backup, verify repository and manifest, decrypt in restricted staging. Verify checksums and required keys. Confirm database major/schema and attachment layout.
4. Provision roles and empty database; restore logical archive using reviewed ownership/grant procedure. Abort on errors; do not ignore failed statements. Example: `pg_restore --exit-on-error --no-owner --no-acl --dbname=km km.dump` under approved restore identity. Reapply and verify runtime grants. Never restore over a live production database without explicit destructive-operation approval.
5. Restore attachment bytes to private root with correct ownership and permissions. Verify all referenced originals exist and match recorded size/hash; verify historical revisions and migration references. Rebuild derived indexes/previews only through supported commands.
6. Before starting public service, revoke all restored sessions and outstanding enrollment/reset tokens. Reconcile disabled accounts, membership changes, ACL changes and security incidents since backup. A restored database may resurrect revoked credentials. Rotate secrets if compromise suspected. Preserve historical authorship.
7. Disable external delivery and AI jobs during recovery. Review pending outbox/jobs and expired leases; do not replay old push notifications or provider calls indiscriminately. Reset/reconcile using documented administrative commands. Consider invalidating browser push subscriptions and requiring re-enrollment.
8. Start isolated app at compatible schema. Verify representative login, authorization, messages, articles, search, attachments, execution records and audit. Verify stable IDs and current revision pointers. Test client cache invalidation; a restored database may have lower sequences/epochs than clients remember. Force a new deployment/recovery generation and full reconciliation, not incremental cursor reuse.
9. Approve data-loss disclosure, reconcile manually captured work, switch DNS/VPN routing, reopen service. Notify staff to refresh and reauthenticate. Monitor error rates and missing objects. Create new backup after stable recovery.
10. Record actual RPO/RTO, lost interval, validation results, corrective actions and owner signoff.

Recovery generation should be an operator-controlled identifier outside the restored database or explicitly regenerated before reopening. Clients comparing generation must clear protected cached state and reload authoritative history. Do not use a restored monotonic counter alone to distinguish recovery. Idempotency receipts for commands committed after the backup may be lost; warn users that retrying old drafts can create duplicates or fail references. No claim of exactly-once across disaster recovery.

### 11.1 Restore drills

Proposed monthly isolated restore during pilot, then quarterly if reliable. Use a network-isolated environment with outbound push/AI/email disabled. Production data remains confidential even in a drill; restrict access and destroy test copies according to policy. Measure elapsed time, data age, counts, integrity and functional checks. A successful backup job without a successful restore drill is insufficient evidence of recoverability. Keep a signed-off record accessible even when the main application is down.

## 12. Upgrades, migrations and rollback

Use a release checklist and maintenance window. Never auto-update production images without review. Test from the exact currently deployed release using representative synthetic or authorized sanitized data. Read migration notes, verify required free space and lock duration, take a coherent pre-upgrade backup, record release and schema, and notify users. Keep prior images available. For initial single-host deployment, stop writers before migration; do not let multiple app replicas run migrations concurrently. Acquire database advisory lock and record checksums of applied migrations. Do not modify applied migration files.

Migration categories:

| Type | Example | Rollback strategy |
|---|---|---|
| Additive | New nullable column/table | Prior app only if compatibility tested |
| Backfill | Populate derived metadata | Resume idempotently; verify counts |
| Constraint | Add validated foreign key | Check existing data first |
| Destructive | Drop or rewrite canonical field | Restore backup or tested forward fix |
| Major DB upgrade | PostgreSQL major change | Separate rehearsed migration and recovery |

Prefer expand/backfill/contract where practical. Large index creation may require nontransactional commands and explicit recovery from invalid indexes; do not wrap every migration blindly in one transaction. Bound lock waits, inspect long-running transactions, and abort safely if unexpected. Test migration interruption and restart. Schema readiness must reject incompatible versions rather than serving partial data.

Upgrade sequence: maintenance -> drain/stop app and workers -> coherent backup -> pull verified images -> run migration once -> verify schema -> start app -> smoke tests -> enable worker -> reopen ingress -> monitor. If failure before data changes, revert image/config. If migration changed schema, old image is safe only when compatibility is explicitly verified. Restoring pre-upgrade backup discards all writes after that recovery point; keep ingress closed until decision. Once new writes occur, rollback by restore becomes a business data-loss decision, not routine deployment action. Prefer forward repair when safe.

PWA release: keep content-hashed assets available during transition or provide controlled reload for stale chunks. Service worker must not serve old authenticated data or indefinitely pin an obsolete shell. Coordinate API compatibility for clients suspended during upgrade. On incompatible API version, return a clear upgrade-required response and preserve unsent draft in memory where safe. Test installed PWA, browser tab and offline reconnect.

## 13. Observability and operational alerts

Start with structured JSON logs, host metrics and simple external uptime checks. A full observability cluster is not required. Use request ID, event type, severity, duration, error code, release ID and minimal authorized resource identifiers. Do not log raw message bodies, article text, attachment contents, passwords, cookies, CSRF tokens, AI prompts or provider responses by default. Restrict log access and retention; proposed operational logs 14–30 days, security logs per Document 11 policy. Audit history is separate from diagnostic logs.

| Signal | Proposed initial trigger | Response |
|---|---|---|
| External HTTPS probe | 3 consecutive failures | Check DNS/TLS/proxy/app |
| Readiness | sustained failure >2 min | Check DB/schema/storage |
| HTTP 5xx | >2% over 5 min with adequate volume | Inspect release and errors |
| DB pool wait | sustained increase over baseline | Inspect queries/locks |
| Disk free | thresholds in §3 | Stop nonessential jobs; expand |
| Backup age | >26 h for daily policy | Investigate and rerun |
| Restore drill age | exceeds agreed interval | Schedule and escalate |
| Missing referenced object | any confirmed missing original | Integrity incident |
| Job backlog | oldest age exceeds task SLA | Inspect worker/provider |
| TLS expiry | <14 days | Verify renewal |
| Clock drift | exceeds agreed tolerance | Fix NTP |

Thresholds are provisional and need tuning. Low traffic makes percentage alerts noisy; use absolute counts and synthetic checks. Monitor database size, WAL growth, autovacuum progress, locks, connection saturation, query latency, socket count/reconnect rate, upload failures, orphan/staging bytes and job leases. Alert on backup failure through a channel independent of the application. A monitor hosted on the same failed server cannot report total host outage; use an independent probe or operator check. Avoid exposing metrics publicly; labels must not contain sensitive project names or unbounded user IDs.

Suggested daily operator view: service status, last successful backup, last restore drill, free space/projected exhaustion, release/schema, critical errors and worker backlog. Weekly review growth, failed jobs and security events. Monthly review updates, accounts, restore evidence and capacity. Do not force technicians to perform operational administration.

## 14. Routine maintenance and data lifecycle

| Frequency (proposed) | Task |
|---|---|
| Daily | Check backup success, health, disk and critical alerts |
| Weekly | Review error trends, storage growth, pending jobs and orphan reports |
| Monthly | Review security updates, operator access, restore drill during pilot |
| Quarterly | Review capacity, recovery objectives, retention and dependency licenses |
| On departure | Disable account/revoke sessions, review operator credentials |
| On release | Test migration, backup, smoke test and record changes |

PostgreSQL autovacuum should remain enabled; monitor bloat and transaction age. Do not routinely run VACUUM FULL or indiscriminate reindexing on production; these may lock tables or consume substantial disk. Use evidence from metrics and query plans. Schedule heavy maintenance with headroom. Keep supported OS, database, proxy, runtime and libraries patched. Critical vulnerabilities require accelerated review; avoid untested unattended major upgrades.

Attachment cleanup must follow Document 12 lifecycle rules: expire abandoned upload intents, remove confirmed unreferenced staging after grace period, reconcile missing bytes, regenerate derivatives as appropriate. Never infer unreferenced status from current article only; historical revisions and messages count. Cleanup must coordinate with backups and in-flight publication. Use dry-run reports, bounded batches and audit for destructive operations. Do not automatically purge archived projects. Exceptional legal/customer redaction requires reviewed procedure across originals, revisions, derived search/AI data and backup retention; cannot promise immediate removal from immutable backups.

## 15. Optional workers, notifications and AI operations

Deploy worker only when a feature needs it. Same release image with separate entrypoint and restricted credentials; do not expose worker ports. Bound concurrency, job lease duration, retries, payload size and resource use. Ensure lease expiry and fencing prevent stale completion. Dead-letter or terminal failures must be visible to operator, with explicit retry policy. Avoid automatic retries of ambiguous external provider calls without cost accounting. Core API must remain responsive if media/AI jobs saturate.

Media processing: sandbox untrusted decoders where practical, limit CPU/memory/time and output dimensions, patch codecs, avoid shell interpolation of filenames, keep originals immutable. Monitor queue age and disk expansion. Disable optional conversion when storage pressure threatens core. Browser playback compatibility must be tested on actual devices.

Push: configure VAPID keys securely, restrict outbound destinations, handle expired subscriptions, avoid sensitive previews, and do not treat push as guaranteed delivery. Restores must not replay stale notification batches. AI: default disabled; enable only approved provider/model, explicit egress, budget, retention and access scope. Store keys separately, monitor reserved/actual usage and job backlog, and ensure feature flag disables scheduling and execution. No silent fallback to an external provider. Local inference may run on separate host with authenticated private API; model license and hardware needs require review. AI failure must not block manual curation or search. Embeddings and transcripts are sensitive derived data; include them in protection and deletion policy or rebuild from authorized originals.

## 16. Incident response and troubleshooting

Use severity based on business impact: critical = unavailable service, suspected compromise or evidence loss; high = degraded core or failed backup beyond objective; normal = isolated optional feature failure. Record detection time, affected scope, actions, recovery and follow-up. Preserve relevant logs securely; avoid copying confidential data into public issue trackers.

| Symptom | First checks | Safe action |
|---|---|---|
| Entire service unreachable | Independent probe, DNS, host power/network, TLS | Restore connectivity; avoid repeated blind restarts |
| Proxy 502/503 | app readiness, schema, DB connectivity | Inspect logs; recover dependency |
| Login failures | clock, origin, cookie, DB, account state | Verify configuration; do not bypass auth |
| Messages missing after reconnect | generation, sequence/epoch, HTTP reconciliation | Reload authoritative state; investigate before editing DB |
| Upload fails | limits, free space, staging permissions, timeout | Preserve draft; retry with same intent semantics |
| Missing original | metadata/key, disk, backup | Quarantine affected reference; restore verified bytes |
| Database disk full | WAL, logs, temp, attachment growth | Stop writers if needed; expand disk; never delete WAL manually |
| Worker backlog | lease, resource, provider, retry loop | Pause optional queue; bounded recovery |
| Backup failure | credentials, repository, disk, quiescence | Retain previous set; rerun and verify |
| Suspected account compromise | audit, session activity, affected scope | Disable/revoke, investigate, rotate as warranted |

For host compromise, isolate network, preserve evidence, rotate credentials from a trusted machine, rebuild from verified images and known-good backup. Do not trust a compromised host merely because containers restart. Review customer notification/legal obligations with responsible owner. For accidental deletion or corruption, avoid restoring whole production database for one object without evaluating collateral loss; restore isolated copy and use supported recovery commands preserving provenance. Direct SQL repair is last resort: require backup, reviewed script, transaction, dry run and audit record.

## 17. Scaling and availability evolution

Scale vertically first after measurement. Optimize query/index paths and avoid N+1 requests before adding infrastructure. Separate media/AI workers if CPU or memory contention appears. Move attachments to an approved S3-compatible adapter when local capacity or multi-host access warrants it; preserve stable object keys and checksums, migrate with verification and dual-read/controlled cutover rather than changing all references. Object storage does not automatically solve authorization or backup consistency.

Multiple API instances require shared sessions, consistent authorization, durable jobs and event distribution; WebSocket hints from one process must reach clients on another or HTTP reconciliation must compensate within accepted latency. Sticky sessions alone do not solve cross-instance events. Database replicas require consistency policy for read-after-write and permissions; stale replica reads can leak revoked access. High availability requires explicit failover, fencing, monitoring and tested recovery; do not advertise it from Compose restart policy. Evaluate complexity against actual RTO/RPO and operator capacity.

## 18. Acceptance and failure-injection tests

These are specifications, not executed results. Use isolated environments, synthetic fixtures and real PostgreSQL; never deliberately exhaust or corrupt production storage.

| ID | Scenario | Expected result |
|---|---|---|
| OPS-T01 | Clean host install | Reproducible deployment and first admin |
| OPS-T02 | Missing required secret | Startup fails safely |
| OPS-T03 | Incorrect attachment UID | Readiness or preflight rejects |
| OPS-T04 | Restart containers | Data and stable IDs preserved |
| OPS-T05 | New release directory | Same intended persistent volumes |
| OPS-T06 | External port scan | Only approved ingress reachable |
| OPS-T07 | Direct attachment path | No unauthenticated access |
| OPS-T08 | Forged forwarded IP | Not trusted from external client |
| OPS-T09 | TLS renewal rehearsal | Valid certificate maintained |
| OPS-T10 | Mobile PWA over HTTPS | Install and core operations work |
| OPS-T11 | Database outage | Controlled failure, reconnect without storm |
| OPS-T12 | Incompatible schema | Not ready; no unsafe writes |
| OPS-T13 | Kill app during message | Atomic commit or rollback; retry reconciles |
| OPS-T14 | Kill during upload | No published missing object; staging reconciled |
| OPS-T15 | Kill worker during job | Lease recovery; stale result rejected |
| OPS-T16 | AI provider unavailable | Core remains ready |
| OPS-T17 | Disk warning | Alert before exhaustion |
| OPS-T18 | Simulated full staging disk | Upload fails safely, no metadata corruption |
| OPS-T19 | Backup with active writer | Quiescence enforced or backup aborted |
| OPS-T20 | Backup interrupted | Previous valid set retained |
| OPS-T21 | Remote backup credentials fail | Failure alert, no success marker |
| OPS-T22 | Corrupted backup archive | Verification rejects |
| OPS-T23 | Restore clean host | Database and originals recovered |
| OPS-T24 | Historical revision attachment | Original bytes preserved |
| OPS-T25 | Restore revoked session | Session cannot authenticate |
| OPS-T26 | Restore older ACL | Reconciliation required before reopening |
| OPS-T27 | Restore old client cursor | Recovery generation forces reload |
| OPS-T28 | Restored outbox | No unintended stale external delivery |
| OPS-T29 | Migration interrupted | Safe recovery, checksum state consistent |
| OPS-T30 | Concurrent migration attempt | Single migration owner |
| OPS-T31 | Upgrade from prior release | Functional smoke tests pass |
| OPS-T32 | Incompatible rollback | Refused until recovery decision |
| OPS-T33 | Stale PWA asset | Controlled reload, no protected cache leak |
| OPS-T34 | Logs inspected | No secrets or raw business content |
| OPS-T35 | Operator departure | Access revoked; historical authorship remains |
| OPS-T36 | Backup retention | Valid recovery points retained as configured |
| OPS-T37 | Missing original | Alert and controlled error, no silent substitution |
| OPS-T38 | External monitoring host outage | Independent alert received |
| OPS-T39 | Restore drill | Measured RPO/RTO recorded |
| OPS-T40 | Optional worker resource pressure | Core within validated service targets |

## 19. Implementation sequence and release gates

1. Establish reproducible local Compose deployment, pinned images, private networking, configuration validation and migrations.
2. Implement production roles, bootstrap, TLS, health/readiness and graceful shutdown. Integrate security tests before real data.
3. Implement coherent backup and isolated restore runbook; verify historical references and session revocation. Add recovery generation to client reconciliation contract.
4. Add external monitoring, log rotation, capacity alerts and operator documentation. Conduct clean-host installation and restore drill.
5. Run pilot with approved access policy and measured workload. Adjust sizing, thresholds and backup frequency based on evidence.
6. Introduce attachments and workers only with lifecycle, backup and failure tests. Enable push/AI only after respective security and operational gates.

Release gate: no production customer data until access controls, TLS, backup/restore, individual accounts and operator recovery procedure are verified. No media pilot until original bytes are covered by coherent backup. No AI provider egress until confidentiality and budget approval. No upgrade without compatible recovery path. Document 17 will expand test strategy; Document 18 will consolidate implementation phases; Document 19 will consolidate accepted ADRs.

## 20. Architecture decisions and outstanding approvals

| ADR | Proposed decision | Revisit when |
|---|---|---|
| OPS-ADR-01 | Single Linux host + Compose | Measured availability/capacity need |
| OPS-ADR-02 | Same-origin Caddy proxy | Deployment requirements change |
| OPS-ADR-03 | Private PostgreSQL and filesystem | Multi-host/storage need |
| OPS-ADR-04 | Pinned immutable release artifacts | Always retain reproducibility |
| OPS-ADR-05 | Separate runtime/migration/backup roles | Security model changes |
| OPS-ADR-06 | Quiesced coherent backup initially | Backup window exceeds tolerance |
| OPS-ADR-07 | Encrypted off-host recovery sets | Always retain independent recovery |
| OPS-ADR-08 | Planned downtime for migrations | Availability objective tightens |
| OPS-ADR-09 | Restore revokes sessions and changes recovery generation | Always retain recovery safety |
| OPS-ADR-10 | Simple metrics and independent alerts | Observability needs grow |
| OPS-ADR-11 | Optional workers isolated from core | Measured contention |
| OPS-ADR-12 | No mandatory proprietary runtime services | Product direction changes |

Owner decisions: hosting location and data residency; VPN versus public HTTPS; administrator MFA; actual employee count and media workload; RPO/RTO and maintenance window; backup retention and key custody; operator staffing; approved external services; budget and licensing. Proposed numerical thresholds, host sizing, CLI names, Compose layout and recovery generation are engineering defaults requiring validation. No purchase recommendation or measured performance claim is made.

Internal references: relevant portions of Documents 03 (deployment, migrations, backup and sizing), 11 (security, restoration and sessions), 12 (attachment durability), and 15 (worker/provider operations) were inspected; other contracts are carried forward from preceding handover summaries. No exhaustive consistency audit was performed and no earlier document was modified. Reference starting points for implementation review (not live-verified): Docker Compose documentation https://docs.docker.com/compose/ ; PostgreSQL backup documentation https://www.postgresql.org/docs/current/backup.html ; Caddy documentation https://caddyserver.com/docs/ ; restic documentation https://restic.readthedocs.io/ ; OWASP cheat sheets https://cheatsheetseries.owasp.org/ . All commands and configurations are illustrative; no deployment, migration, restore, penetration test or benchmark was executed.
