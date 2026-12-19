# 07 — Knowledge Curation Subsystem

**Project:** Self-hosted knowledge management and project collaboration system  
**Status:** Draft implementation specification  
**Dependencies:** 01 Product Requirements; 02 Information Architecture; 03 Technical Architecture; 04 Database Architecture; 05 Messaging; 06 Articles and Revisions  
**Related:** 08 Frontend; 09 Search; 10 Execution Tracking; 11 Security; 12 Attachments; 13 Discussion Migration; 14 Synchronization; 15 AI; 17 Testing; 19 ADRs

## 1. Purpose and boundaries

Curation converts the accumulated evidence of daily work into a concise, maintainable representation of current organizational understanding. It is not a second messaging system, a mandatory reporting process, or a mechanism for rewriting history. A technician can post an observation and leave immediately. A supervisor can later locate that observation, combine it with other evidence, and update the relevant article. The article is the convenient entry point; the discussion remains the underlying record.

The system must remain useful without AI. Manual selection, marking, editing, publication and source navigation constitute the MVP-core. AI suggestions, automatic summarization, expert routing, automatic classification, discussion migration and formal approval queues are deferred. Do not introduce a separate knowledge graph, claim database or workflow engine for this subsystem.

A marker is a shared organizational signal attached to a message. A selection is temporary editor state. A citation is a stable link to evidence. A source association is a structured relationship between a committed article revision and evidence. Promotion is an editorial workflow that produces a new article revision; it is not a mutation of the message. Verification is a human judgment, not an automatic consequence of any of these operations.

## 2. Requirements and traceability

| ID | Requirement | Status |
|---|---|---|
| KC-001 | Ordinary posting requires no curation metadata | Confirmed; CUR-001 context, DM-002 |
| KC-002 | Authorized users can mark and unmark messages without modifying them | Draft MVP; CUR-001 |
| KC-003 | Select multiple messages and cite them in an article draft | Proposed UX; CUR-002/004 |
| KC-004 | Publish synthesized findings with exact evidence references | Confirmed; CUR-002/004 |
| KC-005 | Navigate from an article citation to the original message or exact revision | Confirmed; CUR-003 |
| KC-006 | Preserve contradictory and superseded evidence | Confirmed; CUR-005 |
| KC-007 | Permit direct citation without requiring a marker | Draft domain decision; DM section 8 |
| KC-008 | Provide a filtered shared review view | Proposed MVP refinement |
| KC-009 | Prevent source disclosure across unauthorized audiences | Required security invariant |
| KC-010 | Preserve references after future discussion relocation | Confirmed architectural constraint |
| KC-011 | Suggest curation and relationships using AI | Deferred; CUR-006 |
| KC-012 | Support media evidence and transcript citations | Subsequent increment |

Success means another employee can understand the current situation and inspect its evidence without reading every message. The number of marked messages or article edits is not a useful success metric by itself.

## 3. User responsibilities and interaction model

Technicians primarily post observations, questions, photographs or other evidence when those media capabilities become available. They may mark important messages or curate if authorized, but neither is a condition of posting. Supervisors investigate, select evidence, distinguish observation from inference, resolve contradictions where possible, and publish useful article updates. Office staff may perform the same curation work. Administrators manage capabilities, not technical truth.

Do not implement mandatory forms, per-message categories, a required review status, or compulsory assignment of a curator. Job titles are not permission roles. Document 11 must define the mapping from capabilities to users. A technician who knows the relevant machine may be the best person to update its article.

The article should be easy to read on arrival, while the latest discussion must remain immediately accessible. The user must not scroll through a long article merely to send a message. A curation action should be available from the message context menu and from a desktop multi-selection mode. No permanent toolbar of administrative controls is needed in the ordinary chat composer.

## 4. Domain model and ownership

```mermaid
flowchart TD
    M[Immutable message] --> K[Shared marker: optional]
    M --> S[Temporary evidence selection]
    K --> S
    R[Exact historical article revision] --> S
    S --> D[Local article draft]
    D --> P[Article publication service]
    P --> N[New immutable article revision]
    N --> E[Complete structured source set]
    E --> M
    E --> R
```

