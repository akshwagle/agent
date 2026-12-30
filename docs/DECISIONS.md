# Decision log

Keep previous entries when a decision changes. “Accepted” records owner-stated product direction, not verified feasibility. Proposed decisions require review. Recorded 2026-12-24; original discussion dates not independently established.

## D01 — Universal audience
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: Earlier discussion focused on software developers, freelance and startup users.
- Alternatives: Developer-only tool vs general-purpose platform.
- Choice and reason: Universal personal agent across professions; developers are examples.
- Consequences: Broader applicability, more varied workflows and greater testing burden.
- Revisit when: New explicit owner direction.

## D02 — Cross-device identity
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: User wants to connect laptop and phone.
- Alternatives: Separate assistants vs one persistent agent.
- Choice and reason: macOS and Android share agent identity, context and tasks.
- Consequences: Requires device pairing, synchronization and clear offline behavior.
- Revisit when: Supported platforms change.

## D03 — Expandable integration ecosystem
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: Five integrations were discussed as examples.
- Alternatives: Fixed catalog vs extensible MCP/API marketplace.
- Choice and reason: Expandable compatible plugins including user discovery, direct connection and eventual third-party expansion; no five-app cap.
- Consequences: Requires authorization, compatibility and trust checks.
- Revisit when: Integration constraints or market feedback.

## D04 — Integration-first execution
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: User prefers background work without screen takeover.
- Alternatives: Screen-first vs direct integrations first.
- Choice and reason: Prioritize MCP/API or supported native interfaces; controlled GUI fallback.
- Consequences: Background efficiency; fallback needs permissions and platform validation.
- Revisit when: Unsupported task, measured reliability or OS policy changes.

## D05 — Parallel task execution
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: User wants multiple responsibilities delegated simultaneously.
- Alternatives: Sequential only vs concurrent independent tasks.
- Choice and reason: Parallel independent execution with dependency and resource checks.
- Consequences: Potential time savings but contention and cost.
- Revisit when: Concurrency benchmarks and user feedback.

## D06 — Learning boundary
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: Original idea included monitoring everything; owner explicitly narrowed learning.
- Alternatives: Continuous device surveillance vs authorized interactions.
- Choice and reason: Learn only from connected authorized apps, assigned tasks, previous interactions and explicit feedback/preferences.
- Consequences: Higher trust and data minimization; less ambient context.
- Revisit when: New explicit privacy decision; do not silently expand.

## D07 — User-configurable permissions
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: Owner wants customizable autonomy.
- Alternatives: Fixed autonomy vs user-configurable access.
- Choice and reason: User selects permissions within OS/service/organization constraints; safety approvals and audit are proposed supporting safeguards.
- Consequences: Personalized control; complexity and trust risks.
- Revisit when: Policy and security review.

## D08 — Public release policy
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: Owner rejected limited public MVP, five-app restriction and 100-user launch.
- Alternatives: Launch narrow MVP vs internal iteration then complete product.
- Choice and reason: Public launch only after complete core product readiness; no developer-only or fixed-count launch.
- Consequences: More pre-launch work; validate through private tests and explicit release gates.
- Revisit when: Owner explicitly revises launch strategy.

## D09 — Voice and wake word
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: Owner wants a personal name and keyword such as Hey Baby.
- Alternatives: Text only vs voice/text with custom activation.
- Choice and reason: Voice and text; user-customizable wake word in full product subject to platform feasibility.
- Consequences: Permissions, battery and false-trigger testing needed.
- Revisit when: Platform test results.

## D10 — Thirty-day project timeline
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: accepted
- Context: Owner specified one month in Step 04.
- Alternatives: One-month project deadline vs public launch deadline.
- Choice and reason: 30-day project timeline confirmed; interpretation as internal milestone is proposed in D11.
- Consequences: Requires clear achievable acceptance boundary.
- Revisit when: Owner clarifies deadline and capacity.

## D11 — Internal development release
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: proposed
- Context: Step 04 planning needs a complete demonstrable journey within one month.
- Alternatives: Ambitious broad implementation vs thin internal slice.
- Choice and reason: Proposed V0.1 internal milestone with representative integrations and full journey; see ROADMAP.
- Consequences: Preserves public vision but 27 musts are aggressive.
- Revisit when: Confirm capacity and feasibility; owner approves adjustment.

## D12 — Execution environment
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: proposed
- Context: Cloud tasks can be independent of unavailable laptop.
- Alternatives: Local only vs cloud-assisted routing.
- Choice and reason: Cloud worker for supported cloud tasks; local worker for authorized device operations; offline queue.
- Consequences: Infrastructure, data residency and cost; sleeping hardware cannot reliably execute local work.
- Revisit when: Verify architecture and actual device tests.

## D13 — Quality and security targets
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: proposed
- Context: CampusFix guide requires measurable targets.
- Alternatives: Qualitative goals vs testable benchmarks.
- Choice and reason: Use NF01–NF67 as proposed targets; security/privacy gates are mandatory design priorities.
- Consequences: Requires test fixture definitions, resource budget and independent review.
- Revisit when: Benchmark results, risk analysis and owner approval.

## D14 — Technology and commercial model
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: proposed
- Context: Earlier brainstorming included technology candidates and freemium.
- Alternatives: Multiple stacks/providers; free/paid/other models.
- Choice and reason: No technology stack or pricing finalized. Freemium and marketplace monetization are options only.
- Consequences: Avoid premature lock-in; need evidence and budget decisions.
- Revisit when: Technology experiments and customer validation.

## D15 — Earlier narrow MVP proposal
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: superseded
- Context: Initial product-thinking exercise selected developers, five apps and first 100 users.
- Alternatives: Narrow public MVP vs universal product.
- Choice and reason: Superseded by D01, D03 and D08; those earlier choices are examples or internal experiments only.
- Consequences: Do not revive earlier scope without explicit owner decision.
- Revisit when: Only new owner direction.

## D16 — Continuous monitoring proposal
- Date and owner: 2026-12-24 (recorded); project owner, with assistant drafting.
- Status: superseded
- Context: Initial concept proposed monitoring all device activity.
- Alternatives: Continuous monitoring vs authorized learning.
- Choice and reason: Superseded by D06. No blanket surveillance.
- Consequences: Personalization uses consented data and interactions.
- Revisit when: Only new explicit privacy decision.

## D17 — Internal milestones and public scope
- **Date and owner** — 2026-12-26, project owner.
- **Status** — accepted for release planning. D11 remains proposed.
- **Context** — D10 establishes the one-month timeline. D11 proposes a particular demonstration and 27 Must items.
- **Alternatives** — Approve the full demonstration now or confirm the use of internal milestones while reviewing capacity.
- **Choice and reason** — The owner permits internal milestones so we can test the product in stages while preserving the complete public experience in D01–D09.
- **Consequences** — Internal deferrals leave public requirements intact. The exact day-30 scope, public launch date, stack and implementation authorization remain open. D12–D14 remain proposals.
- **Revisit when** — The owner reviews available capacity and the acceptance criteria for D11.

## Step 05 — Technology investigation

