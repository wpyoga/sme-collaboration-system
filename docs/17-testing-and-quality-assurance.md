# 17 — Testing and Quality Assurance

**Status:** proposed engineering handover; not an executed test report.  
**Scope:** self-hosted collaboration and institutional knowledge application.  
**Dependencies:** Documents 01–16; roadmap and consolidated ADRs follow in 18–19.

## 1. Purpose and release boundaries

The application replaces fragmented operational conversations with durable discussions, curated articles and recoverable project context. A successful UI demonstration is insufficient: the system must preserve evidence, prevent unauthorized disclosure and recover from interruptions. Quality is a property of the entire deployed system, not just the React frontend or HTTP API.

Use three independent gates:

- **Core:** authentication, hierarchy, text and media messaging, articles, revisions, source links, lexical search, usable mobile interface, reconciliation and recoverable deployment. No external AI service is necessary.
- **Pilot:** actual technician workflows on supported phones, including photos, video and audio; supervisor curation and interrupted-work recovery; operational support and restore drills. Structured execution tracking and durable notifications are conditional.
- **Extensions:** each enabled feature (migration, advanced media, push, AI, granular ACL) adds its own release gate. A disabled feature must not expose an active endpoint or silently create jobs.

The distinction between MVP and operational pilot is important. Passing the former does not prove that technicians will adopt the application instead of WhatsApp. No tests described here have been executed. Numerical targets and tools beyond those selected in earlier documents are proposed.

## 2. Quality model and severity

| Severity | Definition | Examples | Release rule |
|---|---|---|---|
| S0 | Security boundary or irreversible integrity failure | Cross-project leak; lost committed evidence; privilege escalation | Block release; isolate affected production feature |
| S1 | Core workflow unavailable or recovery impossible | Duplicate committed message; article overwrite; failed restore | Block affected release |
| S2 | Material degradation with workaround | Excessive search latency; unreliable scroll restoration | Explicit owner waiver with expiry |
| S3 | Cosmetic or minor usability defect | Noncritical spacing; imperfect optional tooltip | Track and prioritize |

Severity describes impact, not frequency. A rare confidentiality failure remains S0. A waiver cannot authorize a known S0 or S1 defect. Record reproduction steps, build digest, schema version, feature flags, device, expected and observed results, evidence and owner. Avoid production customer data in issue reports.

## 3. Test architecture

```text
Domain unit / property tests
         |
Real PostgreSQL + service integration
         |
HTTP / WebSocket contract tests
         |
Browser E2E against deployed stack
         |
Physical phone / operator / recovery drills
```

Use Vitest for TypeScript unit and integration tests, real PostgreSQL matching production major version, and Playwright for browser automation (Document 03). Testcontainers or a dedicated Compose test service are alternatives; choose one and keep setup reproducible. SQLite and mocked SQL cannot establish PostgreSQL locking, constraints, FTS or transaction behavior. Fastify injection is useful for route validation but does not exercise reverse proxy, TLS or socket upgrade; test these separately against real HTTP endpoints.

| Layer | Primary oracle | Isolation |
|---|---|---|
| Unit | Domain result and error | Pure functions, fake clock |
| Integration | Persisted rows and constraints | Fresh database or isolated schema/database |
| Contract | Public JSON, status, headers | Real service and database |
| E2E | Observable workflow and durable state | Dedicated test deployment |
| Fault injection | Invariants after fault and retry | Disposable infrastructure |
| Manual pilot | Task completion and observed friction | Representative devices and synthetic or approved data |

Do not require every branch to be exercised through the browser. Use a small number of end-to-end journeys, supported by many inexpensive domain and database tests. Coverage is diagnostic, not a substitute for meaningful assertions. A proposed initial threshold is 80% branch coverage for pure domain modules; security and transactional invariants require explicit cases regardless of percentage.

## 4. Repository and execution conventions

Suggested layout, adapted to actual workspace package names:

```text
apps/api/test/{unit,integration,contract,concurrency}/
apps/web/test/{unit,component}/
packages/contracts/test/
tests/e2e/
tests/fixtures/
tests/faults/
tests/performance/
tests/ops/
qa/traceability.json
qa/runbooks/
```

