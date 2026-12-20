# 12 — Attachments and Multimedia

**Project:** Knowledge Management & Project Collaboration System  
**Status:** Draft implementation specification; not tested  
**Version:** 0.1  
**Dependencies:** Documents 01–11; future integration with 13–17 and 19

## 1. Purpose and scope

The application is intended to replace informal daily messaging for industrial technicians. Photographs of machine components, short videos of abnormal operation, voice reports, wiring diagrams and manuals are essential evidence. The system must retain their association with the work item and discussion without making the technician perform document management. A text-only vertical slice validates the core architecture but is not necessarily a viable operational replacement for WhatsApp.

The MVP requires text, photos, video, voice notes including general audio, and editing and revision history for the top article. General file types remain conditional. See MSG-009–014.

Decision labels: Confirmed = established product direction; Draft = recommended implementation; Open = owner decision; Deferred = outside MVP-core. Requirements use `MED-nnn`; decisions use `ADR-12-nn`.

## 2. Requirements and non-goals

| ID | Requirement | Scope |
|---|---|---|
| MED-001 | Attach photos and videos without mandatory metadata entry | MVP |
| MED-002 | Preserve original uploaded bytes, authorship and stable identity | MVP |
| MED-003 | Support media-only messages and optional captions | MVP |
| MED-004 | Enforce authorization on original bytes, previews and metadata | MVP |
| MED-005 | Retry ambiguous uploads and sends without duplicate published messages | MVP |
| MED-006 | Preserve attachment links through discussion migration | Future compatibility |
| MED-007 | Support exact attachment references from article revisions | Pilot candidate |
| MED-008 | Bound upload sizes, storage consumption and processing resources | MVP |
| MED-009 | Restore referenced bytes and metadata together | MVP |
| MED-010 | Provide useful mobile previews without downloading every original | MVP |
| MED-011 | Record and play speech and general audio with minimal friction | MVP |
| MED-012 | Preserve originals when deriving transcripts or previews | Future compatibility |
| MED-013 | Make failed transfers visible and retryable | MVP |
| MED-014 | Prevent unreferenced upload cleanup from deleting published evidence | MVP |
| MED-015 | Play videos on supported devices | MVP |
| MED-016 | Edit photos, videos and audio notes. A technician could crop a photo and mark a leaking gearbox seal. | Post-MVP |
| MED-017 | Analyze photos and transcribe audio and video | Post-MVP |

For MED-016, the proposed design stores each edit separately with the original ID, editor and timestamp. Verify that edits preserve the original bytes and historical references, and that revoked users cannot access edited copies. Editing tools and processing location remain open.

Non-goals: general-purpose cloud drive, collaborative CAD editor, video conferencing, streaming media platform, mandatory AI processing, public file sharing, automatic destruction of originals after compression. A file attachment is not automatically a standalone knowledge article or a verified engineering conclusion.

## 3. Architecture and module boundaries

```mermaid
flowchart TD
    PWA -->|HTTPS upload| API[Attachment service]
    API --> DB[(PostgreSQL metadata)]
    API --> ST[Private storage adapter]
    API --> MSG[Message publication service]
    API --> ART[Article publication service]
    JOB[Bounded background worker] --> ST
    JOB --> DB
    API --> AUTH[Authorization service]
    PWA -->|Authorized GET / Range| API
```

Use the modular monolith from Document 03. The attachment module owns upload sessions, byte validation, object keys, lifecycle, delivery and derivative generation. Messaging and article modules own publication and associations. Authorization is shared, not duplicated in media code. Background processing is optional initially; if enabled, use durable PostgreSQL-backed jobs and bounded worker concurrency. No mandatory Redis, CDN, external image processor or proprietary storage service.

Proposed repository layout:

```text
apps/api/src/modules/attachments/
  routes.ts
  service.ts
  repository.ts
  authorization.ts
  upload.ts
  validation.ts
  storage/{interface,filesystem}.ts
  derivatives.ts
  reconciliation.ts
apps/web/src/features/attachments/
  picker.tsx
  upload-queue.ts
  preview.tsx
  voice-recorder.tsx
packages/contracts/src/attachments.ts
```

