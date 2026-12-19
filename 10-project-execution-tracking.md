# 10 — Project Execution Tracking

**Project:** Knowledge Management & Project Collaboration System (working title)  
**Version:** 0.1 — draft for review  
**Dependencies:** Documents 00–09, particularly 01 §6.6, 02 §10, 04 §12.2 and 08 §10  
**Related:** 11 Security, 13 Migration, 14 Notifications, 15 AI, 17 Testing, 18 Roadmap, 19 ADRs  
**Audience:** Product owner, developers, coding agents, supervisors and acceptance testers

## 1. Purpose and scope

Execution tracking answers what remains to be done, why work cannot proceed, who is responsible for the next step and what must happen before work resumes. It does not replace the article, which explains the technical situation, or the discussion, which preserves the original observations and decisions.

The motivating workflow is an industrial project interrupted by unavailable parts, customer production schedules, technical uncertainty or personnel reassignment. Weeks later, a different technician or supervisor must be able to resume the work without reading hundreds of messages or contacting the original investigator. The system must support this even if the original employee is no longer available.

The confirmed product need is lightweight tracking, not a conventional ticketing system. Document 01 defines EX-001 through EX-005. Structured execution records are an MVP candidate, not a confirmed commitment. The proposed release boundary is:

| Capability | Scope |
|---|---|
| Article sections for unresolved questions, next actions and blockers | MVP-core |
| Manual structured actions and blockers, aggregate outstanding-work view | MVP candidate; approve before implementing |
| Optional responsibility and due date | Candidate, never mandatory |
| Historical execution transitions | Candidate if structured tracking approved |
| Waterfall-style historical timeline | Later |
| Dependencies, Gantt planning, critical path, resource leveling | Deferred |
| Automatic extraction, assignment and status changes by AI | Deferred |
| Expert notification rate limiting | Deferred |

Do not make structured tracking a prerequisite for sending messages, creating work items, editing articles or uploading evidence. A knowledge article about a machine specification may remain useful indefinitely without being a task.

## 2. Requirements and non-goals

| ID | Requirement | Status |
|---|---|---|
| ET-001 | Preserve unresolved questions and next steps within the work item. | Confirmed (EX-001) |
| ET-002 | Recover the current blocker and the last resolved blocker after interruption. | Confirmed need (EX-002); detailed behavior draft |
| ET-003 | Offer a consolidated, permission-filtered outstanding-work view if structured tracking is enabled. | Candidate (EX-003) |
| ET-004 | Allow optional assignment without forcing responsibility metadata on messages. | Candidate (EX-004) |
| ET-005 | Preserve original technical evidence and link execution decisions to it. | Confirmed principle |
| ET-006 | Distinguish work completion, archival, review and knowledge validity. | Draft |
| ET-007 | Prevent silent overwrites of concurrent execution updates. | Draft |
| ET-008 | Retain transition history including resolution and reopening. | Draft |
| ET-009 | Avoid treating silence, elapsed time or message activity as proof of progress. | Draft |
| ET-010 | Support optional historical timeline for staff. | Later (EX-005) |
| ET-011 | Preserve execution identity across hierarchy changes and future message relocation. | Draft |
| ET-012 | Do not expose restricted work through counts, summaries or notifications. | Draft |

Non-goals: timesheets, payroll, technician productivity rankings, inventory management, procurement approval, automated dispatch, customer billing, SLA escalation and mandatory daily reporting. Integrations can be evaluated independently after adoption. The system must not become a safety interlock or a substitute for physical lockout, engineering verification or authorized release of machinery.

## 3. Two implementation levels

### 3.1 Article-only baseline

No new execution tables are necessary. Provide an optional article template, editable using the normal article revision service:

```markdown
## Current situation

## Unresolved questions

## Current blockers

## Next actions

## Previous decisions and evidence
```

Sections are suggestions, not a required schema. A supervisor can record a blocker in prose and cite the source message. Article history preserves prior states. An empty section does not establish that no blocker exists. Search can locate text, but cannot reliably calculate a global list of outstanding work from arbitrary Markdown. Do not advertise aggregate counts, automatic completion or reliable overdue detection at this level.

The baseline acceptance scenario is that a new employee can find the current article, identify why the work stopped and locate the original supporting discussion. This is sufficient for the initial vertical slice but depends on manual curation.

### 3.2 Structured candidate

Add an execution module only after the owner approves the scope. The module stores optional execution status, actions and blockers with stable identifiers. It provides a compact work-item panel and a staff-oriented aggregate view. Ordinary chat and article publication remain independent.

Structured records are authoritative for structured status and counts; the article is authoritative for the current editorial explanation. Do not synchronize free-form Markdown checkboxes bidirectionally with database actions. Instead, render a live execution panel adjacent to the article and allow stable links in Markdown. Historical article revisions retain their original text, not a silently updated embedded status. A live link opened from history must be labeled as current state.

## 4. Domain model and terminology

