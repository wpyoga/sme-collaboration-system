# 19 — Architecture Decision Records

**Status:** Consolidated draft for owner review and agent implementation handover. No new owner approval is implied.  
**Scope:** Documents 01–18 and established project direction; Document 00 is represented by conversation context, not a separately inspected file.

## 1. Purpose and authority

This register is the control plane for architectural change, not another independent subsystem specification. The application is a self-hosted collaboration and institutional knowledge system for industrial service technicians and supervisors. It combines a living article with a low-friction discussion in a nested project structure. The register separates what the owner requested from engineering choices introduced in the handover.

Use the following status vocabulary:

| Status | Meaning | Implementation consequence |
|---|---|---|
| Established direction | Explicit product direction in the conversation | Preserve unless owner changes it |
| Proposed | Recommended technical default, not owner-approved | Obtain approval or explicit delegation before irreversible work |
| Conditional | Applies only if the named feature or policy is enabled | Do not implement merely because specified |
| Deferred | Outside current release boundary | Preserve compatibility, not full implementation |
| Open | Material question with no settled answer | Block dependent production work |
| Accepted | Recorded owner or delegated authority approval | Implement within recorded scope |
| Superseded | Replaced by an accepted decision | Retain history; follow replacement |
| Rejected | Considered and explicitly declined | Do not reintroduce without new evidence |

No new record in this document is marked Accepted. Established direction is not blanket approval of the associated schema, UI or stack. Approval of a milestone does not automatically approve every optional extension.

## 2. Precedence and conflict protocol

1. Explicit owner decisions and applicable legal/security obligations take precedence over generated proposals.
2. Accepted ADRs control architectural choices within their recorded scope. Requirements control intended behavior; a technical ADR cannot silently change a requirement.
3. Subsystem specifications provide implementation detail, subject to accepted ADRs and verified contracts.
4. A later document is not automatically authoritative simply because its number is higher. A proposed refinement needs explicit reconciliation and acceptance.
5. If two documents disagree, record the exact passages, affected requirements, alternatives, migration cost and tests. Stop only the dependent work; continue independent tasks.
6. Never infer approval from silence, a request to generate a document, or successful code generation.

Maintain one canonical register in the repository. Local ADR identifiers remain aliases for traceability; the consolidated identifiers below group related choices. Do not rename existing test IDs or rewrite old records. Use a new record for a changed decision and link both directions. A security defect may justify immediate containment, but permanent scope or architecture changes still require review.

## 3. Established product direction

| ID | Direction | Consequence |
|---|---|---|
| DIR-01 | Self-hosted, open-source application | No mandatory proprietary hosted runtime; AGPL-3.0-or-later |
| DIR-02 | Replace fragmented WhatsApp-based daily reporting | A single primary workspace, not a second mandatory reporting channel |
| DIR-03 | Technicians communicate informally | No mandatory status, tags, assignee or editorial work for ordinary messages |
| DIR-04 | Living article plus discussion | Curated knowledge and original evidence remain distinguishable |
| DIR-05 | Nested projects/subprojects | Support navigation and contextual organization across long interruptions |
| DIR-06 | Staff curate; technicians may contribute | Do not equate permission with obligation |
| DIR-07 | Preserve technical evidence and links | Stable identity, historical context and traceability |
| DIR-08 | Text, photos, video and voice notes | Required for MVP, including non-speech recordings |
| DIR-09 | PWA acceptable, standalone presentation | Retain normal OS navigation; validate actual devices |
| DIR-10 | Open work and last blockers should be recoverable | Article-first baseline; structured execution scope open |
| DIR-11 | Discussion migration is post-MVP | Design for stable identity now, implement relocation later |
| DIR-12 | AI secretary and automation later | Manual workflow remains complete without AI; attention rate limiting deferred |

## 4. Consolidated decision records

The following records are proposed unless explicitly described otherwise. They group subsystem decisions by responsibility, not by implementation order. Alternatives are not automatically rejected forever.

### ADR-C01 — Product release boundaries

**Status:** Owner confirmed the feature boundaries below on 2026-12-20. Milestones and implementation remain proposed.

**Decision:** The MVP requires text, photos, video, voice notes including general audio, and editing and revision history for the top article. This supports field evidence from the first release. Message and media editing, voice and video transcription and photo analysis follow the MVP. See Document 00 §12, MSG-001, MSG-009–014, ART-001–005 and MED-016–017.

**Alternatives and consequences:** A single all-features launch would delay learning; a text-only production replacement would misrepresent readiness.

**Acceptance / revisit:** M0 scope sign-off; M7 core gate; M9 field pilot.

### ADR-C02 — License and dependencies

**Status:** Owner selected AGPL-3.0-or-later on 2026-12-20, consistent with commit 2df6c16. Dependency review remains open.

**Decision:** Use AGPL-3.0-or-later and review dependency and model licenses separately.

**Alternatives and consequences:** AGPL, GPL and permissive licenses have different distribution and network-use implications. Do not infer a license from another project.

**Acceptance / revisit:** Before public distribution or accepting external contributions; record SPDX identifiers and notices.

### ADR-C03 — Modular monolith and stack

**Status:** Proposed. **Sources:** Documents 03,08,16.

**Decision:** TypeScript, React/Vite, Node LTS, Fastify, Kysely, PostgreSQL; one deployable application with explicit modules.

**Alternatives and consequences:** Microservices and extra brokers increase operational burden; another stack may be justified by maintainability evidence.