## 4. Media classes and initial limits

These are unbenchmarked defaults, not confirmed requirements. Enforce byte limits at proxy, streaming parser and application; do not rely on browser validation. Use binary units consistently.

| Class | Initial allowlist proposal | Max original | Presentation |
|---|---|---:|---|
| Photo | JPEG, PNG, WebP | 20 MiB | Thumbnail, zoom, original download |
| Document | PDF, plain text | 50 MiB | Filename, size, download |
| Engineering file | Explicit approved extensions such as DWG/DXF | 50 MiB | Download only; no server parsing initially |
| Voice | WebM/Opus, Ogg/Opus, MP4/AAC where supported | 25 MiB | Audio player |
| Video | MP4, WebM | 100 MiB | Poster, player if supported |

Propose 10 attachments per message, 200 MiB aggregate, two concurrent uploads per user and a configurable workspace quota. Quota reservation must be atomic, not a check followed by an unprotected insert. The maximum per-request body must include protocol overhead. Reject archives, executables, HTML and SVG initially; add formats only with a deliberate serving and validation policy. Office files may be approved as download-only later. Do not claim that extension or MIME detection proves a file is safe. CAD formats without reliable detection require explicit policy and download-only handling.

For photos of wiring labels, nameplates and damage, aggressive compression can remove diagnostic details. Retain original uploaded bytes. If client-side compression is offered, make it explicit that the transmitted version becomes the retained original; default to original quality for technical evidence. EXIF may contain GPS and device identifiers. Preserve original privately if policy permits; strip metadata from previews. Decide whether original metadata retention is appropriate before field rollout.

## 5. Identity, storage and data model

Document 04 section 12.1 defines preliminary attachment metadata and message associations. This section refines it; it is not a migration to run alongside a conflicting table definition. All IDs are application-generated UUIDs, all ownership scoped by workspace, timestamps UTC `timestamptz`, sizes `bigint` serialized as decimal strings. Never derive storage keys from filenames, work-item titles or paths. A random server-generated key is not an access credential.

```sql
-- Reference DDL; integrate with Document 04 migrations.
SET search_path = km, pg_catalog;
CREATE TABLE attachments (
  id uuid PRIMARY KEY,
  workspace_id uuid NOT NULL REFERENCES workspaces(id),
  uploader_id uuid NOT NULL,
  storage_key text NOT NULL UNIQUE,
  original_filename text NOT NULL CHECK (length(original_filename) BETWEEN 1 AND 255),
  declared_media_type text,
  media_type text,
  expected_size_bytes bigint NOT NULL CHECK (expected_size_bytes > 0),
  size_bytes bigint CHECK (size_bytes > 0),
  sha256 bytea CHECK (octet_length(sha256)=32),
  state text NOT NULL CHECK (state IN ('pending','receiving','ready','failed','deleting','deleted')),
  created_at timestamptz NOT NULL DEFAULT now(),
  ready_at timestamptz,
  expires_at timestamptz NOT NULL,
  lease_token uuid,
  lease_expires_at timestamptz,
  UNIQUE (workspace_id,id),
  FOREIGN KEY (workspace_id,uploader_id)
    REFERENCES workspace_members(workspace_id,user_id),
  CHECK (state <> 'ready' OR (size_bytes IS NOT NULL AND sha256 IS NOT NULL
    AND media_type IS NOT NULL AND ready_at IS NOT NULL)),
  CHECK ((lease_token IS NULL) = (lease_expires_at IS NULL))
);
CREATE INDEX attachments_cleanup ON attachments(state,expires_at);
CREATE TABLE message_attachments (
  workspace_id uuid NOT NULL,
  message_id uuid NOT NULL,
  attachment_id uuid NOT NULL,
  position integer NOT NULL CHECK (position >= 0),
  PRIMARY KEY (workspace_id,message_id,attachment_id),
  UNIQUE (workspace_id,message_id,position),
  FOREIGN KEY (workspace_id,message_id) REFERENCES messages(workspace_id,id),
  FOREIGN KEY (workspace_id,attachment_id) REFERENCES attachments(workspace_id,id)
);
CREATE INDEX message_attachments_reverse ON message_attachments(workspace_id,attachment_id);
CREATE TABLE revision_attachments (
  workspace_id uuid NOT NULL,
  revision_id uuid NOT NULL,
  attachment_id uuid NOT NULL,
  PRIMARY KEY (workspace_id,revision_id,attachment_id),
  FOREIGN KEY (workspace_id,revision_id) REFERENCES article_revisions(workspace_id,id),
  FOREIGN KEY (workspace_id,attachment_id) REFERENCES attachments(workspace_id,id)
);
CREATE INDEX revision_attachments_reverse ON revision_attachments(workspace_id,attachment_id);
```

