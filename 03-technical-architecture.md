# 03 — Technical Architecture and Stack Selection

**Project:** Knowledge Management & Project Collaboration System (working title)  
**Status:** Draft for review; not authorization to implement all proposed features  
**Version:** 0.1  
**Dependencies:** 00 — Master Overview; 01 — Product Requirements; 02 — Information Architecture  
**Audience:** Product owner, architects, developers, coding agents, operators and testers

## 1. Purpose and decision boundaries

This document translates the product and domain model into a deployable software architecture. It selects a recommended baseline stack, defines component boundaries and integration contracts, and identifies the decisions that must be settled before implementation. Document 04 will specify physical SQL; Documents 05–17 will refine subsystem behavior. Examples here are illustrative, not tested implementation code.

Decision labels retain their meanings from Documents 01 and 02: **Confirmed** is established product direction; **Draft** is a recommendation awaiting approval; **Open** requires a decision; **Deferred** is outside MVP-core. `TA-nnn` identifies architecture requirements and `ADR-03-nn` identifies proposed decisions for eventual incorporation into Document 19.

The product is the daily communication environment for industrial technicians and staff, not an overlay on WhatsApp. Every work item combines a living article and an informal discussion. Capture must be inexpensive for users; curation happens later. Preserve identity, evidence and revision history. The application must operate without an AI provider or proprietary cloud service. Discussion migration is deferred but must remain possible without breaking links. The distinction between MVP-core (text workflow), pilot (real field use) and post-MVP is still a proposal. Do not assume text-only is sufficient for production adoption.

## 2. Architecture drivers

| Driver | Architectural consequence |
|---|---|
| PR-001 capture first | Fast, resilient message submission with minimal required fields |
| PR-002 unified environment | Shared navigation, identity, authorization and search |
| PR-003 evidence vs conclusions | Separate write models for messages and article revisions |
| PR-004 subject ownership | Work-item identity independent of personnel and paths |
| PR-006 historical context | Stable IDs, immutable revisions and audited organizational changes |
| PR-007 field UX | Responsive PWA, reconnect recovery, small initial payloads |
| PR-009 self-hosting | Reproducible deployment, open dependencies, portable backups |
| PR-010 incremental complexity | Modular monolith, no mandatory AI, graph DB or broker |

**TA-001:** PostgreSQL is the authoritative store for committed structured state. Caches, search projections, live notifications and AI outputs are derived and must not become independent sources of truth.

**TA-002:** Every durable mutation must be authorized and validated on the server. A successful response means the relevant database transaction committed; delivery of a live notification is not a durability guarantee.

**TA-003:** Core features must work with outbound internet access disabled, apart from optional infrastructure or integrations explicitly configured by the operator. Build-time dependency retrieval is distinct from runtime dependence.

## 3. Recommended baseline stack

All choices below are draft unless explicitly confirmed. Versions should be selected from supported stable releases at implementation time, pinned in lockfiles and container manifests. This document does not claim to have checked current release numbers or security advisories.

| Layer | Recommendation | Rationale |
|---|---|---|
| Language | TypeScript across browser and server | Shared language, contracts and tooling; runtime validation still required |
| Frontend | React + Vite | Static SPA, responsive UI, no SSR requirement |
| Routing | React Router | Stable deep links and browser navigation |
| Server state | TanStack Query | Cache invalidation, request lifecycle and pagination |
| Backend | Node.js LTS + Fastify | Small explicit HTTP server, schema validation, WebSocket integration |
| API | JSON REST under `/api/v1`; WebSocket for events | Straightforward CRUD, durable commands and live updates |
| Validation | JSON Schema + TypeBox (or equivalent single schema approach) | Runtime validation and inferred TypeScript types |
| SQL access | Kysely + node-postgres | Typed SQL with explicit transaction control |
| Database | PostgreSQL | ACID transactions, recursive queries, full-text search, constraints |
| Migrations | Versioned SQL via a dedicated migration runner | Reviewable constraints and indexes; no production auto-sync |
| Article source | Markdown, CommonMark-compatible subset | Portable, diffable, easy to edit and process |
| Rendering | Markdown parser + sanitization, raw HTML disabled | Safe display of untrusted content |
| PWA | Web app manifest + service worker (Workbox or equivalent) | Installability, controlled shell caching |
| Reverse proxy | Caddy | HTTPS termination and same-origin routing |
| Packaging | OCI containers + Compose | Simple single-host deployment |
| Tests | Vitest, real PostgreSQL integration tests, Playwright | Domain, transaction and browser coverage |
| File storage | Storage adapter; local persistent volume initially | Avoid mandatory object store; future S3-compatible backend |
| Background work | PostgreSQL-backed jobs/outbox when required | Durable retries without Redis or broker dependency |
| AI / vectors | Optional provider adapter and pgvector later | No dependency for core workflow |

