# 05 — Messaging Subsystem

**Project:** Knowledge Management & Project Collaboration System (working title)  
**Version:** 0.1 — draft for review  
**Dependencies:** Documents 00–04  
**Related:** 06 Articles, 07 Curation, 08 Frontend, 09 Search, 11 Security, 12 Media, 13 Migration, 14 Notifications, 17 Testing  
**Audience:** Backend and frontend developers, coding agents, reviewers and testers

## 1. Purpose and scope

Messaging is the primary capture interface for technicians, not an auxiliary commenting feature. It must be sufficiently low-friction that employees use it for ordinary work without preparing formal reports. Supervisors subsequently consolidate observations into living articles. The original discussion remains evidence, not a mutable representation of current conclusions.

A work item has a primary discussion independent of its primary article. The current draft creates both eagerly, using stable IDs. Parent and child work items have their own discussions; sending to a parent does not automatically duplicate messages in children. Users will sometimes choose the wrong discussion. Future migration must correct placement without changing identity or authorship.

Status labels: **Confirmed** means established product direction; **Draft** means recommended implementation; **Open** means unresolved; **Deferred** means outside MVP-core. The text-only MVP-core and multimedia pilot distinction is proposed, not a final product commitment.

| Capability | Scope |
|---|---|
| Text, author and original timestamp | Confirmed core |
| Stable message links, replies, incremental history | Draft core |
| Live synchronization and safe retry | Draft core |
| Immutable committed text | Draft pending retention policy |
| Photos, documents, voice, video | Pilot or later; confirm scope |
| Full offline persistence, read receipts, typing, presence | Open or deferred |
| Moving and extracting discussions | Confirmed post-MVP |
| AI participation and automated curation | Deferred |

Do not build a general-purpose messaging platform, end-to-end encryption protocol, federation, call service, or branching AI conversation engine as part of this module. Server-side search and curation require server access to message content under the proposed architecture.

## 2. Requirements and invariants

| ID | Requirement | Status |
|---|---|---|
| MS-001 | An authorized employee can send text without mandatory classification or task metadata. | Confirmed |
| MS-002 | Every committed message has a globally unique permanent ID. | Draft |
| MS-003 | Authorship and original creation time are assigned by the server and preserved. | Draft |
| MS-004 | Conversation sequence determines canonical display order. | Draft |
| MS-005 | Retrying the same logical send cannot create a duplicate committed message. | Draft |
| MS-006 | A successful send response implies a committed database transaction. | Draft |
| MS-007 | Live events are hints; missing events cannot permanently hide committed messages from a connected client that reconciles. | Draft |
| MS-008 | Article evidence references resolve independently of message placement. | Confirmed |
| MS-009 | All read, write, search, subscription and permalink operations enforce authorization. | Draft |
| MS-010 | History is retrieved in bounded pages, with stable scroll position. | Draft |
| MS-011 | A failed or uncertain send is distinguishable from a committed message. | Draft |
| MS-012 | Committed text is not silently overwritten. | Confirmed principle |
| MS-013 | Future relocation preserves identity, original timestamp, author and evidence. | Confirmed post-MVP |

These refine MSG-001–012 in Document 01. Requirements MS-002–007 implement the database invariants of Document 04. A message is not a verified fact merely because it is immutable. Corrections, disagreement and later findings remain normal discussion behavior.

## 3. Domain model and ownership

```mermaid
erDiagram
    WORK_ITEM ||--|| CONVERSATION : primary_discussion
    CONVERSATION ||--o{ MESSAGE : current_placement
    USER ||--o{ MESSAGE : authors
    MESSAGE o|--o{ MESSAGE : replied_to_by
    CONVERSATION ||--o{ PARTICIPANT : subscription
    MESSAGE ||--o{ REVISION_SOURCE : evidence
    MESSAGE ||--o{ MESSAGE_MARKER : curation
```

The physical schema is Document 04 section 7, not a new parallel schema. `messages.id` is the permanent identity; `conversation_id` and `sequence` represent current placement. `workspace_id` is the ownership boundary. `author_id` identifies the authenticated sender, not the technician named in a report. `created_at` is server creation time, not necessarily the time an observation occurred. If reporting an earlier observation, include that time in the body initially.

`client_request_id` is a client-generated UUID scoped by workspace and author. It is not the message ID. `request_digest` stores a hash of the original logical request. `reply_to_message_id` is a stable message ID, nullable. `conversation_participants` records participation/subscription, not authorization. Do not infer access from subscription or from having authored a message.

