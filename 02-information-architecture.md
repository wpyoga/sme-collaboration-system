# 02 — Information Architecture and Domain Model

**Project:** Knowledge Management & Project Collaboration System (working title)  
**Status:** Draft for review  
**Version:** 0.1  
**Dependencies:** 00 — Master Overview; 01 — Product Requirements and Design Principles  
**Audience:** Product owner, architects, developers, UX designers, coding agents and testers

## 1. Purpose and specification conventions

This document defines the conceptual entities, their relationships, identity, ownership, lifecycle and navigation semantics. It is the bridge between product requirements and the physical database design in Document 04. It does not select a framework, finalize SQL, or authorize implementation of deferred features.

The product combines a low-friction daily discussion environment with a curated, persistent organizational knowledge base. Information should belong to the subject of work rather than to whichever employee happened to report it. The model must support both a short-lived investigation and a permanent technical reference without forcing either into a formal ticket workflow.

Decision labels follow Document 01: **Confirmed** means established product direction; **Draft** means a proposed design requiring review; **Open** means a decision is outstanding; **Deferred** means not part of MVP-core. MVP-core, pilot and post-MVP are proposed release boundaries, not a commitment to a text-only production rollout. In this document, `DM-nnn` identifies a domain requirement or invariant; `OD-nnn` identifies an open decision. Product requirement IDs retain their meaning from Document 01.

## 2. Conceptual separation of information

| Layer | Meaning | Typical example | Change model |
|---|---|---|---|
| Subject | What the work or knowledge concerns | Customer A / Stenter retrofit / Chain system | Stable identity; mutable organization |
| Discussion | What participants said and observed | Technician reports noise at low pressure | Chronological records; evidence-preserving |
| Article | Current consolidated understanding | Findings, instructions, unresolved causes | Versioned full snapshots |
| Evidence | Material supporting or contradicting a claim | Message, photo, drawing, earlier revision | Stable references to identifiable versions |
| Execution | What remains to be done | Measure tensioner pressure; awaiting parts | Optional evolving state |
| Classification | How information is discovered | Stenter, pneumatic, chain tension | Tags and explicit relationships |

**DM-001 (Confirmed):** Changing an article must not change the discussion from which it was derived. A discussion may contain an incorrect hypothesis, a subsequent correction and contradictory observations; the article may summarize the current interpretation without erasing any of these.

**DM-002 (Confirmed):** Ordinary posting requires no classification beyond choosing a destination. Author and time are assigned automatically. Curation is a separate action performed when useful, generally by supervisors or office staff.

**DM-003 (Draft):** Distinguish identity, content, placement and interpretation. A message is not its position in a chat; an article is not its latest revision; a work item is not its path in a tree. This distinction enables later reorganization without invalidating references.

## 3. Universal work-item model

### 3.1 Definition

A `WorkItem` is the proposed generic container for a subject of work or knowledge. A customer, machine, project, subproject, investigation, ad hoc discussion and reusable technical topic can all be represented using this model. These are examples of semantic roles, not mandatory subclasses or separate tables.

The word *work item* is internal terminology. The interface may call these projects, topics or articles according to context. A work item is not inherently a task, does not require a due date and need not ever be marked complete.

| Attribute | Meaning | Proposed requirement |
|---|---|---|
| id | Permanent opaque identifier | Required; independent of title and path |
| workspace_id | Organizational security boundary | Required if workspace abstraction adopted |
| parent_id | Primary organizational parent | Nullable for roots |
| title | Human-readable subject | Required; editable |
| created_by / created_at | Original creation provenance | Required |
| updated_at | Metadata modification time | Separate from latest discussion activity |
| archived_at / archived_by | Organizational archival | Nullable; policy open |
| kind | Optional descriptive category | Open; not required for creation |
| position | Optional sibling ordering | Draft; not identity |

Article body, discussion messages, tags and attachments are separate entities. Do not place them inside a single mutable work-item JSON blob. Do not use the title or parent path as a primary key.

### 3.2 Why a universal model

A fixed Customer > Project > Task hierarchy would impose artificial limits. An investigation can split into several investigations, a machine can have multiple projects over its life, and an initially informal topic can become a permanent knowledge article. A universal model allows the same navigation, article and discussion behavior at every level.