**Acceptance / revisit:** M0 prototype, dependency review, build and real database integration.

### ADR-C04 — Workspace and hierarchy

**Status:** Proposed. **Sources:** Documents 02,04.

**Decision:** Explicit workspace namespace, universal work item, one primary parent, cross-links distinct from containment.

**Alternatives and consequences:** Multiple parents complicate navigation, permissions and cycles. Specialized entities may be added if actual semantics differ.

**Acceptance / revisit:** M2 cycle, move, archive, cross-workspace FK tests.

### ADR-C05 — Primary article and discussion

**Status:** Proposed. **Sources:** Documents 02,04,06.

**Decision:** Eager one-to-one containers with independent stable IDs; work-item title is the visible subject.

**Alternatives and consequences:** Lazy creation introduces races; multiple independent conversations increase complexity.

**Acceptance / revisit:** M2 atomic creation and uniqueness tests; revisit after pilot.

### ADR-C06 — Canonical persistence

**Status:** Proposed. **Sources:** Documents 04,05,06.

**Decision:** PostgreSQL canonical state, UUID identities, workspace-scoped composite foreign keys, UTC timestamps, bigint strings on wire.

**Alternatives and consequences:** JSON-only persistence weakens referential integrity; globally unique IDs alone do not prevent cross-workspace references.

**Acceptance / revisit:** M0/M2 schema tests and API serialization.

### ADR-C07 — Transactions and locks

**Status:** Proposed. **Sources:** Documents 04,11,13.

**Decision:** Use explicit transactions and a documented global lock order; workspace structural guard for hierarchy and permission-sensitive changes.

**Alternatives and consequences:** Optimistic checks alone cannot prevent every authorization or structural race; coarse locks may constrain throughput.

**Acceptance / revisit:** M1/M2 deterministic race tests; measure before narrowing locks.

### ADR-C08 — Message identity and immutability

**Status:** Proposed. **Sources:** Documents 05,13.

**Decision:** Stable message UUID, immutable authored content/time, current placement separate in semantics; corrections as new messages.

**Alternatives and consequences:** In-place edits obscure evidence; absolute retention may conflict with privacy or legal obligations.

**Acceptance / revisit:** M3 retry, correction, citation tests; owner retention/redaction policy.

### ADR-C09 — Message ordering and retry

**Status:** Proposed. **Sources:** Documents 04,05,14.

**Decision:** Per-conversation increasing bigint sequence, actor/workspace scoped request UUID and digest; durable REST write before notification.

**Alternatives and consequences:** Wall-clock ordering and blind retries cause duplicates or gaps in recovery.

**Acceptance / revisit:** M3 concurrent sends, ambiguous commit, replay authorization.

### ADR-C10 — Article history

**Status:** Proposed. **Sources:** Documents 06,07.

**Decision:** Full immutable Markdown snapshots, explicit save, base revision check, restore as new revision.

**Alternatives and consequences:** Delta chains complicate recovery; autosave publication creates noisy history.

**Acceptance / revisit:** M4 conflicting saves, no-op, restore and source-set tests.

### ADR-C11 — Evidence and curation

**Status:** Proposed. **Sources:** Documents 06,07.

**Decision:** Typed source relations and stable inline links; shared markers; publication through normal revision service.

**Alternatives and consequences:** Copying messages loses provenance; mandatory editorial templates increase friction.

**Acceptance / revisit:** M5 capture-to-curation loop; source visibility and marker authorization.

### ADR-C12 — Canonical links

**Status:** Proposed. **Sources:** Documents 05,07,08.

**Decision:** Use /messages/:id as canonical message route, /m/:id as alias; stable revision links distinct from current article.

**Alternatives and consequences:** Location-dependent URLs break on migration.

**Acceptance / revisit:** M3/M5 direct navigation, denied source and relocation compatibility.

### ADR-C13 — Frontend and offline behavior

**Status:** Proposed. **Sources:** Documents 08,11,14.

**Decision:** Responsive discussion-first mobile PWA, article accessible above discussion, static-only service worker cache; in-memory drafts and pending sends initially.

**Alternatives and consequences:** Durable offline queue improves resilience but adds confidentiality, identity and conflict risks.

**Acceptance / revisit:** M7 physical-device tests; M8 decide offline persistence based on field evidence.

### ADR-C14 — Search

**Status:** Proposed. **Sources:** Documents 09.

**Decision:** PostgreSQL lexical search with simple configuration, current article revision default, archived knowledge included, permission filtering before ranking and pagination.

**Alternatives and consequences:** External search engine and vector index add synchronization and disclosure complexity.

**Acceptance / revisit:** M6 technical identifiers, mixed language, archive and authorization fixtures.

### ADR-C15 — Execution tracking

**Status:** Conditional. **Sources:** Documents 10,18.

**Decision:** Article-only baseline; optional structured profiles/actions/blockers, independent hierarchy and status.

**Alternatives and consequences:** Mandatory ticket workflow conflicts with technician usability; article-only tracking may not support aggregate views.

**Acceptance / revisit:** M8/E1 scope approval; transition and aggregation tests.

### ADR-C16 — Identity and sessions

**Status:** Proposed. **Sources:** Documents 11.

**Decision:** Individual local accounts, Argon2id, opaque PostgreSQL sessions, secure cookies, CSRF and authentication throttling.

**Alternatives and consequences:** Shared accounts destroy accountability; external identity may be useful later but is not required.

**Acceptance / revisit:** M1 session revocation, reset, disabled user and CSRF tests.