### 3.1 Why TypeScript rather than Python or Go?

TypeScript reduces language switching for a small team and enables shared transport types. It does not guarantee runtime correctness: external requests, database values and stored JSON still require validation. Node handles concurrent I/O well but CPU-intensive Markdown processing, media conversion or embedding work must not block its event loop. Python/FastAPI is a credible alternative if the team is substantially more experienced with Python or needs Python-native processing; future AI integration alone does not justify a Python backend because provider calls are ordinary network operations. Go offers a compact deployment and strong concurrency primitives, but duplicates frontend/backend type definitions unless generated from schemas. Team competence outweighs theoretical stack uniformity.

### 3.2 Backend framework alternatives

Fastify provides explicit plugins, route schemas and a relatively small framework surface. NestJS offers stronger conventions and dependency injection for larger teams but adds ceremony. Express is mature and simple but requires more explicit choices for validation and error handling. Django provides a mature ORM, admin and authentication ecosystem; it is a reasonable alternative if Python is selected. Do not mix multiple server frameworks in the MVP.

### 3.3 Frontend alternatives

React is recommended for ecosystem depth and available component/testing tools, not because the domain requires it. Vue and Svelte are viable if the team prefers them. Next.js or another SSR framework adds server-rendering and deployment concerns with limited benefit for an authenticated internal application. A static SPA served from the same origin as the API is sufficient. Avoid a heavy component framework until the field UX has been prototyped; choose accessible primitives and consistent design tokens.

### 3.4 Database access trade-off

An ORM can accelerate simple CRUD but may obscure locking, recursive hierarchy queries, composite constraints and permission filtering. Kysely is a typed query builder, not a complete ORM; migrations and database constraints remain explicit. Raw SQL is acceptable for advanced queries with parameter binding and tests. Prisma or Drizzle may be reconsidered if the team prefers their migration and type-generation workflows, but the selected abstraction must permit native SQL and precise transaction control. Never concatenate untrusted values into SQL.

## 4. Deployment topology

```mermaid
flowchart TD
    U[Phone / desktop browser or installed PWA] -->|HTTPS and WSS| P[Caddy reverse proxy]
    P -->|Static SPA| F[Frontend build]
    P -->|API and event socket| A[Fastify application]
    A --> D[(PostgreSQL)]
    A --> S[(Persistent file storage)]
    A -. optional later .-> J[Background worker]
    J --> D
    J --> S
    J -. optional later .-> AI[Configured AI provider]
    D --> B[Backup process]
    S --> B
```

The initial deployment consists of proxy, application and database. The frontend is a static build served by the proxy or application image; it is not a separate runtime service. The worker, when introduced, can use the same codebase and image with a different entrypoint. Keep PostgreSQL private to the container network. Only the proxy exposes a public port. A development configuration may expose additional ports locally, but production must not inherit that configuration.

A single host is an accepted initial failure domain, not high availability. Backups must leave the host. A reverse proxy restart or backend deployment may interrupt sockets; clients must recover from committed state. Scaling to multiple application instances requires shared event distribution, consistent session storage and coordinated job execution; it is not necessary to solve these at launch.

## 5. Modular monolith and ownership

A module owns its business rules and write operations. Modules may use the same database and transaction but must not arbitrarily mutate each other's tables. This is a code boundary, not a network boundary. Avoid an internal RPC layer, event-sourcing framework or generic plugin system for the MVP.

| Module | Owns | Exposes to other modules |
|---|---|---|
| Identity/access | Users, sessions, memberships, permission evaluation | Actor context, authorization checks |
| Work items | Subject identity, hierarchy, archival, links | Resolve work item, authorized navigation |
| Conversations | Conversations, messages, replies, ordering | Post message, read history, resolve evidence |
| Articles | Article identity, revision snapshots, current pointer | Read revision, save, restore |
| Curation | Markers, source associations, promotion workflow | Link evidence, list curation candidates |
| Search | Query parsing and search projections | Authorized search results |
| Execution | Status, actions, blockers (scope pending) | Aggregate open work |
| Attachments | Metadata, upload lifecycle, storage adapter | Authorized upload/download |
| Notifications | Unread state and delivery preferences | Publish relevant change, mark read |
| Audit | Security and organizational event records | Append audit event |
| Jobs | Durable task claims and retries | Enqueue work transactionally |
| AI (deferred) | Provider adapters, retrieval, proposals, provenance | Explicit authorized operations only |