Trade-offs: a universal model offers flexibility but weaker type-specific validation. It can become an unstructured tree if naming and curation are neglected. Start with optional descriptive classification; add specialized machine or customer records only when there is a demonstrated need for structured attributes and lifecycle rules. Do not introduce an arbitrary entity-attribute-value system to anticipate every future attribute.

### 3.3 Example hierarchy

```text
Workspace
├── Customer A
│   ├── Stenter 01
│   │   ├── Mechanical retrofit
│   │   │   ├── Chain tensioning
│   │   │   └── Depinning rolls
│   │   └── PLC retrofit
│   └── Compressed air system
│       └── Pressure reduction
├── Customer B
│   └── Stenter 02
│       └── Chain noise investigation
└── Shared technical knowledge
    └── Stenter chain tensioning principles
```

Every node can have an article and discussion, including Customer A and Shared technical knowledge. The hierarchy is illustrative, not a required template. A technician should be able to create an ad hoc topic without first creating all these levels, subject to access rights.

## 4. Hierarchy and organizational placement

### 4.1 Primary tree

**DM-004 (Draft):** Use a single-parent adjacency-list model initially. A work item has zero or one primary parent and zero or more children. Roots are scoped to the workspace. Arbitrary practical nesting is supported; there is no hardcoded project/subproject/task depth. Operational depth limits may be introduced for abuse prevention and usability, not as semantic levels.

A parent is an organizational container, not automatically a prerequisite, owner, permission grant or evidence source. A child article is not automatically included in its parent's article. A parent discussion does not automatically aggregate child messages. Aggregation, if added, must be clearly labeled and preserve source context.

Adjacency lists keep creation and ordinary relocation simple. Recursive queries can retrieve ancestors and descendants. Materialized paths or closure tables can be added as derived indexes if measured performance requires them. They must not become permanent identity. Multiple parents are deferred/open because they complicate breadcrumbs, permission inheritance, deletion, aggregate counts and relocation semantics.

### 4.2 Hierarchy invariants

- DM-005: No item may parent itself or one of its ancestors; more precisely, assigning a new parent must not make that parent a descendant of the moved item.
- DM-006: Parent and child must belong to the same workspace under the proposed workspace model.
- DM-007: Rename and relocation must not change work-item identity or its article, conversation and evidence identifiers.
- DM-008: A move must be atomic, including any required permission changes and audit records; concurrent moves must not create cycles.
- DM-009: Archive and delete are distinct operations. Archiving must not silently destroy descendants or their evidence.

A simple preflight cycle check is insufficient under concurrent moves: two individually valid operations can jointly create a cycle. Document 04 must specify a serialization mechanism, such as a workspace-scoped transaction lock for hierarchy mutations, and revalidate after acquiring it. This is a draft implementation option, not finalized SQL.

### 4.3 Move semantics

A work-item move changes its primary parent, carrying its subtree and associated content by identity. It is different from moving selected discussion messages. Before committing a move, validate source and destination authority, cycle safety, resulting access scope and archival policy. If access would expand or contract, show the impact or reject the operation until an explicit policy exists. Do not silently publish previously restricted content.

Example: moving `Chain tensioning` from `Mechanical retrofit` to `Stenter 01` changes the breadcrumb but not the direct URL, article revisions or message citations. The original placement can be recorded in an audit event. MVP relocation is a candidate; cycle safety and stable identity are core even if the UI initially only creates items.

### 4.4 Ordering and navigation

Sibling display order is independent of identity. Initial sorting can use title or recent activity; manual order is optional. Recent activity should distinguish latest message, latest article revision and metadata changes rather than overload a single timestamp. Moving an old discussion should not falsify its original activity date. Breadcrumbs derive from the current primary tree. Cross-links do not create additional primary breadcrumbs.

## 5. Entity relationship model

The following is a logical diagram. The proposed default is one primary article and one primary conversation per work item; the final cardinality is open. Separate identities avoid conflating these entities and permit later extension.