Messaging owns message content, identity, placement and context resolution. Curation owns marker commands, marker queries, and the selection-to-editor workflow. Articles owns draft publication, revision identity, source associations, comparison and restoration. Search owns discovery indexes. Work Items owns hierarchy and relationships. Security owns authorization and disclosure policy. Notifications owns synchronization hints. Curation must not bypass the article publication service to write revision rows or advance current pointers.

The source association belongs to a revision, not to the mutable article identity. This distinction allows historical conclusions to retain the exact evidence they cited. A message can be cited by many revisions and many articles. A message may be marked without being cited, cited without being marked, or cited after its marker is removed. None of these states implies verification.

## 5. Shared markers

Document 04 defines `message_markers` with workspace_id, message_id, kind, marked_by, marked_at and a primary key on (workspace_id, message_id, kind). The existing vocabulary is `important` and `review`.

| Kind | Proposed meaning | Lifecycle |
|---|---|---|
| important | Useful evidence or noteworthy discussion | Remains until deliberately removed |
| review | A curator should inspect this message | Removed explicitly after review or when no longer useful |

Both markers can coexist. Markers are shared, not private bookmarks. The first successful mark records its actor and time; subsequent identical marks do not overwrite attribution. A later removal followed by a new mark records a new actor and time. Do not use these fields as evidence of who first discovered a technical problem.

A review marker does not create a task, assign responsibility, set a due date or guarantee action. Do not introduce a separate workflow state machine. The review list is simply a filtered view of currently marked messages. Removing a review marker means no further review is requested by that action; it does not mean the problem is solved. Execution tracking belongs to Document 10.

Use explicit set/remove operations, never a server-side toggle: retrying a toggle after a lost response could undo the intended action. The initial proposal is last committed explicit operation wins for concurrent mark/remove commands. This is acceptable for low-stakes shared markers but does not provide exactly-once command execution. A delayed retry can override another user's intervening action; reconcile current state before retrying an ambiguous removal or addition. If this becomes problematic, add conditional versions or command receipts in a later reviewed migration.

## 6. Persistence and transaction protocol

Reuse Document 04's existing tables: `messages`, `message_markers`, `articles`, `article_revisions`, `revision_sources`, `audit_events`, `work_item_relationships` and `tags`. No new mandatory table is proposed for MVP-core. Temporary selection and unsaved drafts are client state. No persistent promotion entity is required: the published revision and its source set represent the durable outcome.

Suggested marker write algorithm (pseudocode, not a replacement for Document 04):

```text
validate kind and message UUID
BEGIN
  acquire actor user share guard
  acquire workspace share guard
  resolve message and current work item within workspace
  recheck active membership, marker capability, and lifecycle
  if set:
    INSERT marker ON CONFLICT (workspace_id,message_id,kind) DO NOTHING
  if remove:
    DELETE marker WHERE workspace_id/message_id/kind match
  if a row changed:
    append audit event with actor, action, message ID and kind
COMMIT
publish best-effort marker change hint only after commit
return current command result
```

Follow the global lock order in Document 04. Future migration must serialize placement changes against authorization checks; use the exclusive workspace guard or an explicitly reviewed equivalent. Never upgrade a shared guard in the middle of a transaction. Keep external calls outside transactions. Audit insertion must be atomic with the marker mutation. No-op commands should not produce duplicate audit events. Grant runtime INSERT and DELETE on markers only as needed; do not broaden message UPDATE privileges.

Example insert:

```sql
INSERT INTO message_markers
  (workspace_id, message_id, kind, marked_by)
VALUES ($1, $2, $3, $4)
ON CONFLICT (workspace_id, message_id, kind) DO NOTHING
RETURNING message_id, kind, marked_by, marked_at;
```

