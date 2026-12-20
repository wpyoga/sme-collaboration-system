# 14 — Notifications and Synchronization

**Status:** Draft implementation specification; proposed defaults require approval.  
**Depends on:** 01 Product Requirements, 03 Technical Architecture, 04 Database, 05 Messaging, 06 Articles, 08 Frontend, 11 Security, 13 Migration.  
**Related:** 07 Curation, 09 Search, 10 Execution Tracking, 12 Media, 15 AI, 16 Operations, 17 Testing, 19 ADRs.

## 1. Purpose and scope

The application is the daily communication environment for technicians and office staff, not merely a repository. Employees must be able to discover relevant new activity without monitoring every customer project. Mobile connections may fail, and an installed PWA may be suspended for hours. A notification is not proof of delivery, a live connection is not proof of synchronization, and synchronization is not proof that a person read or understood a message.

Separate three responsibilities: (1) synchronization of authoritative domain data, (2) personal unread state and activity discovery, and (3) optional delivery of attention signals. These must not share a single overloaded flag or cursor. A user can mute a conversation and still receive live data when viewing it. A notification can be dismissed without marking messages read. An article can be updated without creating a new chat message.

### 1.1 Release boundaries

| Capability | Scope |
|---|---|
| REST reconciliation and live WebSocket hints | MVP-core, inherited from 05 |
| Session and permission invalidation | MVP-core security |
| Conversation read cursor and unread activity list | Proposed MVP candidate |
| Explicit follow/unfollow and mute | Proposed MVP candidate / pilot |
| Durable personal inbox for targeted events | Optional pilot increment |
| Browser push and service worker notification handling | Subsequent increment; evaluate before WhatsApp replacement |
| Persistent offline outbox on device | Deferred |
| Discussion migration synchronization | Post-MVP, design compatibility now |
| AI expert routing, digests, attention budgets | Post-MVP |
| Per-message delivered/read receipts visible to others | Non-goal initially |

Document 01 leaves unread and notification scope open. Do not treat the above candidate features as approved requirements. A text-only architecture pilot can omit the personal inbox; it cannot omit reconciliation or authorization. Push may become necessary for an operational pilot, depending on actual technician usage.

### 1.2 Requirements

| ID | Requirement | Status |
|---|---|---|
| NS-001 | Committed data remains recoverable without WebSocket delivery. | Inherited |
| NS-002 | Reconnect and resume reconcile missed changes. | Inherited |
| NS-003 | Notifications never confer access to a resource. | Inherited |
| NS-004 | Unread state is private, per user and conversation. | Proposed |
| NS-005 | Following, muting, reading and authorization are independent. | Proposed |
| NS-006 | Ordinary activity does not notify every workspace member. | Proposed |
| NS-007 | Multiple devices converge on monotonic read state. | Proposed |
| NS-008 | Migration invalidates obsolete placement caches. | Post-MVP |
| NS-009 | External delivery failure cannot undo a committed message. | Proposed |
| NS-010 | Push previews are generic by default. | Proposed |
| NS-011 | AI notification throttling is not MVP. | Confirmed scope |
| NS-012 | Logout, account switch and permission loss clear protected client state. | Inherited |

## 2. Terminology and ownership

- **Domain event:** fact that a committed mutation occurred, e.g. message created or article revision published.
- **Hint:** small best-effort signal telling an authorized client to reconcile. It is not an authoritative state transfer.
- **Read cursor:** greatest conversation sequence the user explicitly acknowledges as read. It is not a synchronization cursor.
- **Verified forward cursor:** device-local boundary through which history has been reconciled, including known gaps. Not shared across devices.
- **High water:** last allocated committed sequence at a consistent database snapshot; not message count.
- **Follow:** durable user preference to include a conversation in personal activity discovery. Not an ACL.
- **Mute:** suppression of attention signals, not data access, synchronization or unread accounting.
- **Socket subscription:** ephemeral registration of an authorized connection for hints; independent of following.
- **Inbox entry:** durable personal attention record, if the optional inbox is enabled.
- **Push subscription:** browser-provided endpoint and encryption material for one browser installation; not a login session.

Messaging owns message ordering and history. Article service owns current revision pointers. Security owns access checks and session revocation. Notification service owns preferences, read state, inbox and delivery jobs. The frontend owns viewport state and local reconciliation cursors. No notification worker may mutate message bodies or article content.

```mermaid
flowchart TD
  D[Domain command] --> T[PostgreSQL transaction]
  T --> C[Commit canonical state]
  C --> H[Best effort authorized socket hint]
  H --> R[Client HTTP reconciliation]
  R --> V[Render authoritative state]
  V --> A[Explicit read acknowledgement]
  A --> S[Personal read state]
  T -. optional durable outbox .-> W[Delivery worker]
  W --> I[Personal inbox or Web Push]
  I --> R
```

The optional outbox is inserted inside the domain transaction, not after it. The diagram's commit-to-hint path is intentionally lossy. No broker or Redis is necessary for the single-process core deployment.

## 3. Activity and recipient policy

A conversation is accessible if the current security policy permits it. Following should be an explicit action or an understandable automatic preference, never a grant. Proposed default: creating a work item or sending its first message follows its discussion for that actor unless they previously explicitly unfollowed it. Opening a discussion alone does not follow it. Existing `conversation_participants` rows from 04 are participation records, not necessarily explicit subscriptions; do not infer a follow preference from those rows without an approved migration policy.