Suggested scripts (not existing commands): `pnpm test:unit`, `pnpm test:integration`, `pnpm test:contract`, `pnpm test:e2e`, `pnpm test:security`, `pnpm test:ops`. A separate `test:all` aggregates deterministic suites. CI should run the same commands developers use. Pin runtime, dependencies and database image; record browser versions. Do not use mutable image tags for release evidence. Test secrets are generated for each run and never reused in production.

Each test has a stable ID, requirement references, feature flag, setup, action, expected outcome, cleanup and severity. Names should describe observable behavior rather than implementation details. Avoid global mutable fixtures; a test must pass alone and in a shuffled suite. Use random identifiers with a recorded seed for generated data, but explicit values for assertions. Time-dependent behavior uses injected clocks where possible; integration tests use actual database time with bounded tolerance. Use UTC for stored timestamps and test Asia/Jakarta presentation separately.

## 5. Canonical fixtures and threat model

Create synthetic workspaces W1 and W2, with identical-looking titles to expose scope errors. W1 contains customer A, customer B, a shared reference item, nested child and grandchild, and archived item. If ACLs are enabled, A and B have different reader sets. Users: administrator, curator, ordinary technician, second technician, restricted member, disabled account and outsider. Assign explicit grants rather than assuming job titles imply permissions. Create messages with identical timestamps, replies, Unicode Indonesian text, technical labels `Q0.0`, `C02.D.1`, `LM31B(C)`, and strings resembling HTML. Include articles with three revisions, a restored revision, citations and a stale editor draft. Use generated images, audio and PDFs rather than customer records. For optional migration, create a destination with existing history and source with selected/nonselected interleaved messages.

Fixture factories should use normal service commands when testing workflows; direct SQL is appropriate for targeted constraint and corruption tests. Keep fixture setup distinct from assertions. A direct SQL fixture must not accidentally bypass the very authorization rule under test. Seed large datasets separately from correctness tests. Do not use actual employee passwords, photos, recordings or factory documents in CI.

Threat actors include unauthenticated internet clients, authenticated but unauthorized employees, a malicious attachment uploader, stale sessions, compromised browser scripts and untrusted AI input. Operators and database administrators are privileged; ordinary append-only audit controls do not establish tamper-proof storage against them.

## 6. Product acceptance traceability

The following maps Document 01 acceptance IDs to proposed suites. Subsystem-level test IDs remain authoritative for their detailed cases; this document adds cross-subsystem gates, not replacements.

| Product acceptance | Suite | Gate |
|---|---|---|
| AC-001 nested items and cycles | QA-H01–H04 | Core |
| AC-002 exchange and direct link | QA-M01–M03 | Core |
| AC-003 interrupted send | QA-M04–M06 | Core |
| AC-004 revisions and restore | QA-A01–A03 | Core |
| AC-005 stale save | QA-A04–A05 | Core |
| AC-006 curation and evidence | QA-A06–A08 | Core |
| AC-007 search | QA-S01–S05 | Core |
| AC-008 mobile PWA | QA-U01–U05 | Core/pilot device gate |
| AC-009 unauthorized access | QA-P01–P10 | Core |
| AC-010 restore | QA-O01–O06 | Core |
| AC-011 resume investigation | QA-E01–E04 | Pilot; structured conditional |
| AC-012 media | QA-F01–F12 | Required for MVP |
| AC-013 migration | QA-G01–G08 | Extension |

Maintain machine-readable mappings from requirements to tests and test results. Example record:

```json
{"id":"QA-M04","requirements":["MSG-007","AC-003"],"gate":"core","severity":"S1","suite":"integration","status":"not-run"}
```

CI should detect missing required test IDs, not infer acceptance from file names. A test skipped because its feature is disabled is `not-applicable`, with flag evidence; skipped required tests are failures of the release gate. Manual cases require dated evidence and reviewer signoff.

## 7. Database integrity and hierarchy

