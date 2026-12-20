# 09 — Search and Knowledge Discovery

**Status:** Draft implementation handover  
**Dependencies:** Documents 01–08; authorization policy in 11; multimedia in 12; migration in 13; AI in 15.  
**Scope:** MVP lexical retrieval, optional pilot filters and identifier matching, future semantic discovery.  
**Implementation baseline:** PostgreSQL, TypeScript/Fastify, React/Vite, same-origin authenticated API.

This document is a specification, not tested production code. Proposed limits and ranking weights require validation. Where a later security policy differs, the stricter policy governs. Do not silently implement deferred features.

## 1. Purpose and product behavior

The application captures technical knowledge as a by-product of everyday communication. Search is the mechanism that makes that accumulated knowledge useful to someone who was not present when it was recorded. It must not require knowing the original technician, customer group, date or exact hierarchy. A technician investigating a recurring fault should find a prior investigation, read its current article and inspect original evidence if needed. Supervisors should be able to find observations that have not yet been curated.

Search is not an answer generator. It retrieves records; a matching observation may be mistaken, a current article may be incomplete, and a historical revision may have been superseded. The interface must distinguish these categories without implying that a high score means technical correctness. Search must not automatically create links, alter articles, move messages or mark issues resolved.

| ID | Requirement | Scope |
|---|---|---|
| SRCH-001 | Find work items by title and relevant text | MVP-core |
| SRCH-002 | Search current article content and discussion messages | MVP-core |
| SRCH-003 | Navigate directly to the relevant source | MVP-core |
| SRCH-004 | Restrict results and excerpts to authorized content | MVP-core |
| SRCH-005 | Filter by hierarchy, subject and tags | MVP candidate |
| SRCH-006 | Discover similar problems through semantic retrieval | Post-MVP |

Derived requirements in this document use SD identifiers. They refine, rather than replace, Document 01. SD-001: results identify record type and stable ID. SD-002: publication is reflected by the next authorized database search. SD-003: search is read-only. SD-004: errors must not masquerade as no matches. SD-005: permission checks apply equally to all retrieval methods. SD-006: query and index work is bounded. SD-007: obsolete article content is excluded by default. SD-008: no search-specific mandatory metadata entry by technicians.

## 2. Scope and corpus

| Record | Default search | Notes |
|---|---|---|
| Work item | Yes | Title, current placement; stable item ID |
| Current article | Yes | Current revision body; article and revision IDs |
| Message | Yes | Immutable text; current conversation placement |
| Historical article revision | No | Explicit future history mode |
| Archived work item | Proposed include | Clearly label archive state; archive is not deletion |
| Tags | Filter candidate | Not automatically mixed into body ranking |
| Relationships | Related-item navigation | Not implicit permission or relevance boost |
| Markers | Filter candidate | Review/important are not truth signals |
| Attachments | No | Filename and extracted content later |
| AI drafts | No | Unpublished proposals not authoritative corpus |

Archived work can contain valuable solutions. Proposed default includes readable archived records with a visible label and an optional active-only filter. This differs from hiding archives in an active-work tree. Confirm before implementation. No search across workspaces by default; cross-project means within the authorized workspace, not across unrelated tenants.

## 3. Architecture and ownership

```mermaid
flowchart TD
    UI[Search route and result UI] --> API[Search REST endpoint]
    API --> AUTH[Session and authorization service]
    API --> Q[Query parser and validation]
    AUTH --> S[Search service]
    Q --> S
    S --> DB[(PostgreSQL canonical tables and GIN indexes)]
    S --> P[Authorized excerpt and result projection]
    P --> UI
    UI --> R[Existing stable resource resolvers]
    R --> AUTH
```

The search module owns parsing, retrieval, scoring, cursor handling and result formatting. It does not own work items, article publication or message persistence. Other modules expose authorized read scopes and stable resource resolution. The MVP queries canonical tables directly. There is no asynchronous search index to keep in sync, no search broker, and no mandatory pgvector or external service. PostgreSQL indexes update transactionally with their underlying rows. Read from the primary initially; a replica introduces visibility lag and permission-revocation complications.

Suggested repository layout (adapt to 03 conventions):

```text
modules/search/
  search.routes.ts
  search.schemas.ts
  search.service.ts
  search.repository.ts
  query-parser.ts
  ranking.ts
  cursor.ts
  excerpt.ts
  search.integration.test.ts
features/search/
  SearchPage.tsx
  SearchInput.tsx
  SearchFilters.tsx
  SearchResult.tsx
  search.api.ts
```

Do not allow frontend or AI clients to submit arbitrary SQL, tsquery expressions, ranking formulas or index definitions. Search service is reusable internally, but every invocation carries actor and workspace context. A system actor does not automatically have permission to disclose everything to a user.

## 4. Language and query semantics

Industrial conversations mix Indonesian, English, vendor-specific abbreviations and numeric labels. Examples include `bearing panas`, `rantai stenter`, `SC125X200SH`, `0.35 MPa`, `Q0.0`, `C02.D.1`, `MD520`, `LM31B(C)` and `S7-200 SMART`. English stemming applied indiscriminately to mixed text is not appropriate. PostgreSQL `simple` configuration lowercases tokens without language-specific stemming or stop-word elimination; it still uses the PostgreSQL parser and does not guarantee preservation of punctuation-heavy identifiers as single lexemes.

