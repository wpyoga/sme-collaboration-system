# 18 — Implementation Roadmap

**Status:** Draft engineering handover; not an approved schedule or evidence of implementation.  
**Audience:** Product owner, development agents, maintainers and pilot supervisors.  
**Dependencies:** Documents 01–17; decision reconciliation in Document 19.

## 1. Purpose and delivery strategy

Build a single daily communication and institutional knowledge system for industrial service teams. A technician must be able to report an observation with approximately the friction of a chat application. A supervisor must be able to turn that discussion into a durable, navigable article without destroying original evidence. A colleague returning to an investigation after several months must recover its context without reading the entire chat.

The implementation unit is a vertical slice: schema, service, authorization, API, UI, tests and operational behavior delivered together. Avoid building a generic task manager, messaging platform or AI framework in anticipation of unspecified requirements. The architecture is a modular monolith, not a collection of independently deployed microservices.

Decision vocabulary: **Confirmed** denotes established product direction; **Draft** denotes a recommended implementation requiring approval; **Open** denotes a choice that must be resolved before its affected milestone; **Deferred** denotes functionality not required by MVP-core. All milestone names, sequencing and estimates in this document are Draft. No milestone is represented as completed.

## 2. Release boundaries and decision gates

| Capability | MVP-core | Operational pilot | Later |
|---|---|---|---|
| Identity, access, audit | Required | Harden | Optional external identity |
| Nested work items and cross-links | Required | Refine | Advanced organization |
| Text discussion, stable links, retry | Required | Field validation | Migration |
| Article revisions and evidence | Required | Refine | AI proposals |
| Lexical search | Required | Tune | Semantic retrieval |
| Basic responsive PWA | Required | Physical devices | Optional offline extensions |
| Unread/follow/mute | Candidate | Decide before rollout | Push/inbox extensions |
| Open actions and blockers | Article baseline | Structured module conditional | Timeline/dependencies |
| Photos, voice notes and video | Required | Field validation | Editing, transcription and photo analysis |
| Other documents | Conditional | Review | Advanced processing |
| Deployment and tested recovery | Required | Operational drills | HA if justified |
| Discussion migration | Stable identity prerequisites | Not required | Explicitly requested later |
| AI and proactive secretary | None | None required | Incremental opt-in |

A text-only build is an intermediate step, not proof that WhatsApp can be replaced. Do not force technicians into duplicate reporting simply to declare the pilot successful. Agree a cutover and fallback policy with supervisors.

Before milestone M1, resolve whether every member may read every customer project. Workspace-wide visibility is simpler but unacceptable if customer confidentiality requires isolation. If scoped ACLs are required, implement and test them before any real customer data enters the system. Do not postpone an access-control requirement as a cosmetic enhancement.

Before pilot: confirm devices, media limits, weak-network expectations, unread behavior, deployment access method, retention, recovery objectives, support ownership and training. Before optional modules: approve their scope and feature-specific decisions in the relevant handover.

## 3. Dependency graph and critical path

```text
M0 decisions + repository + CI + real PostgreSQL
  -> M1 identity + authorization + workspace
    -> M2 hierarchy + item/article/conversation creation
      -> M3 text messaging + reconnect + stable links
      -> M4 article revision + conflict handling
        M3 + M4 -> M5 manual curation + evidence
        M2 + M3 + M4 + M5 -> M6 search + navigation
        M1..M6 -> M7 media + mobile/PWA + core release/recovery
          -> M8 field validation + unread as approved
          -> M9 field pilot + stabilization
            -> E1 structured execution (conditional)
            -> E2 migration
            -> E3 push/inbox (conditional)
            -> E4 AI on-demand -> E5 proactive AI
```

Deployment and testing are continuous tracks beginning at M0, not work deferred until M7. M3 and M4 can be developed in parallel only after agreeing transaction boundaries and transport contracts. A small team or one coding agent should generally serialize changes to shared migrations. M8 media may begin before M7 if the core invariants are already stable; its feature flag must not compromise core acceptance.

## 4. Repository and agent operating contract (M0)

