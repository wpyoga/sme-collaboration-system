# 00 — Master overview

Draft for a self-hosted, open-source progressive web app. See [Document 19](19-architecture-decisions.md) for decision status.

Throughout the handover, we should distinguish between:

* Confirmed: Requirements and decisions already established.

* Proposed: Implementation approaches that remain subject to review.

* Deferred: Features explicitly excluded from the MVP.

* Open: Decisions that still require discussion.

### 1\. Project background

### 1.1 Existing problems

The company currently relies heavily on instant messaging, particularly WhatsApp, for technical discussions, field reports, troubleshooting and coordination between technicians and office staff.

While instant messaging provides a low barrier to participation, it has significant limitations as an organizational knowledge management system.

| Problem                                  | Consequence                                                             |
| ---------------------------------------- | ----------------------------------------------------------------------- |
| Chronological information organization   | Important information becomes buried in conversations.                  |
| Discussions in incorrect groups          | Information becomes fragmented across unrelated conversations.          |
| Technician-based chat groups             | Knowledge follows personnel rather than projects or machines.           |
| Lack of consolidated conclusions         | Staff must reconstruct findings from lengthy discussions.               |
| Personnel rotation                       | Incoming technicians lack sufficient historical context.                |
| Long project interruptions               | Unresolved problems and previous decisions are forgotten.               |
| Poor cross-project discovery             | Similar technical problems are repeatedly investigated.                 |
| Lack of structured decision history      | The rationale behind previous decisions becomes inaccessible.           |
| Reliance on senior personnel             | Experienced personnel become organizational knowledge bottlenecks.      |
| Conventional project management software | Excessive administrative friction discourages technician participation. |

### 1.2 Project objective

Develop a unified system combining:

* Instant messaging.

* Project and work-item management.

* Collaborative documentation.

* Technical knowledge management.

* Institutional memory.

* Eventually, AI-assisted knowledge organization and retrieval.

The system should become the primary environment where employees conduct their daily project discussions, rather than a secondary repository that employees must manually populate.

The central objective is to capture knowledge as a by-product of normal work, rather than requiring knowledge capture to become additional work.

## Illustrative workflow

A technician opens the relevant machine project and reports a fault with a photograph and measurements. Another technician adds a later observation. A supervisor identifies important evidence and updates the living article with the current diagnosis, unresolved questions and next steps. A replacement part is delayed. Weeks later, another technician opens the same subject, reads the article, identifies the blocker and follows source links to inspect the measurements. When the part arrives, the discussion continues and the article is revised. Historical conclusions remain available. If a discussion was originally misplaced, a future migration feature allows authorized staff to reorganize it without rewriting evidence.

This workflow is illustrative, not a requirement for automatic task creation, mandatory templates or AI inference.

## 2. Fundamental design principles

### 2.1 Capture first, organize later

Technicians should be able to communicate naturally without being required to understand the organization's information architecture.

They should not be required to classify every message, fill in metadata, prepare formal reports or determine the correct knowledge category before contributing.

Organization can occur retrospectively through manual curation and, eventually, AI assistance.

### 2.2 Separate discussion from consolidated knowledge

Every work item should contain two fundamentally different information layers.

### Work item / Article

- Current consolidated knowledge

- Living article

- Technical findings, specifications, decisions, conclusions, unresolved questions, blockers and next actions.

- Editable · Versioned · Source-linked

- Manual curation and promotion

- Discussion

```
Technician A · 09:15

Motor current increases after the machine warms up.

Technician B · 09:21

Checked the bearings. No abnormal noise.

Supervisor · 09:34

Check alignment and record current at operating temperature.
```

- Chronological · Informal · Evidence-preserving

- The article represents the organization's current understanding. The discussion preserves how that understanding was developed.

- Neither layer replaces the other.

### 2.3 Preserve evidence

Original observations, messages, attachments and historical conclusions must remain accessible.

Changes to consolidated knowledge must not destroy the underlying evidence or previous article revisions.

### 2.4 Minimize administrative friction

The system must not become another conventional issue tracker requiring technicians to maintain formal tickets.

Technicians should primarily interact with the messaging interface. Supervisors and office staff should have access to more sophisticated organizational and curation tools.

### 2.5 Support progressive formalization

A discussion may initially be informal and poorly defined. Over time, it may develop into a documented technical problem, investigation, project, specification or reusable knowledge article.

The system should support this progression without requiring the user to recreate information in another application.

### 2.6 Preserve organizational knowledge independently of personnel