| Entity | Meaning | Example |
|---|---|---|
| Work item | Permanent organizational container | Stenter / chain system |
| Execution profile | Optional current lifecycle of work on that item | In progress |
| Action | Discrete intended outcome or next step | Measure cylinder pressure after venting |
| Blocker | Condition preventing an identified scope of work | Waiting for replacement guide rail |
| Evidence | Original message or immutable article revision | Technician observation |
| Transition | Recorded change to structured execution state | Blocker resolved by supervisor |

A blocker is not necessarily an action. Waiting for a supplier is a condition; contacting the supplier is an action. An unresolved technical question is not automatically a blocker: it may be an action to investigate, an article question, or a blocker only when progress actually depends on its resolution.

A work item may have many actions and blockers. A blocker may optionally target one action in the same item; an untargeted blocker applies to the work item. A work item does not require an execution profile merely because it has actions or blockers. Parent-child hierarchy is organizational, not a dependency graph. Cross-links do not imply prerequisites. Assignment is responsibility, not ownership of knowledge or access rights.

```mermaid
erDiagram
    WORK_ITEM ||--o| EXECUTION_PROFILE : has
    WORK_ITEM ||--o{ ACTION : contains
    WORK_ITEM ||--o{ BLOCKER : contains
    ACTION o|--o{ BLOCKER : optionally_targeted_by
    ACTION ||--o{ ACTION_EVENT : history
    BLOCKER ||--o{ BLOCKER_EVENT : history
    EXECUTION_PROFILE ||--o{ PROFILE_EVENT : history
    ACTION ||--o{ ACTION_SOURCE : cites
    BLOCKER ||--o{ BLOCKER_SOURCE : cites
```

The ER diagram is conceptual. The proposed physical schema below uses a common execution-record table for actions and blockers and a separate profile table. Events are typed audit entries; source associations are typed foreign keys.

## 5. State model

### 5.1 Work-item execution profile

Optional explicit state: `open`, `in_progress`, `completed`, `cancelled`. Absence of a profile means not tracked, not open or complete. Archival is independent and remains governed by Document 04. Do not add an independently editable `blocked` state: it would conflict with blocker records. Instead show an active-blocker indicator alongside the explicit lifecycle.

| State | Meaning |
|---|---|
| open | Work identified, not necessarily started |
| in_progress | Work underway or being coordinated |
| completed | Responsible person explicitly declares scope finished |
| cancelled | Scope abandoned or no longer required; not successfully completed |

Open and in-progress may transition to each other or to a terminal state. Reopening completed or cancelled work requires explicit intent and a reason. Completion is rejected if direct open actions or active blockers remain; the user must resolve, cancel or otherwise reconcile them first. Children are not automatically completed and do not block completion by default; show a warning about visible outstanding descendants. This avoids turning the hierarchy into an implicit dependency system. Reopening does not reopen previously closed records.

### 5.2 Actions

States: `open`, `in_progress`, `completed`, `cancelled`. Completion means the specified action was performed or outcome accepted. Cancellation means it is no longer required. Reopening creates a new transition and clears current closure metadata, retaining historical closure in events. An action may have an optional assignee and due date. Do not require either for creation. An action with active targeted blockers cannot be completed or cancelled until those blockers are explicitly reconciled. An item-level blocker does not prevent completion of unrelated actions.

### 5.3 Blockers

States: `active`, `resolved`, `cancelled`. Resolved means the condition no longer prevents work; cancelled means the blocker was incorrectly classified or is no longer relevant. Both require a short reason. Reopening requires a reason and retains the original creation time. A blocker may have an optional responsible person for follow-up; that person is not necessarily the cause of the delay.

```mermaid
stateDiagram-v2
    [*] --> active
    active --> resolved
    active --> cancelled
    resolved --> active: reopen with reason
    cancelled --> active: reopen with reason
```

Do not resolve a blocker because its linked message was marked reviewed, its article was edited, or a due date passed. Do not automatically resolve an action because its blocker was resolved. Resolution restores the possibility of work; it is not proof that work occurred.

### 5.4 Latest blocker semantics

Display all active blockers, with an explicit count and a deterministic most-recent indicator. Proposed order: activation timestamp descending, then UUID descending. Activation means creation or reopening, not a description edit or reassignment. Display the most recently closed blocker separately when relevant, with closure type and reason. A resolved blocker must never appear as the current blocker. If no active blockers exist, say “No active blockers recorded,” not “Work is unblocked.” Distinguish last activity in the discussion from last execution update.

## 6. Representative workflows

### 6.1 Capture a blocker from discussion

A technician posts that a replacement part has not arrived. A supervisor selects the message and chooses Create blocker. The composer opens with an optional excerpt and a source link. The supervisor writes a concise condition, optionally assigns follow-up and saves. The message remains unchanged and in its original discussion. The article may be updated separately to explain the technical consequences. A shared review marker is not automatically removed.

### 6.2 Resume interrupted work

A supervisor opens the project after several weeks. The article gives the latest technical understanding. The execution panel shows active blockers, open actions, last resolved blocker and responsible persons. The supervisor opens the evidence link and records whether the part arrived. Resolving the blocker does not close the installation action. The new technician receives responsibility through an explicit reassignment, not by moving the project into a personal group.

