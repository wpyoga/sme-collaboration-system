# 11 — Authentication, Authorization and Audit

**Project:** Knowledge Management & Project Collaboration System  
**Version:** 0.1 — draft for review  
**Dependencies:** Documents 01–10; downstream: 12–17, 19  
**Audience:** Backend/frontend implementers, operators, security reviewers and coding agents

## 1. Purpose and scope

The application is the primary daily communication environment for industrial technicians and supervisors. Security must protect customer information and preserve the integrity of technical evidence without requiring technicians to administer permissions or classify every message. This document specifies identity, authentication, authorization, session lifecycle, confidentiality, audit and operational controls. It is not a security certification or tested implementation.

Decision labels: **Confirmed** means established product direction; **Draft** means recommended implementation; **Open** requires owner approval; **Deferred** means outside MVP-core. Requirements use `SEC-nnn`; decisions use `ADR-11-nn`.

The recommended stack remains same-origin React/Vite, Fastify, PostgreSQL and Caddy. The application must work without external identity providers or AI services. No public registration, anonymous content sharing, customer portal or federated identity is proposed for MVP-core. Self-hosting does not itself establish confidentiality: compromised endpoints, operator access, weak passwords, insecure backups and application defects remain relevant threats.

## 2. Threat model and trust boundaries

| Threat | Principal control | Residual limitation |
|---|---|---|
| External credential guessing | Password hashing, throttling, TLS | Password reuse and phishing remain possible |
| Employee accessing another project | Server-side resource authorization | Authorized employees can manually copy information |
| Stolen phone/session | Revocation, expiry, no persistent content cache | Previously viewed content cannot be recalled |
| Cross-site request forgery | Origin and CSRF token validation | XSS on trusted origin can defeat these controls |
| Stored XSS in articles | Safe Markdown rendering, CSP | Renderer defects require patching |
| SQL injection | Parameterized SQL, limited database privileges | Runtime compromise can still expose accessible data |
| Concurrent permission revocation | Transaction guards and rechecks | Already delivered bytes cannot be withdrawn |
| Hidden data through search or citations | Filter before output, disclosure policy | Uncited manual disclosure remains possible |
| Privileged history modification | Restricted runtime grants, audit, backups | Database owner is trusted; not tamper-proof |
| Malicious attachments | Private storage, validation, safe serving | Scanning cannot guarantee harmless content |
| Service exhaustion | Bounded requests, connection limits, throttling | Single host is not highly available |

Trust boundaries: browser to reverse proxy (HTTPS); proxy to application (private network); application to PostgreSQL and storage (private credentials); operator to deployment/backup; future AI or external services (explicitly reviewed egress). Never trust browser-supplied user IDs, roles, workspace membership, author names, timestamps or authorization decisions. Treat every object ID as attacker-controlled input.

## 3. Requirements and release gates

| ID | Requirement | Scope |
|---|---|---|
| SEC-001 | Authenticate every protected request and socket | MVP |
| SEC-002 | Individual accounts; preserve historical authorship after departure | MVP |
| SEC-003 | Server-side capability and resource checks | MVP |
| SEC-004 | Reject cross-workspace access and associations | MVP |
| SEC-005 | Protect derived data, search, previews, exports and attachments | MVP |
| SEC-006 | Revoke sessions and membership without deleting evidence | MVP |
| SEC-007 | Prevent ordinary edits to historical revisions and committed messages | MVP |
| SEC-008 | Audit administrative and knowledge-changing operations | MVP |
| SEC-009 | Prevent concurrent unauthorized writes after policy revocation | MVP |
| SEC-010 | Protect passwords, tokens and backups | MVP |
| SEC-011 | Explicitly approve workspace visibility policy before real data import | Release gate |
| SEC-012 | Enforce scoped ACL and disclosure rules if confidentiality requires them | Conditional pilot gate |
| SEC-013 | Preserve permissions through future migration and AI retrieval | Deferred compatibility |
| SEC-014 | Avoid persistent authenticated PWA cache initially | MVP draft |
| SEC-015 | Verify recovery and last-admin protections | MVP |

The distinction between product AI notification rate limiting (deferred) and security throttling (required) is important. Login abuse controls and request limits are security infrastructure, not the deferred expert-notification feature.

## 4. Identity and account lifecycle

Use existing `km.users`, `km.workspaces`, `km.workspace_members` and `km.sessions` from Document 04. A user is a global account; a membership is a workspace-specific historical association. An active membership requires `revoked_at IS NULL`, and an active account requires `disabled_at IS NULL`. A membership FK does not establish active access. Conversation participation is a subscription/notification concern, not a permission grant.

Proposed login names: ASCII letters, digits, dot, underscore and hyphen, 3–64 characters, case-insensitive. Normalize to lowercase at account creation and lookup; display names support Unicode and may be changed. Do not use display names as unique identity. Document 04 currently allows broader login names; tighten validation before pilot or explicitly migrate existing names. Never reuse a departed employee's account for another employee. Historical records retain author ID; displaying current name versus historical name is an open editorial decision. An optional author-name snapshot may be added if necessary, but is not authoritative identity.

Account lifecycle:

```mermaid
stateDiagram-v2
  [*] --> Active: operator/admin provisions
  Active --> Disabled: departure or security incident
  Disabled --> Active: authorized reactivation
  Active --> Active: password change / reset
```