The activity screen shows followed accessible conversations with unread activity and a separate recent accessible work view. A user who unfollows can still navigate, search, post and receive live hints in an open discussion. Mute does not remove a conversation from the activity list. Proposed initial mute choices are indefinite and until a timestamp; no recurring quiet-hour scheduler initially. Expired mute is evaluated at read/delivery time rather than requiring a scheduled write.

| Event | Open authorized view | Followed activity | Optional inbox/push |
|---|---|---|---|
| New message by another user | Reconcile | Unread | Grouped push if enabled |
| Own message | Reconcile | Not counted as unread | None |
| Article publication | Refresh current pointer | Separate activity indicator, optional | Off by default |
| Curation marker change | Refresh relevant view | No chat unread | None |
| Explicit assignment (10) | Refresh relevant view | No chat unread | Targeted inbox, optional push |
| Permission revocation | Clear protected state | Remove inaccessible item | Suppress pending delivery |
| Migration (13) | Invalidate affected histories | Recompute | At most grouped notice |

Mentions are deferred unless needed for pilot. If implemented, use structured user IDs with validated workspace membership and resource access; display names are not unique. Do not parse arbitrary `@name` text as a reliable routing instruction. Self-mentions and self-assignment should not generate unsolicited alerts. An assignment is not a grant; do not deliver a link to an inaccessible record. Recheck recipients at delivery, not just event creation. An author may have access to a project without permission to disclose it elsewhere.

## 4. Read-state semantics

### 4.1 Prefix acknowledgement

Use one monotonic read sequence per user and conversation. Acknowledging sequence S means the user has chosen to treat the timeline prefix through S as read. It does not assert that each message was individually displayed, understood or accepted. The user may deliberately mark all read after reviewing a summary. Do not label this as a per-message read receipt.

Proposed automatic behavior: acknowledge only while the conversation is active, the document visible, the window focused where supported, and the viewport at the latest end after a successful reconciliation. Require a short dwell (draft 500 ms) to avoid transient navigation. Opening a permalink in old history must not mark newer messages read. Background prefetch, socket receipt, push receipt and article-only viewing never advance the cursor. A user who jumps to latest explicitly acknowledges the prefix once the latest page has loaded and is visible; this policy should be tested with staff. An explicit Mark all read command is available even if history is not loaded.

Never use `last_sequence - read_sequence` as unread count. Own messages, gaps, migrated rows and typed notices make that arithmetic wrong. Count eligible current message rows after the cursor, excluding the reader's own messages. Do not advance the cursor automatically on send: doing so could skip unseen messages from other users. New user default is proposed cursor zero (all accessible history potentially unread); on explicit follow, offer a separate mark-existing-history-read action rather than silently changing state. For large existing projects, an alternative baseline at first follow is an open product decision.

Read state is shared across devices. If phone acknowledges 42 and desktop later acknowledges 38, retain 42. Mark unread is deferred: a monotonic cursor cannot implement it without an explicit reset or separate reminder marker. Do not fake mark unread by lowering a cursor and introducing races.

### 4.2 Example

Conversation sequences 40, 41, 43, 44 exist. Sequence 42 was vacated by a future migration. User cursor is 40; 41 is their own message; 43 and 44 belong to other users. Unread count is two, not four. Acknowledging 43 leaves one unread. If 44 is moved out, unread becomes zero without changing cursor. If a new message is appended at 45, unread becomes one. A later acknowledgement of 42 is a no-op.

## 5. PostgreSQL schema extension

Reference DDL extends Document 04; not an executed migration. Keep preference rows separate from `conversation_participants` to preserve the distinction between historical participation and current preferences. All tables use schema `km`, workspace-scoped foreign keys, and existing membership retention policy. No row grants access.

```sql
CREATE TABLE km.conversation_preferences (
  workspace_id uuid NOT NULL,
  conversation_id uuid NOT NULL,
  user_id uuid NOT NULL,
  following boolean NOT NULL DEFAULT false,
  mute_indefinitely boolean NOT NULL DEFAULT false,
  muted_until timestamptz,
  updated_at timestamptz NOT NULL DEFAULT now(),
  version bigint NOT NULL DEFAULT 1 CHECK (version > 0),
  PRIMARY KEY (workspace_id, conversation_id, user_id),
  FOREIGN KEY (workspace_id, conversation_id)
    REFERENCES km.conversations(workspace_id,id),
  FOREIGN KEY (workspace_id,user_id)
    REFERENCES km.workspace_members(workspace_id,user_id),
  CHECK (NOT mute_indefinitely OR muted_until IS NULL)
);
CREATE INDEX conversation_preferences_followed
  ON km.conversation_preferences(workspace_id,user_id,conversation_id)
  WHERE following;

CREATE TABLE km.conversation_read_state (
  workspace_id uuid NOT NULL,
  conversation_id uuid NOT NULL,
  user_id uuid NOT NULL,
  read_sequence bigint NOT NULL DEFAULT 0 CHECK (read_sequence >= 0),
  updated_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (workspace_id,conversation_id,user_id),
  FOREIGN KEY (workspace_id,conversation_id)
    REFERENCES km.conversations(workspace_id,id),
  FOREIGN KEY (workspace_id,user_id)
    REFERENCES km.workspace_members(workspace_id,user_id)
);
CREATE INDEX conversation_read_state_user
  ON km.conversation_read_state(workspace_id,user_id,conversation_id);
```

