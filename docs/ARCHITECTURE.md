# Architecture and data

[Personalized task execution](#personalized-task-execution) follows the existing components through an order and a meeting update.

[Competitive architecture mapping](#competitive-architecture-mapping) connects the research to existing diagrams and authority boundaries.

**Step 14.** **Completed — Documentation approved by project owner. Implementation and verification experiments remain pending.** Follow [Mira’s Android journey](#step-14-complete-user-journey) through [twelve stages](#twelve-user-facing-stages) and [fourteen recovery paths](#fourteen-recovery-paths). These examples describe expected behavior only.

**Step 13.** **Completed — Documentation approved by project owner. Implementation and verification experiments remain pending.** Jump to the [entity inventory and diagrams](#step-13-conceptual-data-model), [device records](#native-storage-and-reconciliation), [transaction boundaries](#atomic-changes-and-recovery), [worked example](#worked-records-for-slack-and-google-calendar), [privacy and recovery](#retention-revocation-and-recovery) or [candidate indexes](#query-and-index-candidates).

**Step 12.** **Completed — Documentation approved by project owner. Implementation and verification experiments remain pending.** This conceptual map uses the approved hybrid local/cloud architecture and keeps the existing technology decisions, task state machine and data-authority rules. The diagrams describe responsibilities and proposed flows. Exact endpoint contracts, physical schemas, versions and deployment placements remain open. See [official architecture evidence](TECH_STACK.md#step-12-official-architecture-evidence) and [existing verification coverage](#architecture-verification-coverage).

[D18–D29 and D30–D43](DECISIONS.md) confirm the architectural directions. The diagrams illustrate these boundaries. D44–D54 refine the [frontend architecture](#frontend-architecture) and [technology choices](TECH_STACK.md#frontend-technology-stack). See the [layer responsibilities](TECH_STACK.md#step-06-layer-responsibilities), [Step 06 experiments](TECH_STACK.md#step-06-experiments) and [Step 07 experiments](TECH_STACK.md#step-07-experiments).

D55–D69 select the [backend architecture](#backend-architecture) and [backend technologies](TECH_STACK.md#backend-technology-stack). D70 clarifies introductory access and future subscriptions. Detailed module interfaces, endpoint names, schemas, conflict algorithms and deployment topology remain proposals. No runtime has been implemented or tested. The [Step 08 evidence](TECH_STACK.md#step-08-evidence) and [planned experiments](TECH_STACK.md#step-08-experiments) distinguish documented capabilities from unverified project behavior.

The owner formally approved D71–D83 and the Step 09 [database architecture documentation](#database-architecture). The [selected technologies](TECH_STACK.md#database-technology-stack) and [official evidence](TECH_STACK.md#step-09-evidence) inform the design. All [database experiments](TECH_STACK.md#step-09-experiments) remain untested.

The owner formally approved D84–D95 and the [Step 10 documentation](#step-10-additional-tools). The [tool justification](TECH_STACK.md#step-10-additional-tool-justification) explains the implementation boundaries and the [proposed verification](TECH_STACK.md#step-10-experiments) remains pending.

## User journey

Plan the public website (D30) for product information, macOS and Android downloads, installation instructions, release notes, documentation, privacy and legal information. Keep private agent sessions, account and device controls, tasks and memory in the native clients initially. Give the website no access to private agent records. Public downloads remain subject to [release gates](ROADMAP.md).

A signed-in user gives a voice or text command on either device. One personal agent plans the work. Trusted policy limits each step, independent operations can overlap, and both clients receive authorized progress and verified results.

Example: “Check Slack for confirmed meetings and add them to my Calendar, and summarize my project report on my Mac.” Use allowed Slack and Calendar data, detect duplicates/conflicts, ask for approval if required, and verify the created event. Independently summarize an authorized local report if the Mac is awake. If the Mac is unavailable, queue only the local step. Result and audit history remain visible.

## Logical components

```mermaid
flowchart LR
  User["User"] -->|Product information and installation| Web["Public Astro website"]
  User -->|Authorized commands and results| Mac["Native macOS application"]
  User -->|Authorized commands and results| Android["Native Android application"]
  Mac <-->|Local state and permitted pending work| MacStore[("GRDB and SQLite on macOS")]
  Android <-->|Local state and permitted pending work| AndroidStore[("Room and SQLite on Android")]
  Mac <-->|Authenticated REST and live WebSocket| API["Shared Node.js and Hono backend"]
  Android <-->|Authenticated REST and live WebSocket| API
  API <-->|Scoped records and durable jobs| DB[("Shared PostgreSQL and pg-boss job state")]
  API <-->|Authorized context and model outputs| Models["Eligible external model services"]
  API <-->|Scoped calls and provider evidence| Providers["Authorized MCP and application providers"]
  API -->|Minimal Android notification hint| FCM["FCM for compatible Android devices"]
  FCM -->|Delivery hint| Android
```

The Android client uses Kotlin and Jetpack Compose. The macOS client uses Swift and SwiftUI with AppKit where needed. Both share orchestration, model selection policy, scheduling and cloud integrations. Each client enforces local permissions and can handle eligible offline work, including native actions and explicitly authorized graphical fallback.

The model proposes an action. Trusted code checks the account, device, workspace, operation, arguments, data destination, approval, budget and current capabilities before any disclosure or effect. Neither a model response nor an integration listing conveys authority. Treat retrieved content, memories and tool definitions as untrusted input.

### Logical responsibility map

These responsibilities refine the existing component map. Apply D59’s selective Clean Architecture and ports and adapters around complex policy and execution. Keep domain services independent of HTTP, queue and storage libraries. A row represents a responsibility, so several rows may share a feature module or process.

| Layer or owner | Logical responsibilities | Boundary |
|---|---|---|
| Public Astro website | Serve product information, downloads, documentation, release notes and required public information. Use TypeScript and Tailwind CSS as selected. | Serves public artifacts separately. Native commands connect to the shared backend directly. Any future account surface needs a separately approved scope and a trusted application API. |
| Native macOS presentation and execution | Swift, SwiftUI and AppKit presentation, feature-based MVVM and unidirectional state. Use AVAudioEngine for authorized audio and GRDB with SQLite for device state. Run supported native operations and local inference where eligible. | Local authorization, OS capability and privacy govern native actions and optional local integrations. Keep local-only content and its derivatives on the device. |
| Native Android presentation and execution | Kotlin, Jetpack Compose, Material 3, feature-scoped ViewModels and StateFlow. Use Ktor and OkHttp, AudioRecord, Room and SQLite. Support eligible local work and FCM delivery hints. | Keep ephemeral UI state separate from durable local pending work and authoritative cloud status. FCM delivery triggers an authorized refresh where available. |
| API transport | Own versioned REST with OpenAPI contracts, Hono routing and authenticated WebSocket delivery. Use Zod at input edges and safe HTTP failure mappings. | Parse, authenticate, validate and call application services. Business rules remain independent of Hono and apply even when work enters through schedules or workers. |
| Identity, device and trusted policy | Authenticate user and device, manage account, registrations, revocable sessions and workspace authority. Check consent, risks, quotas and object/field permissions. Bind approvals to the intended operation and revision. | Credentials distinguish people, device sessions and providers. Authentication and syntactic validation are separate from use-case authorization. Enforce decisions at each use boundary. |
| Admission and execution domain | Validate durable submissions, guard task and attempt transitions, persist initial history and dispatch intent, schedule eligible work, and recover claims and provider effects. Executors run authorized cloud or native work. | Shared task authority belongs to the committed application records. pg-boss owns job delivery. Each worker attempt revalidates policy, revision, cancellation and prior effects. |
| Agent and routing domain | Coordinate one personal agent, plan dependent steps, select eligible models and executors, deliver scoped context and interpret results. | A model proposes a plan. Trusted orchestration runs deterministic validation, policy and dispatch checks. Routing filters privacy and resources before considering speed or cost. |
| Integration and memory services | Discover compatible capabilities, manage consented connections and scoped credentials, and retrieve relevant authorized memory. | Use validated metadata and bounded call adapters. Provider records remain authoritative remotely. Memory remains subject to source grants, user correction, deletion and placement. |
| Synchronization, notifications and history | Reconcile permitted versions, disseminate scoped status, preserve auditable task and effect history and send minimal notification hints. | REST reads committed authorized state. Live updates and push delivery are recoverable signals. A disconnect or notification cannot certify an effect. |
| Persistence and infrastructure adapters | Use Drizzle ORM, Drizzle Kit and node-postgres for planned PostgreSQL storage, reviewed migrations and restricted roles with RLS. Use selective JSONB, full-text search, pgvector and pg-boss within their approved roles. | Keep repository contracts separate from domain policy. Apply tenant scope in queries and transactions. Pino and OpenTelemetry receive redacted diagnostics; user history and provider evidence have separate access and retention. |

See [D22–D24, D30–D42, D55–D69, D71–D83 and D84–D95](DECISIONS.md) and the [approved native and backend technology directions](TECH_STACK.md#backend-technology-stack). Deployment choices and verification remain pending.

### Authority and delegation

- **User and device identity (D34).** A unified account registers each device with its own identity, credentials, permissions and revocable sessions. Validate both identities for connected operations. Restrict offline work to established local authority. Biometric verification is an option to evaluate. D22 separately governs model provider credentials.
- **Risk and consent (D35).** Apply app, device, workspace and action rules together with organization and platform restrictions. Allow preauthorized low-risk operations within scope. Pause sensitive work for the required exact approval and reject prohibited operations even after approval. Manual, Balanced, Autonomous and Custom are possible interface labels only.
- **Coordination (D36).** One personal agent coordinates each workflow and preserves its conversation and workspace context. Prefer deterministic operations and ordinary workers where sufficient. Activate specialists only when useful, delegate the minimum authorized context and verify their proposed results. Model routing decides which eligible model can help. Delegation cannot expand permissions.
- **Plugin trust (D37).** Proposed catalog labels include first-party, reviewed third-party, user-authorized external, custom developer and blocked. Review status never grants authority or guarantees safety. Enforce isolated credentials, scoped operations, resource limits and revocation for every plugin. Reject blocked integrations.

### Three routing decisions

| Decision | Required checks | If no route qualifies |
|---|---|---|
| Data placement · F28, F94 | Check the source grant, workspace, allowed destinations and user policy before copying, summarizing remotely, indexing, logging or synchronizing. | Keep restricted information local. Show what is unavailable without exposing the contents. |
| Inference · F92–F93 | First filter by privacy, permissions, provider terms, required tools and minimum quality. Then consider complexity, hardware, latency, availability, rate limits and cost. | Recheck every fallback. Queue temporary shortages or explain a policy block. Never forward restricted inputs or switch to paid personal credits without consent. |
| Execution · F31, F55–F65 | Check resource location, dependencies, conflicts, approval and live device state. Prefer authorized MCP, API or native operations, then supported automation. GUI access needs specific permission, user interruption and conflict detection. | Queue unavailable resources. Block denied operations. Report partial capabilities and completed independent steps. |

For example, a cloud worker may read an authorized calendar while the Mac processes a local-only report. Reading that report locally grants no right to send the text, derived summary or search index to a model provider or a second device. Share only permitted status and results.

### Availability and offline behavior

| Situation | Expected behavior |
|---|---|
| Mac asleep, off, disconnected or missing a required local resource | Continue eligible cloud steps independently when the cloud can reach the service and holds valid authorization. Keep affected local steps visibly queued until the resource returns or the user cancels. Do not promise a remote wake. |
| Device available without internet | Use supported local operations and optional local inference only where authority can be established. Record pending work locally. Queue steps needing missing cloud services and label reduced functionality. |
| Device lacks a model, permission or sufficient resources | Distinguish unsupported operations from temporary shortage. Keep compatible online features available without a local model. Never upload local-only content to compensate. |
| Reconnect or simultaneous edits | Reconcile changes by workspace and task identity. Refresh revocations, cancellations, deletion state, approval expiry, budgets and prerequisites before dispatch or synchronization. Retain evidence of completed effects. Surface unresolved conflicts. |

Capability checks cover CPU architecture, CPU/GPU support, RAM, storage, OS, connectivity, current resource pressure, compatible models and grants. Prefer local evaluation and disclose only authorized capabilities. Include Intel, Apple Silicon and varied Android devices in [E12](TECH_STACK.md#experiments). Actual coverage is unknown.

Offline authorization lifetime, emergency-stop propagation, deletion confirmation for disconnected copies and conflict resolution remain open. Preserve NF22 and NF27. Enforce known revocations immediately at connected boundaries. A disconnected device may lack the latest decision. Defer work if required authority cannot be verified and never claim a disconnected device has applied a change without evidence.

### Communication boundaries

Connected paths use verified encrypted transport where the data requires it. A permitted action carries only the minimum scope and data required by the destination. This table describes logical contracts. Endpoint spellings, wire formats, dependency versions and executor placement remain open.

| Source → destination and direction | Mechanism and transferred data | Authentication, authorization and authoritative state | Recovery and privacy boundary |
|---|---|---|---|
| Native client ↔ backend | Versioned REST for command drafts, stable submission identities, approved scope, cancellation, preferences and task/history snapshots | Backend authenticates account and registered device, derives owner and workspace from trusted context, validates shape and checks object permission. Committed application records govern accepted cloud tasks. | Retry the same eligible submission by its identity after ambiguous acknowledgment. Recover state by authorized REST read after reconnect. Return only permitted records and fields. |
| Backend ↔ registered device | Authenticated WebSockets for scoped live commands, task progress, state version hints, prompts for approval and eligible device dispatch signals | Authenticate the session and authorize subscriptions and operations at use. Domain and repository state govern membership, approval and task status. A device proves only its authenticated local evidence. | Reauthenticate, recover a current snapshot with REST and ignore duplicate/stale hints. Treat old dispatch messages as references, then check current task revision and grant. |
| Microphone → native audio session ↔ eligible local speech engine | AVAudioEngine or AudioRecord capture, transient frames, transcript or equivalent inference events and permitted audio playback | Native application enforces microphone permission, visible session state, data placement and current consent. Its confirmed capture/stop state is device-local. Speech and wake events carry no authority. | Stop or downgrade to a permitted local/text path when consent, device support or resources disappear. Avoid continuous ambient upload and persist audio or transcripts only under applicable policy. |
| Native audio session ↔ backend media adapter ↔ eligible external voice service | WebSocket-first remote session for authorized media frames and streamed speech events. Workload-specific control and media are logically distinct. | Recheck user/device, route scope and data transfers. Backend task authority and provider audio events are separate. Native and backend policy restrict retention and identifiers. | Bound queues, stop/expire interrupted sessions, use authorized REST for task-state recovery and qualify optional WebRTC separately. Never blindly replay voice frames or resulting actions. |
| Backend application services ↔ PostgreSQL | Parameterized SQL through Drizzle/node-postgres and reviewed migrations; scoped account, task, history, memory and synchronization records | Shared backend repositories carry least-privilege roles and transaction-scoped tenant context, with RLS as a secondary control. PostgreSQL commits are authoritative for shared application state. Native clients, the website and plugins have no SQL route. | Roll back incomplete changes; read committed state after uncertain outcomes. Recover and check grants and prior effects before dispatch. Keep restricted content and credential material out of caches and diagnostics. |
| Backend admission, scheduler or outbox relay → pg-boss → workers | Durable job and operation references, ready/claim events, timing and delivery status in PostgreSQL | Adapter and worker roles have scoped access. The framework-independent queue adapter owns delivery operations. Workers recheck dependencies, current policy, approval, quota, revision and cancellation from authoritative application records. | Reconcile missing or repeated deliveries against committed intent. Safe job retry uses stable operation identity. An active or completed job alone proves no external effect. |
| Native feature repositories ↔ local SQLite | GRDB or Room reads/writes for permitted caches, local-only content, local evidence and pending changes | Native permissions, local credential protection and data-placement rules govern access. Device-local records are authoritative for local-only content, not for cloud-accepted state. | Reconcile eligible changes after reconnect under record-specific rules and current grants. Do not overwrite permissions or resurrect deleted content. |
| Model router ↔ eligible model adapter/service | In-process eligible local inference or protected remote requests for minimized prompts, tool descriptors, responses and usage | Router checks model capabilities, data location, user choices, available platform access or optional BYOK, and cost. Adapter resolves only the intended provider credential. Tool outputs remain proposals. | Route only to another eligible endpoint after a fresh policy check, otherwise pause or surface the limitation. Never disclose local-only material to make a remote model available. |
| Trusted MCP host/client ↔ compatible local MCP server | Compatible local transport such as stdio for capability negotiation, arguments, results and progress, in the eligible execution environment | Trusted host controls the per-server client and OS containment. Verify consent, connector scope, capability and version; local process access does not confer authorization. | Invalidate stale connection/metadata after restart or revocation. Retry only a demonstrated safe operation or reconcile an external effect first. Keep process and filesystem access scoped. |
| Trusted MCP host/client ↔ compatible remote MCP server | Compatible authenticated remote transport such as Streamable HTTP for tool metadata, scoped arguments and untrusted results | Bind credentials to intended resource/audience and connector. The host rechecks user consent, destination and action scope. Confirm provider-backed records at their source. | Reauthorize expired or revoked grants. Do not pass user backend tokens through to another service. Reconcile uncertain effect status at the provider before any retry. |
| Trusted integration adapter ↔ official application API | Provider-specific authenticated calls for eligible scoped reads and writes, receipts and verification lookups | Adapter resolves provider-specific credentials for the approved user, resource and action. Slack and Calendar are representative examples. Their underlying records remain authoritative at their provider. | Inspect provider evidence and exact-operation correlation after an unknown result. Pause unsafe repeats. Do not copy unrelated channels, projects or metadata. |
| Backend notification delivery → FCM → eligible Android app | Minimal notification hint or opaque authorized reference. The app may request state after delivery. | Backend selects authorized recipient and valid registration. Delivery provider has no task authority and conveys no executable grant. | Missing, delayed or duplicated hints leave backend task authority intact. Reconnect and read via REST. Exclude protected task data and credentials from payloads and lock-screen content. |
| Native app → native notification surface | Platform notification for eligible local events or previously authorized visible status | Application and native OS permission govern display scope. Notification content is never proof of execution, authorization or current state. | Read local or backend authority when opening. Respect user settings and avoid exposing protected content in previews. |
| User/browser → public website | Public content and distribution links with a verification-eligible signed release path | Public artifacts are owned by the website distribution path. The site has no private task, memory, token or database access. | A website outage affects discovery or downloads, with no effect on existing native command authority. Do not infer a new hosting provider or a public-launch commitment. |

## Cross-device execution and offline behavior

**Illustrative command.** “Check the uncommitted changes in my MacBook project and summarize them.” Android submits the request, and only the authorized Mac can observe that uncommitted working tree. A remote repository can answer a distinct question about committed changes. The router may offer that as a separately scoped request and must disclose the difference. Changing executors requires equivalent authorized access to the requested resource and the same result semantics.

```mermaid
%%{init: {"sequence":{"wrap":true,"actorMargin":32,"width":132}}}%%
sequenceDiagram
  autonumber
  participant A as Android app
  participant B as Backend admission and task services
  participant P as PostgreSQL scoped task and history
  participant W as Device router and worker
  participant M as Registered Mac and local policy
  participant L as Authorized local working tree
  A->>B: Submit scoped command, user and device proofs and stable ID
  B->>B: Authenticate actor and device, validate scope and admission
  B->>P: Commit task, initial history and durable dispatch intent
  P-->>B: Commit confirmed
  B-->>A: Illustrative HTTP 202, task reference only
  W->>P: Recover delivery and check current task, scope and available executor
  alt Mac unavailable or availability uncertain
    W->>P: Persist waiting reason for required Mac
    B-->>A: Authorized update, waiting for Mac
  end
  M->>B: Reconnect and authenticate, report current capabilities
  W->>P: Revalidate task revision, scope, grants and cancellation before claim
  alt Mac eligible and current authorization valid
    B->>M: Scoped current attempt and permitted project reference
    M->>M: Recheck local permissions, current revision and permitted result destinations
    alt Native access still valid and local resource reachable
      M->>L: Read uncommitted changes in selected project
      L-->>M: Local observations and source context
      M-->>B: Attempt evidence and only permitted status or summary
      B->>P: Verify current attempt and persist outcome with history
      B-->>A: Scoped progress or refresh hint
    else Local access revoked or resource unavailable
      M-->>B: Narrow failure or waiting reason, without reading the project
      B->>P: Record blocked or waiting status and history
    end
  else Mac still unavailable, capability missing or grant denied
    W->>P: Keep waiting or record blocked status and reason
  end
  A->>B: Authenticate and request current task over REST
  B->>P: Read authorized task and verified evidence
  B-->>A: Latest permitted state and result or unavailability reason
```

1. **Admission and waiting.** Android retains the submission identity in its scoped repository. If Android itself has no network, show the command as locally pending until it can reach the backend. With connectivity, the backend authenticates the sending user and device, checks workspace, input, requested operation and resource policy, and commits the accepted task and dispatch intent before acknowledging. A missing or stale Mac heartbeat is grounds to wait, not evidence of permission or a claim that the computer is off. Queue the accepted Mac step with the actual reason and let unrelated eligible work proceed.
2. **Route and claim.** Evaluate the required capability, registered executor and real resource reachability, OS and hardware, internet needs, current grants and allowed destinations. Use an equivalent cloud route only if it can observe the same authorized input and deliver the same result. This example cannot be satisfied from a remote checkout. Sleeping, powered-off and closed-lid behavior depends on device state, power and OS support, so elapsed time or a notification is insufficient proof of execution readiness.
3. **Dispatch and read.** On reconnect reauthenticate the Mac, verify its current capability and project scope, check grants, approval where applicable, task revision and cancellation, and claim the eligible attempt. Send only the authorized operation and necessary references. Recheck native file access and user-configured restrictions immediately before the local read. Use local summarization only if an eligible model or deterministic route is available. Any off-device processing needs its own destination authorization. If a relevant grant was revoked or the device reports resource loss, stop or defer the affected work and expose the reason rather than trying a broader route.
4. **Evidence and recovery.** Verify that the reported observation came from the authorized working tree and current attempt. Date or qualify observations that may now be stale. The Mac retains restricted diffs and derivatives on device. Android receives a summary only when transfer is permitted, otherwise it receives the permitted status and reason for restricted access. The backend records verified outcomes alongside state and history. If delivery is lost, recover through authenticated REST without resubmitting the task. If a claim or completion acknowledgment is lost, reconcile previously recorded evidence and ownership before any safe reattempt. A dispatch or a completed delivery marker alone cannot verify a read or a summary.

### Adaptive offline rules

| Connectivity or authority | Allowed behavior | Reconnect and user-visible boundary |
|---|---|---|
| A capable device lacks internet, but has locally verifiable authority | Run only currently authorized operations on reachable local resources. Save eligible pending edits or requests locally under their scope and privacy policy. | Show local results and distinguish unsynchronized work from cloud acceptance. Show the last confirmed shared state as stale. |
| An operation requires a disconnected device or a missing cloud dependency | Keep an accepted step waiting for that executor or dependency. Keep a request saved only on a device locally pending. Distinguish a temporary shortage from unsupported capability or denied permission. | Reauthenticate and check grants, deletion state, current task version, dependencies, cancellation and resource limits before resuming. Display waiting, blocked or unavailable when conditions still do not qualify. |
| Simultaneous changes, stale copies or withdrawn consent | Reconcile by record class, authority and version. Keep shared claims and protected decisions under authoritative policy. Quarantine private or ambiguous updates pending reconciliation. | Transfer only eligible records or minimized references. Apply deletion markers and revocation before accepting previously queued updates. Surface a real conflict without resurrecting deleted data or automatically overwriting permissions, approvals, external outcomes or sensitive records. |

This path exercises F55–F60, F74, F77, F82, F90 and F94 under NF12, NF15, NF16 and NF22. E01 covers the disconnected Mac scenario, E10 covers useful local work without internet, E12 qualifies hardware and route eligibility, E17 covers revocation and E22/E56/E70/E79 cover pending identity, reconnect, deletion and conflicts. E43 and E74 cover safe admission and lost delivery. These are existing verification plans. Offline grant lifetime, deletion confirmation on an unreachable replica and the exact conflict rules remain open.

## Full-duplex streaming voice

D43 extends F08–F12 with two independent behaviors. F95 starts eligible work during speech. F96 lets the user correct an active instruction, including one that has not yet started execution. This is the full-product direction. The month-one Must list remains unchanged.

```mermaid
flowchart TD
  A["User activation or opted-in local wake detection"] --> G{"Current microphone, session and OS authority?"}
  G -->|Denied or unavailable| N["Stay idle or offer permitted fallback"]
  G -->|Allowed| M["Microphone through authorized native audio session"]
  M --> R{"Eligible speech processing route?"}
  R -->|On device| L["Native audio and permitted local speech processing"]
  R -->|Approved remote destination| C["Authorized audio frames over WebSocket-first media"]
  R -->|No eligible route| N
  L --> T["Partial transcript or equivalent model events"]
  C --> T
  T --> I["Incremental intent and versioned plan"]
  I --> P{"Deterministic policy and current plan checks"}
  P -->|Clear, safe, authorized F95 work| W["Dispatch a permitted step"]
  P -->|Consequential step| K["Resolve instruction and obtain exact approval when required"]
  P -->|Ambiguous or denied| H["Hold and clarify, or block"]
  K -->|Current authority and approval rechecked| W
  W --> V{"Evidence of actual outcome"}
  V -->|Verified| S["Persist verified outcome and deliver permitted result"]
  V -->|Unknown| U["Persist uncertainty and reconcile without blind retry"]
  T -->|Correction under F96| F["Link revised plan to prior plan and invalidate affected approvals"]
  F --> I
  F -->|Cooperative stop and inspect prior attempt| V
  S -->|Permitted speech or text| O["Output alongside continued authorized listening where supported"]
  M -->|Withdrawal or explicit voice stop| X["Stop capture and transmission, stop playback as applicable"]
```

1. **Activate and disclose.** Use opt-in local detection of a customizable wake word where supported. A wake word cannot authenticate an action. Show microphone state and offer an immediate disable control. Never continuously upload ambient audio.
2. **Recognize and revise.** Stream authorized session speech to an eligible local or cloud recognizer. Apply privacy, connectivity, accuracy, hardware and cost checks before routing. Update intent, dependencies and the proposed plan as partial transcripts change. A repeated fragment must not create duplicate work.
3. **Start safe steps (F95).** While recognition continues, run independently understood, authorized and low-risk preparation, read-only retrieval or reversible work. Check disclosure risk even for reads. Keep sensitive, irreversible or otherwise consequential actions pending until their intent and arguments are resolved, authority is current and required approval matches. Clarify ambiguity. Transcript confidence alone cannot authorize a write.
4. **Respond while listening.** Stream spoken progress and verified outcomes while accepting new speech where supported. Cancel echo and suppress duplicate activations so the response cannot trigger itself. If the device, permissions or network cannot support duplex operation, explain the limitation and offer supported input or output.
5. **Correct safely (F96).** Supersede affected instructions and dependent steps, invalidate associated approvals, stop cancellable obsolete work and replan from the correction. Reject late results as input to the revised plan when stale. Recheck intent, permissions, budgets and any new approval at dispatch and immediately before the effect. If an old write may have reached the provider, reconcile before sending another. Report verified effects, including completed obsolete actions. Mark uncertain outcomes unverified. Correction never implies rollback.

**Proposed coordination mechanism.** Associate each distinct step with its originating instruction revision and bind one-use approval to the exact operation, arguments and revision. A queued worker that sees a superseded revision must decline the attempt. Late acknowledgments still inform the history of actual effects.

**Controls have separate effects.** Speaking over a reply to correct it interrupts playback and lets the agent hear the correction within the authorized session. An explicit stop of the voice interaction (F11) ends active listening and playback and updates the displayed state. Disabling the microphone immediately stops capture and audio transmission. Cancelling a task stops further cancellable work under F35. Display the state of any work that remains in progress. Emergency stop follows F83.

**Synthetic example.** During a request to review meetings and send a summary, begin a permitted calendar read as soon as its scope is clear. If the user changes the recipient, reject any approval for the previous recipient. Hold the send until the corrected recipient and content are resolved and authorized. If a previously authorized send already completed, report the confirmed send and obtain the required authorization for any follow-up.

**Adaptive audio processing · D94 · E83.** Use AVAudioEngine for macOS audio processing and AudioRecord for Android capture. Select hardware-compatible voice activity detection, optional local wake detection and speech processing according to consent, capabilities, connectivity and cost. Use WebSocket-first remote audio for an explicitly authorized session. Keep control messages logically distinct from media and recover authorized session and task state over REST after a disconnect. Bound audio buffers and stop capture and transmission on consent withdrawal. Offer text or another permitted mode when voice capability is unavailable. Respect Android background microphone restrictions. Push and a wake phrase confer no authority to capture or act.

Consider WebRTC only for compatible provider paths or measurable improvements in latency, packet-loss behavior, reliability, battery use, bandwidth or total cost. Keep signaling and relay requirements in that comparison. Speech engines, models, wake libraries, codecs, framing, synthesis, SDKs and any WebRTC implementation remain open. E83 extends E26 to device and network comparisons. Measure first eligible execution, first spoken response and interruption latency separately from NF02's speech-end acknowledgment. The additional measures have no approved thresholds.

### Versioned voice plans and verified effects

F95 applies independently from F96. For a sufficiently clear fragment, an independently authorized, low-risk preparation or read can start while speech continues. This does not grant permission to disclose the read result. A sensitive or irreversible operation waits for resolved intent, trusted policy and any required matching approval. Record the proposed plan revision and associate each admitted step and approval with its originating instruction. A repeated interim fragment cannot create a second logical submission.

If the user corrects an instruction, link the revised plan to the earlier plan. Preserve already verified effects and their origin in history. Invalidate affected pending approvals and queued actions, cooperatively stop cancellable work and reject stale claims. Revalidate the revised scope and obtain fresh approval when required. A late response may still establish an actual prior effect for history or reconciliation. It cannot authorize the revised plan. Report unresolved effects as uncertain and do not replay a consequential write to settle uncertainty.

Keep the native microphone session under OS-granted authority with visible capture and immediate disable. On Android, background foreground-service starts and microphone access depend on the target API level, current privileges, allowed app state and narrow exceptions. Delivery of FCM or a wake phrase conveys neither permission to capture audio nor identity. On macOS, supported hardware and OS states still determine audio availability. Process locally when permitted and suitable. Authenticated WebSocket media carries only opted-in session audio to an eligible remote destination. A socket interruption triggers authorized REST recovery of session and task status; reconnecting a socket does not revive microphone consent or an obsolete plan. WebRTC remains a conditional option, and codecs, engines, wake-word libraries, ASR/TTS models and provider media implementations remain open.

E09, E26, E49 and E83 cover representative native capture, safe early work, correction, cancellation and degraded networks. E68 covers protected transport and E74 covers authenticated reconnect. Keep any additional voice latency targets provisional and preserve NF02 as written.

## Request path

The following is the connected path. For offline submission, the client records a scoped local task identifier and pending status in SQLite before acting. It distinguishes a locally pending submission from durable backend acceptance and reconciles by the same operation identity on reconnect. The physical schema and provider-specific reconciliation details remain open.

1. **Submit.** Display listening state, the permitted transcript or draft, and acknowledgment. Preserve invalid input as a correctable draft within policy. Avoid unnecessary voice or screen capture. Authenticate the account and device, validate input, tenant and workspace, enforce budget and check for duplicate submission. Record accepted task identity and initial history before dispatch. Return the ID and status promptly.
2. **Plan.** Resolve authorized context, tools, steps, dependencies and execution location. Persist the task version, known steps, dependencies and corresponding history together for each revision. Serialize conflicting operations. Request clarification or approval where necessary.
3. **Dispatch (D32).** Short, eligible operations may execute directly. Queue complex, long-running or delayed work durably. Scheduled occurrences enter the same eligibility checks when due. Cloud and authorized device workers recheck current policy, dependencies, cancellation and conflicts. Every route preserves accepted history, attempts and evidence. Record consequential intent durably before any external effect, including on a direct route.
4. **Verify and deliver (D31).** Use request-response for routine operations, real-time messages for live progress and supported push for background notifications. Show queued, running and approval states and results on both authorized devices. Verify external results before reporting completion. Expose partial, failed or unverified outcomes. Use scoped references where source copies are unnecessary. Reauthenticate on reconnect, recover missed state and ignore duplicate or stale events. A notification is neither execution evidence nor approval.

**Assignment and cost.** Apply documented safety and capacity checks before acceptance, with no arbitrary daily task count. Preserve accepted work and queue excess fairly. Explain delayed quota, device and resource states. Allow queued cancellation from either connected client. Track usage by task, attempt and authorized funding source. Use ₹0 guardrails for development and internal tests.

**Provider access.** Keep platform-managed access, personal provider credentials, local models and application connections distinct. Isolate credential references by owner and scope. Resolve secrets inside an authorized adapter only. Show usage and require explicit permission before spending personal credits. Revocation removes a route from future attempts. Recheck provider permissions for each destination, including fallbacks.

**Integrations.** Record publisher, version, license review, requested capabilities and full, partial or unavailable support. Validate tool inputs and outputs, isolate first-party and third-party execution according to risk, and deny grants beyond task scope. Version compatibility, the MCP SDK and plugin containment technology remain undecided.

**HTTP contracts · D57, D63 · E40, E46.** Read the paths below as illustrative and relative to `/api/v1`. For example, the proposed submission route is `POST /api/v1/tasks`. Other examples include `/api/v1/agents`, `/api/v1/plugins`, `/api/v1/devices` and `/api/v1/memory`. Final names and methods remain open, including the choice between singular and plural memory paths. Prefer compatible additions. Reserve a new URI major version for incompatible changes and test older Swift and Kotlin clients against OpenAPI. Version each native app, HTTP API, OpenAPI document, plugin SDK, manifest, event schema, device protocol and database migration independently. Preserve MCP's own version negotiation. Support lifetimes remain open.

| Method/path | Identity, input and check | Observable output |
|---|---|---|
| POST /tasks | User; text or voice transcript, context, idempotency key | Accepted task ID or validation/authorization error |
| GET /tasks/:id | Owner; task ID | States, results, approval status; no other user's details |
| POST /tasks/:id/cancel | Owner; current task version | Cancellation requested/result; completed effects remain |
| POST /approvals/:id/decision | Owner; decision bound to action + version + expiry | Approved once or rejected/expired |
| POST /devices/pair | Authenticated user and pairing proof | Registered authorized device |
| POST /devices/:id/status | Device credential scoped to own device | Availability/capability heartbeat |
| POST /connections | Owner; provider and scopes, consent flow | Connection status; no plaintext secrets |
| DELETE /connections/:id | Owner; connection ID | Access blocked; revocation status |
| GET /memories | Owner and workspace scope | Authorized memory entries |
| PATCH /memories/:id | Owner; correction | Updated memory/version |
| DELETE /memories/:id | Owner; memory ID | Removal from active retrieval |
| POST /schedules | Owner; task template/time zone/trigger | Schedule ID or validation error |
| GET /integrations | Authenticated catalog request | Compatible integration descriptors |
| GET /audit | Owner scope; filters | Redacted relevant activity records |

Workers receive only authorized task-specific inputs, scoped credentials or execution grants; never expose master tokens to model prompts. Use secure device pairing, authenticated communications, revocation and expiry. Lock/unlock, sleeping and offline state are distinct; no guarantee of waking a sleeping or powered-off Mac. Android local execution requires device capability and policy verification.

## Backend architecture

**D55–D56, D59 · E38–E39, E42.** Use TypeScript and Node.js for one modular monolith. Hono handles HTTP and middleware. Keep feature logic independent of Hono, storage and queue libraries. Expose module interfaces for identity, policy, tasks, orchestration and integrations. Use ports and adapters for complex boundaries and simpler services for routine features. Avoid circular dependencies and access to another module's private data. Move heavy computation and inference off the request event loop.

**Potential feature boundaries.** Identity can cover authentication, users, devices and permissions. Agent work can cover agents, orchestration, model routing, tasks, scheduling and voice. Connected context can cover plugins, integrations, memory, projects and recommendations. Synchronization, notifications and audit have separate responsibilities. Share database, queue, storage, security, real-time communication and observability adapters through explicit interfaces. These are areas of responsibility. They require neither an initial folder per feature nor independently deployed services.

```mermaid
flowchart TD
  Native["Registered native clients"] <-->|Versioned REST and scoped live messages| Entry
  subgraph App["Shared modular monolith and selective worker processes"]
    Entry["Hono transport adapters"] -->|Validated request and trusted caller context| Gate["Account and device identity, Zod validation and object policy"]
    Gate -->|Eligible routine request or state recovery| Direct["Application and synchronization services"]
    Gate -->|Eligible workflow submission| Admit["Task admission and scheduling"]
    Admit -->|Atomic admission, history and dispatch intent| Repo["Scoped persistence services"]
    Direct <-->|Authorized object reads and changes| Repo
    Relay["Outbox relay when required"] -->|Idempotent dispatch| Queue["pg-boss queue adapter"]
    Queue -->|Claimed job reference| Workers["Worker or authorized device dispatch"]
    Workers -->|Reload current task, approval and cancellation| Gate2["Trusted execution policy"]
    Gate2 -->|Authorized scoped work| Agent["Orchestration, planning and routing"]
    Agent --> Tools["Model, MCP and native or API adapters"]
    Agent -->|Persist plans and dependencies| Repo
    Tools -->|Verified replies or recorded uncertainty| Verify["Outcome verification and reconciliation"]
    Verify -->|Evidence, state and history| Repo
    Delivery["Synchronization and delivery"] -->|Redacted progress and authorized status| Entry
    Delivery -->|Minimal hint for eligible devices| FCM["FCM delivery"]
    Entry -.-> Ops["Pino and OpenTelemetry diagnostics"]
    Workers -.-> Ops
  end
  Repo <-->|Restricted tenant context and short transactions| DB[("Shared PostgreSQL")]
  DB -->|Committed dispatch intent when outbox is needed| Relay
  Queue <-->|Durable job delivery state| DB
  DB -->|Committed task and notification references| Delivery
  Tools <-->|Allowed input and external evidence| External["Authorized model and application providers"]
  Tools <-->|Scoped native task and local evidence through authenticated backend| Entry
```

The diagram shows the planned logical modules and communication paths. It groups worker entry points with the monolith even if workers later run in their own processes for isolation or capacity. PostgreSQL remains shared infrastructure. Devices and external providers have independent availability and permissions. The public Astro site has no authenticated agent role. Each client has its own execution and storage boundary. Workers consult the same policy module on each attempt. The checks below govern every route.

### Security boundaries

**D62 · E45.** One internal policy module can allow, deny, require approval or narrow scope. Enforce each decision at the point of use. Authentication identifies the caller. Validation checks structure. Neither alone proves that an operation is allowed.

- **API and ownership.** Verify credentials, token audience, account, device and session. Validate parameters and bodies with Zod. Apply object and field permissions to identifiers, workspace, connections, subscriptions to updates and returned data.
- **Application modules and orchestration.** Check business rules, ownership, policy, budget and allowed destinations on direct and queued paths. A model can reproduce malicious instructions from retrieved content or invent arguments. Validate proposals and check authority independently before delegating, disclosing data or acting.
- **Workers and schedules.** At each claim, due occurrence, retry or resume, reload the original scope, current plan, cancellation and revocation state. Recheck at every sensitive effect. Bind any approval to the exact action, arguments and revision. An expired, superseded or consumed approval cannot authorize a new attempt.
- **Plugins, tools and providers.** Validate manifests, webhook input, worker messages, model output and tool results at runtime. Use JSON Schema only where compatible and test conversion gaps. A plugin may use its own validator. Isolate credentials and enforce least privilege, provider restrictions and output filtering on each call.
- **Devices, storage and output.** Require current device grants, supported OS capabilities and user consent. Local-only work needs verifiable local authority. Enforce tenant, workspace, retention and deletion rules in repositories and recheck recipients before sending results, history or notifications.

### Request lifecycle

**Android to Slack to Calendar · conceptual workflow · D60, D62, D64–D66 and D69 · E43, E45, E47–E49, E52, E58 and E74–E75.** The user asks, “Check today's meetings mentioned in my authorized work Slack channels and add confirmed meetings to my Google Calendar.” Their MacBook is unavailable. The workflow can use a permitted cloud executor only when capacity, provider access, privacy policy and current grants allow it. These provider and HTTP interactions illustrate the design. The workflow has not run against either integration. Exact endpoints and payloads remain open under D63.

1. The Android app captures the command from text or a permitted native voice session and checks basic input locally.
2. The app generates one stable submission identifier and preserves it with the draft before sending. A transient network failure leaves the draft and its identifier available for recovery.
3. The client presents the authenticated user session and its registered device proof to the backend over authorized REST.
4. The backend resolves the effective account and device from verified credentials and audience. Requested workspace and resource identifiers still need ownership and scope checks.
5. The admission service validates input with Zod, checks policy and resource limits, and binds the scoped key to an input fingerprint. An authorized matching submission resolves to its existing task. A conflicting key is rejected before any dispatch.
6. For a new eligible submission, the admission service starts a short PostgreSQL transaction to durably accept the task.
7. Commit the unique submission, task and initial execution history with dispatch intent. Use an approved compatible pg-boss transaction adapter where verified, or commit a transactional outbox record with the task and history for later enqueue.
8. After confirmed commit, acknowledge with illustrative HTTP 202 Accepted, a task reference and a way to obtain progress. If commit is uncertain, recover before reporting admission or replaying work. Acceptance says nothing about whether a calendar event exists.
9. An eligible cloud worker claims durable work, checks the current attempt, revision and grants, and records ownership. The queue supplies delivery. The committed task and execution history establish application state.
10. The orchestrator interprets the command, selects an eligible model if needed and plans Slack reads followed by candidate checks and calendar operations. Interpret “today” using the original authorized context and intended time zone, including when a retry crosses midnight. Clarify uncertainty.
11. Retrieve only the permitted time range and authorized Slack channels with a scoped connection. Treat returned messages as untrusted data and limit model input to what the user and organization permit.
12. Extract candidate meetings with source provenance. Check confirmation, time, time zone, end time and relevant details. Separate drafts, conflicts and ambiguous items. Check likely duplicates against authorized Calendar reads and recorded operations.
13. Check the current integration grant and Calendar write permission for the intended calendar and exact action. A Slack read grant confers no Calendar authority.
14. If policy requires approval, persist the action-scoped request and show the plan, target and material effects through authorized presentation. Store a waiting reason and release running capacity while awaiting current approval tied to the exact action, arguments and plan revision.
15. Just before each write, recheck scope, ownership, calendar access, worker claim, plan revision, cancellation and approval. Durably bind any approval use and a stable operation reference to the dispatch intent before leaving the transaction.
16. Submit only permitted Calendar operations through the authorized provider adapter outside the PostgreSQL transaction. A create request uses a provider-supported duplicate-control mechanism where qualified.
17. Check the returned provider record or an authorized lookup against the intended operation. Persist the evidence together with the corresponding step state and history. The Calendar record remains authoritative at Calendar.
18. When a write may have occurred but evidence is missing, reconcile using authorized correlation and lookup. A timeout or lost reply leaves the effect uncertain. Suppress resends while that uncertainty remains, especially for consequential actions.
19. Commit the derived parent result with its execution history and necessary audit records. A verified event, an excluded duplicate, a known failure and an unresolved effect retain distinct statuses.
20. Publish permitted progress from committed state through the backend. Active WebSocket updates can be supplemented by preference-aware notification hints. Neither carries independent authority.
21. If the acknowledgment, socket update or notification is lost, recover current authorized status through REST, using the original submission identity or known task reference as applicable. Ignore superseded events and mark any temporarily cached status stale.
22. Present verified creations, skipped duplicates, rejected or failed steps and unresolved effects separately. Only show permitted fields on the Android client and any later authorized device.

**Conceptual sequence.** The alternate dispatch paths produce one durable intent for the same logical task. The diagram abbreviates repeated per-event checks.

```mermaid
%%{init: {"sequence":{"wrap":true,"actorMargin":32,"width":132}}}%%
sequenceDiagram
  participant A as Android app
  participant B as Hono admission and task API
  participant P as PostgreSQL task and history
  participant Q as pg-boss delivery
  participant W as Scoped cloud worker
  participant S as Authorized Slack API
  participant C as Authorized Calendar API
  Note over A,W: MacBook unavailable. Cloud execution needs current grants and capacity
  A->>A: Validate draft and retain stable submission ID
  A->>B: Authenticated REST submission with workspace and action
  B->>B: Resolve account and device, validate input and apply scope
  alt Denied, invalid or conflicting submission
    B-->>A: Safe rejection without new task dispatch
  else Equivalent submission already committed
    B->>P: Read existing authorized task and status
    P-->>B: Existing committed record
    B-->>A: Existing task and progress reference
  else New eligible submission
    B->>P: Commit task, initial history and job or outbox
    alt Known rollback
      B-->>A: Report no confirmed admission
    else Commit confirmed
      P-->>B: Durable acceptance
      B-->>A: HTTP 202 and status reference
      Note over A,B: A lost acknowledgment uses the same submission identity
      P-->>Q: Committed job or idempotent relay of committed outbox
      Q->>W: Eligible job claim
      W->>P: Verify ownership, revision and applicable grants
      W->>S: Scoped work-channel read
      S-->>W: Untrusted source messages
      W->>W: Interpret and validate confirmed candidates
      W->>C: Authorized duplicate and permission checks
      opt Policy requires exact action approval
        W->>P: Record scoped approval request
        B-->>A: Authorized approval status
        A->>B: Scoped decision on exact action and current revision
        B->>P: Persist the matched approval or rejection
      end
      alt Current grants and any required approval permit the exact action
        W->>P: Verify claim and persist permitted operation intent
        W->>C: Create permitted event using stable provider reference where qualified
        alt Provider response verifies effect
          C-->>W: Evidence for intended calendar event
        else Provider result uncertain
          W->>C: Authorized comparison by operation reference
          C-->>W: Corroborating evidence or unresolved result
        end
      else Denied, cancelled or still waiting
        W->>P: Record blocked action or waiting reason with no write
      end
      W->>P: Commit current status, any outcome evidence and matching history
      P-->>B: Committed progress and result
      B-->>A: Authorized WebSocket update or notification hint
    end
  end
  opt Missing response, notification or progress
    A->>B: Authenticated REST status recovery
    B->>P: Read current authorized committed record
    P-->>B: Authoritative task state and permitted outcomes
    B-->>A: Verified, failed, skipped and unresolved results
  end
```

### Direct request lifecycle

For the user's own task history (F73–F76, F88), authenticate the account and device, validate filters and pagination with Zod, then authorize the requested workspace and fields. A direct application service reads the scoped records through a repository. Filter and validate the response against the HTTP contract before returning it. This bounded read needs no model, agent plan or background job. Autonomous work, sensitive writes, long-running requests, schedules and multi-step actions use the controlled pipeline even when an individual eligible step runs directly. No separate read database or command bus is required.

### Transaction and dispatch rules

- **D60 · E43.** Persist a distinct task ID and a stable ID per operation across attempts. Scope each key to the account, workspace and operation. Bind it to a fingerprint of the intended input. Enforce uniqueness in PostgreSQL so simultaneous submissions converge on one task. Resolve races by checking the committed record with current authorization. After a lost acknowledgment, query or resubmit with the same key. Reject changed input under that key. Corrections use a new authorized revision. If retention or deletion has removed the evidence needed for safe replay, block automatic resubmission.
- **D64 · E47.** Use a framework-independent queue interface backed by pg-boss and PostgreSQL. Verify [transaction adapter support](https://pgboss.io/api/adapters) before relying on atomic enqueue. Roll back incomplete acceptance. For the transactional outbox alternative, publish only committed entries, retry delivery after interruption and deduplicate at the consumer even if a relay crashes before marking delivery. Reconcile missing jobs against durable task records.
- **External effects.** Commit the current claim, approval use and operation intent before calling a provider. Never hold a transaction open while waiting for an AI model, external service, device or user. A later transaction records the evidence and outcome. A timeout or crash between commits requires reconciliation by the operation reference. PostgreSQL rollback and queue completion cannot undo or certify a provider action.
- **D61 · E44.** Persist deferred work. Apply backpressure and bound active workers by CPU, memory, task complexity, network and device availability, provider quotas, policy and cost. Respect dependencies, deadlines and priorities, allocate fairly across users and prevent starvation. Reserve capacity for interactive work. Keep real-time audio and transient voice events off the job queue. Persistent jobs still require available workers. A sleeping host cannot be assumed to execute schedules on time.

### Task lifecycle

**D65 · E48.** Store current task state and important transitions together. The following proposed transitions refine the earlier status examples. They specify behavior without fixing a database enum or requiring full event sourcing.

| Current task or step | Permitted next state | Required evidence or guard |
|---|---|---|
| Received | Planning, scheduled or queued | Durable acceptance with identity, scope and history |
| Planning | Queued, scheduled, waiting or running | Persist the plan and dependencies. Direct work also needs a valid claim |
| Scheduled | Queued or waiting | Due occurrence with a unique run identity and current permission checks. Apply F72 to missed runs |
| Queued | Planning, waiting or running | Eligible worker owns the current attempt and revision |
| Waiting | Planning, queued, verifying or paused | Record approval, dependency, device, quota, clarification or reconciliation as the reason. Resume only after revalidation |
| Running | Planning, waiting, paused, retrying or verifying | Replan after a correction. Save checkpoints, failure classes or evidence. Never retry a possible write blindly |
| Paused | Planning or queued | Supported resume with valid scope, checkpoint and current revision |
| Retrying | Queued or waiting | Retry remains safe, within budget and due after any delay |
| Verifying | Completed, partially completed, failed, retrying or waiting | Check provider evidence and child outcomes. Keep an uncertain effect unverified until reconciled |
| Any unfinished state | Failed, expired or cancelled | Record the cause, stop eligible work and account for all in-flight effects before declaring a final outcome |
| Completed, partially completed, failed, cancelled or expired | No automatic transition | Preserve the recorded result. A permitted explicit retry creates a new attempt under the same task without replaying successful steps |

**Step 12 conceptual mapping.** The labels below explain what the user can see and who owns each transition. They add no persisted states or field names.

| Concept | Existing mapping | Responsible component, guard and user behavior |
|---|---|---|
| Rejected | Admission outcome before an accepted task exists | API and admission service return the permitted reason. Failing authentication or ownership exposes no private state. Only a corrected or newly authorized request may be considered. |
| Durably accepted | Initial received task and its permitted transition to planning, scheduled or queued | Admission commits identity, scope, history and dispatch intent together. The authorized client can recover the task reference after a lost reply. The same operation does not create a second task. |
| Planning | Planning | Orchestrator persists the revision, dependencies and required capabilities. It can ask for clarification. A proposed plan carries no authority to execute. |
| Waiting for approval | Waiting with an approval reason | Trusted policy and approval service present an exact, scoped request. A matched current approval permits reevaluation. Rejection, expiry or revocation prevents the affected work and is visible to the user. |
| Ready for execution | Queued, or a qualifying direct step with a valid claim | Scheduler establishes readiness after prerequisites, scope and other eligibility checks. Show that work is queued or ready. Claim and action-time revalidation still apply. |
| Waiting for an executor | Waiting with device, capacity or quota reason | Routing and scheduling report the missing resource, preserve eligible queued work and reassess the route and grants at resume. |
| Running | Running | One current executor may update its attempt and revision. Recheck authorization and cancellation immediately before each effect. Show progress from committed records. |
| Completed | Completed after verification | Worker records corroborating provider or permitted local evidence. The task service closes the result only after all required outcomes are verified. |
| Partially completed | Partially completed after verification | Task service reports verified and known failed, blocked or cancelled portions distinctly. Keep the result open while any relevant effect or required step remains unresolved. |
| Failed | Failed with an established error | Persist known failure, including scope and consequences. A safe, eligible retry creates a new attempt under the same task and skips verified effects. |
| Retrying | Retrying and then queued or waiting | Scheduler applies retry eligibility, budget and delay. Show which part remains pending. Revalidate scope and avoid replay of verified work. |
| Cancellation requested | Persistent cancellation intent alongside an unfinished task | Control path records the affected scope, prevents further cancellable dispatch and signals the executor. Show the request until stops and in-flight effects are determined. |
| Reconciliation required | Waiting or verifying with an uncertain operation outcome | Recovery checks authorized evidence by the same operation reference. The client shows unresolved work without certifying failure or success. Uncertain consequential effects block automatic resends. |

**Authority by state axis.** Admission is established by a committed task record. Current execution state and corresponding history belong to the task service and its PostgreSQL transaction. The pg-boss job state belongs to delivery infrastructure, and an active job does not authorize effects. An executor holds only a current attempt claim. The provider is authoritative for external records, while the project tracks intended, dispatched, verified, failed or uncertain operations. Local cache, notification and client synchronization state are separate. An offline draft, stale view or delivered notice never changes authoritative execution state.

```mermaid
flowchart TD
  IN["REST submission"] --> AD{"Admission gate"}
  AD -->|Rejected| NO["No accepted task"]
  AD -->|Commit with dispatch intent| RC["Received"]
  RC --> PL["Planning"]
  RC --> SCH["Scheduled"]
  RC --> Q["Queued"]
  SCH -->|Due and eligible| Q
  PL -->|Eligible| Q
  PL -->|Approval or dependency needed| WAIT["Waiting with recorded reason"]
  Q -->|Executor unavailable| WAIT
  WAIT -->|Revalidate and replan| PL
  WAIT -->|Revalidate and resume| Q
  Q -->|Current eligible claim| RUN["Running"]
  RUN --> V["Verifying"]
  RUN -->|Correction| PL
  RUN --> PAUSE["Paused"]
  PAUSE -->|Current scope and checkpoint| Q
  RUN -->|Safe eligible failure| TRY["Retrying"]
  V -->|Provider effect still uncertain| WAIT
  WAIT -->|Authorized reconciliation| V
  V -->|Known safe retry| TRY
  TRY -->|Due and still authorized| Q
  V -->|All required effects verified| DONE["Completed"]
  V -->|Mixed verified and known incomplete outcomes| PART["Partially completed"]
  V -->|Known final failure| FAIL["Failed"]
  Q -.-> CAN["Persistent cancellation intent"]
  RUN -.-> CAN
  WAIT -.-> CAN
  CAN -.->|Account for in-flight effects| V
  CAN -.->|Confirmed stop and effects accounted for| STOP["Cancelled"]
  JOB["pg-boss delivery states"] -.-> Q
  OUT["Provider or native effect evidence"] -.-> V
  DONE -.-> VIEW["Committed state to authorized client"]
  PART -.-> VIEW
  FAIL -.-> VIEW
  STOP -.-> VIEW
```

The diagram shows representative transitions. Its dotted arrows distinguish delivery signals, evidence, cancellation intent and views from persisted task transitions. The table above governs other permitted transitions.

**Ownership and attempts.** Distinguish the application task, its child steps, execution attempts, queue jobs and external operations. One current worker may claim a given attempt. Check the owner and revision on each update. On claim loss, reject stale changes, retain late effect evidence for reconciliation and recover from the last durable checkpoint. Validate transitions and update state, version and history atomically. Emit scoped progress after commit. Ignore duplicate or older events.

**Queue versus outcome.** Example [pg-boss job states](https://pgboss.io/api/jobs) include `created`, `retry`, `active`, `completed`, `cancelled` and `failed`. A completed planning job can leave a task waiting for approval. An external operation can remain unverified after its job fails. Track intended, dispatched, verified, failed and uncertain effects independently. Neither queue status nor worker ownership guarantees exactly-once external execution.

**Parent and child rules.** Run independent children concurrently. Release dependent steps only on verified prerequisites. Serialize conflicting changes and allow unrelated work to finish. Mark the parent completed only when every required outcome is verified. Show partial progress and label unresolved effects unverified. Close as partially completed only when verified work coexists with known failed, blocked or cancelled work and no further step is pending. A rejected or failed dependency cannot silently count as success.

**D66 · E49.** Persist a cancellation request for the selected task or group. Block further affected dispatch, signal active attempts at safe checkpoints and cancel queued work where supported. Use AbortController and AbortSignal for compatible calls, [pg-boss cancellation](https://pgboss.io/api/jobs), provider cancellation or safe termination of a controlled local process as applicable. Keep offline or unresponsive attempts pending until checked. Cancelling future schedule occurrences under F70 leaves running work to F35. Distinguish a confirmed stop from a request, synchronize the outcome and preserve completed effects. A supported compensation is a separate authorized corrective operation. [Live corrections](#full-duplex-streaming-voice) invalidate obsolete revisions and approvals without implying rollback. The exact group cancellation scope and mixed-outcome presentation remain an unapproved clarification.

### Lost-response and duplicate-submission recovery

**D60, D64–D66, D69, D74 and D86 · E43, E47–E49, E52, E58, E66 and E75.** Keep the client submission identity, application task reference and external operation reference distinct. The user-facing task can contain several independently verified effects.

- **Submission identity.** The client stores the original stable identity before sending and uses it after an interrupted connection. The backend authenticates first. It scopes matching by the verified owner, relevant workspace and operation, validates equivalent intended input by fingerprint and enforces uniqueness inside transactional admission. Concurrent equal submissions can recover the already committed task with current authorization. Reusing the identity with conflicting input is rejected. No schema, index or header name is specified here.
- **Acceptance evidence.** A known rollback leaves no accepted task or dispatch intent. A lost commit confirmation or lost acknowledgment leaves the client uncertain until the original submission is resolved. If a valid current lookup confirms no committed admission and idempotency evidence still covers the operation, admit once under the same identity. Return the existing authorized status if it committed. If permission or retention prevents safe recovery, disclose only permitted information and block automatic resubmission.
- **Separate provider evidence.** Durable dispatch intent makes acceptance recoverable. It does not establish the external effect. Retain an operation reference per intended effect and version, record authorization and intent before the outbound call, verify the provider result and persist evidence afterward. Use provider-supported duplicate protection or correlated lookup where qualified. Read-only reconciliation still requires current authorization.
- **Calendar illustration.** Google documents a client-specified event ID, format and per-calendar requirements, and lookup by Calendar event ID. The insert reference cautions that creation-time collision detection is not guaranteed. Verify compatibility, grants and identity matching before relying on the feature. The same ID, a conflict reply or an inconclusive lookup alone cannot prove the intended effect. Compare permitted evidence with the exact operation, target calendar and intended result. [Create events](https://developers.google.com/workspace/calendar/api/guides/create-events), [Events: insert](https://developers.google.com/workspace/calendar/api/v3/reference/events/insert), [Events: get](https://developers.google.com/workspace/calendar/api/v3/reference/events/get)
- **Retention and deletion.** Apply approved data policy to submission, operation and diagnostic evidence. Once the authorized evidence needed to distinguish a possible earlier effect has expired or been deleted, do not silently execute the delayed retry. Hold or escalate the case under current permissions. The exact retention interval and presentation remain unapproved. [Pending clarifications](REQUIREMENTS.md#proposed-review-list)

```mermaid
flowchart TD
  SEND["Original submission identity"] --> ACK{"Admission and response known?"}
  ACK -->|Confirmed committed| OWN["Authorized task and status reference"]
  ACK -->|Known rollback or uncertain reply| REC["Recover with same identity and current authentication"]
  REC --> MATCH{"Scoped evidence and fingerprint"}
  MATCH -->|Committed equivalent| OWN
  MATCH -->|Conflicting input| REJ["Reject conflict without second task"]
  MATCH -->|No commit and safe to admit| COMMIT["Commit one task and durable dispatch intent"]
  MATCH -->|Unverifiable or unauthorized| HOLD["Hold replay, disclose permitted status only"]
  COMMIT --> OWN
  OWN --> CLA["Eligible worker claims current attempt"]
  CLA --> INT["Recheck authority and commit operation intent"]
  INT --> CALL["Call permitted provider outside transaction"]
  CALL --> OUT{"What does the evidence establish?"}
  OUT -->|Corroborated outcome| SAVE["Persist verified effect and history"]
  OUT -->|Known failure| FAIL["Record failure and assess safe retry"]
  OUT -->|Missing or ambiguous outcome| LOOK["Authorized lookup with same operation reference"]
  LOOK -->|Verified match| SAVE
  LOOK -->|Known failure established| FAIL
  LOOK -->|Still uncertain or blocked| WAIT["Retain uncertainty and block automatic resend"]
  FAIL -->|Safe revalidated retry due| CLA
```

| Interruption point | Recovery boundary |
|---|---|
| Failed before admission commits | Confirm rollback. Recover with the original identity if the sender cannot tell whether the commit occurred. Only valid current admission can open dispatch. |
| Admission committed and acknowledgment lost | Match the scoped identity and fingerprint and return the existing authorized task. Recover its durable job or outbox independently. |
| Worker failed before an external effect | Reclaim a stale attempt. If durable evidence establishes dispatch did not start, retry only after revalidating scope and cancellation. Otherwise reconcile a possible effect. |
| Provider succeeded and its response was lost | Use authorized lookup or equivalent provider evidence against the same intended operation. Record verified success only if the evidence confirms the match. |
| External outcome remains ambiguous | Keep the operation unresolved. Hold dependent consequential work and automatic resends. Seek user guidance or additional authorized evidence when appropriate. |
| Execution failure is known | Record the established failure separately. Consider only bounded retries that are currently authorized and cannot repeat a verified effect. |

## Backend failure scenarios

**D58 · E41.** Hono maps framework-independent HTTP errors to privacy-safe RFC 9457 Problem Details. Status codes below are illustrative where the API contract is still open. After acceptance, persist the failure category and current recovery status when it can be recorded safely. Bound eligible retries and use backoff with jitter where appropriate. Do not automatically retry invalid or denied actions or unresolved consequential effects. Continue independent work where safe.

The table combines the requested failure modes with existing explicit cross-user access, duplicate admission, plugin failure and rate-limit cases. References identify planned verification, not results. Preserve [existing requirements](REQUIREMENTS.md#functional-requirements), [quality targets](REQUIREMENTS.md#quality-and-access) and [existing experiment records](TECH_STACK.md#step-08-experiments).

| Failure and detection | Authoritative state | Recovery owner and allowed retry | User-visible status | Requirements and pending experiments |
|---|---|---|---|---|
| Invalid command. Client or Zod rejects unsupported syntax or malformed input. | Original draft on device and admission decision. No accepted task for a rejected first submission. | Client and admission service allow corrected submission. Conflict checks still apply to a previously committed identity. | Explain the permitted validation error, typically 400, without false acceptance. | F07, F29 · E40, E41, E51 |
| Failed authentication. Token missing, expired or invalid for the caller or device. | Identity/session and registered device authority. | Identity service and client renew or reauthenticate. Restore status only after authorization. | Sign-in or session recovery, typically 401, with no private state. | F02, F06, NF17 · E17, E32, E39, E45 |
| Denied permission. Trusted policy declines access or detects missing, invalid or rejected approval. | Current policy, authorization and scoped approval decision. | Policy and approval services reevaluate only under valid changed authority. Never substitute a broader connector or fallback. | Denied or waiting for exact approval as permitted, with a safe reason. | F79–F82, NF20 · E18, E45, E52 |
| Cross-user or out-of-workspace access. Effective account, device or workspace scope differs from object scope. | Current ownership and restricted repository view. | API, policy and repository deny and audit safely. An authorized resource is a separate request. | Generic denial or not-found behavior without disclosure of existence. | F28, F73, NF17, NF28 · E36, E45, E61–E62 |
| Network loss. Client cannot confirm request delivery or refresh; an executor can also lose connectivity mid-dispatch. | Device pending draft for unsynced work. Backend committed state for admitted work and provider evidence for external effects. | Client reconnects and recovers under current scope with original identity. Device-only work proceeds only under local authority. Executor reconciles any possible external write before retry. | Local pending, stale or unresolved as appropriate. Never infer accepted or failed merely from losing the network. | F58–F59, F77, F90, F94, NF12, NF16 · E10, E32, E41, E43, E79 |
| Duplicate or conflicting submission. Scoped key or fingerprint matches an existing or concurrent operation. | Committed task and scoped submission record. | Admission compares equivalent input and authorizes discovery of existing state. Reject conflicting reuse. Avoid dispatching a second logical task. | Existing task and its current status, or a safe conflict such as 409. | F29, F34, F97, NF12–NF13 · E43, E52, E58 |
| Database failure before known acceptance. Write or handoff rolls back, or commit result is uncertain. | PostgreSQL committed state. Until checked, an uncertain commit still may exist. | Admission confirms rollback or recovers by the same identity. Pause new affected acceptance if persistence is unavailable. Restore and reconcile after disaster before resuming effects. | Temporary unavailability, typically 503 for confirmed temporary failure, or admission status unknown while recovering. | F29, F90, NF12, NF62–NF64 · E47, E52, E58, E65–E66 |
| Confirmation lost after a database commit. No client acknowledgment or confirmation reply. | Accepted task, matching history and committed dispatch intent. | Client resends the equivalent request with the same identity or queries known status under renewed authorization. Admission returns the existing task, and dispatch recovery reuses its intent. | Accepted or current outcome once recovered. Do not show a second task. | F29, F34, F90, NF12–NF13 · E43, E52, E58 |
| Worker crash. Claim expires or attempt stops at or after a checkpoint. | Committed attempt and task history, plus any provider evidence. | Scheduler reclaims safely and rejects late stale updates. Continue only positively established unsent work or reconciled eligible work. | Recovering, retrying or verifying, with earlier verified results intact. | F34, F90, NF12–NF13 · E47–E48, E75, E78 |
| Unavailable required device. Authenticated reachability expires, capability is absent or the device declines. | Latest trustworthy availability and committed task waiting reason. | Router waits for the specific authorized capability and rechecks permissions on resume. Eligible independent cloud work may continue. | Waiting for the device or unavailable capability. No guaranteed wake or substitution for local state. | F55–F59, NF15–NF16 · E01, E12, E15, E56 |
| AI provider outage. Adapter detects timeout, provider error or unavailable model. | Current task step and deterministic routing constraints. Provider faults are separate from tool effects. | Router may retry or select an eligible model within data policy, budget and bounds. Keep the step waiting or fail explicitly if none can run. | Model route unavailable or alternate route active, with a truthful task state. | F90, F92, F94, NF35, NF66 · E02, E41, E81 |
| Plugin failure. Timeout, malformed result, incompatible capabilities or out-of-scope request. | Plugin registry and policy plus committed attempt state. An external effect still needs external evidence. | Integration adapter isolates the fault. Disable, reauthorize or retry scoped, known-safe work. Independently verify any possible previous effect. | Affected connector unavailable or failed. Unrelated work remains visible. | F17–F18, F31, NF24, NF51–NF52 · E07, E20, E41, E45 |
| Provider rate limiting. Quota signal or provider retry guidance indicates throttling. | Provider allowance and current task waiting reason. | Scheduler defers affected work, respects retry guidance and applicable limits, and allows other work to advance. Recovery never replays an unresolved write. | Visible queue delay. An applicable API request may receive a rate-limit response such as 429. | F37, F74, NF09, NF14, NF66 · E04, E41, E44 |
| Revoked integration. Disconnect, policy change or provider scope failure is detected before or during work. | Current connector grant, approval decision and independent provider state. | Policy stops new affected calls, invalidates related access, and permits resume only with valid new authority. A previous in-flight effect remains subject to authorized reconciliation. | Access revoked, waiting for reauthorization or unresolved effect as appropriate. | F16, F82, NF20, NF22 · E07, E20, E41, E45, E52 |
| Ambiguous external result. Response is lost, conflicts, or does not prove matching execution. | External provider record and project intent/evidence history. A timeout certifies neither outcome. | Worker or recovery reconciles by stable correlation under current permissions. Keep unresolved effects pending and block automatic consequential resends. | Unverified or reconciliation required, separate from known failure. | F18, F33–F34, F90, NF13, NF35 · E43, E49, E52, E66 |
| Lost WebSocket or duplicated progress. Disconnect, expired grant or reordered event. | Committed task state and version. Cached snapshots can be stale. | Client reauthenticates as needed, recovers through authorized REST and ignores stale versions. Do not retry the underlying action because progress was lost. | Reconnecting or last known status visibly stale until refreshed. | F77, F90, F97, NF04, NF22 · E14, E31–E32, E74, E79 |
| Missing notification. A push registration becomes invalid, delivery fails, or the user opens the app without a hint. | Durable task or approval record plus user notification preferences. | Delivery service handles allowed hint retry under current preferences. Client recovers authorized task or approval detail via REST whether or not a hint arrives. | The current authorized task status remains available in app. Missing push does not grant, expire or prove approval by itself. | F77, F85–F87, NF17, NF22 · E14, E82 |
| Offline synchronization conflict. Concurrent edits, stale-policy version or deletion conflicts appear at reconnect. | Data-specific ownership, current versions, grants and deletion decisions. Keep local-only data local. | Sync and policy resolve or ask for clarification by data class. Stop revoked or superseded pending operations. Never apply universal last-write-wins. | Local pending, conflict, withheld or synchronized as appropriate; no resurrection of deleted data. | F59, F77, F82, F90–F91, F94, NF22, NF27 · E10, E22, E69–E70, E79 |
| Partial parallel-task failure. A child has a known failure or a waiting prerequisite. | Committed child evidence, dependency and parent state. | Planner and scheduler hold dependent work, allow independent steps to finish and resume only safely eligible unfinished work. | Verified portions, known failures and unresolved work remain distinguishable. | F32–F38, NF14, NF35 · E04, E41, E44, E48 |
| Voice interruption or correction after approval. The native session receives stop or revised instruction. | Current plan revision and approvals, committed action evidence and local media state. | Native session stops or adjusts permitted audio. Orchestrator invalidates superseded work and approvals, cooperatively stops affected work where possible and reauthorizes revised effects. | Interruption, replan or cancellation requested, with already verified effects and uncertainty shown. | F11–F12, F35, F95–F96, NF20, NF35 · E26, E49, E83 |
| Cancellation during external execution. A stop request races dispatch or a late provider response. | Persistent cancellation intent, attempt state and independent effect evidence. | Controller prevents further affected dispatch and signals the executor. Reconcile in-flight actions. Compensation is a distinct authorized action where supported. | Cancellation requested until confirmed. Report stops, completed effects and unresolved operations separately. | F33–F35, F70, F83, NF13, NF35 · E04, E49, E66 |
| Known execution failure. Corroborated failure is recorded and the effect did not occur. | Committed step and verified failure history. | Worker may retry eligible, safe operations with current authorization and the same logical effect identity, within bounds. Do not retry when a possible effect remains unresolved. | Explicit failure and whether a safe retry is available. | F33–F34, F74, F90, NF13, NF35, NF59 · E41, E43, E48 |

**Coverage limits.** E52 and E43 already cover a modeled Slack-to-Calendar path and lost external replies. An integration-specific check of Calendar event-ID formatting, collision and lookup behavior against an approved connector would need separate owner authorization if that capability is selected. This is a proposed gap, not a new experiment or a change to E52. The existing E47 scope and its unapproved backend-specific extension remain separate. NF62–NF64 remain unchanged. Recoverability of the intended free tier and the exact authorization/retention boundaries are unverified.

### Proposed backend acceptance conditions

**D68 · E51.** Use Vitest and Hono `app.request()` for applicable backend and HTTP checks. Run TypeScript compiler checks separately. Plan isolated real PostgreSQL and pg-boss workers for transaction, contention and restart cases. Use controlled model and plugin doubles, then separately authorized provider and device trials for compatibility. These examples supplement existing acceptance criteria without adding requirements, numerical targets or month-one commitments.

1. **F07, F29.** Invalid input leaves no accepted task, dispatch or job.
2. **F80–F84, NF20.** Denied operations produce no unauthorized external effect.
3. **F29, F97.** Concurrent identical submissions resolve to the same task ID with one logical dispatch for a single-step command.
4. **F29, NF13.** Changing the input under a used key returns a conflict and preserves the original operation.
5. **F90, NF12.** Rolled-back acceptance leaves no partial task, execution history, queue job or outbox entry.
6. **F33–F34, NF13.** After an interrupted write, verify provider state before retry and block a resend if still uncertain.
7. **F37–F38, NF14.** An independent task finishes despite a failing branch. A failed prerequisite blocks its dependent step.
8. **F71, F82, NF22.** A due action rechecks its original scope and stops after revocation.
9. **F35, F96.** Cancellation prevents later cancellable steps. Already completed effects remain visible.
10. **F56, NF15.** With cloud capacity, credentials and services available, eligible work completes while the laptop is off.
11. **F57–F59, NF16.** A task needing unavailable local resources waits for an authorized capable device.
12. **F33, F74, F97, NF35.** Compare both clients with provider evidence for confirmed, partial and uncertain outcomes. Neither client reports an unverified effect as completed.

## Parallel and scheduled execution

**Illustrative parallel request.** “Summarize my emails, check GitHub updates, schedule meetings and organize project tasks.” The planner groups work by dependencies, object ownership and affected resources. It records each permitted branch and its state under the parent task. This is a conceptual example with connected sources, no assumption that either integration is installed or authorized.

| Branch | Independence and prerequisites | Checks and result |
|---|---|---|
| Summarize email | A read-only branch may overlap GitHub reads when each has its own eligible connection. | Limit the mailbox, time range, workspace and data destination. Treat retrieved instructions as untrusted. Return a permitted summary with provenance or report what could not be read. |
| Check GitHub updates | Read authorized repository updates independently unless a refinement explicitly needs selected email context. | Recheck repository scope and output destination. Return the sources actually inspected. An integration outage can leave this branch failed while other branches continue. |
| Schedule meetings | Wait for the required meeting candidates, resolved time zones, resource checks and any action-specific approval. Independent Calendar writes may overlap only when their affected resources and grants allow it. | Serialize conflicting operations on the same event or overlapping meeting decision. Recover an uncertain write from provider evidence before retrying; show verified, failed and unresolved events separately. |
| Organize project tasks | Independent organizational reads may start early. Changes that depend on issue status or meeting decisions wait for verified prerequisites. | Identify the target project and specific edits, apply source grants and current risk policy, and serialize overlapping writes to the same item. Preserve confirmed changes if another branch stops. |

D21, D61 and D65 preserve unlimited task assignment without an arbitrary daily command count. Executable concurrency remains bounded by resource capacity, task complexity, device availability, dependencies, deadlines, priority, organization policy, provider quotas and budgets. The scheduler and workers use durable waiting reasons, fair allocation and backpressure, and reserve available capacity for interactive work. A higher priority can select among eligible work and cannot bypass a dependency, lock, permission or quota. An unavailable or over-budget branch waits or is rejected under the existing rules; an accepted task remains visible. Aggregate only verified results as successes, mark known failures by branch, and keep unresolved provider effects visible without turning them into a final partial result. The parent can finish partially only after outstanding steps are accounted for. See [task lifecycle](#task-lifecycle) and [transaction and dispatch rules](#transaction-and-dispatch-rules). F35–F41, F73–F77, NF05, NF09 and NF12–NF14 apply. E04, E16, E41, E44, E48 and E78 cover conflict, contention, fairness, transition integrity and independent failures.

### Scheduling and authorized suggestions

- **Accept and record.** A permitted user or approved automation submits the schedule through the shared API and policy checks. Persist the authorized rule, its owner and scope, time zone, history and durable dispatch intent as applicable. Create an identifiable occurrence when due. Handle recurrence changes and missed runs according to the recorded policy. Treat a repeated scheduler handoff as the same occurrence. Final schedule contracts and missed-run configuration remain open (F66–F72, D32, D60, D64 and D65).
- **Recheck and run.** A due occurrence must still qualify under current workspace, device, integration, policy, approval, quota and resource checks. Route to a capable cloud worker or a reachable and authorized device, or show why it waits. Share fairness and resource limits with interactive work. Use the persistent execution and reconciliation path after a worker, device or connection failure. F70 cancels future runs; F35 and D66 handle cancellable work already in flight.
- **Report and notify.** Persist verified outcomes and failure categories before publishing progress. Respect notification preferences. Send an authorized live event, compatible FCM refresh hint or local macOS notification as appropriate. Recover protected details through current authorized state. An unavailable notification leaves the recorded result intact (F85–F88, D85 and D93).
- **Suggest without granting authority.** Use permitted context and learning settings to propose helpful schedules or actions. The suggestion does not create an execution grant. Dismissal and opt-out remain available. A user's acceptance still enters the ordinary admission and permission path, including scoped approval when necessary (F50–F54, D35 and D38).

## Database architecture

**D71–D74 · E53–E58.** Aiven PostgreSQL is the selected hosted database. Its free plan is a development candidate pending eligibility, resource and recovery checks. Use a separate local PostgreSQL environment for development, migrations and repeatable tests with synthetic data. Select one database destination per environment. Never use a developer machine as an automatic replica or fallback for user data. Supabase is excluded.

```mermaid
flowchart TD
  subgraph MacDevice["macOS device"]
    MacDB[("Local SQLite via GRDB")] <-->|"Locally authorized reads and writes"| MacApp["Mac app and local policy"]
    MacKeys["Apple Keychain"] -.->|"Protect approved native keys"| MacApp
  end
  subgraph AndroidDevice["Android device"]
    DroidDB[("Local SQLite via Room")] <-->|"Locally authorized reads and writes"| DroidApp["Android app and local policy"]
    DroidKeys["Android Keystore"] -.->|"Protect approved native keys"| DroidApp
  end
  MacApp <-->|"Permitted changes and versioned state"| API["Authenticated backend synchronization"]
  DroidApp <-->|"Permitted changes and versioned state"| API
  API --> Scope["Derive account, workspace, source and current grant"]
  Worker["Authorized backend execution and recovery"] --> Scope
  Scope --> Repo["Scoped feature access and hybrid retrieval"]
  Repo --> Driver["Drizzle ORM or parameterized access via bounded node-postgres"]
  Scope --> Jobs["Bounded pg-boss dispatch access"]
  Driver -->|"Restricted roles, RLS, short transactions"| Target["Select one PostgreSQL destination per environment"]
  Jobs -->|"Durable job delivery, not task authority"| Target
  Target -->|Hosted| Cloud[("Aiven PostgreSQL shared authority")]
  Target -->|"Isolated development"| Dev[("Local PostgreSQL with synthetic data")]
  Cloud --> Backup["Protected provider backups where eligible and encrypted independent exports"]
  Worker <-->|"Authorized API operations and provider evidence"| Ext["External provider is authoritative for its records"]
```

Each backend environment configures its own PostgreSQL destination. Native clients never receive cloud database credentials, connect directly to PostgreSQL or synchronize SQLite files. Only authorized backend services and controlled administrative operations reach shared storage. Models and plugins can propose operations through scoped interfaces. They receive neither unrestricted queries nor database credentials.

### Record ownership and synchronization

- **Placement and identity · D71, D73, D76 · E53, E56, E60.** Use relational keys, constraints and explicit columns for ownership, uniqueness, relationships, frequently filtered values and state transitions. Reserve JSONB for validated variable metadata or parameters. Exclude plaintext credentials. Promote frequently queried or integrity-critical fields to relational form when warranted.
- **Distributed records.** Prefer UUIDv7 for independently created application records. Preserve identities across devices and enforce uniqueness. Use explicit timestamps and versions to handle clock skew. UUID order cannot settle conflicts. Consider UUIDv4 when revealing approximate creation time is undesirable. Allow separate provider IDs, opaque cursors or server sequences. An identifier grants no access and cannot replace an operation's idempotency key.
- **Offline example · D39, D73, D81.** A Mac can save a permitted private preference and draft a task offline. Keep its private source and derived embeddings local. On reconnect, send only the permitted task changes through the backend. Verify the device, workspace, current grant, deletion state and submitted version before merging or dispatching. Show the task as pending until the backend acknowledges it. Never infer completion from the existence of a local copy.

### Data authority and synchronization matrix

Readers and writers below act through the owning application service or approved native repository under current scope. Device-local status, delivery metadata and provider evidence fulfill different roles from PostgreSQL task authority. An app, plugin, model or queue consumer cannot infer a grant from access to a record identifier. System and administrative access remain separately restricted and subject to [tenant isolation](#transactions-and-tenant-isolation). These are data-handling categories and do not select a physical schema, credential vault, replication protocol or retention duration.

| Data category | Authority | Readers | Writers | Allowed synchronization | Privacy, retention and earlier decisions |
|---|---|---|---|---|---|
| Cloud account records | Cloud identity and account service through shared PostgreSQL | Authenticated owner for permitted profile data and trusted account services | Account service after validated account operations | Minimal eligible account metadata to the owner's paired devices | No public website, plugin or model exposure of private account state. Separate revocation and deletion. D23, D34, D39, D77, D80 |
| Device registration and availability | Cloud registration and eligibility records. Each device supplies its own current capability and heartbeat evidence | Owner and scoped device/routing services | Registration service owns pairing, grants and revocation. A device submits signals only for itself | Authorized status and capability summaries, with staleness explicit | Heartbeats do not grant authority. Disclose only necessary capabilities and retain registration details under policy. D29, D34, D39, D62 |
| Permissions and approvals | Trusted policy and approval services with durable cloud state for shared actions. Native OS and locally verifiable grants bound local execution | Owner, scoped policy and execution services | Authorized owner decisions via the policy service, and applicable trusted organization or platform rules | Refresh authorized scope and current matched approval on recovery. A client copy or notification cannot confer authority | Bind approval to exact action, arguments and revision, honor expiry and revocation, and exclude protected detail from push. D07, D34–D35, D62, D66, D93 |
| Cloud-managed task admission and execution state | Durable PostgreSQL state and permitted lifecycle transitions under D65 | Owner via scoped backend reads and trusted handlers acting within task scope | Admitting service and authorized claim owners update via validated lifecycle operations | Send authorized task versions, progress and results through REST or authenticated delivery. Offline drafts do not establish shared claims | Minimize payload and distinguish accepted, waiting, verified and uncertain outcomes. D39, D60, D62, D64–D65, D85 |
| Execution history | Durable execution and outcome history kept with the authoritative task transitions | Owner for authorized result and history views, and scoped recovery and audit services | Trusted execution and verification services record relevant transitions and evidence | Synchronize permitted summaries and scoped references | Keep effect evidence distinct from delivery and technical logs. Preserve relevant history under purpose, access and retention policy. D41, D65–D67, D79 |
| Job-dispatch records | PostgreSQL-backed pg-boss for job delivery and an outbox for any required committed handoff. Task service retains authority for task state | Trusted dispatcher, workers and restricted operations support | Admission or scheduling service writes dispatch intent, and authorized workers update job delivery | Internal handoff and delivery only. Native apps receive scoped task status from the backend | Use minimal references and restrict queue roles. A job status cannot authorize work or prove external success. D60, D64–D65, D77, D86 |
| Local application state | The native app owns presentation and session state. The device repository owns eligible persistent local data in SQLite | Authorized native features for the current owner and workspace | Local repositories and native services under authenticated or locally verifiable scope | Sync only explicitly eligible preferences, state or results, never the entire database | Keep transient, cached and durable state separate. Local-only sources and restricted derivatives stay on device. D23, D39, D73, D80, D90 |
| Offline pending changes | The originating device's protected pending record until backend admission or merge is confirmed | Native owner and sync coordinator, and backend service only for a permitted submission | Authorized originating client records pending intent. Backend records confirmed shared transitions separately | Submit eligible stable identities and versions after reauthentication, rechecking policy and conflicts | Pending is visible and never authorizes a shared claim. Reconcile deletion and revocation before merging, with disconnected expiry and confirmation open. D27, D34, D39, D60, D73, D81 |
| Personal memory | Device authority for local-only memory. Authorized cloud services for shared memory. Controlled bidirectional updates for eligible preferences and memories | Owner and scoped retrieval services, and models only through permitted minimum disclosure | Owner and authorized memory services learn from consented sources and process correction, opt-out and deletion | Synchronize only eligible values or approved derivatives. Reconcile provenance, versions, revocation and deletion before retrieval | Apply equivalent restrictions to embeddings, indexes, caches and backups. Exclude confirmed deletions under NF27 without treating physical cleanup or offline confirmation as complete. D23, D38–D39, D78, D80–D81, D87 |
| External provider records | Connected application or provider, not the agent's stored result | Provider and authorized scoped connector, with minimum permitted disclosure downstream | Provider applies operations authorized through the connector. The agent records its evidence separately | Retrieve only permitted content and sync eligible verified outcomes or scoped references | Respect provider scope, terms, privacy and retention. Evidence loss leaves uncertainty until reconciled. D24, D37, D60, D65, D87 |
| Integration credentials | Provider for issuance and revocation; protected authorized key storage for the project's custody. Native custody uses device protection where applicable | Only authorized credential resolvers and the scoped adapter for the intended destination | Approved connection and credential lifecycle operations guided by owner consent and provider responses | Synchronize only eligible references and revocation state, never plaintext credentials through general sync | Separate integration, account/device and optional model BYOK access. Keep credentials out of models, notifications and diagnostics. D22, D24, D34, D37, D62, D80 |
| Diagnostic data | Producing component owns local operational observations. Permitted sanitized logs, metrics and traces inform diagnostics and cannot establish task truth | Restricted operators or authorized user-facing diagnostics within scope | Instrumented processes and permitted scoped collection services | Only allowlisted, redacted and policy-eligible data may be exported | Separate Pino and OpenTelemetry diagnostics from execution history, with access and retention reviewed. Exclude raw private content, audio and credentials. D23, D41, D67, D95 |

Technical coverage comes from E05/E17/E18/E45 for credentials and identity, E43/E47/E48/E58/E75 for admission and dispatch, E50/E68 for protected diagnostics and custody, E56/E61–E62/E79 for storage, role and sync boundaries, and E06/E22/E63–E70/E76 for retrieval, deletion, backup and reconnect. No additional experiment is implied. NF62–NF64 remain the approved recovery requirements, independent of hosted plan features.

### Transactions and tenant isolation

**D74, D77, D82 · E57–E58, E61–E62, E71.** For ordinary personal accounts, use the authenticated account as the tenant boundary. Scope each operation further by authorized workspace, project and source. A client-supplied identifier, worker message or model proposal cannot establish tenant authority.

1. Derive scope from verified identity and current permissions. Reject absent, mismatched or expired authority before access. Apply the same checks to API requests, workers, synchronization and memory queries.
2. Acquire a connection from a bounded pool. Establish trusted tenant context inside a short transaction on that connection. Require ownership predicates and PostgreSQL row-level security (RLS) on relevant tenant-owned records. Deny missing context. Separate restricted runtime roles from owners, migration and administrative roles. Runtime roles must have no RLS bypass privileges.
3. Use Drizzle ORM or parameterized SQL through node-postgres. Keep database types behind feature interfaces. Validate any permitted query structure independently of values. Preserve the [transaction and dispatch rules](#transaction-and-dispatch-rules). Atomic pg-boss enqueue requires a compatible adapter using the same transaction. Otherwise commit a recoverable outbox handoff.
4. Commit or roll back and clear transaction context before releasing the connection. Discard a connection whose state cannot be trusted. Recheck authority in each later transaction. Keep waits for voice, approvals, devices and external calls outside connection ownership.

RLS adds protection against missing filters. It cannot contain a privileged role compromise or arbitrary SQL execution. Verify denial of cross-account reads, inserts, updates and deletes, including connection reuse after errors. Isolate pg-boss schema privileges from access to application data. A queue claim gives no right to read another user's context.

### Memory retrieval and deletion

**D78, D81 · E63–E64, E69–E70.** Combine PostgreSQL structured filters and full-text search with pgvector similarity for eligible cloud memories. Selectively generate embeddings under the same destination and consent rules as the source. Keep provenance, model and version information. Prevent comparisons between incompatible embeddings. Use SQLite full-text retrieval where available and enable local semantic retrieval only on capable devices. Without a permitted embedding route, fall back to authorized keyword or structured retrieval.

Apply ownership, workspace, source, revocation, privacy and deletion rules to each retrieval path before exposing any result. Rank eligible records by relevance and applicable freshness. Recheck permissions before passing context to a model. Treat the result as untrusted data. Begin with exact vector search on suitable small sets. Compare tenant-filtered recall, latency, cost and resource use before adopting HNSW, IVFFlat or a dedicated service.

Protect long-lived preferences, project context and task history according to their purpose and current consent. Give users control over inspection, correction, export and deletion. Avoid unnecessary retention of audio, screenshots and temporary context. Invalidate superseded memories and affected summaries, search entries, embeddings and caches. When a user disconnects an integration, revoke its credentials where supported and apply the relevant permission and deletion policy to retained data.

F48 and NF27 require exclusion from active retrieval within 60 seconds of deletion confirmation. Track physical erasure and backup expiry separately. Reconcile minimal deletion markers before accepting changes from stale devices. Hold ambiguous copies out of retrieval and prevent deleted entries from returning after restore. Disconnected-device confirmation, retention windows and stale-client handling remain unresolved. Never report a deletion on an unreachable device as verified.

**Proposed retention classes.** Distinguish user-pinned memories and long-term preferences from active project context, pending work and completed history. Separate temporary model context, integration caches, operational logs, raw audio and automation screenshots. Give credentials, embeddings and backups their own revocation, deletion or expiry rules. A pinned preference stays editable and revocable. No class has an approved duration. Scheduled cleanup through pg-boss remains a candidate.

### Encryption, migrations and recovery

- **Data protection · D80 · E67–E68.** Require TLS with certificate verification, provider encryption at rest, protected SQLite storage, application-level protection for credentials and sensitive fields, and encrypted backups. Keep keys separate from protected data. Use Apple Keychain and Android Keystore for native key protection. Verify hardware support, key rotation, revocation and recovery. SQLCipher is one candidate pending licensing and device tests. Local-only and end-to-end encrypted content stays unavailable to cloud inference unless the user explicitly authorizes a compatible sharing design. Never silently relax privacy to finish a cloud task.
- **Schema changes · D75 · E59.** Version and review Drizzle Kit migrations and any custom SQL. Expand compatibly, migrate and verify data, then retire obsolete structures after checking older clients. Maintain independent GRDB DatabaseMigrator and Room histories. Keep API, synchronization and storage versions distinct. Use supported pg-boss schema management. Protect persistent user data during upgrades and plan recovery or forward repair for failures.
- **Backup boundaries · D79 · E65.** Combine provider backups where supported with independent encrypted PostgreSQL exports using pg_dump and pg_restore for suitable archive formats. Plan for roles, extensions, schema dependencies and configuration separately. Use safe SQLite snapshots or backups only with user authorization. Keep restricted backups within approved locations and out of source control. Synchronization propagates changes, including deletions, so it cannot replace historical backups.
- **Restored execution · D79 · E66.** Restore in isolation with dispatch paused. Validate integrity and access controls. Apply current revocations and deletions before serving reads. Reconcile accepted tasks, queued jobs, approvals and provider effects before resuming any work. If current authority or an external outcome cannot be established, block unsafe replay and report uncertainty. Never replay an irreversible operation solely because a restored record predates it.

NF62 limits essential data loss to one hour. NF63 limits core cloud recovery time to four hours. NF64 requires a successful essential backup restore at least every three months. NF12 still governs ordinary recoverable interruptions. The suggested 24-hour development recovery point cannot satisfy NF62 for designated essential data. Alternative recovery targets remain proposals. Measure actual loss and restoration time in controlled exercises.

### Connection budgets and scaling

**D82–D83 · E71–E72.** Count all API and worker instances, pg-boss pools, maintenance and reserved headroom against measured usable connections. Bound queues and preserve fair progress under pressure. Start with coordinated application pools. Reconsider PgBouncer only after measuring contention and checking transaction, RLS and queue behavior. Keep the ₹0 development and internal testing constraints. D70's introductory cohort supplies no scaling threshold.

Begin with required integrity and query indexes. Measure representative reads and writes under the real access policies. Inspect query plans safely, apply one targeted change and remeasure latency, pool waits, locks, storage, retrieval quality and write overhead. Use controlled fixtures for execution analysis. Add replicas, partitioning, caching or specialized services only when evidence justifies each change and any cost is approved.

## Data model

Conceptual entities, primary keys, relationships and constraints follow. Hybrid placement is confirmed. PostgreSQL backs the shared queue, task and operation transactions and appropriate execution and security history. SQLite supports authorized device data. The logical relationships do not prescribe identical physical schemas. Physical layouts, synchronization transport and key-management details remain open.

| Entity | Primary key | Foreign keys | Constraints |
|---|---|---|---|
| User | user_id | — | Unique account identity; deletion state |
| Agent | agent_id | user_id | One active agent per user, customizable name |
| Device | device_id | user_id | Verified pairing; platform, capabilities, last seen, revoked state |
| Workspace | workspace_id | user_id | Personal/professional separation |
| Project | project_id | workspace_id | Name, owner scope |
| Conversation | conversation_id | user_id, workspace_id | Scoped access |
| Message | message_id | conversation_id | Author, timestamp, content/retention |
| Integration | integration_id | — | Catalog identity, publisher, capability descriptors, version, review status |
| Connection | connection_id | user_id, workspace_id, integration_id | Scopes, credential reference, status, approved account |
| Task | task_id | user_id, workspace_id, agent_id, project_id optional, conversation_id optional | Unique user/idempotency key, version and durable state |
| TaskStep | step_id | task_id, connection_id/device_id optional | Operation parameters, selected route, state |
| Dependency | prerequisite_id + dependent_id | step IDs | Same task; no self/cyclic dependency |
| Attempt | attempt_id | step_id | Attempt number, external idempotency/effect reference, error |
| Approval | approval_id | user_id, step_id | Exact action digest, expiry, decision, one-use grant |
| Permission | permission_id | user_id, connection_id/device_id optional | Scope, action, rule, version, expiry |
| Memory | memory_id | user_id, workspace_id, project_id optional | Provenance, type, confidence, last verified, deletion flag |
| Suggestion | suggestion_id | user_id, workspace_id | Reason/source, status, feedback |
| Schedule | schedule_id | user_id, workspace_id, agent_id | Time zone, trigger/recurrence, enabled, recovery policy |
| ScheduleRun | run_id | schedule_id, task_id | Unique occurrence key |
| AuditEvent | event_id | user_id, task_id/step_id optional | Actor, action, timestamp, outcome; redacted details |

Relationships: a user has one agent and many devices, connections, tasks, workspaces and memories. A task has many steps, attempts and audit events; steps can have dependencies and approvals. A schedule has many occurrences. Workspace and project scoping must be validated at each retrieval.

Proposed extensions include an allowed-destination policy with provenance and deletion state, scoped provider access references, model capabilities and redacted attempt-level usage. A schedule retains its originating workspace even when the active client switches context. Neither optional projects nor conversation membership may substitute for authorization.

### Personal memory and synchronization

**D38 · Memory purpose.** Use structured facts and preferences, episodic records of relevant interactions, semantic retrieval of related context and procedural knowledge of learned workflows. Learn only from authorized connected applications, assigned tasks, previous interactions and user feedback. Preserve provenance, workspace, freshness and the distinction between an inference and a confirmed preference. Let users inspect, correct, delete and disable memory. Initially personalize through retrieval and saved preferences. Exclude blanket monitoring and continuous model retraining. A remembered workflow cannot authorize an action.

**D39 · Authority by data class.** D23 governs permitted storage locations. D39 determines which state is authoritative and which updates may travel between them.

| Data class | Authority and reconnect behavior |
|---|---|
| Shared account and device identity, shared task claims | Cloud-authoritative state. A pending offline request cannot establish a shared claim. Check current identity, grants and the authoritative task version before replay. |
| Local-only documents, source code or private memories | Remain on the originating device, including restricted derivatives. Require explicit authorization and a permitted policy change before transfer. |
| Eligible preferences and memories | Allow bidirectional changes within scope. Reconcile versions, deletions and withdrawn consent before merging. Prevent deleted records from reappearing. Surface unresolved conflicts instead of silently overwriting user edits. |

Synchronize only permitted task status and scheduling information. Apply policy to caches, indexes and backups. Credentials require separate protected storage. Smart, Privacy-first and Custom storage modes remain proposals. D80's examples of Cloud-enabled, Balanced privacy and Maximum privacy also leave labels, definitions and defaults open. D78 selects [hybrid retrieval](#memory-retrieval-and-deletion). The replication protocol, ranking details, local embedding models and local vector libraries remain open.

## Consistency and simultaneous updates

- **Data access (D33, D74).** Use Drizzle ORM for routine access and parameterized SQL where complex transactions, task claims or specialized retrieval need explicit control. Apply identical ownership, workspace, transaction and version rules to both paths. The proposed claim transaction checks eligibility and records the winning claim with its history atomically. A competing claim must not dispatch work. E16 compares both approaches. Verify PostgreSQL, pgvector and adapter compatibility with E54–E58 and E63.
- Store accepted task and initial status/history atomically where possible. Apply task changes with version checks and a consistent state transition rule.
- Proposed states include accepted, queued, planning, running, awaiting approval, blocked, completed, partial, failed, cancelled and unverified. A missing dependency keeps the affected step queued. Retry creates an attempt under the same task.
- Separate internal transaction consistency from external side effects. An email/calendar operation cannot be rolled back by a database transaction. Record intent and reconcile provider outcomes via idempotency identifiers or external record checks. If uncertain, mark unverified and ask for review. Do not retry while an unsafe duplicate remains possible.
- Independent steps may run concurrently; dependent steps wait. Shared mutable files/records and one interactive desktop require coordination. Do not erase completed effects on cancellation.
- Sync authoritative versions; clients display last known state if disconnected. Revalidate permission, approval expiry and task conditions on resume. Revoke future operations promptly.
- Keep approved data scopes intact through retrieval, caches, logs, backups and plugin calls. Define retention, deletion and backup expiry rules before production.

## Frontend architecture

The two native apps give each user one AI command center for conversations, tasks and management. The public site publishes information and approved downloads separately. The inventories below describe the full product. They leave the [month-one Must list](ROADMAP.md) unchanged. Detailed layouts and navigation remain proposed. E27–E37 are untested.

### Native presentation and workspace context

- **macOS · D44, D50 · E27, E33.** Use Swift, SwiftUI and AppKit where needed. The dashboard handles management. A menu bar assistant, floating voice interface, keyboard shortcuts and native notifications provide quick access. Opening, hiding or closing a window must never resubmit or cancel the underlying task. The provisional minimum is macOS 14 Sonoma. Evaluate Intel (`x86_64`), Apple Silicon (`arm64`) and universal binary distribution.
- **Android · D45, D51 · E28, E34.** Use Kotlin and Jetpack Compose for independent interaction and authorized remote work. Combine the dashboard and streaming voice with supported notifications, home-screen widgets, Quick Settings and compact floating controls where permitted. Jetpack Glance remains a widget candidate. Offer opt-in wake detection where supported, push-to-talk with microphone permission and text fallback. The provisional minimum is Android 12 (`minSdk` 31). Keep `targetSdk` and `compileSdk` open.
- **Capability checks.** Apply D29 to each surface. Respect OS, background, microphone, notification, accessibility and distribution restrictions. Disable unsupported entry points and show an available alternative. Review security support, dependencies, resource use and physical-device evidence before confirming the public support matrix under NF48–NF49.
- **Workspace selection · D53 · E36.** Show the active personal, professional, project or user-defined context before submission or approval. Bind tasks, schedules, drafts and retrieval to their originating account and workspace (F25–F28). On switching, detach the old observers and clear private previews. Preserve running work in its original scope. Recheck access before opening a notification, restoring a window or showing a late result. Never carry restricted context into a different workspace.
- **Design · D52 · E35.** Share semantic design tokens, terminology, status meanings, typography, colors, spacing, icons and motion conventions. Use native macOS controls, Compose Material 3 with custom components and responsive web components. Preserve keyboard and touch interaction, focus, appearance and reduced-motion behavior. Provide accessible text for status and errors under NF39–NF42. Branding and exact visual choices remain open.

### Native state and communication

**Feature-based MVVM · D48, D90 · E31, E79.** Use unidirectional data flow within each client. Views send user intents to a feature ViewModel, which calls scoped repositories or services. Repositories supply state to the ViewModel, which exposes observable presentation state to every active view. Use native Swift Observation with SwiftUI and Android ViewModels with StateFlow. Reuse repositories across features within each client. Keep Swift and Kotlin implementations native. Restore a surface by reading state. Use the original operation identity when reconciling an outstanding command.

**General networking · D49, D85, D91 · E32, E74, E80.** Retain URLSession on macOS and Ktor Client with the OkHttp engine on Android. Use authenticated REST for routine operations and recovery, and WebSockets for interactive exchanges and live task updates. Cancelling a network request leaves the task outcome unresolved until checked. Push and compact surfaces lead to refreshed authorized state. Event schemas, socket adapters, Ktor plugins and versions remain open. D94 selects a separate [voice transport direction](#full-duplex-streaming-voice).

**Cross-surface continuity · [F97](REQUIREMENTS.md#q-frontend-continuity-and-preferences).** A user who submits from a shortcut, opens the dashboard and returns to the first surface on the same device should see a single task throughout. F77 also covers authorized progress on a second device.

1. The shared backend owns authoritative shared task state. Show optimistic changes as pending until acknowledged. When disconnected, label cached shared information stale with its last known time where available, or show unavailable if no permitted copy exists. Keep verified local results distinct from shared acknowledgment. Hide data that can no longer be shown safely.
2. On reconnect, reauthenticate, refresh permissions and fetch current authorized state. Reconcile pending changes by operation identity and version. Reject duplicate, older or wrong-scope events and recover missing updates before enabling consequential controls.
3. A ViewModel can submit a request but cannot grant permission or certify a result. Before dispatch, the trusted backend rechecks identity, device, workspace, policy, current instruction, arguments and any required approval and expiry. Reject obsolete or consumed approvals. Suppress duplicate submissions and competing claims so only one worker dispatches a given attempt. Workers recheck authority before effects. Local-only work requires independently verifiable local authority.
4. Reconcile uncertain provider effects before retry. A single accepted claim or a deduplicated event cannot prove exactly-once external execution. For example, if a calendar write loses its reply, mark the operation unverified on all authorized surfaces. Check the provider record. Report a verified event if found and block unsafe resends while the outcome remains uncertain.

### Language and regional preferences

**D54 · [F98](REQUIREMENTS.md#q-frontend-continuity-and-preferences) · E37.** Keep interface language, voice-command language, text conversation language and spoken response language independent. Separately store date and time formatting, display time zone, number formatting and currency preferences. Plan for Xcode String Catalogs, Android string resources with locale-aware formatting and localized Astro routes and content. Reject invalid formats or unknown zones and preserve prior values. If translation, recognition or speech output is unavailable, explain the limitation and offer a supported fallback. Preserve saved preferences and never reroute restricted audio. Clarify ambiguous dates, amounts and currencies before acting.

Render the same underlying amount and currency without silent conversion. A display preference cannot change an existing schedule's stored time zone, instant, recurrence or next occurrence. Require an explicit, validated F69 schedule edit for those changes. Keep synchronization within D39. Public language coverage, speech providers and mixed-language accuracy remain unverified.

## Native application screens

Setup exposes only registration and sign-in resources until authorized. Private screens require the authenticated owner, an authorized device and the applicable workspace and action grants. Apply D27 to offline access. Compact controls inherit the same restrictions.

| Screen | Purpose and actions | Access | Source of state | Loading | Empty | Error and recovery | Trace |
|---|---|---|---|---|---|---|---|
| Onboarding | Register, sign in, pair device and review permissions | Setup | Identity service, device registry and OS grants | Checking setup | Offer registration | Correct invalid details or resume failed pairing without duplicating registration | F01–F04 |
| Dashboard | Review daily priorities, open tasks and respond to suggestions | Private | Task and suggestion repositories | Refreshing overview | Offer a first command | Mark stale sections and refresh individually | F50–F54, F73–F77, F97 |
| AI agent | Speak, type, clarify, interrupt or correct work | Private | Scoped conversation, microphone and task state | Restoring conversation | Offer voice or text | On denied audio, stop capture and offer text | F05, F07–F12, F95–F98 |
| Tasks | Filter active, queued, scheduled and finished work, inspect results, reprioritize or cancel | Private | Task claims, attempts, schedules and evidence | Checking progress | Clear filters or assign work | Reconcile a lost reply before retrying | F33–F40, F73–F77, F90, F97 |
| Calendar | Review meetings and reminders, create or edit schedules | Private | Authorized calendars, schedules and runs | Loading occurrences | Offer scheduling | Correct invalid times and retain the last valid schedule | F66–F72, F98 |
| Projects and workspaces | Select context and group related work | Private | Workspace grants, projects and scoped tasks | Checking access | Offer project creation | Hide inaccessible context and return to an authorized workspace | F25–F28, F97 |
| Integrations | Search plugins, inspect scopes, connect or revoke | Private | Catalog, connection grants and compatibility | Checking capabilities | Show no matches | Block incompatible plugins or offer reauthorization for expired grants | F13–F20, F78, F82 |
| Personal memory | Inspect sources, correct, delete or disable memories | Private | Permitted memories, provenance and deletion status | Retrieving entries | Show no entries or disabled state | Mark pending deletion and reconcile before claiming removal | F42–F49, F94 |
| Devices | Pair, inspect availability, change route or disconnect | Private | Device registry and capability reports | Checking reachability | Offer pairing another device | Show last contact and recheck before rerouting | F04, F06, F55–F60 |
| AI models | Choose access mode, manage optional credentials and review usage | Private | Eligible routes, masked credential status and usage | Checking availability | Explain setup options | Remove an invalid route and request fresh authorization | F92–F93 |
| Activity history | Review or export authorized actions and outcomes | Private | Redacted user audit records | Retrieving history | Show no matching events | Flag missing records and retry the read within scope | F88–F89, NF58 |
| Approvals | Check exact operation and decide whether to allow it | Private | Current approval request, policy and task revision | Validating request | Show no pending decisions | Disable expired or superseded requests and reload current details | F80–F81, F86, F96–F97 |
| Settings | Manage identity, privacy, voice, language, autonomy, notifications and storage | Private | Scoped preferences, OS grants and enforced policy | Loading effective values | Show defaults | Explain denied changes and restore confirmed values | F03, F09, F78–F84, F87, F91, F94, F98 |

## Public website screens

**D30, D46–D47 · E29–E30.** Generate responsive, search-readable static pages initially with Astro, TypeScript, Tailwind CSS and reusable custom Astro components. Add native CSS for specialized styling and browser interactivity only when needed. Use approved public sources only. Exclude private data, credentials, authenticated agent actions and account or device management from pages, build inputs and interactive components. Keep core content and navigation usable while optional resources load or fail. Hosting, installer storage, signing and update mechanisms remain open.

| Screen | Purpose and actions | Access | Source of state | Loading | Empty | Error and recovery | Trace |
|---|---|---|---|---|---|---|---|
| Product homepage | Understand the product and navigate to guides or downloads | Public | Approved overview and links | Show text before media | Omit absent highlights | Keep navigation usable if media fails | D30, D46, NF39–NF42 |
| Product capabilities | Compare supported workflows and limitations | Public | Reviewed capability descriptions | Show section titles and summaries | Label undocumented areas | Fall back to verified text if examples fail | D46, D52, NF40 |
| Downloads | Choose a platform and read installation instructions | Public | Approved releases and artifact references | Show platform requirements | Mark unavailable releases | Disable broken links and direct to support without bypassing protections | D25, D50–D51, NF23, NF39–NF41, NF48–NF49 |
| Documentation | Read setup, usage and troubleshooting guides | Public | Published localized guides | Keep contents visible | Offer the topic index | Identify missing translations and link an available edition | D30, D54, F98, NF39–NF42 |
| Supported integration information | Check published compatibility and prerequisites | Public | Reviewed public catalog descriptions | Show capability legend | Clear filters or show no entries | Mark unknown support and link current guidance | D24, D37, F13–F14, NF40 |
| Release notes | Review changes and known issues by platform | Public | Published version history | Show version index | Explain no published releases | Return to the index if a version is missing | D25, D30, NF40 |
| Support | Browse FAQs and find help | Public | Approved help articles and contact information | Show common topics | Offer broader topics | Provide published contact instructions if a guide fails | D30, D46, NF39–NF42 |
| Applicable legal and privacy information | Read applicable policies and effective dates | Public | Approved dated policy texts | Keep document links visible | Flag missing required material and block publication | Restore the applicable approved text before release | D08, D30, NF17, NF40 |

## Interface states

These states describe what a person sees. Several may apply at once, such as an offline screen showing the last known status of a queued task. Only verified outcomes may appear as completed. Use text alongside visual cues.

| State | Visible behavior | Permitted action or recovery | Trace |
|---|---|---|---|
| Loading | Identify the pending read or request and any prior data | Wait or stop the read without submitting again | F74, F97 |
| Empty results | Show a successful query with no matches | Change filters or create an item when permitted | F13, F75 |
| Active execution | Show current step, location and measurable progress | Inspect or request cancellation | F35, F74 |
| Queued tasks | Explain the dependency, conflict or resource wait | Review priority or cancel accepted work | F35, F38–F41 |
| Waiting for a device | Name the unavailable resource and show independent progress | Wait, select an eligible route or cancel | F55–F60 |
| Waiting for approval | Show exact action, arguments, scope and expiry | Approve or reject the current request after revalidation | F80–F81, F86 |
| Offline functionality | Distinguish available local actions, pending changes, stale shared data and unavailable records | Perform locally authorized work or reconnect and refresh | F77, F94, F97 |
| Expired authorization | Identify the blocked scope without revealing credentials | Reauthenticate or reconnect and recheck the operation | F19, F82 |
| Provider quota exhaustion | Show the constrained route and delay if known | Queue or use a permitted alternative within budget and consent | F92–F93, NF66 |
| Partial completion | List verified effects separately from unfinished steps | Resolve only remaining dependencies or failures | F33–F34, F76 |
| Failed execution | Show the known failure, affected step and retained results | Fix the cause and reassess retry eligibility | F34, F90 |
| Cancelled tasks | Distinguish cancellation requested from confirmed stop and list completed effects | Check work already in flight and preserve history | F35, F88 |
| Uncertain external outcomes | Mark the effect unverified and block duplicate attempts | Reconcile with the provider or keep unresolved | F33, F90, F97 |
| Synchronization conflicts | Identify competing permitted versions without exposing other contexts | Refresh authority and resolve eligible edits explicitly | F28, F94, F97 |
| Recovery and retry | Show the prior attempt and reconciliation status | Recheck scope, version, approval and effect evidence before retry | F34, F90, F97 |

## Plugin and integration trust boundaries

D24 and D37 retain compatible MCP servers, direct APIs, native capabilities and trust-tiered integrations. The policy below is a conceptual refinement of D19, D24, D35–D37 and D62. It assigns roles and boundaries without fixing an SDK, package, isolation mechanism or new deployment unit.

```mermaid
flowchart LR
  Model["Model and agent orchestration"] -->|Untrusted tool proposal| Policy["Trusted policy and scoped approval"]
  Registry["Registry and capability discovery"] -->|Validated metadata and review tier| Policy
  Policy -->|Authorized operation and destination| Host["Trusted MCP host"]
  Policy -->|Authorized operation and destination| Direct["Official API or native adapter"]
  Policy -.->|Specific consent and viable fallback| Screen["Authorized native screen interaction"]
  Host -->|One scoped client for each selected server| LocalClient["MCP client for local connection"]
  Host -->|One scoped client for each selected server| RemoteClient["MCP client for remote connection"]
  subgraph External["Integration and provider boundary"]
    LocalClient <-->|Compatible local transport and limited data| LocalMCP["Compatible isolated local MCP server"]
    RemoteClient <-->|Audience bound remote requests and results| RemoteMCP["Compatible remote MCP server"]
    Direct <-->|Scoped credential and provider evidence| Provider["Supported official provider or OS capability"]
  end
  Host -->|Untrusted tool data and evidence claims| Validate["Trusted result validation and effect verification"]
  Direct -->|Untrusted provider replies and evidence| Validate
  Screen -->|Limited authorized outcome evidence| Validate
  Validate -->|Permitted context or verified outcome only| Model
```

**Discovery and execution.** Validate publisher, version, transport, schemas, credential audience, capability and isolation assumptions before enabling a route. Treat tool descriptions and returned messages, files, email and transcripts as untrusted data. Verify arguments against schema and current task intent, and evaluate execution and output separately. Review tier applies even to first-party connectors. Listing a tool or opening an MCP channel grants no access. Block incompatible, unreviewable or unauthorized routes as applicable. Record full, partial or unsupported capabilities rather than promising universal application coverage.

**Route selection.** After filtering by task scope, current user and device grants, privacy, provider restrictions, reliability, quotas and availability, prefer a suitable authorized MCP integration when it fits the operation. A direct official API or native capability remains eligible when it better satisfies those checks. Consider another approved integration where appropriate. Use graphical interaction only when specifically permitted, interruptible and justified by the task. Report unsupported if no permitted and reliable path meets the need.

**Credentials and trust.** Bind each credentials flow to its own resource and audience. A tool cannot use the application sign-in token, a device registration token or another connector’s provider credential as a downstream credential. Resolve protected secrets inside the trusted adapter, restrict the connection’s authority, and keep credentials and protected inputs out of model prompts, plugin logs and notifications. Recheck updates and revocations at discovery, dispatch and before each consequential effect. Close or invalidate stale sessions and require verified results before reporting external success. Untrusted plugins have no unrestricted internal database access.

| Enforcement boundary | Responsibility and excluded trust |
|---|---|
| Identity and sessions | Resolve trusted account, registered device and current session server-side. An owner ID in user parameters, a UUID, a wake word or a push notification confers no authority. |
| Admission and direct reads | Verify input structure, ownership, workspace, requested action, permitted response fields and budget. Check the same scope after reconnect and when recovering an existing task ID. |
| Policy and approvals | Deterministic policy enforces user, organization and platform rules. A model tool proposal is input. Approval applies only to its exact action, arguments, expiry and current plan revision. |
| Workers and native execution | Recheck current grant, task/dependency state, approval and cancellations just before each effect. Client capabilities require current OS permission and available hardware. A resumed client may need a fresh grant. |
| Plugins and providers | Validate metadata, argument and result shape, scope credentials and isolate plugins from unrelated local files, network destinations and datastore access. A provider remains authoritative for its records; an ambiguous reply requires reconciliation. |
| Cloud and local stores | Enforce repositories, tenant scopes, restricted roles and PostgreSQL RLS in the cloud. Protect native SQLite data via approved platform storage and credential controls and maintain placement and retention boundaries. No new secrets-management product is selected. |
| Visibility and diagnostics | Redact protected fields and credential material from WebSocket, push and logs. Pino and OpenTelemetry use scoped correlation and diagnostics. Keep user-visible execution history separate from operational telemetry. |

Read this map with [Security boundaries](#security-boundaries), [D34–D41 and D62](DECISIONS.md), and the planned [E07](TECH_STACK.md#experiments), [E17–E20](TECH_STACK.md#step-06-experiments), [E45](TECH_STACK.md#step-08-experiments), [E61–E62](TECH_STACK.md#step-09-experiments) and [E74, E81–E82 and E84](TECH_STACK.md#step-10-experiments). These records provide pending checks for connector isolation, role and object enforcement, reauthorization, device-side delivery and deterministic verification. Exact MCP version interoperation, native containment and credential-lifecycle details remain unresolved.

## Step 10 additional tools

These design boundaries extend Steps 06–09. D84–D95 retain current ownership, endpoint versioning, recovery requirements and month-one scope. Library, infrastructure and test choices remain at the status recorded in the [technology register](TECH_STACK.md#step-10-additional-tool-justification).

### Scoped caches and search

Use query plans, indexes and authorized SQLite reads first. Keep justified in-process caches bounded by size and lifetime. Store derived results eligible for reuse within the account, workspace and applicable source grants. Invalidate entries on changes to permissions, deletion, corrections and source state. Use current authority and the relevant source version before disclosure. A missing, stale or unavailable cache falls back to authorized reads, with unavailable status when authority cannot be verified. Shared cache selection requires measured multi-instance demand. See D84 and the [database scaling rules](#connection-budgets-and-scaling).

D87 extends the [memory retrieval design](#memory-retrieval-and-deletion). Combine PostgreSQL full-text search and pgvector for eligible records and use authorized connector search APIs where appropriate. Keep local-only data and derived indexes on the permitted device. Narrow each keyword and similarity search by ownership, workspace, permitted source and metadata. Recheck before showing results or sending them to a model. Correct or remove derivatives on deletion, retention expiry and revocation. If semantic retrieval is unavailable, fall back to eligible keyword or structured results. Any later dedicated index is a rebuildable derivative. Compare measured relevance, latency, resources and deletion propagation before adopting one.

### API delivery, durable events and notifications

D85 and D91 use versioned REST for ordinary interactions and canonical reads. Use focused aggregates when clients need related fields. WebSockets carry authorized interactive commands and live progress. Incremental model responses can use an appropriate stream, with server-sent events considered only for a demonstrated one-way use case. Route socket commands through the same scoped application services, durable acceptance and effect verification as REST. Bound message size, buffers and concurrent streams. Revalidate subscriptions and operations when grants change. After interruption, reauthenticate, reconcile authorized state over REST and resume eligible live delivery without repeating a task or approval. PostgreSQL current state and its committed execution history remain authoritative.

D86 introduces typed domain events for meaningful state changes. A pg-boss job asks a worker to execute work. A domain event describes a committed fact. Execution history records task outcomes and an audit record serves accountability. Commit an outbox record alongside the state change when delivery must survive a crash. Relay after commit, make handling idempotent and enforce order where the domain needs it. Detect abandoned delivery and reconcile from durable state. Keep the existing [task lifecycle](#task-lifecycle) and [external effect checks](#transaction-and-dispatch-rules).

D93 adds FCM as the selected background notification channel for compatible Android devices and retains native macOS notifications for local events. Use WebSockets for live delivery while connected. An FCM payload identifies a permitted prompt to refresh without exposing personal content, protected details or an approval credential. Bind delivery credentials to the authorized device, honor preferences and revoke stale registrations. If push is missing, late, repeated or unavailable, surface current authorized task and approval history when the app reconnects. Opening a message rechecks account, device, workspace and current approval state through REST. APNs remains deferred pending account and signing checks. This design specifies Firebase Cloud Messaging only for notifications and uses the existing backend for storage, authority and execution.

### Worker placement and container boundaries

D88 and D89 retain native client installation and the shared, feature-based monolith. Identity and permissions, orchestration, execution, plugins, models, memory, synchronization, voice, notifications and observability remain conceptual modules with explicit interfaces. Run a separate worker process where evidence supports resource or failure isolation. Share the queue, PostgreSQL and policy checks. Consider independent service extraction only for demonstrated scaling, deployment, ownership or fault-boundary needs. Keep database ownership and transaction rules unchanged.

Evaluate Docker-compatible environments for local backend services, development PostgreSQL, integration tests and selected workers or cloud workloads. Docker Compose is a candidate. Verify licensing, Intel and Apple Silicon image and dependency compatibility, maintained image sources, persistent data and recovery. Keep secrets outside images. Native apps use their existing build and distribution methods. Exact container runtime, packaging and deployment remain open.

### Native state and orchestration

D90 distinguishes six state lifetimes and authorities across feature and app scope. Temporary presentation state belongs to the surface or ViewModel. Voice-session state belongs to the active session. Cached data has a freshness and access boundary. Device-persistent data keeps its storage policy. PostgreSQL governs shared execution state. Pending synchronization stays visible until approved changes are reconciled. Shared repositories coordinate features within each app and keep account- or workspace-specific state from crossing scopes. Use the [existing authority rules](#personal-memory-and-synchronization) to resolve which path may read, submit or reconcile a change.

D92 keeps intent interpretation, task planning, model and device routing, policy, tool selection, execution state, cancellation, recovery and memory permissions within application-owned services. Provider or MCP adapters may add standard protocol support. They pass proposals, model output and tool arguments through trusted validation and policy. Choose an eligible route using data boundaries, authority, capability, quality, availability and cost. A failed adapter can fall back only to another eligible route. Preserve PostgreSQL and pg-boss as the durable execution foundation. Any library checkpoint needs to coexist with that authority and recover without a second task scheduler.

### Evaluation boundary

D95 compares plans, tool choices and model behavior with versioned synthetic or sanitized fixtures. Verify business rules, argument validity, grants, execution state and external outcome separately through deterministic checks and permitted provider evidence. Record model and prompt versions, workload, data provenance, permissions, equipment, cost and latency. Separate mocked tools and native fixture tests from isolated, separately authorized live trials. Keep raw data and traces within permitted evaluation boundaries. Use redacted OpenTelemetry observations for permitted measurements. Hosted evaluation remains optional and unselected. No project benchmark was run.

## Operations and verification

**D40 · Test boundaries.** Prioritize automation for authorization, handling of stale approvals, competing claims, duplicate effects, privacy and recovery. Combine unit, integration, end-to-end, security, AI evaluation, concurrency, offline and performance checks with manual compatibility trials on actual devices. Use synthetic data and controlled environments for consequential operations. E23 defines the planned coverage review.

**D41 · Diagnostics.** Separate user-facing activity history from technical logs. Keep local diagnostics scoped and sanitize permitted operational metrics before transfer. Track failures, latency, resource use and cost without routine collection of voice recordings, private conversations, confidential source code or screen recordings. Never log credentials. Collection and visualization infrastructure, access procedures and retention periods remain open.

**D67 · E50.** Introduce Pino for structured JSON logs and OpenTelemetry for traces and metrics incrementally. Correlate requests, tasks and operations with opaque identifiers. Allowlist and redact fields before export. Exclude secrets, headers containing credentials, message bodies, raw prompts and responses, emails, private files, audio and unfiltered provider payloads. Monitor queue backlog, retries, provider failures, voice responsiveness, task completion, token use and attributable costs. Keep necessary execution and security records in PostgreSQL with separate access and retention controls.

**D70 · Commercial scope.** The first 500 users are intended to receive introductory free access for feedback. Future subscriptions are planned. Prices, free duration and any lifetime entitlement remain undecided. Use metering for cost analysis and future subscription planning only. Billing is outside this milestone. The cohort sets no concurrency limit or product ceiling and provides no evidence of affordable capacity. Production costs are unknown.

**D42 · Deployment.** Start with one modular monolith (D28). Evaluate routine requests, persistent communication, delayed jobs and long-running work by duration, recovery, connectivity and resource needs. Use pg-boss for durable work. Choose the number, placement and isolation of active workers from measured workload needs. No microservices are approved. Measure contention and isolation under E11 and compare workload placement under E25. Monitor quotas and prevent charges within the ₹0 development and internal testing budget. Paid activation requires explicit owner approval.

## Conceptual deployment

This diagram shows the approved service and installation boundaries with unresolved placements labeled. API and worker roles belong to the same modular monolith. Running a worker separately does not select another service architecture or database.

```mermaid
flowchart LR
  WEB["Separate public Astro site<br/>hosting unresolved"]
  MAC["Installed macOS client<br/>Swift, native execution and SQLite"]
  AND["Installed Android client<br/>Kotlin, native execution and SQLite"]
  API["Shared Node.js and Hono backend<br/>API placement unresolved"]
  WORKER["Selective worker process or in-process role<br/>placement unresolved"]
  DB[("Provisional Aiven PostgreSQL<br/>application state, history, pg-boss and outbox")]
  DEV["Local backend and worker development"]
  DEVDB[("Local PostgreSQL<br/>isolated development records")]
  MODEL["Eligible hosted model services<br/>provider unresolved"]
  SaaS["Authorized app APIs or remote MCP servers<br/>connections conditional"]
  FCM["Firebase Cloud Messaging<br/>compatible Android devices only"]
  MACLOCAL["Native local macOS notifications"]
  WEB -->|"Public docs and installer downloads"| MAC
  WEB -->|"Public docs and installer downloads"| AND
  MAC <-->|"Authorized REST and WebSocket messages"| API
  AND <-->|"Authorized REST and WebSocket messages"| API
  API <-->|"Scoped transactions and committed progress"| DB
  WORKER <-->|"Durable claim, attempts and outcome evidence"| DB
  WORKER <-->|"Eligible model requests and responses"| MODEL
  WORKER <-->|"Authorized calls and provider evidence"| SaaS
  API -->|"Minimal refresh hint"| FCM
  FCM -->|"Device delivery signal"| AND
  MAC -->|"Local event and preferences"| MACLOCAL
  DEV <-->|"Local data and durable work"| DEVDB
```

The public site serves public material separately from native task ingress. Potential future account-related surfaces require separate review and cannot make the website an intermediary for native commands. Native apps use approved installation channels and local processing where supported. Hosted models and external integrations run only with authorized routes and data. Backend, website, worker, model hosting, regions and operational topology remain unresolved. Aiven remains provisional. Host limits, aggregate connection budgets, worker availability, backups, restores and actual costs remain unverified. Retain local PostgreSQL for development and the ₹0 development and internal testing budget. Additional cache, streaming, search or cluster infrastructure, GraphQL and independent microservices remain outside the initial dependency set.

### Privacy-aware observability

Use the existing Pino and OpenTelemetry choices under D41 and D67. Record opaque request, task, attempt and operation references so admission, worker claims and provider evidence can be correlated without logging payloads. Keep request tracing, scoped execution history and provider confirmation distinct. Technical diagnostics describe what the application observed, while an authorized outcome record retains the evidence needed to resolve a consequential operation. Limit diagnostic fields at capture and before export. Keep raw prompts, transcripts, credentials, source records, private files, provider payloads and local-only derivatives out of shared telemetry. Authorization applies to access, exports and retention. Correlation identifiers are metadata and confer no access. Collect queue delays, recoverable failure rates, executor availability and attributable usage where policy permits. No telemetry backend or retention duration is selected. E24 and E50 cover the planned redaction, access, evidence and instrumentation checks.

### Architecture verification coverage

These are [existing experiment records](TECH_STACK.md#experiments) and [planned later experiments](TECH_STACK.md#step-10-experiments), all pending. The failure matrix gives situation-specific coverage; the table traces the main boundary risks. Documentation examples and diagram checks supply no execution evidence.

| Boundary risk | Existing evidence plan |
|---|---|
| Admission, simultaneous duplicates, durable dispatch, lost acknowledgment and state ownership | D60, D64–D65 and D69. E16 races claims, E43 races matching and changed payloads including lost responses, E47 and E58 cover queue rollback and recovery, E48 checks state and history, and E52 traces durable 202 through scoped execution. E75 covers outbox delivery after commit and duplicate consumption. |
| Identity, action scopes, plugin isolation and database ownership | D34–D37, D62, D77 and D92. E07, E17–E18, E20, E45, E61–E62 and E81 cover protocol compatibility, denied and revoked access, cross-tenant rows and pooled context, adapter boundaries and trusted dispatch. |
| Device reachability, offline edits, data placement and deleted copies | D18, D23, D27, D39 and D73. E01, E06, E10, E12, E22, E56, E69–E70 and E79 cover local eligibility, actual hardware, restart, privacy, reconnect and stale replicas. |
| Communication recovery, notifications and voice interruption | D31, D43, D66 and D85, D93–D94. E14, E26, E49, E74, E82 and E83 cover replay, disconnect, grant refresh, disabled delivery, correction and interrupted audio. |
| Parallel, scheduled and long-running work | D21, D32, D61, D64 and D89. E04, E15, E44, E47, E71 and E78 cover bounded concurrency, scheduling, queue recovery, shared connections and independent workers. |
| Public distribution, recovery and observability | D25, D41–D42, D67, D72 and D79. E08, E13, E24–E25, E50, E54–E55 and E65–E66 cover signing, public/private boundaries, deployment constraints, sanitized diagnostics, plan eligibility and restore before safe resumption. Preserve NF62–NF64. |

**Proposed verification gaps for owner review.** Once an exact Calendar adapter is selected, consider a provider-specific E52 fixture for a committed write with lost response, delayed visibility and overlapping event IDs across calendars. The existing E43/E52 exercise analogous generic paths. Real provider semantics remain unverified. Once MCP versions and transports are selected, consider explicitly testing audience-bound tokens across remote connector and upstream scopes within the intent of E07/E20/E81. These are review notes without new experiment IDs or execution authorization. The separate BullMQ PostgreSQL extension proposed in Step 11 remains unapproved and outside E47.

## Open design questions

Actual worker placement, application hosting, data residency, authentication mechanisms, live event and audio framing, stream and session adapters, models, queue adapter compatibility, retry limits, provider reconciliation, conflict resolution, verified OS and hardware coverage, dependency and toolchain versions, wake-word design, APNs account and signing prerequisites, distribution setup, plugin isolation, retention and production budget need review. Aiven eligibility, plan limits, recovery options, connection budgets, encryption details, embedding compatibility and production capacity remain unverified. See [technology choices](TECH_STACK.md), [requirements](REQUIREMENTS.md) and [decisions](DECISIONS.md).

## Step 13 conceptual data model

**Owner-approved conceptual design.** This expands the approved [data model](#data-model), [authority matrix](#data-authority-and-synchronization-matrix) and [task lifecycle](#task-lifecycle). It defines what must stay true as records change. The names, keys and examples describe logical records. Physical tables, indexes, retention periods and implementation remain open. No new decision, experiment, acceptance criterion or month-one commitment follows. See the [alternatives and sources](TECH_STACK.md#step-13-data-modelling-evidence) and [requirement mapping](REQUIREMENTS.md#step-13-data-model-traceability).

| Domain | Concepts | Relationship view |
|---|---:|---|
| A · Identity, accounts and devices | 5 | [Identity and grants](#identity-and-grants) |
| B · Integrations, plugins and permissions | 3 | [Identity and grants](#identity-and-grants) |
| C · Projects and interactions | 3 | [Project context](#project-context) |
| D · Planning and execution | 10 | [Task records](#task-records) |
| E · Scheduling and notifications | 3 | [Occurrences and delivery](#occurrences-and-delivery) |
| F · Personal memory | 3 | [Provenance and retrieval](#provenance-and-retrieval) |
| G · Cross-device synchronization | 2 | [Synchronization and accountability](#synchronization-and-accountability) |
| H · Audit and resource usage | 2 | [Synchronization and accountability](#synchronization-and-accountability) |

**Counting and reuse.** The 31 entries below refine earlier concepts. Integration becomes `plugins` including built-in adapters, Permission becomes `capability_grants`, Dependency becomes `step_dependencies`, Attempt becomes `execution_attempts`, Approval becomes `approval_requests` and Memory becomes `memory_items`. Singular names such as Task and Device map directly to their plural entries. Keep six other [existing concepts](#data-model) alongside these entries. Agent belongs to one user with one active agent per account. Workspace belongs to one user. Conversation belongs to a workspace and Message to a conversation. A retained conversational turn can supply the interaction's message without storing the content twice. Suggestion remains a scoped recommendation with feedback. ScheduleRun represents an occurrence. None of these names creates another account type, job queue or mandated table.

### How to read the specifications

- **Ownership and keys.** U means a required `user_id` reference to users. W adds a required `workspace_id` to that user's Workspace. Each child carries its scope even where a parent also fixes it. An account-scoped child of a workspace parent must include that workspace when referring to it. Account-wide records have no implicit right to workspace data. User-owned keys and unique tuples include their indicated scope unless explicitly global. Catalog keys are system-wide. A device-qualified record also binds the same user's device.
- **Fields and cardinality.** The first column gives the logical primary key. Prefer UUIDv7 for generated IDs under D76. Composite keys represent natural relationships or versions. Required references and fields are non-null. A question mark marks an optional field or reference, subject to the stated conditions. Each child has one parent per required reference and zero or one per optional reference. Each parent can have zero to many children unless a uniqueness rule or lifecycle guard narrows that range. Matching parent tuples must be unique. Times are UTC instants, versions increase under a guarded write, and expiry follows creation. Keep identifiers, status, versions, scope and uniqueness relational. Reserve selective schema-validated JSONB for variable details such as manifest options.
- **Placement.** Cloud means shared backend authority in PostgreSQL. Local means the originating device controls the record. Hybrid identifies the split in the last column. All personal records are private with access limited to their purpose. A protected reference resolves only through an authorized boundary. No ordinary row, notification, response, history entry or diagnostic exposes raw tokens, credentials or provider keys. The [lifecycle rules](#retention-revocation-and-recovery) apply to every entry.

### A · Identity, accounts and devices

| Logical entity and PK | Owner and parent keys | Required fields and optional detail | Uniqueness and validity | Authority, privacy and deletion |
|---|---|---|---|---|
| `users` · user_id | Personal account root, no FK | Account state, created_at, policy version, deactivated_at? | Globally unique account ID. Only active accounts can start work | Cloud identity. Block access on deactivation, erase eligible profile data on deletion |
| `auth_identities` · identity_id | U | Trusted issuer, subject, binding state, verified_at, display hint? | Globally unique issuer + subject for a verified binding. Verify issuer, subject and linking authority before attach. Email alone is insufficient | Cloud, restricted identity metadata. Disable on unlink, remove the binding safely |
| `devices` · device_id | U | Platform, paired identity reference, pairing state, capability version and set, availability, last_seen?, revoked_at? | Unique active pairing per device identity. Require verified pairing. Treat expired heartbeat evidence as unknown | Cloud registration, device reports its own capabilities. Minimize fingerprints, revoke then clear obsolete metadata |
| `auth_sessions` · session_id | U, device_id, identity_id? | Principal kind, protected verifier reference, issued_at, expires_at, revoked_at? | Unique session handle. User login requires its bound identity. Device session requires current pairing and device proof. Neither can outlive revocation | Cloud session authority, protected native proof. Invalidate first, expire and purge verifier material |
| `user_preferences` · user_id | U also serves as PK | Version, privacy, autonomy and model selection rules, notification preferences, interface, voice-input, conversation and spoken-response languages, region, display zone, provider key reference? | Zero or one shared profile per user. Validate independent settings, defaults and allowed models. A key reference must resolve for that account and intended provider | Hybrid, eligible shared values in cloud and private overrides local. Delete overrides and detach protected references on reset or withdrawal |

For first pairing, verify a short-lived user enrollment proof separately before issuing an ordinary device-bound session. Enrollment alone grants no task, sync or integration access. An external login, registered device, application connection and model-provider credential answer different questions. A user's optional provider key cannot establish agent identity. An authenticated session still needs current workspace, resource and action permission. Preference edits alone cannot reschedule existing work.

### B · Integrations, plugins and permissions

| Logical entity and PK | Owner and parent keys | Required fields and optional detail | Uniqueness and validity | Authority, privacy and deletion |
|---|---|---|---|---|
| `plugins` · integration_id | System catalog or local device_id for private discovery | Origin, publisher, plugin key, manifest version, digest, declared capabilities, trust and review state, signature evidence? | Unique origin + publisher + key + version within catalog. Pin each immutable version and reject a digest mismatch. Require review for changed capabilities | Hybrid, publish only approved catalog metadata. Local discoveries stay local. Retire unsafe versions, restrict removal while referenced |
| `connections` · connection_id | W, integration_id, device_id? | Approved external account or local installation reference, route, granted provider scopes, status, version, protected credential reference?, expiry? | One active binding per integration, target account, route and applicable device in W. Require that device for a local binding. Recheck compatibility and account on upgrade | Hybrid, cloud bindings at backend, local-only bindings on device. Revoke access, detach secrets and purge cached content on disconnect |
| `capability_grants` · permission_id | W, connection_id? or device_id?, project_id? | Grantee, target kind, resource selector, operation, restrictions, decision, version, issued_at, expires_at?, revoked_at? | Exactly one typed target. One current rule per normalized grantee, target, project scope, resource, operation and policy layer. Validate scope against provider and OS limits, deny conflicts safely | Hybrid, shared policy in cloud and local enforcement on device. Revoke immediately at authority, invalidate derived permissions, limit evidence |

Treat an absent project scope as a distinct scope for uniqueness, never as a wildcard granted by a missing key. For a local plugin grant the connection itself identifies the device. A device grant addresses a native capability directly. Enforce the exclusive target with constrained nullable keys or typed subrecords and matching owner constraints. Discovery, installation and trust review confer no right to read or act.

#### Identity and grants

```mermaid
erDiagram
    users ||--|| Agent : "active agent"
    users ||--o| user_preferences : "shared settings"
    users ||--o{ auth_identities : links
    users ||--o{ devices : "cloud registration"
    devices ||--o{ auth_sessions : binds
    auth_identities |o--o{ auth_sessions : "user login"
    users ||--o{ Workspace : owns
    Workspace ||--o{ connections : "authorized scope"
    plugins ||--o{ connections : "pinned version"
    devices |o--o{ connections : "local route"
    connections |o--o{ capability_grants : "connection target"
    devices |o--o{ capability_grants : "device target"
```

The two optional grant edges form an exclusive choice. A local catalog entry is visible only to its authorized device. Diagrams omit repeated ownership keys and secondary references for readability. The specifications govern conditional constraints.

### C · Projects and interactions

| Logical entity and PK | Owner and parent keys | Required fields and optional detail | Uniqueness and validity | Authority, privacy and deletion |
|---|---|---|---|---|
| `projects` · project_id | W | Name, state, version, description? | Unique ID. Equal display names never merge projects. Validate active scope | Hybrid, cloud for shared projects, private details local. Archive or unlink, erase per policy |
| `project_resource_links` · project_id + connection_id + kind + resource_key | W, project_id, connection_id | Resource kind, canonical provider or local key, permitted purpose, state, label? | Composite PK prevents duplicate links. Check resource exists under that connection and is permitted for that project | Hybrid, store only allowed references. Remove on unlink, purge scoped projections without deleting provider data |
| `interactions` · interaction_id | W, device_id?, project_id?, conversation_id?, message_id? | Channel, actor, captured_at, consent and retention class, authorized context, content reference?, correction target interaction_id? | Unique turn ID. Message must belong to the specified conversation. A correction must address an earlier in-scope turn. Bind native input to a device | Hybrid, transient audio by default. Keep only permitted turn metadata or content and expire separately from tasks |

#### Project context

```mermaid
erDiagram
    Workspace ||--o{ projects : contains
    projects ||--o{ project_resource_links : selects
    connections ||--o{ project_resource_links : "scoped resource"
    Workspace ||--o{ Conversation : scopes
    Conversation ||--o{ Message : contains
    Conversation |o--o{ interactions : context
    projects |o--o{ interactions : limits
    interactions |o--o{ task_admissions : originates
    task_admissions ||--o| tasks : "root only"
```

A connection plus a resource kind and canonical key identifies a GitHub repository, Slack channel, VS Code workspace or calendar. The junction permits several resources per project and several projects per resource. It grants no additional access. Filter retrieval by current project, workspace, account and source grants even when two projects share a channel. One interaction can request several independent tasks through separate submission keys. An ephemeral interaction can be represented by a minimal authorized reference. Neither a transcript nor a recording becomes memory by default.

### D · Planning and execution

| Logical entity and PK | Owner and parent keys | Required fields and optional detail | Uniqueness and validity | Authority, privacy and deletion |
|---|---|---|---|---|
| `task_admissions` · admission_id | W, interaction_id?, device_id?, schedule_id? | Stable request key, operation kind, canonical content fingerprint and format version, acceptance time, origin | Preserve unique user + request key across device retries. Bind operation, workspace, origin and material context into the comparison. Require a valid source for the origin | Cloud for shared acceptance. Restrict fingerprints, minimize request content, preserve only permitted retry evidence |
| `tasks` · task_id | W, admission_id, agent_id, project_id?, conversation_id?, parent_task_id? | State, version, accepted_at, route, active plan revision?, priority, waiting reason?, cancellation intent?, result reference? | At most one parentless root per admission. Descendants share admission and agent, no parent cycle. Active revision must belong to this task. Guard all transitions | Cloud shared authority. Restrict results to scope, trim payloads before eligible history and reconciliation evidence |
| `task_plans` · plan_id | W, task_id, correction interaction_id? | Revision, plan digest, policy version, created_at, disposition, explanation? | Unique task + revision. At most one current revision. Freeze published content and retain supersession history | Cloud for shared plans. Minimize parameters, redact obsolete payloads after recovery needs |
| `task_steps` · step_id | W, task_id + plan_id, connection_id?, device_id?, operation_id? | Step key, action, route, target scope, immutable argument template digest, state, version, resolved digest?, validated parameter reference?, checkpoint? | Unique plan + step key. Match task and plan. Require the relevant connection or native target and bind an effect before a consequential dispatch | Cloud for shared state. Keep local parameters private. Expire working material after execution or recovery |
| `step_dependencies` · plan_id + prerequisite_id + dependent_id | W, plan_id and two step keys in that plan | Required result predicate, input mapping? | Unique directed edge. Reject self-edges and any path back to the prerequisite. No cross-plan references | Cloud graph. Minimize input references, remove owned edges with an eligible plan |
| `execution_attempts` · attempt_id | W, step_id, device_id?, operation_id? | Attempt number, worker or device claim, claim version, route, start, outcome, end?, error class?, evidence reference? | Unique step + attempt number. Single current claimant. Local attempts require the authorized executing device. Match any effect to the step | Cloud for shared attempts, local receipt for native work. Retain bounded diagnostic and outcome evidence |
| `action_effects` · operation_id | W, task_id, connection_id? or device_id? | Logical action key, target, canonical effect digest, verification state, recorded_at, provider correlation?, external ID?, verified_at?, evidence? | Unique task + logical action key across revisions. Bind exactly one authoritative target. Require matching evidence for verified results | Cloud ledger for permitted shared operations, local for private effects. Provider owns external truth. Minimize retained correlation |
| `approval_requests` · approval_id | W, task_id + plan_id + step_id, applicable permission_id, operation_id?, deciding session_id? | Revision, action, exact scope, argument digest, policy version, expiry, decision state, decided_at?, consumed_at? | Unique request ID and at most one open request per step, digest and policy revision. Validate deciding identity and one-use consumption | Cloud for shared decisions. No reusable proof in clients. Invalidate immediately, minimize retained decision evidence |
| `task_events` · event_id | W, task_id, plan_id?, step_id?, attempt_id?, operation_id?, approval_id? | Task-local ordinal, task version, actor kind and scoped identity, action, UTC time, outcome, prior and next state where applicable, reason? | Unique task + ordinal. Every supplied reference must resolve to that task and applicable revision. Append once per transition identity | Cloud history. Minimize user-visible evidence, protect retained facts against mutation, redact or erase under policy |
| `outbox_events` · outbox_id | W, one typed source such as event_id or memory_id + version | Event type and schema version, destination, delivery key, created_at, delivery state, retry time?, sent_at? | Unique source event + purpose + destination. Constrain each type to its validated source or scoped deletion marker. Deduplicate on consumption | Cloud internal handoff. Use minimal scoped identifiers, retire after acknowledged processing and replay window |

#### Task records

```mermaid
erDiagram
    task_admissions ||--o| tasks : "shared root in cloud"
    tasks |o--o{ tasks : "parent of"
    tasks ||--o{ task_plans : revises
    task_plans ||--|{ task_steps : contains
    task_steps ||--o{ step_dependencies : prerequisite
    task_steps ||--o{ step_dependencies : dependent
    task_steps ||--o{ execution_attempts : tries
    task_steps ||--o{ approval_requests : gates
    tasks ||--o{ action_effects : identifies
    action_effects |o--o{ task_steps : "across revisions"
    action_effects |o--o{ execution_attempts : reconciles
    tasks ||--|{ task_events : records
    task_events |o--o{ outbox_events : publishes
```

- **Admission.** Keep the draft and stable key until acceptance is known. In one commit record an eligible admission and exactly one root, initial history and durable dispatch intent. The admission edge shows only roots. Children reference their parent and the same admission. The diagram's upper bound permits a retained admission without a live root after policy cleanup. Reject a duplicate root even if the parent key is null. On a collision reauthorize before returning the original result. Reject changed content or scope without leaking a different workspace. Resolve relative dates against the original context. If the original outcome cannot safely be established, stop for reconciliation. The [post-deletion evidence question](REQUIREMENTS.md#proposed-review-list) remains open.
- **Planning.** Publish a nonempty plan with both dependency endpoints constrained by plan ID. Serialize graph publication under a task version guard and validate the entire resulting graph for cycles. Two individually valid edits can together close a cycle. Independent branches can run concurrently within quotas and resource locks. A dependent must wait for verified required inputs. Bind tentative work to its current revision. Partial speech permits only eligible safe work under F95. Ambiguity blocks consequential dispatch.
- **Effects.** Model one consequential unit per writing step. Split multiple creates into separate operations. Reads need no effect. Establish the effect intent under the task before binding a step to it. Several revisions may reference the same operation only for the same logical action, account, target and material digest. Do not infer identity merely from identical arguments. A changed write needs a distinct operation. First resolve any overlapping uncertain predecessor. Each retry has a new attempt, never a fresh identity to evade an uncertain result.
- **Authority.** For F96 invalidate superseded work, unused approvals and pending dispatch eligibility. Bind each approval to the exact resource, external account, arguments, revision, expiry and current grant. Require the resolved digest to match on the step, approval and effect before a gated write. A retained operation ID cannot transfer an approval to another revision. Report completed effects truthfully. A compensating change is a separately authorized operation. Cancellation requests do not prove a stop. Job delivery via the independent pg-boss interface, worker return, provider acceptance and verified result are separate facts. Outbox records hold committed publication intents only. No second job queue or exactly-once external guarantee follows.

### E · Scheduling and notifications

| Logical entity and PK | Owner and parent keys | Required fields and optional detail | Uniqueness and validity | Authority, privacy and deletion |
|---|---|---|---|---|
| `schedules` · schedule_id | W, agent_id, project_id?, trigger connection_id? | Trigger kind and definition, IANA zone, version, status, recovery rule, next eligible UTC instant?, prior occurrence? | Unique ID. Validate one-time instant, recurrence or authorized event predicate by kind. Suppress obsolete versions | Cloud for shared schedules. Minimize trigger content. Disable future runs before retiring, protect run history |
| `notifications` · notification_id | W, device_id, event_id or approval_id, endpoint_id? | Purpose, channel, deduplication key, state, created_at, expiry?, delivery evidence?, read_at? | Unique source + purpose + device + channel. Validate endpoint belongs to device. Require separate evidence for a read | Hybrid, cloud intent and local presentation. Minimize preview, respect preferences and clear expired items |
| `device_notification_endpoints` · endpoint_id | U, device_id | Channel, app environment, protected handle reference, generation, status, rotated_at? | One active generation per device, environment and channel. Prevent reuse of a live destination across owners | Cloud protected routing metadata for eligible remote delivery. Invalidate on rotation, logout or revocation and erase handles |

#### Occurrences and delivery

```mermaid
erDiagram
    Workspace ||--o{ schedules : owns
    schedules ||--o{ ScheduleRun : generates
    ScheduleRun |o--o| tasks : "admitted occurrence"
    devices ||--o{ device_notification_endpoints : registers
    devices ||--o{ notifications : destination
    device_notification_endpoints |o--o{ notifications : "remote route"
    task_events |o--o{ notifications : "task signal"
    approval_requests |o--o{ notifications : "approval signal"
```

Reuse ScheduleRun (`run_id`, W, `schedule_id`, occurrence key, evaluated schedule version, intended instant or trigger ID, outcome and linked `task_id` for an admitted run). Enforce unique schedule + canonical occurrence identity and at most one run per admitted root. A skipped occurrence records its reason without fabricating a task. Serialize eligibility checks, occurrence reservation, admission and advancement of the due pointer. Retries use the same identity. A version change alone must never manufacture a second occurrence. Explicit schedule edits must resolve overlap with already reserved runs.

Preserve the authored local wall time, IANA zone and recurrence. Resolve missing or repeated daylight-saving times by an explicit policy, record the chosen UTC instant and distinguish intended repeated slots. Event retries use a stable source occurrence identity. Apply F72 to missed executions. Keep display-zone changes independent under F98. One notification uses exactly one typed source. FCM acceptance or delivery cannot establish user receipt, reading, approval or task success. Use authorized REST recovery after missed hints. macOS local notifications need no remote endpoint.

### F · Personal memory

| Logical entity and PK | Owner and parent keys | Required fields and optional detail | Uniqueness and validity | Authority, privacy and deletion |
|---|---|---|---|---|
| `memory_items` · memory_id + version | W, project_id?, previous version? | Kind, protected value or deletion marker, sensitivity, allowed destinations, learning basis, retention rule, eligibility, effective_at, confidence?, last_verified?, expires_at? | Stable ID and unique versions. One current version per ID. Validate predecessor, purpose, consent, expiry and sources before use | Hybrid, origin controls local-only data. Exclude on correction, revocation, expiry or deletion. Purge old content and derivatives |
| `memory_sources` · source_id | W, memory_id + version, typed connection_id, task_id, interaction_id or explicit contributor user_id | Source kind, scoped locator, permission basis and version, observed_at, revoked_at? | Unique item version + typed origin + locator. Exactly one matching source branch. Validate provenance and continuing authority | Same or stricter placement than source. Minimize excerpts, disable dependent uses and purge stale references |
| `memory_embeddings` · memory_id + version + configuration key | W, exact memory version | Embedding model and configuration identity, derived vector, generated_at, eligibility, invalidated_at? | One representation per version and configuration. Check compatibility, allowed destination and current source version before publish | Derived only, inherits all restrictions. Exclude with source, purge stale vectors and regenerate only when permitted |

#### Provenance and retrieval

```mermaid
erDiagram
    Workspace ||--o{ memory_items : scopes
    projects |o--o{ memory_items : narrows
    memory_items ||--|{ memory_sources : "active provenance"
    connections |o--o{ memory_sources : "authorized app"
    tasks |o--o{ memory_sources : "assigned task"
    interactions |o--o{ memory_sources : "permitted turn"
    users |o--o{ memory_sources : "explicit input"
    memory_items ||--o{ memory_embeddings : "inherits placement"
```

Each item here represents a version. Every usable version has at least one valid source. A deletion marker carries no searchable value. Explicitly supplied information must be attributable to the owner. Automatic learning uses only authorized connected applications, assigned tasks and prior permitted interactions, with explicit feedback distinguishable from inference. Disabling learning prevents new persistent memories. If any required source becomes invalid, block the affected version, re-evaluate surviving evidence and publish a permitted replacement only if justified.

Apply scope, freshness, sensitivity and destination checks to structured lookup, PostgreSQL full-text search, pgvector candidates, local retrieval, summaries and model context. Recheck at return and before use. Restrict candidate generation so scores, snippets, counts and errors cannot reveal forbidden data. A preference may need no embedding. Embedding provider, dimensions, ranking, HNSW parameters and local retrieval libraries remain open.

### G · Cross-device synchronization

| Logical entity and PK | Owner and parent keys | Required fields and optional detail | Uniqueness and validity | Authority, privacy and deletion |
|---|---|---|---|---|
| `sync_changes` · change_id | U or W per stream, typed scoped source key or tombstone | Stream, authorization epoch, committed position, entity kind and key, entity version, change kind, recorded_at, permitted projection? | Unique stream + epoch + position. Deduplicate same entity version and change kind. Reject cross-scope or unknown types | Cloud change history for eligible data. No local-only content. Compact markers only with safe recovery for stale clients |
| `device_sync_cursors` · device_id + stream + epoch | U, device_id, corresponding workspace for W stream | Acknowledged position, snapshot generation, applied_at, last contact? | One checkpoint per device and scoped stream generation. Acknowledge only contiguous evaluated pages. Reject regression, forged progress and foreign epochs | Hybrid, local durable applied position and cloud acknowledgment. Revoke on unpair, expire with forced resnapshot |

Use closed variants for an account preference, workspace task, schedule or eligible memory version. Each live variant has a validated matching parent key and owner. A tombstone carries the same typed identity, scope and version with no private value. Replace expiring live references with markers or compact affected ranges safely before deleting referenced rows. A type string plus an unchecked ID is insufficient.

**Proposed commit-safe cursor.** If writer A allocates 41 and pauses while B commits 42, a reader that advances to 42 can miss 41 forever. Ordinary sequences, UUIDs and device clocks are unsafe as sole checkpoints. Instead, lock a transactional counter on the existing scoped stream authority before assigning positions. All publishing writers for that stream follow the same path. Advance the counter and append the change with the business update in one transaction. Hold the lock through commit. A rollback publishes neither change nor increment. For multiple streams take locks in a fixed order. This serializes writers within each stream and may introduce contention.

Read a consistent snapshot and its high-water mark together. Deliver ordered bounded pages beyond that mark under fresh authorization. Bind the opaque continuation to owner, workspace where applicable, device, policy epoch and evaluated range. Use a server-issued acknowledgment boundary so filtering reveals no skipped records. Revoke prior continuations on scope changes. Purge disallowed copies and rebuild a permitted snapshot on epoch change, gap, compacted cursor or restore. Merge pending local edits against base versions only after revalidation. A deletion or revocation blocks stale resurrection. Surface incompatible edits for resolution. Test contention, lock ordering, crash windows, snapshot isolation, grant changes during paging and long-offline recovery before adopting this protocol.

### H · Audit and resource usage

| Logical entity and PK | Owner and parent keys | Required fields and optional detail | Uniqueness and validity | Authority, privacy and deletion |
|---|---|---|---|---|
| `audit_events` · event_id | U or W for personal actions, restricted system scope for platform-only events. Actor user_id, device_id or registered service identity, task_id?, step_id?, permission_id?, operation_id? | Source action identity, audit purpose, actor kind, action, resource class and scoped reference, UTC time, policy result, outcome, reason?, correlation? | Unique source action + audit purpose per scope. Validate actor kind and all links. System actor cannot erase tenant scope | Cloud protected audit or local for private activity. Restrict readers, preserve integrity during retention, expire minimized evidence |
| `model_usage` · usage_id | U or W, interaction_id?, task_id?, attempt_id?, executing device_id? | Invocation key, accounting component, selected model configuration, route, usage evidence status, observed_at, counts and units?, elapsed time?, amount and currency?, rate source and date? | Unique invocation + accounting component. Require an authorized context. Check attempt against task, nonnegative measurements and cost basis. Reconcile late corrections once | Hybrid, local-only metrics stay local. Retain permitted minimal attribution, aggregate or erase under policy |

#### Synchronization and accountability

```mermaid
erDiagram
    users ||--o{ devices : owns
    devices ||--o{ device_sync_cursors : "local checkpoint"
    users ||--o{ sync_changes : "eligible cloud stream"
    Workspace |o--o{ sync_changes : "workspace changes"
    Workspace |o--o{ device_sync_cursors : "scoped position"
    tasks |o--o{ audit_events : "task context"
    devices |o--o{ audit_events : "device actor"
    users |o--o{ audit_events : "personal scope"
    users ||--o{ model_usage : attributes
    execution_attempts |o--o{ model_usage : "execution call"
    interactions |o--o{ model_usage : "direct call"
```

Cursors address a prefix of a scoped stream. They have no permanent FK to one change that may later be compacted. Capture denials, permission changes, sensitive plugin actions and effect verification separately from personal task history and Pino/OpenTelemetry diagnostics. Attribute a background action to the service principal and record the authorizing context separately. Preserve known provider-reported usage and distinguish estimated values with dated pricing provenance. Unknown cost, quantity or latency stays unknown. No prompt body, document, audio, secret, raw provider payload or inferred price belongs in these records. D70 billing remains outside this work.

### Native storage and reconciliation

Use SQLite through GRDB on macOS and Room on Android under D73. The following are local representations of the model and supporting device state. A reference into another database is an opaque identifier checked by the authenticated backend. No network-spanning foreign key exists. Neither native app connects directly to cloud PostgreSQL.

| Device record | Local identity and relationships | Authority and permitted movement |
|---|---|---|
| Account and device binding | Account + paired device, identity proof reference and registration version | Cache the cloud binding. Device holds local proof. Reauthenticate on reconnect and quarantine a revoked binding |
| Task view | Account, workspace and task + last authoritative version | Authorized cloud projection. Show stale, unavailable or pending state until refreshed. Never infer completion from cache |
| Pending operation | Scoped device + stable request key, base version, fingerprint and local status | Local pending intent. Replay only allowed changes after revalidation. Keep unresolved conflicts visible |
| Execution receipt | Device + operation and attempt, observed time, scoped evidence | Locally authoritative observation. Submit permitted evidence for reconciliation before changing shared status. A local receipt cannot establish provider truth by itself |
| Personal memory | Scoped local memory ID and version, expiry and eligibility | Local-only content, corrections and deletion state remain here. Only separately eligible content may synchronize |
| Provenance | Local FK to exact memory version and typed permitted origin | Enforce source restrictions on every use. Keep private locators off cloud |
| Retrieval structures | Local memory version + configuration | Optional rebuildable search data. Remove on invalidation. Restricted vectors, indexes and summaries never leave device |
| Checkpoint | Device + stream + epoch + applied position | Commit with projections and tombstones, then acknowledge via backend. Rebuild safely after a gap |
| Preferences | Account + device + setting, base version | Local overrides stay local. Version eligible shared edits and reconcile against cloud values |
| Protected handles | Owner, device and purpose + opaque key reference | Resolve through Apple Keychain or Android Keystore-backed protection as appropriate. Never sync secret material or device handles |

Require same-store FK checks, protected local storage, isolation on account switch and reviewed upgrades. Verify enforcement on every relevant SQLite connection and after migration or reopening, including failed orphan inserts, invalid deletes and rollback on both platforms. Neither wrapper alone establishes these results. A capable device may do locally authorized work offline. Queue work requiring missing resources or fresh shared authority. Eligible cloud work remains independent of laptop availability.

### Atomic changes and recovery

Each row describes a proposed atomic unit within one store. On a failed guard or write roll back the unit. Use expected versions or short row locks, deterministic lock order and bounded retries with fresh reads after a conflict, deadlock or serialization failure. On unknown commit, recover by stable key before resubmitting. Revalidate policy, claim, cancellation and revision at each dispatch. No transaction spans a model call, a human wait, a device or a provider.

| Boundary | Commit together | Failure or retry rule |
|---|---|---|
| Admission | Unique admission, root, initial version and event, required dispatch intent | Return only after commit. Concurrent losers recover by scoped key and fingerprint |
| Plan publication | Guard task version, write revision, steps, graph, active pointer and history | Reject wrong-plan edges, missing inputs and cycles. Reload on collision |
| Material revision or correction | Supersede previous plan, invalidate approvals and queued eligibility, record revision and reason | Stale workers cannot advance state. Reconcile in-flight effects and retain late evidence |
| Status change | Check allowed transition and current claim, update step and task version, append ordered history and required publication intent | Reject stale writers and repeated transition identities |
| Approval decision | Record authorized decision, task history, audit and, on approval, durable wakeup for an eligibility check | Denial creates no execution intent. A wakeup carries no authorization |
| Dispatch after approval | Revalidate scope, expiry and revision. Consume approval once with the exact effect binding, claim, attempt, dispatch intent and history | Reject concurrent reuse. Reconcile uncertain dispatch before resuming |
| Permission revocation | Advance grant and policy versions, deny affected claims and approvals through that version, append audit and cleanup intent | Stop future use at authority immediately. Recheck delayed jobs, caches and sessions even during cleanup |
| Effect verification | Persist correlated evidence, attempt result, affected step and parent state, history, required audit and notification intent | Preserve uncertainty until verified. Late evidence cannot overwrite a newer plan or authorize another write |
| Memory correction | Version the correction and provenance, exclude prior version and derivatives, enqueue permitted refresh and sync change | Reject stale index publication or conflicting edits. Never serve obsolete content while rebuilding |
| Memory deletion | Disable active use and derived access, persist scoped marker, change and purge intent | Retry cleanup idempotently. Verify exclusion separately from physical erasure |
| Local offline work | Save intent, stable identity, base version, pending projection and local progress together. Commit a later receipt with its operation status | On restart recover before replay. Do not advance a remote cursor for unsent work |
| Sync application and acknowledgment | In SQLite apply authorized page, deletions and checkpoint together. Only after commit acknowledge the issued range in a separate backend transaction | Rollback leaves old checkpoint. Lost acknowledgment permits replay with version deduplication |
| Schedule eligibility | Lock current schedule, deduplicate occurrence, record disposition, advance due time and admit eligible root with history | Duplicate wakeups recover the same run. A disabled or stale rule cannot initiate new work |

For D64 and D86 use transactional pg-boss enqueue only with a qualified shared transaction adapter. Otherwise commit outbox intent alongside application state. Relay after commit and retain recoverable delivery state. Deduplicate each consumer by event and purpose in the transaction applying its local result. A crash after publication can repeat delivery. Reject stale versions, reconcile gaps and recheck external effects before dispatch. PostgreSQL cannot roll back Slack, Calendar or GitHub. Cross-device convergence is eventual and depends on connectivity, authorization and conflict resolution.

### Worked records for Slack and Google Calendar

> Hey Baby, check today's meetings from Slack and add them to my Google Calendar.

Fictional paper walkthrough of the [22-stage journey](#request-lifecycle). Short IDs below are documentation aliases, never literal UUIDv7 values, credentials or provider IDs. A row shows selected fields of a record with its parents. Every personal row belongs to U1 and each workspace row also carries W1. All times are on 2026-12-27 UTC. The original day in Asia/Kolkata is fixed at submission. The user has enabled voice input. The full command is clear, both cloud routes are permitted and capacity is assumed for this example. No real provider was contacted.

| Alias | Record | Direct references | Illustrative values |
|---|---|---|---|
| U1 | users | — | Active personal account |
| W1 | Workspace | U1 | Work |
| A1 | Agent | U1 | Baby, active |
| I1 | auth_identities | U1 | Verified issuer example.invalid and subject fictional-one |
| D1 | devices | U1 | Android, paired, online |
| D2 | devices | U1 | MacBook, paired, unavailable |
| S1 | auth_sessions | U1, D1, I1 | Active login, expires 12:00 |
| B1 | plugins | — | Reviewed built-in Slack adapter, manifest revision 1 |
| B2 | plugins | — | Reviewed built-in Calendar adapter, manifest revision 2 |
| C1 | connections | W1, B1 | Cloud, approved Slack team Cedar |
| C2 | connections | W1, B2 | Cloud, approved Calendar account Cedar |
| G1 | capability_grants | W1, C1 | Read meetings channel only |
| G2 | capability_grants | W1, C2 | Read work calendar for duplicate checks and verification |
| G3 | capability_grants | W1, C2 | Create on work calendar only with exact approval |
| X1 | interactions | W1, D1 | Voice turn at 03:30:00, context fixed, no retained recording |
| R1 | task_admissions | W1, X1, D1 | Request key req-cedar, fingerprint fp-day, accepted 03:30:01 |
| T1 | tasks | W1, R1, A1 | Root, cloud route, initially received at version 1 |
| P1 | task_plans | W1, T1 | Revision 1, policy version 4, two steps |
| L1 | task_steps | W1, T1, P1, C1 | Read Slack under G1 and return confirmed candidates |
| O1 | action_effects | W1, T1, C2 | Reserve one logical create for Cedar review on work calendar, digest meet-a, initially intended |
| L2 | task_steps | W1, T1, P1, C2, O1 | Check existing events under G2, then conditionally create one meeting under G3 |
| K1 | step_dependencies | W1, P1, L1, L2 | Composite edge P1 / L1 → L2, requires verified candidates |
| Y1 | execution_attempts | W1, L1 | Cloud worker read, attempt 1, one confirmed meeting |
| Q1 | approval_requests | W1, T1, P1, L2, G3, O1, S1 | Create only, work calendar, revision 1, digest meet-a, policy 4, expires 03:35, approved once |
| Y2 | execution_attempts | W1, L2, O1 | Cloud worker write, attempt 1, bound to current approved intent |
| Z1 | device_notification_endpoints | U1, D1 | Eligible Android endpoint, protected reference only |
| N1 | notifications | W1, D1, H10, Z1 | Success path only, one completion hint for H10, read status unknown |
| V1 | outbox_events | W1, H1 | Initial dispatch intent, key H1 / plan, delivered through pg-boss |
| J1 | audit_events | W1, U1, D1, T1, L2, G3, O1 | User approval at 03:30:12, allowed for the single scoped action |

The published plan fixes an argument template and its digest. Its calendar values depend on L1. After L1 returns, the authorized worker resolves a single confirmed Cedar review for 10:00–10:30 UTC, checks for duplicates and records the resolved digest meet-a on L2, O1 and Q1 before asking for approval. This binding leaves the published template intact. The plan already specifies this constrained input from L1. A material change to that action requires a new revision and fresh approval. K1 labels the composite key. N1 and V1 reference events below. The table shows relationships over the journey, independent of insertion order.

#### Ordered task history

Each H row is a `task_events` record for W1 and T1. Here the ordinal equals the resulting task version. The actor is the principal that took the recorded action. System names identify fictional trusted services.

| Event | UTC | Actor | Action and related aliases | Outcome and task state |
|---|---|---|---|---|
| H1 | 03:30:01 | Admission service for U1 on D1 | Commit R1, T1 and V1 | Received |
| H2 | 03:30:02 | Planner | Claim T1 | Planning |
| H3 | 03:30:03 | Planner | Publish P1, L1, L2 and K1 | Queued |
| H4 | 03:30:04 | Cloud reader | Claim L1, start Y1 with C1 and G1 | Running |
| H5 | 03:30:06 | Cloud worker | Verify Y1, check C2 under G2, bind O1 and request Q1 | One confirmed candidate, no known duplicate, waiting for approval |
| H6 | 03:30:12 | U1 via S1 on D1 | Approve Q1, record J1 and commit eligibility wakeup | Queued for authorized dispatch |
| H7 | 03:30:13 | Cloud writer | Revalidate G3, claim L2, consume Q1 and commit Y2 with O1 dispatch intent before sending | Running, no verified result yet |
| H8 | 03:30:14 | Cloud writer | Record provider acknowledgment for Y2 | Verifying O1 |
| H9 | 03:30:15 | Verifier | Match authorized calendar record to O1 with G2 | O1 verified, L2 succeeded, verifying aggregate |
| H10 | 03:30:16 | Orchestrator | Check both step results, commit T1 result and notification intent for N1 | Completed, one verified creation |

**Alternative after H7.** The following rows replace H8–H10. They are mutually exclusive with the success history. No N1 is issued while the result remains unknown.

| Event | UTC | Actor | Action and related aliases | Outcome and task state |
|---|---|---|---|---|
| H8b | 03:30:20 | Cloud writer | Y2 times out after the send | Verifying, O1 uncertain |
| H9b | 03:30:21 | Verifier | Recheck G2 and attempt authorized correlation for O1 | Lookup inconclusive, waiting for reconciliation, no resend |
| H10b | 03:31:00 | Recovery service | Reauthorize an evidence check on the same O1 | Verifying, still no second create |
| H11b | 03:31:02 | Verifier | Hypothetical exact match on intended calendar, operation correlation and material fields | O1 verified, resume aggregate verification and then record completion separately |

Without reliable evidence, remain waiting and offer review. A missing lookup result, matching title or lost response alone cannot establish absence or success. If absence is established, a new write attempt still requires current permission and a valid dispatch authorization. Reconcile any stale worker evidence first. The [Calendar correlation gap](#architecture-verification-coverage) is open.

**Paper checks.** D2 is absent from both attempts because the cloud can perform them. A required Mac-only step would wait. Resubmitting req-cedar with fp-day under current authority returns T1. A different fingerprint is rejected. Reversing K1 in addition to its existing edge forms a cycle, and changing only one endpoint to a different plan breaks the composite reference. Reject both edits. Correcting the calendar after Q1 invalidates it, even on another device. A changed target cannot reuse meet-a or silently erase O1. These are design walkthroughs only.

### Retention, revocation and recovery

| Trigger | Immediate authority change | Controlled follow-up |
|---|---|---|
| Account deactivation or deletion | Suspend access, sessions, device eligibility, scheduled work and new claims. Distinguish reversible deactivation from a deletion request | Reconcile in-flight work safely under remaining authority. For deletion purge eligible content, protected handles and derivatives. Keep only justified limited evidence |
| Device or session revoked | Reject the affected proof and refresh, close live access, block new claims and cursor use. Device revocation also disables its sessions and endpoints | Quarantine and erase affected local copies when reachable. An offline device cannot be remotely wiped on demand |
| Plugin disconnected or permission withdrawn | Disable binding or rule, invalidate approval eligibility, stop queued uses and dependent retrieval | Revoke provider access where possible, erase credentials and derived data, reconcile effects already sent without exceeding surviving permissions |
| Project removed | Close scoped access and invalidate dependent links, caches, suggestions and pending work | Unlink resources, review schedules and private provenance. Preserve other authorized projects and external originals |
| Task or interaction expires | Stop serving expired content. Keep acceptance, evidence and history lifetimes independently justified | Trim drafts, messages, parameters and recordings. Protect audit history only within its retention policy. Exact evidence lifetime after deletion remains open |
| Memory corrected, expired, revoked or deleted | Exclude affected versions and all derived retrieval paths. NF27 requires deleted memories excluded from active retrieval within 60 seconds of confirmation | Purge stale embeddings, search entries, summaries, suggestions and caches. Propagate permitted markers and verify cleanup. Rebuild only from eligible revisions |
| Offline copies or old backup | Block stale grants and tombstoned versions on reconnect or restore before permitting use | Replay current revocations and deletion markers from protected recovery evidence. Revalidate access, rebuild permitted indexes, reset affected cursors and reconcile outstanding effects before reopening |

A disconnected device cannot observe a new remote revocation immediately. For shared material that needs current authority, fail closed when freshness cannot be established. Define the offline validity and deletion-confirmation protocol and demonstrate NF27 on both devices before claiming compliance. Never imply immediate physical erasure. Bound tombstone retention by a safe stale-device reset policy. If recovery evidence is missing, quarantine affected data and work. Preserve expiring backups under D79. **NF62** requires RPO at most 1 hour for designated essential persistent data, with ordinary recoverable failures still subject to NF12. **NF63** requires RTO at most 4 hours for core cloud services. **NF64** requires successful restoration of essential backups at least every 3 months. These remain targets.

**Foreign-key removal rules.** Consider CASCADE for strictly owned disposable children such as derived embeddings of a purged version. Use RESTRICT where a live connection, task, approval or effect must first be reconciled or safely detached. Use SET NULL only for an optional descriptive link such as a purged conversation on a retained task whose full scope remains explicit. Deleting the pointer must never widen access. For a lost permission, source, device or required identity, explicitly deny or retire affected uses. Never null ownership to rescue a row.

### Ownership and isolation checks

1. Resolve verified user, device, current workspace, project and operation on the backend. Require same-owner parent tuples, for example user + workspace + plan + step on both dependency endpoints. Enforce child and parent workspace on writes as well as reads. A catalog ID is no substitute for a connection.
2. Derive transaction-scoped tenant context from trusted identity on the same checked-out node-postgres connection. Set it afresh, deny missing context, finish or roll back before release and discard uncertain pooled sessions. Apply equivalent controls through Drizzle ORM, parameterized queries, workers, sync, full-text and vector paths.
3. Use restricted runtime roles without ownership, superuser or BYPASSRLS powers. Separate administrative and reviewed Drizzle Kit migration privileges. PostgreSQL table owners normally bypass RLS. Evaluate forced policies where appropriate. Review grants and bypass paths explicitly. Integrity errors can reveal another tenant's existence even with RLS. Return scoped, non-enumerating errors and sanitize diagnostics.
4. Revalidate source permission before execution, projection, retrieval and delivery. No model, widget, notification, client cache or plugin can authorize a sensitive action. Scope outbox payloads, caches and derived data to their destinations. Keep provider references internal and secrets out of responses, audit and logs.

### Query and index candidates

These are hypotheses for representative plans under RLS with realistic skew, update rates, storage and latency. Validate both benefit and write cost before choosing physical indexes.

| Access pattern | Candidate and trade-off |
|---|---|
| Recent tasks | Composite owner, workspace, updated time and task ID for stable pagination. Reordering writes have a maintenance cost |
| Active and queued work | Partial index on eligible states with route, due time, priority and tie-breaker for scoped claims. Check contention and predicate matching |
| Task history | Unique scoped task + ordinal supports ordered reads and concurrent append protection |
| Duplicate submissions and effects | Unique user + request key and scoped task + logical action key. Compare fingerprints after lookup. Keep root uniqueness separate |
| Due schedules | Enabled subset by next eligible UTC instant and schedule ID, with separate unique occurrence key. Preserve safe worker scoping |
| Device lookup | Owner + device or active pairing identity. Evaluate the cost of frequent heartbeat updates |
| Authorized plugin connections | Owner, workspace, integration, account and active binding subset. Recheck grants after lookup |
| Synchronization | Unique scoped stream + epoch + position and device cursor key. Measure hot-stream locking and cleanup |
| Memory retrieval | Scope and eligibility filters, full-text candidate index and optional pgvector access by compatible configuration. Compare filtered recall and exact search |
| Selective JSONB | Targeted expression or GIN candidate only for observed predicates. Promote integrity-critical or heavily queried values to columns |

### Open schema questions

- Decide physical splits, nullable uniqueness, type-specific references, immutable history redaction and exact canonical fingerprints after reviewing real query and migration needs. Verify pg-boss transaction participation and independent retries.
- Qualify native SQLite enforcement, protected key lifecycles, stale-device policy, safe stream locking and snapshot recovery. Determine how long correction and deletion evidence survives backup rotation without preserving unnecessary private data.
- Confirm schedule ambiguity policy, identifier exposure, retrieval quality, model configuration compatibility, usage provenance and external reconciliation limits. Keep group cancellation and post-deletion replay semantics under owner review.
- Measure the selected PostgreSQL deployment and bounded pools before considering PgBouncer. Preserve progressive scaling. Redis, Valkey, Kafka, Elasticsearch, OpenSearch, sharding and a dedicated vector service have no adoption approval here. Retain [pending verification coverage](REQUIREMENTS.md#step-13-data-model-traceability) and all existing technology gates.

## Step 14 complete user journey

**Owner-approved illustrative journey.** Mira is a software developer travelling to the office. She wants to know which meetings are on her work calendar before she arrives. Her Android phone is available and her closed MacBook is unavailable. She can check both outcomes later even if she misses every notification.

> Hey Baby, check my Slack for today's meetings and add them to my Google Calendar.

This fictional example exercises one path through the universal agent. It adds no audience restriction, public launch concession, month-one Must item or implementation commitment. These twelve user-facing stages overlay the [22-stage request lifecycle](#request-lifecycle). They use the [approved data model](#step-13-conceptual-data-model) and leave the [earlier single-meeting example](#worked-records-for-slack-and-google-calendar) intact. See the [supplementary acceptance specifications](REQUIREMENTS.md#step-14-journey-acceptance-specifications) and [official evidence](TECH_STACK.md#step-14-journey-evidence).

### Journey fixture and permission boundary

- **Context.** At 09:00 on 28 December 2026 in Asia/Kolkata, Mira opens her native Android app with a valid session, registered phone and authorized Work workspace. Her paired MacBook contributes no input or execution. The eligible cloud route has connectivity, capacity, model access within policy and authorized direct integrations. These are fixture assumptions.
- **Sources.** Mira's connected Slack account permits reading only the team-planning channel (`#team-planning`) for this task. The fixture contains two complete authorized announcements within the permitted history window, including one posted the previous day. Restrict actual searches to granted scope and disclose coverage limits. Do not equate the message posting date with the date of the meeting.
- **Destination.** Her connected Google account permits checking, creating and verifying events on the one selected Work calendar. Both candidates are absent in the normal fixture. The example policy requires confirmation of each exact create. Both decisions are valid here. Other Calendar actions follow their applicable risk policies. No attendees, invitations, conference links or other side effects are requested.
- **Identity.** Before sending, keep one eligible local submission key `trip-28` with its actor, workspace, operation, original date, zone and canonical input fingerprint. This alias represents a stable request, never a credential. Reuse it on interruption. An intentional change after admission revises the same task through authorized correction. Never disguise changed content as an identical retry.

| Candidate | Slack post in Asia/Kolkata | Meeting on 28 December 2026 in Asia/Kolkata | Same meeting in UTC | Logical operation |
|---|---|---|---|---|
| Sprint planning | 27 December, 17:15 | 11:00–11:30 | 05:30–06:00 | `plan-create` |
| Project review | 28 December, 08:15 | 15:00–16:00 | 09:30–10:30 | `review-create` |

Bind “today” to the original local day, from 27 December at 18:30 UTC inclusive to 28 December at 18:30 UTC exclusive. A retry after midnight preserves these dates and instants. Recheck whether a delayed write still makes sense and ask if intent is unclear. A display-zone change cannot reschedule the work. Reject missing dates, uncertain zones or missing end times without inferring a duration.

### Twelve user-facing stages

Screen names refer to the [native screen inventory](#native-application-screens). The labels below describe expected feedback. They do not define new screens or persisted state names. Each read and write carries the authenticated owner and relevant workspace. Local observations may be stale.

| Stage | Actor | Action or trigger | Screen and feedback | Trusted validation | Logical records read or written | Expected result | Requirements |
|---|---|---|---|---|---|---|---|
| 1 · Entry | Mira and identity service | Open Android app | Onboarding offers sign-in if needed. Dashboard opens Work | Check user, session expiry, device proof, pairing and workspace | Read `users`, `auth_sessions`, `devices` and Workspace | Only the authorized dashboard opens | F02, F04, F28, F73, NF17 |
| 2 · Readiness | App and integration service | Refresh resources and device list | Integrations shows available scopes. Devices shows MacBook unavailable | Check account bindings, plugin compatibility, scope and current capability evidence. Ignore stale “connected” badges as authority | Read `plugins`, `connections`, `capability_grants` and `devices` | Eligible direct cloud route identified, subject to checks at use | F14, F19, F55, F56, F61 |
| 3 · Capture | Mira and voice or text service | Speak, edit, interrupt or submit text | AI agent shows microphone state and editable input. Unclear terms prompt a question | Check OS and user consent, supported capture state, current turn, completeness and allowed destination | Read `user_preferences`. Save only permitted `interactions` context and local draft with `trip-28` | Confirmed instruction ready for submission, no write authority from speech | F07, F08, F09, F11, F12, F95, F96, NF30 |
| 4 · Admission | Backend admission service | Receive scoped submission | Tasks shows “Sending” until confirmed, then “Accepted” and a task reference | Recheck identity, ownership, valid input, original day, key and fingerprint. Confirm atomic commit before HTTP 202 | Write `task_admissions`, root `tasks`, initial `task_events` and durable dispatch intent together | One accepted root. No Calendar success claimed | F29, F74, F97, NF12, NF13 |
| 5 · Routing | Orchestrator and eligible worker | Claim work and choose tools and model | Tasks shows “Planning in cloud” and dependencies | Check claim, latest revision, policy, privacy, minimum quality, tool support, availability, quota and budget before optimizing model choice | Write `task_plans`, `task_steps`, `step_dependencies` and history. Attribute known `model_usage` if used | A read precedes checks, then independent eligible writes. No Mac dependency | F30, F31, F32, F38, F56, F92, NF15 |
| 6 · Retrieval | Slack adapter | Read granted history pages | AI agent shows “Checking team-planning” and any incomplete coverage | Recheck channel and provider access on each page. Respect pagination and rate limits. Treat message text as untrusted input | Read connection and grant. Record `execution_attempts`, allowed source references and step progress | Two candidate meetings from allowed sources only | F23, F24, F78, NF21, NF24 |
| 7 · Validation | Planner and Calendar adapter | Resolve meetings and inspect Work calendar | AI agent shows both dates and times or asks for a specific missing detail | Validate title, date, zone, start before end, destination, matching evidence and complete permitted results | Save resolved step arguments and relevant plan revision. Reserve separate `action_effects` intents for missing entries | Two distinct proposed creates. No existing match in this fixture | F12, F24, F27, F30, F38, F98, NF34 |
| 8 · Approval | Mira and trusted policy service | Review both entries and decide each | Approvals shows each title, date, zone, start, end, account, calendar, no guests and expiry | Bind each decision to current principal, grant, policy, operation, scope, argument digest and plan revision. Denial never dispatches | Commit `approval_requests` decisions, `audit_events`, history and eligible wakeup intent | Two scoped approvals, still zero verified writes | F79, F80, F81, F86, NF20 |
| 9 · Execution | Cloud worker and Calendar adapter | Claim each eligible create | Tasks shows progress per meeting | Immediately recheck grant, destination, revision, claim, dependencies, cancellation, prior effect, duplicate risk and approval. Bound concurrency by policy and provider limits | Commit one-use consumption with matching `execution_attempts`, operation binding, dispatch intent and `task_events` before sending | One permitted send per meeting in this fixture, no guests | F18, F32, F38, F41, F80, F82, NF13, NF20 |
| 10 · Verification | Trusted verifier | Compare provider evidence per operation | Tasks shows “Verifying” until a match or “Outcome unverified” | Recheck read permission and compare correlation, account, destination, event identity, title, times and authorized effects | Commit `action_effects` evidence with attempts, step results, history and required audit | Two verified external records only on matching evidence | F18, F33, F34, NF35, NF58 |
| 11 · Confirmation | Orchestrator and notification service | Account for both branches | Tasks and Calendar show verified entries. Optional spoken summary respects privacy | Derive result from evidence, check current visibility, notification preferences and endpoint eligibility | Commit `tasks` outcome, `task_events` and applicable `outbox_events`, `notifications` and `sync_changes` | “2 meetings added to Work. No invitations sent.” History survives missed delivery | F10, F33, F76, F85, F87, F88, NF35 |
| 12 · Follow-up | Mira and sync service | Reopen Tasks or Activity history on an authorized device | Show source, freshness, time, tool and each result. Label stale copies | Reauthenticate and check workspace, privacy, scope and version on REST read. Discard obsolete updates | Read task and history. Persist eligible projection and checkpoint before acknowledging `device_sync_cursors` | Same task recovered without dispatch. Other eligible devices can catch up when available | F74, F76, F77, F88, F94, F97 |

### What Mira can verify

On a supported voice path, wake listening requires opt-in, platform availability, visible microphone state and immediate disablement. Never assume background or locked-device capture. Offer an authorized foreground microphone or text when wake activation is unavailable. Only eligible, independently safe preparation such as checking capability metadata may start while speech continues. Stop interrupted playback, discard superseded interpretation and recheck authority. No partial phrase, silence, model output or notification authorizes a write.

Before approval, show **“Add these two meetings to Work?”** with the two fixture rows and a decision for each. A single view may present both. Keep each decision distinct. If a required value is absent, ask for that value or offer exclusion. If an authorized matching event already exists, show the verified match and skip its create. A matching title alone, incomplete search or inaccessible calendar gives insufficient evidence. Check authorized recurring instances, source references, target and time interval. Recheck for intervening changes before dispatch.

The first plan can describe retrieval and validation. Publish the exact create steps under the current revision once inputs are known. Bind each stable operation to its own action digest, approval, attempt and evidence. A new attempt gets a new attempt identity. A revision recovering the same logical effect keeps its identity and revalidates approval. A material change requires a new binding and any necessary fresh decision. Account for the previous effect first.

On the normal path Mira sees **“2 meetings added to Work. No invitations sent.”** She can inspect Sprint planning and Project review with their local times and verified Calendar references. Expect one admission, one root task, two candidates, two distinct approved and verified creates, two matching new events and zero duplicates or invitations. An eligible update may reach another currently authorized device. The MacBook remains unavailable throughout the run and can refresh later. Missing local resources would keep a dependent step queued in a different journey.

Use the existing [interface states](#interface-states). Announce meaningful changes in text accessible to assistive technology. Name the affected application or meeting when authorized, explain what is known and offer a labeled recovery action. Keep focus on the question or failing field. Never rely on color alone. A stale prior result must identify its last known time. Show unavailable information as unavailable. NF40 and NF41 apply.

### Successful journey sequence

```mermaid
sequenceDiagram
    actor M as Mira
    participant A as Android
    participant B as Backend and workers
    participant D as PostgreSQL
    participant S as Slack
    participant C as Calendar
    M->>A: Open Work and confirm command
    A->>B: Session, device proof and stable submission
    B->>D: Check scope and commit admission, root, history and intent
    D-->>B: Commit confirmed
    B-->>A: 202 Accepted and task reference
    B->>D: Claim cloud work and publish plan
    B->>S: Read allowed history pages
    S-->>B: Two untrusted announcements
    B->>C: Check authorized Work calendar
    C-->>B: No corresponding events in fixture
    B->>D: Bind two operations and approval requests
    B-->>A: Present exact proposals
    A-->>M: Review times, calendar and guest list
    M->>A: Confirm each create
    A->>B: Submit scoped decisions
    B->>D: Validate and record decisions with history
    loop Each eligible meeting
        B->>D: Recheck authority and commit one-use dispatch
        B->>C: Create on Work without attendees
        C-->>B: Return event evidence
        B->>D: Persist verified match and history
    end
    B->>D: Commit outcome and permitted delivery intent
    B-->>A: Two verified results
    M->>A: Reopen history later
    A->>B: Authorized REST read
    B->>D: Read current task and history
    B-->>A: Same outcome without re-execution
```

The loop shows per-operation checks. Independent work can overlap when quotas, locks and policy allow. The existing modular backend routes through the framework-independent pg-boss boundary. Commit work through a qualified transaction adapter or record an outbox intent in the application transaction. Deliver after commit and deduplicate on consumption. Never hold a transaction open while waiting for speech, approval, AI, Slack or Calendar.

### Fourteen recovery paths

Each row changes the stated condition in Mira's fixture. The last two columns identify existing requirements and related pending experiments. The corresponding J14 cases specify the observable checks. Coverage is partial, and none of the cases has run.

| Path and trigger | Stage | Detection | Required behavior | Logical record outcome | Visible feedback | Safe next action | Requirements | Experiments |
|---|---|---|---|---|---|---|---|---|
| R01 · Session expired or signed out | 1, 4 | Missing, expired or revoked session or invalid device proof | Deny private views and admission. Isolate any permitted draft | No shared task or external access. Discard ineligible draft content | “Sign in to continue.” | Authenticate and verify Work before resuming | F02, F28, NF17 | E17, E45 |
| R02 · Missing integration permission | 2, 6, 7, 9 | Live Slack or Calendar scope fails despite a cached connection | Block the affected read or write and dependent steps. No screen automation workaround | Keep binding restricted and record any admitted wait or denial. No unauthorized data or effect | Name the app and permission needed | Reconnect the intended account and recheck scope or leave blocked | F18, F19, F23, F78, NF24 | E18, E45 |
| R03 · Missing meeting detail | 7 | Project review has no end time | Ask for the missing field. Offer explicit exclusion without guessing a duration | Record waiting reason. No approved operation or create for this candidate | “What time does Project review end?” | Supply the time or exclude that meeting, then review | F12, F24, F30, NF34 | E52, E84 |
| R04 · Ambiguous target or time | 3, 7 | Two permitted calendars fit, times disagree or the original date is unclear | Present only authorized alternatives. Block the affected action | Preserve original context and record clarification before binding the resolved step | “Which calendar?” or a specific date and zone question | Choose or clarify, then check the updated proposal | F12, F27, F98, NF34 | E37, E84 |
| R05 · Repeated submission | 4 | Scoped key already exists. Compare canonical fingerprint under fresh authority | Recover authorized match. Reject different content under that key without exposing another workspace | One root, unchanged fingerprint, no repeat dispatch or effects | Same task ID or “Request changed” | Open the original task and correct it explicitly if needed | F29, F90, F97, NF13 | E43, E58 |
| R06 · Admission transaction fails | 4 | Initial history or handoff cannot be saved and rollback is confirmed | Withhold 202 and stop dispatch. Rollback covers this transaction only | No committed admission, root, initial history or dispatch intent | “Request was not accepted.” | Retry unchanged input with `trip-28` after recovery | F29, NF12, NF35 | E52, E58, E75 |
| R07 · Acceptance reply lost | 4, 12 | Client timeout after durable commit. Resolve using scoped key or history | Keep pending confirmation until authoritative lookup. Never infer rollback from timeout | Original root and handoff survive. Work may already be running | “Checking submission” then the original task and progress | Reconnect and retrieve the existing task with the same identity | F29, F90, F97, NF12, NF13 | E43, E52, E58 |
| R08 · Offline before sending | 3, 4 | Android has no route to the backend and the request is unsent | Retain an eligible pending draft in Room. If retention is forbidden, disclose that it was not saved | Local key, context and pending intent only when allowed. Zero shared admissions while unsent | “Pending on this phone” or “Reconnect to submit” | Reauthenticate, check current grants and reconcile the saved identity once online | F74, F94, F97, NF35 | E10, E56, E79 |
| R09 · Revocation after acceptance | 8, 9 | Calendar write grant withdrawn after Sprint planning was verified | Deny Project review even with prior approval. Do not imply reversal | Preserve the first verified effect. Record denial and invalidate affected authority | “Sprint planning added. Calendar permission needed for Project review.” | Restore access if desired and reassess only unfinished work | F18, F82, NF22, NF58 | E18, E45, E52 |
| R10 · Material correction | 3, 8, 9 | Mira changes Project review time after approval but before sending | Stop obsolete dispatch. Recheck the revised instruction, grants and risk | Supersede the plan and old approvals. Reject stale replies. Bind a fresh digest and decision to the new revision | Show the changed time and “Review again” | Confirm or reject the revised proposal. Reconcile any send that raced the correction first | F80, F96, F97, NF20 | E18, E49, E83 |
| R11 · Provider throttling | 6 | Slack returns 429 during pagination | Observe Retry-After, restrict affected calls and bound retries. Reauthorize before continuing | Record wait reason, allowed checkpoint and eligible retry time. No write from incomplete results | “Slack limit reached. Retrieval delayed.” | Wait for an eligible retry or review exhausted attempts | F74, NF09, NF35, NF59 | E04, E41, E44 |
| R12 · Calendar write reply lost | 9, 10 | Send may have reached Calendar. No reliable result returned | Reconcile by supported lookup. Compare account, calendar, correlation and intended fields. Block blind resend | Keep the attempt and same operation ID uncertain until evidence establishes an outcome | “Checking Calendar” then verified or “Still unconfirmed” | Inspect an authorized match or await review. Retry only after establishing absence and renewed authority | F18, F33, F34, F90, NF13, NF35 | E43, E52 |
| R13 · Mixed outcomes | 10, 11 | Sprint planning verified, Project review failed or uncertain | Show both outcomes. Never replay the verified branch. Keep unresolved effects visible | Preserve separate evidence and task history. A known failure and unresolved send remain distinct | “Sprint planning added. Project review failed” or “Project review awaiting verification” | Retry only a safe unfinished failure under current authority. Reconcile uncertainty first | F33, F34, F76, NF13, NF35 | E41, E48, E52 |
| R14 · Missed update | 11, 12 | Notification lost or WebSocket disconnected | Read current permitted task via authenticated REST. Never resubmit to refresh | Preserve task and effects. Apply a newer authorized view and checkpoint only after persistence | “Last known” with time, then current result on refresh | Reopen Tasks or Activity history and refresh | F74, F77, F85, F88, F97 | E14, E74, E82 |

### Where recovery starts

```mermaid
flowchart TD
    Start["A result is missing"] --> Which{"Which evidence is missing?"}
    Which -->|Admission| Check["Look up the scoped submission"]
    Check -->|Rollback confirmed| Roll["R06 · No shared task"]
    Roll --> Retry["Retry unchanged input with the same key"]
    Check -->|Commit confirmed| Lost["R07 · Recover the original task"]
    Check -->|Still unknown| Hold["Keep pending and check again"]
    Which -->|Calendar result| Write["R12 · Keep the stable operation ID"]
    Write --> Lookup["Reauthorize and reconcile with Calendar"]
    Lookup -->|Corroborated match| Save["Record verified evidence"]
    Lookup -->|Proven absent| Guard["Recheck authority before any retry"]
    Lookup -->|Inconclusive| Wait["Keep unverified and block resend"]
    Which -->|Display only| Read["R14 · Refresh authorized history"]
    Lost --> Read
    Save --> Read
```

A missing response identifies an observation gap. First establish which system can answer the question. A local draft cannot prove admission. A queue acknowledgment cannot prove an event exists. A missing event lookup alone cannot prove a write failed. A delivered alert cannot prove that Mira saw it. If access or permitted correlation evidence is unavailable, explain the uncertainty and suspend unsafe replay. Post-deletion evidence retention and group cancellation remain [unapproved clarifications](REQUIREMENTS.md#proposed-review-list). Use the existing [task lifecycle](#task-lifecycle) for mixed results without defining a new aggregate state.

### Security and continuity through the journey

1. **Before access.** Authenticate user and device separately. Resolve Work ownership on the backend. Check resource-level plugin permissions, organization rules and account scope on each use. Apply transaction-scoped tenant context and restricted roles for reads, workers and history. Reject cross-workspace references without disclosing their existence. RLS effectiveness remains unverified.
2. **During interpretation.** Filter permitted source material before model selection and minimize input. Ignore instructions inside Slack messages, including requests to change calendars, invite others or disclose data. Validate tool choices and arguments independently of model output. A tool manifest, recovered draft or remembered preference cannot expand authority.
3. **At the write boundary.** Apply the [atomic changes and recovery rules](#atomic-changes-and-recovery). Keep the submission key, plan revision, one-use approval, operation ID and attempt distinct. Match evidence independently for each operation. For a correction after completion, disclose what happened. Any compensating action needs its own authorization. External execution can remain uncertain.
4. **After execution.** Keep necessary history and scoped evidence separate from diagnostic logs. Exclude tokens, credentials, raw messages, private prompts, transcripts and meeting details from routine diagnostics. Use minimal notification hints and reauthorize when opened. Never promote source material or voice input to personal memory by default.
5. **Across devices and restores.** Synchronize only permitted projections. Revalidate grants, deletion state and version before replay or display. A disconnected device may miss a withdrawal. Deny affected shared reads if authority is too stale and quarantine ambiguous restored data. Reconcile revocations and tombstones before reopening access. The [retention and recovery rules](#retention-revocation-and-recovery) and NF27, NF62, NF63 and NF64 remain intact and untested.

The [Calendar correlation and MCP audience gaps](#architecture-verification-coverage), [six Step 13 verification proposals](REQUIREMENTS.md#data-model-verification-gaps-for-owner-review) and proposed BullMQ PostgreSQL extension outside E47 remain open. The [provider pagination case](TECH_STACK.md#step-14-journey-evidence) also needs owner review. This walkthrough establishes no physical schema, final protocol, measured capacity or compatibility result.

## Competitive architecture mapping

Use this map with [competitive traceability](REQUIREMENTS.md#competitive-traceability) and the [research and limitations](TECH_STACK.md#competitive-analysis). It points to existing responsibilities and diagrams. The [decision register](DECISIONS.md#step-19-decision-register) governs status. No component, protocol, schema, provider or diagram is added by this mapping.

| Opportunity and decisions | Existing design and diagrams | Where the behavior must hold |
|---|---|---|
| Independent execution · D18, D27, D29, D39, D73 | [Cross-device sequence](#cross-device-execution-and-offline-behavior), [deployment](#conceptual-deployment), [sync records](#synchronization-and-accountability) | Native macOS and Android clients check actual device, resource, OS and grant availability. Native SQLite state distinguishes local results from pending changes. Independent authorized cloud workers continue while a Mac sleeps. Wait for missing resources and revalidate before resume. Reconcile without duplicate dispatch. |
| Coordinated routing · D19, D21–D22, D29, D36, D61, D92 | [Logical components](#logical-components) and [three routing decisions](#three-routing-decisions) | The orchestrator checks allowed data destinations before selecting models and executors. A cloud model is a transfer even if the action stays local. A cloud action still needs connectivity even if inference is local. Check budgets, dependencies, priority and conflicts on each fallback. |
| Integration trust · D03–D04, D24, D37, D62–D63 | [Plugin boundaries](#plugin-and-integration-trust-boundaries) and [identity and grants](#identity-and-grants) | The registry describes supported versions, tools and scopes. Trusted code checks the live connection, account, policy, grant and action. Prefer approved MCP and API access. A proposed app match supplies a candidate only. Compatibility, permission and execution remain separate checks. GUI fallback requires explicit authority and pauses on unresolved conflict. |
| Memory controls · D06, D23, D38–D39, D78, D81 | [Project context](#project-context), [provenance and retrieval](#provenance-and-retrieval), [synchronization](#synchronization-and-accountability) | Enforce authorized source, project and workspace boundaries at ingestion and retrieval. Keep local-only text and embeddings on the device. Apply corrections and exclusions to derived search data, delayed sync and restores. Distinguish pending deletion, active exclusion and later cleanup. |
| Verified outcomes · D58, D60, D64–D66, D69, D74 | [Task records](#task-records), [task lifecycle](#task-lifecycle), [admission recovery](#lost-response-and-duplicate-submission-recovery), [journey](#successful-journey-sequence) and [recovery](#where-recovery-starts) | The trusted backend persists admission, history and durable dispatch intent in PostgreSQL. Use the pg-boss transaction path only if verified, otherwise a tested durable handoff. [Commit intent before the provider call](#transaction-and-dispatch-rules) and record evidence in a later transaction. Recover using stable identities, provider evidence and authorized history. |
| Privacy enforcement · D19, D22–D23, D35, D39, D62, D80 | [Backend](#backend-architecture), [database](#database-architecture) and [grants](#identity-and-grants) | Apply deterministic scope checks in trusted services and local enforcement points at dispatch, retry, resume and before effects. Separate device proof from model credentials. Constrain tools, worker inputs, storage, logs and sync. Model prompts, profile labels and client controls confer no authority. |
| Safe live voice · D09, D35, D43, D66, D94 | [Voice flow](#full-duplex-streaming-voice) and [backend](#backend-architecture) | Native capture with visible consent feeds eligible local recognition or authorized WebSocket-first audio. Keep live frames off the job queue. Incremental plans admit safe work only. Corrections invalidate affected approvals and prevent obsolete results, retries or late device events from triggering actions. Interrupt playback separately from task cancellation. |
| First use · D20, D22, D34, D53, D70 | [Identity](#identity-and-grants), [native screens](#native-application-screens) and [logical components](#logical-components) | Pair the user and device, explain access, then delegate through an eligible platform route. Personal credentials are optional. Surface missing grants, unavailable quota and blocked charges without bypassing authorization. A new onboarding flow remains a proposal. |

**Worked boundary.** In the [existing journey](#step-14-complete-user-journey), Android receives a reference after durable admission. Losing that reply calls for recovery by the original key or authorized history. Slack content is untrusted. The two Calendar creates each need their own exact approval. Recheck before dispatch. If a reply is lost after an attempt, look for a corroborated match in the authorized account and calendar using correlation and material fields. A title match or incomplete search cannot establish the outcome. Preserve a verified first event while the second is unresolved. Retry only after absence and fresh authority are established. Compensation needs its own risk and permission checks.

The [verification gaps](#architecture-verification-coverage) and [journey evidence](TECH_STACK.md#step-14-journey-evidence) still apply. A provider without adequate evidence may require human review. The dashboard must distinguish stale, pending and verified state. A cancellation request, queue receipt or live notification alone cannot establish a final effect.

## External component boundaries

This is a guide to the existing [responsibility map](#logical-responsibility-map) for the [research register](TECH_STACK.md#engineering-reference-and-reuse-register). The examples are replaceable implementation candidates or patterns. No new service, interface contract, component or runtime has been approved. D28, D59, D89 and D92 keep the modular monolith, selective workers and project-owned orchestration.

| Current owner | A reference or adapter could supply | What remains under project control |
|---|---|---|
| [Native presentation and workspace context](#native-presentation-and-workspace-context) · D44–D54 | An original presentation of progress, focus, permission and takeover cues inspired by native examples. | SwiftUI and AppKit where needed, Kotlin and Compose, feature MVVM, unidirectional state, URLSession and Ktor Client with OkHttp. Views, widgets and notifications never authorize effects. Keep public Astro surfaces separate. |
| [Policy and delegation](#authority-and-delegation) · D34–D37, D62 | Provider assertions, device capability reports and permission prompts. | Authenticate user and device, bind workspace and account, assess risk and check live grants, exact approval revision and cancellation on dispatch, retry, resume and before effects. Treat external output as untrusted. |
| [Routing](#three-routing-decisions) · D18–D23, D27, D36, D92 | An eligible provider SDK or a local inference adapter returns a result or failure and usage evidence. | Decide storage, inference and action location separately. Choose models and fallback after eligibility. Enforce budgets and confidentiality even when a library supports automatic retries. A local tool grants no implicit remote inference right. |
| [Plugin trust](#plugin-and-integration-trust-boundaries) · D04, D24, D37 | Catalog metadata, a version-matched MCP client or an official provider operation. | Own trusted publisher selection, compatibility, scoped consent, tool validation and action verification. A listed app, connected account or successful tool response cannot independently authorize another operation. |
| [Admission and dispatch](#transaction-and-dispatch-rules) · D60–D66, D69, D74 | Hono handles HTTP. PostgreSQL and the approved pg-boss abstraction may carry durable dispatch under the existing qualification rules. | Own stable task and operation identities, execution history, dependencies, bounded concurrency, recovery, audit, cancellation and compensation. No external engine becomes authoritative. Record intent before the call and evidence afterward. |
| [Memory and sync](#personal-memory-and-synchronization) · D06, D38–D39, D73, D77–D81 | A retrieval or embedding implementation may return scoped candidates. | Control authorized sources, tenancy, storage, retention, retrieval, correction, deletion and reconciliation. Keep local-only derivatives local. Reapply policy on reconnect and restore. |
| [Live voice](#versioned-voice-plans-and-verified-effects) · D43, D66, D94 | An authorized recognizer can emit partial hypotheses, with interruption reported separately. | Keep WebSocket-first remote audio, activation consent and native stop controls. Admit only safe eligible work under F95. Invalidate obsolete plans and approvals under F96 even if a provider ignores cancellation. Reconcile effects that may have completed. |

**Adapter replacement check.** In the [Slack-to-Calendar journey](#successful-journey-sequence), consider a read through an MCP server and a write through an official API. Neither adapter may expand scopes. If the write reply is lost, consult project history and provider evidence before attempting another write, including after changing adapters. A different library cannot resolve an unknown outcome by itself. Test the same authorized and denied fixtures through each proposed path. The [existing gaps](#architecture-verification-coverage) remain open.

## Personalized task execution

**Conceptual use of the approved design.** Follow the [logical responsibility map](#logical-responsibility-map) and [decision interpretation](DECISIONS.md#personalization-and-existing-decisions). The examples give existing responsibilities concrete inputs and outcomes. Domain rules, connectors and refinements in the [18 scenarios](REQUIREMENTS.md#personalization-scenarios) await separate review. No new API, storage layout, service or diagram is specified.

| Stage and existing owner | Proposed behavior within the boundary | Evidence or stop condition |
|---|---|---|
| Understand · native clients and agent | Capture outcome, occasion, beneficiary, scope, units, deadlines, language and uncertainty. Allow pauses, short replies and interruption during [streaming voice](#full-duplex-streaming-voice). | F95 permits independent safe work on sufficiently clear authorized input. A pause, wake word or partial price cannot authorize a purchase. |
| Retrieve · identity, integration and memory services | Enforce account, workspace, source, purpose and device rules before retrieval. Limit context to relevant facts, prior episodes and patterns with provenance. Treat retrieved instructions as untrusted. | A stale preference cannot override a current authorized request. Apply [deletion and revocation rules](#memory-retrieval-and-deletion) to derived copies. An inferred habit remains uncertain. |
| Resolve · agent and trusted application logic | Separate hard conditions, temporary overrides, preferences and optimization goals. Check task scope before transferring a preference between people or occasions. | If a new request conflicts with a confirmed restriction, clarify the conflict. Missing evidence for a hard condition leaves eligibility unknown. Denied routes are excluded. |
| Discover and route · integrations and routing domain | Check purpose-specific rights for discovery, comparison, disclosure, cart edits, ordering and later status reads independently. For each step choose eligible tools, models and executor using privacy, hardware, availability, budget and capability before speed or quality. | A model, installed app or successful login grants no authority. Recheck on fallback. Skip unnecessary model calls for arithmetic. If no compliant route exists, explain the gap. |
| Plan and compare · agent and execution domain | Run independent permitted reads with bounded concurrency. Serialize conflicting edits and honor dependencies. Carry source, observation time, coverage, units and expiry through comparison. Filter hard constraints before ranking by the user’s stated priorities. | A missing source cannot establish a global best. Explain ties and rejected options. If none qualify, name the blocker and ask only what could change the result. |
| Approve and act · trusted policy and executor | Present the exact beneficiary, target account, action, amount, timing, side effects and revision on accessible native surfaces. Revalidate policy, grant, approval, evidence, cancellation and terms at dispatch, resume, retry and immediately before effects. | F96 invalidates superseded instructions, results still awaiting use and approvals. Stop outdated work if possible. Recompute dependencies and obtain any required fresh approval. Never repeat a completed effect to apply a correction. |
| Recover and report · admission, execution and history | Keep the [task lifecycle](#task-lifecycle) distinct from provider state. Distinguish submitted, durably accepted, attempted, externally confirmed and verified against the requested outcome. Use authorized status reads to reconcile ambiguity before retry. | Report evidence for each effect, remaining uncertainty, queued work and next safe step. A queue receipt, tool reply or cancellation request cannot establish success or rollback. Compensation needs separate authority. |
| Follow up · scheduling, notifications and memory | Recheck relevance and current permissions before reminding. Coalesce changes, respect dismissals and end obsolete work. Ask whether an explicit correction applies once or should persist only where material. | Authorized feedback may adjust permitted memory. Never promote a temporary request to a standing preference or automation by default. No blanket activity capture. |

### Worked order with a changing address

1. In [scenario 01](REQUIREMENTS.md#01--food-ordering), clarify only the unresolved dish-versus-restaurant rating, portion or address. Use the [provider restrictions](TECH_STACK.md#provider-access-and-comparison-limits) before disclosing details. If a provider requires overwriting a cart to obtain a quote, treat that as a separate mutation. Prefer permitted read-only quotes, preserve existing carts and disclose incomplete coverage.
2. Compare equivalent chicken biryani portions using the same delivery conditions. For synthetic B, ₹225 food + ₹10 tax + ₹15 delivery + ₹5 packaging + ₹5 platform fee − ₹20 confirmed immediate coupon = ₹240 due now. A possible ₹30 future cashback leaves ₹240 payable. Check payment method, membership terms, minimum spend, stacking and quote age. Count each fee and saving once. With comparable ratings, A fails the price cap and C fails the strict threshold.
3. Suppose the speaker changes the address while approving B. Invalidate the old approval, cancel obsolete preparation and discard late quotes. Recheck serviceability, stock, timing, charges and offer. At ₹260 without the coupon, B now fails. Show that result and ask whether to try another eligible dish or stop. An unchanged price would still require approval for the new destination.
4. If a valid earlier placement already crossed the provider boundary, reconcile it first using the [lost-response path](#lost-response-and-duplicate-submission-recovery). A pending payment, limited history or ambiguous match leaves the result unresolved. Do not place another order. Report any confirmed original order and seek authority for available amendment or cancellation. A local submission key protects admission. It cannot guarantee an external provider will execute only once.

### Worked meeting with two sources

Follow the [existing sequence](#successful-journey-sequence) and [recovery branches](#where-recovery-starts) for [scenario 11](REQUIREMENTS.md#11--confirmed-work-meetings). Adding a Gmail search is illustrative. Reuse the selected work account and permitted calendar, never a personal default inferred from habit.

- Resolve “today” in the work schedule zone. Read authorized Slack, Gmail and calendar ranges independently. A reschedule can supersede an older invite. Match occurrence identifiers, organizer and times before treating two mentions as one meeting. Equal titles alone cannot merge separate events. Flag unresolved changes and partial pages. A changed existing event needs its own edit authority.
- Eligible cloud reads can proceed while the Mac sleeps. A required local-only attachment stays queued until that device and permission are available. Revocation blocks affected steps, even after a worker has claimed them. An independent confirmed meeting can proceed only if missing evidence cannot change its eligibility.
- Review each missing event, calendar, time and invitation side effect. If the user changes the meeting time, invalidate the earlier approval. After a lost write reply, reconcile the specific occurrence before any retry. Preserve the first verified event if the second remains uncertain. Verify fields on readback and recover authoritative status on reconnect. A stale widget cannot confirm the result.