Use the Document 03 repository structure: `apps/web`, `apps/server`, `packages/contracts`, `packages/test-support`, `db/migrations`, `deploy`, `tests/e2e`, `docs`. Proposed stack: React/Vite/TypeScript, Node LTS/Fastify/Kysely, PostgreSQL, pnpm, Docker Compose, Caddy. Pin compatible versions after checking upstream support and licensing; no specific current versions are asserted here.

Create an `AGENTS.md` in the repository with the following rules:

- Read the relevant handover sections and current code before changing behavior. Treat draft recommendations as proposals, not permission to invent product policy.
- Keep a single authoritative migration history; never edit an applied production migration. Generate a new migration for changes.
- Business rules live in the owning module; transport contracts are browser-safe and separate from database rows.
- Authorize every read, write, direct link and event subscription on the server. No frontend-only access control.
- Preserve stable IDs, immutable evidence, historical authorship and revision history. Do not silently overwrite a conflicting draft.
- Use HTTP for durable commands; WebSocket events are hints. Retry commands with their original idempotency keys where required.
- Run targeted tests and the required regression gates. Report actual results, not intended commands or fabricated coverage.
- Never use production customer data, credentials or real attachments as test fixtures. Do not deploy or perform destructive actions without explicit authorization.
- Keep changes small enough for review. Record schema/API compatibility, unresolved decisions and operational effects.

Suggested scripts (names are contracts to implement, not commands already available):

```sh
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test:unit
pnpm test:integration
pnpm test:e2e
pnpm build
```

M0 deliverables: workspace package configuration, lockfile, strict TypeScript, formatter/linter, CI workflow, disposable PostgreSQL environment, migration runner, synthetic fixtures, configuration validation, health endpoint, initial container build, architecture dependency checks and a README that starts a clean development instance. Create a decision register and requirement-to-test mapping before feature work. Do not commit placeholder secrets.

**Exit:** clean checkout builds; fresh database migrates; CI exercises a real PostgreSQL transaction; no hidden local dependency; reproducible development startup; owner resolves access scope and confirms the proposed stack. A passing empty test suite is not sufficient.

## 5. Identity and security foundation (M1)

Implement Document 11 local individual accounts, workspace membership, administrator/member capabilities, opaque server-backed sessions, Argon2id password hashes, secure cookies, CSRF controls, session expiry/revocation and authentication throttling. Use the final reconciled schema from Documents 04 and 11. Account provisioning and recovery must be operable without an external email provider. Never delete historical authors when disabling an account.

Work packages:

| ID | Deliverable | Verification |
|---|---|---|
| M1-A | Identity/membership/session migrations | constraints and upgrade test |
| M1-B | Bootstrap administrator command | one-time safe provisioning; no default password |
| M1-C | Login/logout/session and recovery | invalid, expired, revoked, throttled cases |
| M1-D | Authorization service and transaction guard | direct access and concurrent revocation tests |
| M1-E | Login UI and account administration | browser smoke and disabled account behavior |
| M1-F | Audit and security events | no secrets; restricted access; immutable history |

If project ACLs are selected, implement the policy evaluator, grant administration, inherited visibility and cross-boundary evidence policy alongside M2. Do not ship an unrestricted real-data deployment while ACL work is pending. Audit records must not be exposed as a side channel to unauthorized users. Record authorization denial without leaking protected object details.

**Exit:** unauthorized access fails closed; account disable revokes access; no secrets in logs; security tests exercise actual endpoints; session and permission behavior is documented. AC-009 is only fully satisfied after all later endpoints have been tested.

## 6. Work-item hierarchy and navigation (M2)

Implement the universal work-item model: workspace, single parent, title, one article and one conversation. Use composite workspace foreign keys, transactional creation, stable UUIDs, hierarchy cycle prevention and explicit archive semantics. Cross-links are relationships, not scheduling dependencies. A parent may contain multiple levels of subprojects without requiring predefined project types.