```mermaid
erDiagram
    WORKSPACE ||--o{ WORK_ITEM : contains
    WORK_ITEM o|--o{ WORK_ITEM : parent_of
    WORK_ITEM ||--o| ARTICLE : primary_article
    WORK_ITEM ||--o| CONVERSATION : primary_discussion
    ARTICLE ||--o{ ARTICLE_REVISION : has
    CONVERSATION ||--o{ MESSAGE : contains_currently
    MESSAGE ||--o{ MESSAGE_REVISION : has_if_enabled
    ARTICLE_REVISION ||--o{ REVISION_SOURCE : cites
    WORK_ITEM ||--o{ WORK_ITEM_TAG : classified_by
    TAG ||--o{ WORK_ITEM_TAG : applied_to
    WORK_ITEM ||--o{ WORK_ITEM_RELATIONSHIP : source
    WORK_ITEM ||--o{ WORK_ITEM_RELATIONSHIP : target
    USER ||--o{ MESSAGE : authors
    USER ||--o{ ARTICLE_REVISION : authors
    CONVERSATION ||--o{ CONVERSATION_PARTICIPANT : participation
    USER ||--o{ CONVERSATION_PARTICIPANT : participates
```

The diagram omits attachments, authorization, optional execution records and audit entities for readability. Zero-or-one primary article/conversation accommodates lazy creation; the UI should still expose an empty article and discussion as a single obvious destination. If eager creation is chosen, create them atomically with the work item. Do not expose multiple empty destinations to ordinary users.

### 5.1 Entity catalog

| Entity | Responsibility | Stage |
|---|---|---|
| Workspace | Organizational namespace and potential security boundary | Draft core |
| User | Human account and durable authorship identity | Core |
| WorkItem | Subject identity and organizational metadata | Core |
| Article | Stable curated document identity and current revision pointer | Core |
| ArticleRevision | Immutable snapshot and authorship | Core |
| RevisionSource | Evidence association scoped to a revision | Core |
| Conversation | Stable discussion identity | Core |
| Message | Stable individual communication record | Core |
| MessageRevision | Historical content if editing is permitted | Open |
| ConversationParticipant | Participation or subscription; not inherently permission | Draft core/candidate |
| Attachment | Stored file identity and metadata | Pilot; design boundary now |
| Tag / WorkItemTag | Reusable classification | Draft core |
| WorkItemRelationship | Explicit cross-link | Draft core |
| MessageMarker | Curation bookmark or importance marker | Draft core |
| Action / Blocker | Optional structured execution tracking | Candidate |
| AuditEvent | Security-sensitive or organizational mutation record | Core baseline |
| MessagePlacement / MigrationEvent | Relocation and original context | Deferred; design compatibility now |
| AI provenance records | Model, inputs, proposals and review | Deferred |

## 6. Articles and revisions

An `Article` represents the stable identity of the living curated document. `ArticleRevision` represents a specific committed state. An article's current revision pointer identifies the published state. Historical revisions are not modified when the article changes.

### 6.1 Logical attributes

Article: id, work_item_id, current_revision_id, created_at, created_by. Revision: id, article_id, parent_revision_id, title or heading if independently editable, complete body, format, author identity, committed_at, optional change note. Source associations belong to the revision. Markdown is the agreed draft direction; the domain model must not assume rendered HTML is authoritative.

The relationship between the work-item title and article title is open. Prefer a single visible work-item title in MVP to avoid two competing labels; an independent document heading may be useful later. Historical article snapshots should preserve any title that is part of the document content. A work-item rename need not create an article revision unless the article content itself changes.

**DM-010:** Each committed revision belongs to exactly one article. Its parent, if present, belongs to that same article. The current pointer must reference a revision of that article. The initial revision has no parent. Ordinary saves use the current revision as parent. No silent overwrite is permitted.

**DM-011:** Restoration creates a new revision with the selected historical content and appropriate source references. The parent is the current revision, not the restored revision. A separate restored-from reference may document provenance. Restoring content must not resurrect deleted access privileges or inaccessible evidence.

### 6.2 Save and conflict behavior

The editor reads a snapshot and its revision ID. On save it submits the base revision ID, body and source associations. The server locks or conditionally updates the article, validates the base, inserts a complete revision and its sources, and updates the current pointer in one transaction. A stale save is rejected with enough information for the client to preserve the draft and compare versions. Automatic three-way merge, collaborative live editing and CRDTs are not required for core.

A revision is a committed knowledge state, not every keystroke. Autosave of private drafts is a separate concern. Revision comparison can be computed on demand from snapshots. The exact editor, draft persistence and diff algorithm belong in Document 06.

### 6.3 Current knowledge is not guaranteed truth

