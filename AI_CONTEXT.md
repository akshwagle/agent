# Project context — Universal Cross-Device Personal AI Agent

## Stable project goal

Build one personal agent for anyone losing time switching apps and repeating work. It understands natural-language instructions, selects eligible models and coordinates authorized tasks across macOS, Android and cloud services.

Students could plan study sessions from email and calendars. Developers could connect bug reports to project files. Core capabilities include cross-device continuity, interruptible real-time voice, parallel execution, scheduling, authorized memory and contextual suggestions.

### Background and evidence

Demand, time savings and willingness to pay remain unmeasured.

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

[Step 20](docs/PROGRESS.md#2026-12-27--step-20-formal-owner-approval) is the latest formally approved milestone. Documentation approval leaves decision statuses and unresolved proposals unchanged. Planning only, without application files. There are 98 functional and 67 non-functional requirements and 95 decision records. All 84 experiments, 18 release scenarios and 15 supplementary journey specifications remain unexecuted.

## Current task and authorization

**Steps 01–20 are complete and formally approved. [Step 21](docs/ROADMAP.md#step-21--create-the-first-git-commit) is in progress.** The [Stage D handoff](docs/PROGRESS.md#2026-12-27--prepare-the-stage-d-commit-candidate) records the owner’s privacy choices and disclosure review. The project owner must personally review the final staged diff and the [teammate findings](docs/PROGRESS.md#findings-and-follow-up) before separately authorizing the first local commit.

Earlier assessment assignments are historical. No commit has been created. Remote connection, pushing and publication each require separate authorization. Do not implement, change decisions, install dependencies, run experiments, contact providers, provision infrastructure or spend.

## Pending verification and open questions

[Six proposed verification extensions](docs/REQUIREMENTS.md#data-model-verification-gaps-for-owner-review) concern the approved conceptual data model. [Group cancellation and post-deletion evidence retention](docs/REQUIREMENTS.md#proposed-review-list), [Calendar reconciliation and MCP token audiences](docs/ARCHITECTURE.md#architecture-verification-coverage), [BullMQ PostgreSQL coverage outside E47](docs/TECH_STACK.md#existing-experiments-and-proposed-review-gaps) and [incomplete provider pagination](docs/TECH_STACK.md#step-14-journey-evidence) remain unresolved.

[Physical admission indexes and canonical fingerprints](docs/ARCHITECTURE.md#open-schema-questions), [cross-device discovery](docs/PROGRESS.md#assessment-and-open-questions) without a submission key or task ID and [deployment qualifications](docs/TECH_STACK.md#open-decisions) remain open. Reject conflicting key reuse. Empty history cannot prove rollback.

## Authoritative reading path

[README](README.md), [assistant rules](AGENTS.md), [requirements](docs/REQUIREMENTS.md), [architecture](docs/ARCHITECTURE.md), [technology qualifications](docs/TECH_STACK.md), [engineering practices](docs/BEST_PRACTICES.md), [decisions](docs/DECISIONS.md), [roadmap](docs/ROADMAP.md) and [progress](docs/PROGRESS.md). Approved sources govern. Report conflicts.

## Handover

[Step 21 · Stage D · 2026-12-27 IST](docs/PROGRESS.md#2026-12-27--prepare-the-stage-d-commit-candidate). Await owner review and explicit commit authorization. Reverify any changed candidate before committing.
