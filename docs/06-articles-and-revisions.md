# 06 — Article and Revision Subsystem

**Project:** Self-hosted knowledge management and project collaboration system  
**Status:** Draft implementation specification, not production code  
**Dependencies:** 01 Product Requirements; 02 Information Architecture; 03 Technical Architecture; 04 Database Architecture; 05 Messaging  
**Related:** 07 Curation; 08 Frontend; 09 Search; 11 Security; 12 Attachments; 13 Migration; 14 Synchronization; 15 AI; 17 Testing

## 1. Purpose and scope

The article is the current consolidated understanding of a work item. It is not a chat transcript, a mandatory report, a verified truth database, or a substitute for original evidence. It may contain technical findings, specifications, decisions, unresolved questions, blockers and next actions. A technician can use the discussion without ever editing an article; supervisors and staff are expected to perform most curation. An empty article must not prevent work from starting.

The core subsystem provides reading, editing, explicit publication, immutable history, comparison, restoration and evidence links. It preserves the author's draft during conflicts and failures. It must support an eventual AI editor without requiring AI to operate today. Do not implement collaborative character-level editing, automatic merging, approval workflows, embeddings, rich block storage or discussion relocation in this increment.

Terminology: **article** is the stable identity; **revision** is a committed complete snapshot; **draft** is uncommitted editor state; **publication** is the atomic creation of a revision and advancement of the current pointer; **source** is a reference to evidence, not proof of correctness. A work-item title is metadata, not part of the versioned article body under Document 04. A historical revision shown under a renamed work item must not imply that the title itself is historical.

## 2. Requirements and status

| ID | Requirement | Status |
|---|---|---|
| AR-001 | Show the current article within its work item, including empty state | Confirmed |
| AR-002 | Authorized users may edit without changing discussion records | Confirmed |
| AR-003 | Every committed revision stores a complete immutable body and source set | Draft agreed direction |
| AR-004 | Record actor, time, parent, revision number and optional note | Draft |
| AR-005 | Provide paginated history and exact revision permalinks | Proposed |
| AR-006 | Compare two revisions of the same article | Draft |
| AR-007 | Restore by publishing a new revision, never moving pointer backward | Draft |
| AR-008 | Reject stale base revisions and preserve local work | Draft |
| AR-009 | Link exact evidence with stable identifiers independent of placement | Confirmed |
| AR-010 | Markdown storage and safe rendering | Draft |
| AR-011 | Explicit save; no per-keystroke committed revisions | Proposed |
| AR-012 | Restrict reading, publication, comparison, source lookup and restoration | Required security invariant |
| AR-013 | Recover ambiguous publication responses without duplicate revisions | Proposed refinement |
| AR-014 | AI provenance and proposal workflow | Deferred |
| AR-015 | Attachment citations and historical file versions | Subsequent increment |

## 3. Ownership and module boundaries

The Articles module owns article identity, revisions, current pointer, source associations, publication, restoration and comparison. Work Items owns titles, hierarchy and lifecycle. Messaging owns immutable message bodies and stable resolution. Curation owns markers and the user workflow for selecting evidence; it calls the article publication service rather than writing revisions itself. Security supplies capabilities and disclosure policy. Search indexes published content. Notifications consumes post-commit hints. No module may directly change the current pointer or insert source associations into an already published revision.

Suggested internal interfaces (TypeScript-style pseudocode, not finalized package paths):

```ts
interface ArticleService {
  getCurrent(ctx: ActorContext, articleId: UUID): Promise<ArticleView>;
  getRevision(ctx: ActorContext, revisionId: UUID): Promise<RevisionView>;
  listHistory(ctx: ActorContext, articleId: UUID, page: HistoryPage): Promise<HistoryResult>;
  publish(ctx: ActorContext, articleId: UUID, input: PublishInput): Promise<PublishResult>;
  restore(ctx: ActorContext, articleId: UUID, input: RestoreInput): Promise<PublishResult>;
  compare(ctx: ActorContext, articleId: UUID, from: UUID, to: UUID): Promise<Comparison>;
}
```