An article may contain tentative hypotheses, verified measurements, contradictory interpretations and pending decisions. The UI must not imply that publication is equivalent to engineering verification. Initially, uncertainty can be expressed in ordinary article prose. Formal claim-level verification, approval workflows and confidence fields are deferred unless a concrete requirement emerges.

## 7. Conversations, messages and evidence

A `Conversation` is a stable discussion destination associated with a work item. A `Message` is an independently identifiable contribution. The default experience is linear chronological discussion with optional reply links, not branching chat sessions or nested forum threads.

### 7.1 Logical message attributes

| Attribute | Purpose |
|---|---|
| id | Globally stable opaque message identity |
| conversation_id or placement reference | Current discussion membership |
| author_id | Original author, retained after account deactivation |
| created_at | Server-recorded original commit time |
| client_created_at | Optional client observation; not trusted ordering authority |
| sequence / ordering key | Deterministic retrieval within current discussion |
| body / format | Text content or current revision reference |
| reply_to_message_id | Optional stable reference to another message |
| client_request_id | Optional idempotency key scoped to sender and operation |
| edited_at | Optional, only if editing policy permits |

Do not use `(conversation_id, sequence)` as the permanent message identity. It is a retrieval and placement key. Store original timestamps independently from display order. Server-side sequencing and safe retries are specified in Document 05.

### 7.2 Editing and deletion

The evidence-preservation goal is confirmed; exact message editing and deletion policy is open. A safe initial option is immutable committed text, with corrections posted as subsequent messages. If editing is enabled, preserve immutable versions and cite the exact version used by an article. If ordinary deletion is enabled, prefer a tombstone with controlled access to historical evidence rather than silent hard deletion. Legal, privacy and security redaction may require exceptional removal; do not promise indefinite retention in every circumstance.

**DM-012:** A citation must never silently change its meaning because a message was edited. For immutable messages, the message ID identifies the evidence. For editable messages, the citation identifies a specific revision. A link to the current message and a citation to its historical content are distinct concepts.

### 7.3 Replies and context

A reply references a message identity, not its position or a copied text snippet. Reply previews are derived and permission-filtered. If a message later moves, its reply links remain valid subject to access policy. A reply to an unavailable message should show a neutral unavailable state rather than reveal protected text or the existence of a restricted destination. Cross-conversation replies need not be exposed in MVP, but the domain should not assume they can never occur after migration.

### 7.4 Participants, membership and subscriptions

Participation records describe involvement or notification preferences. They are not necessarily access grants. A supervisor may read a project without subscribing; a technician may stop following a conversation without losing access to its history. Keep authorization, participation and notification state separate. Do not automatically revoke evidence authorship when an employee leaves a project.

## 8. Evidence references and curation

### 8.1 Reference semantics

A `RevisionSource` associates an article revision with identifiable supporting or contradictory material. Supported source kinds should initially include immutable messages or message revisions and, where useful, article revisions. Attachment versions are added when media support is implemented. External links may be included but cannot guarantee immutable evidence unless a permitted snapshot is retained.

A source association should identify its target, source kind, optional anchor within the article, and optional explanatory note. The source list is part of the revision's historical state. Editing a later revision must not modify the previous revision's source list. Copying unchanged citations into a new revision is acceptable; removing a citation from the new revision does not remove it from history.

**DM-013:** Distinguish a navigational link to the current subject from a historical evidence citation. A link to an article may resolve its current revision; a citation used to support a conclusion should identify the exact revision where practical.

Physical design should enforce target integrity. Avoid a bare polymorphic `(type, id)` pair without foreign-key validation. Document 04 should choose typed association tables or another explicitly constrained reference model. Inline Markdown citation syntax and anchor stability are Document 06/07 concerns. For MVP, revision-level source associations plus inline links may be sufficient; do not require permanent IDs for every paragraph before a need is established.

### 8.2 Curation workflow

1. Technician posts an observation in the discussion without mandatory tags.
2. Supervisor marks the message as useful or selects it while editing the article.
3. Supervisor writes a consolidated finding, optionally combining several observations.
4. Article save commits a new revision and its evidence references.
5. Reader follows the reference to the original observation and surrounding discussion.
6. Later contradictory evidence produces a new article revision; earlier conclusions remain inspectable.

