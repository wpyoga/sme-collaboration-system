# 08 — Frontend, UX and PWA

**Status:** Draft implementation specification  
**Dependencies:** 01 Product Requirements; 02 Domain Model; 03 Technical Architecture; 04 Database; 05 Messaging; 06 Articles; 07 Curation  
**Related:** 09 Search; 10 Execution; 11 Security; 12 Media; 13 Migration; 14 Synchronization; 16 Operations; 17 Testing; 19 ADRs

## 1. Purpose and scope

The frontend is the primary workplace for technicians, supervisors and office staff. Its purpose is not merely to expose database operations. It must make informal communication easier than maintaining a formal ticket, while allowing a second layer of curated knowledge to remain readily accessible. A technician should be able to report a fault without writing a title, assigning a category, selecting a status or preparing a report. A supervisor should be able to consolidate that report into a source-linked article without copying it into another system.

This specification defines interaction behavior, application structure, navigation, rendering, client state, connectivity, installation and security boundaries. It does not implement the backend contracts or decide the final visual identity. Confirmed requirements are inherited from prior documents; numerical targets, component choices and detailed interaction defaults here are proposals until accepted. MVP-core is text-first; the pilot may require photographs and voice before it can replace WhatsApp. Discussion migration and AI automation are explicitly deferred. Do not confuse PWA installation with offline data availability or native feature parity.

## 2. Requirements and traceability

| ID | Requirement | Status |
|---|---|---|
| FE-001 | One responsive application for phone and desktop | Confirmed; UX-001 |
| FE-002 | Installed standalone mode, normal OS navigation retained | Confirmed; UX-002 |
| FE-003 | Immediate access to recent discussion and composer | Confirmed; UX-003 |
| FE-004 | Article accessible above or alongside discussion | Draft; UX-004 |
| FE-005 | Preserve reading anchor during expansion and history loading | Draft; UX-005 |
| FE-006 | Show current destination while composing | Draft; UX-006 |
| FE-007 | No mandatory classification before posting | Confirmed; UX-007 |
| FE-008 | Distinct loading, empty, failure, permission and retry states | Draft; UX-008 |
| FE-009 | Keyboard and touch accessibility | Draft; UX-009 |
| FE-010 | Stable links independent of hierarchy and message placement | Inherited 02/05/07 |
| FE-011 | Preserve dirty drafts during refetch and reconnect | Inherited 05/06 |
| FE-012 | Never label uncommitted commands as saved | Inherited 05/06 |
| FE-013 | No persistent private response cache in MVP-core | Proposed baseline 03 |
| FE-014 | Curation tools must not obstruct normal chat | Inherited 07 |
| FE-015 | Backend is authoritative for permissions and persistence | Inherited 03/04 |
| FE-016 | UI supports future message relocation without changing permanent links | Deferred capability; design invariant |

## 3. Interaction principles and user modes

Use one application and one domain model. Do not create separate technician and supervisor databases or duplicate conversations. A technician-focused presentation can hide advanced controls behind a menu without restricting capabilities that the server permits. A supervisor can use a phone in the field; a technician can use a desktop. Layout and authorization are independent dimensions.

Default messaging mode emphasizes the destination, latest messages, composer and access to the article. Curation mode is explicit and temporary. It introduces selection, review markers, evidence previews and article editing. Leaving it returns to ordinary discussion without changing the discussion itself. No AI-generated content, summary or recommendation is required to complete a core workflow.

Use familiar messaging conventions but avoid copying features that conflict with institutional memory. In particular, do not automatically expire messages, silently edit history or make forwarding equivalent to moving. Keep author and original timestamp as the normal message metadata. Show additional metadata only on demand. Use clear language rather than database terminology: “Current article”, “Earlier version”, “Review”, “Copy link”, “Not sent”, “Retry”. Avoid exposing internal IDs except in copied URLs or diagnostics.

## 4. Navigation and route contracts

Use React Router (proposed in 03) with browser history and server SPA fallback. API paths are separate from frontend paths. A route identifies a resource, not its current title or ancestor chain. Never construct the canonical route from a mutable project name. UUIDs are opaque strings to the client.

| Frontend route | Purpose |
|---|---|
| `/` | Authenticated landing / workspace selection |
| `/login` | Authentication |
| `/w/:workspaceId` | Workspace home and recent work |
| `/w/:workspaceId/items/:itemId` | Primary article and discussion |
| `/w/:workspaceId/items/:itemId/article/edit` | Article editor |
| `/articles/:articleId` | Resolve article to authorized work item |
| `/articles/:articleId/revisions/:revisionId` | Read-only exact historical revision |
| `/messages/:messageId` | Canonical stable message permalink |
| `/m/:messageId` | Compatibility alias for earlier links |
| `/w/:workspaceId/search?q=...` | Search (09) |
| `/w/:workspaceId/review` | Shared review list (07) |
| `/settings` | Account and device preferences |