### ADR-C17 — Authorization and disclosure

**Status:** Open. **Sources:** Documents 11,13,15.

**Decision:** Choose workspace-wide access or inherited scoped ACL before real data; enforce server-side on every direct and indirect path.

**Alternatives and consequences:** Workspace-wide access is simpler but may expose confidential customer information. Scoped ACLs require structural and evidence audience checks.

**Acceptance / revisit:** M1 owner confidentiality decision; cross-project disclosure matrix.

### ADR-C18 — Audit and retention

**Status:** Proposed / open policy. **Sources:** Documents 04,11.

**Decision:** Append-only application audit, separate restricted security events; preserve historical authorship.

**Alternatives and consequences:** Audit is not tamper-proof against database administrators; indefinite retention is not automatically appropriate.

**Acceptance / revisit:** M1 audit access and mutation tests; owner retention policy.

### ADR-C19 — Media storage and publication

**Status:** Conditional. **Sources:** Documents 12,16.

**Decision:** Private immutable original files, PostgreSQL metadata, intent plus PUT, fenced upload attempts, separate publication, authenticated delivery.

**Alternatives and consequences:** Database blobs simplify atomicity but can increase database size; object storage can be introduced behind adapter.

**Acceptance / revisit:** M7 media formats, quotas, codec and orphan recovery tests.

### ADR-C20 — Discussion relocation

**Status:** Deferred. **Sources:** Documents 13.

**Decision:** Stable identity and origin, append destination placement, typed source notice, placement epoch, same audience initially, compensating reversal.

**Alternatives and consequences:** Copy/delete breaks identity; unrestricted cross-scope moves risk disclosure.

**Acceptance / revisit:** E2 approval and migration/reversal tests; compatibility fields may be approved earlier.

### ADR-C21 — Synchronization

**Status:** Proposed. **Sources:** Documents 05,14,16.

**Decision:** WebSocket hints plus authoritative HTTP reconciliation; separate verified history cursor, read cursor, placement epoch and recovery generation.

**Alternatives and consequences:** Socket-only delivery cannot recover missed final events or database restoration.

**Acceptance / revisit:** M3/M7 disconnect, missed hint and restore tests.

### ADR-C22 — Attention and notifications

**Status:** Conditional. **Sources:** Documents 14,18.

**Decision:** Read state monotonic per user, count actual eligible messages; follow/mute separate from permissions; inbox/outbox/push optional.

**Alternatives and consequences:** Every message as durable notification creates duplication and noise.

**Acceptance / revisit:** M8 approve unread behavior; E3 push privacy and delivery tests.

### ADR-C23 — AI architecture and publication

**Status:** Deferred. **Sources:** Documents 15.

**Decision:** On-demand retrieval first, provider adapter, bounded inputs, private proposals and human publication; no autonomous domain writes initially.

**Alternatives and consequences:** Automatic publishing and unrestricted external provider transfer threaten evidence quality and confidentiality.

**Acceptance / revisit:** E4 owner provider and publication policy; groundedness and disclosure evaluation.

### ADR-C24 — AI proactive automation

**Status:** Deferred. **Sources:** Documents 15.

**Decision:** Secretary-style monitoring after validated on-demand workflow; attention budgets separate from compute quotas.

**Alternatives and consequences:** Proactive alerts can overwhelm staff; expert discovery must not become employee scoring.

**Acceptance / revisit:** E5 measured usefulness, opt-out and notification budget tests.

### ADR-C25 — Deployment and recovery

**Status:** Proposed. **Sources:** Documents 16.

**Decision:** Single Linux host, Compose, Caddy, private database/storage, coherent quiesced backup and encrypted off-host copies.

**Alternatives and consequences:** Multi-host orchestration adds complexity; independent uncoordinated backups risk missing evidence.

**Acceptance / revisit:** M7 actual restore, session revocation, recovery generation and release rollback drill.

### ADR-C26 — Quality gates

**Status:** Proposed. **Sources:** Documents 17,18.

**Decision:** Real PostgreSQL integration, deterministic concurrency, browser automation, physical-device pilot, no critical integrity/security waivers.

**Alternatives and consequences:** Mock-only tests and coverage percentages cannot prove transactional correctness.

**Acceptance / revisit:** All milestones; record build and test evidence.

### ADR-C27 — Development sequencing

**Status:** Proposed. **Sources:** Documents 18.

**Decision:** Dependency-ordered vertical slices, acceptance-driven milestones, optional extensions separately gated.

**Alternatives and consequences:** Horizontal subsystem development delays feedback; calendar estimates without baseline are unreliable.

**Acceptance / revisit:** M0 owner approval; update roadmap on measured effort.

## 5. Cross-document reconciliation queue

These are proposed resolutions, not silently applied amendments. A contract refinement may be compatible without being an actual contradiction. Confirm the precise implementation against the source before accepting a resolution.