A marker is not a finding and does not certify correctness. A bookmark may be personal; a shared curation marker may signal organizational importance. Their visibility and vocabulary remain open. Do not automatically copy all marked messages into the article or require a marker before citing a message.

### 8.3 Worked example

```text
M1: Technician reports left chain noisy at reduced regulator setting.
M2: Supervisor observes cylinder position did not change.
M3: Technician identifies a potentially non-relieving regulator.
R1: Article records a suspected tension imbalance; cites M1.
R2: Article records uncertainty about actual cylinder pressure; cites M1–M3.
```

R2 does not establish the regulator as the proven cause. It captures the current hypothesis and uncertainty. R1 remains available as historical understanding. The example is illustrative, not a technical diagnosis.

## 9. Tags, relationships and discovery

Hierarchy answers where a subject is primarily organized. Tags answer how it is classified. Relationships answer how two specific subjects are connected. Search answers where relevant content can be found regardless of classification. These mechanisms complement rather than replace each other.

### 9.1 Tags

A tag has stable identity, display name and optional description within a workspace. A many-to-many association connects tags to work items. Tags are optional and generally applied during curation, not during ordinary posting. Normalize names for duplicate detection while retaining display spelling; exact Unicode/case policy is open. Renaming a tag should not change association identity. Merging tags is a later administrative operation.

Start with flat tags such as `stenter`, `pneumatic`, `chain`, `VFD`. Hierarchical tags, aliases and automatic classification are open/deferred. Do not duplicate the entire project hierarchy in tags or use tags as security boundaries. Message-level curation markers should be modeled separately from general subject tags unless their semantics are deliberately unified.

### 9.2 Cross-links

A relationship connects two work items by stable IDs. Draft core relationship type: `related_to` (symmetric). Future directed types could include `depends_on`, `similar_to` with explicit symmetry, `supersedes`, `documents`, or `applies_to`. Do not add types until their meaning and direction are defined. In particular, `depends_on` must not silently acquire scheduling semantics.

Logical attributes: id, source_work_item_id, target_work_item_id, relation_type, created_by, created_at, optional note, optional evidence reference. Reject self-links unless a specific future type justifies them. For symmetric relationships, prevent duplicate inverse edges. Directed links preserve direction. Cycles in general related links are acceptable; cycles in the primary parent tree are not.

Example: Customer B's chain noise investigation can link to Customer A's chain tensioning investigation and a shared technical knowledge item. This does not move either item, grant access to the other customer, or assert that the same failure mechanism applies.

### 9.3 Search projection

Search indexes are derived representations, not authoritative records. Core search should cover work-item titles, current article content and messages, with permission filtering before returning snippets or counts. Historical article revision search may be a separate mode. A search result identifies its target and current context, and can link to an exact message or revision. Renames and moves should update derived context without changing target identity. Semantic embeddings and graph traversal are deferred; the relational model is sufficient initially.

## 10. Execution state and lifecycle

Do not conflate organizational archival, work progress and knowledge validity. An archived investigation may remain useful; a completed task may contain an incorrect conclusion; a permanent reference article may have no completion state at all.

### 10.1 Proposed independent dimensions

| Dimension | Draft representation | Meaning |
|---|---|---|
| Organizational lifecycle | active / archived | Whether normally shown in active navigation |
| Execution state | optional open / in progress / blocked / completed | Current work progress, where applicable |
| Knowledge state | prose initially; formal review later | Confidence and validity of conclusions |
| Visibility | authorization policy | Who may read or modify content |

These are illustrative values, not a finalized enum. An item can be active without any execution status. Archiving a parent must not silently mark children complete. Reopening work must not erase its earlier history.

### 10.2 Blockers and actions

Document 01 confirms the need to recover unresolved questions and the latest blocker after interruptions. MVP-core can represent these in the article. Structured `Action` and `Blocker` entities are candidates for the supervisor's aggregate outstanding-work view. If introduced, use stable IDs, owning work item, description, optional assignee, state, timestamps and optional source references. Preserve state transitions where history matters. A blocker is not necessarily an action; it may be an external condition such as waiting for a part. Do not infer the latest blocker solely from the most recent message.

Ownership or assignment must not be mandatory for every work item or message. Employee reassignment changes responsibility, not the location of accumulated knowledge. Document 10 defines transitions, aggregation and optional timelines.

## 11. Identity, links and navigation