These frontend routes are proposed, not new REST endpoints. Reconcile exact backend paths against 04–07. Adopt `/messages/:id` as canonical for new citations, resolving the inconsistency identified in 07; `/m/:id` remains supported. Resolve via authorized GET `/api/v1/messages/:id` and bounded context endpoint, then navigate to the current work item and highlight the message. Do not reveal a destination title until authorization succeeds. For inaccessible or nonexistent resources use the same generic unavailable presentation where policy requires indistinguishability. Historical revision links must not silently open the current article instead.

Use URL state for durable navigation (item, revision, search query); use local state for menu visibility, selection and draft text. Never place message bodies, credentials or private source excerpts in URLs. Search terms in URLs may appear in browser history and logs; redact query strings from operational logging and consider a privacy mode later. Validate login return destinations as same-origin application routes to prevent open redirects. Browser back should return to the previous item or context, not force a reload. When resolving a permalink use history replacement for the alias only, preserving the user's previous navigation entry. A copied permalink must work from a fresh authenticated session, not depend on local cache.

## 5. Responsive application shell

### 5.1 Desktop layout

```text
+-----------------------------------------------------------------------+
| Workspace       Search                      Connection       Account |
+----------------------+------------------------------------------------+
| Recent / Review      | Customer A / Stenter / Chain system            |
| Project tree         | Chain system                     Item actions  |
|  Customer A          +------------------------------------------------+
|   Stenter            | Current article       Edit | History | Collapse|
|    Chain system *    | Findings, decisions, evidence links            |
|    PLC panel         +------------------------------------------------+
|    Depinning         | Discussion                     Jump to latest |
|  Customer B          | Author / time                                   |
|                      | Message                                         |
|                      | ...                                             |
|                      +------------------------------------------------+
|                      | Reply context (optional)                        |
|                      | Composer                                  Send |
+----------------------+------------------------------------------------+
```

A collapsible left sidebar contains authorized hierarchy, recent items and review access. The main region shows a persistent breadcrumb and item title. The article is above the discussion by default; allow collapse and a dedicated reading view. A wide-screen side-by-side article/editor and discussion layout is a proposed enhancement, not necessary for MVP. Do not require a docking framework or drag-and-drop panel manager. Keep independent scroll containers only where necessary; nested scroll regions should have predictable keyboard and wheel behavior.

### 5.2 Mobile layout

```text
+---------------------------+
| Back   Chain system   ... |
| Customer A / Stenter      |
| Article / current findings|
+---------------------------+
| Discussion                |
| Technician A   09:15      |
| Observation               |
| Supervisor     09:34      |
| Next check                |
|                           |
|             Latest (3)    |
+---------------------------+
| Reply (optional)          |
| Write message...     Send |
+---------------------------+
| OS navigation (outside app)|
```

Mobile defaults to a discussion-focused view with a compact article entry point. Article expansion reveals the current content above discussion or in a dedicated reading surface; exact interaction should be validated on devices. A long article must not require scrolling through its entirety to reach the latest messages. Provide a direct “Discussion” or “Latest” action. Opening the article should preserve the discussion anchor. Full-width article editing is preferable to a narrow split pane. Use a navigation drawer or dedicated item list rather than a permanent narrow sidebar.

Use CSS Grid/Flexbox, logical properties and content-driven breakpoints. Proposed initial thresholds: below 768 CSS px single pane; 768–1199 optional sidebar; 1200 and above expanded desktop. These are not device classifications. Test landscape phones, tablets and narrow desktop windows. Use `min-width: 0`, wrapping breadcrumbs and `overflow-wrap: anywhere` for long technical identifiers. Code blocks and wide tables may scroll horizontally inside their own container; the entire app should not acquire horizontal scrolling.

### 5.3 Viewport and keyboard

Use `100dvh` where supported with a fallback, safe-area insets and a flex layout whose message viewport can shrink. Do not rely on a fixed pixel keyboard height. Mobile browsers differ in whether the layout or visual viewport shrinks; use `visualViewport` only if actual device testing requires a targeted adjustment. Keep composer visible above the keyboard and OS navigation. Do not intercept system back gestures or request fullscreen. Do not disable pinch zoom. Test rotation while composing, long multiline drafts, keyboard opening during history loading, and return from background.

## 6. Work-item tree and workspace home