Build the work-item tree, breadcrumb navigation, creation dialog, item view shell, related items and archive UI. Mobile defaults to discussion; desktop supports article and discussion side by side. A work-item creation transaction must either create all required companion records or none. Use the workspace hierarchy lock defined in Document 04; ensure concurrent parent moves cannot create cycles. Avoid global locks for ordinary message sends.

Implement archive restrictions and permissions only after reconciling Document 04 with later proposals. Archive means read-only historical access, not completion. Test parent archive with active descendants and concurrent child creation. Do not hard-delete work items through the ordinary UI.

**Exit:** AC-001 passes; nested items and direct routes work after reload; cyclic/cross-workspace parent changes fail; rollback leaves no orphan article or conversation; unauthorized tree nodes and counts are absent. Synthetic fixture: customer → stenter → chain tension investigation, with a related but independent depinning item.

## 7. Messaging vertical slice (M3)

Implement Document 05 text discussion, stable message UUID, per-conversation sequence, original author/time, optional reply, client request ID and request digest. Messages are immutable in MVP-core; corrections are new messages. Preserve original conversation identity as an inexpensive migration prerequisite from Document 13, subject to schema reconciliation. Do not implement migration itself.

Command path:

```text
compose -> allocate clientRequestId -> HTTP POST
 -> authenticate + authorize + validate
 -> transaction: lock conversation, deduplicate, allocate sequence, insert
 -> commit -> return canonical message -> emit WebSocket hint
 -> other clients reconcile via HTTP
```

A network timeout after commit is ambiguous, not proof of failure. Retry with the same request ID and same payload. Reject reuse with a different digest. Use server ordering, not client clock, to establish timeline position. Render pending, failed and committed states distinctly. No background persistent queue until privacy and device-sharing implications are approved. Keep unsent text in memory during transient disconnects and warn on navigation where appropriate.

Implement paginated history, reply anchors, canonical message routes and deep-link resolution. Initial WebSocket connection must authenticate and authorize subscriptions. Reconnect after disconnect or application resume and fetch authoritative history. Polling fallback is acceptable; never promise guaranteed delivery from a socket event.

**Exit:** AC-002 and AC-003 pass; concurrent senders produce unique ordered sequence values; retry after lost response commits exactly one message; unauthorized socket subscription fails; reconnect catches missed messages; stable direct link resolves after reload. Add fault injection immediately before commit and immediately after commit before response.

## 8. Article revisions (M4)

Implement one living article per item, immutable full revision snapshots, current revision pointer, revision number, author/time, base revision and optional change note. Use the Document 06 save contract with optimistic base-revision comparison and transaction locking. Restoring an older revision creates a new revision; it does not move the pointer backward or erase intermediate history.

Deliver article view, editor, save status, revision history, comparison and restore. Select and document a Markdown editor and sanitization strategy consistent with the chosen format; do not add a collaborative rich-text CRDT. Render user content safely, including pasted HTML and malicious links. A stale save returns a conflict with sufficient authorized metadata for the user to compare and reapply changes. Preserve the unsaved draft in memory; never silently replace it with the latest server body.

**Exit:** AC-004 and AC-005 pass; two simultaneous edits cannot silently overwrite each other; restore creates a new snapshot; historical revision remains directly accessible subject to authorization; malicious content cannot execute; archive prevents mutation. Include test for crash after revision insert but before current pointer update.

## 9. Manual curation and evidence (M5)

Implement Document 07 promotion workflow: select or mark a useful message, open the article editor with a reference, write a human-curated finding and commit a new revision with typed evidence associations. Marking a message is not promotion; citation is not verification. Technicians may curate but are not required to classify each message or fill out a ticket form.

Evidence must resolve by stable message or revision ID, not a scroll offset or timestamp. A source association is revision-specific; later article changes must not rewrite historical source lists. Validate source authorization and destination disclosure policy before commit. If a source becomes inaccessible, show an appropriately redacted unavailable state, not its cached excerpt. Prevent publication into a broader audience when the underlying source is restricted; copying source text can itself disclose confidential information.