**DM-014 (Draft):** Use opaque globally unique IDs for durable domain entities, with UUIDs as the current implementation proposal. The UUID version and physical representation are Document 04 decisions. An identifier is not an access token. Never grant access merely because a user knows an ID.

Illustrative routes (not final API contracts):

```text
/w/{workItemId}              current subject
/a/{articleId}               current article
/r/{articleRevisionId}       exact historical revision
/m/{messageId}               message at current authorized location
/mr/{messageRevisionId}      exact historical message content, if enabled
```

Human-readable slugs may be decorative, but resolution uses stable IDs. A message permalink should resolve current placement server-side and load a window around the target rather than all preceding history. A historical citation should resolve the referenced version and offer current context only if authorized. Links to archived items should remain usable by authorized users.

The main UI should expose the current subject, breadcrumb, children, article and discussion. Mobile users must reach recent discussion and composer without traversing a long article. Desktop users may navigate a tree or search results. A cross-link should not silently change the current posting destination; the composer must visibly identify its destination.

## 12. Discussion migration compatibility (post-MVP)

Misplaced discussions are inevitable even in a purpose-built application. Migration is confirmed as post-MVP. The core model must preserve stable message identity and separate original creation time from current placement. It need not implement migration controls, selection algorithms or history tables yet.

### 12.1 Distinct operations

| Operation | Changes | Does not change |
|---|---|---|
| Move work item | Primary parent of subject | Article/message identities |
| Move selected messages | Current discussion placement | Message identity, authorship, original time |
| Extract discussion | Creates destination work item and relocates selected messages | Original evidence identity |
| Curate into article | Creates new article revision with citations | Message placement/content |
| Link related topic | Creates cross-link | Hierarchy and message membership |

A discussion moved to an article means movement into that article's associated discussion, not conversion of raw messages into article prose. Conversion is curation and may occur separately.

### 12.2 Placement model options

Option A: store current `conversation_id` and ordering key on the message, with an immutable migration audit record introduced later. Simple MVP; requires careful distinction between immutable content and mutable placement fields.

Option B: store message identity/content separately from a `MessagePlacement` record with current conversation and order. More explicit separation and easier extension to placement history, but adds joins and lifecycle rules.

Both are compatible with migration if IDs are independent of placement. Recommend Option A for MVP unless Document 04 identifies a compelling reason for Option B. This is a proposal, not a requirement to implement a migration table now. Do not make the entire message row physically immutable if current placement is stored on it; enforce immutability of evidence fields separately.

### 12.3 Future migration invariants

- Preserve message IDs, authors, original timestamps, content revisions and attachments.
- Record original and destination conversations, actor, operation time and selected message IDs.
- Leave an authorized relocation notice at the original location; do not expose a restricted destination to unauthorized readers.
- Preserve citations and reply links, including replies crossing the moved selection boundary.
- Validate source and destination permissions and explicit disclosure policy before moving content.
- Define destination ordering independently of original time; preserve relative order within the selection.
- Commit placement changes and audit history atomically; make retries safe.

Open: whether migrated messages are inserted chronologically or appended as a labeled imported group; how unread state changes; whether a selection includes dependent replies; how undo behaves after further replies; whether migration may cross security boundaries. A conservative initial migration policy would restrict moves to compatible access scopes. Document 13 will resolve these details. No migration implementation is required for MVP acceptance.

## 13. Ownership, security and evidence visibility

A workspace is proposed as the top-level organizational namespace, even if the first deployment serves one company. It need not imply multi-tenant SaaS or external customer accounts. All ordinary content belongs to a workspace and ultimately a work item. Users may participate in many subjects. The organization retains its records when users leave.

Authorization must be evaluated on the server for every direct link, query, attachment request, search result and live subscription. Parent-child permission inheritance is open. Do not infer permissions from tags, relationship edges, conversation participation or the existence of a citation.

A visible article may cite a restricted message. The reference must not bypass source authorization. The reader may see a neutral unavailable-source state; however, the article prose itself may already disclose information from the source. Curation and migration across access boundaries therefore require explicit policy, not merely hiding the citation. Until that policy is defined, restrict cross-scope promotion or require authorized review. Avoid leaking restricted titles, snippets, counts or destination names through navigation and search.