Use `websearch_to_tsquery('simple', $query)` for lexical mode. Unquoted terms are combined by AND, quoted terms request phrase matching in token space, OR is recognized and minus denotes exclusion. Phrase matching is not byte-for-byte equality. Explain syntax in optional help, not in the ordinary composer. Use `plainto_tsquery` if a literal-words mode is later offered. Never pass raw input to `to_tsquery` or interpolate SQL.

Examples and expected intent (actual tokenization must be tested):

| Input | Intended behavior |
|---|---|
| `bearing panas` | Both lexical terms occur in one record |
| `"chain tension"` | Adjacent phrase tokens |
| `bearing OR bantalan` | Either term |
| `bearing -motor` | Bearing without motor in that record |
| `C02.D.1` | Prefer exact identifier mode if lexical misses |
| `LM31B(C)` | Literal substring mode preserves punctuation |
| `0.35 MPa` | Numeric and unit terms; no unit conversion |
| `rantai` | No automatic translation to chain |

No stemming, synonym expansion, typo correction, fuzzy search, transliteration or automatic unit conversion is promised. Do not silently change a query because a result is absent. Offer an explicit alternative search mode when appropriate. Mixed case should match case-insensitively in both baseline modes. Unicode normalization and locale-specific case behavior require corpus tests; do not rewrite canonical evidence to improve matching.

### 4.1 Validation

Proposed limits: 256 Unicode code points and 1 KiB UTF-8 query size, 25 lexical terms/operators after parsing, default page 30, maximum 100. Reject control characters except ordinary whitespace; trim outer whitespace for search only. Empty input shows a search landing state, not all messages. Reject parsed queries with no lexemes or no indexable positive component (including pure exclusion or OR with unrestricted negation); inspect `numnode` and `querytree`, treating empty or `T` indexable tree as unsupported. Return a clear validation message. These checks are not a substitute for statement timeouts. Limit scope IDs, filters and cursor length. Parse dates as UTC ISO timestamps and reject reversed intervals. Do not silently truncate query text.

### 4.2 Identifier mode

Exact substring search is proposed as an MVP candidate or early pilot requirement because technical identifiers are common. Implement an explicit `literal` mode using case-insensitive substring matching. It is not exact whole-token matching: `MD520` can match `MD520A`. Label it accordingly. For strict identifiers later, add a curated or extracted identifier field with a documented boundary grammar; avoid imposing word-boundary regex rules that break punctuation-rich labels.

Use escaped LIKE patterns, not user-controlled regular expressions. Escape backslash, percent and underscore before surrounding with percent. Example in TypeScript:

```ts
function literalPattern(q: string): string {
  return '%' + q.toLowerCase().replace(/[\\%_]/g, '\\$&') + '%';
}
```

Bind the result to `lower(body) LIKE $pattern ESCAPE E'\\\\'` (verify SQL string escaping in the actual driver). Database lowercasing and JavaScript lowercasing can differ for some Unicode characters; production should preferably lowercase both operands in PostgreSQL with consistent collation. Restrict broad literal queries to at least three characters initially; shorter terms such as `PE` can use lexical search or a narrow scope. Do not claim trigram acceleration for all short or punctuation-only patterns. Keep literal mode separate from lexical mode initially to make ranking and behavior understandable.

## 5. Physical index design

Document 04 already defines these indexes; do not duplicate them in a new migration if they exist.

```sql
CREATE INDEX work_items_title_fts ON km.work_items
  USING gin (to_tsvector('simple'::regconfig,title));
CREATE INDEX messages_body_fts ON km.messages
  USING gin (to_tsvector('simple'::regconfig,body));
CREATE INDEX article_revisions_body_fts ON km.article_revisions
  USING gin (to_tsvector('simple'::regconfig,body));
```

The query expression must match the indexed expression and configuration. Explicit configuration avoids dependence on session defaults. GIN finds matching rows but does not supply rank order. PostgreSQL may choose a sequential scan for small tables or common terms; do not force index usage without evidence. The article index contains all revisions, even though default retrieval joins only current pointers. This is correct but may become inefficient if revision history dominates. Measure before replacing it.

Optional literal acceleration, subject to extension availability and measured workload:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
-- Assuming extension operators are installed in a trusted search_path schema.
CREATE INDEX messages_body_trgm ON km.messages
  USING gin (lower(body) gin_trgm_ops);
CREATE INDEX work_items_title_trgm ON km.work_items
  USING gin (lower(title) gin_trgm_ops);
CREATE INDEX article_revisions_body_trgm ON km.article_revisions
  USING gin (lower(body) gin_trgm_ops);