Fetch authorized roots and expand branches lazily. Do not download the entire hierarchy at login. Display children in stable server-defined order; avoid sorting solely by translated title if ordering is meaningful. Preserve expansion state for the current session. A direct item link should resolve its authorized ancestor path even if no branch is expanded. A missing or restricted ancestor must not leak its title. The server must decide what breadcrumb information can be disclosed.

Workspace home should offer recent items and a clear path to the project tree. “Recent” means recently opened by the user, not necessarily recently active; distinguish the two if both are introduced. Unread counts and subscriptions are subject to 14 and must not be invented from a partial message cache. For MVP, a simple recent-items list in memory is sufficient; persistence of IDs and names on shared devices needs review. Avoid inbox-zero workflow as the primary organizational model.

Create item with minimal title and parent selection. Optional description and status should not block creation. Show the actual destination after creation. Rename and move operations require server confirmation and concurrency checks as in 02/04. Use a destination picker rather than mandatory drag-and-drop. Moving a work item is distinct from moving messages, which is deferred. If a tree mutation fails, refetch affected branches; never present a locally moved node as committed without confirmation.

## 7. Messaging interface

### 7.1 Message presentation

Render plain text as text, preserving line breaks. Do not interpret arbitrary message text as HTML or Markdown in MVP. If URL detection is introduced, validate allowed schemes and render links without fetching previews. Display author and local formatted timestamp; original server timestamp remains unchanged. Group adjacent messages visually only when authorship and time remain discoverable. Reply preview references a stable message ID and must respect permissions; show “Original message unavailable” without leaking restricted content. Reply does not create a separate thread in MVP.

Use stable message IDs as React keys. Pending messages use a stable client intent key until reconciled; maintain a mapping so replacing a pending row with the committed row does not duplicate it. Render canonical sequence order, not client clock order. Sequence values are opaque decimal strings or BigInt internally; never convert arbitrary PostgreSQL bigint to JavaScript Number. Timezone formatting is presentation only; use server UTC timestamps and locale-aware formatting. Show exact date/time on demand for audit purposes.

### 7.2 Composer

Multiline text input, explicit send action, optional reply context and visible destination. A draft is bound to workspace and conversation ID, not to whichever item happens to be selected when a network request resolves. On navigation, preserve in-memory drafts separately by conversation. Do not silently transfer a draft to another item. Default proposed keyboard behavior: Enter inserts newline, Ctrl/Cmd+Enter sends; evaluate Enter-to-send preference during pilot. Never send while an IME composition is active. Touch send must be accessible without keyboard shortcuts. Show server-defined size limits before submission (05 proposes 16 KiB UTF-8); count bytes using TextEncoder, not UTF-16 length.

The composer should remain usable when review, search or article queries fail. Prevent duplicate dispatch of the same intent, not all subsequent independent messages. On send, capture immutable payload and client message ID; clear the composer only after the pending record has been safely registered in memory. If a request fails, preserve the pending text and offer retry or copy. A retry must use the same logical identifier and payload. Editing a failed message into a different payload requires a new intent, with explicit handling of the uncertain original to avoid duplicates.

### 7.3 Pending and delivery states

| State | Presentation | Action |
|---|---|---|
| Draft | Composer text | Send |
| Sending | Pending bubble with text status | Wait |
| Uncertain | “Delivery not confirmed” | Retry same intent / reconcile |
| Rejected | “Not sent” and safe reason | Correct or retry as appropriate |
| Committed | Canonical author/time/sequence | Normal actions |

Do not claim recipient delivery or read receipts based on database commit. A timeout does not prove failure. An HTTP success or authoritative reconciliation establishes committed state. A socket hint alone is not durable proof unless canonical record is fetched. If the user discards an uncertain local item, explain that it may already exist on the server; discarding is not deleting a message. No automatic resend after browser reload in MVP because the outbox is not persistent.

### 7.4 History and scroll anchoring

Load latest bounded page, then older pages with keyset cursors. Do not use offset pagination. Preserve first visible message ID and its pixel offset before prepending; after layout, restore that anchor. A virtualized list should provide equivalent anchor APIs. For variable heights (future media), reserve dimensions where known and adjust only when necessary. Avoid relying solely on scrollHeight differences because concurrent appends and article resizing can invalidate them.

When user is near bottom (proposed threshold 80 CSS px), follow new committed messages. Otherwise show “New messages” and jump-to-latest without stealing position. Opening an old permalink loads a bounded context window and highlights the target; do not fetch every intervening page. Keep separate state for historical context and live tail; offer explicit return to latest. When the anchor becomes inaccessible, reset to an authorized page with a clear explanation. Store anchors by conversation for session navigation; never use array index as identity.