### 6.3 Permanent knowledge

A reference article documenting PLC signal conventions has no execution profile. It remains searchable and editable. A temporary action to review a particular convention can be added without changing the article into a task. Closing that action does not archive the article or invalidate its contents.

### 6.4 Contradictory information

One technician reports that a spare part arrived; another reports that it is incompatible. Keep both messages. The supervisor may resolve the delivery blocker and create a new compatibility blocker, or leave the original active with a clarified description if it represented availability of a usable part. Record the reason and evidence. Do not silently rewrite history to make the earlier report disappear.

### 6.5 Project reorganization

A child work item is moved under another parent. Its execution records remain attached to its stable work-item ID. Aggregate views recalculate membership from current hierarchy. If a message is later moved to a different discussion, the execution source continues referencing the same message ID; its visibility is checked again. Moving evidence does not automatically move an action or blocker.

## 7. Physical database proposal

This is an additive proposal to Document 04, not an existing migration. Use the existing `km` schema, UUID identifiers supplied by the application, composite workspace FKs and active membership checks. The following DDL is a reference, not executed SQL. Use a common table to reduce duplicate action/blocker code while retaining a strict kind discriminator. If independent tables are preferred, preserve the same service semantics.

```sql
CREATE TABLE km.execution_profiles (
    workspace_id uuid NOT NULL,
    work_item_id uuid NOT NULL,
    state text NOT NULL CHECK (state IN ('open','in_progress','completed','cancelled')),
    version bigint NOT NULL DEFAULT 1 CHECK (version > 0),
    updated_by uuid NOT NULL,
    updated_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (workspace_id,work_item_id),
    FOREIGN KEY (workspace_id,work_item_id) REFERENCES km.work_items(workspace_id,id),
    FOREIGN KEY (workspace_id,updated_by) REFERENCES km.workspace_members(workspace_id,user_id)
);

CREATE TABLE km.execution_records (
    id uuid PRIMARY KEY,
    workspace_id uuid NOT NULL,
    work_item_id uuid NOT NULL,
    kind text NOT NULL CHECK (kind IN ('action','blocker')),
    title text NOT NULL CHECK (length(btrim(title)) BETWEEN 1 AND 300),
    description text NOT NULL DEFAULT '',
    state text NOT NULL,
    assignee_id uuid,
    due_on date,
    target_action_id uuid,
    target_kind text GENERATED ALWAYS AS ('action'::text) STORED,
    created_by uuid NOT NULL,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_by uuid NOT NULL,
    updated_at timestamptz NOT NULL DEFAULT now(),
    activated_at timestamptz NOT NULL DEFAULT now(),
    closed_at timestamptz,
    closed_by uuid,
    closure_reason text,
    version bigint NOT NULL DEFAULT 1 CHECK (version > 0),
    UNIQUE (workspace_id,id),
    UNIQUE (workspace_id,work_item_id,id,kind),
    FOREIGN KEY (workspace_id,work_item_id) REFERENCES km.work_items(workspace_id,id),
    FOREIGN KEY (workspace_id,assignee_id) REFERENCES km.workspace_members(workspace_id,user_id),
    FOREIGN KEY (workspace_id,created_by) REFERENCES km.workspace_members(workspace_id,user_id),
    FOREIGN KEY (workspace_id,updated_by) REFERENCES km.workspace_members(workspace_id,user_id),
    FOREIGN KEY (workspace_id,closed_by) REFERENCES km.workspace_members(workspace_id,user_id),
    FOREIGN KEY (workspace_id,work_item_id,target_action_id,target_kind)
      REFERENCES km.execution_records(workspace_id,work_item_id,id,kind),
    CHECK ((kind='action' AND state IN ('open','in_progress','completed','cancelled'))
        OR (kind='blocker' AND state IN ('active','resolved','cancelled'))),
    CHECK (kind='blocker' OR target_action_id IS NULL),
    CHECK (kind='action' OR due_on IS NULL),
    CHECK ((state IN ('completed','resolved','cancelled')) = (closed_at IS NOT NULL)),
    CHECK ((closed_at IS NULL) = (closed_by IS NULL)),
    CHECK ((closed_at IS NULL) = (closure_reason IS NULL)),
    CHECK (closure_reason IS NULL OR length(btrim(closure_reason)) > 0)
);
CREATE INDEX execution_item_state ON km.execution_records(workspace_id,work_item_id,kind,state);
CREATE INDEX execution_assignee_open ON km.execution_records(workspace_id,assignee_id,updated_at DESC,id)
 WHERE state IN ('open','in_progress','active');
CREATE INDEX execution_active_blockers ON km.execution_records(workspace_id,work_item_id,activated_at DESC,id DESC)
 WHERE kind='blocker' AND state='active';
CREATE INDEX execution_target_action ON km.execution_records(workspace_id,target_action_id)
 WHERE target_action_id IS NOT NULL;
```