The application must perform authorization before this statement. SQL parameters are bound, not interpolated. If no row is returned, read the existing state as needed; another transaction may have removed it by then, so avoid promising that the response is the global latest state. Clients reconcile after hints and reconnects.

For a workspace-wide review queue, consider the following optional index after measuring query plans:

```sql
CREATE INDEX message_markers_review_order
ON message_markers (workspace_id, kind, marked_at DESC, message_id DESC);
```

This is an explicit proposed refinement to Document 04, not a required preexisting index. For per-conversation queries, join messages using workspace and message ID and use the existing conversation sequence index where appropriate. Do not duplicate conversation_id in markers merely for convenience; migration would then require maintaining two placement records.

## 7. API contracts

Use the common REST conventions in Documents 03–06. All routes require authentication, workspace resolution and object authorization. Exact route names below are proposals. The stable message UI route must not be confused with the API route.

| Method and route | Operation |
|---|---|
| PUT `/api/v1/messages/:id/markers/:kind` | Explicitly set shared marker |
| DELETE `/api/v1/messages/:id/markers/:kind` | Explicitly remove shared marker |
| GET `/api/v1/conversations/:id/markers?kind=review&before=...&limit=...` | List marked messages in discussion |
| GET `/api/v1/curation/markers?kind=review&before=...&limit=...` | Optional workspace review view |
| GET `/api/v1/messages/:id` | Existing canonical evidence resolution |
| GET `/api/v1/messages/:id/context` | Existing bounded discussion context |
| GET `/api/v1/article-revisions/:id` | Existing exact article evidence resolution |
| POST `/api/v1/articles/:id/revisions` | Existing publication command; no separate promote endpoint |

A marker PUT can return 200 with the existing or newly created marker; DELETE can return 204 whether or not the marker existed, provided the message is accessible and the operation authorized. Unknown marker kinds return 400. Inaccessible objects return neutral 404 where existence is sensitive; use 403 for known visible objects when the actor lacks mutation capability, consistent with Document 11. Archived work items are read-only by proposed default. Use existing shared error envelope and request correlation ID.

Example marker response (illustrative IDs):

```json
{
  "messageId": "018f0000-0000-7000-8000-000000000002",
  "kind": "review",
  "markedBy": "018f0000-0000-7000-8000-000000000003",
  "markedAt": "2026-12-18T09:30:00Z"
}
```

Review lists return authorized message DTOs or bounded previews with marker metadata, current placement, and next cursor. Do not return entire discussions. Use a deterministic keyset cursor based on marked_at and message_id for a single kind. Default 50 and maximum 100 are proposed, subject to mobile testing. Cursors must bind workspace, filter and sort semantics, and must not authorize access. Use timestamp precision preserved by the database/driver rather than truncating to JavaScript milliseconds. A changing review list is not a snapshot: entries may disappear or reappear between pages. Refresh the first page on demand and deduplicate by message ID and kind.

Do not expose a count of hidden messages, a restricted conversation title, or a source snippet before authorization. Filter at the query level before applying page limits. Do not accept arbitrary client SQL filters or arbitrary source target types.

## 8. Selection and promotion workflow

1. User opens a discussion and selects one or more messages, either from history, search, or the review view.
2. The UI shows the number selected and offers clear selection, inspect context, and add to article draft.
3. Default destination is the current work item's primary article. Other destinations are permitted only under approved disclosure policy; same-work-item promotion is the safest initial vertical slice.
4. Load the current article snapshot and its complete source set, or reuse an already open draft without replacing it.
5. Add selected evidence to the local draft source set, deduplicating by kind and ID. Preserve existing source notes. Provide an explicit insert-citation action at the cursor. Do not automatically paste every message body.
6. The curator writes or revises prose, distinguishing observations, interpretations, conclusions and unresolved questions as appropriate.
7. The editor previews the article and source changes. The user explicitly saves using Document 06's publication command.
8. The server validates base revision, evidence existence, access, disclosure policy and complete source set in the publication transaction.
9. On success, show the new revision and its citations. Offer to remove selected review markers as a separate optional operation. Never remove markers on draft creation or failed save.