Test migrations from empty database and every supported upgrade origin. Verify foreign keys, unique constraints, nullability, workspace consistency and indexes by querying catalogs and by attempting invalid writes using the application database role. Use the actual migrations, not a test-only schema. The app role must not own schema or bypass audit restrictions merely for convenience.

| ID | Procedure | Expected result |
|---|---|---|
| QA-H01 | Create root, child, grandchild through API | Correct parent relationships and navigation |
| QA-H02 | Move item under itself or descendant | Rejected; tree unchanged |
| QA-H03 | Concurrent A-under-B and B-under-A | At most one commits; no cycle |
| QA-H04 | Cross-workspace parent and relationship | Rejected at service and applicable DB constraints |
| QA-H05 | Archive item with active children | Enforce selected archive policy; no partial changes |
| QA-H06 | Concurrent item creation and archive | No active child under prohibited archived parent |
| QA-H07 | Inject failure after item creation before article/conversation creation | All rolled back |
| QA-H08 | Attempt duplicate primary article/conversation | Constraint prevents duplicates |

After randomized hierarchy operations, verify every node reaches a root without revisiting an ID and every parent shares workspace. Compare recursive SQL output with a simple in-memory reference tree. Include depth and breadth extremes within documented limits. Check cycle prevention under actual concurrent transactions, not merely sequential requests. Verify archive is not equivalent to execution completion.

Use invariant queries after every fault suite. Examples (adapt to actual schema):

```sql
SELECT workspace_id, conversation_id, sequence, count(*)
FROM km.messages GROUP BY 1,2,3 HAVING count(*) > 1;
SELECT m.id FROM km.messages m
JOIN km.conversations c ON c.id = m.conversation_id
WHERE m.workspace_id <> c.workspace_id OR m.sequence > c.last_sequence;
```

Both must return zero rows. Add checks for current revision belonging to its article, cross-workspace source references, missing attachment objects and invalid execution state. Do not assert gapless message sequences after migration. Invariant scans are read-only diagnostics; repairs require separate reviewed procedures.

## 8. Messaging and synchronization

Use independent clients and database connections. Test committed state separately from optimistic UI. Stable message IDs and client request IDs must survive response loss; retries must not silently accept different payloads under the same idempotency key. Socket hints are not authoritative records.

| ID | Procedure | Expected result |
|---|---|---|
| QA-M01 | Two users send and reload | Both see same committed messages and authors |
| QA-M02 | Direct link after pagination | Correct message resolved, surrounding history accessible |
| QA-M03 | Concurrent 50 sends to one conversation | Unique sequence per committed message; no lost records |
| QA-M04 | Drop HTTP response after commit; retry identical request | Same ID, one committed row |
| QA-M05 | Retry same request ID with changed body | Conflict; original unchanged |
| QA-M06 | Kill process before transaction commit | No phantom committed message; retry safe |
| QA-M07 | Drop, duplicate and reorder socket hints | HTTP reconciliation converges |
| QA-M08 | Disconnect during initial history load | No gap between snapshot and catch-up |
| QA-M09 | Suspend phone then resume | Reconcile without trusting stale socket state |
| QA-M10 | Revoke access while socket open | No subsequent unauthorized payload |
| QA-M11 | Attempt edit/delete immutable message via API | Denied; correction can be new message |
| QA-M12 | Send reply to inaccessible or invalid target | Rejected or redacted per defined policy |

Use a controllable network proxy or server-side fault hooks in test builds. A browser offline toggle alone cannot reliably simulate response loss after commit. Add a test-only barrier immediately after successful commit and before response serialization; abort the connection there. Verify DB state using independent connection, then retry via ordinary client. Test hooks must be excluded from production builds or inaccessible in production by construction.

Unread state tests: receiving a message while backgrounded does not mark it read; advancing read cursor on device A is reflected on device B; stale updates cannot regress cursor; self-authored messages and sequence gaps follow selected eligibility policy; mute suppresses attention but not synchronization. Verify count by comparing server result with explicit eligible rows, not `last_sequence - read_sequence`. Migration placement epoch and recovery generation must invalidate stale cached histories independently of normal sequence progression.

## 9. Articles, revisions and curation