Missing read state means zero; missing preference means not following and not muted. Do not create rows for every user/conversation combination. Explicit unfollow writes a row with `following=false` so an automatic first-post policy can distinguish absence from intentional opt-out. Use an insert-on-conflict-do-nothing for auto-follow, never overwrite explicit preferences. The upper bound on read sequence depends on another table and is a service invariant, not a CHECK constraint. Do not allow ordinary application clients direct SQL access. Membership deactivation retains rows but makes them inaccessible; reactivation behavior requires policy review.

### 5.1 Acknowledgement transaction

1. Resolve actor and workspace from authenticated session. Acquire security guards in Document 11 order and revalidate current read permission.
2. Obtain conversation high water and placement epoch (when migration exists). Reject negative, malformed or future sequence. For explicit mark-all, capture current high water server-side; do not use an unbounded sentinel.
3. Upsert monotonic cursor. If no change, return current state without generating another hint.
4. Commit, then emit a personal state hint to the actor's other authorized connections.

```sql
INSERT INTO km.conversation_read_state AS rs
  (workspace_id,conversation_id,user_id,read_sequence)
VALUES ($1,$2,$3,$4)
ON CONFLICT (workspace_id,conversation_id,user_id)
DO UPDATE SET read_sequence = EXCLUDED.read_sequence, updated_at = now()
WHERE EXCLUDED.read_sequence > rs.read_sequence
RETURNING read_sequence,updated_at;
```

If no row returned, select existing row in a subsequent statement within the transaction. PostgreSQL row-level conflict handling serializes competing upserts. Never read-modify-write a cursor in JavaScript. For migration, the shared workspace guard prevents a concurrent exclusive migration while acknowledging; require matching observed epoch for viewport acknowledgements to avoid accepting stale placement. Explicit mark-all is evaluated against current placement. Normal sends may occur after high water is read; those new arrivals remain unread.

### 5.2 Unread query

The following assumes a permission-filtered relation `authorized_conversations` constructed by the security module for this actor and request. It is a conceptual CTE, not a table or a security bypass. Use the same consistent snapshot for access and counts.

```sql
SELECT c.id, c.last_sequence,
       COALESCE(rs.read_sequence,0) AS read_sequence,
       n.unread_count
FROM authorized_conversations c
JOIN km.conversation_preferences p
  ON p.workspace_id=c.workspace_id AND p.conversation_id=c.id
 AND p.user_id=$2 AND p.following
LEFT JOIN km.conversation_read_state rs
  ON rs.workspace_id=c.workspace_id AND rs.conversation_id=c.id
 AND rs.user_id=$2
CROSS JOIN LATERAL (
  SELECT count(*) AS unread_count FROM km.messages m
  WHERE m.workspace_id=c.workspace_id AND m.conversation_id=c.id
    AND m.sequence > COALESCE(rs.read_sequence,0)
    AND m.author_id <> $2
) n
WHERE c.workspace_id=$1;
```

Use existing unique placement index from 04. If per-message visibility is introduced later, apply it inside the count. Do not expose counts from unauthorized projects, including totals or pagination metadata. For very large histories consider capped counts (e.g. 99+) by scanning at most 100 eligible rows; expose a separate `capped` flag rather than pretending a capped count is exact. Start with bounded followed-conversation pages and profile actual workloads. Do not maintain a counter per recipient per message in core: fanout amplification and migration invalidation complicate correctness.

## 6. REST contracts

Use `/api/v1`, session cookies, CSRF protection for mutations, existing error envelope and workspace resolution (03/05/11). JSON sequences, epochs, versions and exact counts are decimal strings; use BigInt or a decimal comparator internally, never lexicographic string sorting. UUIDs in examples are symbolic where abbreviated. Server derives actor; no user ID override.

| Method and path | Purpose |
|---|---|
| GET /conversations/:id/read-state | Current private read state and high water |
| PUT /conversations/:id/read-state | Acknowledge through sequence |
| POST /conversations/:id/mark-all-read | Acknowledge current server high water |
| GET /conversations/:id/preferences | Read personal preference |
| PUT /conversations/:id/preferences | Set explicit preference with version |
| GET /activity/conversations | Authorized followed activity, bounded pagination |
| GET /notifications | Optional inbox list |
| PUT /notifications/:id/state | Optional inbox acknowledgement |
| POST /push-subscriptions | Optional register browser endpoint |
| DELETE /push-subscriptions/:id | Optional revoke owned endpoint |

All paths above are relative to `/api/v1`. Proposed read-state request:

```json
{"throughSequence":"42","placementEpoch":"0"}
```

```json
{"conversationId":"conversation-uuid","readSequence":"42","highWater":"45","placementEpoch":"0"}
```

Epoch is optional until schema support exists; once migration enabled, require it for viewport acknowledgement. `409 HISTORY_CHANGED` instructs client to refresh before acknowledging. Future sequence returns `422 INVALID_READ_SEQUENCE`; malformed input returns 400; inaccessible resource uses the existing generic denial policy. Repeating a lower or equal sequence succeeds with current state. Mark-all is intentionally a fresh command each time; if response is lost, a retry could acknowledge new arrivals. Therefore UI must not automatically retry mark-all blindly. Prefer implementing it as a GET high-water followed by the ordinary idempotent PUT when retry semantics matter, or add a command receipt.

Preference update example:

```json
{"baseVersion":"3","following":true,"muteIndefinitely":false,"mutedUntil":"2027-01-01T00:00:00Z"}
```

Use version zero for absent row, conditional insert or update; return canonical state and new version. Stale version returns 409 and current authorized preference; UI reloads rather than silently overwriting a newer device's choice. Mute uses server time. Validate timestamp and mutually exclusive mute fields. Explicitly setting same values may return unchanged version. Do not send notifications merely because a user follows a conversation.