The generated constant and composite FK enforce that a target is an action in the same work item. The nullable target uses default MATCH SIMPLE intentionally. A database FK does not enforce that the target action is open; service transactions enforce that rule. Kind, workspace, owning item and original creation metadata are immutable under normal runtime operations. No delete endpoint. Due dates are optional calendar dates in a workspace-configured timezone; never interpret them as UTC midnight deadlines. For blocker follow-up dates, use a linked action rather than overload due date semantics.

### 7.1 Evidence associations

```sql
CREATE TABLE km.execution_sources (
    id uuid PRIMARY KEY,
    workspace_id uuid NOT NULL,
    record_id uuid NOT NULL,
    message_id uuid,
    article_revision_id uuid,
    added_by uuid NOT NULL,
    added_at timestamptz NOT NULL DEFAULT now(),
    FOREIGN KEY (workspace_id,record_id) REFERENCES km.execution_records(workspace_id,id),
    FOREIGN KEY (workspace_id,message_id) REFERENCES km.messages(workspace_id,id),
    FOREIGN KEY (workspace_id,article_revision_id) REFERENCES km.article_revisions(workspace_id,id),
    FOREIGN KEY (workspace_id,added_by) REFERENCES km.workspace_members(workspace_id,user_id),
    CHECK (num_nonnulls(message_id,article_revision_id)=1)
);
CREATE UNIQUE INDEX execution_source_message ON km.execution_sources(workspace_id,record_id,message_id)
 WHERE message_id IS NOT NULL;
CREATE UNIQUE INDEX execution_source_revision ON km.execution_sources(workspace_id,record_id,article_revision_id)
 WHERE article_revision_id IS NOT NULL;
```

Sources are append-only in the candidate design. An incorrect association can be marked superseded by a later event; if actual removal is required, introduce an explicit source retirement record rather than deleting history. The initial UI may omit removal until this policy is approved. Article revisions are immutable; committed messages are immutable under Document 05. If message revisions are introduced, migrate references to original revision IDs. Source visibility is not granted by association.

### 7.2 History and command receipts

Reuse `km.audit_events` for immutable transition events, with target type `execution_record` or `execution_profile` (profile target ID is work item ID). Store version, changed field names, old/new state, old/new assignee IDs, reason and relevant source IDs in validated bounded JSON. Do not store raw technical descriptions in the general audit log. This provides transition history, not full historical text snapshots; if full record revision history is required, introduce a dedicated immutable snapshot table before promising it. History access requires target access and appropriate audit/history capability. Security logs are not public discussion messages.

For safe retries, add a module-specific receipt table patterned after Document 06:

```sql
CREATE TABLE km.execution_command_receipts (
    workspace_id uuid NOT NULL,
    actor_id uuid NOT NULL,
    request_id uuid NOT NULL,
    request_digest bytea NOT NULL CHECK (octet_length(request_digest)=32),
    work_item_id uuid NOT NULL,
    record_id uuid,
    result_version bigint NOT NULL CHECK (result_version > 0),
    created_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (workspace_id,actor_id,request_id),
    FOREIGN KEY (workspace_id,actor_id) REFERENCES km.workspace_members(workspace_id,user_id),
    FOREIGN KEY (workspace_id,work_item_id) REFERENCES km.work_items(workspace_id,id),
    FOREIGN KEY (workspace_id,record_id) REFERENCES km.execution_records(workspace_id,id)
);
```

A null record ID denotes a profile command. Validate receipt record ownership in the service. The receipt stores committed result identity/version, not a stale response body; a replay returns the receipt plus currently authorized state, clearly distinguishing committed version from current version. Retain receipts for the supported retry lifetime; do not silently expire keys while clients can still retry. For the small initial deployment, indefinite retention is a reasonable proposal. Use a versioned canonical request digest including operation, target, expected version and normalized payload. The digest is for equality, not cryptographic proof of authorship.

## 8. Transactions and concurrency

Use READ COMMITTED and explicit locking, consistent with Document 04. Serialize execution commands per work item by locking the work-item row before inspecting records. This protects completion checks against concurrent creation of blockers. All execution writers, including future imports and AI-approved commands, must follow the same protocol. Do not hold locks during network calls.

Proposed lock order: workspace structural lock if needed by hierarchy or permission policy, then work item, then execution records in ascending UUID order, then associated source/receipt inserts. Document 11 must define membership revocation serialization; a preliminary authorization check alone does not eliminate races. Archive operations must acquire the work-item lock before changing archive state. This is a refinement to Document 04 requiring integration tests. Avoid acquiring the workspace lock after the work-item lock.

Command sequence:

1. Validate request shape, actor session and workspace scope.
2. Begin transaction and acquire required locks.
3. Recheck active membership, capability, item access and archive state. Resolve existing receipt before version checks; replay requires current read permission.
4. Validate expected version (zero for absent profile; positive for existing records). Check kind, legal transition, target action, assignee eligibility and evidence access.
5. Check cross-record invariants: terminal profiles cannot acquire open records without explicit reopening; terminal actions cannot acquire active targeted blockers; completion requires no relevant open records.
6. Insert or update record, increment version, update timestamps and closure metadata as applicable. Use server time after lock acquisition for transition timestamps; version is authoritative for per-record ordering.
7. Insert source associations, audit event and receipt atomically.
8. Commit; publish a WebSocket invalidation hint only after successful commit.