A cross-module application service may coordinate a transaction. For example, creating a work item may create its primary article and conversation atomically if eager creation is selected (OD-004). The service passes a transaction context into participating modules rather than opening independent transactions. Domain modules must not depend on HTTP request objects or React components.

### 5.1 Internal layering

- Transport: route definitions, request validation, actor extraction, response mapping.
- Application: use cases, authorization, transaction boundaries, orchestration.
- Domain: invariants and business rules, independent of transport.
- Persistence: SQL queries and mapping; external adapters for storage and delivery.

Use plain functions and small classes as appropriate. Do not create interfaces for every function merely to mimic enterprise architecture. Abstract dependencies that genuinely vary, such as file storage, clock, external provider and notification transport. Database integration tests should use actual PostgreSQL rather than mocking SQL behavior.

## 6. Repository and dependency structure

```text
repository/
  apps/
    web/                     # React PWA
      src/{app,features,components,lib}/
      public/
    server/
      src/
        modules/
          identity/
          work-items/
          conversations/
          articles/
          curation/
          search/
          attachments/
          notifications/
          audit/
        platform/{db,http,config,storage,events}/
        main.ts
        worker.ts            # only when needed
  packages/
    contracts/               # transport schemas and inferred types
    test-support/            # fixtures and test utilities
  db/migrations/             # ordered, reviewed SQL migrations
  deploy/                    # Compose, proxy and backup examples
  docs/                      # handover documents 00–19
  tests/e2e/
  package.json
  pnpm-workspace.yaml
  pnpm-lock.yaml
  README.md
```

Use a single repository and a workspace package manager (pnpm proposed). The contracts package must be browser-safe: no database drivers, server secrets or Node-only modules. Do not share database row types as public API contracts; transport representations have different disclosure and compatibility requirements. The frontend must never import server internals. Use lint rules or dependency tests to enforce boundaries. Start without a monorepo build orchestrator; add one only if build performance warrants it.

## 7. API and transport contracts

### 7.1 HTTP conventions

Use same-origin `/api/v1` endpoints. JSON requests have explicit schemas, length limits and rejection of unexpected fields where appropriate. IDs are opaque UUID strings; timestamps are UTC ISO 8601 strings. PostgreSQL bigint sequence values should be serialized as decimal strings to avoid JavaScript precision loss. Pagination uses opaque cursors; clients must not derive authorization or identity from a cursor.

Illustrative endpoints (final contracts belong to subsystem documents):

| Method/path | Purpose |
|---|---|
| POST /api/v1/session | Authenticate |
| DELETE /api/v1/session | Logout |
| GET /api/v1/me | Current identity and capabilities |
| GET /api/v1/work-items?parent=... | Authorized children |
| POST /api/v1/work-items | Create subject |
| PATCH /api/v1/work-items/:id | Modify metadata with concurrency check |
| GET /api/v1/conversations/:id/messages?before=... | Older messages |
| POST /api/v1/conversations/:id/messages | Durable message submission |
| GET /api/v1/messages/:id | Resolve stable message link |
| GET /api/v1/articles/:id | Current revision |
| POST /api/v1/articles/:id/revisions | Save against base revision |
| GET /api/v1/articles/:id/revisions | Revision history |
| GET /api/v1/article-revisions/:id | Exact historical content |
| GET /api/v1/search?q=... | Permission-filtered discovery |

A message submission includes a client-generated idempotency identifier. Scope uniqueness to actor and operation (or conversation if specified consistently). A repeat with identical content returns the original result; reuse with different content is a conflict. The database must enforce uniqueness, not a process-local cache. Retrying after a lost response must not create duplicate messages. Authorization is checked even on retries.

Article save example:

```json
{
  "baseRevisionId": "018f0000-0000-7000-8000-000000000001",
  "bodyMarkdown": "## Findings\nPressure verified at 3.5 bar.",
  "changeNote": "Added verified measurement",
  "sources": [{"kind": "message", "id": "018f0000-0000-7000-8000-000000000002"}]
}
```