Activity response includes work-item title and breadcrumb only after authorization, conversation ID, unread count, high water, mute state and optional latest activity time. Use deterministic ordering (latest activity descending then conversation ID) and bounded pages. Concurrent activity can move items across page boundaries; deduplicate by ID and refresh first page on resume. This is a live list, not a stable export snapshot. Never load all histories to calculate badges. Proposed default page size 50, max 100; confirm against real workspace sizes.

## 7. WebSocket protocol and lifecycle

Retain `/api/v1/ws` protocol version 1 from 05. Existing `subscribe`, `subscribed`, `unsubscribe`, `subscription.revoked`, `message.created` contracts remain. Registration precedes acknowledgement. The connection is not authenticated forever; validate Origin, cookie, session expiry, active membership and per-resource access. No session token in URL. Bound frames, subscriptions and outbound queues; close slow consumers and let HTTP recover.

Proposed additional hints:

```json
{"type":"read-state.changed","version":1,"conversationId":"conversation-uuid"}
```

```json
{"type":"activity.changed","version":1}
```

```json
{"type":"preferences.changed","version":1,"conversationId":"conversation-uuid"}
```

Personal hints go only to the affected user's currently authorized sessions. `activity.changed` contains no inaccessible resource identifiers and is emitted only for an authorized relevant change. Avoid broadcasting global workspace traffic to every socket. For article, curation and execution changes use the owning module's existing hint contracts; do not invent duplicate domain events. A hint triggers an authorized GET, not direct mutation of cached state. Unknown compatible event types may be ignored; incompatible major protocol requires upgrade flow.

Maintain an in-process registry keyed by connection, user and subscribed conversation. An optional personal activity registration is established at authenticated connection setup. For a new message, determine relevant connected followers through an authorized query or bounded preference cache with invalidation; do not enumerate every workspace user for every send. For a small pilot, activity polling alone is acceptable and avoids per-message follower fanout. Open conversation hints remain immediate. Recheck permissions before dispatch, including IDs. Revocation cannot retract bytes already queued or delivered; minimize payload and reauthorize HTTP reads.

### 7.1 Heartbeats and backpressure

Proposed server protocol ping every 30 seconds, terminate after missed pong within a further 15 seconds; browser protocol pong is automatic. Align Caddy and upstream idle timeouts above this interval. Recheck session at heartbeat and before sensitive dispatch. Application heartbeat is optional and must not be confused with read acknowledgements. Mobile suspension may prevent timely responses; reconnect is expected, not exceptional.

Bound per-socket queued bytes (draft 256 KiB), incoming frame size (draft 16 KiB), and active conversation subscriptions (draft 20). These are starting points, not tested limits. Coalesce redundant activity hints. If queue exceeds bound, close connection rather than dropping arbitrary state while claiming live delivery. Client reconnects with exponential backoff and jitter, draft 0.5–30 seconds; reset after stable connection, pause while explicitly offline, resume on network restoration. `navigator.onLine` is a hint, not proof of server reachability.

## 8. Client reconciliation algorithm

```mermaid
sequenceDiagram
  participant U as PWA
  participant W as Socket
  participant A as REST API
  participant P as PostgreSQL
  U->>W: subscribe
  W-->>U: subscribed
  U->>A: latest page or catch-up
  A->>P: consistent page and high water
  W-->>U: message.created hint
  P-->>A: snapshot
  A-->>U: page + high water + epoch
  U->>U: merge stable IDs; advance verified cursor
  U->>A: reconcile buffered hints through fixed target
  A-->>U: ordered pages
  U->>A: acknowledge only when visible at latest
```

Maintain per-conversation records keyed by stable message ID, exact sequence ordering, older cursor, verified forward cursor, observed epoch, request generation, and a dirty flag. Pending sends remain separate keyed by client request ID (05). A highest event sequence is not a verified cursor. A latest page is a complete suffix at its snapshot, not a complete history. Initialize forward cursor to snapshot high water after successful latest-page application. Backward pagination must never modify forward cursor.

On hint, set dirty and schedule one coalesced reconciliation per conversation. Capture a fixed high-water target to prevent endless catch-up under continuous traffic. Apply pages in order, advancing verified cursor only after successful application. Empty page proving no rows through target permits advancing to target; gaps are legal. If another hint arrives during fetch, run another pass after completion. Use bounded page batches and yield to UI; if history backlog exceeds a proposed threshold, reload latest suffix with clear indication that older history remains accessible. Do not discard pending messages or silently mark skipped history read.

On reconnect, subscribe before catch-up, buffer hints, then reconcile. If socket unavailable, HTTP polling works in degraded mode. Poll visible active conversation and activity list every proposed 30 seconds with jitter, and immediately on focus/resume/reconnect. Hidden tabs may throttle timers; do not promise background polling. Stop polling when logged out or offline. Avoid parallel duplicate polling across components; use shared query cache and single-flight requests. Cross-tab leader election is optional later; correctness cannot depend on it.

```ts
// Illustrative algorithm; adapt to 05 cursor contracts.
async function reconcile(state: ConversationState) {
  if (state.running) { state.dirty = true; return; }
  state.running = true;
  const generation = state.generation;
  try {
    do {
      state.dirty = false;
      const head = await api.head(state.id);
      if (!isCurrent(state, generation)) return;
      if (head.epoch !== state.epoch) {
        await reloadLatestAndInvalidateHistory(state, generation);
        if (!isCurrent(state, generation)) return;
        state.dirty = true;
        continue;
      }
      while (compareSeq(state.verified, head.highWater) < 0) {
        const page = await api.after(state.id, state.verified, head.highWater);
        if (!isCurrent(state, generation)) return;
        if (page.epoch !== state.epoch) { state.dirty = true; break; }
        applyPageAndAdvanceVerifiedCursor(state, page, head.highWater);
      }
    } while (state.dirty && isCurrent(state, generation));
  } finally { state.running = false; }
}
```