Provide review markers and a staff review view only to the extent approved for MVP. Prefer explicit selection and manual promotion over automatic classification. Use the article to record current findings, decisions, unresolved questions and blockers. Do not introduce a parallel task system merely to track curation.

**Exit:** AC-006 passes. A supervisor can curate a chain-tension observation, link the original technician report, revise the conclusion after new evidence and still inspect the earlier article and original message. Unauthorized evidence links and cross-boundary publication are rejected. Review state is not mistaken for execution state.

## 10. Search and knowledge discovery (M6)

Implement Document 09 lexical search across authorized work-item titles, current article revisions and messages. Use PostgreSQL full-text search with the proposed `simple` configuration, GIN indexes and parameterized queries. Validate Indonesian/English mixed text and technical identifiers. Literal substring mode using pg_trgm is conditional; do not assume token search handles `C02.D.1`, `Q0.0` or `LM31B(C)` correctly. If literal mode is not included, disclose its absence in the pilot.

Apply authorization before results, counts, excerpts, ranking and pagination are returned. Avoid unbounded queries, unsafe HTML highlighting and stale client caches. Use deterministic keyset pagination with a documented ordering and tie-breaker; results can change as content changes, so do not promise snapshot consistency across independent requests. Search default current article revisions; historical revision browsing remains available through explicit history routes.

**Exit:** AC-007 passes; users can locate a report across nested items, navigate directly to its source, and distinguish article findings from raw discussion. Unauthorized hits do not influence exposed counts or snippets. Measure representative query plans and p95 latency on the Document 17 nominal dataset. No vector database or embedding worker is required.

## 11. Core release and mobile readiness (M7)

Consolidate responsive navigation, standalone PWA manifest, safe static asset caching, application update handling, connectivity indicators, keyboard behavior and accessibility. Do not cache authenticated API responses in the service worker by default. Logout must clear in-memory private state and prevent another account from inheriting it. PWA installation varies by browser and OS; do not claim native-equivalent capabilities.

Deploy a staging instance using Document 16. Configure private PostgreSQL, TLS, secrets, health/readiness, logs, disk monitoring, backup and isolated restore. Use a recovery-generation mechanism so clients discard state from a pre-restore server. After restore, review restored account permissions and revoke sessions before reopening access. Test upgrade from the previous supported schema, not only fresh install.

Run AC-001–010 and applicable AC-011 using article-based blocker information. Validate AC-008 on at least the approved target phone/browser. No open S0/S1 defects. The release owner records all S2 waivers and scope limitations. AC-012 must pass before MVP release.

### 11.1 Required MVP media

The MVP requires text, photos, video, voice notes including general audio, and editing and revision history for the top article. Preserve original files; derived thumbnails and compressed previews are separate. Implement upload intents, private storage, streaming validation, limits, SHA-256, authorization and cleanup as specified in Document 12. Upload before message commit; do not hold database locks while receiving file bytes. Test media-only messages, abandoned uploads, interrupted transfer, duplicate retry, unauthorized download and restore consistency.

Voice recording requires permission handling, supported MIME negotiation, duration/size limits and playback on physical devices. Video may consume disproportionate storage and bandwidth; agree limits before rollout. Resumable transfer and persistent offline upload are not assumed. If the pilot cannot tolerate restarting a large transfer, prioritize resumability rather than masking failure with a spinner.

## 12. Operational pilot increments (M8)

### 12.1 Media

Repeat AC-012 in representative field conditions. Confirm storage and bandwidth assumptions.

### 12.2 Read state and attention

Implement Document 14 basic server-side read cursors and following/muting if approved. Receiving or downloading a message is not reading it. Unread counts count actual eligible records rather than sequence differences. Test multiple devices, self-authored messages, permission revocation and reconnect. Do not make a durable personal inbox, outbox worker or push service mandatory merely to display unread badges.

### 12.3 Execution tracking

Start with article sections for current state, open actions and blockers. If supervisors cannot efficiently find outstanding work across items, approve the structured module from Document 10. It is a separate feature, not a required field on every chat or article. Basic execution tracking is a candidate for pilot, not categorically deferred. Distinguish blockers from actions and archive from completion. Avoid automatic parent completion or scheduling dependencies.