The conversation module owns message writes, ordering, history and stable resolution. Work-item module owns hierarchy and lifecycle. Security module supplies authorization policy. Article module owns revision references; curation module owns markers. Notification module consumes committed events. No other module should insert directly into messages or allocate its own sequence.

## 4. Message content and presentation

### 4.1 Text contract

Use UTF-8 plain text in MVP-core, preserving whitespace and newlines. Draft maximum: 16 KiB UTF-8 body and 32 KiB HTTP JSON request; enforce byte limits server-side before persistence. Reject empty or whitespace-only text, NUL and invalid Unicode scalar sequences. Define whitespace validation consistently in browser and backend; database btrim check alone does not cover every Unicode whitespace character. Do not silently trim meaningful leading or trailing spaces, normalize Unicode, or rewrite line endings after a request key has been assigned. JSON escape spelling is not part of content identity.

Render text as text, not HTML. If linkification is enabled, use a maintained parser, allow safe schemes (HTTP/HTTPS initially), and escape all text. Do not fetch link previews in core; server-side URL fetching introduces SSRF and privacy concerns. Markdown remains the article format; rich message formatting is optional later. Do not impose a report template, title, status, tag or machine identifier on a send.

### 4.2 Author and time

Show author display name and local-time representation of server `created_at`; include date separators and full timestamp on demand. Store UTC ISO 8601 in API responses. Group adjacent messages visually if useful, but preserve per-message identity and accessible metadata. Names may change; historical authorship is tied to user ID. Historical display-name snapshots are open, not in the baseline schema. Disabled accounts remain resolvable for historical attribution.

### 4.3 Replies

One optional reply target per message. MVP send validates target exists, is readable, and belongs to destination conversation. A reply does not create a separate thread or duplicate the target body. Render a short authorized preview or a generic unavailable state. Selecting it navigates to the target using its stable ID. Do not recursively embed reply chains. Future migration may create cross-conversation replies; preserve target ID and recheck access on navigation. Do not enforce same-conversation reply placement as a permanent composite foreign key.

## 5. Ordering and timestamps

Each conversation has `last_sequence bigint`, initialized to zero. A successful send allocates the next sequence under the conversation row lock in the same transaction as insert. This provides a total order within a conversation, not across conversations. Rollback undoes allocation. Sequence is serialized as a decimal string in JSON; use BigInt or exact decimal comparison, never JavaScript Number or lexicographic sorting.

Server `created_at` may use transaction start time (`now()` in Document 04); it is not a strict commit clock. A transaction started earlier may acquire the sequence lock later. UI order is sequence, not timestamp, UUIDv7, client clock, or event arrival order. Do not reorder canonical history by timestamps. Date grouping must tolerate unusual timestamp order. Future migration can introduce gaps and older timestamps at new placements. `last_sequence` is not message count.

Pending local messages do not have authoritative sequence. Show them in a distinct pending region at the end, ordered by local enqueue order. Replace with canonical records when acknowledged. Concurrent sends from different devices may appear in a different order from their optimistic positions. If strict ordering of multiple sends from one device matters, serialize that device's send queue; cross-device ordering remains server-defined.

## 6. Message lifecycle and client state

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Pending: submit and freeze payload
    Pending --> Committed: canonical HTTP result
    Pending --> Uncertain: timeout or connection loss
    Pending --> Failed: definitive rejection
    Uncertain --> Pending: retry same request ID
    Failed --> Draft: edit and assign new request ID
    Uncertain --> Committed: authorized reconciliation
    Committed --> [*]
