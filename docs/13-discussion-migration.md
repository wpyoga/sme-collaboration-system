# 13 — Discussion Migration and Reorganization

**Status:** Draft implementation specification; post-MVP, not authorization to implement now  
**Date:** 2026-12-18  
**Dependencies:** 01 Product Requirements, 02 Domain Model, 04 Database Architecture, 05 Messaging, 06 Articles, 07 Curation, 08 Frontend, 09 Search, 11 Security, 12 Multimedia  
**Related:** 10 Execution Tracking, 14 Notifications and Synchronization, 15 AI, 17 Testing, 19 ADRs

## 1. Purpose and scope

People naturally continue a discussion wherever it began, even if the subject changes. A custom application cannot eliminate misplaced conversations. Reorganization must therefore be a first-class administrative operation rather than an expectation that technicians classify every contribution correctly.

The confirmed requirement is the ability to migrate discussions to another chat or article after the MVP. The proposed first implementation supports selecting messages from one discussion and relocating them to another discussion in the same workspace, including the discussion of a newly created work item. It does not rewrite the original messages or automatically edit the curated article. Moving messages and promoting findings into article content are distinct operations; the latter remains governed by Document 06/07.

Example: during a stenter retrofit discussion, a technician reports a compressor pressure issue and several colleagues investigate it. A supervisor selects the relevant messages, creates or selects a compressor work item, and moves the selected discussion. The original discussion shows a relocation notice. The destination shows the imported discussion with original authors and dates. A citation previously used in a technical article still resolves to the same message, subject to current authorization.

### 1.1 Scope boundaries

| Capability | Stage |
|---|---|
| Stable message IDs and placement-independent references | MVP compatibility |
| One-source, one-destination migration | First post-MVP increment |
| Explicit selection of contiguous or noncontiguous messages | First increment |
| Extract into a new work item | First increment, after ordinary move |
| Source notice, destination grouping, audit history | First increment |
| Reverse an eligible move | First increment, after basic move |
| Multi-source consolidation, bulk import, automatic classification | Later |
| Cross-workspace export/import | Separate future policy |
| Arbitrary historical insertion or drag-to-reorder | Deferred |
| AI autonomous relocation | Not authorized |

Do not add migration controls, background jobs, or new schema tables to MVP merely to satisfy this document. Preserve the compatibility invariants in section 3 and test them with controlled fixtures.

## 2. Requirements

| ID | Requirement | Status |
|---|---|---|
| MIG-001 | Correct misplaced discussions without rewriting evidence | Confirmed post-MVP |
| MIG-002 | Preserve stable message IDs, original authors and timestamps | Established design |
| MIG-003 | Preserve attachments, replies, citations and markers | Established design |
| MIG-004 | Support explicit selection and destination preview | Proposed |
| MIG-005 | Record actor, time, reason and old/new placements | Established design |
| MIG-006 | Show a source relocation notice without leaking restricted information | Proposed |
| MIG-007 | Prevent unauthorized disclosure and broken evidence access | Required security invariant |
| MIG-008 | Apply moves atomically and idempotently | Proposed implementation |
| MIG-009 | Recover stale history caches after missed events | Required integration |
| MIG-010 | Reverse eligible moves through new audited operations | Proposed |
| MIG-011 | Never automatically relocate curated articles or execution records | Proposed |
| MIG-012 | Do not require ordinary technicians to curate or migrate | Established product principle |
| MIG-013 | Preserve relative order of selected messages | Proposed |
| MIG-014 | Distinguish original creation time from destination arrival | Proposed |
| MIG-015 | Support later AI suggestions without granting autonomous write authority | Deferred |

## 3. Domain model and MVP compatibility

Document 04 currently stores `conversation_id` and `sequence` on `km.messages`. This is acceptable: separation of identity from placement is a logical requirement, not a requirement for a separate placement table. Keep the existing physical model until measured needs justify splitting it. Only placement columns become mutable when migration ships. The existing unique key `(workspace_id,conversation_id,sequence)` remains authoritative.

Immutable fields include message ID, workspace ID, author ID, creation timestamp, body, reply target, client request ID and original request digest. Attachment associations and marker identities remain unchanged. If message editing is later approved, exact message revision IDs must also survive. A move does not create a content revision.

The original send destination is encoded in the request digest but cannot be recovered from a hash. Document 05 requires authorization of both the original request destination and current placement on retry. Add an immutable `origin_conversation_id` before migration is enabled; backfill from current placement while no historical moves exist. Prefer adding it during MVP schema finalization if Document 04 is still unimplemented, but no migration UI is needed. This is an explicit proposed refinement, not a field already defined in 04.

Stable links resolve `/messages/:id` (07 canonical proposal; `/m/:id` alias) by message identity and current authorization. Do not encode a conversation ID as the only locator. Old conversation-scoped URLs, if any, must resolve by ID and reauthorize before redirecting. Sequence numbers are placement coordinates, not message IDs. Never reuse vacated sequences.