**Exit:** AC-012 passes for every approved media type; device tests pass; storage and backup sizing is reviewed; pilot participants can report observations without supervisor intervention; no new confidentiality or integrity regressions. If a required feature is absent, postpone rollout rather than declaring it optional retroactively.

## 13. Field pilot and stabilization (M9)

Select a small representative group of technicians and supervisors, including at least one user who rotates between customers and one investigation that remains open across several days. Obtain approval before entering real customer information. Define a single source of truth per pilot project and a fallback communication procedure for outages. Avoid dual entry as the normal workflow.

Suggested pilot exercise: technician posts a photo and short observation; another technician adds a measurement; supervisor creates a finding and blocker in the article; the investigation is interrupted; a different technician resumes it using the article and evidence; supervisor closes the blocker and records the outcome. Include weak connectivity and an intentionally misplaced message. Because migration is deferred, the workaround is a link and explanatory correction, not destructive copying or deletion.

Collect baseline and pilot measurements: time to submit a report, failed/retried sends, time to locate an earlier finding, time to recover interrupted context, proportion of findings with evidence, supervisor curation effort, duplicate reporting, storage growth and support incidents. Use medians and distributions where sample sizes permit. Do not infer adoption from message counts alone. Interview users about missing media, navigation and notification behavior. Avoid monitoring employee productivity through private chat analytics.

Proposed pilot duration: two to four working weeks, adjustable based on actual investigations; this is not a delivery promise. Exit requires owner signoff, no unresolved critical defects, verified restore, acceptable field friction and a documented support procedure. A failed pilot should produce a prioritized corrective backlog rather than automatic expansion.

## 14. Post-MVP extension sequence

| Extension | Entry condition | Deliverable and gate |
|---|---|---|
| E1 Structured execution | Article-only tracking insufficient | Profiles/actions/blockers, sources, history, aggregate view; Document 10 tests |
| E2 Discussion migration | Core stable; owner approves disclosure policy | Atomic relocation, notices, stable IDs, placement epoch, reversal; AC-013 |
| E3 Attention extensions | Unread alone insufficient | Optional durable inbox/outbox, push preferences and privacy tests |
| E4 AI on demand | Reliable manual curation and authorized retrieval | Provider adapter, evidence-grounded proposals, human review, evaluation |
| E5 Proactive secretary | E4 useful and safe in pilot | Scheduled monitoring, deduplicated suggestions, notification budgets |
| E6 Advanced discovery | Lexical search demonstrably inadequate | Embeddings/hybrid retrieval, authorization and reindex tests |
| E7 Scale/HA | Measured resource or availability constraint | Evidence-driven infrastructure change and recovery drills |

E2 is an explicit future product requirement, not merely a speculative feature. It must preserve authors, timestamps, attachment associations, replies and citations. Use origin identity and placement epochs; destination sequence is placement order, not original time. Same-access-boundary migration is the conservative initial policy. Undo is a compensating audited operation, not history deletion.

AI remains entirely optional. Do not introduce provider dependencies into core request paths. On-demand proposals must preserve source references, distinguish uncertainty and contradictions, and be reviewed before publication under the proposed policy. Proactive automation is separate from human notifications and must have its own processing budget, deduplication and attention limits. External data transfer requires explicit policy approval; local model licensing and hardware requirements must be checked separately.

## 15. Cross-cutting engineering tracks

**Database:** review every migration for locks, constraints, backfill, data volume, upgrade compatibility and recovery. Prefer additive changes, backfill, validation, then removal only after compatibility window. For optional features, schema presence does not imply enabled endpoints. Avoid destructive schema rollback in production.

**Security:** extend the authorization matrix with each resource type. Include indirect disclosure via search, counts, citations, attachments, notifications, audit and AI. Run negative tests with separate identities and workspaces. Authentication throttling is mandatory security work, distinct from deferred AI notification rate limiting.