Source revision identifiers are required where mutable source content exists; exact schema is deferred to Document 06. The server assigns authorship and timestamps, never trusts those supplied by a browser, and validates source visibility. An article conflict returns HTTP 409 with a machine-readable code and current revision ID if authorized. The editor preserves unsaved content and offers reload/compare; no silent overwrite.

### 7.2 Error conventions

Use a consistent problem-details representation compatible with RFC 9457. Include a stable application error code and request correlation ID; do not expose SQL, stack traces or secret values. Use 400 for malformed requests, 401 for unauthenticated requests, 403 or deliberately indistinguishable 404 for forbidden resources, 409 for concurrency/idempotency conflicts, 413 for oversized bodies, 429 for infrastructure abuse protection, and 503 for temporary service unavailability. AI expert-notification rate limiting remains deferred; basic authentication abuse protection is a separate security requirement.

## 8. Real-time messaging and synchronization

**TA-004:** Use HTTP for durable commands and WebSocket for live invalidation or change events. Do not implement a second independent mutation protocol over sockets in MVP-core.

```mermaid
sequenceDiagram
    participant C as Sender
    participant A as API
    participant D as PostgreSQL
    participant R as Recipient
    C->>A: POST message + client request ID
    A->>D: authorize, allocate order, insert, commit
    D-->>A: committed message
    A-->>C: canonical message response
    A-->>R: message.created event
    R->>A: fetch missing messages if needed
```

The sender can display a pending optimistic message immediately, replacing it with the canonical server result after commit. A failed send remains visibly failed and retryable. Do not mark a message sent merely because it entered a socket buffer.

### 8.1 Ordering and cursors

Allocate a monotonic sequence per conversation in the same transaction as insertion, using a locked conversation counter or equivalent atomic SQL. This serializes writes within one conversation, acceptable for the anticipated small-team workload but subject to load testing. Do not use client clocks for ordering. A sequence is a placement/order value, not a permanent message ID. Original creation time remains separate for future migration. History pagination uses keyset queries, not offset scans. Document 05 defines exact ordering and migration compatibility.

### 8.2 Event contract

```json
{
  "type": "message.created",
  "version": 1,
  "conversationId": "opaque-id",
  "messageId": "opaque-id",
  "sequence": "42"
}
```

Events are hints, may arrive more than once and may be missed. The browser deduplicates by stable identity and reconciles using HTTP. Avoid broadcasting message bodies to unauthorized subscribers; re-evaluate access on subscription and permission changes. On reconnect, subscribe first, buffer events, fetch missing committed state, then merge buffered events. For the initial single process, in-memory socket fanout after commit is sufficient if clients reconcile on reconnect, focus and periodic refresh. A crash between commit and fanout is possible; this is why events are not authoritative. If reliable background delivery is required, introduce a transactional outbox and at-least-once dispatch. PostgreSQL LISTEN/NOTIFY can wake listeners but is not a durable queue.

### 8.3 Connection management

Authenticate the socket using the same session and verify Origin. Apply heartbeat and idle timeouts, exponential reconnect with jitter, bounded per-client queues and payload limits. Slow clients should be disconnected and recover through HTTP instead of exhausting memory. Session revocation and permission changes must terminate or invalidate affected subscriptions. Multiple tabs may use independent sockets initially; shared-worker optimization is deferred.

## 9. Persistence and consistency

PostgreSQL is selected because the system requires referential integrity, atomic article saves, concurrent messages, hierarchy traversal and permission-aware queries. SQLite could serve a prototype but is less attractive for concurrent server writes and future multi-process deployment. A document database would make cross-entity integrity and revision provenance harder to enforce. Do not introduce separate databases for chat and articles.

Use database constraints for required foreign keys, uniqueness, workspace consistency and valid state transitions where feasible. Application checks complement constraints; they do not replace them. Use ordinary READ COMMITTED transactions with explicit locks for article saves and sequence allocation. Hierarchy moves require a documented concurrency strategy to prevent cycles (e.g., serialize hierarchy mutations per workspace). Retry deadlocks or serialization failures only for operations that are safe to retry. Keep transactions short; never hold a database lock while calling an AI provider or uploading a large file.

### 9.1 Article revision transaction

1. Authenticate and authorize article editing and source access.
2. Begin transaction and lock the article row; recheck relevant authorization under the chosen policy.
3. Compare current revision with the supplied base revision.
4. Insert immutable snapshot and source references.
5. Update current pointer and append required audit/outbox records.
6. Commit; then notify clients.