```mermaid
flowchart LR
  M[Immutable message identity and content] --> P[Current conversation and sequence]
  M --> A[Attachment associations]
  M --> R[Reply target ID]
  C[Article revision source] --> M
  K[Shared marker] --> M
  H[Migration entry] --> M
  H --> O[Old placement]
  H --> N[New placement]
```

The migration history is not a second copy of message content. It is a record of placement changes. An original conversation remains a historical fact even if the message moves several times.

## 4. Selection semantics

The first increment operates on one source conversation and one destination. Users explicitly select messages by stable ID. Support range selection in the UI, but resolve it into an explicit bounded list before confirmation. A range is not a live predicate that may silently include messages arriving after preview. Noncontiguous selections are permitted because unrelated discussions are often interleaved.

Proposed maximum: 200 messages per command, configurable after pilot testing. Reject duplicates, empty selections, mixed-source selections and unknown IDs. Do not silently skip messages. Sort by current source sequence on the server, not client selection order. A selection can include media-only messages if the multimedia subsystem is enabled. It cannot include migration notices, pending sends, failed sends or local drafts.

Replies do not automatically move. Preview should show counts of selected messages replying to unselected messages and unselected messages replying to selected messages, only where the caller is authorized to see them. Offer explicit expansion of selection in a later iteration. Automatic transitive closure can accidentally move an entire conversation and disclose unrelated content. Preserve all reply IDs; cross-conversation replies are allowed after migration. Rendering a reply preview always rechecks target access. No recursive embedding of reply chains.

The preview must show article citation and execution-source impact, including historical revisions. A user must not infer restricted article titles or counts from a preview. If an inaccessible dependency prevents the operation, use a neutral policy conflict and route the issue to an authorized administrator.

## 5. Destination ordering and notices

### 5.1 Append rather than historical insertion

Recommended default: allocate a contiguous range at the destination tail, preserving relative source order. Do not insert by original timestamp. Existing history, cursor semantics and read watermarks depend on monotonic placement sequences. Original timestamps remain visible even if they precede neighboring destination messages by months. Display a group header such as “Discussion relocated on 18 Dec” and original timestamps on each message. Do not misrepresent the migration time as the time the technician spoke.

Example:

```text
Source before:      41 A   42 B   43 C   44 D   45 E
Selected:                 B              D
Destination before: 80 X   81 Y
Source after:       41 A   [notice at 42]  43 C  45 E
Destination after:  80 X   81 Y   82 B   83 D
```

Source sequence 44 is now a gap. Source notice is a typed timeline item, not a human-authored message. It can occupy the first vacated sequence as a display anchor without reusing that sequence for a message. A single notice per operation is sufficient initially; it should state that multiple messages were moved, not imply that every intervening message was selected. For long interleaved selections, per-range notices are a later UX refinement.

### 5.2 Timeline contract

A history endpoint that currently returns only messages must be extended to return a discriminated timeline item union: `message` or `migration_notice`. The existing message permalink endpoint remains message-only. Notices use a separate stable ID and anchor sequence. Enforce no collision with actual message placements by service invariant; a unique index within a notice table alone cannot enforce cross-table uniqueness. The migration service is the only writer of notices and uses a vacated sequence under conversation lock. Ordinary sends allocate only above `last_sequence`. The merged timeline query uses `UNION ALL`, ordered by sequence, with the same keyset cursor rules. If a future feature permits historical insertion, redesign this invariant first.

A notice should show actor, migration time, message count and destination link only to readers entitled to those details. Under restricted ACL, default to generic “Discussion reorganized” without destination, actor, count or reason if disclosure is not established. Never expose a hidden target in HTML attributes, client state or API payload. A destination group header likewise must not reveal a restricted source title. Historical notices remain after later moves; links resolve current authorized message placements, not an assumption that the first destination is still current.

## 6. Authorization and confidentiality

Migration is a disclosure operation, not merely an UPDATE. Follow Document 11. Require active membership, source read and migration capability, destination read/write and migration capability, and permission to disclose the selected content to the destination audience. Proposed default: supervisors or item managers with explicit capability on both sides; workspace administrators do not automatically bypass content access policy. Participation or subscription is not permission.

For the first scoped-ACL release, require the same stable access boundary for source and destination, including attachments and dependent references. This conservative rule is stricter than comparing current user lists, which can change tomorrow. Workspace-wide visibility mode naturally satisfies the same-boundary requirement when both items are genuinely workspace-wide. Cross-boundary migration is deferred until an explicit declassification and evidence-preservation workflow is approved.

Why not simply allow narrower destinations? A message may already be cited by a published article visible to the original audience. Narrowing access could break the source-disclosure invariant and leave quoted prose visible to people who can no longer read its evidence. Why not allow broader destinations? The move may disclose confidential customer information, files, filenames, replies or historical observations. Both directions require careful policy. Do not solve this by automatically granting access or removing citations.

