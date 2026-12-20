# 01 — Product Requirements and Design Principles

**Project:** Knowledge Management & Project Collaboration System (working title)  
**Status:** Draft for review  
**Version:** 0.1  
**Parent:** 00 — Master Overview  
**Audience:** Product owner, developers, UX designers, coding agents and acceptance testers

## 1. Reading this specification

This document defines the product, not a final implementation stack. Requirement IDs are stable identifiers for subsequent design documents, implementation issues and tests. Do not interpret an illustrative example as a mandatory UI or database design.

Decision labels:

- **Confirmed:** Explicitly established product direction.
- **Draft:** Proposed implementation or requirement awaiting approval.
- **Deferred:** Explicitly outside the initial MVP or proposed for a later increment.
- **Open:** Requires a product decision before dependent implementation is finalized.

MVP-core means the MVP release throughout these specifications. The MVP requires text, photos, video, voice notes including general audio, and editing and revision history for the top article. The operational pilot validates adoption. Post-MVP enhancements are outside the release gate.

## 2. Background and problem statement

The organization performs industrial technical work across customers, machines and projects. Technicians rotate between assignments and communicate through instant messaging, including text, photographs, videos and voice notes. Existing technician-oriented chat groups provide low-friction communication but organize information around people and chronology rather than the technical subject.

A typical investigation may span multiple visits and weeks of waiting for parts, customer approval or measurements. Important observations become separated from conclusions. A new technician or supervisor must reconstruct the history, often by searching several conversations or consulting experienced staff. A message sent to the wrong group may never become part of the relevant project's record.

Traditional issue trackers and project management tools impose too much classification and reporting overhead for the intended field users. A separate wiki and messaging system would introduce a second destination and require manual transfer of knowledge. The product should instead combine discussion and curated knowledge in one environment.

### 2.1 Desired outcomes

- Preserve organizational knowledge independently of employee assignment or tenure.
- Make current technical understanding available without reading an entire discussion.
- Reduce repeated investigations and dependence on senior staff memory.
- Retain evidence and reasoning behind decisions, including superseded conclusions.
- Enable staff to identify unfinished work and the latest blocker after long interruptions.
- Maintain a communication experience sufficiently simple for everyday field use.
- Provide a foundation for future AI-assisted curation and retrieval without making AI necessary for core operation.

### 2.2 Non-goals

The initial product is not an ERP, inventory system, CRM, comprehensive scheduling suite, general social network, or replacement for engineering drawings and specialist authoring tools. It does not require formal ticket fields for every discussion. It is not intended to automatically certify technical findings as correct. It does not require a graph database, microservices, native mobile applications or an AI subscription for basic use.

## 3. Product principles

| ID | Principle | Status | Consequence |
|---|---|---|---|
| PR-001 | Capture first, organize later | Confirmed | Sending a message must not require classification or report preparation. |
| PR-002 | One primary working environment | Confirmed | Discussion and curated knowledge coexist in the same product. |
| PR-003 | Separate evidence from conclusions | Confirmed | Updating an article must not rewrite the discussion that supports it. |
| PR-004 | Knowledge belongs to the subject | Confirmed | Project context remains available when personnel change. |
| PR-005 | Progressive formalization | Confirmed | Informal work can become structured knowledge without manual re-entry. |
| PR-006 | Preserve historical context | Confirmed | Stable references and revision history survive ordinary reorganization. |
| PR-007 | Low-friction field UX | Confirmed | Mobile discussion is a first-class workflow, not a reduced desktop issue tracker. |
| PR-008 | Human accountability | Draft | Curated conclusions identify authors and evidence; AI is not an authority. |
| PR-009 | Self-hosted and open-source direction | Confirmed | No mandatory proprietary hosted service for core operation; AGPL-3.0-or-later. |
| PR-010 | Incremental complexity | Confirmed | Advanced automation and migration can follow a usable core. |

## 4. Users and responsibilities

Roles describe behavior rather than a finalized RBAC schema. A person may act in several roles. Do not hardcode job titles into authorization rules.