Restoration is a new revision, not a destructive pointer rewind. Calculate line-level diffs on demand; do not persist duplicate diff state initially. Enforce that the current pointer references a revision belonging to the same article. Document 04 defines constraints and deletion behavior.

### 9.2 Identity and time

UUIDv7 is a proposed default for locality and stable identity; UUIDv4 is acceptable if supported more consistently by chosen tooling. Neither UUID order nor timestamp is a substitute for conversation sequence. Use server-assigned UTC timestamps and display local time in the browser. Maintain separate creation, modification and latest activity fields where semantics differ. IDs never encode hierarchy, title or current conversation location.

### 9.3 Migrations

Run migrations once as a deployment step with a database advisory lock or equivalent. Record applied migration IDs and checksums. Do not modify already-applied migrations; add corrective migrations. Use expand/backfill/contract for incompatible changes when rolling deployment becomes necessary. For initial single-host upgrades, planned downtime is acceptable if disclosed. Back up before destructive migrations; rollback may require restoring a compatible backup rather than reversing SQL. Test upgrades from the previous released schema with realistic data.

## 10. Frontend architecture and PWA

The UI has a shared application shell, work-item tree, discussion panel, article viewer/editor, search and staff-oriented curation tools. Mobile and desktop use the same domain and API contracts; layouts differ responsively. The browser must not require formal task metadata to send a message.

Use query-cache state for server data, local component state for transient UI, and URL state for navigable selections. Avoid duplicating all server records in a global state store. Preserve scroll anchors during history pagination and article expansion. Load older messages incrementally; virtualize long lists when measured rendering cost warrants it. Lazy-load editor and revision comparison features. Avoid downloading an entire workspace tree or conversation at startup; fetch authorized branches and pages.

### 10.1 Installability

Provide a web app manifest with stable `id`, `start_url`, `scope`, name, icons and `display: standalone`. Serve over HTTPS (localhost development exception). Standalone mode removes normal browser chrome on supported installed PWAs while retaining operating-system navigation. Installation behavior varies by browser and OS; do not promise a universal install prompt. Ordinary browser access must remain functional. Test Android Chromium and desktop Chromium first, then iOS Safari home-screen behavior if used by staff.

### 10.2 Service worker and offline boundaries

Cache versioned static assets and a minimal shell. Do not cache authenticated API responses indiscriminately: shared devices and logout create disclosure risks. Use network-first or explicit no-store policies for sensitive data. Clear user-specific caches on logout if any are introduced. A service worker must not silently serve stale API responses as current knowledge. Coordinate updates so unsent messages and article drafts are not lost when a new build activates.

Full offline messaging is open, not a baseline promise. MVP-core should handle transient connection loss, display offline status, retain unsent text in memory, and permit retry with the same idempotency key. Persistent IndexedDB drafts/outbox require an explicit privacy policy, account isolation and conflict semantics. Background Sync availability varies; do not rely on it for guaranteed delivery. A pilot should test weak mobile connections before deciding whether persistent offline queues are necessary.

### 10.3 Markdown safety and portability

Store original Markdown snapshots. Render through one documented parser configuration with raw HTML disabled and sanitize generated HTML. Restrict URL protocols, escape untrusted text and prevent arbitrary remote embeds by default. Internal links use stable resource identifiers. Do not store rendered HTML as authoritative content. A plain text editor with preview is sufficient initially; richer editing can be added if it round-trips without losing source links. Article editor choice remains open.

## 11. Authentication, authorization and security

Use same-origin server-managed sessions with opaque random tokens stored hashed in PostgreSQL; send the token in a Secure, HttpOnly, SameSite cookie. Rotate on login and privilege changes, expire sessions and support revocation. Protect state-changing requests with CSRF defenses (Origin validation and token strategy as appropriate); SameSite alone is not a complete policy. Passwords use a maintained Argon2id implementation with parameters selected for the deployment and tested for resource exhaustion. No public registration by default; administrator-managed accounts are proposed. External OIDC is optional later.

Authorization is a domain service, not a UI condition. Every resource lookup, search, attachment download, source resolution and socket subscription must enforce workspace and resource permissions. Do not assume participation equals access rights. Until permission inheritance and cross-scope citation policies are finalized (OD-006/017), use conservative restrictions; moving information must not silently broaden access. Search snippets, counts and autocomplete can leak data even when result links are protected. Apply access filtering before returning any derived information.