| ID | Procedure | Expected result |
|---|---|---|
| QA-A01 | Save revision from current base | New immutable snapshot and current pointer |
| QA-A02 | Compare two revisions | Correct content difference, no mutation |
| QA-A03 | Restore old revision | New revision with provenance; old snapshots unchanged |
| QA-A04 | Two clients save same base concurrently | One succeeds; other receives stale-base conflict |
| QA-A05 | Resolve conflict after preserving local draft | No silent overwrite or loss of draft |
| QA-A06 | Cite message and revise article | Original evidence remains resolvable |
| QA-A07 | Mark message for review without promotion | Article unchanged |
| QA-A08 | Cite inaccessible evidence | No unauthorized content in article, preview or error |
| QA-A09 | Failure between snapshot insert and pointer update | Transaction rolls back |
| QA-A10 | Render hostile Markdown and URL schemes | No executable script or unsafe navigation |
| QA-A11 | Restore revision containing now-restricted source | Apply current publication/disclosure policy |
| QA-A12 | Remove current attachment link | Historical revision retains reference |

Test full snapshot equality, not just revision count. Revision numbering and parent links must be consistent after concurrent saves. Verify that diff and historical rendering apply current authorization. Curation is not automatic verification: a citation proves a link exists, not that its assertion is correct. Manual acceptance should ask a supervisor to distinguish observation, hypothesis and confirmed conclusion in a realistic investigation.

## 10. Authorization, authentication and security

Build a matrix of actors × resources × operations × lifecycle states. Run positive and negative cases for list, direct lookup, search, export if enabled, attachment download/range, historical revision, source preview, WebSocket subscription and mutation. Every object ID supplied by the client is untrusted. UI hiding is not a security control.

| ID | Procedure | Expected result |
|---|---|---|
| QA-P01 | Unauthenticated access to private endpoints | No private payload |
| QA-P02 | Substitute W2 IDs in W1 request | No cross-workspace disclosure |
| QA-P03 | Restricted member searches forbidden project | No result, snippet, count or suggestion leak |
| QA-P04 | Direct attachment URL and Range request after revocation | Denied, no new bytes authorized |
| QA-P05 | Revoke session while socket active | Subscription invalidated according to policy |
| QA-P06 | Race permission change against mutation | Defined transaction ordering; no unauthorized commit after revocation wins |
| QA-P07 | CSRF request from untrusted origin | Rejected for protected mutation |
| QA-P08 | Stored XSS via message, article, filename | Render inert; CSP defense verified |
| QA-P09 | Disabled employee attempts login and existing session | Denied; historical authorship intact |
| QA-P10 | Member attempts administrator operation | Denied and appropriate audit |
| QA-P11 | Repeated failed authentication | Throttled; no account enumeration via public response |
| QA-P12 | Logout and back navigation on shared phone | No authenticated cached content shown |
| QA-P13 | Password reset token reused or expired | Rejected; token not logged |
| QA-P14 | Ordinary app role updates/deletes audit row | Database denies |
| QA-P15 | SQL metacharacters in search and identifiers | Parameterized query; no injection |

Test cookies for Secure, HttpOnly and selected SameSite policy on production-like HTTPS. Validate session rotation and expiry with controlled clocks. Check password hash parameters against approved configuration, not a hardcoded digest. Scan logs, errors, traces and backups for plaintext credentials, session tokens and private content. Test authorization on both success and failure responses. A revoked download cannot retract bytes already delivered; document this boundary and test denial of new requests rather than promising retroactive erasure.

Use dependency and container vulnerability scans, secret scanning, static analysis and a targeted dynamic scan against disposable staging. Review findings by exploitability and exposure; scanners do not replace authorization tests. Never run destructive scanners against production without explicit authorization. External penetration testing is a separate activity and has not been performed.

## 11. Search and knowledge discovery