Verify referenced composite unique keys against final migrations. `revision_attachments` represents files embedded or directly attached to a revision, not all evidence citations. If attachment citations are enabled, extend `revision_sources` typed target constraint from Document 04 to include attachment ID, preserving existing source semantics and adding reverse indexes. Likewise account for execution sources if enabled. Cleanup must consider every association type, including historical revisions. Never cascade-delete an attachment merely because a current article no longer embeds it.

Separate ready state from publication: ready means validated durable bytes exist; published means at least one authorized committed association exists. A ready but unpublished attachment is visible only to its uploader (and narrowly authorized operational staff if policy permits). Proposed initial restriction: upload once for one publication context; reuse through citations rather than arbitrary reattachment. For direct reuse, require explicit disclosure authorization as in Document 11. Multiple associations are structurally possible but not automatically allowed by the API.

## 6. Storage adapter and durability

```ts
interface PrivateStorage {
  writeStaged(key: string, stream: AsyncIterable<Uint8Array>): Promise<void>;
  finalize(stagedKey: string, finalKey: string): Promise<void>;
  stat(key: string): Promise<{ size: bigint } | null>;
  read(key: string, range?: { start: bigint; endInclusive: bigint }): Promise<AsyncIterable<Uint8Array>>;
  remove(key: string): Promise<void>;
}
```

This interface is conceptual; define cancellation, errors, stream backpressure and conditional writes in the implementation. Local filesystem is the proposed first adapter. Store files outside web root in a dedicated persistent volume, owned by a restricted service account. Use generated keys with sharding (e.g. first two hex characters); validate keys against a strict grammar and prevent symlink traversal. Never join user-supplied filenames to storage paths. Stage on the same filesystem as final destination; use atomic no-overwrite publication or equivalent exclusive creation, not an overwrite-capable rename without safeguards. Flush file and directory metadata according to the durability guarantee and filesystem semantics. An object store adapter must implement equivalent immutable finalization and integrity checks; rename may be copy plus delete and is not atomic.

A SQL transaction cannot atomically commit filesystem changes. Finalize durable bytes before committing ready metadata. A crash after finalization can leave an orphan, which reconciliation must detect. Never mark ready before durable finalization. The reverse failure (ready metadata but missing bytes) is an integrity incident, not an ordinary 404 to silently clean up.

## 7. Upload protocol

Proposed pilot protocol: create upload intent, stream raw bytes via PUT, query status, then publish message or article. This is simpler than multipart resumable upload and permits independent retry. Use same-origin authenticated requests and Document 11 Origin validation for unsafe methods.

| Method | Route (relative to /api/v1) | Purpose |
|---|---|---|
| POST | /workspaces/:wid/attachments | Create upload intent |
| PUT | /workspaces/:wid/attachments/:id/content | Stream original bytes |
| GET | /workspaces/:wid/attachments/:id | Authorized metadata/status |
| GET/HEAD | /workspaces/:wid/attachments/:id/content | Authorized original |
| GET | /workspaces/:wid/attachments/:id/variants/:kind | Authorized derivative |
| DELETE | /workspaces/:wid/attachments/:id | Cancel unpublished upload |