**Observability:** structured logs with request IDs, no raw passwords/tokens or message bodies by default; metrics for latency, errors, disk, database pool, socket reconnects, backup age and optional worker backlog. Use bounded cardinality labels. Establish alerts with an accountable operator and a runbook.

**Accessibility and localization:** keyboard navigation, readable focus, meaningful labels, mobile touch targets, Indonesian/English text and UTC storage with local display. Do not use color alone to distinguish pending/failed messages. Test long technical identifiers and mixed-language content.

**Licensing:** verify AGPL-3.0-or-later notices, inventory dependency licenses and container base images, preserve notices, produce SBOM where practical. Self-hosted open-source requirement applies to mandatory components; optional external services must not be required for core operation.

## 16. QA traceability and release gates

Use Document 17 as the consolidated QA strategy; retain all earlier subsystem test identifiers. Map tests to milestones without renumbering them. Required tests skipped are failures; conditional tests may be not applicable only with feature flag evidence.

| Gate | Product acceptance | Required evidence |
|---|---|---|
| M0 | Infrastructure | CI, real DB migration and clean build |
| M1 | AC-009 partial | identity, session, access and revocation tests |
| M2 | AC-001 | hierarchy and atomic creation tests |
| M3 | AC-002–003 | multi-client, idempotency and reconnect tests |
| M4 | AC-004–005 | revision and stale save tests |
| M5 | AC-006 | evidence and publication tests |
| M6 | AC-007 | search and confidentiality tests |
| M7 | AC-008–010; AC-011 baseline; AC-012 | device, restore, security and recovery evidence |
| M8–M9 | AC-012; approved candidates | physical-device and field acceptance |
| E2 | AC-013 | migration, reversal and synchronization tests |

Proposed nominal load from Document 17: 30 active users, 10 concurrent interactive clients, 1,000 work items, 100,000 messages, 5,000 revisions. Proposed p95 targets: message commit 300 ms, history and article save 500 ms, lexical search 1 s; reconnect convergence 5 s. These are not measured results and depend on hardware, network and workload. Report server latency separately from end-to-end mobile latency. Stress dataset ten times nominal counts; test realistic query distribution rather than only uniform synthetic data.

Use Vitest, real PostgreSQL, Playwright, physical devices and deterministic transaction barriers. Fault injection on disposable infrastructure only. Run CI on pull requests; full E2E, migration upgrade and scans on main; staging, restore drill and signoff on release. Do not waive S0/S1 integrity or confidentiality failures.

## 17. Work package template and agent handoff

Every implementation issue should contain:

```markdown
# Mx-N — concise deliverable
Status: proposed / ready / in progress / review / accepted / blocked
Dependencies: explicit package IDs
Source: handover document sections and requirement IDs
Scope: behavior to implement
Non-scope: adjacent features deliberately excluded
Contracts: schema, API, authorization, UI and event effects
Acceptance: observable positive and negative cases
Verification: commands, actual results, test IDs
Operations: migration, configuration, rollout and recovery effects
Open decisions: owner questions and blocking status
```

A coding agent should first inspect the repository, identify existing implementation and tests, propose the smallest compatible change, implement it, run relevant checks and report results. If a source specification conflicts with another, stop only the affected work and record the conflict with alternatives. Do not resolve security or data-retention policy by guessing. Unrelated safe work can continue.

Example task M3-C: implement idempotent message submission. Dependencies M1 authorization and M2 conversation creation. Acceptance: same actor/request ID/payload returns original committed result; changed payload rejected; unauthorized retry does not reveal protected message; concurrent duplicate requests commit one record; lost response recovered. Non-scope: attachments, migration, persistent offline queue. Deliver migration only if required by current schema, route/service tests and integration tests with real database. Review transaction lock order and event emission after commit.

Example task M5-B: evidence publication. Dependencies M3 stable message routes and M4 revision save. Acceptance: typed source reference survives later article revision; restricted source cannot be disclosed to broader destination; rollback removes partial revision and source associations; historical links remain stable. Non-scope: AI extraction, automated verification. Review disclosure policy with owner before real-data use.

## 18. Estimation, prioritization and change control