| ID | Procedure | Expected result |
|---|---|---|
| QA-S01 | Search item title, current article, message | Correct typed results and canonical links |
| QA-S02 | Search text only in old revision | Excluded from default current-only search |
| QA-S03 | Search Indonesian and technical identifiers | Behavior matches selected lexical/literal modes |
| QA-S04 | Search with identical scores across pages | Stable tie-breaker; no duplicate on static dataset |
| QA-S05 | Restrict project while paginating | Reauthorize each page; no stale permission leak |
| QA-S06 | Empty, malformed, long and punctuation-only query | Bounded validation; no server crash |
| QA-S07 | Update article then search | Current committed revision returned |
| QA-S08 | Archive or migrate result | Current visibility and canonical location respected |

Use a relevance corpus with labeled expected results rather than exact rank for every query. PostgreSQL `simple` text search is not Indonesian stemming; punctuation tokenization is not literal matching. Test both modes if implemented. Inspect EXPLAIN (ANALYZE, BUFFERS) on representative staging datasets; do not assert exact plan node names across database versions. Measure p95 latency and returned result count, including authorization filters. Keyset pagination is not a frozen snapshot under concurrent updates; test documented behavior rather than demanding impossible global consistency without snapshot semantics.

## 12. Frontend, accessibility and physical-device acceptance

| ID | Procedure | Expected result |
|---|---|---|
| QA-U01 | Open narrow phone viewport | Composer reachable; no horizontal overflow |
| QA-U02 | Open long article then return to discussion | Reading anchor retained or explicit return works |
| QA-U03 | Install PWA on supported phone | Standalone display where platform supports it |
| QA-U04 | Rotate, open keyboard, background/resume | Controls remain usable; no lost committed state |
| QA-U05 | Send under slow network | Pending/failed/committed states distinguishable |
| QA-U06 | Keyboard-only desktop navigation | Logical focus and accessible controls |
| QA-U07 | Service worker upgrade during active session | Compatible update or explicit reload; no silent draft loss |
| QA-U08 | Logout, switch user, inspect caches | No private persistent cache from previous user |

Automate Chromium, Firefox and WebKit where feasible, but emulation is not proof of Android or iOS behavior. Test actual supported Android phones with camera, microphone, keyboard, storage permissions, low memory and unstable connectivity. iOS Safari and installed web app are distinct environments; include them only if support is promised. Test text scaling, contrast, focus, touch target size, accessible labels and screen reader navigation. WCAG 2.2 AA is a proposed design target, not a claim of conformance. Use automated accessibility checks plus manual keyboard and screen reader review.

Pilot tasks: technician opens assigned customer context, sends a photo/voice if enabled, corrects a mistaken message, finds prior instruction; supervisor curates a finding, links evidence, identifies blocker and resumes work after simulated absence. Observe completion time, errors, requests for assistance and abandoned attempts. Do not require technicians to enter metadata that product requirements deliberately avoid. Compare with current workflow using comparable tasks, not a satisfaction score alone.

## 13. Execution tracking and notifications

| ID | Procedure | Expected result |
|---|---|---|
| QA-E01 | Resume investigation from article-only template | Last blocker and next action discoverable |
| QA-E02 | Send message without execution metadata | Unchanged ordinary workflow |
| QA-E03 | Resolve blocker with action still open | Action remains open |
| QA-E04 | Complete child while parent open | No implicit cascade |
| QA-E05 | Concurrent status update with stale version | Conflict; no lost update |
| QA-E06 | Dismiss notification for open action | Action state unchanged |
| QA-E07 | Query aggregate outstanding work as restricted member | Only authorized records |
| QA-N01 | Follow then mute conversation | Sync continues; attention policy applied |
| QA-N02 | Read on one device, reconnect another | Cursor converges monotonically |
| QA-N03 | Crash worker after delivery before acknowledgement | Retry safe; duplicate external delivery tolerated and deduplicated where possible |
| QA-N04 | Revoke access while notification queued | Delivery rechecks visibility; no private preview |
| QA-N05 | Push endpoint expires | Subscription disabled without retry storm |

Structured execution tests are conditional on Document 10 module inclusion. Push and durable outbox tests are conditional on Document 14 increments. In-app attention and read state must not be conflated with durable notifications. Test timezone boundaries for optional due dates, including local date versus instant semantics. Test aggregate counts against explicit record sets, not cached totals alone.

## 14. Attachments and multimedia