For a no-op update, return current version and record a receipt without incrementing version or writing a misleading transition. Compare normalized requested values including source additions. A version mismatch is still a conflict even if the desired state happens to match, unless the original request receipt exists.

Concurrent duplicate request keys can race across different items. On the specific receipt uniqueness violation, roll back the entire transaction, open a new transaction and check digest and authorization. Never continue using an aborted PostgreSQL transaction. Retry deadlocks or serialization failures only with bounded backoff and the same request ID. An ambiguous commit is resolved by retrying the original command, not generating a new key.

A simple update pattern (after lock and validation):

```sql
UPDATE km.execution_records
SET state=$4, version=version+1, updated_by=$5,
    updated_at=clock_timestamp(), closed_at=$6,
    closed_by=$7, closure_reason=$8, activated_at=$9
WHERE workspace_id=$1 AND id=$2 AND version=$3
RETURNING id,version,state,updated_at;
```

Zero returned rows means conflict or unavailable target; do not expose existence to unauthorized users. Closure and activation values are calculated by the service, not accepted from client input. For batch actions, defer bulk mutation until atomicity, partial failure and authorization semantics are specified.

## 9. API contract proposal

Use the REST conventions in Documents 03, 05 and 06. Routes below are module-specific suffixes under the established API workspace prefix; reconcile exact prefix and error envelope in the shared API contract. All UUIDs are strings; bigint versions are decimal strings in JSON. Dates use ISO calendar format, timestamps UTC ISO 8601. Server derives actor and workspace from authenticated context and route, never trusts an actor ID in the payload.

| Method and route suffix | Purpose |
|---|---|
| GET `/work-items/:id/execution` | Direct profile, active records, recent closure summary |
| POST `/work-items/:id/execution/records` | Create action or blocker |
| PATCH `/execution/records/:id` | Edit description, title, assignment or due date |
| POST `/execution/records/:id/transitions` | Explicit state transition |
| POST `/execution/records/:id/sources` | Append evidence associations |
| PUT `/work-items/:id/execution/profile` | Create or change optional profile |
| GET `/execution/records/:id` | Resolve permanent record identity |
| GET `/execution/records/:id/history` | Paginated authorized transition history |
| GET `/execution/outstanding` | Filtered workspace/subtree outstanding view |

Create example:

```json
{
  "requestId": "01900000-0000-7000-8000-000000000001",
  "kind": "blocker",
  "title": "Waiting for compatible replacement rail",
  "description": "Confirm dimensions before installation.",
  "assigneeId": null,
  "targetActionId": null,
  "sources": [{"kind":"message","id":"01900000-0000-7000-8000-000000000002"}]
}
```

Initial state is derived from kind. Create returns 201 after commit; replay may return 200 with `replayed: true`. Transition example:

```json
{
  "requestId": "01900000-0000-7000-8000-000000000003",
  "expectedVersion": "3",
  "toState": "resolved",
  "reason": "Replacement dimensions verified against drawing."
}
```

Return record ID, committed version, current authorized representation and replay indicator. Proposed error codes: `VERSION_CONFLICT` (409), `IDEMPOTENCY_KEY_REUSED` (409), `INVALID_TRANSITION` (409), `OPEN_EXECUTION_RECORDS` (409), `ACTIVE_TARGET_BLOCKERS` (409), `WORK_ITEM_ARCHIVED` (409), `INVALID_ASSIGNEE` (422), `INVALID_SOURCE` (422 with neutral detail), `VALIDATION_FAILED` (422), `NOT_FOUND` (404 for unavailable target). Use the shared authentication error policy. Do not include inaccessible source titles or assignee details in errors. On conflict, return current state only if still authorized; client must explicitly reconcile and submit a new request ID with the new base version.

Proposed limits: title 300 characters, description 16 KiB UTF-8, reason 2 KiB, 50 sources per command, page size 50 maximum 100. These are implementation defaults, not confirmed product requirements. Apply infrastructure abuse limits independently of deferred AI rate limiting.

## 10. Aggregate outstanding-work queries

The aggregate view includes active actions and blockers in authorized work items. Default filters: workspace, optional subtree, kind, state, assignee (including unassigned), archived visibility, and optional due-date range. Do not filter out unassigned work by default. Show direct versus descendant scope explicitly. A parent can have its own actions in addition to child actions; count each record once.

The following is a query sketch for workspace-wide authorized reading only, not a production ACL implementation. Document 11 must supply an authorized item relation before deployment with restricted projects. Recursive traversal must enforce the approved ancestor visibility policy and bounded resource limits.