| ID | Documents | Tension or refinement | Proposed resolution | Gate |
|---|---|---|---|---|
| REC-01 | 01, 03, 18 | Open-source requirement vs unspecified exact license | Resolved by ADR-C02 | M0 |
| REC-02 | 02, 04, 06 | Eager/lazy creation and article cardinality | Eager one primary article and conversation; atomic creation | M2 |
| REC-03 | 04, 11 | Workspace-wide access draft vs conditional scoped ACL | Owner selects before customer data; no implicit fallback | M1 |
| REC-04 | 04, 11, 13 | Structural locking and later authorization guards | Document one lock order and test every mutation path | M1/M2 |
| REC-05 | 04, 05, 13 | Immutable messages vs mutable placement | Define immutable authored fields, placement fields and origin separately | M3/E2 |
| REC-06 | 05, 07, 08 | Multiple message permalink forms | Canonical long route and alias; stable ID lookup | M3 |
| REC-07 | 04, 06 | Article command receipt extension | Integrate receipt schema or explicitly choose alternative retry contract | M4 |
| REC-08 | 06, 07, 11 | Source references vs audience disclosure | Publication service validates complete source set and target audience | M5 |
| REC-09 | 05, 12 | Text-only nonempty body vs media-only message | Before MVP, a schema migration permits empty body only with committed media | M7 |
| REC-10 | 04, 10 | Execution fields and optional structured tables | Adopt optional module only after scope decision; avoid parallel status representations | M8/E1 |
| REC-11 | 05, 13, 14 | High-water cursor cannot detect removed rows | Placement epoch for relocation; recovery generation for restore | E2/M7 |
| REC-12 | 04, 05, 14 | No durable outbox vs durable delivery | No outbox for lossy hints; add transactional outbox for durable jobs | E3 |
| REC-13 | 08, 11, 12 | Offline convenience vs private caching | Static-only baseline; explicit protected offline design if approved | M7/M8 |
| REC-14 | 09, 11, 13 | Search index visibility after permission or placement changes | Authorize against current canonical placement and permissions; invalidate stale views | M6/E2 |
| REC-15 | 12, 16 | Files and database have separate durability | Quiesce writers and capture coherent backup manifest | M7/M8 |
| REC-16 | 07, 15 | AI proposal vs published revision | Separate private proposal, human review, normal publication transaction | E4 |
| REC-17 | 01, 11, 14, 15 | Deferred notification rate limiting vs security throttling | Security limits core; AI attention budget deferred | M1/E5 |
| REC-18 | 14, 18 | Unread/inbox release boundary | Basic synchronization core; unread pilot candidate; inbox optional | M0/M8 |
| REC-19 | 08, 17, 18 | Numerical UX/performance targets | Adopt one measured acceptance profile and workload; no claim of benchmark | M7 |
| REC-20 | 16, 17 | Backup objectives vs actual recoverability | Owner approves RPO/RTO and demonstrates restore under agreed workload | M7 |

## 6. Owner decision gates

Ask only decisions needed for the next milestone. Do not force the owner to review every low-level SQL index before approving a prototype. Delegated engineering choices should explicitly state their boundaries.

| Gate | Required decision | Recommended default / question | Consequence if unresolved |
|---|---|---|---|
| M0 | Name, stack, release scope | Review prototype stack and remaining scope | No public release; reversible prototype only if authorized |
| M1 | Customer confidentiality | Can every employee read every customer project? | No real customer data |
| M1 | Account recovery, administrator, retention | Named operator, individual accounts, exceptional redaction procedure | No production accounts |
| M2 | Hierarchy and archive | Single parent, one primary article/discussion, no silent subtree archive | No irreversible schema choice |
| M3 | Message correction and retention | New correction messages, explicit exceptional redaction | No production messaging |
| M4 | Editor and revision behavior | Explicit save, full snapshots, conflict preservation | No final publication UX |
| M5 | Marker and cross-project curation | Shared markers, same-item promotion initially | No cross-scope publication |
| M6 | Search behavior | Current article default, archive included, literal technical codes evaluated | No search release gate |
| M7 | Hosting, recovery, devices, release authority | Confirm actual server and supported browser matrix; test restoration | No production deployment |
| M7 | Media limits and supported formats | Validate all required types, privacy and recovery | No MVP release |
| M8 | Unread and execution scope | Article-first; approve only needed structured features | No optional module activation |
| E2 | Migration disclosure and reversal | Same audience, explicit selection and audited compensating move | No migration feature |
| E3 | Push and notification policy | Generic previews, opt-in, mute independent of access | No push delivery |
| E4 | AI provider, transfer, retention and review | No silent external fallback; proposal-only initially | No real-data AI calls |
| E5 | Proactive AI and attention budgets | Opt-in, bounded, explainable notifications | No autonomous monitoring |

## 7. Decision workflow for coding agents

Before a work package, inspect repository state, accepted decisions, current migrations, feature flags and test results. Identify applicable consolidated and local ADRs. If a decision is open, propose the smallest reversible experiment or ask the owner. Do not mark a proposal accepted yourself.

Use the following template for a new record:

```markdown
# ADR-XXXX — Title
Status: Proposed
Date: YYYY-MM-DD
Owner / delegated approver: pending
Scope and milestone:
Requirements and source passages:
Context and observed evidence:
Options considered:
Recommended decision:
Security, data, UX and operational consequences:
Migration and rollback strategy:
Acceptance tests and evidence:
Revisit trigger:
Supersedes / superseded by:
Approval record: pending
```

For an accepted decision, retain the original proposal, append the actual approval date and approver, link the approval evidence, and update affected requirements, schema contracts, APIs, UI, tests and roadmap in the same reviewed change. A schema change needs forward migration, compatibility analysis and recovery plan; a rollback may require restoration rather than reversing SQL. Record whether a feature flag is merely hiding UI or actually preventing server-side execution.

### Example: confidentiality decision (not approved)