| Persona | Typical activity | Product priority |
|---|---|---|
| Field technician | Report observations, send evidence, ask questions, read instructions | Fast mobile interaction, minimal metadata, reliable sending |
| Supervisor | Investigate, assign follow-up, review evidence, consolidate findings | Easy curation, outstanding work, traceability |
| Office staff | Organize projects, maintain documentation, find historical context | Search, hierarchy, cross-links, status visibility |
| Administrator | Manage identities, access, deployment and recovery | Secure operations, auditability, backup and restore |
| Future AI agent | Retrieve context, suggest organization and article changes | Provenance, permission boundaries, reviewability |

Technicians may curate articles if authorized, but curation is not a prerequisite for contributing. Supervisors and staff are expected to perform most initial curation. The application should not assume every employee has the same technical literacy or access to a desktop.

## 5. Core product model

### 5.1 Work item

A work item is the proposed universal container for a subject of work or knowledge. It can represent a customer, machine, project, subproject, investigation, task or durable technical topic. These examples do not require distinct database types in the MVP.

Each work item exposes a title, consolidated article, discussion, navigation to related work and child items where applicable. Optional status and blocker information may be added without making all items behave like tasks. The exact cardinality of articles and conversations is open; the default user experience should present one obvious article and discussion per item.

Example:

```text
Customer A
  Stenter retrofit
    Chain system
    PLC panel
    Depinning rolls
  Compressed air optimization
    Pressure reduction
    VFD conversion
```

The hierarchy must not impose a fixed number of levels. A single-parent tree with cross-links is a draft starting point. Multiple parents and hierarchical tags remain open. Parent and child discussions should not automatically merge into a single feed unless explicitly designed later.

### 5.2 Article and discussion

The article is the curated current understanding of the subject. It can contain findings, specifications, decisions, evidence links, uncertainties, instructions, open questions and next actions. It is editable and versioned. It is not necessarily a formal report or a completed document.

The discussion is the chronological working record. It contains informal exchanges, observations and evidence. It should remain accessible even when visually de-emphasized. Users must be able to reach recent messages quickly without reading a long article or the entire history.

```mermaid
flowchart LR
    A[Field observation] --> B[Discussion]
    B --> C[Manual curation]
    C --> D[Living article]
    D --> E[Later reader]
    D -->|Evidence reference| B
    E -->|New findings| B
```

The article is not automatically true merely because it is curated. Conflicting findings and uncertainty should be representable in ordinary prose; a formal verification workflow is not required initially.

## 6. Functional requirements

### 6.1 Work items and navigation

| ID | Requirement | Scope / status |
|---|---|---|
| WI-001 | Authorized users can create a work item with a title and optional parent. | MVP-core / draft |
| WI-002 | Support nested work items without hardcoded project levels. | MVP-core / confirmed |
| WI-003 | Provide a stable identifier and direct link for each work item. | MVP-core / draft |
| WI-004 | Provide access to the associated article and discussion. | MVP-core / confirmed |
| WI-005 | Show parent context and children so users know where they are posting. | MVP-core / draft |
| WI-006 | Support cross-links between related subjects. | MVP-core / draft |
| WI-007 | Permit renaming and, subject to permissions, moving work items without breaking references. | MVP candidate / draft |
| WI-008 | Support archival without treating it as destruction of historical evidence. | MVP candidate / draft |
| WI-009 | Prevent cyclic parent relationships. | MVP-core / draft |

A work item must be useful before its article is populated. Users should not need to fill out a description, deadline, assignee or priority merely to start a discussion.

### 6.2 Discussion and messaging

| ID | Requirement | Scope / status |
|---|---|---|
| MSG-001 | Send and receive text messages in a work-item discussion. | MVP-core / confirmed |
| MSG-002 | Display author and original timestamp; avoid mandatory per-message metadata. | MVP-core / confirmed |
| MSG-003 | Retrieve recent messages and page backward through history. | MVP-core / draft |
| MSG-004 | Reply to or link to a specific message. | MVP-core / draft |
| MSG-005 | Provide globally stable message identity and direct links. | MVP-core / draft |
| MSG-006 | Synchronize committed messages between active clients. | MVP-core / draft |
| MSG-007 | Distinguish pending, failed and committed sends; support safe retry. | MVP-core / draft |
| MSG-008 | Preserve message evidence when articles are revised. | MVP-core / confirmed |
| MSG-009 | Attach photographs without mandatory metadata. General documents remain conditional. | MVP photos / confirmed |
| MSG-010 | Capture, send and play videos and voice notes, including machine sounds. | MVP / confirmed |
| MSG-011 | Preserve original messages. Editing requires an evidence retention policy. | Editing post-MVP / deletion policy open |
| MSG-012 | Support migration of selected messages to another discussion. | Post-MVP / confirmed |
| MSG-013 | Edit photos, videos and voice notes while retaining original evidence. See MED-016. | Post-MVP |
| MSG-014 | Transcribe video and voice notes and analyze photos. | Post-MVP |