```sql
WITH RECURSIVE subtree(id) AS (
    SELECT id FROM km.work_items WHERE workspace_id=$1 AND id=$2
    UNION
    SELECT w.id FROM km.work_items w JOIN subtree s ON w.parent_id=s.id
    WHERE w.workspace_id=$1
)
SELECT r.id,r.work_item_id,r.kind,r.title,r.state,r.assignee_id,
       r.due_on,r.updated_at,r.version
FROM km.execution_records r
JOIN subtree s ON s.id=r.work_item_id
JOIN km.work_items w ON w.workspace_id=r.workspace_id AND w.id=r.work_item_id
WHERE r.workspace_id=$1 AND w.archived_at IS NULL
  AND r.state IN ('open','in_progress','active')
  AND (r.updated_at,r.id) < ($3::timestamptz,$4::uuid)
ORDER BY r.updated_at DESC,r.id DESC LIMIT $5;
```

First page omits cursor predicate. A workspace-wide view can omit subtree CTE. In production, intersect with authorized items before selecting results or counts. Cursor binds workspace, actor or permission context, filters and sort mode. Reject mismatched cursors. Mutable update-time sorting can cause records to move between pages; this is a live view, not a stable snapshot. Deduplicate IDs client-side and refresh first page after mutations. Do not promise exhaustive export from live pagination; a later export can use a transaction-consistent snapshot.

For current blocker summary, filter `kind='blocker' AND state='active'` and order by `activated_at DESC,id DESC`. For last closure, filter terminal blocker states and order by `closed_at DESC,id DESC`; this describes currently closed blockers. If the UI promises the last historical closure even for a reopened blocker, query transition events instead. Label these distinct meanings.

Counts are derived from the same authorized relation as rows. If separate queries are used under READ COMMITTED, counts can differ briefly from page contents; use one statement or a short read-only REPEATABLE READ transaction if exact response consistency matters. Do not persist roll-up counters initially. No automatic parent percentage complete: one completed action may take minutes and another months. Counts are counts, not effort-weighted progress.

## 11. Frontend and interaction design

Keep execution controls outside the message composer. The technician sees a compact current context and can optionally open the execution panel. Staff have a workspace outstanding view with filters. No mandatory status dialog when posting or creating a work item.

```text
Customer A / Stenter / Chain system
[Article] [Discussion] [Work: 2 actions, 1 blocker]

Current blocker
  Waiting for compatible replacement rail
  Follow-up: unassigned | activated 12 Dec
  [Evidence] [Resolve]

Next actions
  [ ] Confirm rail dimensions       Unassigned
  [ ] Install replacement rail     Technician B
  [+ Add action] [+ Add blocker]

Last resolved blocker: drawing unavailable
  Resolved 10 Dec — drawing received [History]
```

On mobile, collapse the panel by default or remember the user's preference. Do not obscure the composer or move scroll position when a remote update arrives. From a message action menu, allow Create action or Create blocker for authorized users. Prefill source reference, not a mandatory category. The user must confirm title and condition; no automatic classification. Link to canonical `/messages/:id` as proposed in Document 07, preserving `/m/:id` alias. Execution records should have stable frontend links, proposed `/execution/:id`; route resolver obtains current work item and checks access.

Staff view example:

```text
Outstanding work       [All projects v] [Assignee v] [Kind v]
Customer A / Stenter / Chain system
  BLOCKER  Waiting for rail              Unassigned
  ACTION   Confirm dimensions           Unassigned
Customer B / Compressor
  ACTION   Record power at 3.5 bar       Technician C
```

Use labels and text, not color alone. Distinguish no recorded blocker from loading, error, restricted or untracked state. Show archived items only through explicit filter and label. A due date is overdue when it is earlier than today's workspace calendar date and the action remains open; due today is separate. Do not mark overdue based on the device timezone. If no workspace timezone exists yet, defer due dates or explicitly configure one; Asia/Jakarta is a possible deployment setting, not a hardcoded universal default.

## 12. Synchronization and offline behavior

Use REST for durable commands and WebSocket events as hints, following Document 05. Proposed event `execution.changed` contains workspace ID, work-item ID, optional record ID and committed version. Avoid sending description or evidence text in broadcasts. Filter subscriptions and events using current authorization. On event, invalidate direct execution panel and relevant aggregate queries; coalesce bursts. Reconcile after reconnect, focus and the shared periodic refresh policy. Do not assume events are delivered exactly once or in order.

Prefer pessimistic confirmation for terminal transitions: display pending state until server commit. An optimistic display for ordinary edits is optional if rollback is reliable. On lost response, retain original request ID and payload for retry. In-memory pending commands follow the current MVP frontend policy; persistent offline execution writes are deferred. Warn before navigation or application upgrade if unsaved input or uncertain commands exist. Do not queue a new state change against an unknown version. A stale client must reload before reconciling conflicts.

## 13. Authorization and audit

Define capabilities rather than hardcoding technician/supervisor job titles: `execution.read`, `execution.create`, `execution.edit`, `execution.transition`, `execution.assign`, `execution.history`. Exact names and role mapping belong to Document 11. Assignment does not grant access, and a user without access to the work item must not be assigned to it. An inactive or revoked member may remain historically assigned; show an authorized inactive indicator and allow reassignment. Never silently erase assignment history.

