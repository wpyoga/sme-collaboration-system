# AGENTS.md — agent implementation contract

## Scope and authority

This repository is intended for a self-hosted open-source industrial collaboration and knowledge system. The handover specifications are engineering drafts, not blanket authorization to implement or deploy. Follow explicit owner instructions, applicable security obligations and accepted ADRs. Read `19-architecture-decisions.md` (especially sections 2, 5 and 6) and `18-implementation-roadmap.md` before beginning a milestone. If specifications are moved into `docs/`, update references accordingly.

Do not mark a proposed decision accepted yourself. Obtain explicit approval or bounded delegation for material decisions. A higher document number does not automatically supersede an earlier contract. Record conflicts with exact references, affected requirements, alternatives, migration implications and tests; block dependent work only. Preserve prior ADRs and stable requirement/test identifiers.

## Product constraints

- Keep ordinary reporting chat-like; no mandatory ticket fields or curation work for technicians.
- Preserve the distinction between living article and original discussion evidence, and between execution status and archive state.
- Maintain stable identifiers, original authorship and timestamps, immutable authored message content and historical article revisions. Future migration may alter placement, not authored evidence.
- Keep core functionality independent of AI and proprietary hosted services. Confirm license and dependency compatibility before public release.
- The MVP requires text, photos, video, voice notes including general audio, and editing and revision history for the top article. See Document 01 for deferred editing and analysis. Unread scope requires approval.
- Do not implement deferred or conditional modules merely because their schemas appear in the specifications.

## Before each task

1. Inspect repository state, existing instructions, migrations, tests and accepted decisions. Do not assume the repository is empty.
2. Identify the current milestone, relevant requirements, local ADRs, reconciliation items and acceptance tests.
3. Check owner gates. In particular, resolve customer confidentiality before real customer data or production access. Verify license compatibility and resolve stack and release scope at M0.
4. State a bounded implementation plan and assumptions. Ask focused questions only where needed; use reversible experiments only within authorized scope.
5. Implement the smallest coherent vertical slice. Include schema, service, authorization, transport, UI and tests where applicable.

## Engineering rules

Document 03 §3 is the stack proposal. Obtain approval before adopting it. Prefer a modular monolith and the repository layout in Documents 03 and 18. Pin compatible dependencies after checking support and licensing. Do not add Redis, microservices, vector databases or orchestration without demonstrated need and approval.

Keep business rules in owning modules. Separate browser-safe transport contracts from database rows. Validate input server-side. Use parameterized SQL. Maintain one migration history; never edit applied production migrations. Add new migrations and test fresh install and upgrade paths. Document lock order and transaction boundaries; test concurrency with independent connections and deterministic barriers.

Authorize every read, write, direct link, search, attachment delivery and subscription on the server. Never rely on frontend filtering. Validate evidence disclosure against the target audience. Revalidate permission-sensitive operations and test revocation races. Do not log secrets, session tokens or private payloads. Preserve historical authors when disabling accounts. Use synthetic fixtures only.

Use HTTP for durable commands and WebSocket hints for responsiveness. Reconcile authoritative state after reconnect; do not equate delivery with reading. Preserve idempotency keys across retries. Distinguish message sequence, placement epoch and recovery generation when those features are enabled. Do not silently overwrite conflicting article edits. Treat database and file storage as separate durability domains; verify recovery and cleanup behavior.

## Verification

Use real PostgreSQL for integration tests. Add positive, negative, authorization, retry and failure-path tests. Test browser workflows and physical mobile devices where applicable. Do not claim benchmarks, coverage or passing tests unless measured. A passing empty suite is not a release gate.

Suggested commands from Document 18 (implement or adapt at M0; do not assume they already exist):

```sh
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test:unit
pnpm test:integration
pnpm test:e2e
pnpm build
```

Run targeted tests and required regression gates. Record actual commands, results, failures and skipped checks. Verify isolated backup restoration before production readiness. No production deployment, destructive operations, real customer fixtures or external AI data transfers without explicit authorization.

## Handover after each task

Report milestone/work package, requirements and ADRs addressed, files changed, migrations and API compatibility, tests actually run and results, known defects, security/operational impact, unresolved decisions and next bounded task. Update traceability and decision records without rewriting historical specifications. Do not claim a milestone complete until its acceptance criteria pass and required approval is recorded.

## Initial task

Begin with M0 in Document 18. Inspect existing code first. Present the necessary M0 decisions from Document 19, propose a minimal repository/CI/test foundation, and obtain approval or bounded delegation before irreversible choices. Do not generate the entire application in one pass.