## 8. Article viewer, editor and history

The article represents current consolidated knowledge, not guaranteed truth. Show title, current revision author/time, source links and history access. Do not use a green “verified” badge merely because a source exists. The article may be empty while discussion is active; show an unobtrusive invitation to curate if authorized, not a blocking setup form.

Use CommonMark-compatible Markdown with raw HTML disabled and sanitized output. Render headings, paragraphs, lists, code, links and a documented table extension if approved. Maintain one parser configuration across preview, current view and historical view. Never store generated HTML as canonical. Internal evidence links should be recognized through the AST and resolved through authorized routes. Remote image embeds and arbitrary iframes are disabled initially. Link protocols must be allowlisted; reject javascript/data URLs unless an explicitly reviewed feature requires them. External links should not disclose private referrers unnecessarily.

Editor baseline: textarea with formatting toolbar, preview and source insertion. Desktop may use split preview; mobile uses edit/preview toggle. Preserve Markdown exactly unless user intentionally formats it. Do not silently normalize away source links. Maintain base revision, draft body/title, source set, change note and publication command independently of query cache. Explicit save creates revision; typing does not. Show dirty indicator and warn before destructive navigation. Browser `beforeunload` is best-effort and not reliable on mobile; communicate that in-memory drafts can be lost on crash or OS eviction. Do not promise autosave.

When a newer revision arrives, clean editor may refresh; dirty editor must retain its base and local content. Show newer revision notice and offer comparison. On conflict display base/current/local versions and source differences. Manual reconciliation creates a new draft based on current revision; no force overwrite. Preserve original draft until user accepts reconciliation. On ambiguous publication retry same command receipt identifier per 06. If editing is disabled during save, enforce bounded request timeout and allow copying text. Historical view is read-only and visibly distinct; restore requires explicit confirmation and creates a new revision. Never silently replace current content with an old revision.

## 9. Curation and evidence interaction

Expose “Mark important”, “Mark for review”, “Reply”, “Copy link” and “Select for article” through accessible message actions. Long press may be a shortcut but not the only method. Desktop hover menus must also be keyboard accessible. Shared marker state is server data; selection is temporary local state. Do not require markers before citing a message. Do not make a selected message appear promoted until article publication succeeds.

Selection mode shows count, cancel, and “Use in article”. Preserve selected IDs while opening the editor; preview only authorized sources. Insert canonical Markdown links and populate structured source associations as required by 06/07. A citation can be removed from the draft without altering the source message. If source access changes before publication, backend validation decides; retain local draft and show which references need review without fetching restricted content. Marker removal is separate from article publication and must not imply technical resolution. If publication succeeds but marker cleanup fails, show the successful revision and offer cleanup retry; do not roll back or republish.

Review view lists shared review markers with authorized work-item context and stable message links. It is not an inbox that technicians must clear. Backlinks should prioritize current article references, with historical references available separately if supported. Avoid loading every backlink for every message. Curation should work within the same work item first; cross-project promotion remains subject to confidentiality policy. No automatic article generation in MVP.

## 10. Search, execution and notifications integration

Search is a dedicated route with debounced input, cancellation of obsolete requests and pagination. Results distinguish article, work item and message. Clicking a message uses stable resolution; clicking a historical result must clearly identify revision. Search backend filters permissions before returning snippets and counts. Never build a global private search index in browser storage. Show empty results separately from network error. Do not claim search covers attachments or semantic meaning before 09/12 implement it.

Execution tracking should appear as compact status, blockers and actions near the article or in a staff-oriented panel when 10 is implemented. Do not require task status for posting. Do not infer completion from lack of new messages or removed review markers. Notifications and unread state belong to 14; the UI must not derive authoritative unread counts from a truncated cache. In-app notifications may precede push. Do not request notification permission on first launch; explain benefit and request after explicit user action. Push support and behavior vary by browser/OS; no promise of background delivery.

## 11. Frontend architecture and module boundaries

Use TypeScript, React, Vite, React Router and TanStack Query as proposed in 03. Keep API transport types in browser-safe shared contracts. Runtime validation at trust boundaries remains necessary. Do not import database types or server secrets. No mandatory global state library initially; local state, context for session and query cache suffice. Add a state machine library only if complexity justifies it.