Keep HTTP handlers thin; runtime validation at the transport boundary does not replace service-level authorization and invariants. Repository methods accept the existing transaction handle. Never accidentally open a second transaction for source validation or audit insertion.

## 4. Persistence and invariants

Document 04 remains authoritative for physical DDL. The following mapping is intentionally not a replacement migration.

| Table | Relevant fields |
|---|---|
| `km.articles` | id, workspace_id, work_item_id, current_revision_id, created_by, created_at |
| `km.article_revisions` | id, workspace_id, article_id, revision_no, parent_revision_id, restored_from_revision_id, author_id, committed_at, body, format, change_note |
| `km.revision_sources` | id, workspace_id, revision_id, message_id, source_revision_id, note |
| `km.audit_events` | publication/restoration metadata per Document 04 |

The initial draft creates one article and an empty revision 1 together with the work item and its primary conversation in one transaction. The deferred current-pointer FK permits this insertion cycle. Do not create a second article on first edit. Revision 1 may be empty, has no parent, and records the creator. The current pointer is non-null. One primary article per work item is a proposed cardinality, not an irreversible product constraint.

```mermaid
erDiagram
    WORK_ITEMS ||--|| ARTICLES : owns
    ARTICLES ||--|{ ARTICLE_REVISIONS : contains
    ARTICLES ||--|| ARTICLE_REVISIONS : points_to_current
    ARTICLE_REVISIONS ||--o{ REVISION_SOURCES : cites
    MESSAGES ||--o{ REVISION_SOURCES : evidence
    ARTICLE_REVISIONS o|--o{ ARTICLE_REVISIONS : parent
```

The diagram is conceptual: the current relationship points to one of the article's own revisions, and a source row targets exactly one message or exact article revision. Composite workspace FKs enforce scope and article ownership; they do not enforce authorization. The parent unique index prevents multiple published children. The service ensures revision numbers increment by one, parent equals the previous current pointer, and current equals the latest published revision. No hard deletion or in-place revision editing in ordinary operations. A privileged database owner can still alter records; this is not cryptographic immutability.

Source sets are snapshots too. Every publication inserts its complete set, not a delta. No source rows may be appended after publication through normal application commands. Document 04's INSERT-only privileges alone cannot enforce sealing; use the single publication service and restrict direct database writers. If independent writers are required, introduce a database publication procedure and explicit sealing invariant before granting access.

## 5. Markdown content model

Store UTF-8 Markdown in `body` with `format='markdown'`. Use a documented CommonMark-compatible subset, optionally GFM tables, task lists and strikethrough after renderer tests. Raw HTML disabled. Do not store generated HTML as canonical content. Preserve indentation, blank lines, code fences and trailing spaces because they can be meaningful. Normalize CRLF to LF consistently on input and reject NUL. Do not trim the entire body or silently reformat it on every save. Empty string is valid. An empty article is not an error.

Proposed limits: 256 KiB UTF-8 body, 1 KiB change note, 500 source associations, 1 KiB source note, and a 2 MiB total JSON request cap (subject to actual encoding and proxy tests). Validate bytes rather than JavaScript UTF-16 length. Reject excess with actionable errors; never truncate. Bound parser nesting, rendered node count and comparison cost. These are operational safeguards, not a reason to split ordinary articles artificially.

Example article:

```markdown
## Current findings
The left chain becomes noisy when tensioner pressure is reduced.
[Field observation](/messages/018f0000-0000-7000-8000-000000000002)

## Working hypothesis
Cylinder friction or trapped pressure may explain the unchanged position.
This is not yet verified.

## Next actions
- Record actual cylinder pressure after venting and recharging.
- Inspect the guide mechanism for binding.
```

The example illustrates distinction between observation, inference and next action; no template is mandatory. Checkboxes in Markdown are not automatically structured tasks. Document 10 owns aggregate execution tracking. No automatic extraction should be represented as authoritative task state in MVP.

## 6. Evidence references

