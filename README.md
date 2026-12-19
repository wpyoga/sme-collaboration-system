# Industrial collaboration and knowledge system — coding agent handover

This package contains the complete numbered specification series, plus agent instructions. It contains no application implementation. Document 00 is a reconstructed overview; Documents 01–19 are preserved originals. All unapproved technical decisions remain proposals.

## Start here

1. Read [00 — Master Overview](00-master-overview.md) for the product context.
2. Read [AGENTS.md](AGENTS.md) for persistent implementation rules.
3. Read [19 — Architecture Decision Records](19-architecture-decisions.md), especially the reconciliation queue and owner gates.
4. Read [18 — Implementation Roadmap](18-implementation-roadmap.md) and start at M0.
5. Read the relevant subsystem specifications before each vertical slice.

## Document index

| Document | File |
|---|---|
| 00 — Master Overview | [00-master-overview.md](00-master-overview.md) |
| 01 — Product Requirements and Design Principles | [01-product-requirements.md](01-product-requirements.md) |
| 02 — Information Architecture and Domain Model | [02-information-architecture.md](02-information-architecture.md) |
| 03 — Technical Architecture and Stack Selection | [03-technical-architecture.md](03-technical-architecture.md) |
| 04 — Database Architecture | [04-database-architecture.md](04-database-architecture.md) |
| 05 — Messaging Subsystem | [05-messaging.md](05-messaging.md) |
| 06 — Article and Revision Subsystem | [06-articles-and-revisions.md](06-articles-and-revisions.md) |
| 07 — Knowledge Curation Subsystem | [07-knowledge-curation.md](07-knowledge-curation.md) |
| 08 — Frontend, UX and PWA | [08-frontend-ux-pwa.md](08-frontend-ux-pwa.md) |
| 09 — Search and Knowledge Discovery | [09-search-and-discovery.md](09-search-and-discovery.md) |
| 10 — Project Execution Tracking | [10-project-execution-tracking.md](10-project-execution-tracking.md) |
| 11 — Authentication, Authorization and Audit | [11-authentication-and-security.md](11-authentication-and-security.md) |
| 12 — Attachments and Multimedia | [12-attachments-and-multimedia.md](12-attachments-and-multimedia.md) |
| 13 — Discussion Migration and Reorganization | [13-discussion-migration.md](13-discussion-migration.md) |
| 14 — Notifications and Synchronization | [14-notifications-and-sync.md](14-notifications-and-sync.md) |
| 15 — AI and Knowledge Automation | [15-ai-and-knowledge-automation.md](15-ai-and-knowledge-automation.md) |
| 16 — Deployment, Operations and Maintenance | [16-deployment-and-operations.md](16-deployment-and-operations.md) |
| 17 — Testing and Quality Assurance | [17-testing-and-quality-assurance.md](17-testing-and-quality-assurance.md) |
| 18 — Implementation Roadmap | [18-implementation-roadmap.md](18-implementation-roadmap.md) |
| 19 — Architecture Decision Records | [19-architecture-decisions.md](19-architecture-decisions.md) |

## First agent session

Extract the archive into a new repository or a reviewed existing working tree. Keep AGENTS.md at the repository root. Do not overwrite existing instructions or source files without review. The numbered specifications are initially at the root for simple relative links; if moved to docs/, update links and agent instructions.

### Recommended initial prompt

Read AGENTS.md, README.md, the master overview, Document 19 and Document 18. Inspect the repository and familiarize yourself with the product requirements and architectural specifications. Begin with milestone M0.

Identify:

1. The M0 owner decisions required before implementation.
2. Unresolved architectural conflicts affecting M0.
3. The proposed repository structure and technology stack.
4. The initial development and testing infrastructure.
5. A dependency-ordered implementation plan for M0.
6. The acceptance criteria for completing M0.

Distinguish established requirements from proposed architectural decisions. Do not assume that generating the specifications constitutes approval of every proposal.

Propose a bounded implementation plan; do not implement deferred features or assume approval.

Do not begin implementing the entire application. Present the M0 plan and necessary decisions for review first.

### Recommended development sequence

1. Foundation M0–M2

Repository, identity, security and project hierarchy

2. Core functionality M3–M6

Messaging, articles, curation and search

3. MVP-core release M7

PWA, deployment, security and recovery validation

4. Operational pilot M8–M9

Multimedia, field testing and stabilization

5. Extensions E1–E7

Execution tracking, migration, notifications, AI and scaling

### Status, limitations and outstanding decisions

The proposed stack, MVP/pilot boundaries, confidentiality policy, license and operational targets require owner review.

The package is complete, with one qualification: Document 00 is a reconstructed overview, not a verbatim export of the original conversation. All other numbered documents retain their original contents.

The documents can subsequently be moved into a `docs/` directory, with corresponding reference updates.

Package integrity has been verified, but this does not constitute an exhaustive architectural consistency audit. No application code, SQL migrations, automated tests or deployment configurations have been executed.

The remaining architectural decisions are documented in Document 19 and should be resolved progressively during implementation.