If the owner requires customer separation, choose the scoped ACL branch of Document 11. Before enabling it, test ancestor inheritance, restricted descendants, search counts, source previews, attachment downloads, WebSocket subscriptions, notification payloads, archive access and concurrent permission revocation. Existing workspace-wide data must be classified before migration. If the owner instead approves workspace-wide access, document that this is a single trusted company boundary, not public access, and retain workspace isolation and session checks. Neither choice authorizes exporting customer data to external AI providers.

### Example: adding persistent offline drafts (not approved)

Collect evidence of actual failed sends and lost drafts during the pilot. Compare an explicit local queue with simpler retry UX. Define account-bound storage, logout cleanup, shared-device risk, storage limits, conflict behavior and service worker upgrade handling. Require physical-device tests with suspension and account switching. Do not claim encryption protects data from a script executing in the same origin. Accept only after the usability benefit outweighs the confidentiality and lifecycle burden.

## 8. Release and verification rules

Maintain a release manifest with accepted ADR IDs, enabled features, commit, schema version, image digest, test report, known limitations, backup and recovery generation, operator and approval. Every enabled conditional feature needs its own test gate. Proposed performance numbers are targets, not measurements. No unresolved critical integrity or authorization defect may be waived merely to meet a milestone.

At each milestone review, check that all accepted decisions have implementation evidence; deferred features remain disabled; open decisions have explicit owners and gates; and all newly discovered inconsistencies are recorded. Treat generated SQL and API examples as reference material until integrated and tested. Do not run destructive operations against production to verify examples.

## 9. Source decision inventory

The following inventory extracts the explicit decision rows from the existing handover documents. It preserves local identifiers and source wording for traceability. It is not a second approval register. The final column in a source row may be a status, rationale or revisit trigger depending on the original table; consult the source heading for its meaning. Every extracted row remains subject to the status rules above. Rows are grouped by document, not deduplicated across subsystems.

### 02-information-architecture.md

| Local ID | Source decision / details |
|---|---|
| OD-001 | Universal work item vs specialized entities — Universal container; add specialization only on evidence of need — 02/04 |
| OD-002 | Primary hierarchy — Single parent, cross-links for other relationships — 02/04 |
| OD-003 | Article/conversation cardinality — One primary of each; independent IDs — 04/05/06 |
| OD-004 | Eager vs lazy creation — Eager if inexpensive; otherwise virtual empty state — 04 |
| OD-005 | Workspace and tenancy — Single-company deployment with explicit namespace — 03/11 |
| OD-006 | Permission inheritance and moves — Explicit conservative policy; no silent access expansion — 11 |
| OD-007 | Message edits/deletion — Immutable text initially; controlled redaction policy — 05/11 |
| OD-008 | Article title vs work-item title — One visible subject title initially — 06/08 |
| OD-009 | Tags and marker vocabulary — Flat optional tags; separate curation marker — 07/09 |
| OD-010 | Structured execution tracking — Article first; structured actions/blockers for aggregate need — 10 |
| OD-011 | Message placement storage — Current membership field; separate content invariants — 04/05/13 |
| OD-012 | Archival and descendant behavior — Preserve evidence; explicit subtree policy — 04/11 |
| OD-013 | Source reference granularity — Revision-level associations and inline links — 06/07 |
| OD-014 | MVP media confirmed, document types and limits open — 12/18 |
| OD-015 | AI actor and approval semantics — Defer; preserve human authorship and source boundaries — 15 |
| OD-016 | Personal vs shared bookmarks — Distinct semantics if both needed — 07 |
| OD-017 | Cross-scope evidence and migration — Restrict until explicit disclosure policy exists — 11/13 |

### 03-technical-architecture.md

| Local ID | Source decision / details |
|---|---|
| ADR-03-01 | Modular monolith — Draft — Independent scaling or team ownership demonstrably needed |
| ADR-03-02 | TypeScript + React + Fastify — Draft — Team expertise or prototype evidence favors alternative |
| ADR-03-03 | PostgreSQL + typed SQL — Draft — Constraint/query needs not met |
| ADR-03-04 | REST commands + WebSocket events — Draft — Measured transport limitations |
| ADR-03-05 | Same-origin PWA, standalone — Confirmed direction — Native capability gap |
| ADR-03-06 | Markdown snapshots — Draft — Editing requirements cannot round-trip |
| ADR-03-07 | Local storage adapter initially — Draft — Media volume or multi-host requirement |
| ADR-03-08 | Single-company deployment with explicit workspace namespace — Draft — Multi-tenant product requirement |
| ADR-03-09 | PostgreSQL sessions — Draft — Identity integration or scaling need |
| ADR-03-10 | No mandatory Redis/broker/graph DB — Draft — Measured workload or delivery requirement |
| ADR-03-11 | PostgreSQL full-text search first — Draft — Search quality/scale failure |
| ADR-03-12 | AI and pgvector optional later — Deferred — Validated manual workflow |
| ADR-03-13 | Discussion migration later; stable IDs now — Confirmed direction — Post-MVP prioritization |
| ADR-03-14 | Full offline outbox — Open — Field connectivity tests |
| ADR-03-15 | Exact project license — AGPL-3.0-or-later — ADR-C02 |

### 04-database-architecture.md