The discussion should initially be linear with optional replies. Nested threaded conversations and ChatGPT-style branching are not necessary for the core. The user must not be required to select a category, status or severity before sending.

Message timestamps represent original creation, not later migration or curation. The system should preserve ordering independently of identity. A retry after a network interruption should not create duplicate messages. Exact delivery/read receipt semantics are open.

### 6.3 Articles and revision history

| ID | Requirement | Scope / status |
|---|---|---|
| ART-001 | Display the current consolidated article for a work item. | MVP-core / confirmed |
| ART-002 | Authorized users can edit article content. | MVP-core / confirmed |
| ART-003 | Every committed revision preserves a complete historical snapshot. | MVP-core / draft agreed direction |
| ART-004 | Record revision author, timestamp, parent revision and optional change note. | MVP-core / draft |
| ART-005 | Inspect and compare historical revisions. | MVP-core / draft |
| ART-006 | Restore an older revision by creating a new revision. | MVP-core / draft |
| ART-007 | Prevent silent overwrites when concurrent editors save. | MVP-core / draft |
| ART-008 | Link article findings to source messages and relevant attachments. | MVP-core / confirmed |
| ART-009 | Support human-readable portable content, initially proposed as Markdown. | MVP-core / draft |
| ART-010 | Support AI-generated or AI-proposed revisions with provenance. | Post-MVP / draft |

Full snapshots rather than stored incremental diffs are the agreed draft approach. A save should compare the editor's base revision against the current revision. A conflict must preserve the user's unsaved work and offer a path to reconcile it. Automatic merging is deferred. Autosave behavior, rich-text versus Markdown editing UI and required change notes remain open.

### 6.4 Knowledge curation

| ID | Requirement | Scope / status |
|---|---|---|
| CUR-001 | Identify important messages without altering their original content. | MVP-core / draft |
| CUR-002 | Incorporate findings into an article while linking supporting evidence. | MVP-core / confirmed |
| CUR-003 | Navigate from a source reference to its original message or revision. | MVP-core / confirmed |
| CUR-004 | Allow article content to summarize multiple messages rather than merely copy them. | MVP-core / confirmed |
| CUR-005 | Preserve contradictory or superseded evidence. | MVP-core / confirmed |
| CUR-006 | Suggest curation and cross-project relationships automatically. | Post-MVP / draft |

Marking a message for review is not equivalent to promoting it into an article. Promotion is an editorial operation that may combine several observations, include qualifications and cite sources. A bookmark must not silently imply that a claim is verified. The exact mechanism for selecting messages, inline citations and article source anchors belongs in Document 07.

### 6.5 Search and discovery

| ID | Requirement | Scope / status |
|---|---|---|
| SRCH-001 | Find work items by title and relevant text. | MVP-core / draft |
| SRCH-002 | Search article content and discussion messages. | MVP-core / draft |
| SRCH-003 | Navigate results directly to the relevant source. | MVP-core / draft |
| SRCH-004 | Restrict search results and snippets to authorized content. | MVP-core / draft |
| SRCH-005 | Filter by subject, hierarchy or tags where useful. | MVP candidate / draft |
| SRCH-006 | Discover similar technical problems through semantic retrieval. | Post-MVP / draft |

Search should make it possible to find a known technical term without knowing which technician or project originally discussed it. Indonesian and English text, machine identifiers, abbreviations and mixed-language content are expected in practice; exact tokenization and ranking require testing on representative data. PostgreSQL full-text search is proposed initially, with pgvector deferred.

### 6.6 Execution tracking

| ID | Requirement | Scope / status |
|---|---|---|
| EX-001 | Represent unresolved questions and next actions within a work item. | MVP-core / confirmed direction |
| EX-002 | Make the latest blocker discoverable after a long interruption. | MVP candidate / confirmed need |
| EX-003 | Provide a consolidated view of outstanding work for supervisors. | MVP candidate / confirmed need |
| EX-004 | Allow responsibility assignment without requiring it for every message. | MVP candidate / draft |
| EX-005 | Provide optional timeline or waterfall-style views for staff. | Later / draft |