Validate reverse references from every historical article revision, execution source, direct attachment association and any future AI or derived knowledge source that imposes a disclosure constraint. A citation that was valid before the move must remain valid afterward. Same-boundary migration is not a substitute for checking independently restricted attachments or exceptional retention rules. If a future ACL implementation cannot prove these conditions, reject the operation. Audit logs and migration history themselves must be permission-filtered. Restrict reason text to authorized readers; it may contain sensitive technical details.

Future policy changes must consider migrated messages and their historical references. Do not assume origin location determines current access. The original location is provenance, not an independent grant. A reader who can see a source notice does not thereby gain access to moved messages.

## 7. Database extensions (post-MVP reference DDL)

Use the `km` schema, application-generated UUIDs and existing composite workspace keys from 04. SQL is illustrative and has not been executed. Apply in version-controlled migrations after checking actual schema and role names.

```sql
ALTER TABLE km.messages ADD COLUMN origin_conversation_id uuid;
UPDATE km.messages SET origin_conversation_id = conversation_id;
ALTER TABLE km.messages ALTER COLUMN origin_conversation_id SET NOT NULL;
ALTER TABLE km.messages ADD CONSTRAINT messages_origin_fk
  FOREIGN KEY (workspace_id, origin_conversation_id)
  REFERENCES km.conversations(workspace_id,id);
ALTER TABLE km.conversations ADD COLUMN placement_epoch bigint NOT NULL DEFAULT 0
  CHECK (placement_epoch >= 0);

CREATE TABLE km.message_migrations (
  id uuid PRIMARY KEY,
  workspace_id uuid NOT NULL,
  actor_id uuid NOT NULL,
  source_conversation_id uuid NOT NULL,
  destination_conversation_id uuid NOT NULL,
  client_request_id uuid NOT NULL,
  request_digest bytea NOT NULL CHECK (octet_length(request_digest)=32),
  reason text NOT NULL CHECK (length(btrim(reason)) BETWEEN 1 AND 1000),
  occurred_at timestamptz NOT NULL DEFAULT now(),
  reverses_migration_id uuid,
  UNIQUE (workspace_id,id),
  UNIQUE (workspace_id,actor_id,client_request_id),
  FOREIGN KEY (workspace_id,actor_id) REFERENCES km.workspace_members(workspace_id,user_id),
  FOREIGN KEY (workspace_id,source_conversation_id) REFERENCES km.conversations(workspace_id,id),
  FOREIGN KEY (workspace_id,destination_conversation_id) REFERENCES km.conversations(workspace_id,id),
  FOREIGN KEY (workspace_id,reverses_migration_id) REFERENCES km.message_migrations(workspace_id,id),
  CHECK (source_conversation_id <> destination_conversation_id),
  CHECK (reverses_migration_id IS DISTINCT FROM id)
);
CREATE TABLE km.message_migration_entries (
  workspace_id uuid NOT NULL,
  migration_id uuid NOT NULL,
  message_id uuid NOT NULL,
  old_sequence bigint NOT NULL CHECK (old_sequence > 0),
  new_sequence bigint NOT NULL CHECK (new_sequence > 0),
  PRIMARY KEY (workspace_id,migration_id,message_id),
  UNIQUE (workspace_id,migration_id,old_sequence),
  UNIQUE (workspace_id,migration_id,new_sequence),
  FOREIGN KEY (workspace_id,migration_id) REFERENCES km.message_migrations(workspace_id,id),
  FOREIGN KEY (workspace_id,message_id) REFERENCES km.messages(workspace_id,id)
);
CREATE INDEX migration_entries_message ON km.message_migration_entries(workspace_id,message_id);
CREATE TABLE km.migration_notices (
  id uuid PRIMARY KEY,
  workspace_id uuid NOT NULL,
  migration_id uuid NOT NULL,
  conversation_id uuid NOT NULL,
  anchor_sequence bigint NOT NULL CHECK (anchor_sequence > 0),
  UNIQUE (workspace_id,migration_id),
  UNIQUE (workspace_id,conversation_id,anchor_sequence),
  FOREIGN KEY (workspace_id,migration_id) REFERENCES km.message_migrations(workspace_id,id),
  FOREIGN KEY (workspace_id,conversation_id) REFERENCES km.conversations(workspace_id,id)
);
CREATE INDEX migrations_source ON km.message_migrations(workspace_id,source_conversation_id,occurred_at,id);
CREATE INDEX migrations_destination ON km.message_migrations(workspace_id,destination_conversation_id,occurred_at,id);
```

The migration header establishes source and destination for all entries. Service invariants ensure notice conversation equals source, notice anchor equals minimum old sequence, entries match the actual locked placements, and each committed header has at least one entry. If multiple independent writers become necessary, enforce these through a controlled stored procedure or additional composite constraints and deferred triggers. Do not imply the reference DDL alone proves these properties.