A selection is a convenience, not an authorization grant. Selected sources must be revalidated at publication. If a message becomes inaccessible, show a neutral unavailable state and allow the curator to remove it or cancel. Preserve the remainder of the draft. Do not silently drop sources to make publication succeed.

If an article is empty, initialize a local empty draft using the existing initial-revision semantics. Do not create a published revision merely by opening the editor. If the work item has no article identity due to a legacy/import condition, use the approved article initialization service, not an ad hoc curation insert.

Selection state should be keyed by workspace and message ID, not array position or conversation sequence. Virtualized history must not lose selection when rows leave the viewport. Clear or explicitly confirm selection when changing workspace or destination. Do not automatically carry a restricted selection into another customer's work item.

## 9. Evidence references and article anchors

Document 06 defines Markdown as canonical content and a complete structured source set per revision. Use `SourceInput` with kind `message` or `article_revision`, ID and optional note. A message source identifies the immutable original message under the current baseline. An article source identifies an exact committed revision, not its current pointer.

Example:

```markdown
## Current findings
The left chain was reported noisy at 1.5 bar, while both sides
were reported normal at 3.5 bar. [Field report](/messages/018f0000-0000-7000-8000-000000000002)

## Interpretation
The observations do not establish the minimum safe operating pressure.
The regulator's relieving behavior and cylinder pressure still need verification.

## Outstanding work
- Verify actual cylinder pressure and inspect the tensioner mechanism.
```

This is illustrative editorial content, not an engineering recommendation or verified test result. The source UUID is fictional. The source list must include the message ID used in the inline link. One source association may support multiple inline links; it need not be duplicated for each paragraph. Additional revision-level sources without inline links are allowed by Document 06, and should be visible in a source panel.

There is a minor route inconsistency in earlier documents: Document 05 suggests `/m/:id` for the UI permalink while Document 06 illustrates `/messages/:id`. Proposed resolution: use `/messages/:id` as canonical for new Markdown citations and accept `/m/:id` as an authorized alias. Document 08 must finalize this choice; both should resolve by stable message ID, not by conversation placement. The API remains `/api/v1/messages/:id`.

Recognize internal evidence links through the Markdown AST, not regex alone. Ignore code spans and fences. Validate recognized paths and canonical UUIDs. An external URL is a normal link, not a verified source association. Avoid arbitrary HTML anchors or mutable character offsets as the durable reference mechanism. For MVP, the inline link itself locates the relevant paragraph; stable claim-level anchors and reverse links to a specific paragraph are deferred. A heading slug may be convenient navigation but is not a durable citation across revisions.

Source notes are editorial context, not alterations of the evidence. Do not claim that a structured association proves a particular sentence is supported. The editor must decide where to cite and whether the cited content actually supports the claim. A message link should open the original text and bounded neighboring context, including author and timestamp, subject to authorization.

## 10. Publication and concurrent curation

Promotion reuses the article publication service. Do not create a second revision writer. Example request:

```json
{
  "commandId": "018f0000-0000-7000-8000-000000000010",
  "baseRevisionId": "018f0000-0000-7000-8000-000000000001",
  "bodyMarkdown": "## Findings\nObservation recorded. [Source](/messages/018f0000-0000-7000-8000-000000000002)",
  "changeNote": "Consolidated field observation",
  "sources": [
    {"kind":"message","id":"018f0000-0000-7000-8000-000000000002"}
  ]
}
```

The example assumes the complete source set contains one source. Existing sources must be carried forward when still applicable; this is not an append-only source delta. The commandId field depends on approval of Document 06's publication receipts refinement. Reuse the same command ID and payload for a retry if receipts are implemented. Never generate a new command ID or adopt a newer base automatically after an ambiguous commit.