Information should primarily belong to the relevant project, machine, problem or work item rather than to the employee who originally contributed it.

### 3\. Conceptual information architecture

### 3.1 Universal work items

Rather than developing fundamentally different entities for projects, subprojects, tasks, technical problems and knowledge articles, the proposed architecture uses a generic work-item entity.

Each work item can contain an article, discussion, metadata, relationships and child work items.

Illustrative hierarchy. Every node can have its own article and discussion, including parent nodes.

A work item should not necessarily be a task with a completion date. It could also represent permanent knowledge, an ongoing customer relationship, a machine or a recurring technical issue.

### 3.2 Hierarchical organization

The system should support arbitrary practical nesting depth without hardcoded project, subproject and task levels.

The proposed initial implementation uses a conventional single-parent hierarchy with cross-links and tags. Multiple-parent relationships and hierarchical tags remain open architectural considerations.

### 3.3 Cross-project relationships

Hierarchy alone cannot adequately represent technical knowledge.

For example, a chain tensioning problem encountered on one stenter may be relevant to several other stenters belonging to different customers.

The system should eventually support relationships between work items, machines, components, symptoms, technical findings, solutions, documents and personnel.

Initially, ordinary relational database tables and lightweight cross-links should be sufficient. A dedicated graph database is not justified for the MVP.

### 4\. User roles and interaction models

| Role              | Primary responsibilities                                                                       |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| Technician        | Report observations, ask questions, participate in discussions and provide field evidence.     |
| Supervisor        | Investigate problems, coordinate work, curate discussions and maintain articles.               |
| Office staff      | Organize information, maintain documentation and monitor outstanding work.                     |
| Administrator     | Manage users, permissions, configuration, deployment and backups.                              |
| AI agent (future) | Retrieve knowledge, assist investigations, propose article updates and identify relationships. |

These are conceptual roles, not necessarily fixed permission groups.

A technician should be allowed to curate information where appropriate, but should not be required to do so.

### 5\. Core functional modules

### 5.1 Work-item management

Responsible for work-item creation, hierarchical organization, navigation, stable identifiers, status, ownership, relationships and associated articles and discussions.

### 5.2 Messaging

Responsible for chronological discussions, message composition, replies, message history, real-time synchronization and eventual multimedia attachments.

The messaging experience should prioritize the simplicity of WhatsApp or Telegram over the formal structure of an issue tracker.

### 5.3 Article management

Responsible for living articles, editing, revision history, source attribution, comparison between revisions, restoration of previous versions and concurrent editing protection.

### 5.4 Knowledge curation

Responsible for identifying important discussion content and promoting it into consolidated articles.

The system should distinguish between marking a message as important and actually incorporating its findings into an article.

### 5.5 Search and discovery

Responsible for finding work items, articles, messages, tags and related technical knowledge.

Conventional full-text search should precede semantic and AI-assisted retrieval.

### 5.6 Execution tracking

Responsible for unresolved questions, blockers, outstanding actions, responsibility assignment and project status.

Execution tracking should not impose unnecessary formalities on ordinary discussion.

### 5.7 Discussion migration

Post-MVP functionality responsible for moving misplaced discussions, extracting discussions into new work items, preserving message identity and maintaining migration history.

### 5.8 AI integration

Future functionality responsible for knowledge extraction, article maintenance assistance, technical reasoning, semantic search, cross-project discovery and expert identification.

AI is not a prerequisite for the system to be useful.

### 6\. Proposed technical architecture

### 6.1 Overall architecture
 
- Progressive Web App

- Phone

- Tablet

- Desktop

- HTTPS / WebSocket

### Backend — Modular monolith

- Authentication & access

- Work-item management

- Messaging

- Article management

- Knowledge curation

- Search & indexing

- Notifications

- Attachment management

- PostgreSQL

- Structured data, revisions, messages, relationships

- File storage

- Attachments and multimedia when introduced

- Future extensions

- AI orchestration · pgvector · Background processing · Media transcription

### 6.2 Technology decisions

