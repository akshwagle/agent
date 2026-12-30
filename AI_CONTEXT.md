# Project context — Universal Cross-Device Personal AI Agent

## Stable project goal

Build one personal agent for anyone losing time switching apps and repeating work. It understands natural-language instructions, selects eligible models and coordinates authorized tasks across macOS, Android and cloud services.

Students could plan study sessions from email and calendars. Developers could connect bug reports to project files. Core capabilities include cross-device continuity, interruptible real-time voice, parallel execution, scheduling, authorized memory and contextual suggestions.

### Personalization and everyday outcomes

The owner wants people to specify an outcome without having to name every app or repeat relevant context. Use only authorized tasks, connected data, prior interactions and feedback. Keep a confirmed preference distinct from an inferred habit, a temporary request and a mandatory constraint. A current, explicit instruction takes priority over an older preference within policy. Check who the task is for, the workspace and the occasion. Ask only about material ambiguity. Never save a one-off choice by default.

For chicken biryani above 4.5 within ₹250, first exclude a 4.5 rating and a ₹265 total. A 4.6 option at ₹240 could qualify after checking portion, address, diet, availability, fees and immediate discounts. Compare only permitted equivalents. Explain source gaps, rank by the person’s priorities, reprice changes, obtain fresh approval and verify placement separately from payment or delivery. These are synthetic figures.

Suggestions about a deadline, unanswered message, repeated workflow or household repair should be relevant, configurable and dismissible. Respect quiet settings and stop stale or repeated prompts. A pattern never authorizes a send or purchase. Honor memory inspection, correction, deletion, disablement and local-only choices. Do not monitor unrelated activity.