Use the migration header as a durable command receipt. Replaying a request returns the committed operation identity after authorization, not a new move. A unique constraint on reversal target is optional only if the product forbids reversing the same operation more than once; the proposed eligibility rule in section 11 already prevents ordinary repeated reversals. Record current placement version via conversation epoch and exact expected sequences; because sequences never repeat, an old expected placement cannot become valid again after an intervening move.

Runtime privileges: migration owner performs DDL and backfill; ordinary send code inserts origin ID equal to destination. Do not grant general UPDATE on messages. Grant placement-column UPDATE only to a narrowly scoped migration role/service or reviewed procedure. Preserve INSERT/SELECT-only history and notice records. Existing audit events receive a `discussion.migrated` event with operation ID and bounded metadata; do not duplicate raw bodies. Privileged operators remain capable of tampering; append-only is not cryptographic integrity.

## 8. Transaction protocol

Use READ COMMITTED and the global guard order from 11. Proposed first implementation takes an exclusive workspace guard for migration. This intentionally serializes workspace writes during a short move, simplifying races with article publication, execution source creation, ACL changes, hierarchy moves and attachments. Ordinary writes take workspace share guards, so none can introduce a new reverse reference during validation. This is a conservative performance tradeoff, not a confirmed long-term requirement. Keep preview and all network calls outside the transaction.

1. Authenticate and validate bounded input. Canonicalize request digest from version, source, destination, sorted explicit message IDs and expected placements, reason, and optional reversal/extraction fields. Include all semantic fields; exclude transport metadata.
2. Begin transaction. Lock actor user row `FOR SHARE`, recheck active session. Lock workspace `FOR UPDATE`, then recheck membership and capabilities in a separate statement.
3. Resolve existing receipt by workspace, actor and client request ID. If present, verify digest and current authorization to both locations and any returned details. Return the existing operation without publishing another event. If digest differs, return idempotency conflict only if authorized.
4. Lock source/destination work items in deterministic UUID order, then conversations in UUID order. For extraction, create the new item and its article/discussion within this transaction using existing work-item service primitives; validate parent and hierarchy policy under workspace guard.
5. Re-read all selected message rows and lock them in deterministic ID order. Verify source, expected sequence, archive state, selection size, current placement and disclosure constraints. Reject the whole command if any item fails. Recompute impact, do not trust preview.
6. Reserve destination sequence range atomically by incrementing destination `last_sequence` by selection count. Check bigint overflow and epoch overflow. Preserve source `last_sequence`.
7. Insert migration header and entries; update only `conversation_id` and `sequence` of selected rows. Create source notice at minimum old sequence. Increment placement epoch of both conversations once. Write audit event and optional durable outbox event if implemented.
8. Commit. Only after commit emit WebSocket invalidation hints. Return operation ID and authorized result. If connection drops, retry with same request ID and payload.

```sql
-- Inside the guarded transaction, after authorization and row locks.
UPDATE km.conversations
SET last_sequence = last_sequence + $3,
    placement_epoch = placement_epoch + 1
WHERE workspace_id = $1 AND id = $2
RETURNING last_sequence, placement_epoch;
-- Application computes first = returned last_sequence - count + 1.
-- Insert header and entries with old/new sequences before placement update.
UPDATE km.messages AS m
SET conversation_id = $destination, sequence = e.new_sequence
FROM km.message_migration_entries AS e
WHERE e.workspace_id = m.workspace_id AND e.message_id = m.id
  AND e.workspace_id = $workspace AND e.migration_id = $migration
  AND m.conversation_id = $source AND m.sequence = e.old_sequence;
-- Assert affected row count equals selection count, otherwise rollback.
UPDATE km.conversations SET placement_epoch = placement_epoch + 1
WHERE workspace_id = $workspace AND id = $source;
```

Named placeholders are pseudocode, not literal PostgreSQL parameter syntax. Use parameterized Kysely/driver queries. Do not issue a transaction through independent pooled connections. On any failed invariant, rollback all writes, including counters, new work item and notice. On transient deadlock or serialization failure, retry the whole command with bounded backoff and the same request key. Do not continue an aborted PostgreSQL transaction. No filesystem moves, HTTP requests, notification sends or AI calls under locks.

An ordinary send racing migration either commits before the move or after it; it cannot be accidentally selected because the command contains explicit IDs. A simultaneous move of the same message sees stale placement and fails. A concurrent article publication either completes before the move and is included in disclosure checks or completes afterward and validates the new placement. A lost commit response is resolved by the receipt, not by repeating a move with a fresh key.

## 9. API contracts