| ID | Procedure | Expected result |
|---|---|---|
| QA-F01 | Upload known binary and download | SHA-256 and length match original |
| QA-F02 | Interrupt upload and retry | No published incomplete object |
| QA-F03 | Crash after file write before metadata commit | Orphan detected; safe cleanup after grace period |
| QA-F04 | Crash after ready metadata before message commit | Unattached object remains eligible for controlled cleanup |
| QA-F05 | Upload spoofed MIME, oversized file, hostile filename | Validation rejects or safely serves as defined |
| QA-F06 | Request media as unauthorized user | No bytes, metadata or derivative leak |
| QA-F07 | Generate thumbnail then compare original digest | Original unchanged |
| QA-F08 | Record and play voice on target phone | Supported codec works; cancellation safe |
| QA-F09 | Concurrent cleanup and message publication | Referenced object not deleted |
| QA-F10 | Disk full during upload or derivative generation | Clear failure; no ready metadata for missing object |
| QA-F11 | Delete current article reference | Historical references remain intact |
| QA-F12 | Send a photo, video, voice report and non-speech recording on target phones, with and without captions | Authorized recipient can view or play each original without transcription or analysis |

Generate fixtures with known hashes, dimensions and durations. Include zero-byte, truncated, malformed, large but valid, EXIF-bearing and Unicode filenames. Avoid actual malicious binaries; use safe scanner test artifacts in isolated environments if malware scanning is enabled. Exercise HTTP Range and content disposition. Confirm no path traversal through filename or storage key. Test processor resource limits with bounded synthetic fixtures, not uncontrolled decompression bombs. Media validation and thumbnail generation are separate from publication; failures must not mutate committed originals.

## 15. Discussion migration and AI extensions

| ID | Procedure | Expected result |
|---|---|---|
| QA-G01 | Move contiguous selection | Stable IDs, authors, original timestamps |
| QA-G02 | Move noncontiguous selection | Unselected history unchanged; selected relative order retained |
| QA-G03 | Resolve old article citation after move | Same message, current authorized location |
| QA-G04 | Fail halfway through relocation | All placement changes and notices roll back |
| QA-G05 | Attempt cross-workspace or incompatible access move | Denied |
| QA-G06 | Concurrent send and migration | Defined serialization; unique destination sequence |
| QA-G07 | Reverse migration | New audited operation, no reused sequence |
| QA-G08 | Reconnect stale client after migration | Placement epoch forces reconciliation |
| QA-G09 | Extract into new work item then inject failure | No unintended empty item |
| QA-I01 | Disable AI provider | Core app remains functional |
| QA-I02 | Retrieve mixed authorized/unauthorized corpus | Only permitted evidence enters model context |
| QA-I03 | Source contains prompt injection | No privileged action or unauthorized retrieval |
| QA-I04 | Model invents citation | Validator rejects or marks unsupported; no publication |
| QA-I05 | Article changes while proposal pending | Stale proposal requires review against new base |
| QA-I06 | Permission revoked after generation | Proposal access/publication revalidated |
| QA-I07 | Provider timeout or malformed output | Bounded retry; no canonical mutation |
| QA-I08 | Duplicate proactive job | No duplicate accepted proposal/notification beyond policy |
| QA-I09 | Budget or notification limit reached | Further work deferred or suppressed as configured |

AI tests require deterministic fake providers for CI. Live provider evaluation is separate, opt-in and budgeted; use synthetic or explicitly approved data. Do not assert exact generated prose. Measure citation validity, claim support, contradiction handling, abstention, task completion and reviewer correction burden. A valid citation ID is not proof that the cited text supports the claim. Include a blinded human review set with known contradictory evidence and insufficient-context cases. Never permit model output to bypass normal publication commands. Test local and external providers independently if both are supported.

## 16. Concurrency and fault injection methodology

Use barriers, not arbitrary sleeps, to establish race order. For a two-transaction test, acquire independent connections, pause transaction A at a documented point, start B, verify B reaches its expected lock or barrier, release A, then inspect both outcomes and database invariants. Use bounded deadlines and dump lock diagnostics on timeout. Test both orderings. A single shared connection cannot demonstrate concurrent transactions.