Do not commit a calendar schedule until M0 establishes repository state, team availability, deployment environment and access model. Relative effort is more useful initially: M0/M1 medium; M2 medium; M3 and M4 large; M5/M6 medium; M7 large due to cross-cutting validation; M8 large if voice/video and unreliable network are required; M9 variable. These are qualitative planning judgments, not measured engineering estimates.

Estimate each package after inspecting code and dependencies. Separate implementation, review, testing, deployment and field validation. Include contingency for mobile browser behavior, authorization and storage recovery. Avoid converting agent token throughput into person-days; debugging and acceptance remain empirical. Track completed acceptance gates rather than generated lines of code.

Prioritize by operational impact and risk: security/integrity defects first, then blockers to the capture-to-curation loop, then pilot usability, then optional features. A change request records reason, affected requirements, schema/API impact, migration and tests, release boundary and owner approval. Do not silently expand MVP because an optional feature is easy to generate.

## 19. Risk register and owner decisions

| Risk | Mitigation | Decision/gate |
|---|---|---|
| Technician adoption fails | Low-friction reporting; field test; no mandatory metadata | M8–M9 |
| Confidential customer data leaks | Decide visibility early; authorization matrix | M1 |
| Lost messages after timeout | Idempotency and authoritative reconciliation | M3 |
| Conflicting article edits | Base revision and preserved draft | M4 |
| Curation becomes extra clerical work | Manual lightweight workflow; measure effort | M5/M9 |
| Search misses technical codes | Mixed-language fixtures; optional literal mode | M6 |
| Media consumes disk | Original/derivative sizing, quotas, alerts | M7 |
| Backups cannot restore | Coordinated recovery set and actual drill | M7 |
| Optional features delay core | Feature gates and separate acceptance | All |
| AI produces unsupported findings | Proposal-only, evidence and review | E4 |
| Specs diverge | Decision register, contract reconciliation | M0/19 |

Owner approvals needed: access model; pilot scope and devices; retention and recovery targets; hosting and remote access; structured execution scope; unread and push policy; migration disclosure rules; AI provider/data transfer and publication policy; release authority. Record the actual decision, date and rationale. Do not treat a recommendation in this roadmap as approval.

## 20. Definition of done and release handover

A package is done only when its implementation is reviewed, required tests pass, migration/upgrade effects are understood, permissions are verified, UI behavior is usable, documentation is updated and known limitations are recorded. A milestone is accepted only when its exit gate is evidenced. A release is ready only when all required milestones and enabled feature gates are accepted, immutable build digest is recorded, backup and recovery plan is tested, operational ownership is assigned and the owner signs scope.

Maintain a release manifest with commit, image digest, schema version, feature flags, test report references, known limitations, approved waivers, backup ID, recovery generation, deployment date and approver. Production smoke uses a synthetic project and dedicated test account. Monitor after deployment and agree stop/rollback criteria before opening access. Never restore an older database casually after new production writes.

The immediate next action is to reconcile Document 19, then initialize M0 with a repository inspection and explicit owner decisions. Do not generate all application modules in one unreviewed change. The first demonstrable product outcome is login → nested item → text message → article revision → evidence link → search → reload/reconnect, with authorization and recovery tests throughout.

## 21. References and limitations

Internal references: Document 01 §§10–12 release boundaries and acceptance; Document 03 §§3–6, 17 stack/repository/testing; Document 04 schema and concurrency; Documents 05–09 messaging, revisions, curation, frontend and search; Documents 10–14 optional execution, security, media, migration and synchronization; Document 15 AI (carried forward from its handover summary); Document 16 deployment/recovery; Document 17 QA gates. Selected headings and passages of available Documents 01, 03, 04, 08, 11, 14, 16 and 17 were inspected directly for this roadmap. Document 15 was not present in the current local directory; its previously reported design is used without claiming direct inspection. No exhaustive cross-document audit was performed. No application code, tests, migrations or deployment were executed. No previous handover files were modified. Document 19 must reconcile all ADRs before implementation choices are treated as settled.