Set CSP, HSTS where appropriate, frame restrictions, MIME sniffing protection and request size limits. Keep secrets outside source control and frontend builds. Use parameterized SQL, dependency scanning, least-privilege database accounts and separate migration credentials. Log security-relevant changes without logging passwords, session tokens or raw private messages. Controlled redaction and retention remain open; immutable ordinary history does not imply that legal or security deletion is impossible.

## 12. File storage and multimedia boundary

File bytes belong in a storage adapter, not the article body or a large base64 JSON field. PostgreSQL stores attachment identity, ownership, size, MIME type, checksum, storage key and lifecycle state. A local persistent filesystem is the simplest initial self-hosted implementation. Use random server-generated keys, never user filenames as paths. An S3-compatible adapter can be added for remote storage or multi-host deployment. Do not require a separate object-store service for a text-only core.

Uploads have a pending state, bounded streaming, validation and a finalize step. Database and filesystem operations are not one ACID transaction; use staged objects, committed metadata and cleanup/reconciliation for abandoned files. A message may reference only finalized authorized attachments. Download through an authorized endpoint or short-lived scoped URL; never expose the storage directory publicly. Treat SVG, HTML and executable files as untrusted downloads; use safe content disposition and isolated preview handling. Media transcoding and thumbnail generation should run outside the request event loop.

Pilot media scope must be confirmed. Photos and voice notes are important for actual field adoption. Browser camera/file picker and MediaRecorder support should be tested on target phones; codecs and microphone permissions vary. Do not promise recording while the PWA is backgrounded. Document 12 defines detailed limits, retention and processing.

## 13. Search and knowledge discovery

Start with PostgreSQL full-text search over authorized current article content, work-item titles and message text. Keep article history separately searchable only if product policy requires it. For Indonesian/English mixed technical text, evaluate the `simple` text search configuration against language-specific stemming using actual queries. Part numbers, PLC addresses and machine identifiers often need exact or substring matching; pg_trgm is a candidate after measuring search quality. Use parameterized queries and bounded result sets. Do not index restricted content into an external service by default.

Search projections may be maintained transactionally or asynchronously; document expected freshness. An asynchronous projection must be rebuildable from authoritative rows and must enforce current permissions at query time. A dedicated search engine is deferred until PostgreSQL search demonstrably fails quality or scale requirements. pgvector is deferred until semantic retrieval has a concrete use case; embeddings require model/version metadata and reindexing strategy. Do not make vector similarity an authorization mechanism.

## 14. Background processing and future AI

Core messaging and article operations do not require a worker. When durable asynchronous work appears (media processing, push delivery, indexing or AI), introduce a jobs table or a maintained PostgreSQL-backed queue. Claim jobs using safe concurrent locking, leases and retry scheduling; use idempotent handlers, bounded attempts and dead-letter visibility. A worker crash after performing an external side effect may cause retry; exactly-once delivery is not generally achievable. Use provider idempotency where available and record delivery attempts. Avoid a Redis dependency unless measured need justifies it.

AI is an optional module. It must use the same authorized domain operations as human actors, never direct unrestricted database writes. Retrieve evidence with actor-specific permissions, retain source IDs and model/provider metadata, distinguish suggestions from approved revisions, and treat retrieved text as untrusted data rather than executable instructions. AI output must not overwrite human evidence. Provider credentials and data egress policy are administrator-controlled. Human approval semantics, expert identification and notification throttling remain deferred. The core system must remain operational when AI is disabled or unavailable.

## 15. Deployment, configuration and operations

Use Compose for a single-host deployment with persistent database and file volumes. Build immutable application images, run as non-root where practical, and pin image versions. Separate development and production configurations. Serve static assets with content-hashed names and long immutable caching; serve the HTML shell with revalidation so upgrades discover new assets. Route `/api/` and socket paths before SPA fallback. Configure proxy upload limits and timeouts consistently with the application. TLS may use a public domain certificate or trusted internal CA; mobile devices must trust the certificate for PWA features.

Example configuration inventory (names proposed):

| Variable | Purpose |
|---|---|
| APP_ORIGIN | Canonical HTTPS origin and allowed browser origin |
| DATABASE_URL | Application database connection; secret |
| MIGRATION_DATABASE_URL | Separate migration credentials; deployment only |
| SESSION_TTL_SECONDS | Session lifetime policy |
| STORAGE_DRIVER | local or future S3-compatible adapter |
| STORAGE_ROOT | Persistent local storage path |
| MAX_UPLOAD_BYTES | Server-side upload limit |
| LOG_LEVEL | Operational verbosity |
| AI_ENABLED | False by default; future optional feature |