The MVP may initially represent blockers and next actions in the article. However, an aggregate outstanding-work view requires structured state or a reliable explicit extraction mechanism. The implementation must not promise such a view based solely on arbitrary Markdown. Status vocabulary, structured fields, ownership and history semantics are open. Permanent knowledge items should not require a completion status.

### 6.7 Discussion migration and reorganization

**Explicitly post-MVP.** Users will continue posting in the wrong place even with a better application. Authorized staff should eventually be able to select individual messages or a range, move them to another discussion, or extract them into a new work item. Original authors, timestamps, attachments, revision history and stable message identities must survive. A relocation notice should remain at the original location and migration should be auditable.

Migration is different from promoting findings into an article. It changes discussion membership, not the underlying content. Access changes, cross-conversation replies, ordering and visibility of relocation notices require separate policy decisions. The MVP must avoid location-dependent identifiers or other assumptions that would make migration unnecessarily destructive.

### 6.8 Notifications and participation

Basic unread state and notifications are MVP candidates, not yet a finalized specification. Users should be able to find recent activity in relevant work items without monitoring every project. The product should avoid automatically notifying all users about all changes. Subscription, mention, push delivery and read-state semantics remain open. AI expert-routing and rate limiting are explicitly deferred; ordinary abuse prevention and security controls are separate from that feature.

## 7. Representative end-to-end workflows

### WF-01 — Field observation

A technician opens the relevant work item on a phone, checks its title and parent context, writes a short observation and sends it. The message appears in the discussion with the author's identity and timestamp. The technician does not need to edit the article or assign a status. During a connection failure, the interface distinguishes an unsent message from a committed one and allows safe retry.

MVP workflow includes attaching a photo or video and recording a voice report or abnormal grinding sound directly in the discussion.

### WF-02 — Supervisor curation

A supervisor reviews recent discussion, identifies an observation and its supporting evidence, edits the article and saves a new revision. The article summarizes the finding and links to the source. The original messages remain unchanged. A later reader can inspect the evidence and previous article revisions.

### WF-03 — Personnel handover

A replacement technician opens the assigned work item, reads the current article and outstanding questions, and follows evidence links only where additional context is needed. The technician continues the discussion without requiring the previous technician's presence.

### WF-04 — Resume interrupted investigation

A project has been waiting for parts for several weeks. A supervisor locates the work item, identifies the latest blocker and relevant previous decisions, and records the next action. The product should not require reconstructing the full chronological discussion to resume work.

### WF-05 — Cross-project discovery

An employee encounters a recurring machine fault and searches for its symptoms or component name. Search returns authorized relevant articles and messages from other projects. The employee can link the prior investigation to the new work item while preserving their separate contexts.

### WF-06 — Conflicting article edits

Two staff members open the same article revision. The first saves successfully. The second attempts to save from the older revision. The application detects the conflict, retains the second editor's draft and does not overwrite the first revision. The second editor can reconcile changes manually.

### WF-07 — Misplaced discussion (post-MVP)

A supervisor notices that compressor-related messages were posted in a stenter discussion. The supervisor selects the relevant messages, previews the destination and moves them. Existing citations still resolve to the same messages. The source discussion shows a relocation notice subject to access permissions. The operation is auditable.

## 8. UX requirements

The mobile experience is the primary adoption risk. It should resemble everyday messaging rather than a desktop issue tracker squeezed onto a phone. Desktop staff should have more convenient access to hierarchy, curation, search and execution tracking without requiring a separate application.

| ID | Requirement | Status |
|---|---|---|
| UX-001 | Responsive web application suitable for phone and desktop. | Confirmed |
| UX-002 | Installable PWA with standalone display mode; preserve OS navigation. | Confirmed |
| UX-003 | Make recent discussion and the composer easy to reach. | Confirmed |
| UX-004 | Keep the article accessible above or alongside discussion, with practical collapse/expand behavior. | Draft |
| UX-005 | Preserve reading position during article expansion and history loading where feasible. | Draft |
| UX-006 | Make the current work-item context visible when composing. | Draft |
| UX-007 | Avoid mandatory classification dialogs for ordinary posting. | Confirmed |
| UX-008 | Show clear loading, empty, failure, permission and retry states. | Draft |
| UX-009 | Provide keyboard-accessible desktop controls and readable mobile touch targets. | Draft |