```

Draft is mutable local composer text. On send, freeze destination, body, reply target and request UUID. Keep this record separately from the editable composer so a second message does not overwrite the first. Pending means request in progress, not delivered. Uncertain means server outcome unknown (timeout, lost connection, ambiguous 5xx). Failed means definitive rejection, such as invalid body or denied access. Committed means canonical record received or otherwise reconciled with matching request identity. No delivered/read indicators in MVP-core; a committed message is not evidence that another employee saw it.

Retry uncertain sends using exactly the same logical payload and request ID. Editing the payload creates a new logical send and new key; warn if the old request may already have committed. Do not offer a misleading cancel guarantee after transmission: discarding a local pending record cannot undo a committed message. Retain failed text for copying or editing. On authentication expiration, preserve in-memory draft and require reauthentication before retry, only for the same user and workspace. Never replay one account's queue under another account.

Core retains unsent content in memory during transient disconnects. Reload, browser termination or OS eviction can lose it; disclose this limitation in UI where appropriate. Persistent IndexedDB outbox is a separate decision requiring account isolation, logout cleanup and privacy review. Do not claim offline delivery or background sync guarantees.

## 7. HTTP API contracts

All routes below use `/api/v1`, authenticated same-origin sessions and the workspace scope resolved and validated by the server (exact workspace selection mechanism belongs to Document 11). JSON uses camelCase, UTC timestamps and decimal sequence strings. Reject unknown write fields where practical. Never accept author ID, server timestamp, sequence or workspace ownership from the request as authoritative.

| Method and route | Purpose |
|---|---|
| POST /conversations/:id/messages | Submit durable message |
| GET /conversations/:id/messages | Latest page, older history or bounded catch-up |
| GET /messages/:id | Resolve canonical message and authorized current placement |
| GET /messages/:id/context | Retrieve bounded surrounding history |

The first three routes follow Document 03; context route is a proposed addition. No edit/delete/move route in MVP-core. Conversation creation occurs through work-item creation, not through arbitrary chat creation in the baseline model.

### 7.1 Send request

```http
POST /api/v1/conversations/018f0000-0000-7000-8000-000000000001/messages
Content-Type: application/json
```

```json
{
  "clientRequestId": "018f0000-0000-7000-8000-000000000002",
  "body": "Left chain becomes noisy below 1.5 bar.",
  "replyToMessageId": null
}
```

Require clientRequestId and body; omitted reply target is equivalent to null. Validate UUIDs and body limits. A fresh commit returns 201; authorized replay returns 200 with the existing canonical record. Example response (illustrative IDs):

```json
{
  "message": {
    "id": "018f0000-0000-7000-8000-000000000003",
    "conversationId": "018f0000-0000-7000-8000-000000000001",
    "sequence": "42",
    "author": {"id": "018f0000-0000-7000-8000-000000000004", "displayName": "Technician A"},
    "createdAt": "2026-12-18T12:15:00.000Z",
    "body": "Left chain becomes noisy below 1.5 bar.",
    "replyToMessageId": null,
    "clientRequestId": "018f0000-0000-7000-8000-000000000002"
  },
  "replayed": false
}
```

Expose clientRequestId only to the originating author, including that author's history responses, so an event-driven refresh can reconcile pending sends even before POST returns. Do not expose request_digest. A replay after migration returns current placement only if both the original request destination and current message are authorized; otherwise use generic denial. No duplicate event is necessary on replay. Other authorized devices may receive the message through ordinary history.

### 7.2 History and catch-up

`GET /conversations/:id/messages?limit=50` returns latest page in ascending sequence order. `before=<opaque cursor>` requests older rows strictly below the cursor. `after=<opaque cursor>` requests newer rows strictly above the cursor, ascending. `before` and `after` are mutually exclusive. Default 50, maximum 200 as Document 04. Query limit+1 to determine whether more rows exist. A cursor encodes version, conversation, direction and sequence; validate scope and format, optionally authenticate encoding with server HMAC. It is not an access token. Reject malformed or wrong-scope cursor. A null cursor is not a valid substitute for a conversation ID.

```json
{
  "messages": [],
  "page": {
    "olderCursor": null,
    "newerCursor": null,
    "hasMore": false,
    "highWaterSequence": "0"
  }
}
```

Example empty initial conversation. Return a usable newerCursor even for an empty page when catch-up is needed (e.g. encode sequence zero or requested boundary). `hasMore` refers to the requested direction; latest defaults to older. For latest/older page, derive olderCursor from lowest returned sequence; for catch-up derive newerCursor from highest returned sequence or retain input boundary when empty. Cursor tokens are opaque to the client. High-water sequence is a snapshot upper bound, not proof that the client has fetched every message up to it. Use one SQL statement or short read-only REPEATABLE READ transaction to obtain page and high-water consistently; no long-lived snapshot across HTTP requests. The catch-up client can use an optional fixed `through` cursor (same scope) to bound a reconciliation cycle while new messages continue arriving. This is a proposed refinement to Document 04.

For backward paging, query DESC then reverse returned rows. For forward paging, query ASC. Never use OFFSET for ordinary history. A missing row at a sequence does not mean corruption; future migration creates gaps. Do not advance synchronization cursor merely because an event reports a higher sequence. Advance only through successful ordered HTTP pages, or initial latest snapshot under the protocol in section 10.

### 7.3 Stable message resolution

`GET /messages/:id` returns canonical message DTO with current conversation and work-item routing information if authorized. A UI permalink such as `/m/:id` resolves through this API and navigates to the current discussion. Do not encode conversation as a required part of the permanent link. If legacy contextual URLs are supported, redirect only after authorization. Context endpoint accepts bounded `beforeCount` and `afterCount` (draft 25 each, combined max 100), resolves target and neighbors in one consistent snapshot, returns ascending rows and pagination cursors. A missing or forbidden target returns indistinguishable 404. Never fetch entire history to locate a message.

### 7.4 Errors

Use problem-details JSON compatible with RFC 9457 and stable application codes. Example:

```json
{
  "type": "about:blank",
  "title": "Conflict",
  "status": 409,
  "code": "IDEMPOTENCY_KEY_REUSED",
  "requestId": "correlation-id"
}
```

| HTTP | Code (draft) | Client behavior |
|---|---|---|
| 400 | INVALID_REQUEST / INVALID_CURSOR | Correct request, no blind retry |
| 401 | AUTH_REQUIRED | Reauthenticate same account |
| 404 | RESOURCE_NOT_FOUND | Generic unavailable state |
| 409 | IDEMPOTENCY_KEY_REUSED | Stop retry; investigate local key reuse |
| 409 | CONVERSATION_NOT_WRITABLE | Preserve text; refresh lifecycle state |
| 413 | PAYLOAD_TOO_LARGE | Reduce body; new key for edited send |
| 422 | INVALID_MESSAGE / INVALID_REPLY | Correct input; new key |
| 429 | REQUEST_LIMITED | Respect Retry-After if supplied |
| 503 | TEMPORARILY_UNAVAILABLE | Bounded retry with same key |

Do not leak forbidden reply IDs, SQL errors or internal paths. Distinguish infrastructure abuse limits from deferred AI notification rate limiting. A network failure or generic server error may occur after commit; treat it as uncertain rather than proof of rejection.

## 8. Persistence and send transaction

Use Document 04 schema and SQL migrations. The following is implementation pseudocode, not executed production code. Canonical digest proposal: SHA-256 over UTF-8 JSON encoding of a fixed array `[1, destinationUUID, body, replyUUIDOrNull]`. Canonicalize UUID case to lowercase and validate Unicode before hashing. Use a single shared implementation with test vectors; never hash mutable placement or transport headers. Future media request version adds ordered attachment IDs without changing interpretation of historical requests.

```text
send(actor, destination, input):
  validate syntax and size
  digest = canonicalDigest(destination, input)
  try:
    begin transaction
      authorize destination read and actor membership
      existing = lookup(workspace, actor, clientRequestId)
      if existing:
        authorize existing current placement read
        require existing.digest == digest
        return existing after transaction completes
      authorize destination write and lifecycle
      validate reply target and visibility
      allocate sequence by updating conversation counter
      insert message with server UUID, actor, sequence, body, digest
    commit
  catch exact idempotency unique violation:
    rollback entire transaction
    resolve existing in fresh authorized transaction
    verify digest; return replay or conflict
  after commit: publish lightweight event best effort
  return canonical result