| Local ID | Source decision / details |
|---|---|
| ADR-04-01 UUID application generation | Draft — Runtime library/version selection |
| ADR-04-02 Workspace composite FKs | Draft — Tenant model change |
| ADR-04-03 Eager primary containers | Draft — Need for multiple articles/discussions |
| ADR-04-04 Workspace structural lock | Draft — Measured contention or scoped ACL |
| ADR-04-05 Linear full article snapshots | Draft, consistent with agreed direction — Branch proposals or measured storage pressure |
| ADR-04-06 Immutable message body | Open policy, draft default — Approved editing/redaction rules |
| ADR-04-07 Placement fields on messages | Draft — Migration implementation complexity |
| ADR-04-08 Typed evidence FKs | Draft — New evidence types |
| ADR-04-09 Workspace-wide access | Open, approval required — Confidentiality requirements |
| ADR-04-10 PostgreSQL FTS simple config | Draft — Search quality tests |
| ADR-04-11 No durable outbox initially | Draft — Reliable asynchronous delivery requirement |
| ADR-04-12 External file bytes | Draft — MVP storage review |
| ADR-04-13 No pgvector in core | Deferred — Concrete AI retrieval use case |

### 05-messaging.md

| Local ID | Source decision / details |
|---|---|
| ADR-05-01 | REST durable writes; WebSocket hints — Draft, inherited |
| ADR-05-02 | Immutable text; corrections as new messages — Draft, retention open |
| ADR-05-03 | Per-conversation bigint sequence — Draft, inherited |
| ADR-05-04 | Actor/workspace-scoped client UUID and digest — Draft, inherited |
| ADR-05-05 | Plain text, 16 KiB body limit — Proposed |
| ADR-05-06 | One primary discussion per work item — Draft, inherited |
| ADR-05-07 | In-memory pending queue only — Proposed core |
| ADR-05-08 | Periodic reconciliation plus live hints — Proposed |
| ADR-05-09 | Author-only request ID in DTO — Proposed |
| ADR-05-10 | Stable message context endpoint — Proposed |
| ADR-05-11 | Replay requires read access, not write access — Proposed clarification |
| ADR-05-12 | No durable receipts, typing or presence initially — Proposed |

### 06-articles-and-revisions.md

| Local ID | Source decision / details |
|---|---|
| ADR-06-01 | Full immutable snapshots — Draft agreed direction |
| ADR-06-02 | Markdown canonical content — Draft |
| ADR-06-03 | One eager primary article, work-item title separate — Proposed in 04 |
| ADR-06-04 | Explicit save, no automatic published revisions — Proposed |
| ADR-06-05 | Optional change note; note-only no-op — Proposed |
| ADR-06-06 | Typed source set plus inline stable links — Proposed refinement |
| ADR-06-07 | Durable article command receipts — New proposal requiring schema review |
| ADR-06-08 | In-memory drafts initially — Proposed; pilot risk |
| ADR-06-09 | Audience-subset disclosure rule for scoped ACLs — Proposed; policy unresolved |
| ADR-06-10 | Bounded on-demand diff — Proposed |
| ADR-06-11 | Restore as new revision — Draft agreed direction |
| ADR-06-12 | AI proposals separate from published chain — Deferred proposal |
| ADR-06-13 | Historical retention/redaction — Open |

### 07-knowledge-curation.md

| Local ID | Source decision / details |
|---|---|
| KC-D01 | Shared important/review markers, no personal bookmarks initially — Draft from 04 |
| KC-D02 | Explicit set/remove rather than toggle — Proposed |
| KC-D03 | Temporary client-side selection, no promotion table — Proposed |
| KC-D04 | Reuse article publication service — Required consistency |
| KC-D05 | Review marker removal separate from publication — Proposed |
| KC-D06 | Same-work-item promotion first; cross-scope restricted — Proposed pending 11 |
| KC-D07 | Inline links plus complete structured source set — Draft from 06 |
| KC-D08 | Current backlinks first; historical optional — Proposed |
| KC-D09 | Canonical `/messages/:id` UI route with `/m/:id` alias — Proposed reconciliation |
| KC-D10 | Workspace review view optional in initial vertical slice — Proposed |
| KC-D11 | No claim-level database or mandatory editorial template — Proposed |
| KC-D12 | AI proposals, media citations and migration deferred — Established direction |

### 08-frontend-ux-pwa.md

| Local ID | Source decision / details |
|---|---|
| FE-D01 | React/Vite/TypeScript, React Router, TanStack Query — Proposed from 03 |
| FE-D02 | Responsive shared shell, discussion-first mobile — Draft |
| FE-D03 | Article above discussion, collapsible / dedicated reader — Draft |
| FE-D04 | `/messages/:id` canonical, `/m/:id` alias — Proposed reconciliation of 05–07 |
| FE-D05 | Explicit send, Ctrl/Cmd+Enter shortcut — Proposed |
| FE-D06 | In-memory drafts and pending intents — Proposed MVP minimum |
| FE-D07 | Static-only service worker caching — Proposed security baseline |
| FE-D08 | Standalone manifest, normal OS navigation — Confirmed direction |
| FE-D09 | No forced service worker activation while dirty — Proposed |
| FE-D10 | Plain Markdown editor with preview — Proposed |
| FE-D11 | Indonesian/English localization — Proposed; confirm |
| FE-D12 | WCAG 2.2 AA target — Proposed |
| FE-D13 | Numerical performance and scroll thresholds — Provisional, measure |
| FE-D14 | Native wrappers, durable offline, migration and AI — Deferred |

### 09-search-and-discovery.md