Membership revocation is independent of global account disabling. Revoking membership in workspace A must not silently revoke workspace B. Global disabling invalidates every session and membership-derived capability without removing membership records. Reactivation does not restore old sessions. Rejoining a workspace must be explicit; preserve historical audit of revocation and regrant even if the existing membership row is reused.

Bootstrap the first global operator and workspace administrator using a local deployment command, with interactive password input or protected secret input; never seed a known default password. Distinguish workspace administrator from deployment operator. A workspace administrator must not automatically gain global user-management authority across unrelated workspaces. For a single-company installation, operator provisioning plus workspace-admin membership management is sufficient. A future global admin UI needs an explicit global role schema; do not infer it from membership in any workspace.

Protect the last active administrator in each workspace. All demotion, revocation and global disable paths must maintain at least one active administrator, except an explicit offline recovery procedure. A global disable may affect several workspaces; lock and validate all affected workspaces in deterministic order. Serialize membership creation and global disable using the target user guard. An emergency recovery command must be restricted to the deployment operator and logged separately.

## 5. Passwords and account recovery

Use a maintained Argon2id implementation. Proposed initial floor: memory 19 MiB, iterations 2, parallelism 1, then benchmark stronger parameters on the deployment host. Store the encoded PHC hash including salt and parameters; let the library generate unique random salts. Rehash on successful login when parameters are outdated, without overwriting a concurrent password reset. Never store reversible passwords. Do not log password input, hashes or reset secrets.

Proposed policy: minimum 15 characters for password-only authentication, accept at least 64 characters, allow spaces and paste/password managers, no mandatory character-class rules or periodic rotation without reason. Cap input at a generous byte length (e.g. 1024 UTF-8 bytes) to bound resource usage; reject rather than silently truncate. Use a local common-password blocklist if practical; do not send employee passwords to third-party services. Password verification is intentionally expensive: bound concurrent hash operations and benchmark on the actual host. Apply equivalent-cost dummy verification for unknown accounts and generic login failures. This reduces but does not eliminate timing side channels.

Password changes require the current password and an authenticated session. Recovery initially uses operator-mediated reset after verifying the employee's identity through company procedures. Never reveal an existing password. Prefer a random, single-use, short-lived enrollment/reset token delivered through a verified channel; store only its digest. If a temporary password is used, enforce a mandatory password change before protected content access. Do not implement security questions. No email infrastructure is assumed.

Proposed optional schema extension for enrollment/reset tokens:

```sql
CREATE TABLE km.account_tokens (
  id uuid PRIMARY KEY,
  user_id uuid NOT NULL REFERENCES km.users(id),
  purpose text NOT NULL CHECK (purpose IN ('enroll','reset')),
  token_hash bytea NOT NULL UNIQUE CHECK (octet_length(token_hash)=32),
  created_at timestamptz NOT NULL DEFAULT now(),
  expires_at timestamptz NOT NULL,
  consumed_at timestamptz,
  revoked_at timestamptz,
  CHECK (expires_at > created_at)
);
```

Generate 32 random bytes using the OS CSPRNG, encode base64url, store SHA-256 digest. Consume in the same transaction as password replacement and session revocation, under the user exclusive guard. Recheck expiry and consumption after acquiring locks. Revoke outstanding reset tokens when issuing a replacement. Proposed expiry 30 minutes for reset, longer for initial enrollment only if operationally needed. Do not put secrets in ordinary URLs, logs or analytics; a dedicated enrollment screen accepting a pasted code is simpler. Token issuance and consumption must be audited without token values. If the operator-only password reset command is chosen instead, this table is unnecessary.

## 6. Session architecture

Use opaque server-managed sessions, not browser-stored JWTs. Generate a fresh 256-bit random token on login; store SHA-256 digest in `km.sessions.token_hash`. The cookie contains only the random token, not a user ID or role. SHA-256 is appropriate for high-entropy random tokens, not passwords. Existing session ID is a separate non-secret identifier for session management.

```http
Set-Cookie: __Host-km_session=<opaque-token>; Path=/; Secure; HttpOnly; SameSite=Lax
Cache-Control: no-store
```

No Domain attribute; HTTPS required. Lax is a proposed usability default for opening deep links; CSRF protection is still mandatory. Do not place bearer tokens in localStorage, URLs, WebSocket query strings or frontend logs. The PWA and normal browser share the same-origin cookie subject to platform behavior; do not promise cross-browser session sharing.

Proposed session policy: seven-day absolute lifetime and optional 24-hour inactivity timeout, configurable after field testing. The current schema supports absolute expiry; idle expiry requires a `last_seen_at` extension and throttled updates. Do not silently claim idle timeout if not implemented. A long-lived field session improves usability but increases stolen-device exposure. Allow users to log out current or all sessions and operators to revoke compromised sessions. Password reset/change and global disable revoke all sessions. Role changes are checked from current membership on each request; additionally revoke affected user's sessions on privilege elevation or demotion if the owner accepts the re-login cost. Never use role claims cached in the cookie.

Session creation must recheck active account and password-hash version under user lock after expensive verification outside the transaction. This prevents a login verified against an old password from creating a session after reset. Use a new token after successful authentication, never accept a caller-supplied session token. Logout revokes the database row and clears the cookie with matching path/security attributes. Logout is idempotent. Expired/revoked rows can be purged by a bounded maintenance job after retention period; security events are retained separately. Do not delete sessions while another transaction relies on their row lock.

### 6.1 Session lookup