Intent request (illustrative):

```json
{"clientRequestId":"<uuid>","workItemId":"<uuid>","filename":"motor-nameplate.jpg","sizeBytes":"2841991","declaredMediaType":"image/jpeg"}
```

Response 201 includes attachment ID, pending state, expiration and accepted byte limit. Store a unique `(workspace_id,uploader_id,client_request_id)` and canonical request digest on intent or dedicated receipt table; same key and same payload returns same ID, different payload returns conflict. Add intended work-item ID with composite FK to attachments if binding upload to destination (recommended). Revalidate write permission both at intent and publication. Intent alone grants no permission to publish. PUT uses raw bytes, not base64 JSON; validate actual byte count and digest while streaming. Client checksum optional; server digest authoritative. Use XHR upload progress where Fetch upload progress is unavailable; do not require streaming request support from browsers.

A repeated PUT to ready attachment must not overwrite bytes. Return current status for an already finalized upload only under the documented retry contract; a client wishing to replace content creates a new intent. If checksum supplied, compare it to the committed digest. After timeout query status before retrying. Pending/failed uploads may retry within expiration under a new lease. Return 409 for active competing lease, 413 for limit, 415 for disallowed format, 422 for validation failure, 429 for throttling, 503 for transient storage failure. Use shared API error envelope from Document 03; never expose storage paths.

## 8. Upload transaction and failure handling

1. Authorize actor and destination; reserve quota and insert pending intent in a short transaction.
2. Acquire receiving lease by conditional update, commit; each attempt gets a unique staging key and fencing token.
3. Stream to staging, enforce size and timeout, compute SHA-256, validate format and optional scanning. Do not hold database locks while streaming.
4. Recheck lease and authorization; finalize to an attempt-specific immutable key. A stale worker must never overwrite a newer attempt's object.
5. In a short transaction, verify lease token/state, update storage key and ready metadata, release reservation adjustment and clear lease. If fencing check fails, leave object for orphan reconciliation.
6. Return committed ready status. On lost response, GET status recovers result.

Use unique attempt keys even if an old worker continues after lease expiration. Renew lease with conditional update; bound total upload time. Cancellation and cleanup acquire the same row lock or conditional state transition. A worker that loses its lease must not publish. Storage failure should preserve enough state for safe retry. A failed attempt can release its reservation only when no active attempt can still consume that reservation; separately account for staging disk use. Handle disconnect with abort signal and close descriptors. Never trust Content-Length alone; reject mismatches and enforce actual streamed bytes. Do not buffer entire large uploads in RAM.

## 9. Publication integration

Document 05 currently requires nonempty message text. Before media-only messages, remove or replace that CHECK and enforce the invariant: nonblank body OR at least one committed attachment. PostgreSQL CHECK cannot enforce existence in another table. Use controlled publication service and optionally a deferred constraint trigger, with tests for every mutation path. No ordinary deletion of message associations after commit.

New message command adds ordered `attachmentIds` to existing body/reply/request fields. Introduce canonical digest version 2, including ordered normalized IDs and original destination; retain version 1 interpretation for old receipts. Do not hash mutable placement or preview state. Validate no duplicate IDs, maximum count, aggregate bytes, ready state, uploader and destination authorization. Lock attachment rows in deterministic UUID order before publication, following Document 11 global lock order and Document 05 conversation sequence protocol. If necessary reconcile lock order in Document 19 before implementation. Recheck authorization in transaction. Insert message, associations and idempotency receipt atomically; emit event only after commit. Never stream or transcode under conversation lock. Retry same request returns original message and attachment associations even if placement later changes, subject to current read authorization.

Article publication uses Document 06 snapshot transaction. Embed links using stable attachment IDs, never raw storage paths or temporary URLs. Store structured revision associations for every embedded file. Validate links and source set, enforce cross-project disclosure policy, preserve historical associations on restore. Restoring a revision creates a new revision with its original attachment associations, subject to current authorization. A missing or restricted attachment should be explicitly unavailable, not silently substituted.