The project owner confirmed TD01–TD12 in a separate discussion. Its date is unknown. The dates below record when the decisions entered this log. Acceptance covers the stated direction only. The [technology investigation](TECH_STACK.md) distinguishes official documentation from candidate implementations and [planned experiments](TECH_STACK.md#experiments). All twelve experiments remain untested.

### How Step 05 affects earlier decisions

| Earlier record | Current interpretation as of 2026-12-27 |
|---|---|
| D01–D09, D15–D16 | The universal product, privacy boundaries and complete public release policy stand. Both superseded proposals stay superseded. |
| D10, D11, D17 | The one-month timeline is internal. D11's specific demonstration and 27 Must items remain proposed. Development continues beyond the month. |
| D12 | D18 and D27 resolve the proposed execution direction. Worker implementation and hosting remain open. |
| D13 | Quality targets remain proposed, including NF07, NF08 and NF11. D20 leaves them unchanged. |
| D14, D17 | D14 is partially resolved. D17's description of the open stack reflects the earlier review. Step 05 confirms the clients and architecture below. Backend technologies, service providers, production budget, pricing and implementation authorization remain open. |

## D18 — Hybrid cloud and local processing (TD01)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F55–F65, NF03, NF15–NF16.
- **Alternatives** — Cloud only, device only, or shared orchestration with cloud and local execution.
- **Choice and reason** — Use hybrid processing so an Android user can delegate work while the Mac is unavailable. Authorized cloud-compatible steps can proceed independently of the laptop when their services and credentials are available. Steps requiring unavailable local resources must remain queued.
- **Trade-offs** — This preserves continuity and can keep private files local. Coordinating devices adds failure modes and synchronization work.
- **Consequences** — Authenticate dispatch, check actual capability, persist step state and revalidate permissions before resuming. Never promise execution on a sleeping or powered-off Mac.
- **Evidence** — [Mac power and file access constraints](TECH_STACK.md#platforms).
- **Planned verification** — E01, untested. Disconnect the Mac during independent cloud and local work. Check cloud completion, visible local queuing and eligible resumption after reconnect. Repeat with access revoked.
- **Revisit when** — Connectivity, privacy obligations or cloud reliability prevent safe execution.

## D19 — Automatic multi-model routing (TD02)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F29–F41, F92, NF31–NF36, NF65–NF67.
- **Alternatives** — One model, manual provider selection, or automatic routing among eligible hosted and local models.
- **Choice and reason** — Route automatically because classification, confidential work and complex reasoning have different needs. Enforce privacy, permission, tool compatibility and minimum quality first. Then consider task complexity, hardware, availability, quotas, latency and cost.
- **Trade-offs** — Matching capability to the task may reduce cost and provider dependence. Routing adds latency, adapter maintenance and evaluation work.
- **Consequences** — Maintain model capabilities and availability behind a common interface. Recheck every fallback. An outage never authorizes disclosure to another provider. Model choices and quality thresholds remain open.
- **Evidence** — [Provider capabilities, data use and limits](TECH_STACK.md#model-access).
- **Planned verification** — E02, untested. Compare accuracy, tool use, privacy, latency and cost on simple, reasoning, confidential and multi-tool cases, including provider failure.
- **Revisit when** — Routing errors, overhead or maintenance outweigh measured benefits.

## D20 — Zero-cost-first infrastructure (TD03)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — NF07–NF10, NF15–NF16, NF65–NF67. Development and internal testing have a ₹0 budget.
- **Alternatives** — Pay from the start, self-host everything, or combine free services and local processing with an upgrade path.
- **Choice and reason** — Use suitable free tiers, open-source tools and local resources within budget. Preserve a migration path to paid services if actual demand and production needs justify an approved expense.
- **Trade-offs** — This avoids initial spending but exposes the project to quotas, inactivity policies, availability risks and possible API or distribution costs.
- **Consequences** — Track resource use and prevent unapproved charges. Investigate whether representative use by up to 500 early users fits. Actual capacity is unknown. This objective sets neither a concurrency target nor a public user cap.
- **Evidence** — [Hosting, database and model plan conditions](TECH_STACK.md#infrastructure).
- **Planned verification** — E03, untested. Separate registrations, monthly and daily activity and peak concurrency. Estimate tasks, requests, tokens, storage, traffic and cost, then test increasing loads within allowed quotas after implementation.
- **Revisit when** — Terms, demand, quota pressure, reliability or an approved budget change the options.

## D21 — Unlimited task assignment with resource-aware execution (TD04)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F35–F41, F58–F59, F74, F85, NF05, NF07–NF09, NF66.
- **Alternatives** — Fixed daily counts, unrestricted immediate execution, or assignment without an arbitrary daily cap and with managed execution.
- **Choice and reason** — Let users delegate while other tasks run. Apply documented safety and capacity checks at admission. Execute eligible independent work concurrently and visibly queue accepted work that must wait.
- **Trade-offs** — Users can keep assigning tasks. Delays, fairness and abuse prevention require active management.
- **Consequences** — Respect dependencies and budgets, report quota and device delays, allow queued cancellation, preserve history and recheck permission before resumption. Model changes follow D19.
- **Evidence** — [Provider and execution limits](TECH_STACK.md#infrastructure).
- **Planned verification** — E04, untested. Exceed configured concurrency, cancel queued work and check responsiveness, admission outcomes and every accepted task ID for loss or duplicate effects.
- **Revisit when** — Queue delays, abuse or resource consumption become unsustainable.

## D22 — Hybrid AI provider authentication (TD05)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F15–F19, F31, F78–F84, F93, NF18–NF24, NF65–NF67.
- **Alternatives** — Platform credentials only, mandatory personal keys, or platform access with optional personal credentials and local models.
- **Choice and reason** — Offer permitted platform-managed access by default so users can start without obtaining a key. Allow compatible personal keys and local models for users who want them.
- **Trade-offs** — Simpler onboarding and user choice introduce shared quota pressure, credential isolation and spending risks.
- **Consequences** — Verify provider terms before adoption. Secure, isolate, revoke and remove credentials. Show usage and require explicit authorization before consuming personal paid credits. Use an eligible fallback or queue when access is unavailable.
- **Evidence** — [Provider access, terms and quota constraints](TECH_STACK.md#model-access).
- **Planned verification** — E05, untested. Onboard without a key, connect an isolated test key, simulate paid-credit consent and denial, authorize a cost-free request, revoke the key and verify reuse fails.
- **Revisit when** — Terms, cost, security or quotas make default access unsustainable.

## D23 — Hybrid storage and synchronization controls (TD06)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F05, F25–F28, F42–F49, F77, F91, F94, NF25–NF30.
- **Alternatives** — Cloud-first storage, local-first storage, or automatic placement within user-configurable privacy rules.
- **Choice and reason** — Synchronize permitted information for continuity while keeping local-only data on its device. AI may recommend placement. Trusted policy must enforce the user's choices before any transfer.
- **Trade-offs** — Users gain control over disclosure. Some context may be unavailable elsewhere, and offline changes can conflict.
- **Consequences** — Enforce workspace boundaries, provenance, encryption, retention and deletion propagation. Keep credentials in dedicated secure storage. Example data classifications and the Smart, Privacy-first and Custom modes remain proposals.
- **Evidence** — [Platform access and provider data handling](TECH_STACK.md#model-access).
- **Planned verification** — E06, untested. Seed synchronized and local-only memories, inspect transfer destinations, delete a memory and reconnect. Check that restricted data stays local and deleted content never reappears.
- **Revisit when** — Privacy findings, synchronization conflicts or costs require a different policy.

## D24 — Hybrid MCP and plugin ecosystem (TD07)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F13–F24, F61–F65, NF10, NF24, NF50–NF52, NF55.
- **Alternatives** — Build every integration, rely entirely on existing MCP servers, or combine supported integration types.
- **Choice and reason** — Combine compatible MCP servers, official APIs, supported native interfaces and first-party and third-party plugins to cover diverse professions. Use graphical fallback only where permitted and explicitly authorized.
- **Trade-offs** — Reuse can reduce duplicate work. Multiple publishers and versions add licensing, trust and compatibility risks.
- **Consequences** — Review permissions, licenses and versions, isolate untrusted plugins and label full, partial and unavailable capabilities. No MCP SDK, protocol version or isolation mechanism is selected.
- **Evidence** — [MCP authorization, tool trust and platform restrictions](TECH_STACK.md#integrations).
- **Planned verification** — E07, untested. Connect a compatible MCP server, register a first-party test integration and verify an untrusted plugin cannot access unrelated resources.
- **Revisit when** — Licensing, provider restrictions, safety, reliability or upkeep make an integration unsuitable.

## D25 — Phased distribution (TD08)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — NF23, NF48–NF52 and the [public release gates](ROADMAP.md) under D08 and D17.
- **Alternatives** — Stores from day one, website only, or direct downloads followed by supported stores.
- **Choice and reason** — Start distribution through the official website for both clients to exercise installation and updates. Pursue Mac App Store and Google Play distribution later, subject to eligibility and compliance.
- **Trade-offs** — Direct downloads allow controlled testing. The project must manage package integrity, updates, platform checks and potential signing costs.
- **Consequences** — Restrict pre-release testing to controlled access. Apply the complete public gates before open downloads through any channel. Respect OS protections. The ₹0 internal budget gives no assurance of free trusted distribution.
- **Evidence** — [Signing, notarization and distribution requirements](TECH_STACK.md#distribution).
- **Planned verification** — E08, untested. Verify signing, integrity, installation, permission handling and upgrades across supported OS versions, including rejected invalid packages.
- **Revisit when** — Cost, eligibility or platform policy prevents compliant distribution.

## D26 — Native clients and a shared backend (TD09)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F04–F11, F55–F65, NF43–NF49.
- **Alternatives** — Native clients, Flutter with platform bridges, or native interfaces sharing client logic through Kotlin Multiplatform or an equivalent library.
- **Choice and reason** — Use Swift and SwiftUI with AppKit where needed on macOS, and Kotlin with Jetpack Compose on Android. Direct platform integration matters for speech, file access, device state, permissions and background work.
- **Trade-offs** — Native access reduces bridge dependencies and eases platform debugging. Two interfaces increase development, maintenance and test work.
- **Consequences** — Share orchestration, model routing, permitted memory, scheduling and cloud integrations through the backend. Platform restrictions still apply. Toolchain versions and backend implementation remain open.
- **Evidence** — [Native APIs and cross-platform alternatives](TECH_STACK.md#platforms).
- **Planned verification** — E09, untested. Compare native and Flutter file access, microphone use and background task reception for effort, permissions, reliability, resource use and compatibility.
- **Revisit when** — A shared alternative demonstrates equivalent capabilities with substantially less effort.

## D27 — Adaptive offline functionality (TD10)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F55–F62, F90, NF12, NF15–NF16, NF43–NF45.
- **Alternatives** — Require connectivity, require extensive local inference everywhere, or adapt to each device and connection.
- **Choice and reason** — An available device without internet may perform supported, locally authorized operations. This preserves lightweight functionality without requiring a large local model. Queue cloud-dependent steps and work requiring unavailable local resources.
- **Trade-offs** — Users retain useful capabilities during outages. Offline state, changing permissions and reconciliation add complexity.
- **Consequences** — Show degraded capability, honor local-only rules, revalidate before resuming and synchronize only authorized changes. Rules for revocation and deletion confirmation on disconnected devices remain open.
- **Evidence** — [Device and background execution limits](TECH_STACK.md#platforms).
- **Planned verification** — E10, untested. Disconnect internet on an available device, run a supported local task, queue a cloud task and reconnect. Check policy changes, authorized synchronization and duplicate prevention.
- **Revisit when** — Resource use, complexity or measured demand changes the appropriate offline scope.

## D28 — Modular monolithic backend (TD11)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F29–F41, NF07–NF10, NF53–NF57, NF65–NF67.
- **Alternatives** — A conventional monolith, a modular monolith or independently deployed microservices.
- **Choice and reason** — Start with explicit module boundaries in one main backend deployment to limit operational work for one developer with one internal month and ₹0.
- **Trade-offs** — Fewer deployments simplify operations and debugging. Shared resources can couple failures and constrain independent scaling.
- **Consequences** — Keep interfaces independently testable. Allow separate workers for durable or long-running operations. The [module layout](ARCHITECTURE.md) is provisional. Extract individual services only when measurements justify it.
- **Evidence** — D10 and D20 establish planning constraints. [Hosting limits](TECH_STACK.md#infrastructure) inform the evaluation. Actual isolation and performance remain unknown.
- **Planned verification** — E11, untested. Run concurrent workflows, isolate module tests, induce a module failure and measure effects on unrelated work and resource use.
- **Revisit when** — Measured bottlenecks, isolation, deployment or demand justify extracting a specific module.

## D29 — Broad hardware support and automatic adaptation (TD12)

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F55–F60, NF43–NF49.
- **Alternatives** — Target the owner's Mac alone, Apple Silicon alone, or compatible Intel and Apple Silicon Macs alongside varied Android devices.
- **Choice and reason** — Adapt to hardware and OS capabilities so compatible lower-specification devices can use permitted cloud services and lightweight local operations without mandatory model installation.
- **Trade-offs** — Broader reach increases compatibility testing and maintenance across architectures and software versions.
- **Consequences** — Assess processor architecture, CPU, GPU, RAM, available storage, OS, connectivity, resource availability, permissions and local model compatibility. Explain unavailable features. Minimum OS versions and actual Intel coverage remain unknown.
- **Evidence** — [Apple binary guidance and toolchain compatibility](TECH_STACK.md#platforms).
- **Planned verification** — E12, untested. Compare detected capabilities, supported operations and resource use across representative Intel Macs, Apple Silicon Macs and Android devices, including devices without local models.
- **Revisit when** — Security support, required APIs or dependencies make a configuration unsupportable.

## Step 06 — Choose each layer independently

The project owner confirmed D30–D43. The original discussion date is unknown. Each date below records when the decision entered this log. The [layer responsibilities](TECH_STACK.md#step-06-layer-responsibilities) describe the agreed boundaries. All [experiments E13–E26](TECH_STACK.md#step-06-experiments) remain untested. These decisions authorize documentation only.

### How Step 06 affects earlier decisions

| Earlier records | Current interpretation |
|---|---|
| D01–D02, D08, D17, D25–D26 | D30 defines the website's initial role. The native apps retain the complete private experience. Public downloads still require all release gates. |
| D03–D07, D22–D24 | D34–D39 refine who can act, what plugins may access and how memory moves. User and device authentication, provider access, spending consent and action approval remain distinct. |
| D09, D18–D19, D21, D27–D29 | D31–D33, D36, D39 and D42–D43 refine communication, execution, placement and voice. A worker or specialist does not require its own service. Assignment remains free of arbitrary daily caps. |
| D10–D11, D13–D14, D20 | The one-month milestone remains internal. Its exact scope and the numerical targets remain proposed. New experiments and F95–F96 do not expand the 27 Must items. The ₹0 development and internal testing budget stands. Up to 500 early users remains a conditional workload objective. |

## D30 — Product and distribution website

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F04, F05, F73, NF17, NF23, NF48–NF49 and the [public release gates](ROADMAP.md).
- **Alternatives** — A product and download site, a site with account and device management, or a browser-based agent.
- **Choice and reason** — Use the website for product information, macOS and Android downloads, installation guidance, release notes, documentation, privacy and applicable legal information. Concentrate development on the native clients.
- **Trade-offs** — A smaller public interface reduces upkeep. Users initially need a native app to interact with their agent.
- **Consequences** — Keep private data, account and device management and agent controls outside the public site. The website framework remains open.
- **Evidence** — D25–D26 and [distribution constraints](TECH_STACK.md#distribution). See [signing](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E13, untested. Check content, download integrity and supported installs. Check that the site exposes no private application data.
- **Revisit when** — Evidence of demand for browser access justifies its security and maintenance costs.

## D31 — Hybrid communication

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F05, F74–F77, F85–F87, NF04, NF18.
- **Alternatives** — REST only, persistent real-time connections only, or a mix of request-response, live updates and push.
- **Choice and reason** — Use request-response for routine operations, real-time delivery for active progress and supported push mechanisms for background notifications. Routine work should not require an open connection.
- **Trade-offs** — Each channel suits its delivery context. Authentication, reconnection and duplicate messages complicate recovery.
- **Consequences** — Reconcile missed events against authorized state. A notification cannot grant permission or prove an operation succeeded. Protocols and messaging services remain open.
- **Evidence** — D02, D23, D27 and [platform limits](TECH_STACK.md#platforms). See [delivery](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E14, untested. Disconnect a client during a task, miss and repeat updates, reconnect and compare both authorized views with recorded progress.
- **Revisit when** — Latency, missed updates, recovery failures or battery use undermine continuity.

## D32 — Hybrid task execution

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F29–F41, F55–F62, F66–F72, F90, NF05, NF09, NF12–NF16.
- **Alternatives** — Synchronous execution only, a queue for every operation, or direct, queued, scheduled and device-specific execution.
- **Choice and reason** — Run eligible short operations directly to avoid unnecessary waits. Use durable background work and schedules for tasks requiring coordination or recovery. Route steps to authorized cloud or device workers.
- **Trade-offs** — Quick tasks can finish sooner. Multiple paths must share cancellation, dependency, authorization and retry rules.
- **Consequences** — Track accepted tasks and durably record consequential operations before effects, including on direct paths. Reconcile uncertain effects before retries. Eligible cloud work can continue without the laptop. Keep steps needing unavailable local resources queued. Queue, scheduler and worker runtime remain open.
- **Evidence** — D18, D21, D27 and [execution constraints](TECH_STACK.md#infrastructure). See [retry safety](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E15, untested. Mix short, dependent, concurrent and scheduled work. Disconnect a required device, cancel a queued step and interrupt a simulated write. Verify routing and safe recovery.
- **Revisit when** — Misclassification, delays, duplicate effects or loss expose a weakness in either path.

## D33 — Hybrid database access

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F29, F34, F37–F41, F88, F90, NF12–NF14, NF17.
- **Alternatives** — Direct SQL only, an object-relational mapper (ORM) only, or an ORM or query abstraction alongside parameterized SQL.
- **Choice and reason** — Use abstractions for routine operations and parameterized SQL where concurrent claims, transactions or specialized retrieval require precise control.
- **Trade-offs** — Routine access becomes simpler while complex operations remain explicit. Two access paths require consistent transaction conventions.
- **Consequences** — Enforce the same ownership, authorization and history rules on both paths. PostgreSQL, SQLite, Supabase, pgvector and ORM libraries remain candidates. A database claim alone cannot establish an external outcome.
- **Evidence** — D23, D32 and the [proposed data model](ARCHITECTURE.md#data-model). See [transaction models](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E16, untested. Race workers for the same task using each access method. Compare successful claims, rollback and retry. Require one authoritative claim and consistent history.
- **Revisit when** — Either method compromises isolation, consistency, performance or maintainability.

## D34 — Hybrid user and device authentication

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F01–F06, F55–F59, F78–F84, NF17–NF20, NF22.
- **Alternatives** — Cloud authentication alone, independent device identities alone, or a unified account with individually registered device identities.
- **Choice and reason** — Pair each device with one user identity and give it distinct credentials, sessions and permissions so users can revoke a device independently.
- **Trade-offs** — The user keeps one agent across devices. Device trust and restricted offline authority add lifecycle and recovery work.
- **Consequences** — Restrict offline use to verifiable local grants. Recheck revocation and permissions on reconnect before resuming work. Report disconnected devices as unconfirmed. Immediate remote enforcement cannot be assumed. Authentication mechanisms and offline validity rules remain open. Biometrics are optional candidates.
- **Evidence** — D02, D27 and [credential boundaries](TECH_STACK.md#platforms). See [revocation](TECH_STACK.md#delivery-execution-and-authority). D22 separately covers model providers.
- **Planned verification** — E17, untested. Register two devices, authorize operations, revoke one online and repeat while disconnected. Check restricted offline behavior, reconnection denial and continued authorized use of the other device.
- **Revisit when** — Revocation, recovery or offline access tests expose unsafe or unusable behavior.

## D35 — Adaptive, risk-based autonomy

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F12, F28, F78–F84, F86, F88, NF20–NF22, NF34, NF58.
- **Alternatives** — Approve every action manually, rely on preauthorization alone, or adapt approval to risk and scoped policy.
- **Choice and reason** — Permit authorized low-risk actions to proceed without repeated prompts. Require appropriate approval for sensitive actions under application, device, workspace and action policies.
- **Trade-offs** — Fewer interruptions depend on reliable risk assessment, clear requests and inspectable history.
- **Consequences** — Trusted policy checks each operation independently of AI output. Bind approvals to the exact action and current arguments. Organizational and platform restrictions prevail. Manual, Balanced, Autonomous and Custom remain proposed interface labels.
- **Evidence** — D07 and the [access matrix](REQUIREMENTS.md#access-matrix). See [authorization](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E18, untested. Exercise an allowed low-risk action, a prohibited request, a matched sensitive approval, rejection, changed arguments and revoked permission. Compare actual effects and audit records.
- **Revisit when** — Unnecessary prompts, missed risks or ambiguous scope impair safe control.

## D36 — Dynamic agent orchestration

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F23–F24, F28–F41, F92, NF14, NF31–NF35, NF65–NF66.
- **Alternatives** — One agent for everything, always-active specialists, or one personal agent that activates specialists selectively.
- **Choice and reason** — Keep a single coordinating agent. Use deterministic workflows or ordinary workers when sufficient. Delegate to specialists only when complexity warrants additional reasoning.
- **Trade-offs** — Selective delegation can avoid model calls on simple work. Complex tasks require dependency handling, controlled context sharing and verification of combined results.
- **Consequences** — Scope each delegation to the task and workspace. Specialists cannot expand grants. D19 routes individual inference requests. Orchestration libraries remain open.
- **Evidence** — D02, D05, D19 and [model access constraints](TECH_STACK.md#model-access). See [delegation](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E19, untested. Compare simple and complex workflows with and without specialists. Measure correctness, latency, calls, tokens and recovery after a failed subtask.
- **Revisit when** — Specialists add more cost, latency or errors than their evaluated benefit justifies.

## D37 — Trust tiers for the plugin ecosystem

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F13–F24, F78–F84, NF21–NF24, NF50–NF52, NF55.
- **Alternatives** — A closed approved catalog, an open ecosystem without central review, or a catalog with differentiated trust.
- **Choice and reason** — Support first-party and reviewed third-party plugins, external MCP servers and custom integrations while distinguishing their review status and risks.
- **Trade-offs** — A broader catalog requires secure installation, compatibility review, version checks and isolation.
- **Consequences** — Enforce permissions, credential isolation, resource controls and revocation for every plugin. Review cannot guarantee safety or grant access. First-party, reviewed third-party, external user-authorized, custom developer and blocked/untrusted are proposed categories. SDKs and isolation technology remain open.
- **Evidence** — D24 and [MCP and integration evidence](TECH_STACK.md#integrations). See [tool annotations](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E20, untested. Exercise permitted integrations, then attempt unrelated credential access, unauthorized reads, self-granted permissions and reuse after revocation. Verify denial and isolation.
- **Revisit when** — Plugin behavior, review workload or containment failures expose gaps in trust classification.

## D38 — Hybrid personal memory

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F25–F28, F42–F54, F91, F94, NF25–NF30.
- **Alternatives** — Structured records alone, semantic retrieval alone, or structured, episodic, semantic and procedural memory together.
- **Choice and reason** — Combine facts, past interactions, related context and learned workflows. Personalize initially through retrieval and saved preferences without continuous model retraining.
- **Trade-offs** — Richer context increases the work of tracking provenance, relevance, retention, corrections and deletion.
- **Consequences** — Learn only from authorized connected applications, assigned tasks, prior interactions and user preferences or feedback. Exclude blanket device surveillance. Keep inferred habits distinct from confirmed preferences. Allow inspection, correction, deletion and disablement. Storage and retrieval tools remain open.
- **Evidence** — D06, D23 and [memory and transfer requirements](REQUIREMENTS.md). See [sensitive data](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E21, untested. Retrieve relevant and stale memories, correct and delete entries, disable learning and reconnect. Check provenance, prohibited transfers and whether obsolete content resurfaces.
- **Revisit when** — Stale retrieval, privacy violations or unreliable corrections diminish user trust.

## D39 — Data-specific synchronization

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F05–F06, F28, F42–F49, F58–F59, F77, F82, F90–F91, F94, NF04, NF12–NF13, NF22, NF27.
- **Alternatives** — Cloud-first sync, local-first sync, or authority and transfer rules by data category.
- **Choice and reason** — Use authoritative cloud state for shared task claims and account and device identity. Keep local-only information on its device unless explicitly authorized for transfer. Allow bidirectional updates to eligible preferences and memories under policy.
- **Trade-offs** — Each category can use appropriate privacy and consistency rules. Versions, conflicts and deletions require reconciliation.
- **Consequences** — Queue offline requests awaiting connectivity. Distinguish local requests from confirmed shared claims. Recheck grants, cancellations and deletions before replay. Conflict algorithms, transport and disconnected deletion confirmation remain open. No universal replication engine is selected.
- **Evidence** — D23, D27, D34 and [F94](REQUIREMENTS.md#o-model-access-and-data-placement). See [delivery and retries](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E22, untested. Edit records on disconnected clients, delete an entry, revoke a grant and replay a repeated request on reconnect. Check conflict visibility, no resurrection, no unauthorized transfer and one shared claim.
- **Revisit when** — Privacy failures, frequent conflicts or duplicate execution require different authority rules.

## D40 — Risk-based automated testing and manual verification

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — NF12–NF24, NF31–NF36, NF43–NF57 and RT01–RT18.
- **Alternatives** — Primarily manual testing, comprehensive automation from the start, or risk-based automation with manual checks.
- **Choice and reason** — Automate critical rules, security checks and execution recovery first. Manually verify platform and real-device behavior where direct observation matters.
- **Trade-offs** — Focused automation fits one developer's capacity. Manual coverage needs reproducible scenarios, controlled data and clear records.
- **Consequences** — Plan unit, integration, end-to-end, security, AI, concurrency, compatibility, offline and performance tests. Use isolated accounts and synthetic data for consequential actions. Test frameworks and CI tools remain open.
- **Evidence** — D13 and the [acceptance scenarios](ROADMAP.md#release-acceptance-tests).
- **Planned verification** — E23, untested. Map critical requirements to checks and exercise success, invalid inputs, denied access, duplicate attempts and recovery. Record unrun cases and device gaps.
- **Revisit when** — Escaped defects, unreliable tests or manual effort justify changing coverage.

## D41 — Privacy-aware observability

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F28, F88–F89, F94, NF25, NF30, NF58–NF61, NF65–NF67.
- **Alternatives** — Local diagnostics only, centralized monitoring only, or local diagnostics with sanitized operational metrics.
- **Choice and reason** — Combine local troubleshooting with permitted, sanitized measures of reliability, resource use and cost to diagnose cross-device failures with minimal disclosure.
- **Trade-offs** — Less personal data leaves each device. Sanitization, access controls and retention rules require validation.
- **Consequences** — Keep user-facing activity history separate from debugging logs. Never log credentials. Exclude raw microphone recordings, private conversations, confidential source code and screen recordings from routine telemetry. Monitoring tools and retention periods remain open.
- **Evidence** — D06, D23 and [monitoring requirements](REQUIREMENTS.md#k-monitoring). See [sanitization](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E24, untested. Trigger failures using synthetic sensitive markers. Check local logs, transmitted metrics and scoped activity history for useful diagnostics and prohibited disclosures.
- **Revisit when** — Diagnostic gaps, data exposure or retention risk require changes to collection.

## D42 — Workload-specific deployment

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F55–F59, F62, F66–F72, F90, NF07–NF16, NF62–NF67.
- **Alternatives** — Serverless-first hosting, persistent servers throughout, or placement according to workload needs.
- **Choice and reason** — Evaluate duration, persistence, connectivity and resource demands separately for APIs, background work, schedules and long jobs. Retain one modular monolithic backend and add durable workers or scheduling facilities only where necessary.
- **Trade-offs** — Matching workloads to execution facilities can improve fit. Multiple facilities add deployment coordination and quota tracking.
- **Consequences** — Preserve ₹0 development and internal testing, monitor quotas and prevent unapproved overages. Paid infrastructure requires explicit owner approval. No microservices, hosting provider or deployment configuration is approved.
- **Evidence** — D20, D28, D32 and [infrastructure limits](TECH_STACK.md#infrastructure). See [plan limits](TECH_STACK.md#delivery-execution-and-authority).
- **Planned verification** — E25, untested. Compare representative workloads against duration, recovery and quota limits. Measure usage and costs within budget and label simulations separately.
- **Revisit when** — Measured limits, reliability failures or approved budget changes warrant moving a workload.

## D43 — Hybrid full-duplex streaming voice

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Requirements** — F08–F12, F29–F35, F78–F84, F92–F96, NF02, NF13, NF20, NF25, NF30, NF34–NF35, NF43–NF49.
- **Alternatives** — Cloud-only voice, local-only voice, or adaptive local and cloud streaming with incremental execution.
- **Choice and reason** — Understand speech and adapt the plan as the user speaks. Stream responses and listen concurrently where supported so users can interrupt, correct and start eligible work before the full command ends.
- **Trade-offs** — Earlier safe work can reduce waiting. Streaming adds resource use, platform dependencies and risk from incomplete or revised speech.
- **Consequences** — Make continuous wake listening opt-in and policy-compliant. Detect customizable wake words locally where supported, never continuously upload ambient audio and never treat activation as authentication. Show microphone state and provide immediate disable controls. Prevent echoes and duplicate activations. Select permitted speech routes using privacy, connectivity, accuracy, hardware and cost. Engines, models and transport remain open.
  - **F95 — Early work.** Begin only safe, authorized preparation, read-only retrieval or reversible work on sufficiently clear input. Never commit a sensitive or irreversible action from incomplete or ambiguous speech. Resolve intent, validate current authority and obtain required approvals before consequential effects.
  - **F96 — Corrections.** A correction supersedes the affected instruction and invalidates its prior approval or pending request. Stop obsolete work where possible. Replan and obtain any required fresh approval for the revised action. Check and report actual effects, including completed or uncertain outcomes. An interruption does not undo a completed action.
- **Evidence** — D09, D19, D35 and [platform constraints](TECH_STACK.md#platforms). See [voice input and interruption](TECH_STACK.md#voice-input-and-interruption). The owner's description of Skydive inspired the interaction. Its internal implementation is unverified.
- **Planned verification** — E26, untested. Deliver speech incrementally, interrupt, revise a recipient, replay an obsolete approval and disable the microphone. Check safe early work, rejected stale approvals, accurate outcomes and zero premature or duplicate effects. Additional streaming latency measures are proposals with no approved thresholds. NF02 remains unchanged.
- **Revisit when** — Platform restrictions, privacy, correction errors, false activation, latency or resource use undermine safe interaction.

## Step 07 — Choose a frontend

The dates below record the project owner's approvals in this log. The original discussion date is unknown. D44–D54 refine D26 and D29 and partially resolve the website and networking choices in D30–D31. D25 distribution details and D43 voice transport remain open. D34–D35 and D39 still govern authority, approvals and synchronization. See the [frontend technology stack](TECH_STACK.md#frontend-technology-stack), [F97 and F98](REQUIREMENTS.md#q-frontend-continuity-and-preferences) and [planned experiments](TECH_STACK.md#step-07-experiments). Documentation establishes available options. Product compatibility, performance and capacity remain untested.

The Step 07 selections further resolve D14 while commercial terms and the backend stack remain open. These decisions preserve the universal personal agent and all public launch gates. The screen inventory and new requirements do not expand the one-month internal Must list. Development and internal testing retain the ₹0 budget. Paid services need separate approval. Up to 500 early users remains a conditional workload objective. Users can assign tasks without arbitrary daily caps while execution respects available resources. This approval covers documentation only. It selects no package versions, dependency bundles, toolchain versions or package manager and does not start implementation or Step 08.

## D44 — Multi-surface native macOS application

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Context** — Users need quick access while working in other apps and enough space to manage tasks, schedules, plugins, memories, devices and permissions.
- **Requirements** — F07–F11, F73–F77, F85–F87, F97, NF39.
- **Alternatives** — A dashboard alone (A) simplifies management but interrupts work. A menu bar and floating assistant alone (B) save space but limit detailed review.
- **Choice and reason** — Combine both approaches (C) in Swift and SwiftUI, using AppKit where needed. Add keyboard shortcuts and native notifications so users can choose the right entry point.
- **Advantages** — Quick interaction and detailed review can follow the same authorized task.
- **Trade-offs** — More windows, activation paths and permission states require coordinated lifecycle management and testing.
- **Consequences** — Share state across the dashboard, menu bar and floating voice interface. Recheck access before revealing details or acting on a notification. Reopening a view must never resubmit work.
- **Evidence** — D26, D43 and [Apple presentation, integration and design guidance](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E27, untested. Activate by shortcut, move between surfaces, close and reopen windows, deny permissions and follow notifications. Compare task identity, progress and outcomes.
- **Revisit when** — Activation, lifecycle or permission handling makes a surface unreliable or unsafe.

## D45 — Multi-surface native Android application

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Context** — Users away from their Mac need independent agent functions and access to authorized work on other registered devices.
- **Requirements** — F08–F11, F55–F59, F85–F87, F97, NF43, NF46–NF47.
- **Alternatives** — A mobile dashboard alone (A) favors review. A voice-first assistant (B) favors hands-free interaction but leaves gaps when speech is unavailable.
- **Choice and reason** — Combine both (C) in Kotlin and Jetpack Compose with supported Android APIs. Provide a dashboard, streaming voice, push-to-talk, notifications, device management and activity history.
- **Advantages** — Users can assign and monitor work through the interaction path available to them.
- **Trade-offs** — Manufacturer differences, lifecycle rules, microphone and notification restrictions and battery use complicate coverage.
- **Consequences** — Wake-word activation is opt-in where supported. Widgets, Quick Settings and compact floating interaction depend on platform support and permission. Jetpack Glance remains a widget candidate. Never assume unrestricted listening, background execution or graphical control. Eligible cloud work can proceed independently of the laptop. Steps needing unavailable local resources stay queued.
- **Evidence** — D18, D26, D27, D43 and [Android background, activation and interface guidance](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E28, untested. Compare dashboard, voice, notifications, routing and supported shortcuts across representative devices. Deny microphone access and disconnect the Mac. Check fallback, queue visibility and battery use.
- **Revisit when** — Policy, battery measurements or device reliability make an interaction path unsuitable.

## D46 — Astro and TypeScript for the public website

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Context** — D30 limits the initial website to public information, documentation and application distribution.
- **Requirements** — F04, F05, F73, NF17, NF39–NF42. Private device and task functions remain in the native clients.
- **Alternatives** — Plain HTML, CSS and JavaScript (A) minimize dependencies but increase manual content work. Next.js, React and TypeScript (C) offer static export and richer application features with added framework complexity.
- **Choice and reason** — Use Astro and TypeScript (B) for initially static, responsive, search-readable pages. Add browser interactivity selectively where a page needs it.
- **Advantages** — Reusable content and navigation can be delivered without a dedicated application server for fully static pages.
- **Trade-offs** — Static generation adds a build toolchain. Complex interactions may require additional technology later.
- **Consequences** — Proposed pages cover the product, capabilities, downloads, documentation, integrations, releases, support, privacy and legal information. Exclude private data and authenticated agent controls. Hosting, domain, installer storage, signing, update distribution, bandwidth and costs remain open.
- **Evidence** — D25, D30 and [Astro rendering and Next.js export documentation](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E29, untested. Inspect representative static output for readable content, navigation, accessibility, responsive layout, correct download references and absence of private data.
- **Revisit when** — Approved website needs grow into substantially interactive application workflows.

## D47 — Tailwind CSS with custom Astro components

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Context** — The public pages need a consistent original identity and maintainable styling for one developer using AI assistance.
- **Requirements** — NF39–NF42, NF56.
- **Alternatives** — Native CSS with Astro components (A) reduces dependencies but needs manual conventions. A prebuilt UI library (C) accelerates common layouts but may constrain design.
- **Choice and reason** — Use Tailwind CSS with reusable custom Astro components (B) and shared design tokens for responsive styling. Reserve native CSS for specialized effects where appropriate.
- **Advantages** — A component change can improve consistency across multiple pages while preserving control of the design.
- **Trade-offs** — The build gains a dependency. Utility markup can become verbose and inconsistent without shared conventions.
- **Consequences** — Centralize recurring patterns and accessible states. Avoid unnecessary UI libraries. The integration method and dependency versions still require compatibility review.
- **Evidence** — D46 and [Tailwind and Astro styling guidance](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E30, untested. Change a shared navigation or download component. Compare affected pages, responsive layouts, keyboard focus, generated assets and maintenance effort.
- **Revisit when** — Build complexity, inconsistencies, performance or accessibility problems outweigh the reuse benefits.

## D48 — Feature-based MVVM and unidirectional data flow

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Context** — Multiple views of the same task, session, device or permission must agree through interruptions and reconnection.
- **Requirements** — F33–F35, F74, F77, F80–F82, F97, NF13, NF35.
- **Alternatives** — Independent view state (A) starts simply but duplicates logic. One application store (B) centralizes updates but couples unrelated features.
- **Choice and reason** — Use feature-based MVVM, unidirectional data flow and shared repositories (C). Views render state and forward actions. ViewModels coordinate presentation. Repositories and services supply consistent data.
- **Advantages** — Features can be tested independently while surfaces share the same authorized records.
- **Trade-offs** — Repository boundaries, event ordering and lifecycle management require deliberate coordination.
- **Consequences** — Proposed mechanisms include Swift ViewModels, SwiftUI Observation on supported targets and Swift Concurrency on macOS, plus Android ViewModel, StateFlow, Kotlin Coroutines and lifecycle-aware observation on Android. Trusted backend components enforce authorization and authoritative shared task state. Preserve local permission checks. ViewModels cannot issue grants or certify outcomes. Distinguish pending changes, stale data, unavailable information and verified outcomes.
- **Evidence** — D34, D35, D39 and [Apple Observation and Android architecture guidance](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E31, untested. Simulate progress, failure, completion, offline edits, view recreation and reconnection. Reorder and replay events. Compare all authorized views against the authoritative record and check for duplicate effects.
- **Revisit when** — State divergence, lifecycle errors or excessive coupling undermine correctness or maintainability.

## D49 — Native networking technologies

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted for general networking only.
- **Context** — Both native clients need authenticated HTTPS requests, real-time task events, synchronization, cancellation and recovery.
- **Requirements** — F05, F34–F35, F77, F90, F97, NF04, NF13, NF18.
- **Alternatives** — A third-party macOS framework adds a dependency. On Android, direct OkHttp (A) gives control with more manual handling. Retrofit with OkHttp (B) offers typed HTTP interfaces but may need separate event handling.
- **Choice and reason** — Use Foundation URLSession on macOS for native HTTP and WebSocket capabilities. Use Ktor Client with the OkHttp engine (C) on Android for configurable asynchronous networking in Kotlin.
- **Advantages** — Each client can follow its native concurrency model and support common communication behavior.
- **Trade-offs** — Separate adapters need equivalent tests. Ktor engine, plugin and version compatibility remain unverified.
- **Consequences** — Application logic must recover authoritative state, recheck authority, reconcile uncertain writes and prevent unsafe retries. Cancelling a request cannot establish rollback or task cancellation. The clients stay native without Kotlin Multiplatform. Event protocols, push services and authentication details remain open. WebSocket audio, WebRTC and other voice transports remain separate investigations.
- **Evidence** — D31, D39, D43 and [URLSession, Ktor and OkHttp documentation](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E32, untested. Compare authenticated requests, event replay, cancellation and recovery on both clients. Lose the reply after a write, revoke access and reconnect. Verify no unauthorized or duplicate effect.
- **Revisit when** — Engine compatibility, recovery behavior, security or maintenance costs prevent equivalent reliable operation.

## D50 — Provisional macOS 14 Sonoma minimum deployment target

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted as a provisional minimum.
- **Context** — D29 seeks broad hardware reach while D48 needs modern observation support.
- **Requirements** — F55–F62, F97, NF44–NF48.
- **Alternatives** — macOS 13 Ventura (A) reaches older hardware but requires older observation approaches. macOS 15 Sequoia (C) offers newer APIs but excludes additional Intel models.
- **Choice and reason** — Provisionally target macOS 14 Sonoma and later (B). SwiftUI Observation is available there and Sonoma lists older Intel models including the 2018 and 2019 Retina MacBook Air.
- **Advantages** — The baseline allows modern state observation and investigation of both Intel and Apple Silicon builds.
- **Trade-offs** — Some newer APIs need availability checks. Security updates and dependency support may narrow the viable range.
- **Consequences** — Investigate x86_64 and arm64 support and universal binaries subject to toolchain and dependency support. Check actual device capabilities before enabling advanced features. Demanding local models remain optional. OS eligibility alone cannot establish app compatibility.
- **Evidence** — D29, D48 and [Apple Observation, model lists, universal binaries and security releases](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E33, untested. Test installation and feature availability at the provisional minimum and on newer systems across available physical Intel and Apple Silicon Macs. Record denied permissions, unsupported paths and gaps.
- **Revisit when** — Before public release and whenever security updates, SDKs, dependencies or physical-device evidence change viability.

## D51 — Provisional Android 12 minimum deployment target

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted as a provisional minimum.
- **Context** — Device reach must be balanced against platform behavior, security and the maintenance effort of supporting older systems.
- **Requirements** — F08–F09, F55–F62, F97, NF43, NF45–NF47, NF49.
- **Alternatives** — Android 10, API 29 (A) reaches older devices with greater legacy and security concerns. Android 14, API 34 (C) reduces compatibility work but excludes more users.
- **Choice and reason** — Provisionally target Android 12 and later (B) with `minSdk` 31 to balance modern capabilities and hardware reach.
- **Advantages** — A defined installation baseline focuses compatibility testing while retaining devices older than Android 14.
- **Trade-offs** — Android 10 and 11 are excluded. Manufacturer behavior and security-update availability vary.
- **Consequences** — Select `targetSdk` against applicable platform and distribution rules and `compileSdk` against the approved toolchain and dependencies later. Adapt to RAM, processor, storage, connectivity, OS and permissions. Enforce foreground-service, microphone and accessibility restrictions.
- **Evidence** — D29, D45 and [Android API levels, SDK settings and execution restrictions](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E34, untested. Compare installation, voice, offline use, notifications, synchronization, resource use and supported operations on representative physical devices at the minimum and above.
- **Revisit when** — Before public release and when security status, platform policy, manufacturer behavior or physical testing limits safe support.

## D52 — Unified custom design system with native components

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Context** — Users should recognize tasks and controls across devices while retaining familiar keyboard, touch and assistive interactions.
- **Requirements** — F74–F76, F97, NF39–NF42.
- **Alternatives** — Independent platform designs (A) favor local conventions but may diverge. Identical custom rendering (C) favors visual uniformity at the expense of native behavior.
- **Choice and reason** — Use one original design system with native components (B). Follow Apple Human Interface Guidelines with SwiftUI and AppKit, use Jetpack Compose with Material 3 and custom components on Android, and use Tailwind CSS with custom Astro components on the website.
- **Advantages** — Common meanings and accessibility conventions can carry across platforms while interactions adapt to each device.
- **Trade-offs** — Separate implementations require ongoing comparison. Native controls may look different.
- **Consequences** — Share semantic tokens for identity, typography, color, spacing, iconography and motion. Align terminology, task status, loading and errors. Product name, logo, fonts, palette and layouts remain open. Keep the design original.
- **Evidence** — D44–D47 and [Apple, Android and web design guidance](TECH_STACK.md#step-07-evidence).
- **Planned verification** — E35, untested. Compare representative controls, focus, keyboard and touch interaction, assistive technology, appearance modes, expanded text and reduced motion.
- **Revisit when** — A shared convention conflicts with accessibility, platform expectations or clear task feedback.

## D53 — Unified AI command center with contextual workspaces

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Context** — A general-purpose agent must support natural voice and text commands while users manage concurrent work, schedules, devices and connected apps.
- **Requirements** — F05, F25–F28, F73–F77, F80–F81, F94, F97, NF17, NF28.
- **Alternatives** — A conversation-centric interface (A) favors commands but obscures parallel work. A dashboard-centric interface (B) favors oversight but slows conversational interaction.
- **Choice and reason** — Combine conversation, management and contextual workspaces in one command center (C) so users can issue instructions and review related work together.
- **Advantages** — Users can follow progress and resolve approvals within the relevant context.
- **Trade-offs** — Context selection, navigation and isolation need additional design and testing.
- **Consequences** — Personal, professional, project-specific and user-defined workspaces are proposed. Keep the active context visible. Switching never transfers restricted data or retargets an existing task or approval. Recheck access in the original context before displaying or acting. Detailed navigation and layouts remain open.
- **Evidence** — D01, D34, D35, D39 and [frontend responsibility boundaries](TECH_STACK.md#frontend-technology-stack). Workspace organization still needs product testing.
- **Planned verification** — E36, untested. Assign tasks across projects, switch contexts, open an old notification, monitor progress, review approvals and retrieve authorized context. Verify isolation after access changes.
- **Revisit when** — Users lose track of ownership, act in the wrong context or encounter privacy or accessibility failures.

## D54 — Internationalization-ready, adaptive multilingual architecture

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted.
- **Context** — Users may need different languages for reading, typing, giving commands and hearing responses. Locale conventions also affect numbers and dates.
- **Requirements** — F07–F12, F42, F66–F69, F98, NF39–NF42.
- **Alternatives** — English only (A) reduces initial work but hardcodes language assumptions. Comprehensive multilingual support from the start (B) creates a large translation and speech validation burden.
- **Choice and reason** — Prepare for internationalization now and validate languages progressively (C). The proposed implementation uses Xcode String Catalogs, Android string resources and locale-aware formatting, and Astro internationalization routing for translated public content.
- **Advantages** — Interface translation, conversation, recognition and synthesis can evolve independently.
- **Trade-offs** — Text expansion, fallback and translation quality require testing. Voice and mixed-language accuracy vary by language and technology.
- **Consequences** — Separate interface, voice-command, text conversation and spoken response languages, regional date and time formats, display time zone and number and currency formats. Display changes preserve values, currency, scheduled instants, recurrence and schedule zone. Only explicit schedule edits under F69 change schedule settings. Disclose unsupported capabilities and offer a safe fallback. The public language list and AI and speech providers remain open.
- **Evidence** — D43 and [Apple, Android and Astro localization guidance](TECH_STACK.md#step-07-evidence). These facilities cannot establish language coverage or speech accuracy.
- **Planned verification** — E37, untested. Switch each preference independently, reopen settings and compare values and schedules across a date boundary. Test invalid settings, missing translations, expanded text, ambiguous dates and unavailable speech input and output.
- **Revisit when** — Language coverage, provider limits, user needs or formatting errors require revised localization or fallback behavior.

## Step 08 — Choose a backend

The project owner selected the designs in D55–D69 in a separate discussion. The dates below record when they entered this log. The original discussion date is unknown. D70 records the business clarification separately. The project owner approved the Step 08 documentation on 2026-12-27. The research links distinguish published capabilities from project choices. [E38–E52](TECH_STACK.md#step-08-experiments) are planned checks linked to [existing requirements](REQUIREMENTS.md#step-08-verification-mapping). No implementation, compatibility, cost or capacity result follows from these decisions.

### How Step 08 refines earlier records

- **D14, D20, D42.** D70 replaces the earlier interpretation of 500 as a capacity objective. The number identifies the intended free introductory cohort. Base load and cost tests on representative activity and concurrency. The ₹0 development and internal testing budgets stand.
- **D23, D28, D32–D33, D39.** D55–D69 refine the modular monolith. PostgreSQL is selected for the shared queue, operation records, task and execution transactions and appropriate security audit history. The hybrid access and data-placement rules stand. Other stores, local databases, hosting, ORM, retrieval and synchronization details remain open. SQLite, Supabase and pgvector remain candidates in their respective areas.
- **D31, D34–D35, D40–D43, D48–D49.** The backend choices preserve native networking, trusted policy checks, hybrid voice, manual device testing and the separation of user history from diagnostics. Exact versions, deployment, authentication products, AI providers and voice transport remain open. The public website remains outside private agent workflows.
- **D01, D08, D10–D11, D17, D21.** Preserve the complete universal product, public launch gates and assignment without arbitrary daily quotas. The one-month milestone remains internal. These decisions change no requirement, numerical target, Must priority or release scenario and authorize no implementation or spending.

## D55 — Primary backend language and runtime

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — The shared backend coordinates provider calls, MCP tools, streaming communication, task execution and workers.
- **Requirements** — F07–F08, F17–F18, F29–F32, F37, F62, F92, NF01–NF02, NF05, NF07.
- **Alternatives** — Python (A) offers AI tooling and asynchronous I/O but adds cross-language contract work. Go (C) offers concurrent network services but adds a different SDK and maintenance environment.
- **Choice and reason** — Use TypeScript and Node.js (B) for the primary backend. Asynchronous I/O fits coordination across many external services.
- **Advantages** — Static typing and a shared language for contracts, validation and tooling simplify integration work.
- **Trade-offs** — Long CPU-bound work can block the request event loop. Native dependencies may restrict deployment.
- **Consequences** — Use asynchronous operations and isolate or delegate expensive processing and inference. Consider specialized Python or Go components only if measurements justify them.
- **Evidence** — [Node.js event-loop guidance](https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop) and [runtime comparisons](TECH_STACK.md#research-d55). The choice reflects project fit.
- **Planned verification** — E38, untested. Check supported Node.js LTS, TypeScript, SDK and dependency combinations. Measure event-loop delay and responsiveness under concurrent I/O and isolated computation.
- **Revisit when** — Measured latency, runtime limits or required SDK support prevent reliable coordination.

## D56 — Backend HTTP framework

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — The main Node.js backend needs HTTP routing, authentication middleware and flexibility across future deployment environments.
- **Requirements** — F02, F04–F07, F29, F73–F77, NF01, NF03–NF04, NF17–NF18.
- **Alternatives** — Fastify (A) offers Node.js plugins, encapsulation and schema validation. NestJS (B) offers modules, guards and injection with more framework conventions.
- **Choice and reason** — Use Hono (C) for a lightweight HTTP boundary based on web-standard requests and responses. Route grouping and middleware fit the modular monolith.
- **Advantages** — Adapters can stay small and the application can retain independent service interfaces.
- **Trade-offs** — We must enforce module boundaries ourselves. Framework portability cannot guarantee that Node.js packages work in edge environments.
- **Consequences** — Keep Hono at the transport boundary. Keep business logic independent of routes, middleware and runtime-specific adapters. Deployment and real-time transport choices remain open.
- **Evidence** — [Hono on Node.js](https://hono.dev/docs/getting-started/nodejs) and [framework and portability research](TECH_STACK.md#research-d56).
- **Planned verification** — E39, untested. Exercise Node.js integration, authentication middleware, streaming, candidate WebSocket mechanisms and runtime-specific limits. Check denied and interrupted requests.
- **Revisit when** — Adapter limitations, missing integration support or maintenance effort threaten security, streaming or deployment needs.

## D57 — Runtime validation and API contracts

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — Native clients, webhooks, workers, plugins, MCP servers, providers and models send data that TypeScript cannot validate at runtime.
- **Requirements** — F07–F08, F17–F21, F29–F32, F92, NF21, NF24, NF48–NF51, NF55.
- **Alternatives** — TypeBox with JSON Schema (B) favors schema interoperability. Valibot with Standard Schema (C) offers modular validation. Both need separate assessment of HTTP contract integration.
- **Choice and reason** — Use Zod for runtime validation and OpenAPI for HTTP contracts (A). Use JSON Schema representations for model and plugin exchange where supported.
- **Advantages** — Inferred types and executable validation can share definitions while clients and external plugin authors remain independent of Zod.
- **Trade-offs** — Transformations and runtime constraints may not survive schema conversion. Generated contracts can drift from behavior.
- **Consequences** — Validate incoming data and structured model proposals before use. Check outgoing contracts. Independently enforce identity, authorization, business rules and compatible schema versions.
- **Evidence** — [Zod JSON Schema conversion limits](https://zod.dev/json-schema) and [validation and contract research](TECH_STACK.md#research-d57).
- **Planned verification** — E40, untested. Compare Swift and Kotlin request and response fixtures with OpenAPI and runtime behavior. Exercise malformed and nested data, unsupported transformations and invalid tool proposals. Reject invalid work before acceptance.
- **Revisit when** — Conversion loses required constraints or native and external consumers cannot interoperate reliably.

## D58 — Hybrid intelligent failure management

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — Failures can occur during HTTP handling or long after acceptance while a worker, provider or device processes a step.
- **Requirements** — F19, F33–F35, F58–F59, F74, F85, F90, F92, NF12–NF14, NF35, NF52, NF59–NF60.
- **Alternatives** — Per-module recovery (A) duplicates formatting and retry logic. A central HTTP handler alone (B) cannot recover previously accepted work.
- **Choice and reason** — Combine centralized HTTP errors, domain-specific recovery and persistent task failures (C). Use Hono to map framework-independent errors to RFC 9457 Problem Details and applicable HTTP status codes.
- **Advantages** — Clients receive consistent, sanitized explanations. Independent tasks can continue while affected steps recover or wait.
- **Trade-offs** — Each operation needs a failure classification, durable recovery state and a safe retry policy.
- **Consequences** — Map failures to applicable HTTP codes, including 400, 401, 403, 404, 409, 429, 500 and 503. Apply bounded retries with backoff and jitter only where safe. Never automatically retry invalid, unauthorized or unverified irreversible actions. Use fallback providers or devices only within grants. Ask for intervention when recovery is unsafe.
- **Evidence** — [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) and [HTTP and Hono error handling](TECH_STACK.md#research-d58). The recovery policy is a project decision.
- **Planned verification** — E41, untested. Inject provider outages, quota exhaustion, bad input, revocation, network loss and partial failure. Verify safe messaging, persistent outcomes, independent progress and blocked unsafe retries.
- **Revisit when** — Misclassified failures, retry amplification or unclear recovery states create risk or unnecessary interruption.

## D59 — Backend module organization

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — D28 requires one maintainable backend with independently testable responsibilities and room for future extraction.
- **Requirements** — F13–F22, F29–F32, F66–F72, F78–F84, NF10, NF52–NF57.
- **Alternatives** — Global technical layers (A) scatter changes across folders. Feature grouping alone (B) leaves dependency direction and internal access unclear.
- **Choice and reason** — Organize by feature and apply Clean Architecture and ports and adapters selectively (C). Keep simple features small and isolate complex policy and execution rules from infrastructure.
- **Advantages** — Public module interfaces support isolated testing and changes without requiring separate services.
- **Trade-offs** — Boundaries need maintenance. Excessive layering burdens a small team.
- **Consequences** — Keep use cases independent of Hono, databases and queue libraries. Access other modules through public interfaces. Avoid cycles, private imports, speculative modules and mandatory folder templates. Logical worker groups do not require separate microservices.
- **Evidence** — [Node.js package boundaries](https://nodejs.org/api/packages.html) and [module and architecture guidance](TECH_STACK.md#research-d59). The exact module layout remains proposed.
- **Planned verification** — E42, untested. Review dependencies and exported interfaces. Exercise a use case without its HTTP adapter and substitute test infrastructure. Detect circular and private dependencies.
- **Revisit when** — Change coupling, test friction or measured scaling or isolation needs justify a different boundary.

## D60 — Idempotency and external reconciliation

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — Retries, worker races and lost replies can repeat a real action even if a client sees a single task.
- **Requirements** — F18, F29, F33–F34, F41, F80, F90, F96–F97, NF12–NF13, NF20, NF35.
- **Alternatives** — Temporary deduplication (A) loses state on restart. Durable database deduplication alone (B) cannot establish whether an external provider completed a write.
- **Choice and reason** — Combine durable idempotency with external reconciliation (C). Scope keys to the authorized operation and compare request fingerprints to distinguish a retry from changed input.
- **Advantages** — Matching authorized retries can return the existing task or recorded result. Reject conflicting key reuse before dispatch.
- **Trade-offs** — Reconciliation depends on provider capabilities. Some outcomes may remain unknown. External exactly-once execution cannot be guaranteed.
- **Consequences** — Persist distinct task and operation IDs with PostgreSQL transactions and uniqueness constraints. Recheck authorization before returning records or retrying. Use provider idempotency where supported, idempotent event consumers and a transactional outbox where needed. Verify uncertain effects externally and block unsafe resends.
- **Evidence** — [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) and [transactions, outbox and provider examples](TECH_STACK.md#research-d60). Stripe illustrates one provider's behavior only.
- **Planned verification** — E43, untested. Race workers, repeat identical and conflicting requests, interrupt dispatch, lose the response and replay events. Compare internal state with recorded provider effects, including unresolved writes.
- **Revisit when** — Duplicate effects, false matches, retention needs or provider limitations expose gaps in operation identity or reconciliation.

## D61 — Adaptive task concurrency

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — D21 permits unlimited assignment while each device, worker and provider has finite resources.
- **Requirements** — F36–F41, F55–F60, F92, F95, NF02, NF05–NF09, NF14–NF16, NF65–NF67.
- **Alternatives** — Fixed concurrency (A) cannot adapt to changing resources. Resource-only adjustment (B) misses fairness, priorities and dependencies.
- **Choice and reason** — Combine bounded adaptive concurrency with priorities, dependency checks and fair scheduling (C). Reserve capacity for interactive work, including voice.
- **Advantages** — Independent steps can progress in parallel while conflicting or resource-constrained work waits visibly.
- **Trade-offs** — Backpressure, starvation prevention, deadlines and cost controls complicate scheduling. Actual concurrency remains unmeasured.
- **Consequences** — Use persistent queues. Consider CPU, memory, complexity, connectivity, device and model availability, provider limits, risk, grants and cost. Eligible cloud work may proceed without the laptop when capacity exists. Queue steps needing unavailable local resources. D70 sets no concurrency limit.
- **Evidence** — [Slack rate limits](https://docs.slack.dev/apis/web-api/rate-limits/) and [resource and concurrency examples](TECH_STACK.md#research-d61). BullMQ illustrates a scheduling concept.
- **Planned verification** — E44, untested. Mix users, priorities, dependent and independent tasks. Throttle a provider and overload workers. Check bounded execution, fairness, queue visibility, dependency order and interactive responsiveness.
- **Revisit when** — Measurements show starvation, poor responsiveness, resource exhaustion or budget pressure.

## D62 — Backend security enforcement

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — Model proposals and untrusted external content can reach scheduled, delegated and local actions long after API authentication.
- **Requirements** — F04–F06, F16–F18, F28, F31, F59, F66–F72, F78–F84, F93–F96, NF17–NF24, NF28, NF34.
- **Alternatives** — Middleware alone (A) misses delayed and local execution. Independent module policies (B) risk inconsistent authorization.
- **Choice and reason** — Start with an internal central policy module and enforce its decisions at each trust boundary (C). Support allow, deny, require approval and restricted scope.
- **Advantages** — Common rules can reflect user choices and revocation while each executor checks the actual resource and operation.
- **Trade-offs** — Delayed and disconnected execution can encounter stale authority. Current permissions must be established before sensitive actions.
- **Consequences** — Check API entry, account and device identity, ownership, use cases, orchestration, workers, plugins and tools, local execution, storage and output. Revalidate scheduled work and exact approvals at execution. Isolate credentials, restrict token audience and apply least privilege, OS, organization and provider rules. Treat model output, plugin instructions and external content as untrusted. None can grant permissions.
- **Evidence** — [OWASP object authorization guidance](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/) and [policy and trust-boundary research](TECH_STACK.md#research-d62).
- **Planned verification** — E45, untested. Exercise revocation after scheduling, expired grants, cross-account requests, unregistered devices, malicious plugin output and attempted bypass. Verify no unauthorized disclosure or action.
- **Revisit when** — Inconsistent decisions, stale access or local enforcement gaps weaken protection.

## D63 — API versioning

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — Installed macOS and Android clients, plugins and device agents can update on different schedules.
- **Requirements** — F04–F05, F17–F21, F77, F97, NF48–NF51, NF55.
- **Alternatives** — An unversioned API (A) risks breaking older clients. Header versions (B) add routing, caching and diagnostic complexity.
- **Choice and reason** — Use URI-based major HTTP versions starting with `/api/v1` (C). Prefer compatible additions and introduce a new major version for incompatible changes.
- **Advantages** — The requested major contract is visible in the URL. Clients can migrate independently.
- **Trade-offs** — Supporting older contracts requires explicit compatibility tests, migration planning and deprecation decisions.
- **Consequences** — Routes such as `/api/v1/tasks` are illustrative. Version each native app, REST API, OpenAPI contract, plugin SDK and manifest, event schema, device protocol and database migration independently. Preserve official MCP negotiation. Final paths and support lifetimes remain open.
- **Evidence** — [Google API versioning guidance](https://google.aip.dev/185) and [API evolution and MCP research](TECH_STACK.md#research-d63).
- **Planned verification** — E46, untested. Replay older client contracts, add optional fields, introduce incompatible changes and request unsupported versions. Verify detection, safe rejection and plugin capability negotiation.
- **Revisit when** — Compatibility failures, migration burden or ecosystem requirements justify changing the version policy.

## D64 — Background job queue technology

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — Scheduled and long-running work must survive request completion and recover after interruptions within the modular monolith.
- **Requirements** — F29, F34–F41, F56–F59, F62, F66–F72, F90, NF08–NF09, NF11–NF16, NF62–NF67.
- **Alternatives** — BullMQ (B) needs backend-specific compatibility and licensing review. Managed queues such as Cloudflare Queues or Amazon SQS (C) reduce maintenance but introduce provider-specific retention, quota, cost and deployment limits.
- **Choice and reason** — Use pg-boss with PostgreSQL (A) behind a framework-independent queue interface. Reusing a compatible transactional store can avoid an additional datastore.
- **Advantages** — Durable jobs, scheduling and retry handling can share infrastructure with application records. A neutral interface keeps replacement possible.
- **Trade-offs** — Queue traffic competes for database connections and resources. A persistent job can wait indefinitely without a running worker. Sleeping hosts cannot promise continuous execution.
- **Consequences** — Plan persistent workers in logical groups. Enqueue within the acceptance transaction where supported. Otherwise require a tested atomic handoff such as a transactional outbox before accepting work. Keep live audio frames and routine voice events off the job queue. Hosting and versions remain open.
- **Evidence** — [pg-boss project](https://github.com/timgit/pg-boss) and [queue capabilities, alternatives and limitations](TECH_STACK.md#research-d64). Queue delivery cannot establish external effects.
- **Planned verification** — E47, untested. Check Node.js, PostgreSQL and pg-boss compatibility, transaction adapters, migrations, pooling, retention, scheduling and hosting restrictions. Interrupt enqueue and restart workers. Check rollback and recovery without lost accepted work.
- **Revisit when** — Measured contention, availability, workload or scale needs justify BullMQ, dedicated Redis-compatible infrastructure or a managed queue.

## D65 — Task lifecycle and state management

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — A task may span multiple steps, job deliveries, attempts and external effects. Users need a reliable account of what happened.
- **Requirements** — F29–F35, F38, F58–F59, F73–F77, F88–F91, F97, NF12–NF14, NF35, NF58–NF59.
- **Alternatives** — A simple status (A) omits history and dependencies. Full event sourcing (B) supports reconstruction at higher complexity, storage and privacy cost.
- **Choice and reason** — Maintain authoritative current task state through permitted transitions and persist important execution history separately (C). This supports recovery without replaying every event.
- **Advantages** — Users can see why work is waiting, what finished and which outcomes still need verification.
- **Trade-offs** — Concurrent transitions must preserve ownership and history. Retained records require minimization, access controls and retention rules.
- **Consequences** — Distinguish tasks and subtasks, dependencies, waiting reasons, worker ownership, job status, attempts, cancellation intent and external outcomes. Update shared state and corresponding history together in PostgreSQL transactions. A finished job cannot establish task success. Require evidence for completion, preserve partial or uncertain outcomes and keep exact state names provisional.
- **Evidence** — [Event sourcing trade-offs](https://learn.microsoft.com/en-gb/azure/architecture/patterns/event-sourcing) and [transaction and job-state research](TECH_STACK.md#research-d65).
- **Planned verification** — E48, untested. Attempt invalid and competing transitions. Interrupt a worker, retry a child step and simulate partial completion. Compare parent state, history, job ownership and verified effects after recovery.
- **Revisit when** — Recovery gaps, inconsistent histories, retention risks or reconstruction needs outweigh the current approach.

## D66 — Task cancellation and live interruption

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — Users can interrupt speech, correct instructions or stop work while devices and providers are at different stages of execution.
- **Requirements** — F11–F12, F33–F35, F64–F65, F70, F77, F80–F83, F90, F95–F97, NF13, NF20, NF34–NF35.
- **Alternatives** — Forced termination (A) risks inconsistent or unrelated work. Cooperative cancellation alone (B) supports cleanup but cannot address every external effect.
- **Choice and reason** — Combine persistent cancellation intent, cooperative signals, safe checkpoints, controlled termination and risk-aware compensation (C). Preserve full-duplex interaction and distinguish a cancellation request from verified cancellation.
- **Advantages** — A single task or group can stop further eligible steps while unrelated work continues and completed effects remain visible.
- **Trade-offs** — Signals can arrive late or fail to reach offline devices. Some provider actions cannot be stopped or reversed.
- **Consequences** — Use AbortController, AbortSignal, pg-boss and provider cancellation where supported. Pause or resume where safe. Terminate only safe, scoped local processes. F95 permits safe authorized early work while consequential actions wait for clear intent and approval. Under F96 invalidate obsolete plans and approvals, recheck revised work and synchronize actual effects. Compensation needs separate authorization and verification.
- **Evidence** — [Node.js cancellation APIs](https://nodejs.org/api/globals.html) and [worker and compensation research](TECH_STACK.md#research-d66).
- **Planned verification** — E49, untested. Interrupt speech, race cancellation against dispatch, disconnect a device and replay a stale plan. Verify blocked later steps, accurate partial and completed effects, uncertainty and any authorized corrective action.
- **Revisit when** — Missed signals, stale execution, unsafe cleanup or inaccurate feedback undermine user control.

## D67 — Observability technology

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — D41 requires operational diagnosis, cost attribution and accountability across requests and workers without collecting unnecessary personal activity.
- **Requirements** — F28, F88–F89, F91, F93–F94, NF19, NF25, NF30, NF58–NF61, NF65–NF67.
- **Alternatives** — Pino alone (A) supplies structured logs but leaves trace and metric gaps. OpenTelemetry alone (B) requires integration choices across signals with potentially different maturity.
- **Choice and reason** — Adopt Pino for structured JSON logs and OpenTelemetry for traces and metrics incrementally (C). Correlate requests, tasks and operations through identifiers.
- **Advantages** — The developer can relate latency, voice responsiveness, completion, backlog, failures and retries to resource use, token consumption and costs.
- **Trade-offs** — Instrumentation adds overhead and disclosure risk. Check JavaScript maturity separately for each signal and integration before selecting versions.
- **Consequences** — Keep user history, protected PostgreSQL execution and security audit records, and developer diagnostics distinct. Allowlist diagnostic attributes and redact sensitive values. Exclude credentials, authentication headers, conversations, emails, private files, recordings, raw prompts, responses and unfiltered payloads. Collection and visualization infrastructure remain open. Metering supports future analysis only.
- **Evidence** — [OpenTelemetry JavaScript](https://opentelemetry.io/docs/languages/js/) and [Pino and telemetry research](TECH_STACK.md#research-d67).
- **Planned verification** — E50, untested. Inject synthetic sensitive markers, inspect sanitized output and protected records, follow correlations and review retention, access, resource overhead and cost attribution.
- **Revisit when** — Privacy, signal maturity, missing diagnostics or operational cost warrant changes. Paid telemetry requires owner approval.

## D68 — Backend testing framework

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — D40 calls for risk-based automation and manual verification. Storage and worker recovery need realistic behavior while external failure tests need controlled side effects.
- **Requirements** — F18, F29–F41, F78–F84, F90, F95–F97, NF12–NF14, NF17, NF20–NF24, NF53–NF57.
- **Alternatives** — The Node.js test runner (A) minimizes dependencies but may need more manual setup. Jest (B) has established mocking and coverage support with additional TypeScript and ESM configuration to assess.
- **Choice and reason** — Use Vitest (C) for the TypeScript backend and Hono `app.request()` for suitable HTTP tests. Run compiler checks independently of runtime tests.
- **Advantages** — Mocking and coverage tools support repeatable failure cases and targeted regression checks.
- **Trade-offs** — Mocks can diverge from provider behavior. Coverage alone cannot establish correctness. Real database and queue tests require isolation and cleanup.
- **Consequences** — Plan isolated PostgreSQL and real pg-boss worker tests for transactions, concurrency and recovery. Use controlled model and plugin doubles for invalid output, denial and failure. Reserve real-provider compatibility and quality trials for authorized conditions. Preserve NF53 and independent native and manual testing.
- **Evidence** — [Vitest guide](https://vitest.dev/guide/) and [runner alternatives and Hono testing](TECH_STACK.md#research-d68).
- **Planned verification** — E51, untested. Verify runner compatibility, type checks, independent fixtures, Hono requests, database isolation, real queue execution and simulated provider failures. Include authorization, cancellation, schema and idempotency risks.
- **Revisit when** — Runner incompatibility, unstable isolation or missing high-risk coverage weakens regression evidence.

## D69 — Backend request lifecycle

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision.
- **Context** — Reading personal task history and executing a scheduled cross-application write have different latency, durability and authorization needs.
- **Requirements** — F07, F18, F23–F24, F29–F35, F55–F59, F66–F73, F77–F86, F88, F90, F92, F95–F97, NF12–NF17, NF20–NF22, NF35, NF58.
- **Alternatives** — Direct services alone (A) lack durable orchestration. Central command and query dispatch everywhere (B) adds complexity to bounded operations.
- **Choice and reason** — Use direct application services for simple bounded requests and a standardized pipeline for autonomous, long-running, scheduled, sensitive or multi-step actions (C). Both paths enforce identity, validation, ownership and policy.
- **Advantages** — An authorized history read can return directly while complex work gains durable acceptance, progress reporting and recovery.
- **Trade-offs** — The paths must share controls and agree on routing. Provider calls cannot participate in ordinary PostgreSQL transactions.
- **Consequences** — Route Hono requests through user and device checks, Zod and resource policy. For queued work, apply D60 and D64 before returning HTTP 202 with task and progress references. This confirms acceptance only. Keep remote calls outside transactions. Workers revalidate grants, approvals and cancellation, coordinate models and tools, reconcile outcomes, record history and notify authorized clients.
- **Evidence** — [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html) and [middleware, transactional enqueue and CQRS research](TECH_STACK.md#research-d69). See the [request paths](ARCHITECTURE.md).
- **Planned verification** — E52, untested. Compare a direct history read with an asynchronous Slack-to-Calendar workflow. Force an acceptance rollback, lose an external reply and revoke a grant. Trace dispatch, actual results, audit history, synchronized progress and notifications.
- **Revisit when** — Routing ambiguity, inconsistent authorization, lost acceptance or measured workload needs justify stronger separation.

## D70 — Introductory access and future subscriptions

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted business and scope decision.
- **Context** — Earlier commercial ideas in D14 were exploratory. The owner has clarified the purpose of the first 500 users and the intended path to revenue.
- **Requirements** — NF07–NF09 and NF65–NF67 retain their existing technical and cost targets. This decision adds no requirement, user limit or benchmark.
- **Alternatives** — Earlier brainstorming included freemium and marketplace monetization. Their terms were never adopted.
- **Choice and reason** — The owner intends to offer free introductory access to the first 500 users, gather feedback, improve satisfaction and later introduce subscriptions. There is no predetermined product-level user ceiling.
- **Advantages** — Early users can evaluate the product without an initial charge. Feedback and measured costs can inform future plans.
- **Trade-offs** — Free access may still incur infrastructure and provider costs. Pricing, free-access duration and whether introductory users receive lifetime free access remain undecided.
- **Consequences** — Keep the initial development and internal testing budgets at ₹0. Paid infrastructure may be adopted when needed and explicitly approved. Measure workload, availability and cost separately from cohort size. Preserve future subscription compatibility through usage and cost analysis only. No billing implementation, payment integration or reduced public scope is authorized.
- **Evidence** — Project owner's Step 08 business clarification, refining D14 and D20. It provides no evidence of demand, serving cost or supported capacity.
- **Planned verification** — No separate technical experiment. Review feedback, usage and cost evidence before defining commercial terms. Existing workload and telemetry checks cannot establish a free-hosting guarantee.
- **Revisit when** — Customer feedback, delivery costs or funding justify specific subscription terms, introductory entitlements or an infrastructure proposal.

## Step 09 — Database technology, architecture and management

The project owner formally approved all thirteen decisions D71–D83 and the Step 09 documentation. [E53–E72](TECH_STACK.md#step-09-experiments) are untested. The evidence links identify published capabilities, comparison sources and limitations. Compatibility, performance, costs and recovery behavior still require project evidence.

### How Step 09 refines earlier records

- **D23, D27–D29, D33, D38–D39.** PostgreSQL, SQLite and pgvector now have defined roles. Earlier comparisons of Supabase remain historical. The teacher excluded Supabase from the selected architecture. Preserve local-only restrictions and check permissions before processing or synchronizing data.
- **D55–D69.** Keep the TypeScript and Node.js modular monolith, Hono boundary, pg-boss queue interface, authorization, idempotency, cancellation and outcome verification rules. The database choices leave exact versions, physical schemas, deployment configuration and production capacity open.
- **D08, D11, D20–D21, D70.** Preserve the complete public vision, internal month, ₹0 development and internal testing budgets, unlimited assignment and bounded execution. No new requirements, billing work, infrastructure provisioning or implementation are authorized.

## D71 — Relational PostgreSQL with selective JSONB

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D60, D64 and D65 require trustworthy relationships among account and device ownership, tasks, permissions, execution history and external effects. Metadata formats vary by plugin and provider.
- **Requirements** — F01, F04, F15, F18, F20–F21, F25–F30, F32–F34, F41–F44, F66, F73, F78, F88, F90, F94, NF03, NF08, NF12–NF13, NF17, NF19, NF21, NF26, NF28, NF58.
- **Alternatives** — A fully relational design (A) would need frequent changes for variable metadata. A document database (B) would shift more cross-record consistency work into the application.
- **Choice and reason** — Keep PostgreSQL as the shared relational source of truth and use JSONB selectively (C). Keep ownership, references, uniqueness, frequently filtered values and reliable state transitions in constrained relational columns.
- **Advantages** — Transactions and foreign keys can protect linked records while accommodating different plugin configurations and validated provider or execution metadata.
- **Trade-offs** — Flexible structures still need versioning, validation and selective indexing. Hiding key relationships in JSONB weakens integrity checks.
- **Consequences** — Validate flexible values at trusted application boundaries under D57. Exclude plaintext secrets. Keep conversations, integration references and memories subject to the same ownership rules. Leave physical schemas open.
- **Future scaling** — Promote frequently queried or integrity-critical properties to relational columns. Consider separate data services only for demonstrated workload needs.
- **Evidence** — [PostgreSQL JSON types](https://www.postgresql.org/docs/current/datatype-json.html) and [constraint and JSONB research](TECH_STACK.md#research-d71).
- **Planned verification** — E53, untested. Exercise valid relationships, invalid references, duplicates, malformed metadata and rollback. Compare representative filters and index costs.
- **Revisit when** — Metadata evolution, measured query costs or consistency failures justify changing the relational boundary.

## D72 — Aiven PostgreSQL and local PostgreSQL

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D20 and D70 constrain development and internal testing to ₹0. D64 needs durable job storage for scheduling and workers. Database availability and worker availability are separate concerns.
- **Requirements** — F29, F56–F59, F62, F66–F72, F90, F94, NF07–NF09, NF11–NF16, NF18, NF56, NF62–NF67.
- **Alternatives** — Neon (B) remains an option for bursty or branching-heavy work. Frequent polling may reduce idle savings. Self-hosting (C) adds security, backup and availability duties. The teacher explicitly excluded Supabase.
- **Choice and reason** — Choose Aiven PostgreSQL (A) for managed hosting and local PostgreSQL for development, migrations and isolated tests. Evaluate the free plan for development to limit operational effort in the internal month.
- **Advantages** — Local work can continue without cloud access. Standard PostgreSQL connections, migrations and independent exports support portability.
- **Trade-offs** — Plan terms, idle behavior, extension privileges, connection limits and restore access can restrict background work. A free database plan cannot guarantee continuous execution or free operation of the whole agent.
- **Consequences** — Keep environments separate. Verify eligibility before any separately authorized setup. Never use extra accounts or services to evade limits. Use D79 for recovery and D82 for aggregate connections.
- **Future scaling** — Choose production resources from measured costs, load, storage and availability needs. The first 500 introductory users set no infrastructure threshold. Paid changes require explicit approval.
- **Evidence** — [Aiven free-plan documentation](https://aiven.io/docs/products/postgresql/concepts/pg-free-tier) and [dated Aiven and Neon comparisons](TECH_STACK.md#research-d72).
- **Planned verification** — E54 and E55, untested. Check available versions, account eligibility, TLS, extensions, pg-boss polling, usable connections, inactivity, backups and recovery. Compare local and hosted migrations and data portability.
- **Revisit when** — Measured demand, availability, recovery needs or commercial obligations exceed plan capabilities.

## D73 — SQLite with GRDB on macOS and Room on Android

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D23, D27 and D39 require durable offline state, private local data and selective synchronization. Cloud work may continue independently with sufficient authorized resources.
- **Requirements** — F03–F06, F28–F29, F42–F49, F55–F59, F73–F77, F88, F90–F91, F94, F97, NF04, NF12, NF16–NF19, NF22, NF27–NF29, NF48–NF49.
- **Alternatives** — SwiftData with Room (B) introduces a distinct object-persistence model on macOS. ObjectBox (C) would require separate licensing, compatibility and operational assessment.
- **Choice and reason** — Use SQLite through GRDB.swift on macOS and Room on Android (A). Share logical record meanings while allowing independent physical schemas. Local server development uses PostgreSQL.
- **Advantages** — Devices can retain permitted preferences, pending tasks, local memory, caches, settings, execution history and sync state without running database servers.
- **Trade-offs** — Two native libraries need separate migrations, encryption checks, conflict handling and restart tests.
- **Consequences** — Synchronize only authorized records through the backend. Never replicate raw SQLite files to PostgreSQL or distribute cloud database credentials to clients. Preserve local-only restrictions. Show unsynchronized state accurately. Queue work requiring unavailable resources.
- **Future scaling** — Measure device storage, battery and synchronization backlog before widening caches or local workloads.
- **Evidence** — [SQLite](https://www.sqlite.org/) and [GRDB, Room, SwiftData and ObjectBox research](TECH_STACK.md#research-d73).
- **Planned verification** — E56, untested. Test provisional macOS 14 on Intel and Apple Silicon where compatible and Android 12/API 31 on physical devices. Check restart, upgrades, protected storage, permission changes and reconnect conflicts.
- **Revisit when** — Platform support, secure storage integration, upgrade safety or device resource use proves inadequate.

## D74 — Drizzle ORM, Drizzle Kit and node-postgres

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D33 combines routine database abstractions and advanced SQL. D55–D60 and D64 need TypeScript access, transactional consistency and an independent queue interface.
- **Requirements** — F18, F28–F35, F41, F43, F66–F72, F77, F88, F90, F94, F97, NF08, NF12–NF14, NF17–NF18, NF21, NF28, NF56–NF58.
- **Alternatives** — Prisma ORM (A) offers an alternative general-purpose model and tooling. Kysely with node-postgres (C) gives explicit SQL control with more conventions to establish.
- **Choice and reason** — Use Drizzle ORM for typed application queries, Drizzle Kit for migration generation and application, and node-postgres (pg) for connections and pooling (B). Use parameterized SQL for specialized operations.
- **Advantages** — SQL-oriented access suits PostgreSQL transactions, ownership queries, JSONB, synchronization, task history and vector retrieval.
- **Trade-offs** — Type checking cannot validate untrusted runtime input, prove adapter compatibility or establish comparative performance.
- **Consequences** — Keep Hono, ORM and queue-specific types behind appropriate feature interfaces. Validate input, bind values and allowlist structural choices. Never execute model-generated SQL. Commit task, history and pg-boss enqueue in one transaction where supported. Otherwise commit the durable outbox entry alongside task and history under D60, then reconcile delivery.
- **Future scaling** — Measure critical paths before replacing individual queries or adapters. Keep domain and public API contracts independent of persistence types.
- **Evidence** — [Drizzle transactions](https://orm.drizzle.team/docs/transactions) and [driver, tooling, adapter and alternative research](TECH_STACK.md#research-d74).
- **Planned verification** — E57 and E58, untested. Compare stable releases across Node.js, TypeScript, local and hosted PostgreSQL. Check parameter binding, JSONB, pgvector, atomic scheduling, forced rollback, lost acknowledgments and duplicate delivery.
- **Revisit when** — Version conflicts, unsupported transaction boundaries or measured query limitations threaten correctness or maintainability.

## D75 — Reviewed, version-controlled migrations

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — Hosted PostgreSQL and both native databases must evolve while older clients and offline devices retain user data.
- **Requirements** — F05, F29, F47–F48, F59, F71, F77, F88, F90–F91, F94, F97, NF04, NF11–NF13, NF27, NF48–NF49, NF56–NF57, NF62–NF64.
- **Alternatives** — Automatic synchronization or direct push (A) risks unreviewed changes. Fully manual SQL (B) adds repetitive work for routine schema evolution.
- **Choice and reason** — Generate standard migrations with Drizzle Kit and review SQL alongside custom migrations (C). Version changes, execute explicitly and verify recovery. Use GRDB DatabaseMigrator and Room migrations independently.
- **Advantages** — Reviewed history supports repeatable upgrades with platform-specific control and backward-compatible synchronization.
- **Trade-offs** — Coordinating clients, managing locks and supporting repairs or temporarily overlapping schemas increase release effort.
- **Consequences** — Reserve direct pushes for disposable local work. Preserve applied history unless a documented repair is required. Reject destructive fallback for persistent data. Let pg-boss manage its own schema through supported mechanisms. Keep database, native, API and synchronization versions independent.
- **Future scaling** — For breaking changes, expand compatibly, migrate data and application behavior progressively, then remove obsolete structures only after client compatibility and integrity checks.
- **Evidence** — [Drizzle migrations](https://orm.drizzle.team/docs/migrations) and [PostgreSQL, GRDB and Room upgrade research](TECH_STACK.md#research-d75).
- **Planned verification** — E59, untested. Compare fresh and upgraded installations. Interrupt hosted and native upgrades, verify retained data, exercise recovery or forward repair, measure blocking and test older clients.
- **Revisit when** — Lock duration, incompatible clients, unavailable privileges or failed recovery threaten safe rollout.

## D76 — UUIDv7-first distributed identifiers

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — Native clients and the backend can create records independently before synchronization. D60 still needs separate operation identities and retry checks.
- **Requirements** — F01, F04–F05, F25–F26, F29–F30, F34, F36, F58–F59, F77, F88, F90, F94, F97, NF04, NF08, NF12–NF13, NF16–NF17, NF58.
- **Alternatives** — Auto-incrementing integers (A) need allocation coordination across writers. UUIDv4 alone (B) avoids a time component but gives up potential insertion locality.
- **Choice and reason** — Prefer UUIDv7 for distributed application records (C). Generate task, user, device, conversation, memory and workflow IDs with compatible application libraries where appropriate. Keep table-specific choices open and consider UUIDv4 where approximate creation time should remain private.
- **Advantages** — Clients can preserve identities across reconnects without waiting for a central sequence. Time locality may help some indexes.
- **Trade-offs** — Identifiers can disclose approximate creation time. Clock skew and simultaneous generation prevent reliance on exact global ordering.
- **Consequences** — Enforce uniqueness, preserve identifiers on sync and record explicit timestamps. Use separate secure authentication tokens. A record ID confers no authority and cannot deduplicate external effects alone.
- **Future scaling** — Evaluate insertion behavior with real workloads. Allow server sequences or opaque cursors for synchronization, provider references and appropriate internal or privacy-sensitive identifiers.
- **Evidence** — [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html) and [PostgreSQL UUID types and functions](TECH_STACK.md#research-d76).
- **Planned verification** — E60, untested. Compare Swift, Kotlin and TypeScript generation and serialization under disconnected operation, clock changes and collisions. Verify uniqueness enforcement and synchronization without remapping.
- **Revisit when** — Privacy needs, platform support or measured storage and ordering requirements favor another identifier for a specific role.

## D77 — Shared tenancy with PostgreSQL row-level security

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D34, D53 and D62 require personal account isolation and authorized workspace access, including background and device interactions.
- **Requirements** — F02, F04, F06, F18, F25–F29, F43–F49, F59, F71, F73–F84, F88–F91, F94, F97, NF17, NF20–NF24, NF26–NF28, NF54, NF58.
- **Alternatives** — Application filters alone (A) leave an omitted ownership condition unchecked. Per-user schemas or databases (B) multiply migrations and operational work.
- **Choice and reason** — Use a shared database with authenticated user and device checks, scoped data access and PostgreSQL row-level security (RLS) on relevant tenant-owned records (C). Honor workspace permissions within each account.
- **Advantages** — Database policies can catch missing ownership filters alongside the backend's authorization checks.
- **Trade-offs** — Table owners, superusers and roles with RLS bypass privileges require special handling. RLS cannot contain every privileged compromise or arbitrary SQL execution.
- **Consequences** — Separate restricted runtime roles from migration and administration. Prevent runtime policy bypass. Derive transaction-scoped context from trusted identity, deny missing or unauthorized context and prevent reuse across pooled requests. Apply ownership checks to jobs, sync and retrieval. Give models and untrusted plugins no direct database access.
- **Future scaling** — Consider dedicated infrastructure only for evidenced isolation, workload or commercial needs. No new enterprise workspace feature is approved.
- **Evidence** — [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) and [transaction context and Aiven role research](TECH_STACK.md#research-d77).
- **Planned verification** — E61 and E62, untested. Check Aiven privileges and denied cross-account reads, inserts, updates and deletes. Alternate tenants on reused connections after commit, rollback and errors, including workers and memory retrieval.
- **Revisit when** — Restricted roles cannot enforce separation or stronger isolation becomes necessary.

## D78 — Hybrid memory retrieval with PostgreSQL and pgvector

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D38 calls for relevant, authorized memories across applications and devices. A user may express the same preference in different words.
- **Requirements** — F05, F16, F23–F28, F42–F51, F57–F59, F78, F82, F91–F94, NF16–NF17, NF19, NF21–NF22, NF25–NF29, NF33, NF36, NF43–NF44, NF48–NF49, NF65–NF67.
- **Alternatives** — Full-text search alone (A) can miss related concepts. A dedicated vector database such as Qdrant (B) would introduce separate authorization, consistency, backup and hosting work.
- **Choice and reason** — Combine PostgreSQL structured filters, full-text search and pgvector similarity with adaptive local SQLite retrieval (C). Use supported local full-text search and optional semantic retrieval where device resources allow.
- **Advantages** — Cloud retrieval can apply ownership and source filters in the same database. Separate retrieval interfaces allow multiple local capabilities.
- **Trade-offs** — Embeddings consume storage, computation and potentially paid API access. Similarity may be misleading. Approximate search can lose relevant results after tenant filtering.
- **Consequences** — Embed only selected permitted content. Prefer suitable free local methods during development. Preserve model, version and source provenance. Never compare incompatible embeddings without a compatibility policy. Apply account, workspace, source, relevance, recency, correction and deletion checks. Treat matches as untrusted data and embeddings as sensitive. Keep local-only derivatives local.
- **Future scaling** — Start with exact vector search on suitable small datasets. Evaluate HNSW or IVFFlat against tenant-filtered recall, latency and memory costs before considering another service.
- **Evidence** — [pgvector](https://github.com/pgvector/pgvector) and [Aiven, PostgreSQL, SQLite and Qdrant research](TECH_STACK.md#research-d78).
- **Planned verification** — E63 and E64, untested. Verify hosted extension version, Drizzle and SQL support, ranking quality, tenant isolation, stale content exclusion and index cost. Compare offline keyword and semantic search, resource use and embedding costs. Models, dimensions and local vector libraries remain open.
- **Revisit when** — Measured retrieval quality, privacy, latency or independent scaling needs justify a different approach.

## D79 — Hybrid backups and privacy-aware recovery

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — Recovery must preserve current authority, deletion decisions and verified effects under D60, D65 and D81. Synchronization can propagate deletion and cannot substitute for historical backups.
- **Requirements** — F06, F16, F18, F29–F35, F47–F49, F59, F71–F72, F80–F83, F88–F91, F94, F97, NF11–NF13, NF17–NF20, NF22, NF27–NF28, NF35, NF58, NF60, NF62–NF64.
- **Alternatives** — Provider backups alone (A) depend on plan-specific recovery access. Fully self-managed backups (B) add scheduling, security and availability obligations.
- **Choice and reason** — Combine available Aiven-managed backups with independent encrypted PostgreSQL logical exports and authorized, consistent SQLite backups (C). Use pg_dump and pg_restore for compatible formats.
- **Advantages** — Independent recovery options improve portability and preserve local control over private records.
- **Trade-offs** — Plan restrictions may limit retention, forking, restoration or point-in-time recovery. Logical exports alone may be insufficient at production scale.
- **Consequences** — Account for roles, extensions, configuration, schema migrations and key access. Keep private backups out of Git. Never upload local-only data silently. Before resuming work, restore deletion decisions, revalidate credentials and permissions, reconcile external outcomes and hold uncertainty for review. Never automatically replay irreversible effects.
- **Future scaling** — NF62 retains an RPO of at most one hour for essential persistent data. NF63 allows at most four hours to restore core cloud services. NF64 requires successful essential restores at least every three months. A proposed 24-hour internal RPO cannot satisfy NF62 for essential data. Other stage-specific targets require review, funding and recovery trials. NF12 still covers ordinary recoverable interruptions.
- **Evidence** — [PostgreSQL exports](https://www.postgresql.org/docs/current/app-pgdump.html) and [Aiven, PostgreSQL restore and SQLite backup research](TECH_STACK.md#research-d79).
- **Planned verification** — E65 and E66, untested. Check actual plan options, encrypted restore, dependencies and integrity in isolated environments. Measure loss and recovery time. Verify deletion preservation, interrupted task reconciliation and no duplicate effects.
- **Revisit when** — Recovery exercises expose data loss, inaccessible dependencies or unacceptable delays.

## D80 — Risk-based encryption and privacy controls

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D23, D35 and F94 require privacy controls that still permit cloud execution when access is authorized and a laptop is unavailable.
- **Requirements** — F02, F04, F06, F15–F19, F28, F42–F44, F56–F60, F78–F82, F91–F94, NF15–NF20, NF22–NF25, NF28, NF30, NF48–NF49, NF60, NF62–NF64.
- **Alternatives** — Infrastructure encryption alone (A) leaves application-level risks. Universal end-to-end encryption (B) restricts unattended cloud processing of protected content.
- **Choice and reason** — Layer certificate-verified TLS, provider encryption at rest, backend authorization and RLS with application protection for sensitive fields and credentials (C). Use Apple Keychain and Android Keystore for native key protection, protect SQLite storage and encrypt backups.
- **Advantages** — Users can restrict sensitive content to local or end-to-end encrypted use while separately authorizing eligible cloud work.
- **Trade-offs** — Key loss, device differences and recovery requirements complicate access. Hardware protection varies. Encryption at rest does not confer end-to-end confidentiality.
- **Consequences** — Protect keys separately from their data. Use established cryptography, protect logs and embeddings, deny unrestricted model credentials and prevent silent cloud transfers. Keep cloud processing of end-to-end encrypted content blocked unless an explicitly authorized design permits the required access. SQLCipher remains a candidate. Privacy modes and defaults remain proposals.
- **Future scaling** — Plan rotation, revocation, recovery and secure migration across devices and providers before expanding supported configurations.
- **Evidence** — [Android Keystore](https://developer.android.com/privacy-and-security/keystore) and [Aiven, Apple Keychain and SQLCipher research](TECH_STACK.md#research-d80).
- **Planned verification** — E67 and E68, untested. Review SQLCipher licensing, community and commercial distribution terms, GRDB and Room compatibility. Test TLS rejection, native key access, encryption, rotation, loss recovery, revocation and unauthorized cloud denial.
- **Revisit when** — Platform protections, licensing, recovery needs or the threat model change.

## D81 — Data-specific memory lifecycle and user control

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D38 and D39 limit learning to authorized connected applications, assigned tasks and prior interactions. Old context can become wrong or lose its source permission.
- **Requirements** — F05–F06, F15–F16, F28, F42–F54, F58–F59, F63, F77, F82, F88–F91, F94, F97, NF04, NF16–NF17, NF19, NF22, NF25–NF30, NF58, NF60, NF62–NF64.
- **Alternatives** — Indefinite retention (A) increases privacy and storage exposure. One fixed expiry period (B) can discard useful preferences while over-retaining temporary material.
- **Choice and reason** — Manage memory by purpose, relevance, permission and user controls (C). Preserve useful authorized memories and expire unnecessary context. Users can inspect, correct, export where permitted, delete or disable memory.
- **Advantages** — Preferences and current projects can remain useful without retaining every input, voice recording or automation screenshot.
- **Trade-offs** — Derived copies, offline devices and historical backups complicate deletion. Exact retention periods, tombstone lifetime and stale-client rules remain open.
- **Consequences** — Invalidate obsolete preferences. Separate logical exclusion, physical erasure and backup expiry. Apply corrections and deletions to active records, embeddings, indexes, caches, summaries, synced copies and recovery. Use minimal deletion markers where needed. Revoke disconnected credentials where supported and apply retention policy. NF27 retains exclusion from active retrieval within 60 seconds of confirmation. Report unconfirmed devices separately.
- **Future scaling** — Evaluate pg-boss for cleanup only when policy and scale warrant it. Keep offline confirmation rules and D60 evidence retention after deletion unresolved.
- **Evidence** — [SQLite storage pragmas](https://www.sqlite.org/pragma.html) and [PostgreSQL maintenance and backup research](TECH_STACK.md#research-d81).
- **Planned verification** — E69 and E70, untested. Exercise correction, expiry, opt-out, source revocation and derived-copy deletion. Reconnect stale devices and restore backups. Check that deleted records stay excluded and status reports match actual progress.
- **Revisit when** — Deletion evidence, stale-client behavior or measured privacy and storage risks require policy changes.

## D82 — Adaptive connection pooling across workloads

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D61 and D64 combine interactive requests, scheduling and persistent workers. Each process can consume part of the same finite connection budget.
- **Requirements** — F29, F32–F41, F56, F62, F66, F71–F75, F90, F95, NF01–NF05, NF07–NF09, NF11–NF15, NF17, NF28, NF65–NF67.
- **Alternatives** — Independent application pools alone (A) risk aggregate exhaustion. Immediate dedicated PgBouncer deployment (B) adds infrastructure, cost and compatibility work.
- **Choice and reason** — Bound node-postgres pools and pg-boss connections together across all API and worker instances (C). Adapt limits and priority to actual demand, with backpressure and capacity reserved for maintenance.
- **Advantages** — Brief database operations can serve many tasks without permanently dedicating a connection to each one.
- **Trade-offs** — Small pools increase waits. Excessive concurrency can saturate PostgreSQL. Connection reuse risks leaking tenant context.
- **Consequences** — Monitor waits and release every client after success or failure. Keep each atomic transaction on one connection. End transactions and release clients before waiting for models, providers, audio, devices or approvals. The 5 API, 4 background, 2 maintenance and 9 headroom example is illustrative only. Actual usable connections and reservations remain unknown.
- **Future scaling** — Evaluate PgBouncer only after measuring contention, instance counts, saturation and query latency. Check managed-plan eligibility, self-hosting effort, cost, RLS context, queue transactions and session features.
- **Evidence** — [node-postgres pool sizing](https://node-postgres.com/guides/pool-sizing) and [Aiven, pg-boss and PgBouncer research](TECH_STACK.md#research-d82).
- **Planned verification** — E71, untested. Sum limits across instances, measure usable connections and saturate pools. Exercise error cleanup, tenant changes, queue atomicity, fairness and interactive responsiveness.
- **Revisit when** — Persistent connection waits or changing service topology justify retuning limits or testing an external pooler.

## D83 — Workload-driven indexing and progressive scaling

- **Date and owner** — 2026-12-27, project owner. **Status** — accepted architecture/design decision. Implementation pending.
- **Context** — D61, D67 and D70 call for evidence about task progress, memory retrieval, synchronization, resource pressure and cost independently of introductory enrollment.
- **Requirements** — F28–F29, F36–F41, F42–F49, F71, F73–F77, F88–F90, F94, NF01–NF05, NF07–NF09, NF11–NF12, NF17, NF26–NF28, NF36, NF60, NF65–NF67.
- **Alternatives** — Reactive indexing alone (A) can overlook predictable access paths. Extensive up-front indexing and infrastructure (B) increase storage, writes and maintenance before benefits are known.
- **Choice and reason** — Use essential constraint and query indexes, then optimize from representative evidence (C). Identify critical queries, measure a baseline, inspect plans, make a targeted change and repeat measurements before scaling.
- **Advantages** — Measured comparisons can expose unnecessary write overhead, slow ownership filters or poor retrieval quality.
- **Trade-offs** — Results vary with data distribution, tenant policies and concurrency. Diagnostics can expose sensitive values. EXPLAIN ANALYZE executes the statement.
- **Consequences** — Review plans safely with EXPLAIN. Limit execution analysis to controlled data and never run destructive investigations on real user records. Check pg_stat_statements availability and privileges. Keep raw parameters and personal content out of diagnostics. Final indexes, column order and benchmark thresholds remain open.
- **Future scaling** — Start with local PostgreSQL and the eligible Aiven development plan. Monitor release workloads before adding capacity. Evaluate targeted indexes, partitioning, caches, replicas, specialist retrieval, high availability or dedicated tenancy only when demand and approved budgets justify them. User count alone never triggers migration.
- **Evidence** — [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html) and [index, statistics and vector research](TECH_STACK.md#research-d83).
- **Planned verification** — E72, untested. Compare RLS-aware plans and read/write performance under representative concurrency. Record p95 query latency, pool waits, CPU, memory, locks, growth, index storage, sync backlog, retrieval recall and latency.
- **Revisit when** — Measurements reveal material contention, poor recall or unmet reliability, performance or cost targets.

## Step 10 — Justify additional tools

The project owner formally approved all twelve architectural decisions D84–D95 and the Step 10 documentation. The dates record when the choices entered this log. Implementation and all [Step 10 experiments](TECH_STACK.md#step-10-experiments) remain pending. The [official evidence](TECH_STACK.md#step-10-official-evidence) describes published capabilities and limitations.

### How Step 10 refines earlier records

- D85, D93 and D94 give concrete directions to the communication, notification and audio transports left open in D31, D43 and D49. Keep the existing native networking clients, permission model, task authority and recovery semantics.
- D84, D86, D87 and D89 extend D28, D59–D65 and D71–D83 with cache, delivery, retrieval and worker boundaries. The PostgreSQL, SQLite and pg-boss selections, D65 task state model, and NF62–NF64 recovery requirements continue to apply.
- D88, D90–D92 and D95 refine deployment tooling, native state, API design, orchestration and testing. No new requirement, change to the two unapproved requirement clarifications, month-one scope expansion, provider provisioning or package installation follows from the documentation update. D20 and D70 govern the budget, and 500 users remain the commercial introductory cohort.

## D84 — Progressive workload-driven caching

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — Frequent dashboard and memory reads can repeat expensive work. D39, D62, D73, D77, D81 and D83 define synchronization, authority, device persistence, deletion and indexing bounds.
- **Requirements** — F16, F28, F43, F47–F48, F73–F77, F82, F94, NF03–NF04, NF17, NF22, NF27–NF28, NF67.
- **Alternatives** — A distributed cache from day one (A) shares repeated work across instances but adds infrastructure, security, consistency and recurring costs. PostgreSQL and device storage alone (B) simplify operation but can repeat expensive computations.
- **Choice and reason** — Start with efficient PostgreSQL queries, workload-driven indexes and existing SQLite storage and synchronization. Use bounded in-process caches with expiration and explicit invalidation only where justified (C).
- **Advantages** — Measure gains against a simple uncached baseline. Keep source-backed reads available if optional caching is disabled.
- **Trade-offs** — Process-local copies can diverge across instances and use memory. Expiration alone can leave revoked or deleted data exposed. A shared cache adds a secured service, operating costs and lifecycle work.
- **Consequences** — Scope entries to tenant and relevant user, workspace and policy context. Revalidate access and authoritative task state. Remove or bypass superseded entries after deletion, correction or revocation. Bound memory and retries, degrade to authorized source reads on cache failure, and deny protected reads when authority cannot be established. Apply existing privacy and retention controls to cached data.
- **Future scaling** — Defer Redis and Valkey. Compare them only if multiple processes need shared state and measured benefits justify security, maintenance and cost within separately approved resources.
- **Evidence** — [Redis client-side caching](https://redis.io/docs/latest/develop/clients/client-side-caching/), [Redis invalidation reference](https://redis.io/docs/latest/develop/reference/client-side-caching/) and [Valkey introduction](https://valkey.io/topics/introduction/). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E73, pending. Compare uncached and bounded-cache runs. Check correctness, latency, resource use, invalidation, failure fallback, isolation and access revocation.
- **Revisit when** — Repeated operations, sustained database load or cross-instance coordination become measurable problems after query and index improvements.

## D85 — Hybrid real-time communication

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D31 and D49 leave active channels open. Users need interactive commands, live task updates, incremental model responses and reliable recovery after losing connectivity.
- **Requirements** — F05, F07, F29, F33–F35, F74–F77, F80, F82, F90, F97, NF01, NF04, NF09, NF12–NF13, NF17–NF18, NF22, NF35.
- **Alternatives** — REST with polling (A) is straightforward but adds load and delay for frequent updates. WebSockets for most operations (B) improve interactivity but make ordinary reads depend unnecessarily on persistent connections.
- **Choice and reason** — Use versioned REST for ordinary operations and recovery, WebSockets for active commands and task updates, and workload-specific streaming for incremental model responses (C). Consider Server-Sent Events only where one-way delivery shows a benefit. Retain Node.js, TypeScript, Hono, URLSession and Ktor with OkHttp.
- **Advantages** — Keep normal requests simple and provide a responsive active experience with a recoverable path after gaps.
- **Trade-offs** — Connections need lifecycle, authentication, queue and flow-control work. Proxies, runtime limits, battery use, network conditions and aggregate connection cost need measurement.
- **Consequences** — The Node.js integration in `@hono/node-server` with `ws`, `URLSessionWebSocketTask` and Ktor WebSockets with OkHttp are compatibility candidates. Hono documents `@hono/node-ws` as deprecated. Authenticate handshakes and authorize each scoped command or subscription. Validate messages, bound buffers, handle expired sessions and deduplicate uncertain delivery under D60. Recover using authorized REST synchronization against D65's persistent task state and execution history. WebSockets hold no durable task authority.
- **Future scaling** — Measure reconnect storms, connection limits and fan-out before introducing shared real-time infrastructure. Keep D63 API contracts and D94's voice transport choices distinct.
- **Evidence** — [Hono Node.js and WebSocket integration](https://hono.dev/docs/getting-started/nodejs), [Apple WebSocket tasks](https://developer.apple.com/documentation/foundation/urlsessionwebsockettask), [Ktor WebSockets](https://ktor.io/docs/client-websockets.html) and [RFC 6455](https://datatracker.ietf.org/doc/rfc6455/). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E74, pending. Exercise the authenticated WebSocket lifecycle across clients, including expired grants, lost and duplicate messages, bounded buffering and REST reconciliation.
- **Revisit when** — Measured delays, missed events, contention or resource costs justify another channel or different connection placement.

## D86 — Progressive event-driven architecture

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D58, D60, D64 and D65 already govern retries, durable jobs and task state. Modules also need to react reliably to selected committed business changes.
- **Requirements** — F29, F32–F35, F38, F68, F71–F72, F77, F88, F90, NF08–NF09, NF12–NF14, NF17, NF35, NF58–NF59.
- **Alternatives** — Kafka at the start (A) offers retained streams, replay and independent consumers at higher operating cost. Synchronous calls alone (B) are easy to trace but couple independent or recoverable work to the initiating request.
- **Choice and reason** — Keep direct calls for bounded synchronous work. Use typed internal domain events, PostgreSQL, pg-boss and persistent execution history. Use a transactional outbox where publication must survive a crash, with idempotent consumers and existing failure policies (C).
- **Advantages** — Reuses the selected data and queue infrastructure while preserving a reliable handoff for work that needs it.
- **Trade-offs** — Outbox delivery can lag or repeat. Consumer identity, schema compatibility, retention and workload-specific ordering require upkeep. PostgreSQL demand must stay within D82.
- **Consequences** — A domain event describes a committed fact, a pg-boss job schedules work and an audit record supplies evidence. Keep D65's existing task state machine. Preserve proposed boundaries between these records and minimize event payloads. Recheck authorization on consumption. Reconcile uncertain external effects before retrying. Support duplicate delivery and order only where needed. Published events do not guarantee exactly-once external effects.
- **Future scaling** — Defer Kafka until independent services need sustained high-volume streams, replay or multiple independently managed consumers. Preserve authorization, deletion, contracts and recovery on any later transport change.
- **Evidence** — [Apache Kafka introduction](https://kafka.apache.org/intro/) and [pg-boss project](https://github.com/timgit/pg-boss). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E75, pending. Extend E43, E47 and E58 with crashes after domain commit and before or after event publication and consumer acknowledgment. Verify committed-only delivery, durable recovery, duplicate handling and no unsafe external repeat.
- **Revisit when** — Measured publication delays, isolation needs or replay and consumer requirements exceed the PostgreSQL design.

## D87 — Progressive hybrid search

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D38, D39, D77–D78, D81 and D83 define authorized memory, data placement, deletion and query tuning. Retrieval also needs to cover authorized connected applications and offline device data.
- **Requirements** — F16, F23–F24, F28, F42–F49, F75, F82, F91, F94, NF17, NF22, NF26–NF29, NF33, NF67.
- **Alternatives** — Elasticsearch or OpenSearch initially (A) offers specialized search but adds another copy of derived data and another service to secure, synchronize and operate. Basic PostgreSQL queries alone (B) minimize infrastructure while limiting advanced retrieval.
- **Choice and reason** — Extend the Step 09 PostgreSQL full-text and pgvector selection with authorized application search, adaptive local retrieval and permission-aware filters (C). Combine keyword and semantic results where useful, subject to provenance and data placement.
- **Advantages** — Existing stores and connector APIs can answer many queries while scoped hybrid retrieval can improve relevance over one mode alone.
- **Trade-offs** — Embedding quality and cost, ranking, duplicates, source availability and update delays can limit the results. Stable agreement across offline and connected views needs testing.
- **Consequences** — Index only authorized data. Enforce access rules on results, previews and counts where applicable. Keep local-only content and derivatives on the device. Respect revocation, corrections, retention and deletion. Report unavailable sources. Any future dedicated search index is derived data and must be rebuildable from authorized sources.
- **Future scaling** — Defer Elasticsearch and OpenSearch. Evaluate them only if approved latency targets, measured relevance, PostgreSQL contention or independent indexing needs justify their cost.
- **Evidence** — [PostgreSQL text search](https://www.postgresql.org/docs/current/textsearch-intro.html), [pgvector](https://github.com/pgvector/pgvector), [Elasticsearch search](https://www.elastic.co/docs/solutions/search) and [OpenSearch hybrid search](https://docs.opensearch.org/latest/search-plugins/hybrid-search/). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E76, pending. Reuse E63 and E69 baselines. Merge results from authorized application search, PostgreSQL and adaptive on-device retrieval, including reconnect, and measure relevance, provenance, latency and revoked-source or deleted-record exclusion across the complete user path.
- **Revisit when** — Representative evidence shows persistent search shortcomings that database or connector improvements cannot address within approved limits.

## D88 — Selective containerization

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D25–D29, D42 and D72–D75 require native delivery, compatible hardware and reproducible development environments. Native macOS and Android builds follow their existing toolchains.
- **Requirements** — F04, F57, F62, F90, F94, NF12, NF18–NF19, NF48–NF49, NF56, NF62–NF64, NF67.
- **Alternatives** — Containers everywhere (A) can standardize some environments but add overhead and are inappropriate for end-user native installation. No containers (B) avoids runtime setup but can make integration fixtures harder to reproduce.
- **Choice and reason** — Evaluate Docker-compatible containers selectively for local backend and PostgreSQL infrastructure, integration tests, workers and justified cloud components (C). Docker Compose is a candidate for coordinated local environments. Preserve native installation and keep Kubernetes outside the initial design.
- **Advantages** — Reproducible backend dependencies and isolated fixtures can simplify setup and recovery tests. Developers can fall back to the approved native and local PostgreSQL paths.
- **Trade-offs** — Image maintenance, machine resources, architecture support, runtime licensing and deployment costs are separate concerns. Emulation alone does not establish native Intel or Apple Silicon compatibility.
- **Consequences** — Verify Docker Desktop terms separately from open-source tooling and verify native dependency architectures on both Mac classes. Keep credentials outside images, use persistent volumes and preserve D79 backups and restoration. No exact runtime, deployment configuration or container requirement for users is selected.
- **Future scaling** — Adopt separate worker or cloud packaging only if reproducibility, upgrade safety and runtime cost justify it. Defer orchestrator selection.
- **Evidence** — [Docker Compose](https://docs.docker.com/compose/) and [Docker Desktop licensing](https://docs.docker.com/subscription-billing/desktop-license/). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E77, pending. Compare setup, restart, persistence, architecture compatibility and resource use across native and candidate containerized development or worker environments.
- **Revisit when** — Runtime or licensing changes, reproducibility gains or costs change the preferred development and worker setup.

## D89 — Modular monolith with selective worker deployment

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D28, D32, D42, D59 and D61–D69 already define feature ownership, bounded execution and worker interfaces. The project needs responsive requests and resilient long-running work within one developer's budget.
- **Requirements** — F29–F41, F56–F59, F62, F66–F72, F90, NF01, NF05, NF09, NF12–NF15, NF17, NF53–NF57, NF67.
- **Alternatives** — Initial microservices (A) allow separate deployment and scaling with network, reliability and operations costs. An undifferentiated monolith (B) simplifies deployment but blurs dependencies and domain rules.
- **Choice and reason** — Retain the feature-based modular monolith and allow independently running worker processes where isolation or scaling warrants them (C). Keep queue and persistence interfaces, shared rules and ordinary in-process module calls.
- **Advantages** — Isolate relevant workloads without introducing distributed transactions or additional databases per module. Measured worker deployment changes can precede costly service extraction.
- **Trade-offs** — Separate processes still consume capacity and need supervision, authorization and compatible contracts. Shared dependencies can remain common failure points. Worker placement and cost are unverified.
- **Consequences** — Preserve ownership for account and devices, authentication and permission, orchestration, execution, plugins, models, memory, synchronization, voice, notifications and observability. These are conceptual responsibilities. Keep internal ownership and least privilege across worker boundaries. Require safe handling of partial effects, backpressure and recovery while workers are unavailable.
- **Future scaling** — Extract a service only when workload evidence supports independent scaling, deployment, ownership or failure isolation and the added network and consistency work is justified.
- **Evidence** — [Web-Queue-Worker architecture style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/web-queue-worker), [Hono Node.js integration](https://hono.dev/docs/getting-started/nodejs) and [pg-boss project](https://github.com/timgit/pg-boss). The pattern evidence does not select Azure. See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E78, pending. Extend E11 and E47 with independently starting, terminating and replacing worker process groups while the API and unrelated workers continue. Verify accepted work remains recoverable and foreground load remains isolated.
- **Revisit when** — A particular feature has persistent deployment coupling, scaling, ownership or failure isolation needs that separate workers cannot meet.

## D90 — Hybrid native state management

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D39, D48, D53, D65 and D73 govern ownership, native features, task status and storage. Users need a consistent view across interfaces and reconnects.
- **Requirements** — F05–F06, F28, F33, F55, F58–F59, F74–F77, F82, F90, F94, F97, NF04, NF12–NF13, NF16–NF17, NF22, NF35, NF48–NF49.
- **Alternatives** — A centralized Redux-style store (A) standardizes updates but adds global abstractions and coupling. Independently owned screen state (B) is simple locally but can duplicate work or show inconsistent task views.
- **Choice and reason** — Keep feature-based MVVM and unidirectional data flow. Use SwiftUI with native Observation and Android ViewModels with StateFlow. Share repositories within each native app and scope state to features or the app as appropriate (C).
- **Advantages** — Native lifecycles and shared repositories can keep feature views consistent while preserving platform-specific state handling.
- **Trade-offs** — Offline writes, background eviction, reconnect and conflicting versions require explicit reconciliation. Two native implementations need platform-specific compatibility and maintenance.
- **Consequences** — Give temporary UI state, voice-session state, cache, persistent device data, authoritative backend state and pending sync distinct roles. No shared Swift/Kotlin source or Redux dependency is required. UI state never grants authority or proves task completion. Record authorized pending changes, surface stale or conflicting status, and reconcile by data class and current grant.
- **Future scaling** — Add shared app-scoped state only for demonstrated cross-feature needs. Keep repositories adaptable to platform evolution while preserving existing authority rules.
- **Evidence** — [Apple Observation](https://developer.apple.com/documentation/Observation) and [Android architecture recommendations](https://developer.android.com/topic/architecture/recommendations). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E79, pending. Extend E22 and E56 with cross-surface lifecycle changes, recreation, pending offline changes, conflict display and reconnect against authoritative state.
- **Revisit when** — Inconsistent views, duplicated work or measured lifecycle and performance issues persist under feature-scoped state.

## D91 — REST-first API architecture

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D49, D56–D57, D62–D63, D69 and D85 already define the clients, Hono contracts, policy and live channels. Joined dashboard or workspace views may incur several calls.
- **Requirements** — F04–F05, F28, F73–F77, F82, F97, NF03–NF04, NF17–NF18, NF22, NF48–NF49, NF67.
- **Alternatives** — Exclusive REST (A) is familiar and cache-friendly but can over-fetch or require extra calls for variable shapes. GraphQL-first (B) gives client field selection but increases schema, resolver, policy and cost controls.
- **Choice and reason** — Keep REST first, with major versions in the URI, Zod validation, OpenAPI contracts, Hono routing, compatible evolution and focused aggregate endpoints as evidence warrants (C). D85 live and specialized streaming channels remain available.
- **Advantages** — Reuses established contracts and authorization while addressing specific read journeys through bounded endpoints.
- **Trade-offs** — More focused endpoints need contract and compatibility upkeep. A future GraphQL facade adds query limits, field-level authorization and schema maintenance.
- **Consequences** — Defer GraphQL. If considered, make it call the same authorized domain services and verify tenant isolation, schema evolution, field policy, query depth and cost, rate limiting, N+1 behavior and protected field exposure. No new endpoint definitions are approved here.
- **Future scaling** — Measure ordinary REST and focused aggregate reads before considering GraphQL for a specific read-heavy journey. Retain stable REST clients and shared policy.
- **Evidence** — [GraphQL queries](https://graphql.org/learn/queries/) and the [existing API contract research](TECH_STACK.md#research-d57). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E80, pending. Compare ordinary and aggregate REST for bounded read journeys. Record payload size, round trips, authorization and response time before proposing new infrastructure.
- **Revisit when** — Measured under-fetching, over-fetching or round-trip costs remain substantial after tuning existing routes.

## D92 — Hybrid custom AI orchestration

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D18–D24, D34–D37, D60–D66 and D69 require coordinated permitted work across tools, models, devices and retries. Candidate orchestration libraries can overlap the accepted state and queue paths.
- **Requirements** — F12, F17–F18, F23–F24, F28–F41, F55–F60, F78–F84, F90, F92–F96, NF12–NF14, NF17, NF20–NF24, NF31–NF35, NF50, NF65–NF67.
- **Alternatives** — A framework-owned runtime (A) can speed up workflow authoring but can duplicate lifecycle, state and security. Implementing all protocol and provider adapters directly (B) maximizes control while adding avoidable maintenance.
- **Choice and reason** — Own intent, planning, model routing, risk-based autonomy, policy, device routing, tool selection, task execution and state, cancellation, recovery and permitted memory retrieval. Evaluate libraries for interoperable model and tool adapters, and narrowly bounded workflows (C).
- **Advantages** — The project's durable execution model remains interoperable with replaceable provider and MCP adapters.
- **Trade-offs** — Adapter capability gaps, SDK stability, version drift, provider billing and streaming and cancellation semantics need independent checks. Framework checkpoints can leak private state or introduce competing authority.
- **Consequences** — Vercel AI SDK and compatible official MCP SDKs are candidates. LangGraph remains optional for bounded complex workflows if justified. Keep PostgreSQL authoritative for task state and use pg-boss for durable jobs. Avoid duplicate schedulers, state stores and recovery mechanisms. Treat generated plans and external content as untrusted and enforce permissions in trusted code. Preserve platform-provided initial access where eligible, optional BYOK, and model selection based on capability, privacy, latency, hardware and cost. No provider or hosted inference is selected here.
- **Future scaling** — Replace individual adapters without moving the task authority boundary. Reconsider optional workflow tooling only when repeatable evidence justifies its maintenance and privacy costs.
- **Evidence** — [Vercel AI SDK](https://ai-sdk.dev/docs/introduction), [MCP TypeScript SDK](https://ts.sdk.modelcontextprotocol.io/) and [LangGraph JavaScript checkpointers](https://docs.langchain.com/oss/javascript/langgraph/checkpointers). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E81, pending. Compare candidate adapters with mocked models and tools for portability, streaming, interruption, permission enforcement and recovery. Check stable MCP SDK compatibility before implementation.
- **Revisit when** — Provider portability, workflow complexity, recovery evidence or resource costs show a need that the existing execution model and narrow adapters cannot meet.

## D93 — Hybrid adaptive notification architecture

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D25, D31, D34, D45, D49, D65 and D69 leave delivery channels open. Users need progress, outcomes and approval requests while platforms and connectivity can limit background delivery.
- **Requirements** — F06, F74–F77, F80–F82, F85–F88, F90, NF04, NF17–NF20, NF22, NF35, NF43, NF48–NF49, NF67.
- **Alternatives** — WebSockets and polling alone (A) are straightforward but suspended apps cannot depend on them. Push-first (B) improves background reach while delivery uncertainty makes it unsuitable as the authoritative task channel.
- **Choice and reason** — Use D85 WebSockets for active updates, Firebase Cloud Messaging (FCM) for eligible Android devices, native macOS local notifications and durable event and approval-request history. Recover through authorized REST synchronization (C). Defer remote macOS push with APNs until account and signing requirements are verified.
- **Advantages** — Each channel fits the device state, and persisted authorized state can recover from disabled permission, provider outage or lost messages.
- **Trade-offs** — Push may be delayed, duplicated or unavailable. Token lifecycles, compatibility, provider quotas and notification preferences take upkeep. Firebase lists FCM as a no-cost product. Associated infrastructure and other Firebase products can have separate costs.
- **Consequences** — FCM is selected only for Android notification delivery. Retain the existing backend, database and authentication. Use privacy-preserving signals with no sensitive personal content and retrieve protected details through an authenticated path. Scope registrations, honor preferences and revocation, deduplicate and recover on reconnect. Delivery does not authorize or establish execution, guarantee immediate alerts or make asleep and powered-off devices available for arbitrary work.
- **Future scaling** — Validate account, entitlement, distribution, signing and cost before considering APNs. Keep notification-channel failures isolated from durable history and approvals.
- **Evidence** — [Firebase pricing](https://firebase.google.com/pricing), [FCM Android setup](https://firebase.google.com/docs/cloud-messaging/android/get-started), [Android foreground-service restrictions](https://developer.android.com/develop/background-work/services/fgs/restrictions-bg-start), [Apple local notifications](https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app) and [macOS capabilities](https://developer.apple.com/help/account/reference/supported-capabilities-macos). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E82, pending. Verify compatible and unavailable Android push, macOS local notifications, preference and permission changes, delayed or duplicate signals, payload privacy and REST recovery.
- **Revisit when** — Measured user-visible delivery or recovery gaps justify an additional channel with compatible devices and approved costs.

## D94 — Hybrid adaptive real-time voice architecture

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D09, D18–D19, D29, D43, D49, D61 and D66 require adaptive voice and safe interruptions. They leave native audio and remote media transport open. D85 provides the interactive control direction.
- **Requirements** — F08–F12, F33–F35, F55–F60, F80–F83, F92–F96, NF02, NF06, NF18, NF20, NF25, NF30, NF34–NF35, NF43–NF49, NF65–NF67.
- **Alternatives** — WebSocket audio only (A) fits the selected backend but needs application buffering, flow control and handling of poor networks. WebRTC-first (B) offers dedicated media transport at greater signaling, relay and native integration expense.
- **Choice and reason** — Use AVAudioEngine on macOS and AudioRecord for Android capture. Use compatible local processing where available and WebSocket-first remote audio, with selective WebRTC where providers require it or evidence justifies it (C). Use D85 WebSocket control channels and authorized REST recovery for sessions and tasks.
- **Advantages** — Reuses the planned channel and native APIs while supporting hardware-adaptive speech and later transport comparison.
- **Trade-offs** — Real-time speech needs resource, latency and privacy testing across device classes, bandwidth and packet-loss conditions. WebRTC may add relay and maintenance costs. Exact models, codecs, wake-word libraries and speech and WebRTC SDKs remain unselected.
- **Consequences** — Support streaming recognition, partial transcripts, incremental intent, voice activity detection, wake activation, full-duplex turns and interruptions as platform capability and permission allow. Do safe authorized preparation during incomplete speech. Use stable intent and required approval for consequential operations. Invalidate obsolete plans and approvals on correction and report settled or uncertain effects. Apply visible microphone use, opt-in local wake where supported, instant disablement and Android background limits. Keep ambient audio on-device and enforce consent for permitted transmission and retention. Wake detection grants no identity or authority. Preserve F95 and F96 independently and retain the existing basic voice scope of the internal month.
- **Future scaling** — Compare WebRTC only where provider support or measured latency, reliability, packet loss, battery, bandwidth and cost justify its signaling and integration work. Keep task recovery independent of the audio transport.
- **Evidence** — [Apple AVAudioEngine](https://developer.apple.com/documentation/avfaudio/avaudioengine), [Android AudioRecord](https://developer.android.com/reference/android/media/AudioRecord), [RFC 6455](https://datatracker.ietf.org/doc/rfc6455/) and [WebRTC peer connections](https://webrtc.org/getting-started/peer-connections). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E83, pending. Extend E26 and E49 across the supported device classes and variable networks. Measure streaming latency, transcription, echo and interruption response with permission and irreversible-action checks.
- **Revisit when** — Native compatibility, provider constraints or measured user experience and operating cost favor another scoped transport or processing path.

## D95 — Hybrid privacy-aware AI evaluation

- **Date and owner** — 2026-12-27, project owner. **Status** — owner-confirmed architecture/design decision. Implementation and verification pending.
- **Context** — D40–D41, D62 and D67–D68 establish deterministic controls, privacy-aware diagnostics and risk-based tests. Model and prompt changes need a reproducible record of quality, safety and actual execution outcomes.
- **Requirements** — F17–F18, F29–F41, F43, F55–F60, F78–F84, F90, F92, F95–F96, NF12–NF14, NF17, NF20–NF24, NF27–NF35, NF50, NF53–NF54, NF57–NF60, NF65–NF67.
- **Alternatives** — Build all evaluation tooling internally (A) for privacy and control, with more development work for model comparisons. Adopt an external evaluation platform early (B) for built-in workflow support, at extra dependency, disclosure and potential service cost.
- **Choice and reason** — Combine Vitest, native platform test frameworks, version-controlled synthetic or sanitized datasets, deterministic assertions, model comparisons and D67 privacy-aware OpenTelemetry (C). Evaluate Promptfoo for local automation. Keep hosted options such as LangSmith deferred candidates.
- **Advantages** — A common fixture suite supports repeatable regression checks and separates model quality, tool eligibility, policy enforcement and externally verified outcomes.
- **Trade-offs** — Synthetic workloads and mocks can misrepresent production. Model availability, nondeterminism and inference cost complicate comparisons. Evaluation telemetry and external tooling can expose protected data.
- **Consequences** — Cover intent, plans, MCP tool and argument validity, permissions, prompt-injection resistance, model and device routing, memory, concurrency, recovery, voice interruption, resource use and regressions. Enforce security deterministically outside model output and use deterministic assertions for critical checks. Protect datasets and avoid production personal data without explicit authorization and controls. Use mocked tools and isolated accounts where appropriate. Register dataset, model, prompt and configuration versions. Label simulated and live results separately, keep model quality separate from verified execution, and use only approved thresholds.
- **Future scaling** — Adopt evaluation libraries only if repeatability and coverage improve without losing policy, privacy or budget controls. Hosted evaluation requires separate review of data handling, cost and approval.
- **Evidence** — [Promptfoo introduction](https://www.promptfoo.dev/docs/intro/), [Promptfoo assertions](https://www.promptfoo.dev/docs/configuration/expected-outputs/) and [LangSmith evaluation types](https://docs.langchain.com/langsmith/evaluation-types). See the [dated evidence](TECH_STACK.md#step-10-official-evidence).
- **Planned verification** — E84, pending. Establish versioned fixtures and a reproducible baseline for model quality, permission enforcement, verified effects, latency and attributable cost. Approve and label live trials separately.
- **Revisit when** — Evaluations are difficult to reproduce, new tools or models create coverage gaps, or a candidate measurably improves safe regression testing under approved constraints.

## Step 11 planning analysis

The [Step 11 comparison](TECH_STACK.md#step-11-alternative-evaluation) applies mandatory gates and a balanced product lifecycle evaluation to previously approved technology choices. It records four weighting scenarios and the conditions that could justify a later review. The project owner formally approved the Step 11 documentation. The methodology remains non-normative planning analysis. D01–D95 retain their recorded statuses, and no new decision identifier or implementation approval is assigned.

The [job queue comparison](TECH_STACK.md#matrix-09--job-queue) extends the existing BullMQ research with published-release evidence for its optional PostgreSQL backend and a separate conditional rating. Keep pg-boss and the existing queue boundary under D64 and D86. BullMQ’s PostgreSQL backend remains a conditional comparison candidate. The proposed backend-specific extension to E47 remains unapproved and outside its recorded scope. Evidence and owner review would be required to change the selection.

## Step 13 modelling cross-reference

The [approved conceptual data model](ARCHITECTURE.md#step-13-conceptual-data-model) applies D23, D34–D35 and D38–D39 to placement, authority and memory. It uses D43, D60, D62 and D64–D66 for revisions, approvals, retries and history. D71–D83 govern storage, keys, tenancy, retrieval and recovery. D84–D87 and D93 govern caching, delivery, search and notifications. Review the [modelling alternatives](TECH_STACK.md#modelling-alternatives) alongside these records. The owner approved the Step 13 documentation. D01–D95 retain their original statuses. No physical schema or additional decision record was approved.

## Step 19 decision register

**Audit date · 2026-12-27 IST.** The 95 original entries above govern. This supplement indexes their evidence and limitations. Use the [field counts](#field-completeness), [status history](#proposals-and-supersessions), [record index](#record-by-record-audit), [topic map](#decision-themes) or [interview notes](#decision-defence-notes). The [progress log](PROGRESS.md#step-19--decision-log-audit) tracks the separate independent assessment.

The owner chose a structured central log to keep reasoning, evidence and history together within ten documents. A simple list loses context. Separate decision files would change that structure without improving the existing record IDs. This is a documentation convention.

### Recording and revisiting a decision

Use the following fields for an authorized addition. Use a permanent unique ID, keep the title and heading stable and leave unknown facts explicitly unknown.

- **ID and title** — State the decision in a short searchable heading.
- **Dates and owner** — Distinguish when the choice was made, logged, approved and later reviewed. Identify the responsible role and distinguish the drafter. Link the dated evidence available.
- **Status and scope** — Use Proposed, Accepted, Owner-confirmed or Superseded. Record exactly what the owner authorized and what remains conditional.
- **Context and constraints** — Name the problem, affected users, requirements, acceptance criteria and limits.
- **Alternatives and choice** — State the options actually considered, the selected or proposed direction and any deferral.
- **Reasoning and evidence** — Explain why it fits. Cite the owner instruction, comparison, dated research or measured result. Label inference and missing evidence.
- **Drawbacks and consequences** — Name the cost, risk, dependencies and operational impact.
- **Review trigger** — State what evidence or change warrants review and distinguish a suggested trigger from an approved condition.
- **Relationships** — Link affected requirements, earlier decisions and any replacement in both directions. Identify the exact scope displaced.
- **Qualification** — Link existing checks, their status, limitations and any actual results. State why a check does not apply when appropriate.

Start at **Proposed**. Review alternatives, constraints and evidence with the owner. Only separate explicit owner authorization establishes an approved technical choice. Record the actual approval wording and scope, preserving the distinction between **Accepted** and **Owner-confirmed**. Documentation approval alone changes neither. Implementation and spending require separate authorization.

When a trigger occurs, raise the question and investigate only within permitted scope. A trigger grants no authority to replace a choice, install dependencies, migrate data or operate infrastructure. On authorized replacement, retain the original entry and its historical status, append a dated **Superseded** notice with the reason and link both records. For partial changes, specify what still governs. Keep earlier evidence and unresolved qualifications visible.

### Dates and evidence

All 95 entries identify the **project owner** and supply a date. D01–D16 also credit assistant drafting. No personal identity is inferred. The dates below distinguish the recorded events from the first historical choice. The [open decisions](TECH_STACK.md#open-decisions) also flag unknown discussion dates.

| Entries | Date shown | What the record supports |
|---|---|---|
| D01–D16 | 2026-12-24 | Explicit recording date. The [planning handoff](PROGRESS.md#2026-12-24--planning-and-codex-handoff) ties D01–D14 to discussion and documents. D15–D16 preserve retired ideas. |
| D17 | 2026-12-26 | The [feasibility review](PROGRESS.md#2026-12-26--product-and-feasibility-review) confirms entry at review. The date label alone cannot separate the initial choice from its recording. |
| D18–D29, D30–D43 | 2026-12-27 | [Step 05](#step-05--technology-investigation) and [Step 06](#step-06--choose-each-layer-independently) give entry dates. The originating discussions are undated. TD01–TD12 are aliases. |
| D44–D54 | 2026-12-27 | [Step 07](#step-07--choose-a-frontend) records the owner’s approvals in the log. The original discussion date is unknown. |
| D55–D70 | 2026-12-27 | [Step 08](#step-08--choose-a-backend) dates entry of D55–D69 and distinguishes the D70 clarification. [Formal approval](PROGRESS.md#2026-12-27--step-08--owner-approval) explicitly covers all sixteen that day. |
| D71–D83 | 2026-12-27 | [Step 09](#step-09--database-technology-architecture-and-management) has a date and owner label. The [formal approval](PROGRESS.md#step-09--formal-owner-approval) confirms scope without separately dating the approval. |
| D84–D95 | 2026-12-27 | [Step 10](#step-10--justify-additional-tools) dates log entry. The [formal approval](PROGRESS.md#step-10--formal-owner-approval) is undated and leaves the individual labels intact. |

### Field completeness

One classification per field per record. **O** means explicit in the original entry, including a stated constraint or benefit under another heading. **R** means recoverable from a linked authoritative record elsewhere. **I** means a present-day interpretation only. **U** means historically unestablished or unresolved. **N** means inapplicable for the reason given. Counts measure documentation coverage. No application result follows.

| Field | O | R | I | U | N | Basis and exceptions |
|---|---:|---:|---:|---:|---:|---|
| Unique ID | 95 | 0 | 0 | 0 | 0 | One original heading per ID, D01–D95. |
| Title | 95 | 0 | 0 | 0 | 0 | Original titles linked below. |
| Original decision date | 0 | 0 | 0 | 95 | 0 | D01–D95 have dates on file. None independently distinguishes the originating choice or proposal from the documented events above. |
| Owner | 95 | 0 | 0 | 0 | 0 | Responsible role, including D11–D16 regardless of disposition. |
| Recorded status | 95 | 0 | 0 | 0 | 0 | 77 Accepted, 12 Owner-confirmed, 4 Proposed, 2 Superseded. |
| Context and constraints | 95 | 0 | 0 | 0 | 0 | D18–D43 embed the problem in requirements, choice and trade-offs. The other 69 have a context field. |
| Alternatives | 95 | 0 | 0 | 0 | 0 | D14 gives categories only. A complete historical shortlist is unknown. |
| Direction | 95 | 0 | 0 | 0 | 0 | Includes proposals, D14’s deferral and both retired positions. |
| Rationale | 93 | 0 | 0 | 2 | 0 | D15–D16 explain retirement. Why the initial proposals were put forward is unknown. |
| Drawbacks and consequences | 93 | 0 | 2 | 0 | 0 | D15–D16 explicitly give consequences of retirement. Drawbacks of the original ideas are interpretations below. |
| Supporting evidence | 83 | 12 | 0 | 0 | 0 | D01–D09 and D12–D14 use the planning handoff. D10–D11 and D15–D17 name a planning step, roadmap or governing records. D18–D95 state evidence. |
| Review trigger | 95 | 0 | 0 | 0 | 0 | All have a revisit condition. No new trigger is supplied. |
| Related decision | 62 | 32 | 1 | 0 | 0 | A named ID in the entry, a reverse or group reference, or the inferred D04 connection below. |
| Verification or qualification | 78 | 15 | 0 | 0 | 2 | D01–D14 and D17 use planning and feasibility records. D15–D16 are retired, so validating them as current implementation targets is inapplicable. D18–D95 state their verification position. |

A stated owner need or benefit counts as a reason. D01 and D03 give scope, D10 gives the owner’s timeframe and D13 gives measurability. These do not establish market demand, why precisely 30 days was chosen or why each numeric threshold was chosen. D14’s rationale concerns avoiding lock-in. Evidence counts require a source for the recorded position, including retirement where applicable. They do not require a benchmark. For example, D40 cites proposed D13 and planned scenarios, D43 describes interaction inspiration without validating another product’s internals and D53 cites prior design work.

### Proposals and supersessions

| Historical position | Governing evidence and limits |
|---|---|
| [D11](#d11--internal-development-release) · Proposed | [D10](#d10--thirty-day-project-timeline) sets one month and [D17](#d17--internal-milestones-and-public-scope) permits staged internal work. The [27 Must items](ROADMAP.md#must-have) stand. Capacity and the exact demonstration remain open. |
| [D12](#d12--execution-environment) · Proposed | [Step 05](#how-step-05-affects-earlier-decisions) resolves direction through [D18](#d18--hybrid-cloud-and-local-processing-td01) and [D27](#d27--adaptive-offline-functionality-td10). Eligible cloud work is independent of a sleeping laptop. Queue steps missing required resources. Capable offline devices can do authorized local work. Actual worker and hosting behavior remains unverified. |
| [D13](#d13--quality-and-security-targets) · Proposed | [Step 06](#how-step-06-affects-earlier-decisions), [D20](#d20--zero-cost-first-infrastructure-td03) and [D40](#d40--risk-based-automated-testing-and-manual-verification) preserve the [quality requirements](REQUIREMENTS.md#quality-and-access). NF01–NF67 stand, including NF27 and NF62–NF64. No measured compliance follows. |
| [D14](#d14--technology-and-commercial-model) · Proposed | D26 and D28, then Steps 07–10, resolve specific technology choices. [D70](#d70--introductory-access-and-future-subscriptions) sets commercial direction only. Freemium and marketplace terms remain brainstorming. |
| [D15](#d15--earlier-narrow-mvp-proposal) · Superseded | The owner rejected the narrow public launch. [D01](#d01--universal-audience) restores universal scope, [D03](#d03--expandable-integration-ecosystem) allows an expandable ecosystem and [D08](#d08--public-release-policy) requires the complete public experience. Developers, five apps and a 100-user launch cannot set public limits. |
| [D16](#d16--continuous-monitoring-proposal) · Superseded | The owner narrowed learning to authorized sources and interactions under [D06](#d06--learning-boundary). Blanket monitoring has no authority. |

For the reverse trail, D01, D03 and D08 point back to D15 in the index below, and D06 to D16. D15 and D16 explicitly identify these governing decisions. The likely loss of coverage under D15 and excess collection under D16 are audit interpretations of the old proposals. Their initial motivations are undocumented.

[D20](#d20--zero-cost-first-infrastructure-td03) directly records the earlier proposal to investigate representative use by up to 500 early users. [Step 06](#how-step-06-affects-earlier-decisions) and [Step 07](#step-07--choose-a-frontend) carried that conditional workload objective forward. [D14](#d14--technology-and-commercial-model) concerns exploratory technology and commercial models. [D42](#d42--workload-specific-deployment) covers workload placement and costs and cites D20. Neither states the figure. [Step 08](#how-step-08-refines-earlier-records) and [D70](#d70--introductory-access-and-future-subscriptions) replace the workload interpretation with introductory free access for the first 500 users. The cohort sets no capacity target. [Step 09](#how-step-09-refines-earlier-records) resolves earlier storage candidates and excludes Supabase. [Step 10](#how-step-10-refines-earlier-records) narrows transport and tooling choices. These refinements leave the original statuses intact.

### Record-by-record audit

Use each title to read the original alternatives, reasons, consequences and review trigger. The [field counts](#field-completeness) apply uniformly for ID, title, owner, status, context, alternatives, recorded direction and trigger (**O**) and original date (**U**). The five varying fields follow. **Why / cost / source** grades rationale, drawbacks with consequences and supporting evidence in that order. **Related** shows a representative connection, with all explicit supersessions above. **Qualification** identifies a limit or a pending check.

- **O** original, **R** recovered, **I** interpretation, **U** unknown, **N** inapplicable. The letters classify sources, independently of decision status.
- For D01–D14 use the [initial planning evidence](PROGRESS.md#2026-12-24--planning-and-codex-handoff) and [subsequent review](PROGRESS.md#2026-12-26--product-and-feasibility-review), which also covers D17. None of D01–D17 has a dedicated experiment. D04 and D24 both address permitted integrations, but the direct pairing is an inference. D12’s link is from the Step 05 interpretation above. Other recovered links use explicit reverse references, including ID ranges.
- For D18–D95 the linked checks are primary assignments from TECH_STACK.md. All 84 remain pending. D70 explicitly relies on future business evidence without its own experiment. Check the originals for dependencies and exact limits. No decision authorizes execution through this index.

#### Product direction and early proposals

| Original record | Status | Why / cost / source | Related | Qualification |
|---|---|---|---|---|
| [D01 · Universal audience](#d01--universal-audience) | Accepted | O / O / R | R [D15](#d15--earlier-narrow-mvp-proposal) | R Reach across professions |
| [D02 · Cross-device identity](#d02--cross-device-identity) | Accepted | O / O / R | R [D34](#d34--hybrid-user-and-device-authentication) | R Pairing and continuity |
| [D03 · Expandable integration ecosystem](#d03--expandable-integration-ecosystem) | Accepted | O / O / R | R [D15](#d15--earlier-narrow-mvp-proposal) | R Connector breadth and trust |
| [D04 · Integration-first execution](#d04--integration-first-execution) | Accepted | O / O / R | I [D24](#d24--hybrid-mcp-and-plugin-ecosystem-td07) | R GUI permission and reliability |
| [D05 · Parallel task execution](#d05--parallel-task-execution) | Accepted | O / O / R | R [D36](#d36--dynamic-agent-orchestration) | R Contention under load |
| [D06 · Learning boundary](#d06--learning-boundary) | Accepted | O / O / R | R [D16](#d16--continuous-monitoring-proposal) | R Authorized learning only |
| [D07 · User-configurable permissions](#d07--user-configurable-permissions) | Accepted | O / O / R | R [D35](#d35--adaptive-risk-based-autonomy) | R Autonomy within policy |
| [D08 · Public release policy](#d08--public-release-policy) | Accepted | O / O / R | R [D15](#d15--earlier-narrow-mvp-proposal) | R Complete public release |
| [D09 · Voice and wake word](#d09--voice-and-wake-word) | Accepted | O / O / R | R [D43](#d43--hybrid-full-duplex-streaming-voice) | R Wake feasibility |
| [D10 · Thirty-day project timeline](#d10--thirty-day-project-timeline) | Accepted | O / O / O | O [D11](#d11--internal-development-release) | R Capacity for one month |
| [D11 · Internal development release](#d11--internal-development-release) | Proposed | O / O / O | R [D17](#d17--internal-milestones-and-public-scope) | R Exact demonstration open |
| [D12 · Execution environment](#d12--execution-environment) | Proposed | O / O / R | R [D18](#d18--hybrid-cloud-and-local-processing-td01) | R Worker feasibility |
| [D13 · Quality and security targets](#d13--quality-and-security-targets) | Proposed | O / O / R | R [D40](#d40--risk-based-automated-testing-and-manual-verification) | R Target attainment |
| [D14 · Technology and commercial model](#d14--technology-and-commercial-model) | Proposed | O / O / R | R [D70](#d70--introductory-access-and-future-subscriptions) | R Terms and remaining choices |
| [D15 · Earlier narrow MVP proposal](#d15--earlier-narrow-mvp-proposal) | Superseded | U / I / O | O [D01](#d01--universal-audience), [D03](#d03--expandable-integration-ecosystem), [D08](#d08--public-release-policy) | N Retired public limits |
| [D16 · Continuous monitoring proposal](#d16--continuous-monitoring-proposal) | Superseded | U / I / O | O [D06](#d06--learning-boundary) | N Retired monitoring scope |
| [D17 · Internal milestones and public scope](#d17--internal-milestones-and-public-scope) | Accepted | O / O / O | O [D11](#d11--internal-development-release) | R Feasible day-30 scope |

#### Technology investigation

| Original record | Status | Why / cost / source | Related | Qualification |
|---|---|---|---|---|
| [D18 · Hybrid cloud and local processing (TD01)](#d18--hybrid-cloud-and-local-processing-td01) | Accepted | O / O / O | R [D32](#d32--hybrid-task-execution) | O [E01](TECH_STACK.md#experiments) · Mac unavailable and reconnect |
| [D19 · Automatic multi-model routing (TD02)](#d19--automatic-multi-model-routing-td02) | Accepted | O / O / O | R [D36](#d36--dynamic-agent-orchestration) | O [E02](TECH_STACK.md#experiments) · Model routing under policy |
| [D20 · Zero-cost-first infrastructure (TD03)](#d20--zero-cost-first-infrastructure-td03) | Accepted | O / O / O | R [D70](#d70--introductory-access-and-future-subscriptions) | O [E03](TECH_STACK.md#experiments) · Quotas, load and cost |
| [D21 · Unlimited task assignment with resource-aware execution (TD04)](#d21--unlimited-task-assignment-with-resource-aware-execution-td04) | Accepted | O / O / O | O [D19](#d19--automatic-multi-model-routing-td02) | O [E04](TECH_STACK.md#experiments) · Conflict and queue behavior |
| [D22 · Hybrid AI provider authentication (TD05)](#d22--hybrid-ai-provider-authentication-td05) | Accepted | O / O / O | R [D34](#d34--hybrid-user-and-device-authentication) | O [E05](TECH_STACK.md#experiments) · Credential and spend boundaries |
| [D23 · Hybrid storage and synchronization controls (TD06)](#d23--hybrid-storage-and-synchronization-controls-td06) | Accepted | O / O / O | R [D39](#d39--data-specific-synchronization) | O [E06](TECH_STACK.md#experiments) · Consent and local-only data |
| [D24 · Hybrid MCP and plugin ecosystem (TD07)](#d24--hybrid-mcp-and-plugin-ecosystem-td07) | Accepted | O / O / O | R [D37](#d37--trust-tiers-for-the-plugin-ecosystem) | O [E07](TECH_STACK.md#experiments) · Tool trust and compatibility |
| [D25 · Phased distribution (TD08)](#d25--phased-distribution-td08) | Accepted | O / O / O | O [D08](#d08--public-release-policy) | O [E08](TECH_STACK.md#experiments) · Signing and updates |
| [D26 · Native clients and a shared backend (TD09)](#d26--native-clients-and-a-shared-backend-td09) | Accepted | O / O / O | R [D44](#d44--multi-surface-native-macos-application) | O [E09](TECH_STACK.md#experiments) · Native platform access |
| [D27 · Adaptive offline functionality (TD10)](#d27--adaptive-offline-functionality-td10) | Accepted | O / O / O | R [D31](#d31--hybrid-communication) | O [E10](TECH_STACK.md#experiments) · Local work without internet |
| [D28 · Modular monolithic backend (TD11)](#d28--modular-monolithic-backend-td11) | Accepted | O / O / O | O [D20](#d20--zero-cost-first-infrastructure-td03) | O [E11](TECH_STACK.md#experiments) · Module failure isolation |
| [D29 · Broad hardware support and automatic adaptation (TD12)](#d29--broad-hardware-support-and-automatic-adaptation-td12) | Accepted | O / O / O | R [D50](#d50--provisional-macos-14-sonoma-minimum-deployment-target) | O [E12](TECH_STACK.md#experiments) · Device resource limits |

#### Layer responsibilities

| Original record | Status | Why / cost / source | Related | Qualification |
|---|---|---|---|---|
| [D30 · Product and distribution website](#d30--product-and-distribution-website) | Accepted | O / O / O | O [D26](#d26--native-clients-and-a-shared-backend-td09) | O [E13](TECH_STACK.md#step-06-experiments) · Public downloads and privacy |
| [D31 · Hybrid communication](#d31--hybrid-communication) | Accepted | O / O / O | O [D27](#d27--adaptive-offline-functionality-td10) | O [E14](TECH_STACK.md#step-06-experiments) · Reconnect and missed updates |
| [D32 · Hybrid task execution](#d32--hybrid-task-execution) | Accepted | O / O / O | O [D18](#d18--hybrid-cloud-and-local-processing-td01) | O [E15](TECH_STACK.md#step-06-experiments) · Recovery across execution paths |
| [D33 · Hybrid database access](#d33--hybrid-database-access) | Accepted | O / O / O | O [D23](#d23--hybrid-storage-and-synchronization-controls-td06) | O [E16](TECH_STACK.md#step-06-experiments) · Transaction and claim behavior |
| [D34 · Hybrid user and device authentication](#d34--hybrid-user-and-device-authentication) | Accepted | O / O / O | O [D22](#d22--hybrid-ai-provider-authentication-td05) | O [E17](TECH_STACK.md#step-06-experiments) · Pairing and revocation |
| [D35 · Adaptive, risk-based autonomy](#d35--adaptive-risk-based-autonomy) | Accepted | O / O / O | O [D07](#d07--user-configurable-permissions) | O [E18](TECH_STACK.md#step-06-experiments) · Approvals under changing risk |
| [D36 · Dynamic agent orchestration](#d36--dynamic-agent-orchestration) | Accepted | O / O / O | O [D05](#d05--parallel-task-execution) | O [E19](TECH_STACK.md#step-06-experiments) · Delegation and overhead |
| [D37 · Trust tiers for the plugin ecosystem](#d37--trust-tiers-for-the-plugin-ecosystem) | Accepted | O / O / O | O [D24](#d24--hybrid-mcp-and-plugin-ecosystem-td07) | O [E20](TECH_STACK.md#step-06-experiments) · Publisher and plugin isolation |
| [D38 · Hybrid personal memory](#d38--hybrid-personal-memory) | Accepted | O / O / O | O [D06](#d06--learning-boundary) | O [E21](TECH_STACK.md#step-06-experiments) · Retrieval and correction |
| [D39 · Data-specific synchronization](#d39--data-specific-synchronization) | Accepted | O / O / O | O [D23](#d23--hybrid-storage-and-synchronization-controls-td06) | O [E22](TECH_STACK.md#step-06-experiments) · Conflict and stale state |
| [D40 · Risk-based automated testing and manual verification](#d40--risk-based-automated-testing-and-manual-verification) | Accepted | O / O / O | O [D13](#d13--quality-and-security-targets) | O [E23](TECH_STACK.md#step-06-experiments) · Risk coverage and device gaps |
| [D41 · Privacy-aware observability](#d41--privacy-aware-observability) | Accepted | O / O / O | O [D06](#d06--learning-boundary) | O [E24](TECH_STACK.md#step-06-experiments) · Diagnostic redaction |
| [D42 · Workload-specific deployment](#d42--workload-specific-deployment) | Accepted | O / O / O | O [D20](#d20--zero-cost-first-infrastructure-td03) | O [E25](TECH_STACK.md#step-06-experiments) · Worker and hosting availability |
| [D43 · Hybrid full-duplex streaming voice](#d43--hybrid-full-duplex-streaming-voice) | Accepted | O / O / O | O [D09](#d09--voice-and-wake-word) | O [E26](TECH_STACK.md#step-06-experiments) · Partial speech and interruption |

#### Frontend

| Original record | Status | Why / cost / source | Related | Qualification |
|---|---|---|---|---|
| [D44 · Multi-surface native macOS application](#d44--multi-surface-native-macos-application) | Accepted | O / O / O | O [D26](#d26--native-clients-and-a-shared-backend-td09) | O [E27](TECH_STACK.md#step-07-experiments) · Mac surfaces and permissions |
| [D45 · Multi-surface native Android application](#d45--multi-surface-native-android-application) | Accepted | O / O / O | O [D26](#d26--native-clients-and-a-shared-backend-td09) | O [E28](TECH_STACK.md#step-07-experiments) · Android lifecycle and access |
| [D46 · Astro and TypeScript for the public website](#d46--astro-and-typescript-for-the-public-website) | Accepted | O / O / O | O [D30](#d30--product-and-distribution-website) | O [E29](TECH_STACK.md#step-07-experiments) · Static site and delivery |
| [D47 · Tailwind CSS with custom Astro components](#d47--tailwind-css-with-custom-astro-components) | Accepted | O / O / O | O [D46](#d46--astro-and-typescript-for-the-public-website) | O [E30](TECH_STACK.md#step-07-experiments) · Styling and accessibility |
| [D48 · Feature-based MVVM and unidirectional data flow](#d48--feature-based-mvvm-and-unidirectional-data-flow) | Accepted | O / O / O | O [D39](#d39--data-specific-synchronization) | O [E31](TECH_STACK.md#step-07-experiments) · State consistency |
| [D49 · Native networking technologies](#d49--native-networking-technologies) | Accepted | O / O / O | O [D31](#d31--hybrid-communication) | O [E32](TECH_STACK.md#step-07-experiments) · General networking only |
| [D50 · Provisional macOS 14 Sonoma minimum deployment target](#d50--provisional-macos-14-sonoma-minimum-deployment-target) | Accepted | O / O / O | O [D29](#d29--broad-hardware-support-and-automatic-adaptation-td12) | O [E33](TECH_STACK.md#step-07-experiments) · Sonoma support provisional |
| [D51 · Provisional Android 12 minimum deployment target](#d51--provisional-android-12-minimum-deployment-target) | Accepted | O / O / O | O [D29](#d29--broad-hardware-support-and-automatic-adaptation-td12) | O [E34](TECH_STACK.md#step-07-experiments) · API 31 support provisional |
| [D52 · Unified custom design system with native components](#d52--unified-custom-design-system-with-native-components) | Accepted | O / O / O | O [D44](#d44--multi-surface-native-macos-application) | O [E35](TECH_STACK.md#step-07-experiments) · Native behavior across surfaces |
| [D53 · Unified AI command center with contextual workspaces](#d53--unified-ai-command-center-with-contextual-workspaces) | Accepted | O / O / O | O [D34](#d34--hybrid-user-and-device-authentication) | O [E36](TECH_STACK.md#step-07-experiments) · Workspace separation |
| [D54 · Internationalization-ready, adaptive multilingual architecture](#d54--internationalization-ready-adaptive-multilingual-architecture) | Accepted | O / O / O | O [D43](#d43--hybrid-full-duplex-streaming-voice) | O [E37](TECH_STACK.md#step-07-experiments) · Language and schedule isolation |

#### Backend and commercial direction

| Original record | Status | Why / cost / source | Related | Qualification |
|---|---|---|---|---|
| [D55 · Primary backend language and runtime](#d55--primary-backend-language-and-runtime) | Accepted | O / O / O | R [D74](#d74--drizzle-orm-drizzle-kit-and-node-postgres) | O [E38](TECH_STACK.md#step-08-experiments) · Runtime and SDK compatibility |
| [D56 · Backend HTTP framework](#d56--backend-http-framework) | Accepted | O / O / O | R [D91](#d91--rest-first-api-architecture) | O [E39](TECH_STACK.md#step-08-experiments) · Adapter and middleware order |
| [D57 · Runtime validation and API contracts](#d57--runtime-validation-and-api-contracts) | Accepted | O / O / O | R [D91](#d91--rest-first-api-architecture) | O [E40](TECH_STACK.md#step-08-experiments) · Contract compatibility |
| [D58 · Hybrid intelligent failure management](#d58--hybrid-intelligent-failure-management) | Accepted | O / O / O | R [D86](#d86--progressive-event-driven-architecture) | O [E41](TECH_STACK.md#step-08-experiments) · Failure and retry paths |
| [D59 · Backend module organization](#d59--backend-module-organization) | Accepted | O / O / O | O [D28](#d28--modular-monolithic-backend-td11) | O [E42](TECH_STACK.md#step-08-experiments) · Module dependencies |
| [D60 · Idempotency and external reconciliation](#d60--idempotency-and-external-reconciliation) | Accepted | O / O / O | R [D86](#d86--progressive-event-driven-architecture) | O [E43](TECH_STACK.md#step-08-experiments) · Duplicate and uncertain effects |
| [D61 · Adaptive task concurrency](#d61--adaptive-task-concurrency) | Accepted | O / O / O | O [D21](#d21--unlimited-task-assignment-with-resource-aware-execution-td04) | O [E44](TECH_STACK.md#step-08-experiments) · Fairness under saturation |
| [D62 · Backend security enforcement](#d62--backend-security-enforcement) | Accepted | O / O / O | R [D91](#d91--rest-first-api-architecture) | O [E45](TECH_STACK.md#step-08-experiments) · Authorization at each boundary |
| [D63 · API versioning](#d63--api-versioning) | Accepted | O / O / O | R [D91](#d91--rest-first-api-architecture) | O [E46](TECH_STACK.md#step-08-experiments) · Older clients and breaking changes |
| [D64 · Background job queue technology](#d64--background-job-queue-technology) | Accepted | O / O / O | R [D86](#d86--progressive-event-driven-architecture) | O [E47](TECH_STACK.md#step-08-experiments) · Durable acceptance and restart |
| [D65 · Task lifecycle and state management](#d65--task-lifecycle-and-state-management) | Accepted | O / O / O | R [D86](#d86--progressive-event-driven-architecture) | O [E48](TECH_STACK.md#step-08-experiments) · Legal transitions and history |
| [D66 · Task cancellation and live interruption](#d66--task-cancellation-and-live-interruption) | Accepted | O / O / O | R [D94](#d94--hybrid-adaptive-real-time-voice-architecture) | O [E49](TECH_STACK.md#step-08-experiments) · Corrections and settled effects |
| [D67 · Observability technology](#d67--observability-technology) | Accepted | O / O / O | O [D41](#d41--privacy-aware-observability) | O [E50](TECH_STACK.md#step-08-experiments) · Redaction across traces |
| [D68 · Backend testing framework](#d68--backend-testing-framework) | Accepted | O / O / O | O [D40](#d40--risk-based-automated-testing-and-manual-verification) | O [E51](TECH_STACK.md#step-08-experiments) · Type, request and integration checks |
| [D69 · Backend request lifecycle](#d69--backend-request-lifecycle) | Accepted | O / O / O | O [D60](#d60--idempotency-and-external-reconciliation) | O [E52](TECH_STACK.md#step-08-experiments) · Direct and pipeline recovery |
| [D70 · Introductory access and future subscriptions](#d70--introductory-access-and-future-subscriptions) | Accepted | O / O / O | O [D14](#d14--technology-and-commercial-model) | O Feedback, costs and entitlements |

#### Data and recovery

| Original record | Status | Why / cost / source | Related | Qualification |
|---|---|---|---|---|
| [D71 · Relational PostgreSQL with selective JSONB](#d71--relational-postgresql-with-selective-jsonb) | Accepted | O / O / O | O [D64](#d64--background-job-queue-technology) | O [E53](TECH_STACK.md#step-09-experiments) · Constraints and JSONB integrity |
| [D72 · Aiven PostgreSQL and local PostgreSQL](#d72--aiven-postgresql-and-local-postgresql) | Accepted | O / O / O | O [D79](#d79--hybrid-backups-and-privacy-aware-recovery) | O [E54–E55](TECH_STACK.md#step-09-experiments) · Eligibility and portability |
| [D73 · SQLite with GRDB on macOS and Room on Android](#d73--sqlite-with-grdb-on-macos-and-room-on-android) | Accepted | O / O / O | O [D39](#d39--data-specific-synchronization) | O [E56](TECH_STACK.md#step-09-experiments) · Device storage and upgrades |
| [D74 · Drizzle ORM, Drizzle Kit and node-postgres](#d74--drizzle-orm-drizzle-kit-and-node-postgres) | Accepted | O / O / O | O [D64](#d64--background-job-queue-technology) | O [E57–E58](TECH_STACK.md#step-09-experiments) · Driver compatibility and handoff |
| [D75 · Reviewed, version-controlled migrations](#d75--reviewed-version-controlled-migrations) | Accepted | O / O / O | R [D88](#d88--selective-containerization) | O [E59](TECH_STACK.md#step-09-experiments) · Separate migration histories |
| [D76 · UUIDv7-first distributed identifiers](#d76--uuidv7-first-distributed-identifiers) | Accepted | O / O / O | O [D60](#d60--idempotency-and-external-reconciliation) | O [E60](TECH_STACK.md#step-09-experiments) · Offline identifier generation |
| [D77 · Shared tenancy with PostgreSQL row-level security](#d77--shared-tenancy-with-postgresql-row-level-security) | Accepted | O / O / O | O [D62](#d62--backend-security-enforcement) | O [E61–E62](TECH_STACK.md#step-09-experiments) · Tenant isolation and pool reuse |
| [D78 · Hybrid memory retrieval with PostgreSQL and pgvector](#d78--hybrid-memory-retrieval-with-postgresql-and-pgvector) | Accepted | O / O / O | O [D38](#d38--hybrid-personal-memory) | O [E63–E64](TECH_STACK.md#step-09-experiments) · Authorized cloud and local search |
| [D79 · Hybrid backups and privacy-aware recovery](#d79--hybrid-backups-and-privacy-aware-recovery) | Accepted | O / O / O | O [D81](#d81--data-specific-memory-lifecycle-and-user-control) | O [E65–E66](TECH_STACK.md#step-09-experiments) · Restore and safe resumption |
| [D80 · Risk-based encryption and privacy controls](#d80--risk-based-encryption-and-privacy-controls) | Accepted | O / O / O | O [D23](#d23--hybrid-storage-and-synchronization-controls-td06) | O [E67–E68](TECH_STACK.md#step-09-experiments) · Local protection and key custody |
| [D81 · Data-specific memory lifecycle and user control](#d81--data-specific-memory-lifecycle-and-user-control) | Accepted | O / O / O | O [D39](#d39--data-specific-synchronization) | O [E69–E70](TECH_STACK.md#step-09-experiments) · Deletion and stale replicas |
| [D82 · Adaptive connection pooling across workloads](#d82--adaptive-connection-pooling-across-workloads) | Accepted | O / O / O | O [D64](#d64--background-job-queue-technology) | O [E71](TECH_STACK.md#step-09-experiments) · Aggregate connection limits |
| [D83 · Workload-driven indexing and progressive scaling](#d83--workload-driven-indexing-and-progressive-scaling) | Accepted | O / O / O | O [D67](#d67--observability-technology) | O [E72](TECH_STACK.md#step-09-experiments) · Index benefit and growth |

#### Additional tools

| Original record | Status | Why / cost / source | Related | Qualification |
|---|---|---|---|---|
| [D84 · Progressive workload-driven caching](#d84--progressive-workload-driven-caching) | Owner-confirmed | O / O / O | O [D83](#d83--workload-driven-indexing-and-progressive-scaling) | O [E73](TECH_STACK.md#step-10-experiments) · Invalidation and revocation |
| [D85 · Hybrid real-time communication](#d85--hybrid-real-time-communication) | Owner-confirmed | O / O / O | O [D31](#d31--hybrid-communication) | O [E74](TECH_STACK.md#step-10-experiments) · Live channel recovery |
| [D86 · Progressive event-driven architecture](#d86--progressive-event-driven-architecture) | Owner-confirmed | O / O / O | O [D64](#d64--background-job-queue-technology) | O [E75](TECH_STACK.md#step-10-experiments) · Commit and duplicate delivery |
| [D87 · Progressive hybrid search](#d87--progressive-hybrid-search) | Owner-confirmed | O / O / O | O [D78](#d78--hybrid-memory-retrieval-with-postgresql-and-pgvector) | O [E76](TECH_STACK.md#step-10-experiments) · Search quality and isolation |
| [D88 · Selective containerization](#d88--selective-containerization) | Owner-confirmed | O / O / O | O [D75](#d75--reviewed-version-controlled-migrations) | O [E77](TECH_STACK.md#step-10-experiments) · Runtime eligibility and cost |
| [D89 · Modular monolith with selective worker deployment](#d89--modular-monolith-with-selective-worker-deployment) | Owner-confirmed | O / O / O | O [D28](#d28--modular-monolithic-backend-td11) | O [E78](TECH_STACK.md#step-10-experiments) · Worker separation under load |
| [D90 · Hybrid native state management](#d90--hybrid-native-state-management) | Owner-confirmed | O / O / O | O [D48](#d48--feature-based-mvvm-and-unidirectional-data-flow) | O [E79](TECH_STACK.md#step-10-experiments) · Offline state across clients |
| [D91 · REST-first API architecture](#d91--rest-first-api-architecture) | Owner-confirmed | O / O / O | O [D57](#d57--runtime-validation-and-api-contracts) | O [E80](TECH_STACK.md#step-10-experiments) · Aggregation and compatibility |
| [D92 · Hybrid custom AI orchestration](#d92--hybrid-custom-ai-orchestration) | Owner-confirmed | O / O / O | O [D37](#d37--trust-tiers-for-the-plugin-ecosystem) | O [E81](TECH_STACK.md#step-10-experiments) · Model and tool boundaries |
| [D93 · Hybrid adaptive notification architecture](#d93--hybrid-adaptive-notification-architecture) | Owner-confirmed | O / O / O | O [D85](#d85--hybrid-real-time-communication) | O [E82](TECH_STACK.md#step-10-experiments) · Delivery and stale notifications |
| [D94 · Hybrid adaptive real-time voice architecture](#d94--hybrid-adaptive-real-time-voice-architecture) | Owner-confirmed | O / O / O | O [D43](#d43--hybrid-full-duplex-streaming-voice) | O [E83](TECH_STACK.md#step-10-experiments) · Speech under network loss |
| [D95 · Hybrid privacy-aware AI evaluation](#d95--hybrid-privacy-aware-ai-evaluation) | Owner-confirmed | O / O / O | O [D40](#d40--risk-based-automated-testing-and-manual-verification) | O [E84](TECH_STACK.md#step-10-experiments) · Evaluation quality and privacy |

### Decision themes

Use the [record index](#record-by-record-audit) to follow each ID to its source and pending qualifications. These groupings are navigation aids.

| Topic | Decisions | Dependency or boundary |
|---|---|---|
| Product and audience | D01, D03, D08, D15 | Professions and integrations are examples. The product is universal. |
| Internal and public release | D08, D10–D11, D17, D25 | One internal month preserves all [public release gates](ROADMAP.md#later-versions-and-public-launch-v10). |
| Commercial strategy and budget | D14, D20, D42, D70 | ₹0 each for development and internal testing. Paid infrastructure needs explicit approval. |
| Native applications | D26, D29, D44–D45, D48–D54, D90 | SwiftUI and Compose retain private controls. Qualify eligible Intel, Apple Silicon and Android devices. The OS minima remain provisional. |
| Public website | D25, D30, D46–D47 | Astro, TypeScript, Tailwind CSS and custom Astro components support information and distribution. |
| Backend | D28, D55–D59, D63, D69, D89, D91 | TypeScript and Node.js business logic stays independent of Hono. Zod and OpenAPI define boundaries. |
| Model selection | D19, D22, D36, D92, D95 | Dynamic routing depends on policy, capability, availability and cost. Exact models require qualification. |
| Hybrid execution | D18, D27, D29, D32 | Check each step’s authority and resources before routing or waiting. |
| Authentication and authorization | D07, D22, D34–D35, D62, D77 | Optional personal API keys cannot grant device, workspace or action authority. |
| Memory and privacy | D06, D16, D23, D38, D78, D80–D81, D87 | Restrict sources, retrieval and derived data. Apply deletion on reconnect and restore. |
| MCP and plugins | D03–D04, D24, D37, D92 | Prefer supported integrations. Publisher trust never grants an operation. |
| Voice | D09, D43, D49, D66, D85, D94 | Separate audio from control and general networking. Keep F95 and F96 independently testable. |
| Cross-device continuity | D02, D31, D39, D48–D49, D85, D90, D93 | Reconcile authoritative state after missed events. Pending or stale views cannot verify completion. |
| Admission and idempotency | D58, D60, D64–D66, D69, D86 | [Recover a lost reply](ARCHITECTURE.md#lost-response-and-duplicate-submission-recovery) and reconcile uncertain external effects before retry. |
| Scheduling and concurrency | D05, D21, D32, D54, D61, D64, D82 | Assignment has no arbitrary daily cap. Bound active work, expose waiting and keep display settings separate from execution instants. |
| Database | D33, D71–D80, D82–D83 | PostgreSQL holds shared records. Device SQLite, reviewed migrations, tenancy and recovery have distinct checks. |
| Synchronization | D23, D27, D39, D73, D81, D90 | Respect local-only boundaries and refresh revocation and deletion state before reuse. |
| Queue | D60, D64–D65, D74, D86, D89 | Durable admission, worker availability and verified outcomes are separate concerns. |
| Caching and scaling | D61, D82–D84, D87 | Measure demand after query and index improvements. Shared services stay deferred. |
| Deployment | D25, D28, D42, D72, D88–D89 | Use a modular monolith with selective workers. Qualify hosting, worker uptime and costs separately. |
| Testing and observability | D13, D40–D41, D67–D68, D95 | Vitest, device checks and AI evaluation serve different purposes. Limit Pino and OpenTelemetry to permitted fields. |

### Decision defence notes

These explanations use existing choices and triggers. The [technology comparisons](TECH_STACK.md#step-11-alternative-evaluation) are provisional planning judgments. Published capabilities and scores supply no measured project results.

**[D64 · Job queue](#d64--background-job-queue-technology) · Accepted.** Jobs must outlive requests. The independent queue interface lets pg-boss reuse PostgreSQL for durable scheduling and retries. BullMQ needs backend qualification. Managed queues such as SQS or Cloudflare Queues add provider limits. [Matrix 09](TECH_STACK.md#matrix-09--job-queue) gives pg-boss + PostgreSQL **4.55**, BullMQ + PostgreSQL **4.35** and BullMQ + Redis **3.75** on balanced weights. Queue traffic competes for connections and jobs stall without workers. Revisit on measured contention, availability, workload or scaling limits. E47 still needs compatibility, atomic handoff and restart evidence. The conditional BullMQ PostgreSQL variant, including listener connections, remains [outside E47 and unapproved](TECH_STACK.md#existing-experiments-and-proposed-review-gaps). Delivery alone cannot prove an external effect.

**[D72 · PostgreSQL hosting](#d72--aiven-postgresql-and-local-postgresql) · Accepted.** Local PostgreSQL supports isolated development and tests. Aiven PostgreSQL reduces managed setup work within the internal month. Neon could suit bursty use but polling can erode idle savings. Self-hosting adds recovery and security duties. Supabase is excluded. [Aiven Free](TECH_STACK.md#research-d72) is conditional on eligibility and plan limits. E54–E55, D79 and D82 leave portability, restore access, connection budgets and recovery to verify. Deployment, worker uptime and production cost remain uncertain. Revisit when demand, availability, recovery or commercial needs exceed plan capabilities.

**[D70 · Commercial strategy](#d70--introductory-access-and-future-subscriptions) · Accepted.** The [owner’s clarification](PROGRESS.md#2026-12-27--step-08--owner-approval) favors introductory free access for the first 500 users to gather feedback, followed by subscriptions. Freemium and marketplace monetization were exploratory. The cohort sets no capacity target or user ceiling. Provider costs can precede revenue. Review feedback, usage, costs and funding before settling terms. Pricing, activation timing, free duration, lifetime eligibility and production costs are open. There is no dedicated experiment or billing authorization.

**[D84 · Progressive caching](#d84--progressive-workload-driven-caching) · Owner-confirmed.** Repeated reads can waste work. Storage alone may repeat computation, while a distributed cache from day one adds cost and security obligations. Improve PostgreSQL queries and indexes and use existing SQLite first. Bound local caches where justified. Copies can diverge or expose revoked data. [E73](TECH_STACK.md#step-10-experiments) compares uncached and bounded operation, including isolation, invalidation and fallback. It grants no authority to add shared Redis. Revisit measured repetition, sustained database pressure or coordination problems after optimization. Redis and Valkey stay deferred pending multi-process need, demonstrated benefit, security review and separately approved resources.

**[D94 · Real-time voice](#d94--hybrid-adaptive-real-time-voice-architecture) · Owner-confirmed.** Interruptible speech must work across variable devices and networks. WebSocket-only audio needs buffering and flow control. WebRTC-first adds signaling, relay and integration costs. Use AVAudioEngine on macOS, AudioRecord on Android, capable local processing and WebSocket-first remote audio. Keep WebRTC conditional on provider needs or evidence. Revisit native compatibility, provider constraints, measured experience and cost. [E83](TECH_STACK.md#step-10-experiments) builds on E26 and E49. Latency, echo, permissions and interruption behavior remain untested. Models, codecs and SDKs are open. Only safe authorized preparation can proceed on partial speech. Corrections invalidate obsolete plans and approvals. Report actual or uncertain outcomes accurately.

## Personalization and existing decisions

**Owner-approved strategic interpretation.** This cross-reference applies the original records to the [everyday examples](REQUIREMENTS.md#personalization-scenarios). Individual classifications in the [decision register](#step-19-decision-register) stand. There is no new numbered choice, adoption or change to an existing decision.

| Governing records | Existing boundary | Implication for a possible design |
|---|---|---|
| D01, D04–D07, D18–D19, D21, D27, D32 | One general agent can use authorized integrations and eligible local or cloud execution. Resource limits govern simultaneous work. | Compare independent permitted offers in parallel. A missing local source stays visible and queued where required. No arbitrary assignment cap or surveillance. |
| [D35](#d35--adaptive-risk-based-autonomy), D34, D62 | Trusted policy allows scoped low-risk work and requires appropriate approval for sensitive operations. | A usual purchase may inform a shortlist. It grants no spending authority. Changing the address invalidates the old approval. |
| D24, D36–D37, D89, D92 | One coordinator uses deterministic logic and selectively delegated work, subject to plugin trust and isolation in the modular monolith. | A model may extract the travel goal. Check fare arithmetic, grants and hard limits independently. A tool cannot authorize another tool. |
| [D38](#d38--hybrid-personal-memory), D06, D78 | Authorized preference, episode, semantic and workflow retrieval can personalize without continuous retraining. | A repeated low fare is weaker evidence than an explicit exam-day priority. A client’s tone or a family meal preference stays in context. |
| [D39](#d39--data-specific-synchronization), D23, D77, D80 | Shared claims have cloud authority. Transfer and retrieval depend on source, scope and policy. | Keep a local-only study note and its embedding local. Reconcile permitted checkpoints, newer corrections and revocations before resuming elsewhere. |
| [D81](#d81--data-specific-memory-lifecycle-and-user-control), D79 | Memory follows purpose, permission, relevance, inspection, correction, export where permitted, deletion and disablement. | NF27 concerns active retrieval within 60 seconds of confirmation. Distinguish excluded memories, unconfirmed devices, physical cleanup and backup expiry. Preserve NF62–NF64. |
| [D43](#d43--hybrid-full-duplex-streaming-voice), D66, D94 | Interruptible streaming allows safe early work. Corrections invalidate obsolete approvals. | F95 can start an eligible lookup. Under F96, stop obsolete steps and disclose an order that already went through. Recording an interruption proves no rollback. |
| [D54](#d54--internationalization-ready-adaptive-multilingual-architecture), D52–D53 | Interface, voice input, conversation, spoken output and regional settings remain independent. | Hinglish revision and English exam practice are examples pending language support. Formatting changes preserve amounts, scheduled instants, recurrence and schedule zone. F69 handles explicit schedule edits. |
| D58, D60, D65–D66, D69, D93, D95 | Durable history, reconciliation, risk-aware compensation, authorized updates and privacy-aware evaluation apply across execution paths. | F29 admits work. F33 needs evidence of the actual requested effect. An invoice reminder, a sent message and a posted payment are distinct. |

**Questions for separate review.** How should the user mark a preference as temporary, confirmed or specific to another beneficiary? How should conflicts, quote validity, ties, equivalent products and minimum evidence vary by domain? Which provider agreements permit comparison, status monitoring or execution? Which changes should trigger a fresh alert, and how should suggestions expire? What evidence suffices for delivery, credit or cancellation when provider records disagree? Keep [group cancellation and post-deletion evidence](REQUIREMENTS.md#proposed-review-list) open. The [opportunity map](ROADMAP.md#personalization-opportunities) does not schedule these choices.