```sql
SELECT s.id AS session_id, u.id AS user_id, s.expires_at
FROM km.sessions s JOIN km.users u ON u.id=s.user_id
WHERE s.token_hash=$1 AND s.revoked_at IS NULL
  AND s.expires_at > clock_timestamp() AND u.disabled_at IS NULL;
```

This is a preliminary read, not sufficient authorization for a durable mutation. Recheck session and membership after transaction guards as specified in section 10. A request that started before expiry may complete under the defined authorization snapshot; do not promise instantaneous expiry at every byte boundary. Reject invalid token encodings before hashing; use parameterized queries. Return `401` for missing/invalid/expired authentication.

## 7. CSRF, transport and browser protections

Use one HTTPS origin for UI, REST and WebSocket. Do not enable permissive CORS. Validate exact configured Origin (scheme, host, port) on all unsafe browser requests including login/logout; reject missing or null Origin for browser mutation routes. If non-browser clients are needed later, define a separate authentication contract. Do not infer trusted origin from arbitrary forwarded headers. Require JSON content type for JSON mutations, with explicit exceptions for future uploads. GET/HEAD must not change business state.

Use a session-bound CSRF token, returned by authenticated bootstrap and sent as `X-CSRF-Token` for unsafe requests. A stateless derivation using HMAC(server CSRF key, domain-separated session ID) is a proposed implementation; compare in constant time, rotate with session, keep key server-side. Do not return the session cookie value. Login has no authenticated CSRF token yet: require exact Origin and JSON content type; if supporting forms later, introduce pre-auth CSRF. Reject cross-site WebSocket handshake Origin independently. SameSite is defense in depth, not a substitute.

Proposed response headers: CSP with `default-src 'self'`, `object-src 'none'`, `base-uri 'none'`, `frame-ancestors 'none'`, tightly scoped script/style/connect/image sources as required by actual build; no unsafe-inline scripts. Set `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, appropriate Permissions-Policy (allow microphone/camera only when pilot features require), and HSTS after HTTPS deployment is verified. Configure CSP in report-only staging first; never relax it broadly to fix one component. Disable raw HTML in Markdown, sanitize rendered output, restrict link schemes and avoid automatic external image loads that disclose network information. Escape message text, audit metadata and search excerpts. Avoid `dangerouslySetInnerHTML` unless a reviewed sanitizer boundary is used.

Authenticated responses and downloads use `Cache-Control: private, no-store` (or equivalent stricter policy). Service worker caches static assets only; never cache protected API responses or personalized HTML. Logout clears in-memory query caches, drafts and sockets; broadcast logout to other tabs where feasible. Browser history, screenshots and OS-level caching are not fully controllable. Do not advertise remote wipe.

## 8. Authorization model and owner decision

### 8.1 Baseline policy (draft, conditional)

Document 04 uses `admin` and `member` workspace roles. Recommend retaining this vocabulary for core rather than encoding technician/supervisor job titles. All active members can read/post in an approved shared workspace; members may also curate and publish if company policy allows. Administrative organization and membership management are separately gated. This baseline is **not approved for confidential customer separation** until the owner confirms it. If any employee must be excluded from a project, implement scoped authorization before importing real data or use separate workspaces with explicit membership and no cross-workspace links. Separate workspaces reduce cross-project discovery; they are not a substitute for project ACLs if shared knowledge is needed.

| Capability | Member (draft) | Workspace admin (draft) |
|---|---|---|
| Read work item/article/history/discussion | Yes | Yes |
| Post message/reply | Yes | Yes |
| Create child work item | Yes | Yes |
| Create root work item | No | Yes |
| Mark/review/cite/publish/restore article | Yes | Yes |
| Rename/reparent/archive/restore work item | No | Yes |
| Manage workspace membership | No | Yes |
| View workspace administrative audit | No | Yes |
| Disable global account/reset password | No | No (operator only) |
| Move discussions | Deferred | Deferred |

All write capabilities also require resource lifecycle checks. Archived items are read-only except explicit restore; no implicit archive cascade. Structured execution permissions follow Document 10 if enabled; proposed members can create/transition records, admins manage lifecycle. A future curator role or per-item capability grant can separate publication from ordinary participation if needed. Do not require technicians to curate even when permitted. Admin role does not bypass workspace boundaries. In a scoped deployment, whether admins can read restricted projects is a separate policy; recommended no implicit content bypass, with explicit audited emergency access if required.

### 8.2 Shared authorization interface

Centralize policy in an identity/access module. Avoid a scattered collection of route-specific role comparisons. Use typed capabilities and resource context, with query predicates for list endpoints and command checks for individual resources. Example conceptual TypeScript:

```ts
type Capability = 'item.read' | 'item.createChild' | 'item.manage'
  | 'message.post' | 'article.publish' | 'article.restore'
  | 'curation.manage' | 'membership.manage' | 'audit.read';