```

This refines Document 04 section 7.1: replay is a read of a previous successful operation and need not require current write access if the original and current locations remain readable. Document 04 must be reconciled if its authorization wording is interpreted more strictly. New sends always require current write access. Authorization checks and writes must have a defined concurrency boundary; see section 12. Do not publish before commit, and do not let a failed socket send turn a committed database write into an apparent definitive failure.

```sql
UPDATE km.conversations
SET last_sequence = last_sequence + 1
WHERE workspace_id = $1 AND id = $2
RETURNING last_sequence;
```

Insert uses the returned sequence in the same transaction. Require exactly one counter row. Unique `(workspace_id, conversation_id, sequence)` enforces placement; unique `(workspace_id, author_id, client_request_id)` enforces request identity across destinations. Two concurrent requests can pass initial lookup; the database uniqueness constraint is final arbiter. Identify the actual idempotency constraint, not every SQLSTATE 23505. Roll back before querying the winner. A different uniqueness violation is an internal error or distinct conflict. Retry serialization/deadlock failures only with bounded attempts and the same request identity. Never hold counter lock during network calls, media upload or WebSocket fanout.

### 8.1 Commit ambiguity

If the database connection fails during COMMIT, the server may not know whether it succeeded. Do not invent a definitive failure. Resolve by retrying the same key in a fresh connection when possible, or return a temporary/uncertain error. The client can retry safely. A crash after commit but before response is handled identically. Idempotency persists for the lifetime of retained messages; future hard deletion requires a separate tombstone/key-retention policy to avoid accidental recreation.

## 9. Real-time transport

REST performs durable commands; WebSocket distributes lightweight change hints. Single backend process with in-memory subscription registry is the draft core deployment. PostgreSQL remains authoritative. Do not introduce Redis, a broker or durable outbox merely for basic live display. Multi-process deployment requires cross-process invalidation or periodic reconciliation sufficient for its service objectives.

Proposed endpoint `/api/v1/ws`. Authenticate upgrade using session cookie, validate Origin against configured origins, enforce TLS in production, bound connection count and frame size. Do not pass session tokens in query strings. Require protocol version 1. Subscribe only to authorized conversations. Revalidate on permission changes and session expiration; heartbeat and idle handling are specified with Document 14.

```json
{"type":"subscribe","version":1,"requestId":"sub-1","conversationId":"018f0000-0000-7000-8000-000000000001"}
```

```json
{"type":"subscribed","version":1,"requestId":"sub-1","conversationId":"018f0000-0000-7000-8000-000000000001"}
```

```json
{"type":"message.created","version":1,"conversationId":"018f0000-0000-7000-8000-000000000001","messageId":"018f0000-0000-7000-8000-000000000003","sequence":"42"}
```

Subscription acknowledgement means registration is active, not that history is synchronized. Register before acknowledging. `unsubscribe` removes subscription; `subscription.revoked` instructs client to clear inaccessible state. Use generic error for unauthorized subscription. No body, author, or preview in change hints; IDs and activity are themselves sensitive and must not be sent to unauthorized sockets. Unknown event types can be ignored if protocol-compatible; incompatible major version triggers reconnect/update flow. Do not implement a second send-message command over WebSocket.

Events may duplicate, reorder or disappear. Bound server outbound buffers; close slow connections instead of growing memory without limit. Client reconnects with exponential backoff and jitter (draft 0.5–30 seconds), pauses when offline, resumes on network restoration. Use server ping/pong and proxy timeouts configured coherently. Browser WebSocket protocol pong is automatic; application heartbeat is optional if needed. No exactly-once transport guarantee.

## 10. Synchronization and reconciliation

```mermaid
sequenceDiagram
    participant C as Browser
    participant W as WebSocket
    participant H as HTTP API
    participant D as PostgreSQL
    C->>W: subscribe
    W-->>C: subscribed
    C->>H: latest page or after cursor
    H->>D: consistent page + high water
    W-->>C: message.created (buffer hint)
    D-->>H: committed records
    H-->>C: page
    C->>C: merge by message ID
    C->>H: catch up after verified cursor
    H-->>C: ordered page(s)
    C->>C: advance verified cursor