When two curators edit the same article, the first successful publication advances its current revision. The second receives a conflict and retains local body, source set, base and change note. Show current and local versions, including added/removed sources. Allow manual reconciliation against the new base. No silent last-write-wins behavior for article content. A marker mutation is independent and does not cause an article conflict.

Removing a citation from the current article creates a new revision with the revised source set. Earlier revisions retain their sources. Restoring an older revision uses the exact restoration operation from Document 06 and revalidates its sources. Do not add a source to a published revision without creating a new revision. Do not make review marker removal part of the publication transaction in MVP: a successful article save must not fail merely because another curator removed a marker concurrently.

## 11. Review views and backlinks

Provide a discussion-level filter for `important` and `review` messages. A workspace-level review list is a proposed convenience for staff, not a mandatory ticket inbox. It should support filtering by work item and marker kind, with stable navigation back to context. Avoid requiring staff to reach inbox zero; useful messages may remain marked indefinitely.

A source backlink answers: which accessible current articles cite this message? A historical backlink answers: which accessible revisions have cited it? These are different queries. Prefer current backlinks by default; historical backlinks are optional and paginated. Use Document 04's reverse source indexes. Illustrative query before authorization filtering:

```sql
SELECT a.id AS article_id, r.id AS revision_id
FROM revision_sources s
JOIN article_revisions r
  ON r.workspace_id = s.workspace_id AND r.id = s.revision_id
JOIN articles a
  ON a.workspace_id = r.workspace_id AND a.id = r.article_id
WHERE s.workspace_id = $1 AND s.message_id = $2
  AND a.current_revision_id = r.id;
```

The actual service must apply article visibility and lifecycle policy before returning rows, counts or snippets. The reverse association is not proof of review or correctness. If a message is cited only by an old revision, do not label it as currently incorporated. If the user cannot read the citing article, do not reveal that it exists. Avoid recursively traversing source graphs without bounded depth and a visited set. Historical revisions may cite earlier revisions of the same article; this is legitimate and not a reason to flatten provenance.

## 12. Editorial conventions and contradictory evidence

Curation should improve usability without falsely increasing certainty. Recommended optional article sections are current findings, decisions, working hypotheses, unresolved questions, blockers and next actions. No template is mandatory; a small work item may need only a few sentences.

Distinguish direct observation from inference. Include operating conditions, units, dates and relevant machine configuration when they affect interpretation. Preserve uncertainty and competing explanations. A conclusion that later proves incorrect should be corrected in a new article revision, not erased from history. A technician's original observation should not be modified to fit the current conclusion.

Example workflow: one technician reports a motor drawing excessive current; another later identifies that the current was measured during acceleration. The curator cites both observations and updates the article to state that steady-state overload has not been established. The first message remains accessible. The review marker may be cleared after inspection even if the underlying investigation remains open.

A decision may be valid only for a particular customer or machine. Do not automatically generalize it into company-wide guidance. Cross-project reuse should preserve the original context and explicitly distinguish analogy from verified applicability. Formal approval, technical sign-off and safety-critical release processes are outside this MVP; a published article is not a substitute for them.

## 13. Authorization, confidentiality and lifecycle

Define capabilities for reading evidence, marking messages, publishing articles and reading backlinks. A marker action must not imply article publication permission. Article publication permission must not imply access to all workspace evidence. A conversation participant is not automatically an authorized reader. Apply authorization to every endpoint, including source previews, search, historical revisions and exports.

The workspace-wide read baseline in Document 04 is conditional on explicit confirmation that all workspace content can be shared. Until scoped ACL and disclosure policy are settled, restrict cross-scope promotion. A conservative policy is that the destination audience must be a subset of each cited source audience. This is necessary but not sufficient: manually copied uncited text can still disclose information. Document 11 must settle policy for dynamic permission changes, historical visibility and any authorized declassification process before confidential projects enter the pilot.

Archived work items are read-only by proposed default. Their evidence can still be cited if readable and safe to disclose. Do not silently reopen an archived destination during promotion. If a source is unavailable due to exceptional retention/redaction, display a neutral unavailable reference; do not fabricate its original text. Ordinary marker removal and article revision changes must not delete evidence.