`api.head` is an illustrative metadata operation, not an existing route; it can be implemented using history response metadata or a lightweight authorized endpoint. The actual scheduler must cap work per pass, handle errors/backoff, and reschedule dirty state on failure. A stale epoch response cannot overwrite newer state. On account/workspace change increment generation, abort requests, clear caches and reject late responses. On permission denial clear affected state, not merely show an error over cached content. A session-expired response triggers reauthentication and same-user draft policy from 08/11.

## 9. Article and other non-message synchronization

Article revisions use immutable IDs and current pointer. A publication hint causes current-pointer refetch; never overwrite an unsaved editor draft. If base revision differs, show conflict and retain draft. History pages remain valid unless access changes or exceptional redaction occurs. Curation markers and execution records are mutable projections; refetch their current state on hint and resume. Do not use message sequence to infer article or marker changes. Each module supplies its own version or authoritative GET. Search is queried against canonical state per 09; do not treat cached search snippets as live evidence.

The activity screen may show latest article revision separately from chat unread. A per-user article-seen pointer is deferred; if introduced, use revision number/ID and explicit semantics rather than incrementing chat unread. Avoid a generic workspace event log in core solely to synchronize mutable projections; targeted invalidation plus periodic authorized reads is sufficient for the proposed single-process scale.

## 10. Optional durable personal inbox

The inbox is for targeted attention, not a duplicate of every conversation. Proposed initial events: explicit assignment, direct structured mention if implemented, and administrative notices relevant to the user. Ordinary chat activity remains in unread list. Inbox acknowledgement means dismissed/read notification, not message read or task completion. No automatic inbox item for every article save.

```sql
CREATE TABLE km.user_notifications (
  id uuid PRIMARY KEY,
  workspace_id uuid NOT NULL,
  recipient_id uuid NOT NULL,
  event_id uuid NOT NULL,
  kind text NOT NULL CHECK (kind IN ('assignment','mention','migration')),
  conversation_id uuid NOT NULL,
  message_id uuid,
  created_at timestamptz NOT NULL DEFAULT now(),
  acknowledged_at timestamptz,
  UNIQUE (workspace_id,recipient_id,event_id,kind),
  FOREIGN KEY (workspace_id,recipient_id)
    REFERENCES km.workspace_members(workspace_id,user_id),
  FOREIGN KEY (workspace_id,conversation_id)
    REFERENCES km.conversations(workspace_id,id),
  FOREIGN KEY (workspace_id,message_id)
    REFERENCES km.messages(workspace_id,id),
  CHECK (kind <> 'mention' OR message_id IS NOT NULL)
);
CREATE INDEX user_notifications_inbox
  ON km.user_notifications(workspace_id,recipient_id,created_at DESC,id DESC);
CREATE INDEX user_notifications_pending
  ON km.user_notifications(workspace_id,recipient_id,created_at DESC,id DESC)
  WHERE acknowledged_at IS NULL;
```

This is a deliberately limited reference schema. Assignment needs a typed execution-record FK if Document 10 structured tracking is enabled; migration needs a typed operation FK if 13 is enabled. Add those before enabling corresponding kinds, and enforce kind-specific constraints. Do not use arbitrary JSON IDs as authorization evidence. `conversation_id` is event context, not necessarily current message placement. Resolve current target and authorize both original event context and current target before displaying any detail. Suppress inaccessible rows from list and counts; retain for approved audit/retention purposes only. No copied message body or customer title in inbox storage. Derive safe display at retrieval. Administrative notices without conversation require a separate typed design, not a fabricated conversation.

Inbox list uses keyset `(created_at,id)` and current authorization. Acknowledgement is monotonic timestamp set once; retry returns canonical state. Mark-all inbox acknowledgement must use a fixed snapshot boundary or explicit selected IDs, not include later arrivals on automatic retry. Retention draft 90 days for acknowledged items; unacknowledged expiry policy open. Inbox retention must not delete original messages or audit records.

## 11. Durable outbox and worker (conditional)

Core live hints need no durable queue. When inbox generation or external push must survive process crashes, introduce transactional outbox. Insert event in the same transaction as the domain mutation. Event payload contains minimal typed identifiers, not sensitive copied text. Do not make external calls while holding domain locks.

```sql
CREATE TABLE km.notification_outbox (
  id uuid PRIMARY KEY,
  workspace_id uuid NOT NULL REFERENCES km.workspaces(id),
  event_type text NOT NULL,
  aggregate_id uuid NOT NULL,
  payload jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at timestamptz NOT NULL DEFAULT now(),
  next_attempt_at timestamptz NOT NULL DEFAULT now(),
  attempts integer NOT NULL DEFAULT 0 CHECK (attempts >= 0),
  lease_token uuid,
  lease_until timestamptz,
  completed_at timestamptz,
  dead_at timestamptz,
  CHECK ((lease_token IS NULL) = (lease_until IS NULL)),
  CHECK (completed_at IS NULL OR dead_at IS NULL)
);
CREATE INDEX notification_outbox_ready
  ON km.notification_outbox(next_attempt_at,id)
  WHERE completed_at IS NULL AND dead_at IS NULL;
```

