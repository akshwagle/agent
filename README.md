# Universal Cross-Device Personal AI Agent

One user. One personal AI agent. Multiple devices and an expandable ecosystem of applications.

People across professions spend time switching between applications, reconciling disconnected information and repeating digital tasks. They may also be unable to access local work while away from their laptops. This project proposes a unified agent that understands a user's intent, combines authorized application context, and performs tasks across macOS, Android and cloud services. Developers, freelancers and startup teams are examples, not the exclusive audience.

## Everyday assistance

The aim is to let someone describe the result they need while the agent handles the permitted work across apps. “Get me to college before 9 AM within ₹250” calls for a check of pickup time, the last walk and the full fare. On exam day, arriving with time to spare might matter more than the cheapest ride. A family outing might depend on a working lift at every transfer. For a freelancer, the useful result might be knowing whether an invoice has actually been paid.

The planned experience serves students, workers, business owners, families, older adults and people with disabilities. People should be able to review a recommendation, change one detail, decline a purchase or resume on another device using accessible voice, text, touch and keyboard controls. Where a source is unavailable, the agent should say what it could verify and what still needs the user.

The [18 journeys](docs/REQUIREMENTS.md#personalization-scenarios) illustrate the intended experience. No application or live ordering service has been implemented. See the [execution walkthroughs](docs/ARCHITECTURE.md#personalized-task-execution), [provider restrictions](docs/TECH_STACK.md#personalization-feasibility) and [approved evaluation guidance](docs/BEST_PRACTICES.md#measuring-user-effort).

## Product status

**Personalization and real-world task intelligence - Documentation and permanent development conventions approved by project owner. The approved technology stack, architecture, requirements and development priorities remain unchanged. Domain-specific enhancements, external integration adoption, application implementation and verification experiments remain pending.**

The [owner approval](docs/PROGRESS.md#2026-12-30--personalization-and-real-world-task-intelligence-approval) covers the examples and engineering conventions. The [next assignment](AI_CONTEXT.md#current-task-and-authorization) awaits separate instructions.

**Reference-driven development strategy — Documentation and permanent development conventions approved by project owner. The approved technology stack and architecture remain unchanged. External-component adoption, application implementation and verification experiments remain pending.**

**Competitive analysis — Documentation approved by project owner. Application implementation and competitive validation remain pending.**

The project owner confirmed completion of all 21 foundation milestones and publication of the [foundation commit](https://github.com/akshwagle/agent/commit/adbe23120c0da283791347ea2af48f708516128d). This repository contains planning documents only. The [approval record](docs/PROGRESS.md#2026-12-28--competitive-analysis-approval) covers the research and proposed validation plan. See the [current handoff](AI_CONTEXT.md#current-task-and-authorization) for authorization.

### Historical status at the pre-commit review

[Step 20 — Keep PROGRESS.md current](docs/PROGRESS.md#2026-12-27--step-20-formal-owner-approval) is the latest approved milestone. **Completed — Documentation approved by project owner. Implementation and verification experiments remain pending.** The project contains planning documents only. No application has been implemented. All 84 experiments and the 15 supplementary journey specifications remain unexecuted.

The [Step 19 decision audit](docs/DECISIONS.md#step-19-decision-register) covers D01–D95. All 14 documentation checks passed, including the [independent decision defence](docs/PROGRESS.md#step-19--independent-decision-defence-evaluation).

The [Step 20 evaluation](docs/PROGRESS.md#2026-12-27--evaluate-the-step-20-handoff) records all 14 documentation checks as passed, including independent handoff validation (S20-12). [Step 21](docs/ROADMAP.md#step-21--create-the-first-git-commit) is in progress. The independent teammate assessment passed and the coordinator evaluated the findings. The owner confirmed the privacy choices. The [Stage D candidate](docs/PROGRESS.md#2026-12-27--prepare-the-stage-d-commit-candidate) awaits the owner’s review of the full staged diff and separate authorization for the first local commit. No commit or publication has occurred.

A [worked Android journey](docs/ARCHITECTURE.md#step-14-complete-user-journey) shows how a user could turn authorized Slack messages into verified Calendar entries while their Mac is unavailable. The design also supports parallel tasks, scheduling, interruptible voice, user-controlled memory and permission-aware integrations across professions. Compare the [acceptance specifications](docs/REQUIREMENTS.md#step-14-journey-acceptance-specifications) with the [provider evidence and limitations](docs/TECH_STACK.md#step-14-journey-evidence).

## Competitive positioning

A cross-device personal AI agent designed to coordinate phones, computers, cloud services and multiple AI models through permission-controlled integrations, with user-configurable execution and personal data policies.

OpenClaw and OpenAI Dots already support substantial delegated work. Our design aims to let people finish eligible tasks on a disconnected device, correct an individual memory and verify what a connected service actually changed. The [detailed comparison](docs/TECH_STACK.md#capability-comparison) and [proposed evaluation](docs/ROADMAP.md#proposed-competitive-evaluation) distinguish documented overlap from untested opportunities.

For the [approved development workflow](docs/PROGRESS.md#2026-12-30--reference-driven-development-strategy-approval), see the [feature reference map](docs/ROADMAP.md#feature-reference-map), [reuse register](docs/TECH_STACK.md#engineering-reference-and-reuse-register) and [engineering review steps](docs/BEST_PRACTICES.md#reference-driven-development).

## Start here

1. **Quick orientation.** Start with this README, then read [assistant rules](AGENTS.md), [current handoff](AI_CONTEXT.md), [latest progress](docs/PROGRESS.md) and [delivery scope](docs/ROADMAP.md). Earlier approval entries record what was known at that milestone.
2. **Engineering work.** Trace [required behavior](docs/REQUIREMENTS.md) to the [design](docs/ARCHITECTURE.md), [decision rationale](docs/DECISIONS.md), [technology evidence](docs/TECH_STACK.md) and [engineering practices](docs/BEST_PRACTICES.md). Use the [topic routes](#find-a-topic) for a specific question.
3. **Full handoff.** Read all ten files in that order. Follow the applicable instructions throughout. Confirm the current authorization before changing anything.

## Document ownership and maintenance

The project owner controls product scope, technology choices and formal approvals. The maintainer below keeps the document current. An assistant may draft proposals and maintain documents within the authorized task. The [maintenance workflow](AGENTS.md#documentation-workflow) explains when to change a file and how to record evidence.

| Document | Question answered | Authoritative content | Maintainer | Update trigger |
|---|---|---|---|---|
| [README.md](#product-status) | Where do I start? | Overview, navigation and verified setup entry points | Owner | Significant milestone or verified setup change |
| [AGENTS.md](AGENTS.md) | How must assistants work? | Instructions, boundaries and review rules | Owner | Authorized workflow change |
| [AI_CONTEXT.md](AI_CONTEXT.md) | What can I work on now? | Current task, constraints and next action | Assistant under owner direction | Task, authorization or milestone changes |
| [docs/PROGRESS.md](docs/PROGRESS.md) | What actually happened? | Work, approval history, checks, limitations and blockers | Contributor doing the work | Work completed or evidence recorded |
| [docs/ROADMAP.md](docs/ROADMAP.md) | What is planned for each release? | Priorities, dependencies, Must items, release scenarios and gates | Owner | Approved plan or priority change |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | What must users be able to do? | Behavior, quality targets, acceptance criteria, traceability and identified proposals | Owner | Approved requirement change or authorized clarification and test review |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How should it work? | Components, data authority, journeys, diagrams and recovery | Owner as architect | Approved design change or authorized design proposal |
| [docs/DECISIONS.md](docs/DECISIONS.md) | Why was this choice made? | Alternatives, rationale, trade-offs, recorded status and reconsideration conditions | Owner | Significant proposal, approval or superseding decision |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | What is selected and what needs proof? | Layer inventory, comparisons, dated sources, qualifications and experiment definitions | Owner as engineer | Research, qualification or approved selection changes |
| [docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md) | How do we implement and check changes? | Engineering conventions, review practices and verified development commands | Owner as engineer | Convention changes or commands are verified |

## Find a topic

### Task admission

Start with [F29 · Create an executable task](docs/REQUIREMENTS.md#e-planning-and-execution) and [J14-R05–J14-R08 · submission recovery](docs/REQUIREMENTS.md#submission-persistence-and-recovery). Follow the [admission and dispatch rules](docs/ARCHITECTURE.md#transaction-and-dispatch-rules), [logical records](docs/ARCHITECTURE.md#d--planning-and-execution) and [atomic updates](docs/ARCHITECTURE.md#atomic-changes-and-recovery). Review [D60 · idempotency](docs/DECISIONS.md#d60--idempotency-and-external-reconciliation), [D65 · task history](docs/DECISIONS.md#d65--task-lifecycle-and-state-management) and [supporting evidence](docs/TECH_STACK.md#research-d60). Check pending [E43 and E52](docs/TECH_STACK.md#step-08-experiments), [E58](docs/TECH_STACK.md#step-09-experiments) and [latest progress](docs/PROGRESS.md).

### Personal memory deletion

Locate [NF27 · Privacy and memory](docs/REQUIREMENTS.md#e-privacy-and-memory). Follow [retrieval and deletion](docs/ARCHITECTURE.md#memory-retrieval-and-deletion), [D81 · memory lifecycle](docs/DECISIONS.md#d81--data-specific-memory-lifecycle-and-user-control) and [D79 · backups](docs/DECISIONS.md#d79--hybrid-backups-and-privacy-aware-recovery). Check [offline and restore limits](docs/ARCHITECTURE.md#retention-revocation-and-recovery) against [pending E65, E66, E69 and E70](docs/TECH_STACK.md#step-09-experiments).

### Technology selection

For PostgreSQL, start with the [database selection](docs/TECH_STACK.md#database-technology-stack) and [D71](docs/DECISIONS.md#d71--relational-postgresql-with-selective-jsonb). Review [Matrix 05](docs/TECH_STACK.md#matrix-05--primary-database) and the [official database evidence](docs/TECH_STACK.md#research-d71). Distinguish [D72 · managed and local roles](docs/DECISIONS.md#d72--aiven-postgresql-and-local-postgresql) from [free-plan limitations](docs/TECH_STACK.md#research-d72) and [pending E53 and E54](docs/TECH_STACK.md#step-09-experiments).

### Release boundary

Compare the [one-month demonstrator](docs/ROADMAP.md#first-release--one-month-internal-demonstration), [27 Must items](docs/ROADMAP.md#must-have) and [18 release scenarios](docs/ROADMAP.md#release-acceptance-tests) with [D17 · internal milestones](docs/DECISIONS.md#d17--internal-milestones-and-public-scope), the [complete public launch gates](docs/ROADMAP.md#later-versions-and-public-launch-v10) and [D70 · introductory access](docs/DECISIONS.md#d70--introductory-access-and-future-subscriptions).

### Current project status

Check the [Step 20 approval](docs/PROGRESS.md#2026-12-27--step-20-formal-owner-approval), [current milestone](docs/ROADMAP.md#step-21--create-the-first-git-commit), [pending experiments and open questions](AI_CONTEXT.md#pending-verification-and-open-questions), [authorized next action](AI_CONTEXT.md#current-task-and-authorization) and [Stage D disclosure review and current checks](docs/PROGRESS.md#2026-12-27--prepare-the-stage-d-commit-candidate). The latest entry is first.

## Technology overview

Start with [layer responsibilities](docs/TECH_STACK.md#step-06-layer-responsibilities). Read [Step 05 research](docs/TECH_STACK.md#evidence) and [Step 06 evidence](docs/TECH_STACK.md#step-06-evidence) in their historical context. [Weighted comparisons](docs/TECH_STACK.md#step-11-alternative-evaluation) and the [tool register](docs/TECH_STACK.md#step-10-additional-tool-justification) distinguish alternatives from selections. Formal choices and their status live in the decision log, including [backend](docs/DECISIONS.md#step-08--choose-a-backend), [database](docs/DECISIONS.md#step-09--database-technology-architecture-and-management) and [additional tools](docs/DECISIONS.md#step-10--justify-additional-tools).

### Database direction

Use relational PostgreSQL with selective JSONB, local PostgreSQL for development and Aiven as the managed provider. Its free plan still needs qualification. Supabase is excluded. The backend uses Drizzle ORM, Drizzle Kit, node-postgres and restricted roles with row-level security. PostgreSQL full-text search and pgvector support authorized cloud memory retrieval.

Native apps use SQLite through GRDB.swift on macOS and Room on Android. Only permitted records synchronize through the backend. Local-only data and its embeddings stay on device.

Review the [conceptual model](docs/ARCHITECTURE.md#step-13-conceptual-data-model), [lost-response example](docs/ARCHITECTURE.md#worked-records-for-slack-and-google-calendar), [modelling evidence](docs/TECH_STACK.md#step-13-data-modelling-evidence) and [traceability](docs/REQUIREMENTS.md#step-13-data-model-traceability). Check the [database architecture](docs/ARCHITECTURE.md#database-architecture), [selected stack](docs/TECH_STACK.md#database-technology-stack), [official evidence](docs/TECH_STACK.md#step-09-evidence) and [pending checks](docs/TECH_STACK.md#step-09-experiments).

### Backend direction

One modular monolith will use TypeScript on Node.js with Hono at the HTTP boundary, Zod runtime validation, OpenAPI contracts, compatible JSON Schema and RFC 9457 HTTP errors. Direct services handle simple authorized operations. The agent pipeline coordinates sensitive, scheduled, long-running and multi-step work. Trusted policy applies to both paths.

PostgreSQL will support shared task records, execution and audit history and the pg-boss queue. Workers must recheck permissions, cancellation and prior effects. Acceptance or queue completion alone cannot establish an external result. Pino and OpenTelemetry cover diagnostics. Vitest and Hono request tests form part of the planned backend verification.

Review the [technology choices](docs/TECH_STACK.md#backend-technology-stack), [research](docs/TECH_STACK.md#step-08-evidence), [request paths](docs/ARCHITECTURE.md#backend-architecture), [failure scenarios](docs/ARCHITECTURE.md#backend-failure-scenarios) and [planned experiments](docs/TECH_STACK.md#step-08-experiments).

### Frontend direction

| Surface | Selected direction | Validation still needed |
|---|---|---|
| macOS | Swift, SwiftUI, AppKit where needed, URLSession. Dashboard, menu bar, floating voice, shortcuts and notifications. | Provisional macOS 14 Sonoma minimum. Verify security, dependencies, Intel and Apple Silicon configurations. |
| Android | Kotlin, Jetpack Compose, Material 3, Ktor Client with the OkHttp engine. Dashboard, voice and supported quick access. | Provisional Android 12 (API 31) minimum. Verify physical devices, background behavior and permissions. |
| Public website | Astro, TypeScript, Tailwind CSS and custom Astro components. Generate static pages with selective interactivity. | Accessibility, content, installation, hosting and release integrity. |

The native command center combines conversation and management in authorized workspaces. Feature-based MVVM and unidirectional data flow keep presentation separate from trusted authorization. [F97 and F98](docs/REQUIREMENTS.md#q-frontend-continuity-and-preferences) cover consistent task state across surfaces and independent language and regional preferences. D94 selects WebSocket-first remote audio. The exact media implementation still requires qualification.

Review the [frontend technology stack](docs/TECH_STACK.md#frontend-technology-stack), [official evidence](docs/TECH_STACK.md#step-07-evidence), [experiments](docs/TECH_STACK.md#step-07-experiments), [native screens](docs/ARCHITECTURE.md#native-application-screens), [public pages](docs/ARCHITECTURE.md#public-website-screens) and [interface states](docs/ARCHITECTURE.md#interface-states). These plans preserve the 27 month-one Must items and 18 release scenarios.

## Setup and verification

No installation, build, run or test command has been verified. Add commands here only after they work in the documented environment. Keep [development procedures](docs/BEST_PRACTICES.md#verification) and [actual results](docs/PROGRESS.md) together through links. Before any separately authorized commit, inspect Git status, all ten files for secrets, personal information and contradictions, and the complete staged diff. The local repository uses `main`. Review `git status` and `git --no-pager diff --cached` before the first commit. Connecting to a remote and pushing require separate owner authorization.

## Product and release boundaries

The two native clients share a modular monolithic backend. The design combines authorized model routing, hybrid storage, optional local AI and extensible MCP, API and plugin integrations. Eligible cloud work can continue independently of the laptop. Steps needing unavailable local resources stay queued. A capable device without internet may handle safe local work.

The planned voice experience lets the user speak, interrupt and correct the agent while it works. A clearly understood, independently authorized lookup can start while the user is still talking. A consequential action must wait for resolved intent and required approval. Corrections invalidate superseded instructions and approvals. The agent must report any effect that already occurred.

One developer plans to use AI assistance. Initial development and internal testing each have a ₹0 budget. The proposed 30-day V0.1 demonstration is internal. Development continues beyond the month. Users may assign tasks without an arbitrary daily count. Available resources govern concurrent execution and waiting work remains visible.

**Introductory access · D70.** The owner intends to offer the first 500 users free access, collect feedback and improve satisfaction before introducing subscriptions. Pricing, the free period and any lifetime eligibility remain undecided. The product has no predetermined user ceiling. Actual capacity and serving costs must be measured independently. Free customer access can still incur infrastructure costs. Usage analysis is planned. Billing is outside this milestone.

Public V1.0 requires the complete universal experience and [verified release gates](docs/ROADMAP.md) on every public channel. The official website will provide product information, downloads for both platforms, installation guides, release notes, documentation and applicable privacy and legal information. Private agent interaction and account and device management stay in the native apps initially. Controlled testing may precede release. Eligible stores follow website distribution. Website and installer hosting, signing, subscription terms, launch date, production infrastructure, AI providers and measured capacity remain open. Paid infrastructure needs explicit approval.