interface Actor { userId: string; sessionId: string }
interface Resource { workspaceId: string; workItemId?: string }
// Must use the transaction connection for mutations.
interface AccessService {
  require(tx: Db, actor: Actor, cap: Capability, resource: Resource): Promise<void>;
  // Lists must compose an authorized SQL relation, not filter after pagination.
  readableItems(db: Db, actor: Actor, workspaceId: string): ReadableItemsQuery;
}
```

Do not accept a capability or role supplied by the client as proof. Resource ownership must be resolved from the database. For nested resources, resolve message -> current conversation -> work item, article revision -> article -> work item, execution source -> owning record and source. Never authorize against a user-supplied parent ID without verifying the actual association. A stable UUID is an identifier, not a capability token. Use `404` for inaccessible resource existence, `403` for a known visible resource with insufficient action capability, `401` for invalid session. Avoid returning hidden titles, counts or distinguishing error details. Internal logs may retain a bounded denial category without exposing content.

## 9. Conditional scoped ACL architecture

This is a design proposal, not a requirement to implement ACLs in text-only core. If owner requires project confidentiality, implement and test before pilot. Prefer inherited allow-only access over arbitrary allow/deny precedence. A restricted node starts a new audience boundary; descendants inherit it unless explicitly narrowed. A child cannot broaden access beyond its parent in the initial scoped model. This avoids leaking ancestor names through breadcrumbs and makes effective audience evaluation tractable. Root default is workspace membership only if approved; otherwise explicit root grants. Admin management rights do not imply read rights.

Suggested tables (conditional migration):

```sql
CREATE TABLE km.item_access_policies (
  workspace_id uuid NOT NULL,
  work_item_id uuid NOT NULL,
  mode text NOT NULL CHECK (mode IN ('inherit','restricted')),
  PRIMARY KEY (workspace_id,work_item_id),
  FOREIGN KEY (workspace_id,work_item_id)
    REFERENCES km.work_items(workspace_id,id)
);
CREATE TABLE km.item_access_grants (
  workspace_id uuid NOT NULL,
  work_item_id uuid NOT NULL,
  user_id uuid NOT NULL,
  access_level text NOT NULL CHECK (access_level IN ('read','contribute','curate','manage')),
  PRIMARY KEY (workspace_id,work_item_id,user_id),
  FOREIGN KEY (workspace_id,work_item_id)
    REFERENCES km.item_access_policies(workspace_id,work_item_id),
  FOREIGN KEY (workspace_id,user_id)
    REFERENCES km.workspace_members(workspace_id,user_id)
);
```

Define access levels as nested capability sets; `manage` is item-local, never global membership administration. Effective rights are intersection of active membership, workspace capability ceiling and each restricted ancestor's grant. Missing grant means no access at a restricted boundary. Missing policy row means inherit, except root policy must be explicit when restricted deployment is enabled. Do not grant access via conversation subscription, tags, references or attachment links. Group-based grants can be added later; per-user grants are simpler for a small team. Avoid automatic grants to future members on restricted items.

Compute ancestor chain using recursive SQL with cycle detection, workspace constraints and bounded depth; fail closed on corrupt hierarchy. For lists, build readable-item relation top-down, propagating effective rights. Test against a simple reference evaluator with randomized trees. Do not cache permission decisions across requests initially. If caching later, add workspace policy generation and invalidate on membership, ACL, hierarchy and account changes; generation is not a replacement for checking active session. Index grants by user/workspace if measured necessary.

Policy mutation must preview affected subtree, acquire workspace exclusive guard, re-evaluate current state, validate disclosure invariants, write grants/policy and audit atomically. Reparenting changes inherited permissions; reject moves that change audience until a reviewed migration workflow exists. Prevent accidental lockout by requiring at least one authorized item manager or an explicit operator recovery procedure. Do not leak restricted names in the preview to unauthorized managers. Membership addition can broaden a workspace-wide audience; validate cross-source disclosure constraints under the same policy guard.

### 9.1 Evidence disclosure and historical visibility

A source link is not merely navigation. Article prose may repeat confidential source information. Under scoped access, proposed rule: destination audience must be a subset of every cited source audience. For MVP scoped mode, enforce a conservative stronger structural rule: source and destination share the same access boundary, or destination is provably nested within the source boundary. This avoids relying only on today's coincidental user sets. If the rule cannot be proven, reject publication with a neutral `SOURCE_DISCLOSURE_DENIED` error. Apply to current and historical revisions, execution descriptions, citations and future AI outputs. A user who can read both projects does not automatically have permission to republish from one into the other.

Before narrowing a source audience or broadening a destination, inspect reverse references including historical revisions; reject changes that violate the rule until a reviewed redaction/declassification workflow exists. Historical revision visibility follows current item policy in the baseline, not the audience at original publication. This means broadening access can reveal old prose even if the current revision is harmless. Require review of historical content before any audience expansion; for first scoped pilot, simplest safe rule is to prohibit expansion of items with existing content unless operator-approved migration is implemented. No automatic declassification. Manual uncited copying cannot be prevented by source associations; staff training and organizational policy remain necessary.

Cross-workspace sources remain prohibited by Document 04 composite FKs. If shared technical knowledge across restricted projects is needed, publish a separately reviewed sanitized article rather than silently widening access. A later explicit declassification workflow must record approving actor, rationale, content and scope. Never show hidden source title, author, excerpt, target URL or count. An unavailable citation can be rendered as neutral text only where the containing article itself is authorized.

## 10. Transactions and revocation races

Document 04 establishes READ COMMITTED and user-before-workspace locking. This document refines it to include session guards. Every durable mutation uses a single transaction and the following global order:

1. Lock involved user rows in ascending UUID order (actor share; target exclusive for global disable/password reset/session revocation as applicable; strongest required mode chosen up front).
2. Recheck actor session and active user after guard acquisition. Session-changing operations must use the same user exclusive guard; ordinary writes holding user share cannot race past logout/reset.
3. Lock involved workspace rows in ascending UUID order: `FOR SHARE` for ordinary content writes, `FOR UPDATE` for membership, ACL, hierarchy or lifecycle changes.
4. In a separate statement after lock acquisition, re-evaluate membership, capability, actual resource ownership, archive state and disclosure policy.
5. Lock work items, then article/conversation/record rows in documented deterministic order; insert dependent sources, receipts and audit rows.
6. Commit; publish synchronization hints only after commit.

No lock upgrades mid-transaction. If target set changes during validation, abort and retry with complete lock set. Global disable must discover memberships after target user exclusive guard; membership writers must lock affected target user before workspace, preventing new membership from racing discovery. For multiple users/workspaces, always sort and choose strongest lock per row before acquisition. Ordinary writes must not lock workspace then user. External calls and password hashing stay outside locks. Use bounded lock and statement timeouts; retry whole transactions for transient deadlocks with same idempotency key. Do not continue an aborted transaction.

```sql
BEGIN;
SELECT id FROM km.users WHERE id=$actor FOR SHARE;
-- separate statement: verify user/session active
SELECT id FROM km.workspaces WHERE id=$workspace FOR SHARE;
-- separate statement: verify membership and resource policy
-- lock target resource, execute domain command, insert audit
COMMIT;
```

Placeholders are conceptual, not executable PostgreSQL parameter syntax. A revocation that commits first must cause a later guarded mutation to fail. A mutation that holds guards first may commit before revocation; this is a defined serial ordering, not a security violation. Read requests may complete using an earlier authorized snapshot; use one SQL statement or short consistent read transaction for authorization and retrieval to avoid check-then-fetch gaps. Do not hold locks during network streaming. Revocation cannot recall already transmitted bytes. For long downloads, optionally terminate active streams on revocation; document the remaining race.

Last-admin checks use workspace exclusive guard and active-user status. Global disable locks all affected workspaces and checks each. Concurrent disables of two admins in one workspace serialize on workspace guard; the second must observe first's committed disable before checking. Do not lock unrelated user rows while holding workspace guard; use reads under the established protocol and test deadlocks. Recovery commands must follow equivalent invariants or run offline with application stopped.

## 11. REST contracts

Use Document 03 conventions and existing `/api/v1/session` route. Names below are proposed refinements; reconcile with route registry before implementation. Every mutation requires Origin/CSRF except pre-auth login/reset. Return no password hashes, token digests or raw audit secrets.

| Method / path | Purpose | Authorization |
|---|---|---|
| POST `/api/v1/session` | Login | Pre-auth origin + throttle |
| GET `/api/v1/session` | Bootstrap identity, CSRF, memberships | Active session |
| DELETE `/api/v1/session` | Logout current | Active session or idempotent clear |
| GET `/api/v1/sessions` | List own active sessions | Self |
| DELETE `/api/v1/sessions/:id` | Revoke own session | Self |
| POST `/api/v1/sessions/revoke-all` | Revoke all own sessions | Self |
| POST `/api/v1/account/password` | Change password | Self + current password |
| POST `/api/v1/account/reset` | Consume reset token | Pre-auth throttle + origin |
| GET `/api/v1/workspaces/:id/members` | List workspace members | Active membership, minimal fields |
| PUT `/api/v1/workspaces/:id/members/:userId` | Grant/change role | Workspace admin |
| DELETE `/api/v1/workspaces/:id/members/:userId` | Revoke membership | Workspace admin |
| GET `/api/v1/workspaces/:id/audit` | Paginated admin audit | Audit capability |

Global provisioning/reset/disable initially operator CLI, not public HTTP routes. Membership listing returns only IDs, display names and role if needed; never login secrets or global memberships. In scoped mode, participant directory visibility needs separate review; do not leak restricted project participation. Login example:

```json
{"loginName":"tech01","password":"<user input>"}
```

Success sets cookie and returns minimal identity and CSRF token; failed login returns generic `401 INVALID_CREDENTIALS` for unknown, disabled or incorrect password. Throttled requests return `429` with bounded Retry-After, not account existence hints. Bootstrap response example:

```json
{"user":{"id":"<uuid>","displayName":"Technician A"},"csrfToken":"<session-bound value>","workspaces":[{"id":"<uuid>","name":"Company","role":"member"}]}
```

Frontend role/capability hints are for UX only. Use `409 LAST_ADMIN_REQUIRED`, `409 POLICY_CONFLICT`, `422 SOURCE_DISCLOSURE_DENIED` only where caller is authorized to know the target. Generic `404` otherwise. Membership PUT is desired-state idempotent; duplicate identical request should not generate misleading duplicate audit events. If command receipts are introduced, replay requires current authorization and matching payload digest. Never expose old response content after revocation.

## 12. WebSocket and notification security

Authenticate upgrade using same session cookie, exact Origin and active user. A socket connection is not permanent authorization. Validate each subscription against current resource permissions. Use event hints rather than message bodies where possible; filter every event before delivery, including IDs that reveal existence. Recheck session expiry and revocation on dispatch or short periodic heartbeat; proposed heartbeat 30 seconds, but per-event checks are required for sensitive hints. On logout/disable close affected sockets; on membership/ACL changes invalidate subscriptions and clear client state. Single-instance backend can use an in-process registry; future multi-instance deployment needs shared invalidation or authoritative rechecks. Do not rely solely on best-effort invalidation messages.

A race remains between authorization check and socket send; define event authorization at check time, avoid sensitive payloads, and do not promise instantaneous revocation of bytes already queued. HTTP reconciliation always reauthorizes. Bound subscription counts, payload size and per-socket queue; disconnect slow consumers. Notifications must be permission-filtered at creation and retrieval; future push previews should default to generic text on lock screens. Unread counts, mentions, recipient lists and badge totals can leak existence and require the same filters. Never treat a notification link as a grant.

## 13. Audit architecture

Use existing `km.audit_events` for workspace-scoped business and administrative events. Insert within the same transaction as successful mutations. An audit failure must roll back a security-sensitive mutation rather than silently lose history. Ordinary message sends already preserve author and timestamp; do not duplicate every message body in audit. Use a separate restricted global security event store for login, logout, reset, operator actions and failed attempts. Existing workspace audit actor FK cannot represent anonymous attempts or deployment operators; do not invent a fake human member.

Proposed extension:

```sql
CREATE TABLE km.security_events (
  id uuid PRIMARY KEY,
  occurred_at timestamptz NOT NULL DEFAULT now(),
  event_type text NOT NULL,
  actor_user_id uuid REFERENCES km.users(id),
  target_user_id uuid REFERENCES km.users(id),
  actor_kind text NOT NULL CHECK (actor_kind IN ('user','anonymous','operator','system')),
  operator_label text,
  request_id uuid,
  outcome text NOT NULL CHECK (outcome IN ('success','denied','error')),
  details jsonb NOT NULL DEFAULT '{}'::jsonb CHECK (jsonb_typeof(details)='object'),
  CHECK (actor_kind <> 'user' OR actor_user_id IS NOT NULL)
);
CREATE INDEX security_events_time ON km.security_events(occurred_at DESC,id);
CREATE INDEX security_events_target ON km.security_events(target_user_id,occurred_at DESC);
```

Operator label is a controlled deployment identity, not proof of individual identity if operators share OS credentials. Use individual OS accounts where possible. Global disable may generate one global event plus workspace events only when a valid workspace actor exists; otherwise use global event with bounded affected-workspace identifiers and expose a sanitized workspace projection later. Do not violate existing audit FK. Failed login events cannot be part of a rolled-back business transaction; write separately or use restricted structured security logs. If audit storage fails, alert operator; fail closed for privileged mutations. For login failure logging, avoid turning audit unavailability into unbounded retry or account enumeration.

| Event | Minimal details |
|---|---|
| membership.granted / role_changed / revoked | Target user, old/new role, request ID |
| account.disabled / enabled | Target, reason category, operator identity |
| password.changed / reset | Target, outcome, no secret |
| session.created / revoked | Session ID (not token), actor, outcome |
| item.reparented / archived / restored | Item ID, old/new parent or state |
| article.published / restored | Article ID, revision IDs |
| curation.marker_changed | Message ID, marker, operation |
| execution.transitioned | Record ID, old/new state |
| acl.changed (conditional) | Policy target, bounded grant delta |
| discussion.migrated (future) | Migration ID, source/destination, counts |

Use event-specific validated schemas, not arbitrary client JSON. Bound detail size (proposed 8 KiB) and sanitize free-text reason. No passwords, tokens, hashes, full message/article bodies, raw authorization headers, private attachment paths or full request bodies. IP addresses and user-agent details are personal data; collect only if justified, restrict access and retention, avoid precise location inference. Correlation IDs generated server-side or validated; never trust them as authorization.

Audit list uses keyset `(occurred_at,id)` descending, workspace predicate and authorization before pagination. In scoped mode, workspace audit can leak restricted target IDs and parent names; either restrict full audit to explicitly authorized security operators or filter item-level events and details by current audience. Membership audit may remain admin-only. Do not expose global security events through ordinary workspace endpoints. Audit export deferred unless needed; any export is a sensitive artifact with access checks and retention.

Append-only runtime grants are not cryptographic tamper resistance. Database owner/operator can alter history. External signed or immutable audit export is deferred unless threat model requires it. Retention proposal: business audit retained with project history; security logs 90 days initially, configurable after legal/operational review. Do not silently purge evidence cited by articles. Exceptional redaction requires a separate reviewed procedure, including backups and search projections; ordinary archive is not deletion.

## 14. Database privileges and defense in depth

Keep migration owner separate from runtime login. Revoke PUBLIC schema creation and broad table grants; runtime cannot create tables, alter constraints, disable triggers or update/delete immutable historical content. Document 04 already defines column-level grants for mutable pointers and placement. Add SELECT/INSERT only on audit and security event tables for relevant runtime roles; maintenance deletion uses separate controlled role. Consider separate credentials for identity administration and ordinary content services if operationally justified; module boundaries alone are not database isolation. Never expose arbitrary SQL to browser.

```sql
-- Illustrative; adapt role names and existing grants in migrations.
REVOKE ALL ON km.audit_events, km.security_events FROM PUBLIC;
GRANT SELECT, INSERT ON km.audit_events TO km_runtime;
GRANT INSERT ON km.security_events TO km_runtime;
-- Global security read access belongs to a separate operator role.
```

Check default privileges for future tables. `INSERT ... RETURNING` may require SELECT on returned columns; design security event inserts accordingly. PostgreSQL RLS is optional defense in depth, not baseline. If introduced, use transaction-local actor context, FORCE RLS where appropriate, non-owner runtime, test pool reuse and background jobs, and ensure all views/functions obey policy. RLS cannot substitute for disclosure checks in article prose or application-level capabilities. Avoid SECURITY DEFINER functions unless reviewed with fixed trusted search path and explicit grants.

## 15. Abuse prevention and operational security

Proposed initial login throttling: combine normalized login key and source network key, e.g. five failed attempts per account per minute and a higher shared-IP budget; exponential delay capped at a practical limit. These are starting points, not measured thresholds. Avoid permanent account lockout that attackers can trigger. Shared factory NAT means IP-only throttling is unsuitable. Use bounded memory with expiration for single-instance prototype or PostgreSQL-backed counters for restart persistence; never trust arbitrary X-Forwarded-For. Configure Caddy/Fastify trusted proxy chain explicitly. Bound concurrent Argon2 operations and request bodies before expensive processing. Apply separate limits to reset, search, socket upgrades and uploads. Do not conflate these controls with deferred AI notification throttling.

Secrets reside outside repository and frontend build: database credentials, CSRF key, backup encryption key, future provider credentials. Restrict filesystem permissions and container environment inspection. Rotate secrets with documented session impact; CSRF key rotation invalidates outstanding tokens and requires bootstrap refresh. Use TLS even on LAN; private network is not authentication. Expose only reverse proxy, not PostgreSQL or storage ports. Prefer VPN/private access if remote access requirements permit; public internet exposure requires explicit review. Patch OS and dependencies, pin supported versions, maintain lockfiles, scan dependencies and verify licenses. No claim of compliance based on these measures alone.

Backups contain password hashes, session digests, private messages and files. Encrypt off-host backups, restrict access, test restoration. After restoring an older database, revoke all sessions and reset tokens before reopening service, since restored rows may resurrect previously revoked credentials. Reconcile membership changes since backup; review disabled accounts and audit gaps. Recovery procedure belongs in Document 16. Never restore production data into developer laptops or staging without sanitization and authorization.

## 16. Subsystem integration checklist

| Subsystem | Required enforcement |
|---|---|
| Work-item tree | Filter nodes, breadcrumbs, child counts; prevent audience-changing moves |
| Messaging | Current placement authorization, reply preview checks, immutable authorship |
| Articles | Read history/compare/restore checks; publication disclosure validation |
| Curation | Marker lists, selection, backlinks and source previews filtered |
| Search | Authorized relation before rank output, counts, snippets and cursors |
| Execution | Filter records, source references, assignees and aggregate counts |
| Attachments | Resolve owning resource; no public storage URL; reauthorize downloads |
| Migration | Source and destination rights, audience checks, audit, neutral notices |
| Notifications | Current recipient access, generic push previews, revoke subscriptions |
| AI | Retrieval under initiating actor scope, no broader output audience, explicit agent identity |

Future attachment bytes must remain private; random object keys are not authorization. Signed URLs, if introduced, have a revocation window and should be short-lived; authenticated streaming is simpler initially. Future AI retrieval must not index inaccessible content into shared responses, and embeddings are sensitive derived data. Provider egress, retention and customer confidentiality require separate approval. AI must not impersonate a human actor. No AI access to password/session/audit secrets.

## 17. Frontend behavior and operator workflows

Login screen should be simple, support password managers and clear generic errors. On expired session, preserve unsent draft in memory only if same user can reauthenticate; never send a previous user's draft after account switch. Clear cached data immediately on logout or account change. On `403/404` after permission change, remove stale protected view and return to authorized navigation; do not show cached article while retrying. Avoid revealing restricted project names in toasts or notifications. Session management UI lists approximate creation/last activity only if stored; do not invent device identity from user agent. Offer logout all devices for lost phone. Require explicit confirmation for destructive membership changes, not ordinary technician messages.

Operator workflow: provision individual account, grant workspace membership, deliver enrollment secret securely, verify successful login, revoke enrollment token. Departure: revoke workspace membership or disable global account as appropriate, revoke sessions, preserve historical authorship, reassign outstanding work separately. Incident: disable affected account, revoke sessions/reset tokens, inspect restricted audit, rotate credentials if necessary, review affected content, document recovery. No automatic deletion of employee messages.

## 18. Implementation sequence and module boundaries

Suggested files under backend identity/access module: `passwords.ts`, `sessions.ts`, `csrf.ts`, `accounts.ts`, `memberships.ts`, `capabilities.ts`, `readable-items.ts`, `guards.ts`, `security-events.ts`, `routes.ts`; shared audit module with event schema registry. Keep domain commands responsible for business invariants but require shared authorization guard. Route handlers validate input and call services; repositories accept transaction connection explicitly. Do not implement authorization only in Fastify preHandler because transaction-time recheck is required. Use preHandler for preliminary authentication and request context.

Sequence: (1) owner approves visibility boundary; (2) migrations and restricted roles; (3) bootstrap/provisioning and password verification; (4) session/CSRF and logout; (5) capability checks and authorized list relation; (6) integrate all domain commands and read paths; (7) audit and last-admin controls; (8) socket invalidation; (9) security tests and backup recovery; (10) scoped ACL only if required, before real-data pilot. Feature flags must disable backend routes, not only UI. Do not import customer data while any read path bypasses authorization.

## 19. Acceptance and failure-injection tests

Use independent database connections and deterministic barriers for concurrency tests. Test both API response and committed database state. Seed at least two workspaces, several members, revoked member, disabled account and (conditional) restricted subtree. Test ordinary member and admin separately. Use browser tests for cookie, CSRF, cache and socket behavior.

| Test | Expected result |
|---|---|
| SEC-T01 Unknown login vs wrong password | Same public error shape |
| SEC-T02 Disabled account login | Denied, no session |
| SEC-T03 Password hash inspection | Encoded Argon2id, no plaintext |
| SEC-T04 Session fixation attempt | Fresh server token |
| SEC-T05 Expired/revoked session | 401 on protected routes |
| SEC-T06 Logout retry | Idempotent; cookie cleared |
| SEC-T07 Password reset racing login | Old password cannot create post-reset session |
| SEC-T08 Reset token replay | Only one consumption succeeds |
| SEC-T09 Missing/wrong Origin | Unsafe request rejected |
| SEC-T10 Missing/wrong CSRF token | Authenticated mutation rejected |
| SEC-T11 Cross-site socket handshake | Rejected |
| SEC-T12 Guessed cross-workspace UUID | Neutral unavailable response |
| SEC-T13 Forged author/workspace field | Ignored or rejected; server identity used |
| SEC-T14 Member attempts admin command | Denied |
| SEC-T15 Archived item post | Denied without history mutation |
| SEC-T16 Revoked member direct article history | Denied |
| SEC-T17 Search hidden content | No result, snippet, count or cursor leak |
| SEC-T18 Hidden reply/source preview | Neutral unavailable |
| SEC-T19 Unauthorized attachment URL | No bytes or metadata |
| SEC-T20 Membership revoke races send | Serial ordering per guards |
| SEC-T21 Global disable races publication | Serial ordering per guards |
| SEC-T22 Logout races durable command | Serial ordering per user guard |
| SEC-T23 Two admins demote concurrently | At least one active admin remains |
| SEC-T24 Disable across workspaces | All last-admin checks enforced atomically |
| SEC-T25 Audit insert failure | Privileged mutation rolls back |
| SEC-T26 Runtime UPDATE historical revision | Database rejects |
| SEC-T27 Runtime DELETE audit | Database rejects |
| SEC-T28 Stored XSS in Markdown/message | No script execution |
| SEC-T29 Search excerpt injection | Safely rendered |
| SEC-T30 PWA cache inspection after logout | No protected persistent response cache |
| SEC-T31 Account switch with pending draft | No cross-user send or display |
| SEC-T32 Socket after membership revoke | Subscription invalidated; subsequent hints denied |
| SEC-T33 Slow socket / login burst | Bounded resource usage |
| SEC-T34 Restored backup with revoked sessions | Sessions invalidated before reopening |
| SEC-T35 Scoped child without ancestor grant | Denied |
| SEC-T36 Scoped cross-boundary citation | Rejected unless structural subset proven |
| SEC-T37 ACL narrowing with historical backlink | Rejected pending review |
| SEC-T38 Reparent changes effective audience | Rejected in initial scoped policy |
| SEC-T39 Scoped audit metadata leak | Filtered or restricted operator access |
| SEC-T40 Future migration to broader audience | Denied pending reviewed disclosure workflow |

Tests 35–40 are conditional/future compatibility tests, not authorization to expand MVP. Add randomized hierarchy policy tests and race tests for membership creation versus global disable. Measure login hash latency, lock waits, denied requests and socket invalidation latency on reference host; no numerical SLA established here. Security review must include direct API calls, not just UI tests.

## 20. Architecture decisions and open questions

| ADR | Proposed decision | Status |
|---|---|---|
| ADR-11-01 | Individual local accounts; no public registration | Draft |
| ADR-11-02 | Argon2id password hashes | Draft |
| ADR-11-03 | Opaque PostgreSQL sessions, secure cookie | Draft |
| ADR-11-04 | Exact Origin + session CSRF token | Draft |
| ADR-11-05 | Workspace admin/member baseline | Conditional approval |
| ADR-11-06 | Scoped inherited allow-only ACL if required | Conditional |
| ADR-11-07 | Conservative structural audience-subset rule | Conditional |
| ADR-11-08 | User/session/workspace transaction guards | Draft refinement |
| ADR-11-09 | Separate global security events | Draft schema extension |
| ADR-11-10 | Operator-mediated recovery | Draft |
| ADR-11-11 | No persistent authenticated PWA cache | Draft |
| ADR-11-12 | RLS optional, not baseline | Draft |
| ADR-11-13 | Append-only audit, no tamper-proof claim | Draft |
| ADR-11-14 | Security throttling in MVP | Draft |

Owner decisions before pilot: Can all employees see all customer projects? Can all members publish articles, or should curator capability be separate? Who provisions accounts and verifies recovery identity? Are shared devices permitted? Is remote access via VPN or public HTTPS? What session lifetime is acceptable? Are audit retention and exceptional redaction requirements defined? Is MFA required for operators/admins at launch? If public exposure or sensitive customer data warrants MFA, implement before deployment rather than assuming it can wait. OIDC, passkeys, group ACLs and customer guest accounts remain deferred unless requirements change.

## 21. References and validation status

Reference starting points for implementation review (not live-verified in this drafting session):

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Password Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
- OWASP CSRF Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- OWASP Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- PostgreSQL explicit locking: https://www.postgresql.org/docs/current/explicit-locking.html
- PostgreSQL row security: https://www.postgresql.org/docs/current/ddl-rowsecurity.html

Relevant sections of Documents 01, 03, 04, 06 and 10 were inspected; the remaining subsystem contracts are carried forward from the handover overview and summaries, not exhaustively audited. No previous documents were modified. Proposed schema additions (`account_tokens`, `security_events`, conditional ACL tables) require integration into Document 04 migrations and Document 19 decisions. SQL and TypeScript are illustrative and untested; no penetration test, dependency audit, browser test or concurrency benchmark has been performed. The workspace visibility decision remains a release blocker for real customer data. Next: Document 12 — Attachments and Multimedia.