| Component                  | Proposed implementation                      | Status              |
| -------------------------- | -------------------------------------------- | ------------------- |
| Application architecture   | Modular monolith                             | Proposed            |
| Database                   | PostgreSQL                                   | Draft decision      |
| Article format             | Markdown                                     | Draft decision      |
| Article versioning         | Immutable full snapshots                     | Draft decision      |
| Message storage            | Individual relational records                | Draft decision      |
| Real-time messaging        | WebSockets                                   | Proposed            |
| Message pagination         | Cursor-based                                 | Proposed            |
| File storage               | Object storage or storage abstraction        | Proposed            |
| Frontend delivery          | Installable PWA                              | Confirmed direction |
| PWA display mode           | Standalone                                   | Confirmed direction |
| Semantic search            | pgvector                                     | Deferred            |
| Graph database             | None initially                               | Deferred            |
| Backend language/framework | Undecided                                    | Open                |
| Frontend framework         | Undecided                                    | Open                |
| Software license           | Open-source license, exact license undecided | Open                |
| Native applications        | Possible future wrappers                     | Deferred            |

The modular monolith should maintain clear internal module boundaries without introducing the operational complexity of distributed microservices.

### 7\. Preliminary database design

The following is a conceptual schema, not a finalized SQL specification.

| Entity                    | Responsibility                                             |
| ------------------------- | ---------------------------------------------------------- |
| users                     | User identities                                            |
| work_items                | Permanent work-item identities and metadata                |
| work_item_relationships   | Cross-links between work items                             |
| articles                  | Permanent article identities and current revision pointers |
| article_revisions         | Immutable article snapshots                                |
| revision_sources          | Evidence supporting article revisions                      |
| conversations             | Discussion identities                                      |
| messages                  | Permanent message identities and chronological records     |
| message_revisions         | Historical message content, if editing is permitted        |
| conversation_participants | Conversation participation                                 |
| attachments               | File metadata and storage references                       |
| tags                      | Reusable classifications                                   |
| work_item_tags            | Work-item classification relationships                     |
| message_tags              | Message-level curation markers                             |
| notifications             | User notifications                                         |
| audit_events              | Significant administrative and organizational changes      |

Additional entities may be introduced for access control, execution tracking, migration and AI provenance.

### 7.1 Database design invariants

These principles should be established before implementation:

* Permanent identifiers must not depend on hierarchy or location.

* Article revisions must be immutable.

* Messages must remain independently referenceable.

* Original creation timestamps must not change when information is reorganized.

* Historical evidence must remain distinguishable from current conclusions.

* References must survive article edits, work-item relocation and future discussion migration.

* Access permissions must be enforced by the backend, not merely hidden in the frontend.

Security is cross-cutting. Every read, write, direct link, search result, event subscription and attachment delivery requires server authorization. Customer confidentiality policy must be decided before real customer data is introduced. Evidence transfer across audiences requires separate disclosure checks. Backup and restoration must preserve coherent database and attachment state.

### 8\. Article revision implementation

The current draft uses full-content snapshots.

Each revision contains a complete snapshot. The article points to its current revision.

Every successful save creates a new revision within a database transaction. The transaction verifies that the editor's base revision is still current before updating the article.

Conflicting edits should initially be rejected rather than silently overwritten.

Differences between revisions can be calculated dynamically. Restoring an old revision creates a new revision containing the restored content.

Advanced automatic merging and AI approval workflows can be introduced later.

### 9\. Discussion storage implementation

Discussions should be stored as individual message records rather than serialized conversation documents.

Each message should have a globally unique identifier, original author, original timestamp, conversation association, ordering information and content.

The system should accommodate:

* Efficient chronological retrieval.

* Real-time delivery.

* Stable message permalinks.

* Replies to specific messages.

* Revision-specific evidence references.

* Future multimedia attachments.

* Future relocation between discussions.

* Search across multiple conversations.

The initial implementation should use linear conversations with optional message replies. Complex conversation branching is deferred.

Whether users can edit or delete messages, and how those operations interact with evidence preservation, requires a separate policy decision.

### 10\. Discussion migration — post-MVP

Discussion migration is a distinct organizational operation, not ordinary message editing.

Before

Stenter retrofit

Stenter discussion

Compressor message A

Compressor message B

Stenter discussion

After

Stenter retrofit

Stenter discussion

2 messages relocated

Stenter discussion

Compressor optimization

Compressor message A

Compressor message B

Message identities, authorship and original timestamps remain unchanged.

The future implementation should address selection of messages, migration between work items, extraction into new work items, original-location notices, audit history, reply relationships, ordering and access-control implications.

The MVP must not make assumptions that prevent this functionality from being introduced later.

### 11\. User interface direction

### 11.1 Desktop

Conceptual desktop layout, not a finalized UI design.

Desktop users should have convenient access to the project tree, article, discussion, search, outstanding work and organizational tools.