```text
apps/web/src/
  app/             bootstrap, routes, providers, error boundaries
  shell/           navigation, workspace shell, responsive layout
  features/
    work-items/    tree, item view, create/move
    messaging/     composer, history, pending intents, message links
    articles/      viewer, editor, revision history, conflicts
    curation/      selection, markers, review, evidence picker
    search/        query UI and results
    auth/          session bootstrap, login, logout
  shared/
    api/           HTTP client, error mapping, query keys
    realtime/      socket connection and hint dispatch
    ui/            accessible reusable primitives
    markdown/      parser configuration and safe renderer
    pwa/           installation and update lifecycle
    i18n/          strings and date formatting
  service-worker/  static caching policy
```

Feature modules own their local interaction state. Messaging does not directly mutate article state; curation invokes the article editor interface. Realtime dispatch invalidates or reconciles feature queries; it is not a second database. Use dependency direction from features to shared primitives, not circular imports. Route-level lazy loading for editor, history diff and staff tools keeps initial chat bundle smaller. Provide an error boundary around optional panels so their failure does not destroy composer state.

## 12. Client state and data fetching

| State category | Owner | Lifetime |
|---|---|---|
| Session and workspace | Auth provider | Authenticated session |
| Server records | Query cache | Bounded, account-scoped memory |
| Navigable selection | Router | Browser history |
| Composer drafts | Messaging feature | Session memory per conversation |
| Pending sends | Messaging intent registry | Until resolved/discarded/session end |
| Article drafts | Articles feature | Session memory per article |
| Evidence selection | Curation feature | Until cancel or completion |
| Layout preferences | Shell | Session; non-sensitive persistence optional |

Query keys must include account/workspace scope where appropriate; never reuse a prior user's cache. Example conceptual keys: `['session', epoch, 'workspace', wid, 'item', id]`, `['session', epoch, 'conversation', cid, 'history']`. Session epoch increments on logout/account switch. Cancel outstanding requests, clear cache and discard private UI state when session changes; guard late responses by epoch. Do not rely solely on query cancellation because a server response may already be queued. Avoid persisting query cache to localStorage or IndexedDB by default.

HTTP client uses same-origin cookies and CSRF strategy defined in 11. Parse structured errors, distinguish network/timeout from HTTP rejection, and avoid logging private payloads. GET retries may use bounded exponential backoff; mutation retries must be command-specific and idempotent. Do not automatically retry arbitrary POST requests. Handle 401 as session expiry, 403/404 as unavailable according to policy, 409 as conflict, 413/422 as validation and 429 as server-directed delay if implemented. A failed background refetch must not erase valid visible data; label it stale when appropriate. On permission rejection, remove affected data rather than continuing to display stale restricted records.

## 13. Real-time synchronization and connectivity

Follow 05/06/07: REST for durable commands, WebSocket for best-effort hints, HTTP for reconciliation. One connection per authenticated tab is acceptable initially; multi-tab leader election is deferred. Subscribe only to authorized relevant conversations and resources. Reconnect with bounded exponential backoff and jitter; stop on logout or terminal authentication failure. Do not use `navigator.onLine` as proof that server is reachable. Distinguish browser offline hint, socket disconnected, HTTP unavailable and session expired.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant A as REST API
    participant W as WebSocket
    U->>C: Send message
    C->>C: Register pending intent
    C->>A: POST with stable client ID
    A-->>C: Committed record (may be lost)
    W-->>C: Message change hint (may be lost)
    C->>A: Reconcile from known cursor
    A-->>C: Canonical records
    C->>C: Merge by identity and sequence