| Local ID | Source decision / details |
|---|---|
| SD-ADR-01 | PostgreSQL lexical search — Avoid separate engine and synchronization |
| SD-ADR-02 | `simple` configuration — Mixed technical language; evaluate stemming later |
| SD-ADR-03 | Canonical table queries — Immediate visibility, no projection lag |
| SD-ADR-04 | Current article only by default — Avoid obsolete conclusions |
| SD-ADR-05 | Separate result types — Preserve evidence and meaning |
| SD-ADR-06 | Deterministic heuristic ranking — Transparent, inexpensive baseline |
| SD-ADR-07 | Keyset pagination — Bounded live traversal |
| SD-ADR-08 | No default total count — Avoid expensive aggregation and disclosure risk |
| SD-ADR-09 | Explicit literal mode candidate — Technical punctuation and identifiers |
| SD-ADR-10 | No private persistent cache — Shared-device privacy |
| SD-ADR-11 | Archived content included by default — Reuse historical technical knowledge |
| SD-ADR-12 | pgvector deferred — Evaluate lexical baseline first |
| SD-ADR-13 | Read-only POST API — Avoid raw API query strings in routine logs |

### 10-project-execution-tracking.md

| Local ID | Source decision / details |
|---|---|
| ET-ADR-01 | Article-only baseline; structured module optional — Scope approval needed |
| ET-ADR-02 | Optional execution profile — Proposed |
| ET-ADR-03 | Separate action and blocker semantics — Proposed |
| ET-ADR-04 | Shared physical record table with strict kind — Proposed refinement to 04 |
| ET-ADR-05 | Derive blocker indicator; no separate blocked enum — Proposed |
| ET-ADR-06 | No implicit hierarchy dependencies or completion cascade — Proposed |
| ET-ADR-07 | Explicit transitions with version checks and receipts — Proposed |
| ET-ADR-08 | Reuse audit events for transition history, not full text history — Proposed |
| ET-ADR-09 | Live execution panel separate from Markdown — Proposed |
| ET-ADR-10 | Direct authorized queries, no stored roll-up counters — Proposed |
| ET-ADR-11 | Optional assignment and due date — Proposed |
| ET-ADR-12 | Historical timeline before scheduling engine — Deferred proposal |

### 11-authentication-and-security.md

| Local ID | Source decision / details |
|---|---|
| ADR-11-01 | Individual local accounts; no public registration — Draft |
| ADR-11-02 | Argon2id password hashes — Draft |
| ADR-11-03 | Opaque PostgreSQL sessions, secure cookie — Draft |
| ADR-11-04 | Exact Origin + session CSRF token — Draft |
| ADR-11-05 | Workspace admin/member baseline — Conditional approval |
| ADR-11-06 | Scoped inherited allow-only ACL if required — Conditional |
| ADR-11-07 | Conservative structural audience-subset rule — Conditional |
| ADR-11-08 | User/session/workspace transaction guards — Draft refinement |
| ADR-11-09 | Separate global security events — Draft schema extension |
| ADR-11-10 | Operator-mediated recovery — Draft |
| ADR-11-11 | No persistent authenticated PWA cache — Draft |
| ADR-11-12 | RLS optional, not baseline — Draft |
| ADR-11-13 | Append-only audit, no tamper-proof claim — Draft |
| ADR-11-14 | Security throttling in MVP — Draft |

### 12-attachments-and-multimedia.md

| Local ID | Source decision / details |
|---|---|
| ADR-12-01 | Private filesystem first — Object storage later; simpler single-server deployment |
| ADR-12-02 | Immutable original — Compression replacement loses evidence |
| ADR-12-03 | Separate upload and publication — Avoid long message transactions |
| ADR-12-04 | Intent plus raw PUT — Resumable protocol later if needed |
| ADR-12-05 | Fenced upload attempts — Prevent stale writer races |
| ADR-12-06 | Authenticated streaming — Signed URLs have revocation window |
| ADR-12-07 | Explicit derivative records — Preserve provenance and regeneration |
| ADR-12-08 | No global deduplication — Simpler confidentiality and lifecycle |
| ADR-12-09 | Media-only invariant — Required for natural field reports |
| ADR-12-10 | No persistent offline queue initially — Privacy and platform complexity |
| ADR-12-11 | Reference-aware cleanup — Historical evidence must survive |
| ADR-12-12 | Coordinated backup — SQL and files are separate durability domains |

### 13-discussion-migration.md

| Local ID | Source decision / details |
|---|---|
| MIG-ADR-01 | Post-MVP feature — Confirmed scope; MVP only preserves compatibility |
| MIG-ADR-02 | Update placement columns — Avoid copying content or premature placement table |
| MIG-ADR-03 | Immutable origin conversation — Original send retry authorization cannot recover hash input |
| MIG-ADR-04 | Explicit bounded selection — Avoid moving newly arrived or unrelated messages |
| MIG-ADR-05 | Append at destination — Preserve monotonic sequence and cursor semantics |
| MIG-ADR-06 | Typed source notice — Avoid forged human messages and duplicate evidence |
| MIG-ADR-07 | Same access boundary initially — Avoid unreviewed declassification or broken citations |
| MIG-ADR-08 | Exclusive workspace guard — Simpler dependency and permission race protection |
| MIG-ADR-09 | Durable placement epoch — Recover removals despite missed events |
| MIG-ADR-10 | Header as command receipt — Atomic idempotency without separate receipt table |
| MIG-ADR-11 | Compensating reversal — Preserve audit history and never reuse sequences |
| MIG-ADR-12 | No automatic reply closure — Prevent unexpectedly broad moves |
| MIG-ADR-13 | Atomic extraction — Avoid orphan work items on failed move |
| MIG-ADR-14 | No automatic article updates — Maintain distinction between evidence and curation |