## 10. Authorization and safe delivery

Document 11 is authoritative for account and workspace permissions. Attachment access derives from authorized published associations, not knowledge of an ID, filename or object key. Unpublished access is restricted to uploader and intended context. Evaluate current account, membership and effective work-item access on every metadata, original, thumbnail, range and HEAD request. Avoid leaking restricted titles, filenames, dimensions, counts or digest through errors. For multiple associations, allow access through an authorized association only if publication into that audience was itself authorized. Cross-project evidence links do not grant access to the source. Restricted citation renders a neutral unavailable state.

Use private authenticated streaming initially, not public buckets or long-lived signed URLs. Return `Cache-Control: private, no-store` for protected content and exclude from service worker caches. Use `X-Content-Type-Options: nosniff`. Serve untrusted documents with `Content-Disposition: attachment`; sanitize filename and use safe RFC-compatible filename encoding. Never render uploaded HTML or SVG on application origin. For inline raster/audio/video, allow only validated formats and explicit response MIME. Consider separate media origin with narrowly scoped authorization if inline complex documents become necessary. Avoid exposing EXIF in previews. Range requests support single valid byte range with 206 and Content-Range, unsatisfiable ranges 416; reject or ignore multi-range consistently. Authorize before size/range response. Revocation stops future requests, not bytes already delivered; in-flight stream cancellation is best effort. No claim of retroactive confidentiality.

## 11. Validation and processing security

Validate filename length, Unicode/control characters, actual size, allowlisted media type, signature and structural decodability where feasible. Treat MIME sniffing as classification, not malware detection. A valid PDF or image can still exploit a parser. Use maintained libraries, dependency patching, bounded decoded pixel count (proposed 40 megapixels), duration and frame limits, processing timeout, memory/CPU limits and isolated worker with no unnecessary network access. Never interpolate filenames into shell commands; pass argument arrays and generated paths. Do not execute macros, embedded scripts or CAD content. Reject malformed files and decompression bombs. Optional malware scanning should have explicit policy for unavailable scanner (fail closed if scanning mandatory). Keep originals quarantined until required validation completes; no preview or publication before ready. Do not send confidential customer files to external scanning services without approval.

## 12. Derivatives and background jobs

Original object is immutable. Derivatives have independent keys and processing versions; regeneration creates or atomically replaces derivative metadata, never original. Suggested table `attachment_variants(workspace_id,attachment_id,kind,processor_version,storage_key,media_type,size_bytes,sha256,state,created_at)` with composite attachment FK and unique `(workspace_id,attachment_id,kind,processor_version)`. States queued/processing/ready/failed; job lease and attempt fencing analogous to upload. Job deduplication key includes attachment ID, kind and processor version. A crash after original commit but before enqueue must be recoverable by periodic scan or transactional job insert. Limit retries and expose failed preview state without hiding original.

Photo thumbnails: proposed 320 px and 1280 px maximum long edge, preserve aspect ratio, correct EXIF orientation, strip metadata, do not upscale. Use JPEG/WebP as appropriate; preserve transparency when needed. Technical line drawings may benefit from lossless preview. Video poster and browser-compatible proxy optional; avoid transcoding all videos until actual compatibility needs measured. Voice waveform optional; native audio controls sufficient initially. A preview failure does not imply original corruption. Never label a derived image as original evidence.

## 13. Mobile and desktop UX

```text
Chain system / Discussion
[article] [latest messages]
Technician A  09:15
  [photo thumbnail] [photo thumbnail]
  Chain guide after warm-up
--------------------------------------
[+] [Write a message...] [mic] [send]
  nameplate.jpg    64%  [cancel]
  guide.jpg        ready
```