Account deactivation must preserve historical authorship. Display-name changes may use the current name or an optional historical snapshot; this is open. Never reassign historical authorship to a supervisor or generic user. Audit records should identify the actual actor. AI authorship later requires a distinct actor model or explicit provenance, not impersonation of a human account.

## 14. Attachments and media boundary

Photos, videos, documents and voice notes are essential to the intended field workflow, although their release timing is not finalized. The proposed text-only MVP-core is an architecture validation stage, not a complete WhatsApp replacement.

An attachment has stable identity, storage locator, media type, size, uploader, creation time and optional integrity digest. File bytes are stored behind a storage abstraction; database records hold metadata and associations. A message may have zero or more attachments. Article revisions may reference attachments as evidence or embedded material. Replacing a file must not silently alter historical evidence: use a new immutable file identity or explicit version. Attachment access derives from an authorized association and explicit policy, not from a publicly guessable object URL.

Transcripts, thumbnails and previews are derived artifacts linked to the original file, not replacements for it. Media processing, upload retry, retention, deduplication and backup consistency belong in Document 12. Do not implement media infrastructure solely to satisfy this conceptual model if the pilot scope has not been approved.

## 15. Domain operations and transaction boundaries

The following describes application-level commands, not HTTP endpoint names. All mutations validate authorization and domain invariants on the server.

| Command | Inputs (conceptual) | Atomic result / failure |
|---|---|---|
| CreateWorkItem | parent, title, actor | Item and required initial containers; reject invalid parent |
| RenameWorkItem | item, title | Metadata change; stable identity |
| MoveWorkItem | item, destination parent | Valid tree and audit event; reject cycles/access conflicts |
| ArchiveWorkItem | item, actor | Archive metadata; preserve evidence; descendant policy open |
| SendMessage | conversation, body, request key, optional reply | One committed message and ordering key; safe retry |
| MarkMessage | message, marker kind, actor | Marker association; no content mutation |
| SaveArticle | article, base revision, body, sources | New revision, sources and current pointer; reject stale base |
| RestoreArticle | article, base revision, historical revision | New revision with restoration provenance |
| LinkWorkItems | source, target, type | Valid relationship; reject invalid/duplicate link |
| ApplyTag | item, tag | Idempotent classification association |
| MoveMessages | selection, destination, actor | Deferred: placement and migration audit transaction |

Derived indexing, WebSocket publication and notifications should occur after durable commit. If reliable asynchronous delivery is needed, use an outbox or equivalent mechanism specified in Documents 03/14. Do not treat a broadcast as evidence of a successful database commit. Clients must recover missed events by reading authoritative state.

## 16. Edge cases and expected behavior

| Scenario | Expected domain behavior |
|---|---|
| Two items share a title | Allowed unless a later naming policy prohibits it; identity remains distinct |
| Parent renamed | Breadcrumb changes; links remain valid |
| Concurrent reciprocal parent moves | At least one rejected; no cycle committed |
| Empty new item | Article and discussion entry points remain available |
| Two supervisors save from same revision | One succeeds; stale save rejected and draft preserved |
| Technician corrects an observation | New message or preserved revision according to policy; old citation remains precise |
| Source contradicts current article | Preserve both; curator may revise conclusion |
| User leaves company | Account disabled; historical authorship retained |
| User unsubscribes | Notification preference changes; access unaffected unless separately revoked |
| Restricted source cited | No unauthorized source disclosure; cross-scope curation policy enforced |
| Archived item linked from active article | Authorized reader can still resolve evidence |
| Message posted in wrong place | MVP: manual cross-link or correction; later migration without identity loss |
| Attachment replaced | New identity/version; historical reference not silently changed |
| Search index stale after move | Resolve authoritative current location and permission before displaying content |
| Item completed but knowledge remains relevant | Remains discoverable; completion is not deletion |

## 17. Acceptance and traceability