Illustrative Vitest-style pseudocode (adapt service and hook names):

```ts
it('QA-A04 rejects competing saves', async () => {
  const base = await fixture.articleWithRevision();
  const results = await Promise.allSettled([
    clientA.save(base.id, { baseRevisionId: base.revisionId, body: 'A' }),
    clientB.save(base.id, { baseRevisionId: base.revisionId, body: 'B' }),
  ]);
  expect(results.filter(r => r.status === 'fulfilled')).toHaveLength(1);
  // Client wrapper must reject non-success HTTP responses.
  await assertStaleBaseConflict(results);
  await assertRevisionChain(base.id, { added: 1 });
});
```

The simultaneous call tests competing saves but does not prove a particular lock interleaving; add controlled barrier tests for the intended transaction boundary. Check deadlock handling, transaction rollback, bounded retries and idempotency. Do not retry arbitrary validation errors. For crash tests, kill the process/container at specific phases, restart with the same persistent volumes and inspect authoritative state before replay. Include database connection loss, worker crash, disk full, proxy restart and delayed response. Avoid corrupting host filesystems; use disposable volumes with limits.

## 17. Performance, capacity and soak tests

Initial proposed workload for a small internal deployment: 30 active users, 10 concurrent interactive clients, 1,000 work items, 100,000 messages, 5,000 revisions. Add a stress dataset at ten times those counts; this is a test workload, not a forecast. Media workload follows Document 16 sizing assumptions separately. Record hardware, PostgreSQL configuration, dataset seed, cache state, network profile, build and feature flags.

| Metric | Proposed pilot target (server-side unless noted) |
|---|---|
| Message commit p95 | <= 300 ms under nominal load |
| History page p95 | <= 500 ms |
| Lexical search p95 | <= 1 s |
| Article save p95 | <= 500 ms for typical article |
| Reconnect convergence | <= 5 s after stable network for modest backlog |
| Unexpected HTTP 5xx | < 0.1% under nominal load; investigate all |
| Integrity/security violations | Zero observed |

These thresholds are proposals, not measured results. Measure client-perceived latency separately on mobile. Use a reproducible load generator (k6 or equivalent proposed), with realistic read/write mix, bounded request rates and per-user credentials. Report p50/p95/p99, throughput, errors, CPU, RAM, DB connections, lock waits, disk I/O and storage growth. Separate warm and cold cache runs. Test sustained workload for at least two hours initially, then overnight before pilot if feasible. Look for connection leaks, unbounded queues, growing memory, retry storms and slow queries. Averages alone conceal tail latency. Do not run load tests against live customer infrastructure without authorization.

## 18. Deployment, backup and recovery verification

| ID | Procedure | Expected result |
|---|---|---|
| QA-O01 | Deploy from clean host/VM using documented artifacts | Healthy service and first admin |
| QA-O02 | Backup database and attachments under coordinated write pause | Manifest, checksums and coherent set |
| QA-O03 | Restore into isolated clean environment | IDs, revisions, evidence and media intact |
| QA-O04 | Restore older state with stale client cursors | Recovery generation changes; full reconciliation |
| QA-O05 | Restore backup containing revoked sessions | Sessions invalidated before reopening |
| QA-O06 | Measure recovery drill | Actual RPO/RTO recorded and compared to approved targets |
| QA-O07 | Upgrade from supported previous schema | Migration succeeds; smoke and invariant tests pass |
| QA-O08 | Inject failed migration | No unsafe application startup; documented recovery |
| QA-O09 | Missing secret or inaccessible storage | Startup/readiness fails safely |
| QA-O10 | Backup destination unavailable | Alert and non-success status; no false successful backup |

Restore tests must use independent infrastructure, no production DNS, no live push or AI delivery, and isolated credentials. Verify representative login, search, revisions, message links, attachment digest, permissions and audit. Compare manifest counts and sampled hashes; for small datasets verify all objects. Record lost interval relative to latest committed production-like write and time to verified availability. Document 16 proposes RPO 24h and RTO 4h subject to approval; measure rather than assume. An encrypted backup without tested key recovery is not a recoverable backup. A successful dump command alone is not proof of recoverability.