Photo picker supports camera and gallery through standard file input; `capture` is a hint, not a guarantee. Allow multiple files and optional caption. Show local preview before upload; revoke object URLs when no longer needed. Keep upload state independent of scrolling and article expansion. Display queued, uploading, validating, ready, failed and sending distinctly. Do not show a message as sent until server commit. Allow removal before publication; after commit use correction message rather than replacement. Keep current destination visible; if user navigates during upload, retain original destination and never silently retarget. Confirm explicit send to another context if supported later. For initial pilot, block send until all selected files ready; user can remove failed files explicitly. Do not silently send partial evidence. Provide original download, zoom and clear filename/size. Lazy-load thumbnails near viewport; do not preload videos or full-resolution images. Use accessible labels, keyboard controls and visible focus; avoid autoplay.

## 14. Voice messages and video

Voice capture should require minimal actions: tap record, show elapsed time and recording indicator, stop, preview, send or discard. Push-to-talk gesture can be added after usability testing; avoid accidental recording. Use `getUserMedia` and `MediaRecorder` only on supported secure contexts, with explicit permission and feature detection. Probe MIME support at runtime; Android Chromium and Safari may produce different containers/codecs. Do not assume Opus everywhere. Preserve actual MIME and validate server-side. Stop media tracks on cancel, completion, navigation or error. Handle interruption by calls, permission denial, screen lock and background suspension; show incomplete recording rather than claiming success. Provide file picker fallback for existing audio. Proposed duration cap five minutes for pilot, subject to feedback; byte cap remains authoritative. Avoid automatic transcription in pilot unless separately approved.

Video capture via file picker initially; recording within app is optional. Native playback may fail for unsupported codec even if container is MP4. Provide download fallback and optional derived compatible proxy later. Seek uses authenticated range requests. Do not promise playback compatibility without device tests. For industrial noise or machine motion, preserve original audio/video timing and quality; transcoded proxy is convenience, not measurement-grade evidence.

## 15. Connectivity and resumability

Document 08 uses in-memory drafts and static-only service worker caching. Keep upload queue in memory initially; explicitly warn that reload or OS termination can lose local selection. PWA installation does not guarantee background uploads or persistent access to selected files. Do not depend on Background Sync for delivery. On reconnect query intent status; retry with same intent where permitted. Use bounded exponential backoff with jitter for transient failures, not permanent validation errors. Distinguish network offline from server rejection. A user must be able to cancel and retry manually.

For larger videos, full restart after disconnect can be unacceptable. Resumable upload is a proposed subsequent increment: adopt a mature protocol such as tus or object-store multipart rather than inventing chunk semantics. Persist upload offset/part receipts, verify total length and final digest, authorize every chunk, enforce fencing and expiration, and abort incomplete multipart objects. Do not treat chunk completion as published evidence. Persistent local drafts/IndexedDB require shared-device privacy and logout cleanup review. Test actual Android/iOS behavior under weak Wi-Fi and cellular transitions.

## 16. Cleanup, quotas and reconciliation

Proposed unpublished intent TTL 24 hours, orphan grace 48 hours; tune to field connectivity and backup policy. Cleanup selects expired pending/failed/ready-unpublished rows, locks each, verifies no active lease and no references across all association tables, marks deleting and commits. Publication must lock same row and require ready; therefore cannot race successfully with deletion. Delete object outside transaction, retry idempotently, then mark deleted. Preserve tombstone as needed for request receipts. Never delete ready referenced evidence by age or generic filesystem sweep. Orphan scan compares storage inventory to canonical metadata and active attempts; use grace period and recheck before deletion. Do not delete unknown objects if database unavailable or restore in progress. Missing referenced bytes trigger alert and recovery investigation. Keep cleanup disabled during coordinated restore.

Track logical quota, physical originals, derivatives, staging, pending reservations and backup overhead separately. Atomic quota reservation may use workspace usage row locked in short transaction; reconcile periodically against actual metadata and storage. Enforce free disk watermark and reserve capacity for database and operations; separate volumes where practical. Prevent concurrent uploads from exhausting disk despite quota. No global cross-workspace deduplication initially: digest equality can leak information and shared lifecycle complicates deletion. SHA-256 is integrity metadata, not authorization or malware detection.