Use stable application routes such as `/messages/:id` and `/article-revisions/:id` (frontend routes, distinct from API paths). An article link to another article's current view is navigation, not an exact evidence citation. Evidence should point to a committed revision, not an evolving current pointer. Messages are immutable in the current baseline; if edits arrive later, legacy links must continue resolving to the original version (Document 05). A message move must not require rewriting Markdown or source rows.

The structured source list is independently queryable. It supports backlinks, curation, auditing and later AI retrieval. Inline Markdown provides readable placement near a claim. Proposed contract: recognized internal evidence links in parsed Markdown must have matching structured sources; additional structured sources without inline links are allowed and displayed as a revision-level bibliography. Ignore link-like text in code fences and inline code. Parse the Markdown AST rather than using regex alone. Do not interpret arbitrary external links as verified evidence. Canonicalize recognized UUID paths; reject malformed or unsupported evidence routes when explicitly inserted by the citation tool.

```ts
type SourceInput = {
  kind: 'message' | 'article_revision';
  id: string;
  note?: string | null;
};
```

One row per kind/id, matching Document 04 partial unique indexes. Reject duplicates rather than silently choosing one of conflicting notes. Notes are editorial annotations, not source content. Multiple inline links may reference the same row. The source list is a set; deterministic sorting by kind/id is sufficient. Do not promise user-defined bibliography ordering without adding a schema field. No claim-level offsets initially: Markdown offsets become unstable under edits. Future claim anchors should use revision-scoped identifiers, not character offsets into a mutable article.

On save validate target existence, workspace, actor access and publication disclosure policy. Reject self-reference to the revision being created. Referencing an older revision of the same article is valid. Do not recursively expand source graphs without visited sets and depth limits. A citation does not imply verification. Do not auto-copy full source messages into articles; the editor chooses the relevant summary. Source previews are fetched only after authorization and should not expose hidden author, title, snippet or placement metadata.

## 7. Authorization and disclosure

Capabilities should distinguish article read, publish, restore (may initially equal publish), and administrative lifecycle operations. Do not equate technician/supervisor job titles with permissions. Check active user, workspace membership, work-item lifecycle and policy on every route, including history, compare, backlinks, exports and source previews. UUIDs are not access tokens. Return neutral not-found/unavailable for inaccessible objects where existence itself is sensitive.

Document 04 proposes workspace-wide reading only if the owner confirms confidentiality requirements permit it. Under scoped ACLs, a user may read a source but not be allowed to republish its information to a broader audience. Hiding the source link alone is insufficient because the article body can disclose the same information. Proposed conservative policy: reject publication if the destination audience is not a subset of each cited source audience, unless a separately authorized declassification process exists. This does not prevent uncited manual copying; governance and user training remain necessary. If ACLs are dynamic, re-evaluate affected articles on permission changes or prevent changes that violate the policy until a review workflow exists. Document 11 must settle this before scoped access is enabled. Do not implement a misleading security guarantee based only on source IDs.

Historical content and change notes can also contain confidential information. A reader authorized for the current article is not automatically authorized for all past content if future ACL semantics differ. Define historical visibility explicitly before introducing per-revision permissions. Restore must revalidate all sources under current policy; historical authorization is not sufficient. Archived work items are read-only by proposed default, subject to Document 10/11. Exceptional legal redaction and retention remain open; ordinary restore does not erase sensitive history.

## 8. Publication transaction

The publication command receives base revision ID, complete body, complete source set and optional note. Server derives actor and time. Use Document 04 READ COMMITTED and lock order: user guard, workspace guard, work-item guard if needed, article row, dependent inserts. The workspace share guard serializes ordinary writes against lifecycle/permission changes using the prescribed exclusive guard for structural changes. Never upgrade locks mid-transaction.

```text
validate request shape and size; parse Markdown outside transaction
BEGIN
  acquire user and workspace guards
  recheck authorization and lifecycle
  lock article FOR UPDATE scoped by workspace
  resolve idempotency replay (if supported; see section 9)
  read current revision and source set
  if base != current: return conflict, rollback
  validate all evidence and disclosure policy
  if body and sources unchanged: return current, no new revision
  insert revision with revision_no = current + 1, parent = current
  insert complete source set
  update article current_revision_id
  append audit event
  persist idempotency result if supported
COMMIT
publish authorized event hint after commit
return committed result
```