Use event UUID stable across command retries; domain idempotency ensures only one committed event per logical mutation. The worker claims a bounded batch using `FOR UPDATE SKIP LOCKED`, updates lease token and expiry, commits, then processes. Lease duration must exceed bounded processing timeout or be renewed with token fencing. Acknowledge only if lease token matches; expired lease permits retry. Inbox inserts use unique recipient/event/kind. For push, create separate per-endpoint delivery jobs with unique event/group key and endpoint ID, independent retry state; otherwise one failing endpoint would replay all successful endpoints. A crash after external acceptance but before completion can duplicate a push. Exactly-once external delivery is not promised.

```sql
WITH picked AS (
  SELECT id FROM km.notification_outbox
  WHERE completed_at IS NULL AND dead_at IS NULL
    AND next_attempt_at <= now()
    AND (lease_until IS NULL OR lease_until <= now())
  ORDER BY next_attempt_at,id LIMIT $1 FOR UPDATE SKIP LOCKED
)
UPDATE km.notification_outbox o
SET lease_token=$2, lease_until=now()+interval '60 seconds',
    attempts=attempts+1
FROM picked WHERE o.id=picked.id RETURNING o.*;
```

Use fresh token per claim batch; completion predicates include row ID and token. Commit claim before network work. Retry transient errors with exponential backoff and jitter; proposed max 8 attempts within event TTL, then dead-letter with restricted diagnostic metadata. Respect provider Retry-After where applicable. Permanent invalid endpoint is revoked. Worker restart recovers expired leases. `LISTEN/NOTIFY` may wake worker but polling remains necessary; it is not durable. Do not log endpoint secrets or message text. Outbox completion means downstream processing completed, not that human saw a notification.

## 12. PWA push notifications (subsequent increment)

Installed standalone PWA does not guarantee background connectivity. Web Push uses a service worker, browser push service and explicit user permission; delivery depends on platform, OS settings, network and battery policy. Test Android Chromium and target iOS installed web apps before committing pilot scope. Do not request permission on first launch. Offer an explanatory settings action, register only after user gesture and permission grant. Denial must not impair ordinary app operation.

Use standard Push API and VAPID with a maintained server library. Store endpoint, p256dh and auth material as secrets; endpoint is a capability URL. Associate subscription with authenticated user and installation, not just browser fingerprint. Registration must validate payload size, HTTPS endpoint and supported push-service destinations; outbound worker must prevent SSRF, private-network access and unsafe redirects, including DNS rebinding. Prefer maintained library plus explicit egress policy. Do not fetch arbitrary user-supplied URLs. Protect VAPID private key in deployment secrets and backup appropriately; rotation may require resubscription.

Suggested table `push_subscriptions`: UUID, user ID, endpoint digest unique, encrypted endpoint and key material, created/last-confirmed timestamps, revoked timestamp, optional installation label. Global user ownership is appropriate for one browser installation across workspaces; each delivery still checks workspace membership. Registration and ownership transfer must prevent one account from receiving another account's notifications on shared browsers. On logout revoke server association and attempt browser unsubscribe; server-side revocation is essential even if browser cleanup fails. On account disable revoke all endpoints. On 404/410 from provider disable endpoint. Reconcile subscription on app launch because browser may rotate or remove it. Do not rely solely on `pushsubscriptionchange` support.

Default payload generic: `New activity — Open the app to view`. No customer name, machine details, message body or confidential URL in lock-screen preview. Use opaque notification ID or generic app route; notification click opens same-origin application and fetches authorized state. Do not allow arbitrary click URLs or external redirects. If session expired, require login; never display cached protected data. A queued push may arrive after revocation; generic payload reduces disclosure but cannot eliminate the fact that activity occurred. Do not claim revocation can recall delivered notifications.

Group ordinary chat push by recipient and conversation within a short proposed window (e.g. 30–60 seconds), using stable notification tag to replace previous visible notification where supported. Check follow, mute, current access, read state and expiry immediately before send. Suppress if all eligible messages already acknowledged. Active-view suppression is best effort; never depend on unreliable presence to guarantee delivery. No per-message push for migrated imports. Grouping is ordinary delivery hygiene, distinct from deferred AI expert attention budgets. Respect user OS notification settings; no workaround for denied permission.

Service worker handles `push` using `event.waitUntil(showNotification(...))`, and `notificationclick` closes notification then focuses existing same-origin window or opens app. Validate payload shape and size. Do not store private history in Cache Storage or IndexedDB merely to show push. Static shell caching remains 08 baseline. Browser support and delivery behavior require actual device testing. Self-hosted backend still depends on external browser push services; disclose this operational/privacy dependency before enabling.

## 13. Discussion migration compatibility

Document 13 proposes immutable `origin_conversation_id`, mutable placement, and `placement_epoch` on conversations. Adopt epoch contract before migration is enabled. Ordinary sends increment last sequence, not epoch. Migration increments epoch on both source and destination within same transaction. Include epoch in history responses and opaque cursors, from same snapshot as rows. A source can lose messages without increasing high water; sequence-only catch-up is insufficient.

On epoch change invalidate loaded pages, search selections and reply previews; reload authoritative state. Preserve viewport anchor by stable message ID if still present, otherwise show neutral explanation and nearest surviving authorized message. Do not automatically navigate into destination. Ignore late responses from older epoch/generation. Recompute unread counts from current placement. Destination imported messages append with new sequences, preserve original timestamps and relative order. Proposed policy: imported messages count as new unread arrivals except own messages; typed migration notices do not count as human unread. Source cursor never decreases. Reversal appends again and does not restore historical read state. If product owner wants imports excluded, implement explicit exclusion projection rather than advancing cursors over unrelated unread messages.