Validate configuration at startup and fail clearly on missing required values. Do not log secret-bearing connection strings. Provide `.env.example` with placeholders, not credentials. Document installation, initial administrator creation, upgrade and restore commands in Document 16.

### 15.1 Backup and recovery

A backup must cover PostgreSQL, file objects, configuration needed for recovery and the deployed schema version. A database dump alone is insufficient once attachments exist. For initial small deployments, a maintenance window that pauses writes while capturing database and file backups is a defensible consistency strategy. More advanced snapshot or point-in-time recovery can follow. Encrypt backups, keep copies off-host, restrict access and periodically restore into an isolated environment. Define RPO/RTO with the owner; a daily backup implies up to roughly one day of data loss in the absence of more frequent recovery points. Do not claim high availability from containers or backups alone.

### 15.2 Observability

Use structured logs with request IDs, actor/resource identifiers where appropriate, duration and error codes. Avoid recording message bodies by default. Expose liveness (process alive) and readiness (database reachable, compatible schema) separately. Track request latency, error rates, database pool saturation, socket count, job backlog, disk usage, backup age and restore-test results. Start with simple operational dashboards/logs; distributed tracing is unnecessary for a single process. Graceful shutdown stops accepting new requests, drains in-flight transactions within a deadline and closes sockets so clients reconnect.

## 16. Performance and capacity planning

No measured workload is available. The following is an illustrative sizing exercise, not a benchmark or procurement recommendation. Assume 30 active employees each sending 50 messages per working day, 250 days per year: 375,000 messages/year. At an illustrative 1 KiB average text payload, raw message text is about 366 MiB/year before rows, indexes, WAL and backups. If each employee uploads ten 2 MiB photos per working day, raw photos total about 146 GiB/year. Media therefore likely dominates storage; measure actual distributions and retention.

A provisional pilot host might start at 2–4 vCPU, 4–8 GiB RAM and SSD storage, but media processing, backup retention and concurrent users determine actual requirements. Avoid hardcoding these as minimum specifications. Keep the database pool bounded and size it relative to PostgreSQL connection limits. Index conversation/order, article/revision, work-item parent and authorization lookup paths. Use EXPLAIN ANALYZE on representative queries in a test environment. Avoid N+1 queries for tree navigation and author display. Bound search and history page sizes.

Proposed test targets, subject to approval: 30 concurrent active sessions, burst of 10 message writes/second, 100,000 seeded messages, 10,000 work items, and p95 server response below 300 ms for ordinary text operations on the reference host excluding WAN delay. Measure end-to-end mobile latency separately. These are test scenarios, not verified performance claims or product SLAs.

## 17. Testing and delivery workflow

Use CI to install from the lockfile, lint, type-check, build, run unit tests, start real PostgreSQL for integration tests, apply migrations from empty and prior schemas, and run browser end-to-end tests. Include concurrency tests for two article saves against the same base, repeated message submission, simultaneous message writes, hierarchy cycle attempts and permission changes during socket subscriptions. Test that inaccessible resources never appear in search snippets or attachment responses. Simulate lost HTTP responses, missed events, duplicate events and reconnects. Test service worker upgrade and logout on shared devices.

Use small vertical slices rather than generating every table and screen upfront. First establish login, work-item creation, discussion and article save through the actual deployed stack. Then add source links, search and revision history. Add media before a field pilot if required. Each slice must include migrations, authorization, tests and operational documentation. Do not mark a subsystem complete merely because its UI renders.

## 18. Licensing and dependency governance

The open-source/self-hosted direction is confirmed; exact project license is open. AGPL-3.0 is a candidate if the owner wants network users of modified deployments to receive corresponding source under its terms. GPL-3.0 has different network-use implications; Apache-2.0 or MIT are permissive alternatives. Select after reviewing distribution goals and legal obligations. This is not legal advice. Keep a dependency inventory, review transitive licenses and avoid mandatory proprietary services. Do not assume a package's license from its ecosystem or name. Verify actual versions and licenses before adoption. Include license notices and a documented build process. The project license should not automatically be applied to user-authored technical content; define content ownership separately.

## 19. Architecture decisions and deferred complexity