No external AI, HTTP fetch, rendering or file upload while holding locks. Use bounded statement/lock timeouts. Roll back on any failure; never leave a revision without its source set or an audit record. On PostgreSQL deadlock/serialization errors retry the whole transaction only if safe, bounded and using the same command identity. A stale base is a product conflict, not a transient database error. A no-op save with a changed note alone returns current; do not create a content revision just to annotate history. If annotation history is needed, implement a distinct feature. Restore of a different historical revision is an explicit operation and may create a new revision even if content happens to match; restoring the current revision itself is a no-op.

Representative SQL fragments (parameters and guards omitted for readability; not executable standalone):

```sql
SELECT current_revision_id FROM km.articles
WHERE workspace_id = $1 AND id = $2 FOR UPDATE;

SELECT revision_no, body FROM km.article_revisions
WHERE workspace_id = $1 AND article_id = $2 AND id = $3;

UPDATE km.articles SET current_revision_id = $3
WHERE workspace_id = $1 AND id = $2 AND current_revision_id = $4;
```

Assert exactly one updated row. The explicit compare predicate is defense in depth alongside the lock. Use parameterized queries. The revision insert and audit schema must follow Document 04. Test the deferred FK at actual commit, not merely at insert.

## 9. Ambiguous commits and idempotency

Document 04 specifies message idempotency but does not include an article command table. A lost response after a successful article commit can otherwise appear as a stale-base conflict. This is a proposed schema refinement, not an existing table. Prefer durable command receipts for publish and restore. A client generates a UUID per explicit save intent and reuses it for identical retries. A changed draft or base revision is a new intent. Scope key by workspace, article, actor and command UUID. Store operation type, canonical request digest, result revision and creation time in the same transaction. Check replay before stale-base validation but after current authorization. Same key/different digest is a conflict. Replay returns the original result even if a later revision is current; response should distinguish result from current pointer.

Illustrative addition, to be reconciled with migration conventions:

```sql
CREATE TABLE km.article_command_receipts (
  workspace_id uuid NOT NULL,
  article_id uuid NOT NULL,
  actor_id uuid NOT NULL,
  command_id uuid NOT NULL,
  operation text NOT NULL CHECK (operation IN ('publish','restore')),
  request_digest bytea NOT NULL CHECK (octet_length(request_digest)=32),
  result_revision_id uuid NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (workspace_id,article_id,actor_id,command_id),
  FOREIGN KEY (workspace_id,article_id,result_revision_id)
    REFERENCES km.article_revisions(workspace_id,article_id,id),
  FOREIGN KEY (workspace_id,actor_id)
    REFERENCES km.workspace_members(workspace_id,user_id)
);
```

Use a versioned canonical encoding and SHA-256 over operation, base, normalized body, normalized note and sorted source set, or restore target and note. Include null/empty semantics explicitly. No-op commands also need receipts if exact replay is promised. Serialize on article row; unique receipt key is final arbiter. Do not treat unrelated uniqueness failures as replay. Retention policy for receipts must be documented; indefinite retention is simplest for initial low volume. If this refinement is not approved, explicitly implement ambiguous-result reconciliation by refetching current/history and asking the user to verify; do not claim exactly-once publication. Never automatically resubmit with a new base after a network error.

## 10. API contract

Use same-origin JSON REST `/api/v1`, session and CSRF conventions from Document 03/11. UUID strings, UTC ISO timestamps, decimal strings for bigint revision numbers. The examples are illustrative contracts; generate runtime schemas and tests before implementation.

| Method and path | Purpose |
|---|---|
| GET `/api/v1/articles/:id` | Current snapshot and capabilities |
| POST `/api/v1/articles/:id/revisions` | Publish against base |
| GET `/api/v1/articles/:id/revisions?before=...&limit=...` | History metadata |
| GET `/api/v1/article-revisions/:id` | Exact snapshot and sources |
| GET `/api/v1/articles/:id/compare?from=...&to=...` | Bounded comparison |
| POST `/api/v1/articles/:id/restore` | Publish historical snapshot as new revision |