```

Do not install these automatically without operator approval. Trigram indexes add storage and write amplification. Very short or punctuation-only patterns may have no useful extractable trigrams and can degrade to broad scans. Limit and time out such queries. Use concurrent index creation for large live tables where appropriate; `CREATE INDEX CONCURRENTLY` cannot run inside a transaction block and failed builds may leave invalid indexes. Migration tooling must support that explicitly. Check index validity and analyze after deployment.

### 5.1 Current article projection (deferred optimization)

If measurements justify it, introduce a `current_article_search` table keyed by workspace and article, containing current revision ID, extracted searchable text and vector. Update it in the same publication transaction as the current pointer. Do not make it a second authoritative article store. A composite FK to revision ownership and integrity checks prevent mismatched rows. Initial rebuild must account for concurrent publication (lock per article or compare current pointer and retry). Validate completeness before switching readers. Keep old index until rollback is safe. Authorization still joins current canonical ownership; projection is not an ACL. Do not implement this in core merely for architectural elegance.

## 6. Authorization and scope

Document 04 establishes workspace isolation and Document 11 will finalize access policy. Search must reuse the same effective read predicate as direct item, article and message retrieval. Workspace membership alone is insufficient if restricted items exist. Conversation participation is not an ACL. Search must not bypass restrictions through a join, snippet, rank, count, autocomplete, related-item link or cursor.

For SQL examples below, `authorized_items` denotes a server-generated relation containing exactly the item IDs readable by the current actor under the approved policy. It is a conceptual integration contract, not an existing table. If item visibility and message/article visibility differ, apply the additional resource-level predicates in each branch. The authorization module must provide this relation or equivalent predicates; do not implement it as a client-supplied list. Resolve actor from authenticated session and validate active membership on every request. Restrict workspace in every join even where UUIDs are globally unique.

Permission filtering must occur before final limit and before constructing returned excerpts or aggregations. SQL optimizer evaluation order is not a confidentiality guarantee; no user-supplied functions, no leaking SQL errors, and no unauthorized rows serialized to the client. Timing side channels cannot be eliminated by ordinary query filtering; assess threat model in 11. Search should not return a global hit count and then filter on the client. Recheck authorization when opening a result. A permission change between requests may make a result unavailable; use the generic unavailable behavior from 08. In-flight responses are subject to the read snapshot and revocation semantics of 11; do not claim instantaneous revocation of already delivered bytes.

### 6.1 Hierarchy filters

Optional scope: selected item only or its subtree. Resolve root under current permissions. Traverse canonical adjacency list with a recursive CTE using workspace constraints and cycle protection. Intersect with authorized item relation; do not assume a readable parent grants access to descendants. Whether a readable descendant beneath a hidden ancestor can be returned is a policy decision; breadcrumb generation must not reveal hidden titles. Limit traversal cost and reject corrupt hierarchy safely. Tags are filtered using `EXISTS` on `work_item_tags` to avoid duplicate results. A message inherits its current item's tags for search filtering; do not confuse this with message markers.

## 7. Retrieval and ranking

Return distinct result types rather than flattening all content into one opaque text corpus. Search a title, a current article body and each individual message body independently. Terms spread across multiple messages do not satisfy an AND query in core. Cross-message synthesis belongs to future retrieval. Current article and title hits may appear separately; do not deduplicate them by dropping evidence. UI can group by item later if users find repeated results distracting.

Initial ranking is a deterministic heuristic, not calibrated relevance. Use `ts_rank_cd` with normalization 32 (rank/(rank+1)) to keep lexical scores bounded; this does not make scores statistically comparable across record types. Proposed type multipliers: title 1.4, current article 1.2, message 1.0. No recency boost initially because old industrial solutions may remain valid. Exact title equality can receive a small explicit bonus later after evaluation. Keep ranking version in cursor. Prefer transparent type filters to complex tuning. Use integer score buckets (e.g. floor(score * 1000000)) and stable tie-breakers to avoid floating-point cursor round-trip issues.

### 7.1 Reference SQL: lexical retrieval

The following illustrates the query shape, not a drop-in prepared statement. Replace the authorization placeholder with the approved relation and apply resource-level policy if needed. Parameters: workspace, parsed query input, cursor score/type/id (nullable first page), limit plus one. Additional filters belong in `visible_items` or branch-specific predicates. IDs in results are canonical resource IDs; article revision ID is separate.

```sql
WITH q AS (
  SELECT websearch_to_tsquery('simple'::regconfig, $2) AS query
), visible_items AS (
  SELECT w.id, w.title, w.archived_at
  FROM km.work_items w
  JOIN authorized_items ai ON ai.id = w.id
  WHERE w.workspace_id = $1
), hits AS (
  SELECT 'item'::text AS kind, w.id AS id, w.id AS item_id,
         NULL::uuid AS revision_id,
         floor(1400000 * ts_rank_cd(to_tsvector('simple',w.title),q.query,32))::bigint AS score
  FROM visible_items w CROSS JOIN q
  WHERE to_tsvector('simple'::regconfig,w.title) @@ q.query
  UNION ALL
  SELECT 'article', a.id, a.work_item_id, r.id,
         floor(1200000 * ts_rank_cd(to_tsvector('simple',r.body),q.query,32))::bigint
  FROM km.articles a
  JOIN visible_items w ON w.id=a.work_item_id
  JOIN km.article_revisions r ON r.workspace_id=a.workspace_id
    AND r.article_id=a.id AND r.id=a.current_revision_id
  CROSS JOIN q
  WHERE a.workspace_id=$1
    AND to_tsvector('simple'::regconfig,r.body) @@ q.query
  UNION ALL
  SELECT 'message', m.id, c.work_item_id, NULL::uuid,
         floor(1000000 * ts_rank_cd(to_tsvector('simple',m.body),q.query,32))::bigint
  FROM km.messages m
  JOIN km.conversations c ON c.workspace_id=m.workspace_id AND c.id=m.conversation_id
  JOIN visible_items w ON w.id=c.work_item_id
  CROSS JOIN q
  WHERE m.workspace_id=$1
    AND to_tsvector('simple'::regconfig,m.body) @@ q.query
)
SELECT kind,id,item_id,revision_id,score FROM hits
WHERE $3::bigint IS NULL OR score < $3
   OR (score=$3 AND (kind,id) > ($4::text,$5::uuid))