A PWA launched from an installed icon should hide the conventional browser address bar on supported platforms. Ordinary browser tabs cannot be forced into standalone mode. Installation behavior, media capture and push support vary by platform and must be tested. Native wrappers are deferred. Full offline operation is not implied by choosing a PWA.

## 9. Nonfunctional requirements

### 9.1 Reliability and integrity

- A successful send or save must correspond to durable server-side persistence, not merely an optimistic UI update.
- Article saves must be atomic with revision and source-reference updates.
- Reconnection must recover missed committed messages; live transport is not the authoritative store.
- Stable references must survive ordinary renaming, revision and future relocation.
- Backups must include database and attachment data where applicable, with restoration tested.
- Failure states must not silently discard unsaved drafts or create duplicate committed messages.

### 9.2 Security and privacy

- Require authenticated access except explicitly authorized public endpoints, if any.
- Enforce permissions on server-side reads, writes, search, downloads and real-time subscriptions.
- Use HTTPS in deployment; protect credentials and session tokens.
- Do not expose inaccessible content through search snippets, notifications, citation previews or migration notices.
- Treat uploaded files and rendered Markdown as untrusted input; prevent script injection and unauthorized file access.
- Define retention, redaction, deletion and audit policies before production use. Historical preservation does not mean sensitive or unlawfully retained content can never be removed.

### 9.3 Performance and capacity

No measured workload or hardware budget has been established. Do not invent binding throughput, latency or storage guarantees. The design should support indexed pagination, bounded response sizes, incremental loading and asynchronous processing where needed. Measure mobile performance on representative devices and weak networks. Define expected user count, concurrent sessions, message volume, media volume and retention in Documents 03, 12, 16 and 17 before capacity commitments.

### 9.4 Maintainability and portability

Use documented schema migrations, reproducible deployment, clear module boundaries and automated tests. Avoid mandatory external proprietary services for core functions. Markdown is the proposed article representation for portability; define a documented export format for structured data and attachment references later. The exact license and framework remain open. Self-hosting must include a practical update and recovery procedure, not merely a development server.

## 10. Release boundaries

| Capability | MVP-core | Pilot / later | Post-MVP |
|---|---|---|---|
| Work items, hierarchy, text discussion | Required | Refine | — |
| Articles, revisions, manual evidence links | Required | Refine | AI assistance |
| Search and basic cross-links | Required | Refine | Semantic discovery |
| Status, blockers, unread state | Candidate | Validate | Advanced tracking |
| Photos | Required | Field validation | Editing and analysis |
| Voice notes and video | Required | Field validation | Editing and transcription |
| Discussion migration | Stable-ID prerequisites | — | Required later |
| AI curation, expert routing, rate limiting | Not required | — | Deferred |
| Native wrappers, advanced scheduling | Not required | — | Deferred |

A text-only vertical slice is suitable for validating architecture and the capture-to-curation loop. It is not sufficient evidence that the system can replace WhatsApp in daily field operations. Before a real rollout, confirm media compatibility, notification and connectivity requirements with actual technicians.

## 11. Acceptance criteria and traceability

| Test ID | Requirements | Observable acceptance condition |
|---|---|---|
| AC-001 | WI-001–005, WI-009 | Create nested items, navigate to a child and reject a cyclic parent change. |
| AC-002 | MSG-001–006 | Two authorized clients exchange messages, reload history and resolve a direct message link. |
| AC-003 | MSG-007 | Retry an interrupted send without duplicate committed records. |
| AC-004 | ART-001–006 | Save multiple revisions, compare them and restore an older snapshot as a new revision. |
| AC-005 | ART-007 | Concurrent stale save is rejected without losing the unsaved draft or current revision. |
| AC-006 | ART-008, CUR-001–005 | Curate a finding with evidence, revise the article and still resolve the original evidence. |
| AC-007 | SRCH-001–004 | Search across authorized items and navigate to the correct result; unauthorized content is absent. |
| AC-008 | UX-001–003 | Install on a supported phone and use the discussion without a conventional browser address bar. |
| AC-009 | Security | Unauthorized direct links, API requests and live subscriptions cannot retrieve protected content. |
| AC-010 | Reliability | Restore a backup into a clean environment and verify articles, revisions and message references. |
| AC-011 | EX-001–003 | Resume a sample interrupted investigation using the current article and blocker information; aggregate view only if included. |
| AC-012 | MSG-009–010 | On target phones capture, send and retrieve a photo, video, spoken report and machine sound. Verify playback and access restrictions. |
| AC-013 | MSG-012 | Later migration preserves message identity and evidence references while enforcing access rules. |