Publish request (commandId conditional on section 9 approval):

```json
{
  "commandId": "018f0000-0000-7000-8000-000000000010",
  "baseRevisionId": "018f0000-0000-7000-8000-000000000001",
  "bodyMarkdown": "## Findings\nPressure measured at 3.5 bar.",
  "changeNote": "Added field measurement",
  "sources": [{"kind":"message","id":"018f0000-0000-7000-8000-000000000002"}]
}
```

Response 201 for newly committed revision; 200 for no-op or replay:

```json
{
  "outcome": "created",
  "revision": {
    "id": "018f0000-0000-7000-8000-000000000011",
    "revisionNo": "2",
    "parentRevisionId": "018f0000-0000-7000-8000-000000000001",
    "restoredFromRevisionId": null,
    "committedAt": "2026-12-18T12:00:00Z"
  },
  "currentRevisionId": "018f0000-0000-7000-8000-000000000011"
}
```

Return canonical body and sources in full revision reads; save response can remain compact. Actor metadata must respect identity visibility policy. Current GET returns articleId, workItemId, revision, sources and capabilities; history returns metadata only, not every body. Historical GET clearly identifies whether revision is current at read time. A current read must obtain pointer and body consistently (single joined query or appropriate snapshot), and sources by that immutable revision ID. Avoid fetching the pointer twice and mixing different snapshots.

Restore request: commandId, baseRevisionId, targetRevisionId, optional changeNote. Server loads target body and sources; client cannot override them through restore. If edits are desired, use ordinary publish. Reject target belonging to another article. Return same result envelope as publication.

| HTTP | Code | Client behavior |
|---|---|---|
| 400 | INVALID_REQUEST | Show validation errors |
| 401 | AUTH_REQUIRED | Preserve draft, reauthenticate |
| 403/404 | FORBIDDEN / NOT_FOUND | Neutral unavailable where appropriate |
| 409 | ARTICLE_REVISION_CONFLICT | Preserve draft; fetch current and compare |
| 409 | COMMAND_ID_REUSED | Do not retry changed payload with same key |
| 409 | WORK_ITEM_ARCHIVED | Keep draft; explain read-only state |
| 413 | CONTENT_TOO_LARGE | Reduce content; no truncation |
| 422 | INVALID_SOURCE | Correct unavailable/malformed sources without leaking metadata |
| 422 | SOURCE_DISCLOSURE_DENIED | Review publication audience |
| 429 | REQUEST_LIMITED | Respect retry policy; infrastructure protection only |
| 503 | TEMPORARILY_UNAVAILABLE | Preserve draft; bounded retry of same intent |

Use existing shared error envelope conventions; include machine-readable code, safe message and request correlation ID. Conflict may include currentRevisionId and currentRevisionNo only after authorization. Never include source bodies in error details. A 429 for infrastructure abuse protection is distinct from deferred AI expert-notification rate limiting.

## 11. History, pagination and comparison

History order is descending revision_no, not timestamps (transaction timestamps may tie). Use keyset pagination, default 30 and max 100 proposed. Cursor contains article scope and last revision number; validate against route and authorization. New publications do not disturb older-page traversal. Return next cursor only if more rows exist. The unique index on workspace/article/revision_no supports reverse scans. Do not use OFFSET for deep history.

Compare any two authorized revisions of the same article. Compute line-level diff on demand using a maintained bounded library (Myers-style or equivalent); optionally highlight word changes within changed lines. Preserve whitespace and final newline semantics. Show direction explicitly (old to new), revision metadata, body changes, added/removed sources and changed source notes. A note-only change is distinct from a body change. Never compare rendered HTML as canonical text. Treat Markdown in diff output as escaped text. Bound total bytes, line count, runtime and output; if too expensive, return a clear fallback to side-by-side snapshots rather than blocking Node's event loop. Use worker threads if profiling requires. No persistent diff table. Cache immutable comparisons only with authorization on every access; avoid shared public caches.