## 17. Search, curation, migration and AI

Search Document 09: optionally index authorized filenames and captions; do not index binary content in MVP. Search results resolve through current message placement and authorization. Do not expose attachment counts or filenames from restricted projects. Curation Document 07: selecting a photo message can cite the message and optionally exact attachment; preserve source links and original context. Attachment ID survives migration Document 13; no physical file move needed. Message association remains unchanged, current access follows approved destination policy, and migration must evaluate confidentiality of all attachments and previews. Original notice must not leak restricted filenames.

Future OCR/transcription: store derived text with attachment ID, processor/model version, language, timestamp, optional time segments and review state. Never overwrite original audio or imply transcript is verified. Mixed Indonesian/English, factory noise and technical identifiers can cause transcription errors. Provide correction revisions and links to time offsets. AI retrieval must apply source ACL before embedding retrieval/output; derived data is sensitive. External provider processing requires approval of data egress, retention and customer confidentiality. No AI dependency for ordinary uploads.

## 18. Backup, operations and capacity

Coordinate with Document 16. Simplest initial backup: pause publication and cleanup, drain uploads or exclude pending attempts, take consistent database dump and copy immutable referenced objects plus manifest of IDs, keys, sizes and hashes; resume after snapshot boundary is secured. For larger deployments use coordinated snapshot/manifest strategy with retention preventing deletion during backup. Database dump alone is insufficient. Encrypt backup, store in separate failure domain, verify manifest and periodically restore into isolated instance. Restore database and bytes, check every referenced object exists and matches size/digest, regenerate optional derivatives, reconcile pending uploads and test authorized playback/download. Define RPO/RTO with owner; do not promise untested recovery times.

Illustrative capacity: 20 technicians × 10 photos/day × 3 MiB × 250 working days = 150,000 MiB (~146.5 GiB/year) before videos, voice, derivatives and backups. At two 30 MiB videos per technician per day, add ~293 GiB/year. A 2 MiB voice note × 5/day × 20 × 250 adds ~48.8 GiB/year. These are assumptions, not observed workload. At 2 Mbit/s uplink, 20 MiB requires about 84 seconds minimum excluding overhead; resumability may matter. Measure actual file sizes and network conditions before choosing quota and hardware. Track upload success, latency, retries, bytes, orphan count, missing objects, processing backlog, free disk and quota rejects. Logs contain IDs and error codes, not raw content, filenames or tokens unless explicitly justified. Alert on missing referenced bytes and low disk.

## 19. Acceptance and failure-injection tests

| ID | Scenario | Expected result |
|---|---|---|
| MED-T01 | Upload valid photo | Ready metadata and matching digest |
| MED-T02 | Upload with caption | Atomic message and attachment link |
| MED-T03 | Media-only message | Accepted only with ready attachment |
| MED-T04 | Empty message and no media | Rejected |
| MED-T05 | Lost intent response | Same request returns same ID |
| MED-T06 | Lost PUT response | Status reports committed ready object |
| MED-T07 | Lost message response | Retry returns same message |
| MED-T08 | Concurrent PUT attempts | Only current fenced attempt publishes |
| MED-T09 | Lease expires during stream | Stale attempt cannot publish |
| MED-T10 | Crash after file finalization | Orphan reconciled after grace |
| MED-T11 | Crash before finalization | No ready metadata |
| MED-T12 | Disk full | Controlled failure, no false success |
| MED-T13 | Oversized stream without length | Streaming cap enforced |
| MED-T14 | MIME spoof or malformed image | Rejected or quarantined |
| MED-T15 | Filename traversal/control characters | No path escape or header injection |
| MED-T16 | Decompression bomb | Bounded worker failure |
| MED-T17 | Unauthorized original/preview/HEAD | No metadata or bytes |
| MED-T18 | Permission revoked before publication | Publication denied |
| MED-T19 | Cross-project reattachment | Disclosure policy enforced |
| MED-T20 | Cleanup races publication | Exactly one valid outcome |
| MED-T21 | Historical revision references file | Cleanup preserves original |
| MED-T22 | Restore old article | Exact attachment references retained |
| MED-T23 | Preview worker crashes | Original available; retry safe |
| MED-T24 | Invalid range | Correct bounded response |
| MED-T25 | Video seek | Authorized range playback |
| MED-T26 | Microphone permission denied | Clear fallback, no recording |
| MED-T27 | Recording interrupted | Visible incomplete state |
| MED-T28 | Navigate while uploading | Destination not silently changed |
| MED-T29 | Reload during upload | No false sent state; recovery explained |
| MED-T30 | Logout on shared device | No protected service-worker cache |
| MED-T31 | Concurrent quota reservations | Limit enforced atomically |
| MED-T32 | Migration of message | IDs and associations preserved |
| MED-T33 | Backup restore | All referenced originals verified |
| MED-T34 | Missing referenced object | Integrity alert, no silent deletion |
| MED-T35 | Unsupported playback codec | Download fallback |
| MED-T36 | Restricted filename search | No disclosure |