ORDER BY score DESC,kind ASC,id ASC
LIMIT $6;
```

Use a fixed collation or numeric kind discriminator if cursor ordering must remain stable across database collation changes. The CTE plan may materialize visible items and inhibit title index use; inspect actual plans and rewrite title branch against canonical table plus authorization predicate if necessary. Do not add arbitrary per-branch candidate caps that silently omit globally higher-ranked results. If broad queries exceed budget, return a refine-query error rather than pretending the truncated result set is complete. Hydrate the bounded page with authorized metadata and excerpts using the same read snapshot or revalidate all selected records. A short read-only REPEATABLE READ transaction is one proposed approach for two-stage retrieval; do not hold it across HTTP requests. Default READ COMMITTED remains appropriate for single-statement retrieval.

Literal mode uses the same branch ownership and scope logic, replacing the match expression with escaped substring matching and a separate deterministic ranking (proposed title equality first, then type, then stable ID). Do not combine lexical and literal scores without calibration. Type-specific filters should omit irrelevant branches entirely. For date filters define semantics per type: message creation, article revision commit, item update; label this as activity date rather than a uniform creation date. Defer date filter until users need it.

## 8. Pagination and consistency

Use keyset pagination over `(score DESC, kind ASC, id ASC)` and fetch one extra row. Return at most requested limit and an opaque cursor for the last returned row if more exist. Cursor contains version, ranking version, workspace, actor binding, normalized query/filter fingerprint and last sort tuple. Encode and authenticate with a server-side HMAC; validate size, signature and all fields. Do not put raw query text or private excerpts in cursor. Cursor is not authorization. Recheck session and scope each page. Decimal strings for bigint values in JSON; never coerce arbitrary database bigint to JavaScript Number.

Results are live, not a frozen snapshot across pages. A newly published article may change rank and appear twice or be missed during an ongoing pagination session. Client deduplicates by kind and stable ID; refresh restarts from page one. A deleted or newly restricted result is omitted. Explain this behavior rather than promising exactly-once traversal. For audit-grade exports later, design a separately authorized snapshot operation. No long-lived database transaction or server-side cursor tied to a mobile session.

## 9. API contract

Proposed route follows `/api/v1` conventions from 05–08. Use POST for the search request to avoid query strings in ordinary API access logs; it is a read-only operation and safe to retry with bounded backoff. The frontend route can still contain `q` for navigation per 08; this exposes search terms to browser history, so consider local-only query state for sensitive deployments. No cache of private responses.

```http
POST /api/v1/workspaces/{workspaceId}/search
Content-Type: application/json
```

```json
{
  "query": "bearing panas",
  "mode": "lexical",
  "types": ["item", "article", "message"],
  "scope": null,
  "includeArchived": true,
  "limit": 30,
  "cursor": null
}
```

Optional pilot scope: `{ "itemId": "<uuid>", "includeDescendants": true }`; optional `tagIds` with explicit AND semantics. Unsupported options return validation error rather than being ignored. The workspace path must be validated against session; if 11 chooses another workspace-selection convention, reconcile routes before coding. Request never accepts actor ID or ACL hints. Unknown modes are rejected.

```json
{
  "results": [
    {
      "kind": "article",
      "id": "018f0000-0000-7000-8000-000000000010",
      "workItemId": "018f0000-0000-7000-8000-000000000011",
      "revisionId": "018f0000-0000-7000-8000-000000000012",
      "title": "Stenter chain system",
      "archived": false,
      "timestamp": "2026-12-18T10:00:00Z",
      "excerpt": [
        {"text": "Periksa ", "match": false},
        {"text": "bearing", "match": true},
        {"text": " jika motor ", "match": false},
        {"text": "panas", "match": true}
      ],
      "href": "/articles/018f0000-0000-7000-8000-000000000010"
    }
  ],
  "nextCursor": null,
  "rankingVersion": "lexical-1"
}
```

Example values are illustrative. Message results include authorized author display name, original timestamp and canonical `/messages/:id` link. Item results link to `/w/:workspaceId/items/:itemId`. Article results open current article by default; include exact matched revision ID so UI can offer an explicit historical link if current revision changed since search. Do not silently imply that an excerpt from an old revision is still current. Breadcrumbs optional and permission-filtered. Do not expose raw score unless needed for restricted debugging. No total count in core. Response headers `Cache-Control: private, no-store`.

| Condition | Proposed status/code |
|---|---|
| Invalid input or unsupported mode | 422 SEARCH_INVALID_QUERY |
| Invalid or mismatched cursor | 422 SEARCH_INVALID_CURSOR |
| Unauthenticated | 401 |
| Workspace or scope unavailable | 403/404 per 11 |
| Query budget exceeded | 503 SEARCH_BUDGET_EXCEEDED |
| Transient database unavailable | 503 SEARCH_UNAVAILABLE |
| Successful zero matches | 200, empty results |

Use existing structured error envelope and request ID from 03. Never return SQL text, query plans or private excerpts in errors. Search-specific load shedding is an operational protection, not the deferred AI expert-notification rate limiting feature.

## 10. Excerpts and rendering

Generate excerpts only for authorized page results. PostgreSQL `ts_headline` can help identify fragments but its output is not safe HTML. It can also be expensive for large bodies, so do not compute it for every candidate before ranking. Initial implementation can return a bounded plain-text fragment without highlights; highlighted segments are a proposed UX improvement. Never interpret message content or search excerpts as Markdown or HTML. React text nodes escape content; avoid `dangerouslySetInnerHTML`.

If using `ts_headline`, choose marker tokens that cannot collide with input (verify or escape them), parse into text segments, and render segments as text with a mark element for matches. Handle malformed markers by falling back to plain text. Bound excerpt length (proposed 240–400 characters) and segment count; truncate on Unicode-safe boundaries. Do not leak full article bodies in search payloads. Literal mode finds matching substring and extracts surrounding context with consistent case handling. Avoid using offsets from case-folded text directly on original strings where folding changes length. If reliable offset mapping is unavailable, return unhighlighted excerpt. A fragment may not include every matched term; UI must not imply otherwise.

Markdown raw body may contain syntax, URLs and citations that produce noisy matches. Core indexes raw body per 04; excerpts should be clearly plain text. Future extraction should use a reviewed Markdown parser, exclude non-content link destinations if appropriate, preserve technical code blocks and headings, and retain mappings to source revision. Do not fetch external links during indexing. Never index secret URLs or hidden attachment metadata without policy review. Search is not a substitute for preventing secrets from being stored in articles.

## 11. Frontend interaction

```text
Search workspace: [ bearing panas              ]
[All] [Articles] [Messages] [Work items]
Scope: All projects     Archived: Included
------------------------------------------------
ARTICLE  Stenter chain system
Customer A / Stenter retrofit
...periksa bearing jika motor panas...
------------------------------------------------
MESSAGE  Technician A · 18 Dec 2026 09:15
Customer B / Motor investigation
...bearing panas setelah 20 menit...
------------------------------------------------
[Load more]
```

Mobile search is a dedicated route, not a tiny overlay over chat. Keep search accessible from workspace navigation and current item. Provide optional search-within-current-item shortcut. Display current scope clearly to prevent confusing zero results with global absence. Result type, item context, archive status and author/time where appropriate must be visible. No mandatory advanced syntax. Preserve search state when navigating back, subject to privacy and session policy. Do not clear an unsent chat draft when opening search.

Debounce input (proposed 300 ms), cancel obsolete requests using AbortController and ignore responses whose request generation no longer matches current query. Cancellation at browser does not guarantee database cancellation; enforce server timeout and propagate cancellation where driver supports it. TanStack Query keys include actor/session generation, workspace, query, mode and filters; cursor is page parameter. Clear search cache on logout, workspace switch or permission invalidation. Do not persist authenticated results to service worker, IndexedDB or localStorage in core. Search route failure must not disrupt composer or article editor.

States: initial, loading, results, no results, validation error, unavailable, permission changed, pagination loading/error. Keep prior results only if clearly labeled as belonging to previous query; simpler MVP clears them on new query. A failed next page should preserve existing authorized results and allow retry. Keyboard focus and screen reader announcement must distinguish loading from empty. Avoid announcing every keystroke; announce settled result state. Touch targets and localization follow 08. No global suggestions from private content in browser cache.

## 12. Knowledge discovery and relationships

Lexical search solves known-term retrieval; discovery solves the harder problem of recognizing that an investigation is relevant despite different wording or placement. Core supports explicit work-item links (`related`, `references`) and tags from 02/04. A result can lead to the item's article, related work and source messages. Related items are independently authorized. Relationship direction and type must remain visible; do not infer causation or dependency from a related link.

Example: a supervisor investigating stenter chain slack searches `chain tension`, finds an older investigation, reads the current article, follows cited observations and manually links the prior work to the new item. The older finding may involve different chain geometry or operating temperature; the system should not label it a proven solution for the new machine. Search result selection never creates a relationship automatically. Curation remains a separate explicit action under 07.

Potential pilot enhancement: within-item search, tag filtering, review-marker filter and related-items panel. Avoid an elaborate graph visualization initially. A simple list with relationship label and authorized context is sufficient. Do not use employee participation as a relevance boost without evaluation; it can reinforce knowledge silos. Expert discovery and AI suggestions remain in 15.

## 13. Future semantic and hybrid retrieval

Deferred. pgvector can add embedding similarity without introducing a separate database. Do not install it or call external embedding services for MVP. Define an embedding projection keyed by workspace, source kind, stable source ID, immutable revision/version ID, chunk ordinal, content hash and embedding model/version. Dimension and distance metric depend on selected model; do not hardcode them before evaluation. Use typed foreign keys or separate per-source tables rather than unchecked polymorphic IDs. Store source spans and extraction version for provenance. Embeddings are derived sensitive data, not anonymous metadata.

Chunk current articles by headings and bounded token windows; preserve code blocks and units. Messages may be short enough individually, but context windows across adjacent messages can improve retrieval; record every included message ID and enforce authorization on all members of a chunk. Never combine restricted and public messages into a chunk visible to a broader audience. Prefer current article chunks for consolidated knowledge and clearly label message evidence. Historical chunks excluded by default. A publication or migration event should invalidate stale projection records; retrieval must still join canonical current pointers and permissions so delayed indexing cannot leak obsolete or moved content. Background jobs are idempotent by source version and model. Re-embedding uses parallel versioned projection and explicit cutover, not mixed incompatible vectors.

Start with exact vector distance on small authorized corpora. Approximate HNSW/IVFFlat indexes may return fewer matches after filtering; evaluate recall under actual workspace/ACL selectivity and installed pgvector version. Do not fetch unrestricted nearest neighbors and return them before filtering. Hybrid ranking can use reciprocal rank fusion over authorized lexical and vector candidate lists; tune candidate depth and measure recall. Similarity is not confidence or truth. External embedding providers require explicit privacy, retention and deployment review. Local models may be preferable for customer data but have hardware and quality tradeoffs. AI answer generation must cite exact source revisions and remain separate from retrieval.

## 14. Future migration, multimedia and history

Discussion migration (13) changes placement, not message identity. Search joins messages to current conversation and work item on every request, so moved messages appear in their new authorized location without rewriting immutable text or GIN index. Any future denormalized projection must update placement or resolve it canonically. Old permalinks remain stable. Migration notices must not disclose restricted destination names. If a message becomes inaccessible after migration, old search results and citations must follow 11/13 disclosure policy. Do not index copied duplicates as a substitute for moving.

Attachments (12): filename search, OCR, speech transcription and document extraction are distinct corpus expansions. Store extraction status and source file version; label machine-generated text and preserve original media. Restrict extraction jobs, resource consumption and file type handling. Never assume a transcript is exact. Search permission follows attachment and parent resource; extraction output must not broaden visibility. Do not index temporary uploads, failed uploads or deleted/redacted content. OCR/transcription are not core requirements.

Historical search: explicit mode, separate labels and exact revision URLs. Do not mix superseded conclusions into default current-knowledge results. A future historical query may return several revisions of one article; group or filter deliberately. Retention and exceptional redaction must remove or rebuild derived indexes and embeddings according to policy; ordinary immutability is not a guarantee against privileged redaction. No historical mode until access rules for old revisions are approved.

## 15. Performance and operational controls

Initial targets are proposals, not benchmarks: p95 search API latency below 500 ms for ordinary queries on representative pilot data; bounded statement timeout around 2 seconds; 30 results per page; no unbounded result exports. Test on the actual self-hosted server and mobile network. Search must not starve message writes or article publication. Use bounded pool concurrency, separate query budget if necessary, and short read-only transactions. Configure statement timeout locally per transaction, not globally for all application commands. On timeout roll back transaction before returning connection to pool. A timeout is an error, not zero matches. Avoid automatic retry storms for expensive queries.

Representative test corpus proposal: 100–1,000 work items, 10,000–100,000 messages, several revisions per article, mixed language and real identifier patterns; additionally stress at 1 million messages if expected retention justifies it. These are workload scenarios, not estimates of actual company usage. Generate synthetic content with realistic term frequency, long and short messages, common boilerplate, archived records and restricted projects. Include repeated terms and large article histories. Measure warm/cold cache behavior, concurrent posting and query latency distribution. Test common terms as well as selective part numbers.

Use `EXPLAIN (ANALYZE, BUFFERS)` in staging to inspect candidate counts, index usage, sort memory, heap reads, authorization join costs and rank calculation. ANALYZE executes the query; do not run arbitrary production queries for diagnostics. Track index size, table bloat, autovacuum progress and GIN pending-list effects. Avoid storing a second vector column merely to avoid recomputation until measured. If ranking cost dominates, consider generated stored vectors or a projection; account for write amplification and migration locking. If common terms dominate, improve query refinement UX before adding an external engine. A separate search engine adds eventual consistency, duplicate storage, access-control synchronization and backup complexity; require measured evidence and a migration plan.

Operational metrics: request count by mode, latency histogram, timeout rate, returned result count buckets, pagination error count, database pool saturation and index size. Do not use query text, actor IDs or item IDs as metric labels. Avoid raw query text in application logs, reverse proxy logs, tracing spans, error reporting and analytics. If diagnostic query capture is necessary, use explicit opt-in, short retention and restricted access. Do not store search history by default. Never send private terms to third-party analytics. Monitor whether search failures correlate with messaging latency; preserve the primary communication workflow.

## 16. Security and privacy checklist

- Authenticate every search and resource resolution; authorize workspace and effective item/resource scope.
- Parameterize SQL, validate enum/filter/cursor fields, bound query size and execution time.
- Treat Markdown, messages, snippets, filenames and user display names as untrusted text.
- Never return unauthorized counts, titles, breadcrumbs, snippets, suggestions or related links.
- Bind cursor to actor and query scope; do not trust client-supplied rank or IDs as permission.
- Avoid persistent browser caching; clear in-memory results on session changes and permission invalidation.
- Use same-origin session and CSRF policy in 11 even though search POST is read-only; prevent cross-origin disclosure.
- Keep database runtime privileges read-only for search operations where practical; no index DDL from request path.
- Test query cancellation and pool recovery after timeout; avoid denial of service through broad queries.
- Respect retention and redaction policies for all derived indexes and future embeddings.

Security caveat: permission-aware SQL does not solve intentional manual copying of restricted content into a broadly visible article. Document 06/07 publication policy must prevent unauthorized evidence disclosure where possible, and staff need appropriate editorial practice. Search inherits the visibility of the published record, not the original author's private intent.

## 17. Evaluation methodology

Create a small version-controlled relevance fixture with synthetic or approved anonymized examples. Each test includes query, actor scope, expected relevant IDs, forbidden IDs, expected mode and rationale. Separate deterministic correctness tests from subjective ranking evaluation. Ask supervisors to judge relevance independently of rank and record disagreements. Use recall@k, precision@k and mean reciprocal rank for known-item queries; do not optimize only for click-through because a misleading result can attract clicks. Evaluate title lookup, exact identifiers, symptom descriptions, bilingual queries, older solved problems and uncurated messages separately. Measure zero-result rate only with privacy-preserving aggregation and approved pilot telemetry. A query that correctly returns no authorized results is not a search failure.

Suggested pilot tasks: locate an earlier chain tension investigation without knowing customer; find a specific PLC label; retrieve a message by quoted phrase; distinguish an outdated revision from current findings; find archived but reusable knowledge; follow a message permalink after relocation in a future migration test. Measure time to locate evidence, success rate and whether users can explain result type. Do not claim semantic search improves retrieval until compared with lexical baseline on the same judged corpus.

## 18. Acceptance and failure-injection tests

| ID | Scenario | Expected behavior |
|---|---|---|
| SD-T01 | Search known item title | Correct item and stable route |
| SD-T02 | Search current article text | Current revision ID returned |
| SD-T03 | Search committed message | Message ID and original timestamp |
| SD-T04 | Term exists only in old revision | No default article hit |
| SD-T05 | Publish new article revision | Next primary DB search reflects current pointer |
| SD-T06 | Article restore | Restored content searchable as new current revision |
| SD-T07 | Mixed Indonesian/English terms | Documented lexical behavior |
| SD-T08 | Quoted phrase and OR | PostgreSQL semantics verified |
| SD-T09 | Pure negation or empty parsed query | Validation, no broad scan |
| SD-T10 | Punctuation-rich identifier in literal mode | Literal match preserved |
| SD-T11 | Percent, underscore, backslash input | No unintended wildcard behavior |
| SD-T12 | SQL injection-like input | Treated as data |
| SD-T13 | HTML/script in matching message | Text rendered safely |
| SD-T14 | Restricted item contains unique term | No result, excerpt or count disclosure |
| SD-T15 | Restricted item title in breadcrumb | Hidden per policy |
| SD-T16 | Cross-workspace cursor reuse | Rejected |
| SD-T17 | Tampered cursor or changed filters | Rejected |
| SD-T18 | Equal-ranked results | Deterministic ordering |
| SD-T19 | Static multi-page corpus | No skipped or duplicate rows |
| SD-T20 | Publication between pages | Live behavior tolerated, UI deduplicates |
| SD-T21 | Permission revoked between pages | Newly unauthorized rows absent |
| SD-T22 | Permission revoked before opening result | Generic unavailable response |
| SD-T23 | Archived item matches | Label and filter follow approved policy |
| SD-T24 | Tag join with multiple matches | No duplicate result rows |
| SD-T25 | Subtree filter with restricted descendant | Only authorized records |
| SD-T26 | Database timeout | Explicit error; pool connection recovered |
| SD-T27 | Search while posting messages | Messaging remains responsive under agreed load |
| SD-T28 | Rapid query changes | Obsolete response cannot overwrite latest UI |
| SD-T29 | Next-page network failure | Existing results preserved; retry available |
| SD-T30 | Logout or workspace switch | Search cache cleared |
| SD-T31 | PWA offline reload | No private cached search results |
| SD-T32 | Article changes after result returned | Exact matched revision distinguishable |
| SD-T33 | Future migration moves message | Same ID, new authorized placement |
| SD-T34 | Future stale embedding projection | Canonical pointer and ACL prevent stale disclosure |
| SD-T35 | Search logging inspection | No raw private terms or excerpts |
| SD-T36 | Search route failure with chat draft | Draft remains intact |

Tests T10–11, T24–25 depend on optional pilot features; T33–34 are deferred regression scenarios, not MVP completion gates. Security tests must use real restricted fixtures, not mocks that always authorize. Integration tests should run against the supported PostgreSQL version and verify actual parser behavior with `ts_debug` and `to_tsvector`. Browser tests verify rendering and navigation. No tests in this document have been executed.

## 19. Implementation sequence and definition of done

1. Confirm 11 read-scope contract and 04 migrations; create representative fixtures.
2. Implement lexical query validation and parameterized retrieval across three types.
3. Implement deterministic ranking, cursor and bounded page hydration.
4. Add safe plain-text excerpts and stable resource links.
5. Expose authenticated REST endpoint with timeout and structured errors.
6. Integrate dedicated frontend route, type filters, empty/error states and cancellation.
7. Add authorization, publication visibility, pagination and XSS integration tests.
8. Benchmark representative corpus and tune only measured bottlenecks.
9. Evaluate identifier mode and optional hierarchy/tag filters with technicians.
10. Record deferred projection, semantic retrieval, multimedia and migration integration work.

Core done when SRCH-001–004 and SD-001–008 are satisfied, required acceptance tests pass, no unresolved critical disclosure issue remains, and pilot operators can retrieve a known technical record without knowing original conversation. Optional filters must not block the core release unless product owner promotes them. Do not expose nonfunctional search controls. Document supported query syntax, limits and known failure cases in user help.

## 20. Architecture decision records and open questions

| ID | Proposed decision | Rationale / alternative |
|---|---|---|
| SD-ADR-01 | PostgreSQL lexical search | Avoid separate engine and synchronization |
| SD-ADR-02 | `simple` configuration | Mixed technical language; evaluate stemming later |
| SD-ADR-03 | Canonical table queries | Immediate visibility, no projection lag |
| SD-ADR-04 | Current article only by default | Avoid obsolete conclusions |
| SD-ADR-05 | Separate result types | Preserve evidence and meaning |
| SD-ADR-06 | Deterministic heuristic ranking | Transparent, inexpensive baseline |
| SD-ADR-07 | Keyset pagination | Bounded live traversal |
| SD-ADR-08 | No default total count | Avoid expensive aggregation and disclosure risk |
| SD-ADR-09 | Explicit literal mode candidate | Technical punctuation and identifiers |
| SD-ADR-10 | No private persistent cache | Shared-device privacy |
| SD-ADR-11 | Archived content included by default | Reuse historical technical knowledge |
| SD-ADR-12 | pgvector deferred | Evaluate lexical baseline first |
| SD-ADR-13 | Read-only POST API | Avoid raw API query strings in routine logs |

Open decisions: exact permission predicate and ancestor disclosure (11); archive default; identifier mode MVP versus pilot; query limits and timeout; ranking weights; Unicode normalization/collation; search scope and tag semantics; whether frontend query terms remain in URL; whether snippets include highlighting in core; historical search retention; actual performance budget; future embedding provider and privacy policy. None of these proposed defaults is a confirmed user decision unless separately approved.

## 21. Cross-document integration and reference material

- 01: SRCH-001–006 and AC-007 remain the product requirements.
- 02: universal work item, current article, stable message identity and explicit relationships.
- 03: modular monolith, PostgreSQL, REST, React and operational boundaries.
- 04: existing GIN expressions and canonical schema; no new mandatory tables in this document.
- 05: immutable messages, sequence ordering and permanent resolution; search rank is not chat order.
- 06: current revision pointer and exact historical revision identity.
- 07: curation markers, source references and canonical `/messages/:id` route.
- 08: dedicated search UI, no persistent private cache, session-aware state.
- 10–15: execution filters, authorization, media extraction, migration, notifications and AI are separate integration contracts.
- 16–19: operational budgets, testing, roadmap and final ADR consolidation.

Implementation references for developer verification (not retrieved or version-verified during drafting): PostgreSQL manual sections on [text search controls](https://www.postgresql.org/docs/current/textsearch-controls.html), [text search indexes](https://www.postgresql.org/docs/current/textsearch-indexes.html), [text search functions](https://www.postgresql.org/docs/current/functions-textsearch.html), [pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html), and [pgvector](https://github.com/pgvector/pgvector). Pin documentation to the deployed versions before implementation.

**Handover limitations:** Documents 01–08 are available in the handover set; the detailed SQL and route contracts in 04, 05, 07 and 08 and search requirements in 01 were inspected for this specification. This is not an exhaustive line-by-line consistency audit of all previous documents. SQL, TypeScript, performance targets, browser behavior and extension availability have not been tested. The authorization relation is intentionally unresolved pending Document 11; do not deploy search with a permissive placeholder. No earlier document has been modified.