Emit separate authorized history-invalidated hints to source and destination; no counterpart ID unless separately authorized. A grouped migration inbox/push may be generated only if policy permits, not one notification per imported message. Existing inbox references resolve current placement and recheck original/current access. Migration transaction must not depend on delivery success. Pending local sends retain intended destination; if reply target moved, warn and require explicit user choice rather than silently rerouting.

## 14. UI and accessibility

```text
Activity                         [Search]
Followed discussions
  Stenter / Chain system          3
  Compressor / Pressure           1  muted
  PLC panel                       —

Discussion: Chain system
  Customer A / Stenter retrofit
  [Article] [Followed] [Mute]
  ... older messages ...
  -------- unread boundary --------
  Technician A   09:15
  Current rises after warm-up.
  [2 new messages — jump to latest]
  [Write a message...] [Send]
```

Keep activity list separate from project tree; no requirement to clear every unread badge. Do not create inbox-zero pressure. Unread boundary is approximate prefix state, not a claim of individual reading. Show muted state with text/icon, not color alone. Badge count can be capped and accessible label must explain it. While reading old history, new arrivals show jump-to-latest without stealing scroll. Article expansion preserves scroll and does not acknowledge chat automatically. Desktop and phone share server read state but independent viewport and pending queues. Provide explicit follow/mute controls with understandable labels in Indonesian/English if localization approved. No mandatory notification settings during onboarding.

Connection states: connecting, live, degraded (HTTP polling), offline/uncertain, session expired. Avoid displaying 'synced' merely because socket connected. Show pending/uncertain send state from 05 separately. Screen readers should receive concise status updates, not announce every background event. Respect reduced motion and focus order. On account switch clear all private state including activity counts and inbox. On shared devices avoid notification previews by default.

## 15. Performance and operational considerations

Start single backend process and PostgreSQL. No Redis or external broker for core. Approximate polling load: 30 active clients each polling one conversation and one activity list every 30 seconds yields about 2 requests/s average, excluding live hints and other API calls. This is an illustrative calculation, not a capacity benchmark. Jitter avoids synchronized bursts. Activity queries can be more expensive than history pages; measure query plans and bound list size. Avoid N+1 permission queries per result. Index only after profiling representative data. For multiple backend processes, in-process fanout is insufficient for immediate cross-process hints; use shared invalidation (e.g. PostgreSQL LISTEN/NOTIFY) plus authoritative HTTP recovery. Do not claim LISTEN/NOTIFY replay durability.

Metrics: active sockets, reconnect rate, queue overflow closes, hint-to-reconcile latency, HTTP reconciliation failures, catch-up page count, activity query latency, read-state mutation rate, authorization denials, outbox oldest ready age, attempts, dead-letter count, push acceptance/error rate. Provider acceptance is not user delivery. Avoid high-cardinality labels containing user/project IDs. Structured logs use request correlation IDs and restricted error codes, not message bodies or endpoint secrets. Proposed initial target: visible connected clients normally see committed messages within 2 seconds on healthy LAN; missed final hints recovered within one successful polling cycle plus request time. These are validation targets, not guarantees under suspension or outage.

Backups include preferences/read state and optional inbox/outbox. After restoring older DB, revoke sessions per 11, invalidate clients and require fresh reconciliation; do not blindly resume restored push jobs or resurrect revoked endpoints. Review delivery backlog and suppress stale events before enabling worker. Read state may roll back with backup; disclose recovery limitation. A restored database can have lower sequence/epoch than client cache; force full reload using deployment/data generation or session reset rather than assuming counters never decrease across disaster recovery.

## 16. Implementation sequence

1. Implement and test existing 05 WebSocket/HTTP reconciliation with permission checks and bounded queues.
2. Add activity polling and read-state tables if MVP candidate approved; test monotonic concurrent updates and actual counts.
3. Add follow/mute preferences and activity UI; confirm first-follow policy with technicians.
4. Add personal invalidation hints if polling latency/load warrants them.
5. If targeted inbox approved, add typed records and transactional outbox, worker leases and retention.
6. Pilot Web Push on actual devices; implement endpoint lifecycle, generic previews and grouped delivery.
7. Before enabling migration, integrate epoch and origin fields, history invalidation and unread policy from 13.
8. Add AI attention routing only after Document 15 and product approval. Keep ordinary security rate limits in MVP regardless.

Suggested module layout: `server/modules/notifications/{routes,service,repository,policy,worker}.ts`, `server/modules/realtime/{registry,protocol,dispatcher}.ts`, `web/features/activity/`, `web/features/sync/`, `web/service-worker/`. Align with final repository layout from 03. Domain services expose post-commit hints and optional transactional event insertion; notification module must not reach into domain tables for writes except its own projections. Shared authorization helpers belong to security module.

## 17. Acceptance and failure-injection tests