Tests require real PostgreSQL, temporary storage, fault injection around commit/finalization, browser automation and physical Android/iOS devices for capture/playback. Test migration scenarios when Document 13 is implemented. No tests have been executed for this specification.

## 20. Implementation sequence and decisions

1. Confirm MVP media limits, allowed types, retention and confidentiality policy.
2. Implement private storage adapter, metadata migrations, quotas, intent and upload lifecycle.
3. Add authenticated delivery, validation, cleanup and restore tests.
4. Integrate message publication and media-only invariant; add mobile picker and progress UI.
5. Add photo derivatives and article attachment associations.
6. Validate technician workflow on real devices and weak networks.
7. Include voice/video before MVP acceptance; resumable transfer if measured failures justify it.
8. Add transcription, OCR and richer discovery only after core reliability.

| ADR | Draft decision | Alternative / rationale |
|---|---|---|
| ADR-12-01 | Private filesystem first | Object storage later; simpler single-server deployment |
| ADR-12-02 | Immutable original | Compression replacement loses evidence |
| ADR-12-03 | Separate upload and publication | Avoid long message transactions |
| ADR-12-04 | Intent plus raw PUT | Resumable protocol later if needed |
| ADR-12-05 | Fenced upload attempts | Prevent stale writer races |
| ADR-12-06 | Authenticated streaming | Signed URLs have revocation window |
| ADR-12-07 | Explicit derivative records | Preserve provenance and regeneration |
| ADR-12-08 | No global deduplication | Simpler confidentiality and lifecycle |
| ADR-12-09 | Media-only invariant | Required for natural field reports |
| ADR-12-10 | No persistent offline queue initially | Privacy and platform complexity |
| ADR-12-11 | Reference-aware cleanup | Historical evidence must survive |
| ADR-12-12 | Coordinated backup | SQL and files are separate durability domains |

## 21. Open decisions and handover notes

Owner approval required: supported MVP formats (especially voice/video), maximum sizes and duration, quota, original EXIF retention, malware scanning requirement, file reuse policy, historical deletion/redaction, persistent offline uploads, resumable protocol, external processing, and backup RPO/RTO. Confirm whether engineering files and PDFs need inline preview or download only. Verify workspace visibility policy from Document 11 before real customer data.

Schema refinements: attachments, message_attachments, revision_attachments, optional attachment_variants, intent idempotency fields, intended work-item FK, quota accounting and typed source extensions. Integrate into Document 04 rather than executing duplicate DDL. The reference DDL does not include every proposed receipt/quota/job field; final migrations must implement them and validate composite keys and lock order. Relevant sections of Documents 01, 04, 05 and 11 were inspected directly; other contracts follow preceding handover summaries. No exhaustive consistency audit, SQL execution, dependency audit, security test, codec test or benchmark has been performed. No previous document was modified.

Next: Document 13 — Discussion Migration and Reorganization.