Use the [scenario boundaries](docs/REQUIREMENTS.md#personalization-scenarios), [existing design](docs/ARCHITECTURE.md#personalized-task-execution), [provider evidence](docs/TECH_STACK.md#personalization-feasibility), [decision interpretation](docs/DECISIONS.md#personalization-and-existing-decisions) and [permanent engineering convention](docs/BEST_PRACTICES.md#designing-for-personalization).

### Background and evidence

Demand, time savings and willingness to pay remain unmeasured.

### Competitive context

OpenClaw and OpenAI Dots are direct competitors. Both already coordinate tools, background tasks, memory and voice. Potential differences include independent phone execution, joint model and device selection, granular memory controls, trusted app matching, verifiable outcomes, privacy enforcement and safe voice corrections. Onboarding affects all seven.

Use the [official evidence](docs/TECH_STACK.md#official-competitive-source-register) and [coverage map](docs/REQUIREMENTS.md#competitive-traceability). Recheck current sources and validate behavior before making comparative claims. Refinements beyond approved requirements remain proposals. The [12 comparisons](docs/ROADMAP.md#proposed-competitive-evaluation) are documented proposals with zero runs.

## Release and commercial constraints

One AI-assisted developer has a one-month internal milestone. Initial development and internal testing each have a ₹0 budget. The [27 proposed Must items](docs/ROADMAP.md#must-have) need day-30 feasibility review. Public launch requires the [complete agreed experience](docs/ROADMAP.md#later-versions-and-public-launch-v10).

[D70](docs/DECISIONS.md#d70--introductory-access-and-future-subscriptions) anticipates free introductory access for the first 500 users, then subscriptions. This cohort sets no capacity target. Personal API keys are optional. Spending credits requires consent. Implementation and paid infrastructure each require owner authorization.

[D21](docs/DECISIONS.md#d21--unlimited-task-assignment-with-resource-aware-execution-td04) sets no arbitrary daily assignment cap. Check authorization, risk, safety, capabilities, device availability, resources and budgets at admission and execution. [Bound concurrency](docs/DECISIONS.md#d61--adaptive-task-concurrency), respect dependencies, queue work visibly and fairly, and allow safe cancellation.

## Technical direction and qualifications

- **Native clients.** Swift, SwiftUI, AppKit where needed and URLSession on macOS. Kotlin, Jetpack Compose, Material 3 and Ktor Client with OkHttp on Android. Provisional minima are macOS 14 Sonoma and Android 12 (API 31). Validate security, dependencies and hardware, including eligible Intel and Apple Silicon Macs.
- **Website and backend.** Astro, TypeScript and Tailwind CSS for public pages. Keep private controls native. Use TypeScript, Node.js, Hono, Zod and OpenAPI in a modular monolith with selective workers.
- **Data.** Local PostgreSQL for development, Aiven PostgreSQL for managed hosting. Aiven Free is a conditional development candidate. Supabase is excluded. Use Drizzle ORM, Drizzle Kit, node-postgres, full-text search, pgvector and adaptive local retrieval. SQLite uses GRDB on macOS and Room on Android.
- **Delivery.** REST for recovery, authenticated WebSockets for live updates and workload-specific streaming. Exact WebSocket adapters remain candidates. pg-boss is selected for durable jobs. Transaction adapter compatibility is unverified. The owner confirmed selective container evaluation. Docker Compose remains a candidate.
- **Voice.** [D94](docs/DECISIONS.md#d94--hybrid-adaptive-real-time-voice-architecture) selects AVAudioEngine on macOS, AudioRecord on Android and WebSocket-first remote audio. WebRTC is conditional on provider requirements or measured benefit. Speech models, codecs and SDKs remain open.

## Architecture and trust boundaries

Clients access cloud PostgreSQL through the backend only. Recheck identity, device, workspace, grants and risk-based approvals before actions. Prefer authorized APIs, MCP and plugins. GUI automation requires permission. Models and plugins cannot grant access. Respect memory provenance, local-only data and user-controlled synchronization. Wake listening requires opt-in. Ambiguous speech cannot authorize consequential actions. Corrections invalidate superseded approvals.

Eligible cloud work can continue while a Mac sleeps. Queue steps requiring unavailable resources. Capable offline devices may perform authorized local work. Distinguish pending, stale and verified state. [Task acceptance](docs/ARCHITECTURE.md#lost-response-and-duplicate-submission-recovery) cannot prove an external effect. Reconcile uncertain outcomes before retrying.

## Current verified status

**30 December 2026 IST.** The [strategy approval](docs/PROGRESS.md#2026-12-30--reference-driven-development-strategy-approval) makes the [development convention](docs/BEST_PRACTICES.md#reference-driven-development) and [assistant instruction](AGENTS.md#reference-driven-development) permanent. The six external components remain research candidates.

**2026-12-28 IST.** The owner confirmed the published 21-step foundation. Local HEAD and the local origin/main reference both identify `adbe23120c0da283791347ea2af48f708516128d` at review. The [owner approval](docs/PROGRESS.md#2026-12-28--competitive-analysis-approval) supersedes the pending review label in the dated research snapshot. The Stage D handoff below and in AGENTS.md is historical.

### Historical status before the foundation commit

[Step 20](docs/PROGRESS.md#2026-12-27--step-20-formal-owner-approval) is the latest formally approved milestone. Documentation approval leaves decision statuses and unresolved proposals unchanged. Planning only, without application files. There are 98 functional and 67 non-functional requirements and 95 decision records. All 84 experiments, 18 release scenarios and 15 supplementary journey specifications remain unexecuted.

## Current task and authorization

**Personalization and real-world task intelligence - Documentation and permanent development conventions approved by project owner. The approved technology stack, architecture, requirements and development priorities remain unchanged. Domain-specific enhancements, external integration adoption, application implementation and verification experiments remain pending.**

The [30 December 2026 approval](docs/PROGRESS.md#2026-12-30--personalization-and-real-world-task-intelligence-approval) makes the [personalization review](AGENTS.md#personalization-review) permanent alongside reference-driven development. The 18 journeys are design illustrations. The [evaluation methodology](docs/BEST_PRACTICES.md#measuring-user-effort) guides future validation and adds no experiment or target.

**Competitive analysis — Documentation approved by project owner. Application implementation and competitive validation remain pending.**

**Reference-driven development strategy — Documentation and permanent development conventions approved by project owner. The approved technology stack and architecture remain unchanged. External-component adoption, application implementation and verification experiments remain pending.**

Wait for a separate owner assignment before preparing the focused implementation plan for the [first coding milestone](#handover). Do not start planning or coding now. Installation, external adoption, trials, staging, commits and publication remain unauthorized.

### Earlier Stage D authorization

**Steps 01–20 are complete and formally approved. [Step 21](docs/ROADMAP.md#step-21--create-the-first-git-commit) is in progress.** The [Stage D handoff](docs/PROGRESS.md#2026-12-27--prepare-the-stage-d-commit-candidate) records the owner’s privacy choices and disclosure review. The project owner must personally review the final staged diff and the [teammate findings](docs/PROGRESS.md#findings-and-follow-up) before separately authorizing the first local commit.

Earlier assessment assignments are historical. No commit has been created. Remote connection, pushing and publication each require separate authorization. Do not implement, change decisions, install dependencies, run experiments, contact providers, provision infrastructure or spend.

## Pending verification and open questions

[Six proposed verification extensions](docs/REQUIREMENTS.md#data-model-verification-gaps-for-owner-review) concern the approved conceptual data model. [Group cancellation and post-deletion evidence retention](docs/REQUIREMENTS.md#proposed-review-list), [Calendar reconciliation and MCP token audiences](docs/ARCHITECTURE.md#architecture-verification-coverage), [BullMQ PostgreSQL coverage outside E47](docs/TECH_STACK.md#existing-experiments-and-proposed-review-gaps) and [incomplete provider pagination](docs/TECH_STACK.md#step-14-journey-evidence) remain unresolved.

[Physical admission indexes and canonical fingerprints](docs/ARCHITECTURE.md#open-schema-questions), [cross-device discovery](docs/PROGRESS.md#assessment-and-open-questions) without a submission key or task ID and [deployment qualifications](docs/TECH_STACK.md#open-decisions) remain open. Reject conflicting key reuse. Empty history cannot prove rollback.

## Authoritative reading path

[README](README.md), [assistant rules](AGENTS.md), [requirements](docs/REQUIREMENTS.md), [architecture](docs/ARCHITECTURE.md), [technology qualifications](docs/TECH_STACK.md), [engineering practices](docs/BEST_PRACTICES.md), [decisions](docs/DECISIONS.md), [roadmap](docs/ROADMAP.md) and [progress](docs/PROGRESS.md). Approved sources govern. Report conflicts.

## Handover

**[First coding milestone](docs/ROADMAP.md#feature-reference-map).** Minimal TypeScript and Hono backend with a health-check endpoint and automated verification using the approved stack. Identity, authentication, device pairing and permission management follow that foundation. Preserve the feature-by-feature learning workflow and [existing roadmap](docs/ROADMAP.md#30-day-schedule).

For each authorized feature, start with the approved requirements, stack and boundaries. Use the [reference register](docs/TECH_STACK.md#engineering-reference-and-reuse-register) to compare original work with licensed reuse, adaptation, integration or deferral. Propose a measurable user benefit and obtain plan approval before coding. Explain the code, verify behavior, document the evidence and present the diff for separate Git review.

### Historical pre-commit handover

[Step 21 · Stage D · 2026-12-27 IST](docs/PROGRESS.md#2026-12-27--prepare-the-stage-d-commit-candidate). Await owner review and explicit commit authorization. Reverify any changed candidate before committing.