These are product-level acceptance conditions, not complete test scripts. Document 17 should define fixtures, negative tests, concurrency cases and reproducible execution steps.

## 12. Success measurement and pilot validation

Suggested measures are time to locate a previous finding, time to resume interrupted work, proportion of sampled article claims with useful source links, successful mobile send rate, frequency of duplicate investigations, and technician willingness to use the system instead of parallel messaging. Compare representative workflows before and after deployment. Avoid using raw message counts or article edit counts as proxies for knowledge quality. No numerical targets have been approved.

A pilot should include a technician and supervisor using a real project across multiple sessions, a personnel handover scenario, an interrupted investigation, a poor-connectivity test and an evidence retrieval task. Collect usability problems without requiring technicians to maintain a separate reporting system.

## 13. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Technicians continue using WhatsApp | Prioritize mobile speed and essential media; avoid mandatory metadata; validate in pilot. |
| Articles become stale | Make curation convenient and ownership visible; later introduce review suggestions. |
| Hierarchy becomes inconsistent | Allow cross-links and later reorganization; do not require perfect classification at capture time. |
| Important claims lose provenance | Stable source references and immutable article revisions. |
| Search leaks customer information | Enforce authorization at query and retrieval boundaries. |
| Scope expands into a full project suite | Keep core workflow and deferred features explicit. |
| AI introduces unsupported conclusions | Keep AI optional, source-linked and subject to a defined approval policy. |
| Poor network causes lost or duplicated reports | Durable acknowledgement, retry deduplication and visible pending state. |
| Backups omit attachments | Coordinate database and file recovery; test restoration. |
| Overly rigid retention conflicts with privacy | Define controlled redaction/deletion and audit policy before production. |

## 14. Open product decisions

1. Product name.
2. Supported media formats, limits and optional document attachments.
3. Whether one work item can have multiple articles or discussions, and whether ad-hoc discussions can exist independently.
4. Message editing, deletion, redaction and retention policy.
5. Permission inheritance and access boundaries between customers, projects and personnel.
6. Status vocabulary, blocker structure, ownership and aggregate outstanding-work view.
7. Notification subscriptions, mentions, unread state and push requirements.
8. Offline drafts, offline queueing and behavior under prolonged disconnection.
9. Markdown editing UX, explicit saves, autosave and revision granularity.
10. Hierarchical tags, multiple-parent relationships and work-item relocation policy.
11. Expected deployment scale, hardware, recovery objectives and supported device/browser matrix.
12. Future AI approval policy and handling of cross-project knowledge access.

Do not silently resolve these through implementation defaults. Record decisions in Document 19 and update affected requirements.

## 15. Related handover documents

- 02 — Information Architecture and Domain Model: work-item semantics, hierarchy and relationships.
- 03 — Technical Architecture: stack selection, modular boundaries and deployment assumptions.
- 04 — Database Architecture: schema, constraints, indexes and transactional invariants.
- 05–07 — Messaging, Articles and Knowledge Curation: detailed core subsystem specifications.
- 08–12 — UX/PWA, Search, Execution Tracking, Security and Multimedia.
- 13–15 — Discussion Migration, Notifications and AI Integration.
- 16–19 — Operations, Testing, Roadmap and Architecture Decisions.

## 16. Handover limitations

This document is a synthesis of the project discussions and master overview, not a tested implementation or externally validated market study. Requirement IDs, the MVP-core/pilot distinction, acceptance conditions and risk mitigations are newly proposed organizational devices. The exact stack, permissions, media rollout, editor behavior and capacity targets are not finalized. No implementation code, benchmarks or user testing have been performed. Resolve the open decisions before treating dependent requirements as binding.