### 11.2 Mobile

- Discussion-focused view

- Expanded article view

- The mobile interface should prioritize discussion while providing immediate access to the consolidated article.

- Expanding or collapsing the article should not unnecessarily disrupt the user's position in the discussion.

- The installed PWA should use standalone display mode, hiding the conventional browser address bar while preserving operating system navigation.

### 12\. MVP scope and development boundaries

The MVP should validate the capture, curation, organization and retrieval workflow before investing in advanced automation.

| Feature                              | Scope                |
| ------------------------------------ | -------------------- |
| Authentication and basic permissions | MVP                  |
| Work-item creation                   | MVP                  |
| Nested work-item hierarchy           | MVP                  |
| Text messaging                       | MVP                  |
| Real-time message synchronization    | MVP                  |
| Living articles                      | MVP                  |
| Article revision history             | MVP                  |
| Manual knowledge curation            | MVP                  |
| Source-linked message promotion      | MVP                  |
| Basic tags and cross-links           | MVP                  |
| Basic search                         | MVP                  |
| Basic status and blocker tracking    | MVP candidate        |
| Basic notifications                  | MVP candidate        |
| Installable PWA                      | MVP                  |
| Self-hosted deployment and backups   | MVP                  |
| Photographs and video                | Subsequent increment |
| Voice messages                       | Post-MVP             |
| Meeting transcription                | Post-MVP             |
| Speaker identification               | Post-MVP             |
| Discussion migration                 | Post-MVP             |
| AI-assisted curation                 | Post-MVP             |
| Semantic search                      | Post-MVP             |
| Expert identification                | Post-MVP             |
| AI notification rate limiting        | Post-MVP             |
| Advanced scheduling and dependencies | Post-MVP             |
| Multiple-parent hierarchy            | Open / deferred      |
| Native application wrappers          | Post-MVP             |

Scope clarification: Earlier discussions included photographs and videos as core requirements, but the subsequent MVP discussion narrowed the initial implementation to text only. I have therefore treated multimedia as a subsequent increment, while retaining attachment support as an architectural consideration.

A text-only MVP can validate the conceptual workflow. However, it will not yet be a complete replacement for the technicians' existing WhatsApp workflow, where photographs and voice messages are important.

### 13\. Proposed implementation sequence

1. Foundation

Repository structure, database migrations, authentication, application shell and self-hosted development environment.

2. Work-item management

Universal work items, hierarchy, navigation, stable URLs and basic permissions.

3. Messaging

Text messages, chronological retrieval, real-time delivery, replies and stable message references.

4. Articles and curation

Markdown editing, revision history, source references and message promotion.

5. Discovery and coordination

Search, tags, cross-links, outstanding work and basic notifications.

6. MVP validation

PWA installation, mobile usability, backup and restoration testing, and real-world workflow trials.

7. Subsequent development

Multimedia, discussion migration, richer organization and eventual AI integration.

This is a proposed dependency-oriented implementation sequence, not a committed development schedule.

### 14\. MVP acceptance criteria

The initial vertical slice should demonstrate that a user can create a work item, participate in its discussion, identify important information, incorporate that information into the article, trace it back to the original discussion, revise the article and retrieve previous revisions.

A different employee should then be able to discover that work item and understand the current situation without reading its entire discussion history.

### Preliminary acceptance checklist

- [] For use during implementation and testing.

- [] Create and navigate nested work items.

- [] Send and receive messages between two users.

- [] Retrieve older messages without loading the entire conversation.

- [] Open a specific message using a permanent link.

- [] Mark a message for curation.

- [] Promote a finding into an article with a source reference.

- [] Edit an article and inspect its revision history.

- [] Restore a previous article revision.

- [] Prevent silent overwriting of concurrent article edits.

- [] Find existing technical knowledge using search.

- [] Enforce access restrictions on messages and articles.

- [] Install and launch the application in PWA standalone mode.

- [] Back up and restore persistent application data.

### 15\. Detailed handover document index

I recommend preparing the following documents individually. Each should include relevant requirements, architectural rationale, implementation details, edge cases, data structures, API contracts where applicable, and acceptance criteria.