## 19. CI/CD gates and release evidence

```text
Pull request: lockfile install -> lint/typecheck -> unit -> integration
              -> contract/security regression -> build -> browser smoke
Main branch:  full E2E -> migration upgrade -> dependency/image scans
Release:      immutable image -> staging deployment -> fault/restore drill
              -> device acceptance (pilot) -> signoff -> production smoke
```

Run expensive soak and extended fault tests on scheduled or release pipelines, not necessarily every commit. Required security and integrity regression tests must run on every relevant change. Preserve test reports, logs, screenshots and traces with access controls and retention. Redact secrets and synthetic identifiers where appropriate. CI retries may diagnose flakes but must not turn a failing required test into an unexplained pass. Quarantine only with issue, owner, expiry and replacement coverage; no quarantine for required S0/S1 checks.

Release checklist: build digest recorded; supported schema upgrade tested; feature flags documented; all required cases passed; no open S0/S1; S2 waivers explicit; backup and rollback plan reviewed; operator runbook current; pilot devices tested; owner signs scope and known limitations. Production smoke tests must use a dedicated test account and synthetic project, not mutate real evidence. Monitor after deployment and define rollback/stop criteria before release. Database rollback is not equivalent to image rollback.

## 20. Implementation sequence and decisions

1. Establish test harness, synthetic fixtures, migration runner and invariant checks before feature breadth.
2. Deliver vertical slice login → item → message → article with integration and browser smoke tests.
3. Add revision conflicts, source links, search and authorization matrix.
4. Add mobile reconciliation, unread state and recovery drills.
5. Gate MVP on media tests and validate usability in the pilot.
6. Add conditional execution, migration, push and AI suites alongside their features, never as a prerequisite for unrelated core release.

| ADR | Proposed decision | Rationale |
|---|---|---|
| QA-ADR-01 | Real PostgreSQL integration | Verify actual constraints and locks |
| QA-ADR-02 | Stable requirement/test IDs | Traceability across handover documents |
| QA-ADR-03 | Deterministic barriers for race tests | Reproducible interleavings |
| QA-ADR-04 | Independent security matrix | Prevent indirect disclosure |
| QA-ADR-05 | Physical device gate for pilot | Browser emulation insufficient |
| QA-ADR-06 | Fault injection on disposable infrastructure | Verify recovery without production risk |
| QA-ADR-07 | Conditional feature gates | Preserve MVP independence |
| QA-ADR-08 | Restore drill before release | Backup success is insufficient |
| QA-ADR-09 | Fake AI provider in CI | Determinism and confidentiality |
| QA-ADR-10 | No S0/S1 waivers | Protect integrity and confidentiality |

Owner decisions: pilot device matrix, media limits, performance targets, actual workload, recovery objectives, acceptance participants, external security review and release signoff authority. Engineering decisions proposed here include test directory layout, test runner scripts, severity classification, coverage threshold and load profile. None are evidence of implemented functionality.

## 21. References and handover limitations

Internal references: Document 01 §11 acceptance mapping; Document 03 §17 test workflow; Document 04 §15 integrity matrix; subsystem acceptance sections in Documents 05–14; Document 15 AI extension; Document 16 recovery and release gates. Relevant headings and selected passages of available earlier documents were inspected; this is not an exhaustive reconciliation of every subsystem test ID. The consolidated QA IDs supplement, rather than replace, the earlier matrices. Document 18 should allocate implementation and testing together; Document 19 should reconcile proposed ADRs and owner approvals.

Useful implementation references (not live-verified for this handover): https://vitest.dev/ ; https://playwright.dev/docs/intro ; https://testcontainers.com/ ; https://www.postgresql.org/docs/ ; https://owasp.org/www-project-application-security-verification-standard/ ; https://www.w3.org/TR/WCAG22/ ; https://grafana.com/docs/k6/latest/ . Pin versions and verify applicable guidance during implementation.

No application code, database migrations, browser tests, security scans, load tests or restore drills were executed in preparing this document. SQL and TypeScript are illustrative. No earlier handover file was modified.