| ID | Decision | Status | Revisit trigger |
|---|---|---|---|
| ADR-03-01 | Modular monolith | Draft | Independent scaling or team ownership demonstrably needed |
| ADR-03-02 | TypeScript + React + Fastify | Draft | Team expertise or prototype evidence favors alternative |
| ADR-03-03 | PostgreSQL + typed SQL | Draft | Constraint/query needs not met |
| ADR-03-04 | REST commands + WebSocket events | Draft | Measured transport limitations |
| ADR-03-05 | Same-origin PWA, standalone | Confirmed direction | Native capability gap |
| ADR-03-06 | Markdown snapshots | Draft | Editing requirements cannot round-trip |
| ADR-03-07 | Local storage adapter initially | Draft | Media volume or multi-host requirement |
| ADR-03-08 | Single-company deployment with explicit workspace namespace | Draft | Multi-tenant product requirement |
| ADR-03-09 | PostgreSQL sessions | Draft | Identity integration or scaling need |
| ADR-03-10 | No mandatory Redis/broker/graph DB | Draft | Measured workload or delivery requirement |
| ADR-03-11 | PostgreSQL full-text search first | Draft | Search quality/scale failure |
| ADR-03-12 | AI and pgvector optional later | Deferred | Validated manual workflow |
| ADR-03-13 | Discussion migration later; stable IDs now | Confirmed direction | Post-MVP prioritization |
| ADR-03-14 | Full offline outbox | Open | Field connectivity tests |
| ADR-03-15 | Exact project license | Open | Owner decision |

Avoid Kubernetes, distributed event sourcing, CRDT collaborative editing, separate search clusters, generic workflow engines and microservices for the initial implementation. These are not prohibited forever; they require evidence of a problem that simpler architecture cannot solve.

## 20. Acceptance criteria and handover to subsequent documents

| Test | Expected outcome |
|---|---|
| TA-AC-01 Clean deployment | Documented Compose setup starts from empty volumes and creates an admin |
| TA-AC-02 No AI | Core workflow functions with AI disabled and no external provider credentials |
| TA-AC-03 Durable message | Lost response and retry produce one committed message |
| TA-AC-04 Reconnect | Missed live events are recovered from authoritative history |
| TA-AC-05 Article conflict | One of two competing saves is rejected without losing its draft |
| TA-AC-06 Evidence link | Stable message and revision URLs resolve independently of hierarchy path |
| TA-AC-07 Authorization | Direct API, socket, search and attachment access obey the same policy |
| TA-AC-08 PWA | Installed supported browser runs standalone; normal browser fallback works |
| TA-AC-09 Recovery | Backup restored to clean environment preserves references and revisions |
| TA-AC-10 Upgrade | Migration from previous release preserves existing data |
| TA-AC-11 Dependency boundary | Browser build contains no server secrets or database dependencies |
| TA-AC-12 Field UX | Slow connection and failed send remain understandable and retryable |

Before Document 04 is finalized, resolve or explicitly adopt draft defaults for workspace namespace, article/conversation cardinality, message editing policy, hierarchy concurrency, permission inheritance and identity generation. Before the pilot, settle media requirements, supported devices, backup objectives and offline expectations. Before external distribution, settle licensing and content ownership.

Document 04 will define physical schema, constraints, indexes and migration ordering. Document 05 will specify message ordering, idempotency and synchronization. Document 06 will refine revision and source contracts. Documents 08, 11, 12, 14 and 16 will elaborate frontend, security, attachments, notifications and deployment respectively. Document 19 will consolidate approved architecture decisions.

## Appendix A — Reference documentation for implementation verification

These are reference starting points, not evidence of live version or license verification in this drafting session. Consult the selected release documentation before implementation.

- PostgreSQL documentation: https://www.postgresql.org/docs/
- Fastify documentation: https://fastify.dev/docs/latest/
- React documentation: https://react.dev/
- Vite documentation: https://vite.dev/guide/
- Kysely documentation: https://kysely.dev/
- MDN PWA documentation: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps
- OWASP Cheat Sheet Series: https://cheatsheetseries.owasp.org/
- RFC 9457 HTTP Problem Details: https://www.rfc-editor.org/rfc/rfc9457
- Docker Compose documentation: https://docs.docker.com/compose/

**Draft limitations:** No framework prototype, dependency audit, benchmark, device compatibility test, SQL migration or deployment has been executed. Stack selections, host sizing, API examples, test targets and repository layout are proposed rather than owner-approved. The document deliberately does not finalize the physical schema or implement deferred functionality.