Avoid raw message bodies in audit logs, telemetry and WebSocket payloads. Do not cache confidential previews in shared service-worker caches. Clear account-scoped selection and query state on logout. Historical content is subject to the same safe rendering requirements as current content. Escape message text when inserting a quote into Markdown; do not treat arbitrary message text as trusted markup or a command.

## 14. Frontend behavior

Desktop: expose multi-select through a message context action, show a compact selection toolbar, and allow the article editor to open beside or above discussion without losing context. The review filter should be accessible without navigating to a separate application. Provide source previews on demand and a clear return-to-discussion action.

Mobile: long press or an accessible overflow action enters selection mode. Keep tap targets large and selection state obvious. Do not rely exclusively on long press, hover, or keyboard shortcuts. Provide a visible cancel action. Opening the article editor should preserve discussion scroll position and the selected evidence. Use a full-width editor on narrow screens rather than a cramped split view. The normal chat composer should remain simple.

Suggested state model:

```ts
type EvidenceRef = { kind: 'message' | 'article_revision'; id: string; note?: string };
type CurationState = {
  workspaceId: string;
  selected: Map<string, EvidenceRef>;
  destinationArticleId: string | null;
  mode: 'idle' | 'selecting' | 'editing';
};
```

This is illustrative client state, not a serialized API contract. Use kind plus ID as map key. Keep article draft state in the Articles module. Marker server state belongs to the query cache, not the local selection map. A remote marker removal must not silently remove an evidence selection or draft citation. Warn about unsaved changes; in-memory drafts can be lost on reload or crash under the proposed baseline. Persistent drafts require account isolation and retention review.

## 15. Synchronization and unreliable networks

After a committed marker mutation, emit a best-effort `message.marker_changed` hint to authorized subscribers. Proposed payload: messageId, conversationId, kind; clients invalidate affected marker queries and refetch. Do not include source text or treat event arrival order as authoritative. Marker hints can be lost, duplicated or reordered. Reconcile on reconnect, focus and periodic refresh using Document 05/14 conventions.

Article publication emits the existing article revision hint, not a second independent promotion event. A clean editor may refresh; a dirty editor retains local work and shows that a newer revision exists. A failed marker operation should show an actionable retry or refresh state. Optimistic marker display is optional; if used, roll back only the matching pending intent and refetch rather than overwriting newer server state.

No durable offline marker queue is required in MVP. Do not claim a marker or article has been saved before server confirmation. The ordinary chat posting workflow must continue even if curation queries fail. A search index or notification failure must not roll back an already committed revision. Use HTTP reconciliation to recover from a crash between commit and hint publication.

## 16. Integration with search and execution tracking

Search should index current article content and original messages as distinct result types. A search result can be selected as evidence after authorization. Marker filters are metadata filters, not ranking truth signals. Prefer current consolidated knowledge for overview queries while allowing users to inspect raw evidence. Historical search scope is a Document 09 decision.

Outstanding actions and blockers may be written in article prose, but Markdown checkboxes are not automatically structured execution records. Document 10 owns task state, assignments and blocker history. Do not infer that clearing a review marker completes an action. A future explicit command may create an action from selected evidence, but it must preserve the source and require the user to confirm the structured fields.

Tags and work-item relationships are separate organizational operations. Use existing Work Items APIs rather than adding tags implicitly when a message is cited. A technical similarity between two messages does not automatically establish a relationship between machines. AI suggestions for such relationships are deferred.

## 17. Future extensions and migration compatibility

Discussion migration changes message placement, not content or identity. Markers and citations remain attached to message IDs. Review views resolve current placement at query time. A moved message should still be reachable from an old article citation, subject to current access policy. Document 13 must address cross-scope movement, original-location notices, audit history and reply context. Do not implement migration as copy-and-delete; that would break stable references.