```

Maintain per-conversation cache with records keyed by ID, sorted by exact sequence, older-page boundary, and separate verified forward cursor. Keep pending sends separately keyed by clientRequestId. Do not conflate highest event seen, highest displayed message, and verified synchronization cursor.

### 10.1 Initial open

1. Subscribe and wait for acknowledgement; buffer change hints while loading.
2. Fetch latest page and snapshot high-water H. Install returned rows and older cursor. For append-only core, initialize forward cursor to H because latest page is a complete suffix at that snapshot; older history remains intentionally unloaded.
3. If events arrived or a subsequent check reports newer state, fetch after H in ascending pages. Merge by stable ID. Continue until bounded snapshot exhausted; schedule another pass if hints arrived meanwhile.
4. Transition to live state. Each new hint schedules a coalesced catch-up request, not an unbounded per-event fetch.

If WebSocket is unavailable, HTTP initial load still works; indicate degraded live status and poll while visible. If subscription succeeds after HTTP load, immediately reconcile after verified cursor to close the race.

### 10.2 Reconnect and missed events

Subscribe first, buffer hints, then fetch after last verified cursor. Capture a fixed high-water target for each pass to avoid starvation under continuous traffic. Merge pages and advance cursor only when page application succeeds. If an empty page proves there are no remaining rows through target, advance to target (gaps are allowed). Repeat if hints exceed target. Periodic visible-view reconciliation (draft every 30 seconds with jitter) and immediate focus/reconnect reconciliation recover crash-after-commit and missed-final-event cases. Polling interval is a proposed latency/load tradeoff, not SLA.

A single in-flight forward reconciliation per conversation prevents stale responses from moving the cursor backward. Use generation tokens or AbortController when switching workspace/account; discard late responses from obsolete sessions. Backward paging can run independently and must not change forward cursor. On server restart, reconnect and reconcile; no event replay log required for core.

### 10.3 Future placement changes

Append-only high-water reconciliation cannot detect removals from already cached history. Migration requires explicit placement-change events plus durable change tracking or history invalidation on reconnect. Document 13 must choose the mechanism before enabling moves. A destination may assign new sequence while preserving original timestamp. Do not implement migration by pretending moved messages are ordinary new messages without invalidating source caches.

## 11. Frontend behavior

Use React/Vite baseline from Document 03; no particular query-cache library is mandated here. Keep server cache, local composer and pending queue distinct. Conversation title and breadcrumb should be visible enough to reduce misposting without requiring confirmation on every send. On mobile, latest discussion should be immediately accessible; article expansion must not destroy scroll position. Preserve scroll anchor when prepending older messages or when media later loads. Use stable message IDs as render keys. Virtualize long histories when profiling demonstrates need; ensure deep-link scrolling and accessibility still work.

Auto-scroll only when user is near the bottom or explicitly sends a message and expects to follow latest. When reading older history, show a new-message indicator and jump-to-latest action rather than stealing position. Do not load all conversations at startup. Maintain bounded cache and evict inactive histories without discarding unsent drafts. A reply preview should not expose hidden content. Message actions (copy link, reply, mark for curation) should be accessible via keyboard and touch, not only hover. Avoid mandatory metadata, complex ticket forms, or destructive actions adjacent to send.

Composer: multiline input, explicit send button, preserve mobile keyboard behavior, prevent duplicate click while same logical request is being dispatched. Desktop Enter-to-send versus newline shortcut is a UX decision; provide predictable behavior and respect IME composition. On network failure show pending/uncertain status and retry affordance. Never use color alone for status. Draft limits should be visible before rejection. A PWA service worker caches static assets, not authenticated message API responses by default. Do not promise drafts survive reload until persistence is implemented.

## 12. Authorization, lifecycle and security

Workspace membership and work-item policy determine read/write access. Participants are not ACLs. All routes, replies, context queries, search, curation references and socket subscriptions require current authorization. Use server-resolved workspace and composite foreign keys. Return generic unavailable for forbidden IDs to limit enumeration. Do not reveal source snippets through an article if reader cannot access underlying evidence; Document 06/11 must define publication policy for summaries that themselves disclose restricted information.

Proposed lifecycle: archived work items remain readable by authorized users but reject new sends; restoration re-enables writes. Confirm this against Document 10. Disabled users cannot send; their historical messages remain. Account deletion, retention, legal redaction and moderator policy are open. Immutable ordinary messages do not imply permanent retention regardless of legal/security requirements. Controlled redaction must be audited and must not silently falsify historical evidence. Until policy is approved, no ordinary edit/delete endpoints; corrections are new messages referencing the original.

Authorization concurrency is a cross-module concern. A read check alone at READ COMMITTED does not guarantee a concurrent revocation cannot race a send. Document 11 must establish a shared locking or version protocol for ACL changes and protected writes (e.g. shared lock on workspace policy row for writes, exclusive lock for policy mutation, with consistent lock order). Define linearization: a send authorized before revocation may commit before revocation; a send after effective revocation must fail. Do not claim strict revocation semantics until this protocol is implemented and tested. Socket fanout must check effective access and invalidate subscriptions on revocation; already delivered data cannot be recalled. Clear local caches on logout/account switch and on known access loss. Avoid logging message bodies, session secrets, or full request payloads. Use CSP, CSRF protection for cookie-authenticated mutations, Origin checks, parameterized SQL and request size limits. Protect reverse proxy and application with consistent limits.

## 13. Curation and evidence integration

A supervisor may mark a message for review without changing its body or implying verification. Document 04 provides message markers and typed revision_sources. Curation module owns markers; article module owns source links and revision transactions. Messaging exposes stable message resolution and authorization checks. Article citations use message UUID (and future immutable revision identity). A citation must not depend on sequence, current conversation path or author name. Multiple articles may cite the same message. Moving a message later must not rewrite article content merely to repair a URL.

If editing is introduced, migrate current bodies to immutable revision 1 and ensure legacy citations resolve to that original version. Do not silently reinterpret historical citations as latest text. A correction may be linked to the original and curated into a new article revision; historical article snapshots remain intact. Search and AI retrieval must distinguish raw observations from curated conclusions.

## 14. Future attachments and multimedia

Document 12 owns upload, storage, validation, streaming and media UX. Current messages require nonempty body. Before media-only messages are enabled, change this constraint and enforce that a committed message contains nonempty text or at least one ready authorized attachment. Cross-table existence cannot be enforced with a simple PostgreSQL CHECK; use a controlled transactional write path and appropriate integrity tests or deferred constraint trigger if required. Stage uploads outside message transaction; atomically associate ready objects when message commits. No network or file streaming under sequence lock. Request digest includes ordered attachment IDs in a new canonical version. Retry reuses those IDs; cleanup must not remove referenced objects. Preserve message and attachment IDs through migration. Voice transcription is derived data, not a replacement for original audio. Photos and voice are important for actual technician adoption; pilot scope must be decided explicitly.

## 15. Future discussion migration

Confirmed post-MVP. Preserve message ID, author, original creation timestamp, body, request key, original digest and attachments. Placement may change. Source and destination authorization must be checked; moving into a broader audience can disclose sensitive content. Audit original/destination placement and actor, retain source relocation notice subject to access policy. Replies can cross conversations after moves. Existing links resolve by ID. Original source notice should not leak destination title to unauthorized readers. Acquire source and destination locks in deterministic order; migration transaction and audit semantics belong to Document 13. Open decisions: append at destination versus historical insertion, selection of noncontiguous messages, whether replies move automatically, and undo semantics. Do not add a migration endpoint or audit schema prematurely, but keep stable identity and mutable placement distinction now.

## 16. Notifications and read state

Live display is not notification delivery. Document 14 owns unread state, subscriptions, push and notification preferences. Core can show new-message indicator for currently open conversation without durable per-user receipts. If read cursors are introduced, store per-user per-conversation high-water separately from message content; do not add a boolean read flag to message row. Migration complicates unread semantics and must be handled explicitly. Push delivery is not guaranteed and must not be required for message persistence. AI expert notification throttling is explicitly deferred. Avoid mandatory typing indicators, presence tracking or per-message read receipts unless pilot demonstrates need.

## 17. Performance and operational observability

Document 03 illustrative load: 30 active sessions, 10 writes/s burst, 100,000 seeded messages, p95 server response target below 300 ms excluding WAN. These are proposed test scenarios, not benchmarks or SLAs. Document 04 placement unique index supports keyset queries. Use explicit columns, avoid N+1 author/reply lookups, batch authorized previews. Measure counter lock wait, transaction duration, history query plans, response size, WebSocket connections, reconnect frequency, catch-up lag, event buffer drops and idempotency replay/conflict counts. Do not use conversation IDs as unbounded metric labels. Correlation IDs and structured error codes should permit debugging without raw content. Slow clients must not block writes. Load test a hot conversation separately from distributed traffic. For 375,000 messages/year at 1 KiB average, raw text is about 366 MiB/year before indexes, rows, WAL and backups (Document 03 assumption). Media dominates later. Do not partition messages or introduce separate search infrastructure without measured need.

## 18. Implementation plan and module interfaces

Proposed repository layout consistent with Document 03 module boundaries (adapt exact paths to approved repository layout):

```text
server/modules/messaging/
  routes.ts          # HTTP validation and DTO mapping
  service.ts         # authorization, transaction orchestration
  repository.ts      # scoped SQL queries and sequence allocation
  idempotency.ts     # canonical payload and digest
  contracts.ts       # request/response schemas
  events.ts          # post-commit hint publication interface
  errors.ts          # domain error mapping
  tests/
