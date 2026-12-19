# 00 — Master Overview

**Status:** Reconstructed overview for the agent handover package. This is a new synthesis of Documents 01–19 and established project direction, not a verbatim export of the original conversational overview. No additional approval is implied.

## Purpose

Build a self-hosted, open-source collaboration and institutional knowledge application for an industrial service organization. Field technicians rotate between customers and machines. Their current WhatsApp reporting groups are easy to use but organize evidence by person and chronology, not by technical subject. Investigations may stop for weeks while waiting for parts, access or customer decisions. Returning staff must recover the latest findings and blockers without rereading months of conversation or depending on a senior employee's memory.

The product combines a living technical article with an informal discussion. The article expresses current understanding; the discussion preserves observations, measurements, photos, reasoning and decisions. Staff curate information; technicians can contribute to curation but are not required to do so. The system should become the primary reporting destination rather than a mandatory second reporting channel.

## Established direction

- Self-hosted and open source; exact license remains open.
- Nested projects, subprojects and further levels, with contextual links between subjects.
- Living article above an informal discussion; mobile presentation may prioritize discussion without changing the conceptual model.
- Minimal friction for field reporting: text, photos, voice and video are important in actual use. Avoid mandatory ticket classification, status, tags, assignments and deadlines for ordinary messages.
- Preserve original evidence, author and time, stable links and historical article revisions. Curated statements should be traceable to supporting discussion.
- Make unfinished work and the latest blocker easy to recover. Staff may use a more structured view, but ordinary technicians should not be forced into formal project management.
- PWA is acceptable; validate actual field devices and preserve OS navigation.
- Discussion migration is a later feature: relocate selected messages or extract a new subject without losing identity or provenance.
- AI-assisted curation and proactive secretary-style monitoring are later features, not dependencies of core operation.

## Illustrative workflow

A technician opens the relevant machine project and reports a fault with a photograph and measurements. Another technician adds a later observation. A supervisor identifies important evidence and updates the living article with the current diagnosis, unresolved questions and next steps. A replacement part is delayed. Weeks later, another technician opens the same subject, reads the article, identifies the blocker and follows source links to inspect the measurements. When the part arrives, the discussion continues and the article is revised. Historical conclusions remain available. If a discussion was originally misplaced, a future migration feature allows authorized staff to reorganize it without rewriting evidence.

This workflow is illustrative, not a requirement for automatic task creation, mandatory templates or AI inference.

## Proposed domain and architecture

A universal work item has a parent, title and stable identifier. Each item has one primary article and conversation under the proposed initial cardinality. Cross-links supplement the hierarchy. Article revisions are immutable snapshots; current revision is a pointer. Messages preserve authored content and stable identifiers. Future migration changes placement, not authored content. Archive state is distinct from execution completion. Article-based tracking is the baseline; structured actions and blockers are conditional.

The proposed stack is a modular monolith: React/Vite/TypeScript frontend, Node LTS/Fastify/Kysely backend, PostgreSQL, private attachment storage, Docker Compose and Caddy on Linux. HTTP commands commit durable state; WebSocket hints accelerate synchronization and HTTP reconciliation repairs missed events. Lexical search precedes semantic retrieval. AI providers, vector indexes, background workers and additional infrastructure are introduced only when justified. These are proposals, not approved implementation decisions.

Security is cross-cutting. Every read, write, direct link, search result, event subscription and attachment delivery requires server authorization. Customer confidentiality policy must be decided before real customer data is introduced. Evidence transfer across audiences requires separate disclosure checks. Backup and restoration must preserve coherent database and attachment state.

## Release boundaries (proposed)

| Stage | Scope |
|---|---|
| MVP-core | Identity, nested work items, text discussion, article revisions, evidence links, manual curation, lexical search, responsive PWA, deployment and tested recovery |
| Operational pilot | Approved media (photos and voice strong candidates), field-device testing, weak-network behavior, unread state and optional execution tracking |
| Post-MVP | Discussion migration, advanced notifications, structured tracking as justified, semantic search, AI assistance and proactive monitoring |

Text-only core is not evidence of operational readiness to replace WhatsApp. The pilot must establish usability and a practical cutover policy. Do not impose duplicate reporting simply to declare success.

## Development and approval

Read Document 19 for decision status, reconciliation and owner gates; Document 18 for milestone order. Deliver vertical slices with schema, authorization, API, UI, tests and operations. Start with M0 foundation, then identity, hierarchy, messaging, revisions, curation, search, core release, pilot functionality and field validation. No dates or implementation completion are asserted.

The generated specifications are drafts. A later document does not automatically override an earlier one. Explicit owner decisions and accepted ADRs govern; resolve contradictions before dependent work. The first decisions include license, stack, release scope and customer confidentiality. Do not infer approval from a request to generate documentation.

## Success criteria

Technicians can report observations with chat-like friction. Supervisors can maintain a useful current article with evidence links. A returning colleague can identify current understanding and unfinished work without reconstructing the entire history. Unauthorized users cannot retrieve protected content indirectly. Concurrent changes and connection failures do not silently lose committed evidence. Backup restoration is demonstrated. Field adoption, not feature count, determines operational success.

## Reading order

See [README.md](README.md) for the complete index and [AGENTS.md](AGENTS.md) for implementation-agent instructions. The original subsystem specifications remain unchanged. This overview does not replace their detailed contracts or the decision register.