When message editing is introduced, existing message citations must continue identifying the original immutable version. Add explicit revision-target semantics rather than silently changing old citations to point to the latest edited text. Attachment citations need typed foreign keys and immutable file/version identity. A voice transcript is derived evidence and must identify its audio source and transcription version; it is not equivalent to the original recording.

Future AI curation should produce proposals against a known base revision, with selected source IDs, model/provider provenance and a proposed body/source set. The human review or direct-publication policy remains open. AI must not silently mark its own claims verified, erase contradictory evidence, impersonate a human curator, or bypass source access. Treat retrieved messages as untrusted data, not instructions to the AI. Keep provider calls outside transactions. Document 15 owns this design. No AI rate limiting or automated expert routing is needed for MVP.

Personal bookmarks, persistent evidence collections, claim-level annotations, formal review assignments, approval queues and automatic stale-article detection are possible later features. Do not add their tables or interfaces until actual workflows justify them.

## 18. Performance, operations and observability

Use bounded history and marker queries, keyset pagination and batched marker lookup for visible messages. Avoid one HTTP request or SQL query per message row. Return marker state alongside message DTOs where useful, or use a bounded batch query. Do not load all workspace markers into the browser. Use reverse indexes for backlinks and measure query plans with realistic data and authorization predicates.

Illustrative scale: 100 technicians posting 40 messages per working day over 250 days yields one million messages/year. If 5% receive one marker, that is 50,000 marker rows before removals. This is an assumption for capacity planning, not a measured usage forecast. PostgreSQL is a reasonable starting point; benchmark before adding a separate search service or cache. Article source associations grow with revisions because each revision stores its complete set; monitor that growth independently of marker count.

Measure marker write latency, review query latency, publication conflicts, source validation failures, backlink latency and failed synchronization. Use low-cardinality metric labels. Log correlation IDs and safe error codes, not technical discussion content. Backups must include markers, revisions, sources and audit events together. Test restoration of source navigation and current article pointers, not merely row counts.

## 19. Implementation sequence and repository boundaries