| Domain test | Product requirement(s) | Expected outcome |
|---|---|---|
| DT-001 | WI-001–005, WI-009 | Create a multi-level tree; every node exposes article and discussion; reject cyclic parent change |
| DT-002 | WI-003, WI-007 | Rename and, if enabled, move an item; stable item/article/message links still resolve |
| DT-003 | MSG-001–008 | Post messages, retry safely, retrieve by cursor and resolve exact evidence |
| DT-004 | ART-001–007 | Save snapshots, reject stale base, restore as new revision; historical snapshots unchanged |
| DT-005 | ART-008, CUR-001–005 | Curate multiple sources, revise conclusion, inspect earlier sources and contradictory evidence |
| DT-006 | WI-006, SRCH-001–005 | Cross-link and classify subjects without changing primary hierarchy or granting access |
| DT-007 | EX-001–003 | Resume interrupted work from article and blocker; aggregate view if included |
| DT-008 | SRCH-004, AC-009 | Direct links, snippets, counts and live subscriptions do not expose restricted content |
| DT-009 | MSG-012, AC-013 | Post-MVP migration preserves IDs, original metadata and references; access policy enforced |
| DT-010 | MSG-009–010, AC-012 | Pilot media remains attached to correct evidence and accessible only to authorized users |

Tests involving candidate or deferred functionality are design acceptance targets, not mandatory MVP implementation tasks. Add concurrency and authorization integration tests before enabling hierarchy moves or migration. No tests have been executed as part of this document.

## 18. Open decisions and recommended defaults

| ID | Decision | Recommended starting point | Resolve in |
|---|---|---|---|
| OD-001 | Universal work item vs specialized entities | Universal container; add specialization only on evidence of need | 02/04 |
| OD-002 | Primary hierarchy | Single parent, cross-links for other relationships | 02/04 |
| OD-003 | Article/conversation cardinality | One primary of each; independent IDs | 04/05/06 |
| OD-004 | Eager vs lazy creation | Eager if inexpensive; otherwise virtual empty state | 04 |
| OD-005 | Workspace and tenancy | Single-company deployment with explicit namespace | 03/11 |
| OD-006 | Permission inheritance and moves | Explicit conservative policy; no silent access expansion | 11 |
| OD-007 | Message edits/deletion | Immutable text initially; controlled redaction policy | 05/11 |
| OD-008 | Article title vs work-item title | One visible subject title initially | 06/08 |
| OD-009 | Tags and marker vocabulary | Flat optional tags; separate curation marker | 07/09 |
| OD-010 | Structured execution tracking | Article first; structured actions/blockers for aggregate need | 10 |
| OD-011 | Message placement storage | Current membership field; separate content invariants | 04/05/13 |
| OD-012 | Archival and descendant behavior | Preserve evidence; explicit subtree policy | 04/11 |
| OD-013 | Source reference granularity | Revision-level associations and inline links | 06/07 |
| OD-014 | Media pilot scope | Confirm photos/documents and voice requirements with owner | 12/18 |
| OD-015 | AI actor and approval semantics | Defer; preserve human authorship and source boundaries | 15 |
| OD-016 | Personal vs shared bookmarks | Distinct semantics if both needed | 07 |
| OD-017 | Cross-scope evidence and migration | Restrict until explicit disclosure policy exists | 11/13 |

None of these defaults should be silently elevated to confirmed requirements. Record accepted decisions in Document 19 and update dependent specifications.

## 19. Implementation handoff and non-goals

Document 03 should map these domain boundaries to modules and select a stack without conflating domain entities with framework models. Document 04 should turn the approved model into constraints, indexes, migrations and transaction rules. Documents 05–07 should specify messaging, revisions and curation behavior. Documents 08–14 cover presentation, search, execution, security, media, migration and synchronization. Document 15 covers future AI; Documents 16–19 cover operations, testing, roadmap and decisions.

Do not implement a dedicated graph database, event-sourced architecture, arbitrary workflow engine, CRDT editor, multi-parent DAG, AI classification, or discussion migration merely because this model anticipates them. The core can be implemented with relational entities, immutable article snapshots, stable messages and ordinary transactional commands.

The key architectural invariant is that organizational placement can evolve without destroying the identity or history of the information being organized. The key product invariant is that technicians can contribute without maintaining that organization themselves.

## 20. Handover limitations

This is a conceptual design, grounded in the master overview and Document 01. The universal entity model, workspace abstraction, default cardinalities, adjacency-list hierarchy, flat tags, optional execution states and placement storage recommendation are proposed decisions, not explicitly approved specifications. The media release boundary remains unresolved. No database schema, API, code, migration, UI or performance benchmark has been implemented or validated. Physical integrity constraints, access policy and concurrency behavior must be finalized before production implementation. The examples are illustrative and are not engineering findings about actual customer equipment.

**Next document:** 03 — Technical Architecture and Stack Selection.