web/features/messaging/
  api.ts
  cache.ts
  synchronization.ts
  pending-sends.ts
  ConversationView.tsx
  MessageList.tsx
  MessageComposer.tsx
  MessageActions.tsx
```

Keep authorization policy centralized rather than duplicating it in repository and UI. Repository accepts validated workspace scope and transaction handle; service is the only mutation entry point. Shared API schemas may generate TypeScript types but runtime validation remains required. Use an injectable clock/UUID provider for deterministic tests; server production clock and secure UUID generation remain authoritative. Events interface must not require a broker. A post-commit publication failure is logged and reconciled, not rolled back.

Implementation order: (1) migrations and authorization adapter; (2) send transaction and idempotency tests; (3) history and permalink endpoints; (4) basic composer and history UI; (5) WebSocket subscription and reconciliation; (6) pending/error states and mobile usability; (7) curation integration and security/load tests. Deliver an end-to-end vertical slice before adding advanced features. Do not build deferred media or migration just to exercise abstractions.

## 19. Acceptance and failure-injection tests

Use real PostgreSQL for transaction tests; mocked repositories cannot prove uniqueness, lock behavior or rollback. Use two browser contexts for multi-user tests and controlled network interruption for uncertain sends. Tests must verify persisted state, not just UI.

| ID | Scenario | Expected result |
|---|---|---|
| MT-01 | Authorized text send | One committed row, server author/time, correct sequence |
| MT-02 | Blank, invalid Unicode or oversized body | Rejected, no row or counter increment |
| MT-03 | Same key and payload sequentially | Same message ID, one row |
| MT-04 | Concurrent identical retries | One row; both authorized results resolve same ID |
| MT-05 | Same key with different body/destination | Conflict; no second row |
| MT-06 | Insert failure after counter update | Entire transaction rolls back |
| MT-07 | Lost HTTP response after commit | Retry resolves original row |
| MT-08 | Ambiguous COMMIT connection loss | Same-key retry safely resolves outcome |
| MT-09 | Concurrent distinct sends | Unique increasing placement sequences |
| MT-10 | Out-of-order/duplicate socket events | Cache deduplicates, ordered HTTP reconciliation |
| MT-11 | Crash after commit before fanout | Periodic/focus/reconnect fetch recovers message |
| MT-12 | Event during initial page fetch | No missed message after reconciliation |
| MT-13 | Reconnect with more than one page missing | All committed messages recovered in order |
| MT-14 | Older paging during new sends | No duplicate rows or scroll jump |
| MT-15 | Sequence above JS safe integer | Exact ordering and cursor round-trip |
| MT-16 | Forbidden history, permalink, reply, subscription | Generic denial, no content or metadata leak |
| MT-17 | Cross-workspace request and cursor | Rejected; no cross-tenant data |
| MT-18 | Revocation while subscribed | Subscription invalidated per approved policy |
| MT-19 | Account switch with pending send | No replay under different identity |
| MT-20 | HTML/script-like message | Displayed as safe text |
| MT-21 | Reply to same-conversation target | Stable target link and authorized preview |
| MT-22 | Article cites message then article revised | Original message remains resolvable |
| MT-23 | Offline send failure | Text retained in memory; uncertain state visible |
| MT-24 | Slow socket consumer | Bounded memory; disconnect and reconcile |
| MT-25 | Archived work item | Read/write behavior follows approved lifecycle |
| MT-26 | Mobile article expansion and history prepend | Scroll anchor preserved |
| MT-27 | Future migration fixture (design test) | Identity and citation independent of placement |

MT-27 is a schema/contract test or fixture, not a requirement to ship migration. MT-18 and MT-25 depend on unresolved policy; finalize before pilot. Add property-based tests for cursor ordering and canonical digest equality, including whitespace, emoji and equivalent JSON escapes. Add security tests for CSRF, socket Origin, stale session, XSS and authorization changes. Test reconnect while a user reads older history and while a POST is pending. Test server restart with pending client requests. Document 17 owns complete test infrastructure and release gates.

## 20. Decision register and unresolved questions

| ID | Draft decision | Status |
|---|---|---|
| ADR-05-01 | REST durable writes; WebSocket hints | Draft, inherited |
| ADR-05-02 | Immutable text; corrections as new messages | Draft, retention open |
| ADR-05-03 | Per-conversation bigint sequence | Draft, inherited |
| ADR-05-04 | Actor/workspace-scoped client UUID and digest | Draft, inherited |
| ADR-05-05 | Plain text, 16 KiB body limit | Proposed |
| ADR-05-06 | One primary discussion per work item | Draft, inherited |
| ADR-05-07 | In-memory pending queue only | Proposed core |
| ADR-05-08 | Periodic reconciliation plus live hints | Proposed |
| ADR-05-09 | Author-only request ID in DTO | Proposed |
| ADR-05-10 | Stable message context endpoint | Proposed |
| ADR-05-11 | Replay requires read access, not write access | Proposed clarification |
| ADR-05-12 | No durable receipts, typing or presence initially | Proposed |

Open questions: exact permission inheritance and revocation linearization; archive/write policy; retention and redaction; historical display-name snapshots; persistent offline drafts; pilot media scope; notification/read semantics; migration ordering and change feed; maximum message size after field trials; whether multiple discussions per work item are needed. Do not silently settle these in implementation. Update Documents 04, 11, 13, 14 and 19 when decisions are approved.

## 21. Handover completion criteria

A developer should be able to implement the core messaging vertical slice from Documents 01–05 without inventing a second data model or transport. A technician can send a report quickly, a supervisor can receive and cite it, another employee can find it later, and a network interruption does not create duplicate committed messages. The system preserves evidence and does not require AI. Before pilot, validate mobile usability and determine whether media and durable drafts are necessary.

This document was drafted against the existing Markdown documents 01–04. API examples, pseudocode, SQL usage and diagrams are specifications, not executed code. No database migration, browser compatibility test, load test or security audit has been performed. Proposed limits, endpoint refinements, synchronization interval and policy choices require review. The next document is 06 — Article and Revision Subsystem.