## 12. Editor and conflict workflow

Default editor: plain Markdown textarea or lightweight Markdown editor with preview, toolbar for common formatting and source insertion. No specific editor library is selected. Mobile must support reading and basic editing without forcing a split-pane layout. Preserve discussion scroll position when expanding article. Clearly label current versus historical view; historical content is read-only with explicit compare/restore actions. Show last committed author/time, not an ambiguous autosave indicator.

```mermaid
stateDiagram-v2
    [*] --> Clean
    Clean --> Dirty: edit
    Dirty --> Saving: explicit save
    Saving --> Clean: committed or no-op
    Saving --> Conflict: stale base
    Saving --> Uncertain: response lost
    Saving --> Dirty: validation or retryable failure
    Uncertain --> Saving: retry same command
    Conflict --> Dirty: reconcile against new base
    Dirty --> Clean: explicit discard
```

Maintain base snapshot, local draft body, local sources, change note and pending command separately from server query cache. When remote revision arrives, refresh clean editor; dirty editor retains base and draft, displays newer-revision notice. Do not overwrite draft on refetch, reconnect, conflict or session expiry. Disable duplicate save while in flight or serialize intents. If editing during save is allowed, snapshot the submitted payload and preserve subsequent edits; simplest MVP disables editor changes briefly during request, with bounded timeout.

Conflict UI shows base, current and local draft, including source changes. User manually reconciles and explicitly adopts current revision as new base. No force-overwrite endpoint. Copy/download local draft should remain available after access revocation without exposing newly fetched restricted content; local persistence policy must account for shared devices. In-memory drafts are the proposed minimum; warn before navigation/reload with unsaved changes. Persistent IndexedDB drafts are optional later or pilot requirement, with account/workspace scoping, expiry and logout cleanup. Browser storage is not a secure vault and may be evicted. Explicitly communicate that MVP drafts can be lost on browser crash. Do not label local draft persistence as server publication.

## 13. Restoration

Restore is a new publication, not a rollback of database history. Example: revisions 1, 2, 3 exist; restore revision 1 creates revision 4 with parent 3 and restored_from_revision_id 1. Revision 4 contains the body and complete source set of revision 1, with new actor/time and optional reason. Validate current base and sources. Keep revision 2 and 3 accessible. Show preview and confirmation because restoring may discard current conclusions from the current view, though history remains. No implicit restoration when viewing old content. If a source is no longer publishable, reject exact restoration and offer manual publication of an appropriately revised draft instead. Never silently remove sources from a purported exact restore.

## 14. Rendering and security

Render Markdown using a maintained parser, raw HTML disabled and an allowlist sanitizer as defense in depth. Allow only safe URL schemes and validated internal paths; reject javascript, unsafe data URLs and obfuscated variants. Do not use unsanitized innerHTML. Disable remote images initially or require explicit privacy policy: remote resources can track readers and leak IP/referrer. Do not server-fetch URLs for previews (SSRF risk). Future attachments use authorized storage endpoints, not arbitrary local paths. Use safe link attributes for external navigation. Apply Content Security Policy and standard session/CSRF protections. Code blocks render as text, never execute. Mermaid or other diagram rendering is optional and requires separate security review. Bound rendering complexity and test malicious Markdown, nested links, encoded schemes and SVG payloads. Historical content is equally untrusted. Exports must not bypass access checks or embed restricted sources automatically.

## 15. Synchronization and search

After commit emit an `article.revision_published` hint with article ID, work-item ID, revision ID and decimal revision number to authorized subscribers; exact event naming is proposed for Document 14. Do not include body or source text in broadcast. No event before commit. Events may be lost, duplicated or reordered. Clients compare revision numbers as BigInt or decimal-safe values, invalidate current query and refetch on reconnect, focus and periodic reconciliation. Never replace a dirty draft. If server crashes after commit before event, HTTP current read recovers state. No durable outbox required for hints alone; durable notifications later need stronger guarantees. Recheck subscriptions on access changes.