### 14-notifications-and-sync.md

| Local ID | Source decision / details |
|---|---|
| NS-ADR-01 | REST authoritative, socket hints lossy — Avoid durable replay infrastructure for core |
| NS-ADR-02 | Separate verified and read cursors — Different semantics and ownership |
| NS-ADR-03 | Monotonic prefix read state — Compact storage; no per-message receipts |
| NS-ADR-04 | Count actual current rows — Handles own messages, gaps, migration |
| NS-ADR-05 | Separate preferences from participation — Avoid accidental ACL or auto-follow semantics |
| NS-ADR-06 | Follow/mute independent of socket subscription — Active views stay live |
| NS-ADR-07 | Poll visible views as recovery — Handles lost final hint and restarts |
| NS-ADR-08 | Targeted inbox optional — Avoid duplicating every chat message |
| NS-ADR-09 | Transactional outbox only when needed — Durable external work without broker |
| NS-ADR-10 | Generic push previews — Minimize lock-screen disclosure |
| NS-ADR-11 | Placement epoch before migration — Detect removals missed by high water |
| NS-ADR-12 | No AI attention budgets in MVP — Explicit user scope decision |

### 15-ai-and-knowledge-automation.md

| Local ID | Source decision / details |
|---|---|
| AI-ADR-01 | AI optional and post-MVP — Established scope |
| AI-ADR-02 | Manual trigger before proactive monitoring — Proposed |
| AI-ADR-03 | Lexical retrieval and bounded direct context before vectors — Proposed |
| AI-ADR-04 | No model tools or autonomous domain writes initially — Proposed conservative policy |
| AI-ADR-05 | Human publisher, separate AI provenance — Proposed; approval policy previously open |
| AI-ADR-06 | All contributing inputs constrain output audience — Required conservative disclosure |
| AI-ADR-07 | One provider adapter initially; no silent external fallback — Proposed |
| AI-ADR-08 | PostgreSQL-backed jobs with leases and attempt accounting — Draft |
| AI-ADR-09 | Embedded source handles resolved by server — Draft |
| AI-ADR-10 | Private generated material by requester initially — Proposed |
| AI-ADR-11 | Versioned derived embeddings, no graph database — Draft/deferred |
| AI-ADR-12 | Expert discovery with reasons, no employee scoring — Proposed/deferred |
| AI-ADR-13 | Attention budgets independent of provider cost quotas — Deferred |
| AI-ADR-14 | No automatic migration/action completion/publication — Recommended |

### 16-deployment-and-operations.md

| Local ID | Source decision / details |
|---|---|
| OPS-ADR-01 | Single Linux host + Compose — Measured availability/capacity need |
| OPS-ADR-02 | Same-origin Caddy proxy — Deployment requirements change |
| OPS-ADR-03 | Private PostgreSQL and filesystem — Multi-host/storage need |
| OPS-ADR-04 | Pinned immutable release artifacts — Always retain reproducibility |
| OPS-ADR-05 | Separate runtime/migration/backup roles — Security model changes |
| OPS-ADR-06 | Quiesced coherent backup initially — Backup window exceeds tolerance |
| OPS-ADR-07 | Encrypted off-host recovery sets — Always retain independent recovery |
| OPS-ADR-08 | Planned downtime for migrations — Availability objective tightens |
| OPS-ADR-09 | Restore revokes sessions and changes recovery generation — Always retain recovery safety |
| OPS-ADR-10 | Simple metrics and independent alerts — Observability needs grow |
| OPS-ADR-11 | Optional workers isolated from core — Measured contention |
| OPS-ADR-12 | No mandatory proprietary runtime services — Product direction changes |

### 17-testing-and-quality-assurance.md

| Local ID | Source decision / details |
|---|---|
| QA-ADR-01 | Real PostgreSQL integration — Verify actual constraints and locks |
| QA-ADR-02 | Stable requirement/test IDs — Traceability across handover documents |
| QA-ADR-03 | Deterministic barriers for race tests — Reproducible interleavings |
| QA-ADR-04 | Independent security matrix — Prevent indirect disclosure |
| QA-ADR-05 | Physical device gate for pilot — Browser emulation insufficient |
| QA-ADR-06 | Fault injection on disposable infrastructure — Verify recovery without production risk |
| QA-ADR-07 | Conditional feature gates — Preserve MVP independence |
| QA-ADR-08 | Restore drill before release — Backup success is insufficient |
| QA-ADR-09 | Fake AI provider in CI — Determinism and confidentiality |
| QA-ADR-10 | No S0/S1 waivers — Protect integrity and confidentiality |

## 10. Handover completion and limitations

This register contains 27 consolidated decision records, 20 reconciliation items, 15 owner decision gates and 209 extracted local decision rows. The inventory was generated from explicit table rows in Documents 01–18, including Document 15 from its original scratch path. Documents 01 and 18 contribute open decisions and gates rather than local ADR tables. Selected decision sections and open questions were inspected directly; this is not an exhaustive line-by-line semantic audit of all specifications. Document 00 was not available as a standalone file. No source document was changed. No application code, SQL, migrations, security tests or performance benchmarks were executed.

The immediate next step is M0: place the handover documents under version control, review the owner decision gates, reconcile accepted contracts and initialize a minimal working repository. The 20-document handover series is complete as a draft specification set, not as an approved or implemented product.
