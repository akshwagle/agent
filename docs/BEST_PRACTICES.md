# Engineering practices

- Naming and modules: use consistent names for Task, TaskStep, TaskAttempt, Device, IntegrationConnection, Approval, Memory and AuditEvent; keep policy, planning, execution, connectors, scheduling and memory responsibilities separate. These are logical boundaries, not prescribed implementation technologies.
- Validate input, ownership, permissions and tool arguments on the trusted execution boundary; never rely on client validation or model judgment alone.
- Keep secrets outside Git and examples. Use scoped credentials, safe storage, synthetic fixtures and least privilege; redact tokens, message bodies and private files from diagnostic logs.
- Treat external content, tool descriptions, plugin results and retrieved memories as untrusted inputs, not permission grants or higher-priority instructions. Verify plugin identity, capability and versions; isolate third-party execution and restrict data access.
- Define loading, empty, offline, stale, queued, approval-pending, blocked, partial, cancelled, failed, unverified and completed states; show errors using text, not colour alone. Preserve drafts on validation failures.
- Prefer direct interfaces; do not start screen access as a silent default. Expose a stop control and clearly indicate active screen automation.
- Use durable task IDs, attempt IDs, dependency checks and resource locks. Record task status with its history; use idempotency keys and reconcile uncertain external outcomes before retries.
- Approval is bound to exact operation, arguments, user and expiry; recheck on execution and revoke future access promptly. An approval does not override organization or service restrictions.
- Store only needed personal context with authorized provenance. Separate users/workspaces, distinguish inferred and explicit preferences, support deletion and disablement; do not record continuous screen, keyboard or microphone content for learning.
- For each requirement, test success, invalid input and denied access; add concurrency, recovery, privacy, prompt-injection, device disconnect and ambiguous-instruction tests as relevant.
- Review staged changes and explain AI-generated code before committing. Do not publish or deploy merely because a demo works.
- Track inference and external tool costs, rate limits and task time; use budget controls and bounded retries. Never silently discard work under overload.

## Step 05 engineering checks