Check source visibility and destination audience before copying evidence into descriptions. Even when a source link is hidden, copied text can leak information; restrict cross-scope copying until policy is approved. On later source restriction, do not expose title, excerpt or destination through execution panels. Existing copied prose requires a defined redaction/review policy; link checks alone cannot retract disclosed information.

Archive is not completion. Proposed archive rule for structured tracking: reject archive if direct open records exist, requiring explicit reconciliation. This extends Document 04 and requires approval. No silent cascading cancellation. Archived records remain historical and read-only under normal policy. Exceptional administrative retention procedures are governed separately. Do not expose aggregate counts of restricted descendants or notify users about inaccessible assignments.

## 14. Integration boundaries

- Articles (06): link execution records; do not auto-publish revisions on every status change. Editorial updates remain explicit.
- Messaging (05): capture sources and optionally create records from message menu. No automatic message insertion for every transition; optional concise activity feed is separate.
- Curation (07): review markers do not imply action state. Creating an action does not clear a marker.
- Search (09): initially link to work-item results and provide structured execution filters. If execution text is added to full-text search, enforce the same ACL and label result type; update search document specification explicitly.
- Migration (13): message identity remains stable; no automatic relocation of execution records. Future execution relocation requires separate audited command and same-item target validation.
- Notifications (14): optional assignment and blocker resolution notifications, subject to subscriptions and permissions. No mandatory push for core. Durable notifications require the outbox design when approved.
- AI (15): future extraction creates proposals with evidence, not autonomous completion. Human approval must use normal command validation and record attribution.

## 15. Historical timeline and future planning

The requested optional waterfall-style view should initially be interpreted as a historical timeline, not a scheduling engine. Display actual action creation, assignment, activation, closure and reopening events on a time axis, grouped by work item. Show blocker intervals from activation to closure, including multiple intervals after reopening. Use events and versions to reconstruct intervals; do not use updated_at as a substitute for start time. An open interval ends at the displayed as-of time, not an estimated completion date.

A Gantt chart with planned start/end dates, dependencies, critical path and resource constraints is a distinct feature. Do not infer dependencies from parent-child hierarchy or message replies. If later required, introduce typed dependency edges, cycle detection and explicit scheduling semantics. Historical events may have incomplete data for records imported from earlier article-only usage; label missing history rather than invent timestamps.

## 16. Implementation sequence and module structure

Proposed repository layout, adapt to Document 03's actual package conventions:

```text
server/modules/execution/
  domain.ts             # state machine and invariants
  repository.ts         # SQL queries and locks
  service.ts            # commands and transactions
  routes.ts             # validated REST endpoints
  authorization.ts      # shared capability integration
  events.ts             # post-commit invalidation
  tests/
web/features/execution/
  api.ts
  queries.ts
  ExecutionPanel.tsx
  RecordEditor.tsx
  OutstandingView.tsx
  TransitionDialog.tsx
  HistoryView.tsx
```

First ship article template and test interrupted-work recovery. Obtain approval for structured scope. Then add schema and grants, implement state machine with unit tests, transactional commands with integration tests, direct panel, source capture, aggregate queries and permission tests, followed by synchronization and mobile validation. Do not enable a partially implemented structured module in production. A feature flag can hide the UI, but disabled routes must also reject writes. Once structured data exists, disabling the feature must not delete it. Do not parse existing article prose into records automatically during rollout; offer manual creation and source links.

## 17. Performance and observability

Start with indexed relational queries. Measure actual subtree sizes, active record counts and filter selectivity. Use EXPLAIN (ANALYZE, BUFFERS) on representative test data, not production mutation statements. Add indexes only after measuring; every index increases write cost. Avoid N+1 queries for breadcrumbs, assignees and sources. Fetch bounded lists and authorized counts, not all history on every panel load. Proposed test fixture: 1,000 work items, 10,000 execution records, mixed open/closed states and 20 concurrent staff sessions; adjust to actual deployment. Proposed target: p95 direct panel under 300 ms server time and aggregate first page under 500 ms on agreed reference hardware. These are goals, not measured results.

Log command type, request correlation ID, duration, outcome, conflict count and database retry count. Do not log technical descriptions or evidence bodies. Monitor aggregate query latency, lock waits, receipt replay rate and authorization denials. A high conflict rate may indicate poor UI synchronization, not employee error. Measure adoption by whether staff can recover outstanding work, not by number of actions created or closed per technician.

## 18. Acceptance and failure-injection tests