Use existing workspace routing and error envelope conventions from 03/05. Paths below are proposed additions; reconcile with final router. All sequences and epochs are decimal strings in JSON, never JavaScript numbers. UUIDs below are abbreviated symbolic examples, not valid request IDs.

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/workspaces/:wid/discussion-migrations/preview` | Validate and preview without writes |
| POST | `/api/v1/workspaces/:wid/discussion-migrations` | Commit move or extraction |
| GET | `/api/v1/workspaces/:wid/discussion-migrations/:id` | Authorized operation details |
| POST | `/api/v1/workspaces/:wid/discussion-migrations/:id/reverse` | Previewed compensating move |

Preview and commit share the same selection validator. Preview is advisory, not a reservation. A successful preview cannot guarantee a later commit because placement, permissions and dependencies may change. Use a consistent read snapshot for preview. Do not hold a lock while a user reviews the confirmation dialog.

Example commit body:

```json
{
  "clientRequestId": "request-uuid",
  "sourceConversationId": "source-uuid",
  "destination": {"kind": "existing", "conversationId": "destination-uuid"},
  "messages": [
    {"id": "message-b", "expectedSequence": "42"},
    {"id": "message-d", "expectedSequence": "44"}
  ],
  "reason": "Compressor investigation belongs in compressor work item"
}
```

For extraction, destination is instead `{ "kind": "newWorkItem", "parentId": "parent-uuid", "title": "Compressor investigation" }`. Include every extraction field in the digest. The receipt resolves the generated destination ID on replay; do not generate a second work item. Reuse the work-item creation service, not a nested HTTP request or independently committed transaction. The new article starts with normal initial content; automatic summarization or copying selected messages into Markdown is a separate explicit curation action.

Preview response includes authorized source/destination summaries, selected count, reply boundary counts, citation impact where visible, proposed ordering, and warnings. It may return a generic denial when hidden dependencies prevent migration. Do not expose raw authorization internals or hidden IDs. The commit response returns operation ID, destination ID if currently readable, moved count, source/destination placement epochs and notice ID. A replay may omit now-restricted details or return a neutral denial. The receipt is not an access token.

| Error | Meaning / client behavior |
|---|---|
| 400 INVALID_SELECTION | Empty, duplicate, malformed or oversized selection |
| 404 NOT_FOUND | Missing or inaccessible resource; no existence oracle |
| 409 PLACEMENT_CHANGED | Authorized selection is no longer at expected placement; refresh preview |
| 409 IDEMPOTENCY_KEY_REUSED | Same key, different authorized request |
| 409 MIGRATION_CONFLICT | Archive, dependency or reversal conflict |
| 422 SOURCE_DISCLOSURE_DENIED | Authorized operation violates disclosure policy; neutral details |
| 429 / 503 | Back off and retry same command key if outcome is uncertain |

HTTP status/error names are proposed and must align with the shared API contract. Do not return hidden dependency counts in validation errors. A timeout or transport error is an unknown outcome, not proof of failure. Disable duplicate submission in UI, but rely on server idempotency for correctness.

## 10. Synchronization, history and unread state

Document 05 explicitly notes that append-only high-water reconciliation cannot detect removed messages. A move can remove a row from an already loaded source page without changing the source high-water sequence. WebSocket hints alone are insufficient because devices disconnect and events can be lost.

### 10.1 Durable placement epoch

Add `placement_epoch` to each conversation, incremented on every migration affecting it, including reversal. Ordinary sends do not increment it. Include epoch in every history response and opaque pagination cursor. Fetch rows and epoch from the same consistent database snapshot; a multi-statement READ COMMITTED read can otherwise pair old rows with a new epoch. Use one statement or a short read-only REPEATABLE READ transaction with authorization checks.

A history request using an obsolete epoch returns `409 HISTORY_CHANGED` with current epoch only if the conversation is readable. Client invalidates cached pages and fetches fresh history. Epoch is not a message count or global version. Do not use timestamp as a substitute for epoch. Initial rollout invalidates old cursor versions and requires compatible clients before enabling migration.

Example hint:

```json
{
  "type": "conversation.history_invalidated",
  "conversationId": "conversation-uuid",
  "placementEpoch": "7"
}
```

Emit separate hints for source and destination to currently authorized subscribers. Do not include counterpart conversation, message bodies, reason or migration ID in the hint unless separately authorized. Client ignores stale epochs, marks loaded history invalid, and reconciles over HTTP. A hint is not proof that the client has applied changes. Never advance high-water cursor solely from a hint.

### 10.2 Reconnect and periodic reconciliation

On reconnect, app resume and periodic reconciliation (05 proposes 30 seconds), compare authoritative epoch before applying append-only catch-up. If epoch changed, invalidate history pages, clear stale search/selection state and re-fetch. A client reading older history should attempt to restore its viewport using a surviving stable message ID; if the anchor moved, show the source notice or nearest surviving authorized message and a neutral explanation. Do not automatically navigate into another project. Pending unsent messages remain local and retain their original intended destination; warn if a reply target moved before sending, and let the user choose a new destination explicitly.

A response that started before an epoch change can arrive after a newer response. Track local request generation and highest observed epoch; discard stale responses. If access was revoked, clear the relevant in-memory caches and subscription state. Already transmitted bytes cannot be recalled. The PWA must not persist authenticated history in its service worker cache, consistent with 08/11.

### 10.3 Unread and notification policy

Document 14 owns final unread semantics. Proposed initial rule: imported destination messages are new timeline arrivals, so they appear after the reader's high-water sequence. They may count as unread but should not produce one push notification per imported message. Send at most a grouped migration notification if the user is subscribed and policy permits it. Source removal does not decrease a monotonic read cursor; unread count must be recomputed from current placements rather than `last_sequence - read_sequence`. Notices are not unread human messages by default. Reversal also appends and may create new unread arrivals; do not restore historical per-user read state automatically.

If imported messages should not count as unread, a single high-water cursor is insufficient to represent arbitrary exceptions without skipping ordinary unread messages. Introduce an explicit exclusion/projection policy in 14 rather than silently advancing users' cursors. Notification grouping is not the deferred AI expert rate-limiting feature. Delivery failures never roll back committed migration.

## 11. Reversal and correction

Undo is a new audited compensating move, not a database rollback of an already committed transaction. It restores conversation membership, not exact historical sequence coordinates. Reusing old coordinates would break cursor assumptions and collide with source notices. Preserve original timestamps and relative order; append at the original conversation tail and record a new notice in the conversation being left.

Proposed eligibility: every message in the original operation must still occupy exactly the destination sequence recorded by that operation; no intervening move is allowed, even if the message later returned to the same conversation. Both locations must be writable, current permissions and disclosure constraints must pass, and the actor must have migration capability. New messages replying to moved content do not automatically follow the reversal. Preview warns about cross-conversation replies and citations created since the original move. If any selected message fails, reject the full reversal; a separately reviewed ordinary move can relocate a subset.

Set `reverses_migration_id` to the original operation and preserve both records. A reversal of a reversal may be allowed using the same rules; it is not a special deletion. Extracted work items are not automatically deleted when their messages are moved back: they may have accumulated articles, children or new messages. Archive or reorganize them through ordinary work-item operations after review. Existing notices remain historically accurate and may show that a subsequent relocation occurred if authorized.

## 12. User interface and workflows

Keep migration out of the ordinary composer. It is an explicit organizational tool, typically used by supervisors. Desktop: selection mode in discussion toolbar, per-message checkboxes, shift/range selection, selected count and action menu. Mobile: long-press to enter selection mode, tap additional messages, visible cancel and move controls. Do not rely solely on gestures; expose accessible menu actions and keyboard navigation.

```text
[Customer A / Stenter / Chain system]
[Cancel selection]  3 selected                  [Move...]
 [x] Technician A  09:15  Compressor pressure low
 [ ] Technician B  09:17  Chain tension checked
 [x] Supervisor    09:21  Check compressor setpoint
 [x] Technician A  09:30  Setpoint photo attached