```

Subscribe and fetch with overlap to avoid initial-open races; reconcile after subscription, reconnect, visibility return and periodic active refresh (05 proposes 30 seconds). Do not advance contiguous catch-up cursor merely because a high sequence hint arrives. Merge canonical records by ID and sequence; handle duplicates and out-of-order hints. Marker and article hints invalidate affected queries. A dirty article draft never gets replaced by invalidation. Background timers may be throttled or suspended; always reconcile on resume. No guaranteed offline delivery or background sync in MVP.

Connectivity indicator should be compact and actionable: “Reconnecting”, “Offline — drafts kept while app stays open”, “Session expired — sign in again”. Avoid modal dialogs for transient socket loss. If HTTP works while socket is disconnected, allow sending and use reconciliation. If session expires, pause new authenticated commands, retain local drafts in memory until user explicitly signs out or changes account, and allow safe reauthentication only to the same identity. Shared-device policy in 11 may require stricter clearing. Never silently submit a previous user's pending command under a new account.

## 14. PWA installation and manifest

Serve the app over HTTPS with a stable origin. Development localhost exception does not imply plain HTTP on a LAN IP is sufficient. Self-hosted internal deployments need trusted TLS on actual technician devices; a self-signed certificate warning is not an acceptable production installation strategy. Use root deployment initially; subpath hosting requires coordinated router base, manifest scope, service worker scope and proxy fallback.

Illustrative manifest (name and icon assets are placeholders):

```json
{
  "id": "/",
  "name": "Project Knowledge Workspace",
  "short_name": "Workspace",
  "start_url": "/",
  "scope": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#ffffff",
  "icons": [
    {"src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any"},
    {"src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any"},
    {"src": "/icons/maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable"}
  ]
}
```

Link manifest in HTML, provide viewport meta with `width=device-width, initial-scale=1, viewport-fit=cover`, appropriate icons including Apple touch icon if needed, and theme colors. Do not use fullscreen or hide OS navigation. Standalone removes normal browser address bar/tab strip on supported installed apps; OS title bars, security UI and external navigation may still appear. Browser tabs remain fully supported. Detect standalone using `matchMedia('(display-mode: standalone)')` for presentation only, never authorization. Platform-specific install event availability varies; show install action only when supported, otherwise concise browser menu instructions. Do not repeatedly prompt after dismissal. iOS home-screen installation must be tested on actual devices; do not promise identical behavior to Android.

## 15. Service worker, caching and upgrades

Use Workbox or equivalent explicit policy. Cache only versioned static assets and a generic application shell. Authenticated API responses, attachments, search results, article content and messages are network-only in MVP. Server should send appropriate private/no-store headers; service worker must independently exclude these routes. Do not use broad runtime caching for all GET requests. Never cache login POST or API error pages as shell. Navigation fallback applies only to frontend routes, not `/api/`, attachments or WebSocket paths. Offline shell should show a clear unavailable state rather than stale private content after reload.

| Resource | Policy |
|---|---|
| Hashed JS/CSS/fonts | Precache or cache-first, versioned |
| Generic shell | Version-controlled navigation fallback |
| Manifest/icons | Revalidate according to deployment policy |
| Authenticated API | Network-only, no persistent cache |
| Attachments | Network-only initially |
| External URLs | No service worker interception |

New worker installation should not force reload while composer or article drafts are dirty or commands uncertain. Show update available; allow user to save/copy/resolve first. Coordinate activation across tabs where feasible; avoid unconditional `skipWaiting` and `clients.claim` that mix incompatible assets. Keep old hashed assets available during deployment transition or handle chunk load failure with controlled reload after draft warning. API compatibility across old/new clients must be planned in 16. Test upgrade from previous build, rollback and stale tab. A service worker update is not a database migration.

Logout clears query cache, local drafts, pending registry, socket subscriptions and any account-scoped storage introduced later. Generic static cache may remain. Ensure back navigation and browser history restoration do not reveal prior user data; revalidate session on pageshow/resume and clear sensitive views on account transition. No browser storage is a secure vault. Persistent offline outbox, drafts and cached private records require explicit account isolation, retention, encryption threat model, eviction behavior and synchronization semantics; defer until pilot evidence justifies them.

## 16. Accessibility, localization and visual system

Target WCAG 2.2 AA as a proposed acceptance baseline. Use semantic buttons, links, headings, labels and landmarks. Provide visible focus, keyboard navigation, escape for dismissible menus, focus restoration after dialogs and accessible names for icon-only controls. Touch targets should preferably be at least 44 CSS px for primary actions; do not treat that as the exact WCAG minimum. Avoid color-only state, insufficient contrast and tiny timestamps. Respect reduced motion and system font scaling. Do not announce entire history on each update; use a restrained live region for send failure or new-message count. Virtualized content must remain navigable; provide explicit history loading and focus behavior.

Support Indonesian and English through centralized strings (proposed pilot languages; confirm with staff). Do not translate user-authored technical text automatically. Use Intl date/time formatting with local timezone, explicit date boundaries and original timestamp accessible. Store no locale-dependent date strings as authoritative data. Avoid hardcoded text widths; Indonesian labels may differ in length. Use a small token system for spacing, typography, surfaces, borders and status. Light/dark support is optional initial preference, but both must meet contrast if shipped. Avoid a heavy component library unless accessibility and bundle cost justify it.

## 17. Security and privacy in the browser

Frontend capability flags improve UX but never grant access. Every API and socket subscription is authorized by backend. Treat all message text, Markdown, filenames, URLs and server error strings as untrusted. Avoid `dangerouslySetInnerHTML` unless sanitized through a single reviewed renderer; prefer AST-to-React rendering. Apply CSP and other headers via deployment; avoid inline script and eval in production. No secrets in Vite environment variables exposed to browser. Session cookie is HttpOnly/Secure/SameSite as defined in 11; do not store bearer tokens in localStorage. CSRF defenses apply to mutations and WebSocket origin checks.

Do not leak private content in analytics, console logs, crash reports, document titles on shared devices, notification previews or clipboard automatically. Copy link only on user action. External links use appropriate opener/referrer restrictions. On permission revocation, invalidate and remove affected records, unsubscribe and stop rendering. Previously viewed data cannot be made unseen; no claim of retroactive confidentiality. On shared devices, clear all private state on logout and require fresh authorization on deep links. A frontend-only permission check is never an acceptance criterion for security.

## 18. Performance and observability

Measure on representative low-end Android devices and weak mobile networks. Proposed initial budgets, not measured guarantees: initial compressed JS under 250 KiB excluding lazy editor/diff; latest message page 50 records subject to 05; avoid rendering thousands of rows; aim for responsive input under 100 ms on target hardware. Measure LCP, INP, memory growth, long tasks, scroll stability and reconnect recovery. Set final budgets after pilot baseline. Avoid global rerenders on each socket hint; use scoped query invalidation, memoization only where profiling supports it, and bounded history caches. Lazy-load Markdown editor, diff and search tools. Do not prefetch inaccessible or unnecessary project branches.

Collect privacy-preserving diagnostics: request duration/status, reconnect count, pending intent age, reconciliation failures, frontend build ID, service worker version and anonymized performance metrics if approved. Never record raw messages, article drafts, source excerpts, session tokens or private search terms. Provide user-facing copyable diagnostic ID for support. A telemetry failure must not block posting. Use browser performance tooling and real device profiling before adding virtualization or global state complexity.

## 19. Future extension boundaries

Media: reserve attachment rendering slots and composer action location but do not show nonfunctional controls. Photo/voice capture, permissions, upload progress, resumability and playback belong to 12. PWA microphone/camera behavior varies by device and must be tested. Discussion migration: stable message routes and identity-based selection already support future relocation; future UI needs destination preview, permission checks, migration notices and audit history (13). Do not implement a fake move by copying and deleting messages. AI: future suggestions and article proposals should be visibly distinguished from committed knowledge and human authorship; no mandatory AI service for core UI. Native wrappers: defer until actual PWA limitations justify maintenance cost. Offline: design intent registry so durable outbox can later replace in-memory storage without changing server idempotency contracts.

## 20. Implementation sequence

1. Establish Vite/React/TypeScript shell, shared contracts, session bootstrap, router and error states.
2. Implement authorized workspace/tree navigation and stable work-item route.
3. Implement message history, composer, pending intent registry and REST reconciliation before WebSocket optimization.
4. Add socket hints, reconnect and scroll anchoring; test lost responses and concurrent sends.
5. Add article viewer, safe Markdown renderer, explicit editor and revision history/conflict workflow.
6. Add curation selection, markers, evidence links and review list; preserve draft and scroll state.
7. Integrate search and execution features as backend contracts become available.
8. Add manifest, icons, service worker and controlled update lifecycle; verify HTTPS deployment.
9. Test accessibility, mobile keyboard, shared-device logout, installation and weak network behavior.
10. Pilot with actual technicians; revise layout and media priorities based on observed friction.

Do not build all screens as isolated mockups before a vertical slice. First milestone should demonstrate two authenticated users posting, receiving, curating and reopening a source-linked article on desktop and phone. Use feature flags only for implemented optional functionality; do not expose placeholders as working features.

## 21. Acceptance and failure-injection tests

| ID | Scenario | Expected result |
|---|---|---|
| FE-T01 | Open item on narrow phone | Composer and latest discussion reachable without horizontal overflow |
| FE-T02 | Open same item on desktop | Tree, article and discussion available |
| FE-T03 | Expand long article while reading history | Discussion anchor preserved or explicit return restores it |
| FE-T04 | Prepend older messages during new arrival | Visible anchor remains stable |
| FE-T05 | Receive message while reading older history | Indicator appears; no forced scroll |
| FE-T06 | Open old message permalink | Bounded context and target highlight |
| FE-T07 | Open `/m/:id` alias | Authorized canonical resolution |
| FE-T08 | Rename/move work item | Stable links remain valid |
| FE-T09 | Send while IME composing | No unintended submission |
| FE-T10 | Rotate phone with draft | Draft retained and composer usable |
| FE-T11 | Switch conversations with draft | Draft stays with original destination |
| FE-T12 | Lose HTTP response after commit | Retry reconciles one message |
| FE-T13 | Socket hint duplicated/reordered | No duplicate canonical rows |
| FE-T14 | Socket disconnected, HTTP available | Posting works and reconciliation recovers |
| FE-T15 | Background app then resume | Missed records reconciled |
| FE-T16 | Dirty editor receives new revision | Draft retained, newer-revision notice |
| FE-T17 | Concurrent save conflict | Base/current/local comparison, no overwrite |
| FE-T18 | Lost publication response | Same command retry resolves receipt |
| FE-T19 | Restore historical revision | New revision, history preserved |
| FE-T20 | Select sources then open editor | Selection and discussion anchor retained |
| FE-T21 | Marker cleanup fails after publish | Revision remains committed, cleanup retry |
| FE-T22 | Restricted source link | No restricted preview/title/content |
| FE-T23 | Malicious Markdown or message | No script execution or unsafe link |
| FE-T24 | Logout during fetch | Late response cannot populate new session |
| FE-T25 | Account switch with pending command | No cross-account submission |
| FE-T26 | Back navigation after logout | Private view not restored |
| FE-T27 | Install Android PWA | No conventional address bar; OS navigation retained |
| FE-T28 | Open ordinary browser tab | Full core functionality without install |
| FE-T29 | Offline reload | Generic shell, no private cached data |
| FE-T30 | New service worker while dirty | No forced destructive reload |
| FE-T31 | Old build requests missing chunk | Controlled recovery, draft warning |
| FE-T32 | Keyboard-only curation | All actions accessible, focus restored |
| FE-T33 | Screen reader receives message | Restrained announcement, no history flood |
| FE-T34 | Large font / long identifier | Readable layout and no global overflow |
| FE-T35 | Search panel fails | Composer remains functional |
| FE-T36 | Permission revoked during view | Affected data removed and subscription stopped |

Use Vitest for state transitions, route parsing, error mapping, byte counting and reconciliation logic; Playwright for browser flows with real backend fixtures; real Android and desktop Chromium for installation, keyboard, viewport and update tests. Browser emulation does not prove installed PWA behavior. Include iOS Safari/home-screen tests if staff use iOS. Test throttled networks, dropped responses, server restarts, session expiry and two tabs. Document 17 will consolidate automated test infrastructure.

## 22. Decision register and limitations

| ID | Decision | Status |
|---|---|---|
| FE-D01 | React/Vite/TypeScript, React Router, TanStack Query | Proposed from 03 |
| FE-D02 | Responsive shared shell, discussion-first mobile | Draft |
| FE-D03 | Article above discussion, collapsible / dedicated reader | Draft |
| FE-D04 | `/messages/:id` canonical, `/m/:id` alias | Proposed reconciliation of 05–07 |
| FE-D05 | Explicit send, Ctrl/Cmd+Enter shortcut | Proposed |
| FE-D06 | In-memory drafts and pending intents | Proposed MVP minimum |
| FE-D07 | Static-only service worker caching | Proposed security baseline |
| FE-D08 | Standalone manifest, normal OS navigation | Confirmed direction |
| FE-D09 | No forced service worker activation while dirty | Proposed |
| FE-D10 | Plain Markdown editor with preview | Proposed |
| FE-D11 | Indonesian/English localization | Proposed; confirm |
| FE-D12 | WCAG 2.2 AA target | Proposed |
| FE-D13 | Numerical performance and scroll thresholds | Provisional, measure |
| FE-D14 | Native wrappers, durable offline, migration and AI | Deferred |

Open decisions: exact mobile article expansion behavior; editor library; design tokens and visual identity; keyboard send preference; pilot media scope; shared-device draft retention; push notifications; final supported browser/device matrix; deployment origin and certificate strategy; exact performance budgets. The project name in the manifest is a placeholder. No new API or database schema is mandated by the illustrative frontend routes. Earlier documents are not modified by this specification.

This document is an implementation handover, not tested software. No browser, device, accessibility, service worker, security or performance tests have been run. Example code and manifest require integration and validation. Dependency versions and platform-specific support must be checked at implementation time.

## 23. Technical references for implementation verification

These are reference entry points, not claims of current compatibility verification:

- [MDN: Web app manifest](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest)
- [MDN: Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
- [MDN: Visual Viewport API](https://developer.mozilla.org/en-US/docs/Web/API/Visual_Viewport_API)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [React documentation](https://react.dev/)
- [Vite documentation](https://vite.dev/)
- [React Router documentation](https://reactrouter.com/)
- [TanStack Query documentation](https://tanstack.com/query/latest)
- [Workbox documentation](https://developer.chrome.com/docs/workbox/)
- [OWASP Cross Site Scripting Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)

Next: Document 09 — Search and Knowledge Discovery.