Search current article bodies by default; history search is separate and explicitly labeled. Document 04 GIN index on revision body can support search, but filter by current pointer and authorization before returning snippets/counts. Measure query plans; a current-only projection may be justified later if historical index size becomes costly. Do not expose old conclusions as current. Search and AI consumers should distinguish curated findings, raw evidence and superseded revisions. No vector index in core. Update any asynchronous projection idempotently using revision ID; do not let older jobs overwrite newer projection state.

## 16. Future extension compatibility

AI proposals should be separate from the linear published chain. Store base revision, proposed body/source set, model/provider provenance, input evidence references, generation time and review outcome in a future proposal entity. Human approval must preserve AI authorship/provenance and approving actor separately; current author_id references a workspace member and is not sufficient for AI actors. Do not impersonate a human or invent a synthetic member without a reviewed migration. AI must obey source access and publication disclosure policy, and stale proposals must be reconciled before approval. Direct AI publication versus review remains open. AI provider calls occur outside transactions.

Attachment citations require typed FK extension and immutable file identity/version semantics; replacing bytes in place breaks evidence. Discussion migration changes message placement, not article source IDs. Cross-workspace migration is not assumed. Future rich block editor can retain Markdown as canonical if round-trip fidelity is demonstrated; otherwise requires explicit format migration and preservation of historical rendering. Do not silently rewrite historical bodies when upgrading parser versions. If exact historical visual fidelity becomes required, record renderer version or archived render artifacts separately.

## 17. Performance and operations

Full snapshots are preferred because retrieval and restoration are direct, and text volume is modest compared with media. Illustrative scenario: 1,000 articles, 24 revisions/year each, average 12 KiB body = approximately 281 MiB raw body/year, excluding rows, sources, indexes, WAL, compression and backups. At 100 KiB average the same scenario is about 2.29 GiB/year. These are estimates, not measured capacity. Do not introduce delta storage, deduplication or partitioning without actual evidence. Monitor revision count, body bytes, source count, save latency, lock waits, conflicts, no-op/replay rates, comparison timeouts and search lag. Avoid raw article content and unbounded IDs in metrics/logs. Backups must include all revisions and sources; test restoration of pointer and history together. No automatic pruning of historical revisions without retention policy.

Suggested repository placement follows Document 03 module conventions: article domain types and policies, application commands/queries, PostgreSQL repository, HTTP schemas/routes, Markdown renderer, frontend editor/history/compare components, and integration tests. Keep shared transport schemas separate from database entities. Use PostgreSQL integration tests rather than mocking locking semantics. Test against the selected supported PostgreSQL version and actual runtime role grants.

## 18. Acceptance and failure-injection tests

| ID | Scenario | Expected result |
|---|---|---|
| AT-01 | Create work item | Empty revision 1 and valid current pointer atomically created |
| AT-02 | Publish body and sources | New immutable revision and complete source set |
| AT-03 | Two concurrent saves on same base | Exactly one new revision; other gets conflict |
| AT-04 | Save identical body and sources | No new revision |
| AT-05 | Change source only | New revision, old source set unchanged |
| AT-06 | Note-only save | No revision under proposed policy |
| AT-07 | Fail after revision insert | Entire transaction rolled back |
| AT-08 | Fail during source insert | No partial publication |
| AT-09 | Fail audit insertion | No pointer advancement |
| AT-10 | Lost response after commit | Same command replay returns original result if receipts enabled |
| AT-11 | Reuse command with different payload | Rejected |
| AT-12 | Restore revision 1 after revision 3 | Revision 4 parent 3, restored-from 1 |
| AT-13 | Restore stale base | Conflict; no new revision |
| AT-14 | Restore foreign article revision | Rejected |
| AT-15 | Restore now-inaccessible source | Rejected without metadata leak |
| AT-16 | Cross-workspace source | Rejected by service and FK |
| AT-17 | Broader audience publication | Rejected under scoped disclosure policy |
| AT-18 | Permission revocation racing save | Guard protocol gives consistent ordering |
| AT-19 | Archive racing save | No write after archive wins guard |
| AT-20 | History pagination during new saves | No duplicate or skipped older rows |
| AT-21 | Compare whitespace and source changes | Correct escaped diff |
| AT-22 | Oversized or adversarial diff | Bounded fallback |
| AT-23 | Malicious Markdown and URLs | No execution or unsafe navigation |
| AT-24 | Dirty editor receives event | Local draft preserved |
| AT-25 | Lost/reordered event | Current recovered by HTTP |
| AT-26 | Historical link after message move fixture | Stable source resolution |
| AT-27 | Direct runtime UPDATE historical body | Denied by grants |
| AT-28 | Attempt append source to published revision via service | Rejected |
| AT-29 | Backup and restore | All pointers, revisions and sources intact |
| AT-30 | Search superseded finding | Not presented as current |
| AT-31 | Empty article and mobile navigation | Discussion remains usable |
| AT-32 | Session expiry during edit | Draft preserved, no unauthorized save |