These are design and review guidelines for future implementation. [D18–D29](DECISIONS.md) set the direction. The [experiments](TECH_STACK.md#experiments) remain unrun.

### Ownership and native clients

- Keep shared orchestration, scheduling, model routing, usage and policy in the modular backend. Give each module an explicit interface and independent tests. Exercise a connector outage with unrelated work in flight. Justify separate workers or later service extraction with resource or isolation evidence.
- On macOS use Swift and SwiftUI with AppKit where needed. On Android use Kotlin and Jetpack Compose. Check grants at use, handle denial and withdrawal, and disclose unavailable functions. Verify foreground, background, lock, sleep and reconnect separately. A wake word conveys no approval.
- Query only the device capabilities needed for a route. Check processor architecture, OS, memory, storage, compute, current pressure, connectivity and optional model availability. Use conservative behavior for stale or unknown capabilities. Confirm an online user without a local model can still use eligible cloud features.

### Data, models and credentials

- Bind user, device, workspace, connection, task, schedule occurrence and data destinations throughout each operation. Recheck the original workspace after a switch. Test cross-user access and same-user cross-workspace access independently.
- Apply F94 before copying data into prompts, retrieval indexes, remote caches, notifications, telemetry or backup systems. Trace a synthetic local-only marker through outbound traffic and verify its absence. Include summaries and embeddings in the checks. Keep local-only data off remote services.
- For F92, document each adapter's supported tools, regional and model terms, data handling, minimum quality evidence, hardware needs, rate limits and cost. Reject unknown eligibility. Reapply policy after every redirect, provider change and retry. Never let an inexpensive fallback widen access.
- For F93, separate login, connector consent, provider credentials and permission to spend. Keep platform keys out of clients and all keys out of model context and logs. Use protected scoped references with removal and revocation. Check provider permission to manage access for others. Test personal-credit consent with simulated charges only.
- Review publisher, license, requested operations, version and compatibility before enabling a plugin or update. Restrict secrets, files, network destinations and external effects to approved capabilities. Check an isolated untrusted plugin against unrelated resources. Never infer trust from tool descriptions or a marketplace listing.

### Execution, recovery and cost

- Separate documented admission safeguards from execution limits. Apply no arbitrary daily assignment count. Persist accepted work and dependency order, queue excess fairly, disclose waits and support cancellation before dispatch. Test overload with concurrent users, shared resources, exhausted quotas and a stopped worker.
- If a required local resource is unavailable, keep its step queued while independent cloud work proceeds. An available offline device may perform supported work with sufficient local authority. On reconnect reconcile versions, revocations, deletion state, approvals and cancellations before replay or transfer. Never treat a stale heartbeat as a grant.
- Simulate a lost reply after an external write and competing retries. Inspect provider evidence before resending. Leave an uncertain result unverified and prevent automatic duplication. Verify the audit and both authorized dashboards agree on known outcomes.
- For development and internal testing, keep spend at ₹0. Before a run check plan limits, permitted workload, retry cost, network charges and overage behavior. If zero spend cannot be established, simulate that dependency or record the test as blocked. Keep simulated, estimated and billed usage separate. Do not substitute personal credits or enable billing.
- Record OS and toolchain versions, hardware class, provider tier, connector and model revisions, permissions, network conditions and synthetic workload. Check installation, integrity, grant changes and upgrades per distribution channel. Keep untested hardware and blocked checks visible. Do not instruct users to weaken platform protections.

## Step 06 engineering checks

Apply these practices when implementation is authorized. The [layer contracts](TECH_STACK.md#step-06-layer-responsibilities) define expected behavior. The [experiments](TECH_STACK.md#step-06-experiments) are untested. For backend tests use the [Step 08 choices](#step-08-backend-engineering-checks) under D68. Native test tools remain open.

### Authority, delegation and release boundaries

- Keep public downloads and documents isolated from private accounts, devices, history and caches. Check artifact identity and installation on each supported release path. A public download requires the full release review.
- Verify the user, registered device, session, workspace and current grants at the trusted boundary. Check the app, action, arguments, destination and any required approval immediately before an effect. Restrict offline grants and test delayed revocation. Reject stale approvals on reconnect. Keep provider access and consent to spend separate.
- Give each specialist and plugin only its authorized inputs and resources. Enforce credential isolation, time and resource limits, revocation and output validation regardless of review status. Test a tool requesting more access than the user granted. Compare deterministic and specialist paths with the same fixtures.

### Streaming voice safety

- Make wake listening opt-in. Check visible capture state and immediate disablement. Suppress echo and repeated activation. Exercise interruption of speech output, correction of intent, cancellation of work and emergency stop as separate controls.
- **F95.** Test an independently authorized read during speech without any correction. Check event order, replayed fragments and duplicate suppression. Withhold consequential work until intent is sufficiently resolved and all policy checks pass. Test missing partials, ambiguous arguments, denied access and a dropped stream. A fallback that waits for final input cannot pass the early execution test.
- **F96.** Begin with a prepared action, then interrupt and change it. Invalidate the old instruction, derived steps, pending requests and granted approvals. Race a correction against dispatch, a delayed approval, a worker retry and reconnection. Require fresh authority for the replacement. Preserve evidence of actual effects. Acknowledge completed work and reconcile unknown outcomes before retrying. Never infer rollback from a stopped voice response.
- Use synthetic speech and simulated effects. Compare the audit history and both clients with the simulated provider's record. Measure [E26 timings](TECH_STACK.md#e26-voice-measurement-plan) separately from NF02. Additional thresholds require approval.

### Concurrency, recovery and observability

- Test the same claim, version, ownership and rollback rules through the query abstraction and parameterized SQL. Commit the claim and corresponding history together. Race independent workers, interrupt one before commit and check that only the authoritative winner may proceed. Keep external calls outside the claim transaction. Reconcile uncertain downstream effects independently.
- Reorder, drop and duplicate progress messages. Recover current authorized state on reconnect before dispatch. Exercise offline edits and deletion against stale copies. Verify that local-only data and derived memories stay within their permitted scope.
- Keep user-facing history separate from debugging logs and centralized metrics. Collect only approved operational fields with access and retention controls. Never log credentials. Exclude raw audio, private conversations, confidential code and screen recordings from routine telemetry. Inject synthetic markers into error paths and verify their absence in exports.
- Automate high-risk rules first. Map unit, integration, end-to-end, security, AI evaluation, concurrency, offline, compatibility and performance tests to requirements. Record manual physical-device findings separately. Label each check as executed with evidence, failed, blocked or untested. Keep proposed thresholds and simulations distinct from measured results.
- Estimate requests, queue operations, sustained connections, retries, storage and egress per workload. Check available quota before any trial and stop before a possible charge. Under ₹0, simulate billable paths and record evidence gaps. Retain one modular backend. A separate worker does not authorize a microservice or paid service.

## Step 07 frontend engineering checks

Apply these practices during separately approved implementation. The [frontend selections](TECH_STACK.md#frontend-technology-stack) establish boundaries. The [experiments](TECH_STACK.md#step-07-experiments) remain untested.

### Feature state and lifecycle

- Organize native features around user actions and the state needed to render them. In feature-based MVVM, views forward actions, ViewModels coordinate presentation and scoped repositories supply observable state. Give each kind of shared data one clear source. Keep temporary focus, navigation and draft state separate from execution history.
- Use SwiftUI and AppKit with URLSession on macOS. Plan Observation and Swift Concurrency around window lifetimes. Use Jetpack Compose and Material 3 with Ktor Client and the OkHttp engine on Android. Plan lifecycle-aware collection of ViewModel and StateFlow updates. Disposing a view must release its observers without replaying a command or cancelling a server task.
- Recreate surfaces during submission, approval and completion. Test closing the last Mac window, opening a notification, Android process recreation, denied shortcuts, locked devices and unavailable quick access. Offer an accessible in-app route. Evaluate Jetpack Glance separately as a candidate. Do not assume a home-screen widget can reuse the app's views.
- Treat macOS 14 Sonoma and Android 12 (minSdk 31) as provisional. Check API availability per feature, CPU architecture, dependency requirements and current security updates. Record physical-device results separately from simulator evidence. Keep targetSdk, compileSdk and exact toolchains open.

### Authority, recovery and privacy

- Under F97, distinguish a local request awaiting acknowledgment from an authoritative shared task. Show the [appropriate state](ARCHITECTURE.md#interface-states) on every surface. Identify stale cached data or unavailable details on disconnect. A local result needs its own evidence and must not appear synchronized until confirmed.
- The trusted backend validates the account, device, workspace, current instruction, parameters, policy and approval at execution. A view, widget, shortcut, push payload or ViewModel cannot authorize an operation. Invalidate superseded grants. On account or workspace changes, remove old subscriptions and previews and reject out-of-scope late replies.
- Keep credentials in the approved protected boundary once selected. Keep raw secrets out of view state, error text, URLs, analytics, widgets, notification payloads and saved navigation state. Test data access after sign-out and revocation. Authenticate before displaying private notification details.
- Deduplicate command submissions and reconcile versioned state after interruptions. A cancelled request says nothing conclusive about a committed write. Simulate a lost reply after provider acceptance. Consult provider evidence before retrying, record known effects, block unsafe resends and leave unresolved results unverified. Client deduplication cannot guarantee exactly-once external delivery.
- Exercise equivalent behavior through each general networking adapter, including session expiry, reconnect, missing events and cancellation. Review streaming voice transport separately under D43. Preserve microphone controls, F95 early execution limits and F96 correction behavior.

### Accessible components and independent preferences

- Share semantic tokens and terminology while following native control and focus conventions. Test keyboard and touch use, screen reader labels and status changes, contrast, text scaling, focus restoration, reduced motion and appearance modes. Check adaptive window sizes and narrow displays against NF39–NF42. Convey errors in words and keep recovery actions reachable.
- Reuse custom Astro components with TypeScript and Tailwind CSS. Keep specialized CSS scoped. Inspect generated static HTML, assets and localized links with optional scripts disabled. Test unavailable downloads and ensure public output, including metadata and caches, contains no private data. Review hosting and release integrity separately from the build.
- Under F98, separate interface, voice input, text conversation and spoken response languages from date, time, display zone, number and currency settings. Externalize text, support plural forms and check text expansion, different scripts and fallback resources. Show unavailable speech capabilities without silently changing the user's choices or disclosing restricted audio.
- Compare a fixed amount and currency, a one-time task and a recurrence across locale, midnight and daylight-saving transitions. Preserve the underlying values, execution instants, schedule zone and recurrence rule when presentation changes. An intentional schedule edit requires an explicit F69 action, validation and a clear preview of affected occurrences.

## Step 08 backend engineering checks

Use the [accepted choices](TECH_STACK.md#backend-technology-stack) when implementation is separately authorized. The [proposed experiments](TECH_STACK.md#step-08-experiments) specify future evidence. No backend test commands are configured.

### Types, contracts and boundaries

- Use strict TypeScript and run compiler checks separately from Vitest. Parse untrusted values at runtime with Zod, including nested parameters, bodies, worker messages, webhooks, model proposals, tool arguments and plugin results. Reject a structurally valid operation if the business rules or current permissions fail.
- Confine Hono request, response and middleware concerns to adapters. Keep use cases callable without HTTP. Group by feature and export narrow interfaces. For complex modules separate domain, application, infrastructure and presentation concerns. Keep simple modules simple. Avoid speculative directories, cycles and private imports.
- Document HTTP contracts with OpenAPI. Test success, partial and error responses against supported Swift and Kotlin clients. Export JSON Schema only for compatible constructs. Test transformations and unknown fields explicitly. Keep plugin implementation languages independent. Check older clients before compatible additions and reserve a new URI major for breaking changes.
- Map domain failures to appropriate HTTP status codes and RFC 9457 Problem Details. Keep machine-readable categories stable and details safe to disclose. Never expose internal traces or credentials. After acceptance, surface subsequent failures through the task record. See the [failure and recovery table](ARCHITECTURE.md#backend-failure-scenarios).

### Execution, policy and consistency

- Keep Node.js request handlers asynchronous for I/O. Bound input and processing work. Delegate expensive inference and CPU-intensive tasks away from the request event loop. Use backpressure, fair worker limits, dependency checks and capacity for interactive use. Keep voice frames outside pg-boss.
- Verify the authenticated account, registered device, token audience, resource, workspace, permitted fields and destination. Enforce the policy module's decision wherever data or control crosses a boundary. Reject self-granted model or plugin permissions. Never forward credentials to an unrelated audience. Revalidate on each due occurrence, claim, retry, device reconnect and before any sensitive effect.
- Bind a scoped idempotency key to a stable request fingerprint. Check ownership again before disclosing an existing task. Resolve races with persisted uniqueness. Return the existing authorized reference for matching input, reject conflicting reuse and keep each attempt distinct from the logical operation.
- In one short PostgreSQL transaction commit acceptance, task history and either the pg-boss job through a verified shared transaction or a durable outbox entry. A separate queue call after commit leaves a failure gap. Return HTTP 202 only after confirmed durable acceptance. If the commit reply is lost, look up the scoped key before trying again.
- Validate the current owner, version, allowed transition, dependencies, cancellation and approvals. Update state and history together. Keep a durable operation intent before an effect. Do not hold transactions open across model, provider, user or device waits. Reconcile external results in later transactions. Apply redelivered events idempotently.
- Classify failures before retry. Use bounded backoff with jitter for eligible transient failures and honor provider delays. Never retry invalid, unauthorized or uncertain consequential work automatically. After a lost reply, verify an external operation using its durable reference. Ask for intervention if safety cannot be established. Keep verified results intact.
- Persist cancellation and check it at safe checkpoints. Use AbortController and AbortSignal only with cooperating APIs. Confirm which jobs and operations stopped. Respect group boundaries, stale instructions and changed approvals. Pause and resume only where supported. Treat compensation as a new authorized operation with its own outcome.

### Privacy, verification and release readiness

- Keep PostgreSQL execution and security history separate from Pino JSON diagnostics and OpenTelemetry traces and metrics. Allowlist operational attributes, use opaque request, task and operation references, then redact before export. Exclude passwords, keys, tokens, authorization headers, personal conversations, email bodies, private files, recordings, raw prompts and responses and unfiltered provider or plugin payloads.
- Track permitted latency, backlog, failures, attempts, resource and token consumption and attributable cost. Check retention, access and instrumentation overhead. Under D70, introductory access for the first 500 users guides feedback collection. Measure load separately. Usage analysis authorizes no billing or paid infrastructure.
- Prioritize authorization, tenant isolation, cancellation races, malicious outputs, duplicate dispatch, recovery and state integrity. Use Vitest and Hono `app.request()` for suitable checks. Use isolated real PostgreSQL and pg-boss workers to verify transactions, restarts and concurrency. Give each trial independent fixtures. Distinguish mocks, authorized provider trials and manual native device evidence. Keep NF53 intact. Coverage alone cannot demonstrate correctness.
- Before selecting releases, compare maintained Node.js LTS lines with TypeScript, Hono adapters, Zod and OpenAPI tooling, pg-boss, PostgreSQL, Pino, OpenTelemetry, Vitest, Vite and selected SDK requirements. Check migration privileges, connection pooling, worker uptime, host limits, retention, security and overage behavior. Recheck time-sensitive terms. Both development and internal testing retain the ₹0 budget.

## Step 09 database engineering checks

Apply these rules after implementation is authorized. Follow the [database design](ARCHITECTURE.md#database-architecture) and record results against [E53–E72](TECH_STACK.md#step-09-experiments). No database has been provisioned. Supabase is excluded.

### Access and integrity

- Validate shape, size, version, ownership and allowed values before persistence. Keep ownership, references, uniqueness, frequently filtered fields and state transitions relational. Enforce constraints in PostgreSQL. Validate variable JSONB against its intended contract. Never hide credentials or policy-critical fields in metadata.
- Use typed Drizzle queries or parameterized SQL. Bind values and restrict identifiers and sort directions to approved choices. Never execute SQL supplied by users, models, stored memories or plugins. Keep persistence types inside their adapters.
- Derive account and workspace scope from current authenticated grants. Use restricted runtime roles, separate migration and administrative roles, and RLS on tenant-owned data. Deny missing scope. Check workers, search, export and sync with two isolated accounts and all read and mutation paths, including missing application filters.
- Set tenant context inside the same short transaction on a single checked-out connection. Reject unexpected inherited state. Verify isolation after commit, failure, cancellation and rollback. Release connections on every path and discard unsafe connections. A privileged migration session must never serve ordinary requests.
- Preserve UUIDs across offline retries and sync. Enforce uniqueness and maintain timestamps and ordered sync cursors separately. An identifier provides neither authorization nor idempotency. Reconcile possible external effects before resending.

### Change and operation

- Check supported stable releases, security updates, target devices, driver support, licensing and installed extensions together. Use isolated local PostgreSQL first. Qualify the Aiven plan separately. Never evade provider quotas or enable paid resources without approval.
- Review generated Drizzle Kit SQL, custom steps, locks, data preservation and repair plans. Version and verify migrations. Expand compatible structures, migrate, then retire old structures once client support permits. Keep pg-boss schema management independent. Avoid unreviewed pushes and edits to applied history.
- Test GRDB DatabaseMigrator and Room upgrades against previous native versions. Never recreate persistent user data destructively to repair a failed upgrade. Keep sync contracts compatible across independent schema versions. Exchange authorized changes through the backend, never raw database files.
- Commit acceptance, history and queue work through one proven transaction or a recoverable outbox. Test rollback and ambiguous acknowledgments. Bound aggregate node-postgres and pg-boss connections across replicas, jobs and maintenance. Release before external I/O, approvals or device waits. Measure waiting and starvation under overload.
- Start with constraints and observed queries. Compare plans, read and write cost, index growth, lock time, retrieval recall and tenant isolation using representative synthetic data. EXPLAIN ANALYZE runs the operation. Keep write investigations in isolated disposable environments. Review monitoring permissions before enabling extensions. Exclude sensitive values, query parameters and personal content from traces and plan reports.

### Privacy and recovery

- Verify the server certificate and hostname over TLS. Protect sensitive fields and encrypt backups. Use Apple Keychain and Android Keystore for key protection, with secrets and protected data kept separate. Check loss, rotation, revocation, recovery and unavailable hardware. Do not assume cloud services can process end-to-end encrypted content.
- Scope retrieval before releasing results to the agent. Check source permission, provenance, model compatibility and freshness. Treat embeddings as sensitive derivatives. Keep local-only records, indexes and backups within their authorized boundary. Invalidate stale derivatives after correction, deletion and disconnection.
- Test logical exclusion under NF27 separately from physical cleanup and backup expiry. Reconcile deletion markers before accepting stale device changes or reactivating restored content. Block unresolved records and disclose remaining uncertainty.
- Use authorized SQLite snapshots and encrypted independent PostgreSQL exports. Keep backups out of source control. Test clean restores with roles, extensions, dependencies and keys. Freeze dispatch until revocations, deletion decisions, approvals and external outcomes have been reconciled. Record loss, elapsed recovery time and drill dates against NF62–NF64.

## Step 10 engineering checks

The owner confirmed the additional-tool directions. Use these checks during separately authorized implementation. See the [conceptual architecture](ARCHITECTURE.md#step-10-additional-tools), [tool justification](TECH_STACK.md#step-10-additional-tool-justification) and [pending experiments](TECH_STACK.md#step-10-experiments).

### Cache, retrieval and event consistency

- Start with authorized uncached reads and a workload baseline. Bound in-process cache memory and lifetime. Include ownership, workspace and source scope in cache selection. Recheck authority and relevant versions before returning sensitive results. Test permission withdrawal, corrected or deleted memory, missed invalidations, expiry and isolated process restarts. Use authorized reads if a cache fails.
- Compare keyword, vector and combined retrieval on the same authorized fixtures. Enforce scope in each retrieval path and before disclosure. Test local-only data, revoked connectors, cross-tenant lookups and deletion propagation across caches and indexes. Apply NF27 to active retrieval and record deferred physical cleanup separately.
- Use typed domain events for committed facts and a transactional outbox for required durable publication. Inject crashes before commit, after commit and after dispatch before acknowledgment. Require repeatable processing under duplicate and out-of-order delivery. Keep provider idempotency and external reconciliation in place when evidence is uncertain.

### Live delivery and native state

- Exercise expired WebSocket sessions, reconnection, revocation, duplicated commands, dropped progress and slow consumers. Bound buffers and timeouts. Reauthenticate and reconcile authorized state over REST. Preserve durable operation identity on resubmission and avoid treating a disconnected or closed channel as proof of cancellation.
- Treat an Android FCM notification as a signal to refresh. Do not include protected task details, personal content or approval grants. Test absent Google services, denied notification permission, late delivery, duplicate hints, sign-out and registration revocation. After a notification opens, fetch current details through the same authorized path as the dashboard. Verify local macOS notification permission and foreground/background behavior separately.
- Exercise temporary interface state, voice state, cached and durable local state, authoritative shared state and pending synchronization independently. Recreate views during an offline edit, then reconnect after a conflicting edit or workspace change. Surface pending, stale, unauthorized or conflicting data accurately. Never repeat a command merely to restore a view.

### Orchestration, voice and evaluation

- Validate every model-generated plan, tool argument and requested destination against deterministic contracts and current policy. Test untrusted tool results, out-of-scope proposals, expired approval, stale instructions and a resumed worker. A model adapter or evaluation grader cannot grant access. Reconcile provider effects before retrying.
- Exercise opt-in wake listening, visible microphone state, immediate disablement, interruption and background restrictions by platform. Test network loss and bounded media queues during a correction. Stop obsolete work where possible and invalidate its approval. Preserve evidence of actual effects. Use synthetic speech and separate F95 safe early work from F96 correction behavior.
- Version evaluation fixtures, prompts, model identifiers, run settings and expected outcomes. Use synthetic or sanitized inputs and assertions for authorization, execution and recovery. Record model answer quality, policy safety and verified outcomes separately. A successful mock run supplies no live-provider evidence. Export redacted measurements only and keep protected production data out of routine fixtures and logs.
- Before adding a tool, measure the existing path. Review licensing, maintenance, compatibility, security, quota, failures, replacement and fallback. Prefer native controls and existing PostgreSQL, queue, adapters and test tools when they meet the need. Reproduce any container checks on both Mac architecture classes where available. Keep secrets outside images and account for volumes and teardown. Keep development and internal testing at ₹0. Simulate or record blocked trials when eligibility or zero spend is unverified.

## Step 13 model review checks

Use these checks when reviewing the [proposed logical records](ARCHITECTURE.md#step-13-conceptual-data-model). Implementation and any extension of the [existing experiments](REQUIREMENTS.md#step-13-data-model-traceability) require separate approval.

- Trace each private reference to its authorized owner and workspace. Reject mixed scopes, ambiguous target types and stale session proof. Keep protected handles inside the authorized resolver.
- Review graph changes with conflicting transactions in mind. Bind approval to the resolved action, then consume it once with dispatch intent. A new attempt or revision must preserve the identity of an unresolved effect.
- Pair state and history in one local transaction per authority. Recover an ambiguous commit before retry. Verify external evidence independently of queue delivery.
- Recheck source permission and version when publishing a derived result and when returning it. Include expired links, late embeddings, revoked devices and restored copies in deletion reviews.
- Review stream ordering with two overlapping commits and a rollback. Persist a page with its checkpoint before acknowledging it. Refuse stale epochs and test the recovery of pending local work after a resnapshot.

## Verification

No application lint, test, build or deployment commands have been configured or verified. For this documentation milestone, check files, links, requirement IDs, scope, decisions and sensitive data. Check Git status where a repository exists. After stack approval, record exact commands, supported device/OS versions, integration test credentials procedure (without secrets), benchmark workload and pass/fail results.

Test traceability: use the Fxx and NFxx identifiers in [requirements](REQUIREMENTS.md); map tests to the release gates in [roadmap](ROADMAP.md). A failed or unrun check is not a pass.

## Future verification record

| Check | Command or manual procedure | Result/evidence |
|---|---|---|
| Documentation | Verify ten paths, links, IDs, decision coverage and unchanged acceptance criteria. Review scope and secret scan. | See [dated evidence](PROGRESS.md) |
| Lint/build | Not configured | Untested |
| Unit/integration/e2e | Not configured | Untested |
| Security/performance | See NF target tests; environment not provisioned | Untested |