| ID | Scenario | Expected result |
|---|---|---|
| ET-T01 | Send ordinary message without execution fields | Succeeds unchanged |
| ET-T02 | Create permanent reference article | No profile required |
| ET-T03 | Resume work from article-only template | Blocker and next action discoverable manually |
| ET-T04 | Create unassigned action without due date | Accepted |
| ET-T05 | Create blocker from message | Stable source link; original message unchanged |
| ET-T06 | Create targeted blocker for different item | Rejected by service/FK |
| ET-T07 | Target a blocker instead of action | Rejected |
| ET-T08 | Target terminal action with active blocker | Rejected |
| ET-T09 | Resolve blocker | Action remains open |
| ET-T10 | Complete action with active targeted blocker | Rejected |
| ET-T11 | Complete profile with direct open record | Rejected |
| ET-T12 | Complete profile with open descendant only | Warning; no implicit cascade |
| ET-T13 | Reopen resolved blocker | New activation time; prior closure in history |
| ET-T14 | Edit blocker description | Activation order unchanged |
| ET-T15 | No active blockers | Neutral no-recorded-blocker label |
| ET-T16 | Simultaneous completion and blocker creation | Serialized; no invalid terminal state |
| ET-T17 | Two edits with same expected version | One commits; other conflicts |
| ET-T18 | HTTP response lost after commit | Same request returns receipt, no duplicate |
| ET-T19 | Same request ID with changed payload | Conflict; no mutation |
| ET-T20 | Concurrent same key across different items | At most one command commits |
| ET-T21 | Transaction fails after event insert | Record, event and receipt all rolled back |
| ET-T22 | WebSocket event lost | HTTP reconciliation recovers state |
| ET-T23 | Out-of-order event | No stale overwrite |
| ET-T24 | Move work item to another parent | Aggregate scope changes; record ID stable |
| ET-T25 | Future source message relocation | Citation remains valid subject to access |
| ET-T26 | Restricted child in subtree | No rows, counts or breadcrumbs leaked |
| ET-T27 | Assign inaccessible or inactive member | Rejected without disclosure |
| ET-T28 | Member revoked after assignment | History retained; reassignment possible |
| ET-T29 | Archive with open direct records | Rejected under proposed policy |
| ET-T30 | Archive completed item | No execution state rewritten |
| ET-T31 | Due date around midnight | Workspace calendar semantics correct |
| ET-T32 | Review marker removed | No execution change |
| ET-T33 | Article restored | No execution change |
| ET-T34 | Mobile remote update while typing | Draft and scroll preserved |
| ET-T35 | History opened after permission loss | No historical disclosure |
| ET-T36 | Runtime attempts direct history mutation | Database privileges reject |
| ET-T37 | Pagination during record update | No duplicate rendering; refresh available |
| ET-T38 | No-op update retry | No extra version or transition |

Use independent database connections and barriers for race tests. Verify final database invariants, not only HTTP responses. ET-T25 is a compatibility test, not authorization to implement migration now. ET-T12, ET-T29 and due-date behavior are conditional on approval of the proposed policies. Test the article-only vertical slice even if structured tracking is deferred.

## 19. Decisions and open questions

| ADR candidate | Recommendation | Status |
|---|---|---|
| ET-ADR-01 | Article-only baseline; structured module optional | Scope approval needed |
| ET-ADR-02 | Optional execution profile | Proposed |
| ET-ADR-03 | Separate action and blocker semantics | Proposed |
| ET-ADR-04 | Shared physical record table with strict kind | Proposed refinement to 04 |
| ET-ADR-05 | Derive blocker indicator; no separate blocked enum | Proposed |
| ET-ADR-06 | No implicit hierarchy dependencies or completion cascade | Proposed |
| ET-ADR-07 | Explicit transitions with version checks and receipts | Proposed |
| ET-ADR-08 | Reuse audit events for transition history, not full text history | Proposed |
| ET-ADR-09 | Live execution panel separate from Markdown | Proposed |
| ET-ADR-10 | Direct authorized queries, no stored roll-up counters | Proposed |
| ET-ADR-11 | Optional assignment and due date | Proposed |
| ET-ADR-12 | Historical timeline before scheduling engine | Deferred proposal |

Owner decisions required: whether structured tracking belongs in MVP-core or pilot; whether technicians can transition records directly; whether due dates are useful initially; whether full historical descriptions are needed; whether terminal profile creation and reopening rules are acceptable; whether archive should reject open records; whether parent completion should require child completion; whether timeline means actual history or planned scheduling. Document 11 must resolve permission inheritance and revocation races before restricted deployment. Document 14 must resolve notification semantics. Document 19 should record approved decisions and supersede contradictory drafts explicitly.

## 20. Traceability and limitations

EX-001 maps to ET-001 and ET-T03; EX-002 to ET-002 and ET-T05/13/15; EX-003 to ET-003 and ET-T24/26/37; EX-004 to ET-004 and ET-T04/27/28; EX-005 to section 15 and later roadmap. Document 02 OD-010 remains open until structured scope is approved. Document 04 §12.2 proposed separate action/blocker tables; this document proposes a common table instead and introduces profile and receipt tables. These are additive draft refinements, not changes already made to previous documents.

Relevant portions of Documents 01, 02, 04, 05, 06 and 08 were inspected; other prior decisions were taken from the established handover summaries. No exhaustive cross-document audit was performed. No SQL migration, API, UI, concurrency test or benchmark has been executed. The example workflows are illustrative, not actual findings about customer equipment. The owner must approve scope and policy before a coding agent treats the structured module as mandatory. Do not silently implement deferred scheduling, AI or migration features.