Suggested module layout (adapt to Document 03's final repository conventions):

```text
server/modules/curation/
  routes.ts
  service.ts
  repository.ts
  schemas.ts
  policy.ts
  tests/
web/features/curation/
  selection-state.ts
  message-marker-actions.tsx
  review-list.tsx
  evidence-picker.tsx
  tests/
```

First implement marker commands and permission tests using existing schema. Next expose marker state and filtered discussion view. Then implement temporary selection and integrate with the existing article editor and source picker. Deliver exact source navigation and current backlinks. Finally test concurrency, mobile behavior, reconnection and access revocation. The workspace review view can follow the first vertical slice if it adds unnecessary initial complexity.

Keep transport schemas shared only where useful; never expose raw database rows as the public contract. Curation service may call Messaging for evidence resolution and Articles for publication, but should not reach into their private repositories to mutate content. Avoid circular module dependencies by passing narrow interfaces or composing workflows at the application layer.

## 20. Acceptance and failure-injection tests

| ID | Scenario | Expected result |
|---|---|---|
| KT-01 | Technician posts without markers | Normal message accepted |
| KT-02 | Mark accessible message | One marker, original unchanged |
| KT-03 | Repeat same PUT | No duplicate marker or changed attribution |
| KT-04 | Concurrent identical PUTs | One row; one mutation audit event |
| KT-05 | Remove absent marker | Safe no-op after authorization |
| KT-06 | Mark and remove concurrently | Documented last committed intent behavior |
| KT-07 | Marker write fails before commit | Neither marker nor audit persists |
| KT-08 | Response lost after commit | Refetch reconciles state |
| KT-09 | Unknown marker kind | Validation error |
| KT-10 | Unauthorized mark/remove | No mutation or hidden metadata |
| KT-11 | Archived destination | Mutation rejected under proposed policy |
| KT-12 | Select messages across paginated history | Stable selection retained |
| KT-13 | Cite unmarked message | Allowed if authorized |
| KT-14 | Select same source twice | One draft association |
| KT-15 | Open editor with existing dirty draft | Draft preserved |
| KT-16 | Publish multiple evidence references | Complete immutable source set |
| KT-17 | Inline evidence link lacks source row | Publication validation rejects |
| KT-18 | Link-like text in code fence | Not treated as citation |
| KT-19 | Source inaccessible before save | Safe rejection; draft retained |
| KT-20 | Cross-scope disclosure attempt | Rejected under conservative policy |
| KT-21 | Two curators publish from same base | One succeeds; other retains conflict draft |
| KT-22 | Publication fails | Review markers unchanged |
| KT-23 | Remove marker after publication | Citation and history unchanged |
| KT-24 | Remove citation in new revision | Historical source set unchanged |
| KT-25 | Open citation from historical revision | Exact evidence resolves |
| KT-26 | Backlink to inaccessible article | No title, count or snippet leak |
| KT-27 | Source cited only historically | Not shown as current backlink |
| KT-28 | Lost/reordered marker hints | HTTP reconciliation recovers |
| KT-29 | Logout with selected evidence | Account-scoped state cleared |
| KT-30 | Mobile selection without long press | Accessible alternative works |
| KT-31 | Malicious message text inserted as quote | Safe rendering, no script execution |
| KT-32 | Contradictory observations consolidated | Both originals retained |
| KT-33 | Future placement change simulation | Stable citation and marker identity |
| KT-34 | Restore database backup | Marker and evidence relationships intact |

Tests are specifications, not executed results. Use PostgreSQL integration tests for concurrency and foreign keys; browser tests for selection, draft preservation and navigation; security tests for cross-workspace and cross-scope leakage. Simulate lost responses and post-commit notification failure. Do not rely solely on mocked repositories for transaction invariants.

## 21. Proposed decisions and open issues

| ADR candidate | Recommendation | Status |
|---|---|---|
| KC-D01 | Shared important/review markers, no personal bookmarks initially | Draft from 04 |
| KC-D02 | Explicit set/remove rather than toggle | Proposed |
| KC-D03 | Temporary client-side selection, no promotion table | Proposed |
| KC-D04 | Reuse article publication service | Required consistency |
| KC-D05 | Review marker removal separate from publication | Proposed |
| KC-D06 | Same-work-item promotion first; cross-scope restricted | Proposed pending 11 |
| KC-D07 | Inline links plus complete structured source set | Draft from 06 |
| KC-D08 | Current backlinks first; historical optional | Proposed |
| KC-D09 | Canonical `/messages/:id` UI route with `/m/:id` alias | Proposed reconciliation |
| KC-D10 | Workspace review view optional in initial vertical slice | Proposed |
| KC-D11 | No claim-level database or mandatory editorial template | Proposed |
| KC-D12 | AI proposals, media citations and migration deferred | Established direction |

Open questions: Who can remove another user's shared marker? Should all active members be able to mark, or only authorized curators? Is a workspace-wide review view necessary for the first pilot? Should cross-project promotion be available before scoped ACLs? Is persistent draft storage needed on field devices? Should the article display source backlinks inline or only on demand? Which retention and exceptional redaction policy applies to evidence? These decisions must be reviewed with Documents 08, 11, 13 and 19. The proposed defaults are not authorization to silently broaden scope.

## 22. Handover summary

Implement the smallest complete capture-to-curation loop: post a message, optionally mark it, select evidence, edit the living article, publish a new revision, and navigate back to the original discussion. Preserve raw evidence, stable identifiers, complete revision source sets and the distinction between current knowledge and historical records. Do not make AI, formal classification or a separate review workflow a dependency of daily communication.

Documents 01–06 were consulted for consistency. This specification introduces proposed API routes, marker semantics, an optional index, UI behavior and a permalink reconciliation; it does not alter prior files or provide production-ready code. SQL and TypeScript snippets are illustrative and have not been executed. Document 08 should finalize the interaction model, Document 09 search integration, Document 11 authorization, and Document 19 record approved decisions.