Tests AT-10/11 depend on receipt refinement; AT-17 depends on scoped ACL policy; AT-26 is a design fixture until migration exists. Include unit tests for normalization, source canonicalization, request digest and diff formatting; integration tests with independent database connections and barriers for races; browser tests for conflict, mobile navigation and safe rendering. Do not mark tests passed merely because they are specified.

## 19. Implementation sequence and traceability

1. Implement current and exact revision reads with authorization and empty-state behavior.
2. Implement publication transaction, complete source sets and audit; add concurrency tests.
3. Implement source insertion/validation and stable message resolution integration with Document 05.
4. Implement editor, explicit save, dirty-state handling and conflict reconciliation.
5. Implement history pagination, comparison and restoration.
6. Implement post-commit hints, search integration and operational metrics.
7. Validate backup/restore, security, mobile UX and failure injection before pilot.

| Product requirement (01) | Subsystem requirements | Verification |
|---|---|---|
| ART-001/002 | AR-001/002 | AT-01/02/31 |
| ART-003/004 | AR-003/004 | AT-02/05/07/27 |
| ART-005/006 | AR-005/006/007 | AT-12/20/21 |
| ART-007 | AR-008/013 | AT-03/10/24 |
| ART-008 | AR-009/012/015 | AT-15/16/26 |
| ART-009 | AR-010/011 | AT-23/31 |
| ART-010 | AR-014 | Future proposal and provenance tests |

## 20. Decisions requiring review

| ADR | Recommended position | Status |
|---|---|---|
| ADR-06-01 | Full immutable snapshots | Draft agreed direction |
| ADR-06-02 | Markdown canonical content | Draft |
| ADR-06-03 | One eager primary article, work-item title separate | Proposed in 04 |
| ADR-06-04 | Explicit save, no automatic published revisions | Proposed |
| ADR-06-05 | Optional change note; note-only no-op | Proposed |
| ADR-06-06 | Typed source set plus inline stable links | Proposed refinement |
| ADR-06-07 | Durable article command receipts | New proposal requiring schema review |
| ADR-06-08 | In-memory drafts initially | Proposed; pilot risk |
| ADR-06-09 | Audience-subset disclosure rule for scoped ACLs | Proposed; policy unresolved |
| ADR-06-10 | Bounded on-demand diff | Proposed |
| ADR-06-11 | Restore as new revision | Draft agreed direction |
| ADR-06-12 | AI proposals separate from published chain | Deferred proposal |
| ADR-06-13 | Historical retention/redaction | Open |

No framework/editor dependency has been selected beyond the draft stack in Document 03. No SQL, API, renderer, browser or performance tests have been executed. This document uses the existing Documents 01–05 and explicitly introduces the receipt-table refinement rather than assuming it exists. The exact limits, route details, source-link convention, disclosure policy and local draft behavior require review. The next document is 07 — Knowledge Curation Subsystem, which will specify message markers, promotion workflow and evidence selection without conflating curation with publication.