Move discussion
 From: Customer A / Stenter / Chain system
 To:   [Search or browse work items...]
       [Create new work item...]
 3 messages; 1 attachment; original dates preserved
 Warning: 1 reply will refer to another discussion
 Reason: [________________________________________]
 [Cancel]                                  [Move 3]
```

Destination picker uses authorized work-item tree and search, with breadcrumb and current location visible. Exclude source and non-writable archived destinations. Do not reveal restricted item names. New-item extraction requires title and parent; show resulting hierarchy. Preview selected messages and effects; avoid mandatory metadata for ordinary messaging. Reason is proposed mandatory only for migration, not for every message.

On successful move, keep user in source by default and show a link to destination if authorized. Do not auto-scroll other users. Offer a destination group jump and history view. On ambiguous network failure, show “Checking move status” and retry same request ID; never present a second move as the default recovery. On stale selection, preserve still-valid selected IDs but require renewed preview and confirmation before committing a changed command with a new request ID.

Accessibility: announce selection count and status changes, use text labels rather than color alone, preserve focus after removal, provide screen-reader descriptions for notices and group headers, and allow cancellation before submission. Once committed, use reversal rather than claiming a client-side cancel undoes the operation.

## 13. Integration contracts

| Subsystem | Required behavior |
|---|---|
| Articles (06) | Preserve all revision source IDs and inline links; no automatic revision creation |
| Curation (07) | Shared markers follow message ID; review lists resolve current placement |
| Frontend (08) | Invalidate history pages, preserve drafts and authorized anchors |
| Search (09) | Join canonical current placement; old results reauthorize on navigation |
| Execution (10) | Do not move actions/blockers automatically; preserve source references |
| Security (11) | Validate both scopes, dependencies, audit and future ACL changes |
| Multimedia (12) | Preserve attachment associations, bytes, variants and authorization |
| Notifications (14) | Epoch reconciliation, grouped arrival semantics and unread recomputation |
| AI (15) | Invalidate stale context projections; preserve source IDs and human approval |

Attachment access may derive from several associations, not only the current message. Re-evaluate all relevant access paths and historical revision references. Do not mutate storage keys or original upload intent provenance. A move is not a new upload. Derived transcripts, OCR and embeddings remain linked to original source identity but must resolve current permissions at retrieval. A delayed indexing job must not republish a stale location or broaden access. Search snippets and cached backlinks must not expose a restricted destination title.

Future AI may suggest a selection, destination and reason based on conversation context. Suggestions are advisory, permission-filtered and subject to the same preview and commit validation as human moves. No AI agent may bypass the migration service or automatically move messages under the identity of an unrelated human. Record proposal provenance separately if introduced. This feature is not needed for the first migration release.

## 14. Performance and operations

The exclusive workspace guard simplifies correctness at the cost of temporarily blocking ordinary writes. Bound command size and measure lock wait, transaction duration, reverse-reference query cost and history refresh traffic. Proposed pilot target: 200-message move with p95 server transaction duration below 500 ms on representative deployment, excluding user preview and network latency. This is a target, not a benchmark. If the guard causes unacceptable contention, refine locking only after identifying all dependent writers and proving an equivalent protocol; do not simply downgrade to share locking.

Use reverse indexes on revision_sources, execution_sources, message attachments and migration entries. Inspect query plans with realistic historical revision counts. Avoid per-message network calls and N+1 authorization queries. Batch placement updates and source checks. Track migration success, conflict, denial, replay and rollback counts; do not log raw message content, reason or confidential destination names in ordinary operational logs. Audit records remain access-controlled. Monitor epoch invalidations and repeated stale cursor errors.

Backup migration tables, notices, messages and conversation counters in the same database snapshot. Attachment bytes follow 12/16 backup policy. Restore tests must verify links, old/new placements and current permissions. Migration history must not be purged independently of evidence retention policy. Exceptional redaction or legal deletion requires a separate reviewed workflow, not ordinary move.

Integrity diagnostics should verify: maximum message sequence and notice anchor do not exceed conversation counter; no notice/message collision; every migration has entries and a source notice; current placement agrees with latest entry for moved messages; origin matches first recorded source; every subsequent entry starts at the preceding destination coordinate. Use chain relationships derived from unique non-reused placement coordinates rather than relying on timestamps to order migrations. Report anomalies to operators; never auto-repair by guessing where messages belong.

## 15. Rollout sequence

1. Confirm post-MVP scope, permission model, notice and unread policy.
2. Verify MVP stable-ID compatibility and add origin field/backfill before any move is possible.
3. Deploy schema, epoch-aware history API and compatible clients with migration disabled.
4. Implement guarded preview/commit service, receipt handling, audit and invariant tests.
5. Implement source notices, destination groups and cache invalidation.
6. Enable same-boundary existing-destination moves for a small authorized pilot.
7. Add atomic extraction and reversal after ordinary move reliability is demonstrated.
8. Evaluate cross-boundary policy, bulk operations and AI suggestions separately.

Feature flag must be enforced server-side. Old clients that cannot handle timeline union or epoch invalidation must upgrade before moves are enabled. Disabling new moves does not remove existing notices or undo migrations; history readers must continue supporting them. Do not roll back schema destructively after real migrations have occurred. Preserve forward-compatible data and use a corrective release.

## 16. Acceptance and failure-injection tests

| ID | Scenario | Expected result |
|---|---|---|
| MIG-T01 | Move contiguous selection | Same IDs, new ordered placements |
| MIG-T02 | Move interleaved selection | Unselected messages remain unchanged |
| MIG-T03 | Reverse client selection order | Server preserves source order |
| MIG-T04 | Duplicate IDs | Reject whole command |
| MIG-T05 | Mixed source IDs | Reject whole command |
| MIG-T06 | Empty or oversized selection | Validation error |
| MIG-T07 | Same source and destination | Reject |
| MIG-T08 | Archived destination | Reject according to write policy |
| MIG-T09 | Cross-workspace destination | Reject without disclosure |
| MIG-T10 | Unauthorized source | Neutral denial |
| MIG-T11 | Unauthorized destination | Neutral denial |
| MIG-T12 | Cross-boundary move | Deny first scoped release |
| MIG-T13 | Hidden dependent revision | No title/count leak; deny if required |
| MIG-T14 | Historical citation | Same source ID remains valid |
| MIG-T15 | Attachment and thumbnail | Same IDs and storage keys |
| MIG-T16 | Shared review marker | Follows message to destination |
| MIG-T17 | Reply target left behind | Stable cross-conversation link |
| MIG-T18 | Unauthorized reply preview | Generic unavailable state |
| MIG-T19 | Concurrent send | No accidental inclusion; unique sequences |
| MIG-T20 | Concurrent moves of same message | One succeeds; stale selection rejected |
| MIG-T21 | Concurrent article publication | Serialized disclosure validation |
| MIG-T22 | Concurrent permission revocation | Defined guard ordering; no unauthorized commit |
| MIG-T23 | Failure after range allocation | Entire transaction rolls back |
| MIG-T24 | Failure after message update | No partial move or notice |
| MIG-T25 | Lost HTTP response after commit | Same key returns existing operation |
| MIG-T26 | Same key different payload | Idempotency conflict |
| MIG-T27 | Replay after access revocation | No old confidential response |
| MIG-T28 | Retry original send after move | No duplicate; both scopes checked |
| MIG-T29 | Missed WebSocket event | Epoch reconciliation removes stale source rows |
| MIG-T30 | Old pagination cursor | HISTORY_CHANGED and reload |
| MIG-T31 | Old response arrives late | Discard stale generation/epoch |
| MIG-T32 | Source notice restricted destination | Neutral notice, no hidden metadata |
| MIG-T33 | Extract new work item | Item/article/discussion and move commit together |
| MIG-T34 | Extraction failure | No orphan work item |
| MIG-T35 | Reverse eligible move | New audited append; no sequence reuse |
| MIG-T36 | Reverse after intervening move | Reject stale reversal |
| MIG-T37 | New replies after move | Warn; do not automatically relocate replies |
| MIG-T38 | Search after move | Current authorized placement only |
| MIG-T39 | Unread count with gaps | Count actual eligible rows, not sequence difference |
| MIG-T40 | Backup and restore | History, notices, citations and attachments resolve |
| MIG-T41 | Old client during rollout | Upgrade required before incompatible operation |
| MIG-T42 | Runtime attempts body UPDATE | Database privilege denies ordinary role |

Use real PostgreSQL with independent connections and synchronization barriers for race tests. Inject faults before and after commit, not only before HTTP response. Test browser reconnection, stale pages and mobile selection on actual devices. Verify database invariants after every failed command. Include randomized sequences of sends, moves and reversals, asserting immutable content and unique placements. Security tests must inspect response bodies, WebSocket payloads, search snippets, logs and audit views, not merely status codes. No tests have been executed for this document.

## 17. Architecture decision records (proposed)

| ADR | Decision | Rationale / alternative |
|---|---|---|
| MIG-ADR-01 | Post-MVP feature | Confirmed scope; MVP only preserves compatibility |
| MIG-ADR-02 | Update placement columns | Avoid copying content or premature placement table |
| MIG-ADR-03 | Immutable origin conversation | Original send retry authorization cannot recover hash input |
| MIG-ADR-04 | Explicit bounded selection | Avoid moving newly arrived or unrelated messages |
| MIG-ADR-05 | Append at destination | Preserve monotonic sequence and cursor semantics |
| MIG-ADR-06 | Typed source notice | Avoid forged human messages and duplicate evidence |
| MIG-ADR-07 | Same access boundary initially | Avoid unreviewed declassification or broken citations |
| MIG-ADR-08 | Exclusive workspace guard | Simpler dependency and permission race protection |
| MIG-ADR-09 | Durable placement epoch | Recover removals despite missed events |
| MIG-ADR-10 | Header as command receipt | Atomic idempotency without separate receipt table |
| MIG-ADR-11 | Compensating reversal | Preserve audit history and never reuse sequences |
| MIG-ADR-12 | No automatic reply closure | Prevent unexpectedly broad moves |
| MIG-ADR-13 | Atomic extraction | Avoid orphan work items on failed move |
| MIG-ADR-14 | No automatic article updates | Maintain distinction between evidence and curation |

Alternatives remain open: separate placement table for complex history, per-range notices, durable change feed instead of epoch-wide invalidation, historical insertion with redesigned ordering, granular dependency locks, and cross-boundary declassification. Each adds complexity and should be justified by actual usage rather than implemented speculatively.

## 18. Outstanding decisions and handover notes

Owner approval is needed for migration capability assignment, maximum selection size, mandatory reason, destination append policy, notice visibility, same-boundary restriction, reversal eligibility, extraction defaults and unread semantics. The exclusive workspace guard, epoch contract and origin field are proposed technical refinements to 04/05/11/14. In particular, Document 14 must account for the epoch and imported-message unread policy before migration ships. Document 19 should record approved decisions and reconcile any superseded contracts.

Relevant sections of Documents 04, 05, 07, 09, 10, 11 and 12 were inspected directly; other contracts follow the preceding handover summaries. No exhaustive consistency audit was performed. Reference SQL and API examples are not production migrations or tested code. No database, browser, security, concurrency or performance tests have been executed. No previous documents were modified. This specification does not authorize implementation of deferred functionality during MVP.

Next: Document 14 — Notifications and Synchronization.