| ID | Scenario | Expected result |
|---|---|---|
| NS-T01 | Socket event lost after commit | HTTP catch-up retrieves message |
| NS-T02 | Duplicate hint | One canonical message, bounded fetches |
| NS-T03 | Out-of-order hints | No cursor regression or missing rows |
| NS-T04 | Event during initial history fetch | Buffered hint reconciled |
| NS-T05 | Server crash after commit | Reconnect retrieves committed state |
| NS-T06 | Continuous arrivals | Fixed target passes terminate |
| NS-T07 | Older-page fetch | Forward cursor unchanged |
| NS-T08 | Slow socket consumer | Bounded queue; disconnect/recover |
| NS-T09 | Mobile app suspended | Resume reconciles missed changes |
| NS-T10 | Socket unavailable | HTTP degraded mode works |
| NS-T11 | Own message after unseen message | Own excluded; unseen remains unread |
| NS-T12 | Sequence gap | Count actual rows |
| NS-T13 | Two devices acknowledge 42 and 38 | Final cursor 42 |
| NS-T14 | Future sequence submitted | Reject without mutation |
| NS-T15 | Open old permalink | No automatic latest acknowledgement |
| NS-T16 | Background prefetch | No read-state change |
| NS-T17 | Mark all with concurrent send | Later arrival remains unread |
| NS-T18 | Mute conversation | Unread remains; attention suppressed |
| NS-T19 | Unfollow then send | Explicit preference not overwritten |
| NS-T20 | Concurrent preference edits | Version conflict, no silent overwrite |
| NS-T21 | Unauthorized activity count | No item or count leakage |
| NS-T22 | Permission revoked during socket lifetime | Stop subsequent hints; clear cache |
| NS-T23 | Account switch during fetch | Late response discarded |
| NS-T24 | Article publication while editing | Draft retained; conflict shown |
| NS-T25 | Inbox acknowledgement | Does not mark chat read |
| NS-T26 | Duplicate outbox processing | Unique inbox entry |
| NS-T27 | Worker crash after lease | Expired lease reclaimed |
| NS-T28 | Stale worker completion | Token mismatch prevents acknowledgement |
| NS-T29 | Push provider timeout | Retry bounded; domain commit unaffected |
| NS-T30 | Endpoint returns 410 | Endpoint revoked |
| NS-T31 | Malicious endpoint URL | SSRF policy blocks request |
| NS-T32 | Notification permission denied | Normal application works |
| NS-T33 | Logout on shared browser | Endpoint association revoked |
| NS-T34 | Push clicked after access loss | Generic denial, no cached content |
| NS-T35 | Migration removes source row | Epoch invalidates history |
| NS-T36 | Imported destination messages | Correct unread, grouped alert at most |
| NS-T37 | Stale epoch acknowledgement | Reject and reconcile |
| NS-T38 | Database restored to older state | Session reset/full reconciliation |
| NS-T39 | Sequence above JS safe integer | Exact ordering and comparison |
| NS-T40 | Push accepted then worker crashes | Possible duplicate tolerated, no false exactly-once claim |

Tests for optional modules are gated by release scope. Run integration tests against real PostgreSQL, browser end-to-end tests with network interruption, and device tests for background suspension and push. Unit mocks alone cannot validate concurrency, service worker behavior or permission races.

## 18. Architecture decision records and open questions

| ADR | Proposed decision | Rationale / alternative |
|---|---|---|
| NS-ADR-01 | REST authoritative, socket hints lossy | Avoid durable replay infrastructure for core |
| NS-ADR-02 | Separate verified and read cursors | Different semantics and ownership |
| NS-ADR-03 | Monotonic prefix read state | Compact storage; no per-message receipts |
| NS-ADR-04 | Count actual current rows | Handles own messages, gaps, migration |
| NS-ADR-05 | Separate preferences from participation | Avoid accidental ACL or auto-follow semantics |
| NS-ADR-06 | Follow/mute independent of socket subscription | Active views stay live |
| NS-ADR-07 | Poll visible views as recovery | Handles lost final hint and restarts |
| NS-ADR-08 | Targeted inbox optional | Avoid duplicating every chat message |
| NS-ADR-09 | Transactional outbox only when needed | Durable external work without broker |
| NS-ADR-10 | Generic push previews | Minimize lock-screen disclosure |
| NS-ADR-11 | Placement epoch before migration | Detect removals missed by high water |
| NS-ADR-12 | No AI attention budgets in MVP | Explicit user scope decision |

Owner approval required for unread/follow MVP scope, automatic follow policy, first-follow historical unread baseline, viewport acknowledgement behavior, mute choices, mention and assignment routing, inbox retention, push pilot timing, external push-service dependency, notification grouping, device support, and migration imported-message unread policy. Poll intervals, queue limits, dwell time, retry budgets and performance targets are untested defaults. Exact API route naming and schema migrations must be reconciled with final router and Document 04. The optional inbox schema intentionally requires typed target extensions before assignment/migration kinds ship. No previous documents modified.

## 19. Handover and references

Relevant sections of local Documents 01, 04, 05, 08, 11 and 13 were inspected for this specification. Other contracts follow the preceding handover summaries; no exhaustive consistency audit was performed. SQL and TypeScript are illustrative and have not been executed. No browser, device, push provider, security or performance tests have been performed. External implementation references for verification during development (not independently checked for current revisions in this drafting session):

- PostgreSQL documentation: https://www.postgresql.org/docs/current/sql-insert.html and https://www.postgresql.org/docs/current/sql-select.html (ON CONFLICT, row locking and SKIP LOCKED).
- MDN Push API: https://developer.mozilla.org/en-US/docs/Web/API/Push_API
- MDN Notifications API: https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API
- RFC 8292 (VAPID): https://www.rfc-editor.org/rfc/rfc8292
- RFC 8030 (Web Push): https://www.rfc-editor.org/rfc/rfc8030

Next: Document 15 — AI and Knowledge Automation. That document should distinguish AI-generated proposals from authoritative knowledge, specify retrieval permissions and evidence provenance, and keep expert-routing rate limits and proactive automation outside MVP.