| ID  | Document                                   | Principal contents                                                                        |
| --- | ------------------------------------------ | ----------------------------------------------------------------------------------------- |
| 00  | Master overview                            | This document                                                                             |
| 01  | Product requirements and design principles | Business problems, objectives, user roles, workflows, scope and non-goals                 |
| 02  | Information architecture and domain model  | Universal work items, hierarchy, tags, relationships and organizational semantics         |
| 03  | Technical architecture and stack selection | Framework evaluation, modular boundaries, repository layout and technology decisions      |
| 04  | Database architecture                      | PostgreSQL schema, constraints, identifiers, indexes, transactions and migrations         |
| 05  | Messaging subsystem                        | Message lifecycle, ordering, storage, real-time delivery, replies, editing and pagination |
| 06  | Article and revision subsystem             | Markdown, snapshots, source references, concurrency, comparison and restoration           |
| 07  | Knowledge curation subsystem               | Message tagging, promotion, evidence linking and manual consolidation                     |
| 08  | Frontend, UX and PWA                       | Desktop and mobile layouts, navigation, state management, rendering and installation      |
| 09  | Search and knowledge discovery             | Full-text search, filtering, indexing, relationships and future semantic retrieval        |
| 10  | Project execution tracking                 | Status, ownership, outstanding actions, blockers and progress visibility                  |
| 11  | Authentication, authorization and audit    | User management, permission inheritance, security and auditability                        |
| 12  | Attachments and multimedia                 | Storage abstraction, photos, videos, voice messages and future transcription              |
| 13  | Discussion migration and reorganization    | Moving messages, splitting discussions, reference preservation and migration history      |
| 14  | Notifications and synchronization          | Unread state, subscriptions, push notifications, reconnection and future rate limiting    |
| 15  | AI and knowledge automation                | Retrieval, curation, provenance, approval workflows and expert identification             |
| 16  | Deployment and operations                  | Self-hosting, configuration, backups, restoration, monitoring and upgrades                |
| 17  | Testing and quality assurance              | Unit, integration, end-to-end, security, concurrency and performance testing              |
| 18  | Implementation roadmap                     | MVP milestones, dependency ordering, vertical slices and post-MVP development             |
| 19  | Architecture decision records              | Confirmed decisions, alternatives, rationale and unresolved architectural questions       |

Suggested file organization:

```text
docs/
├── 00-master-overview.md
├── 01-product-requirements.md
├── 02-information-architecture.md
├── 03-technical-architecture.md
├── 04-database-architecture.md
├── 05-messaging.md
├── 06-articles-and-revisions.md
├── 07-knowledge-curation.md
├── 08-frontend-ux-pwa.md
├── 09-search-and-discovery.md
├── 10-execution-tracking.md
├── 11-authentication-and-security.md
├── 12-attachments-and-multimedia.md
├── 13-discussion-migration.md
├── 14-notifications-and-sync.md
├── 15-ai-integration.md
├── 16-deployment-and-operations.md
├── 17-testing.md
├── 18-implementation-roadmap.md
└── 19-architecture-decisions.md
```

Markdown is particularly suitable for this handover because the documentation can reside alongside the source code, be version-controlled through Git, and be consumed directly by coding agents.

### 16\. Outstanding architectural decisions

The following should not be treated as finalized requirements.

| Decision                                           | Current position                 |
| -------------------------------------------------- | -------------------------------- |
| Project name                                       | Not established                  |
| Exact open-source license                          | Undecided                        |
| Backend language and framework                     | Undecided                        |
| Frontend framework                                 | Undecided                        |
| Markdown editor implementation                     | Undecided                        |
| Single-parent versus multiple-parent hierarchy     | Single-parent proposed initially |
| Hierarchical tags                                  | Under consideration              |
| One versus multiple discussions per work item      | Undecided                        |
| One versus multiple articles per work item         | Undecided                        |
| Message editing and deletion policy                | Undecided                        |
| Permission inheritance                             | Undecided                        |
| Article autosave versus explicit revision creation | Undecided                        |
| Offline messaging                                  | Undecided                        |
| File storage backend                               | Undecided                        |
| Notification delivery mechanisms                   | Undecided                        |
| AI article approval requirements                   | Deferred                         |
| Detailed migration semantics                       | Deferred                         |
| Final build-versus-buy decision                    | Not formally closed              |

These decisions should be resolved within the relevant sub-documents rather than allowing a coding agent to silently choose defaults.

## Success criteria

Technicians can report observations with chat-like friction. Supervisors can maintain a useful current article with evidence links. A returning colleague can identify current understanding and unfinished work without reconstructing the entire history. Unauthorized users cannot retrieve protected content indirectly. Concurrent changes and connection failures do not silently lose committed evidence. Backup restoration is demonstrated. Field adoption, not feature count, determines operational success.
