# Requirements

[Personalization scenarios](#personalization-scenarios) illustrate outcomes, permissions and unresolved dependencies for 18 everyday requests.

[Competitive traceability](#competitive-traceability) maps opportunities to existing coverage and separates owner-review proposals.

**Step 10.** The owner formally approved [D84–D95](DECISIONS.md#step-10--justify-additional-tools) and the Step 10 documentation. The [additional verification mapping](#step-10-verification-mapping) uses existing requirements and acceptance criteria.

**Step 09 · Database architecture.** The owner formally approved [D71–D83](DECISIONS.md#step-09--database-technology-architecture-and-management) and the Step 09 documentation. The [verification mapping](#step-09-verification-mapping) relates these choices to F01–F98 and NF01–NF67 without amending any requirement or acceptance criterion. All database experiments remain untested.

## Historical Step 08 status

**Step 08 · Backend.** The owner accepted the [backend design](TECH_STACK.md#backend-technology-stack) and clarified the introductory offer in [D55–D70](DECISIONS.md). The owner approved the Step 08 documentation on 2026-12-27. The [verification mapping](#step-08-verification-mapping) uses the existing 98 functional and 67 non-functional requirements. All implementation and testing remain pending.

## Historical Step 07 status

**Step 07 · Frontend.** The owner approved [D44–D54](DECISIONS.md), [F97 and F98](#q-frontend-continuity-and-preferences) and [frontend acceptance cases](#step-07-acceptance-clarifications). These extend the full product. All existing numerical targets and internal priorities stand. All proposed checks remain unrun.

## Earlier scope records

**Step 06 · Current scope.** [D30–D43](DECISIONS.md) add [F95 and F96](#p-streaming-voice-interaction) and [supplemental acceptance cases](#step-06-acceptance-clarifications). All earlier requirements and numerical targets remain intact. The examples define proposed test procedures for confirmed behavior. All tests are unrun.

Step 05 preserves F01–F91 and NF01–NF67, adds [F92–F94](#o-model-access-and-data-placement) and [clarifies the existing acceptance cases](#step-05-acceptance-clarifications). The owner confirmed these directions in [D18–D29](DECISIONS.md). All software tests and [experiments](TECH_STACK.md#experiments) remain unrun. The [roadmap](ROADMAP.md) tracks the proposed internal scope separately.

## Problem

General-purpose users manage disconnected applications, devices and projects; current workarounds are manual app switching, individual assistants, remote access when available and separately configured automations. Frequency and impact have not been measured; time savings and demand are hypotheses. Developers are examples, not exclusive users. The owner wants a universal personal AI platform; no restricted public MVP.

## People and systems

| Actor | Trigger | Action | Observable result |
|---|---|---|---|
| End user | Need assistance | Assign voice/text task, authorize tools, review/stop actions | Task ID, status and result |
| Personal AI agent | Command/event | Plan, retrieve permitted context, execute and verify | Plan/clarification, outcome or limitation |
| Connected device | Authorized local work | Execute permitted operation; report capability | Device status and result |
| External application | Authorized connector call | Supply information or perform supported action | Provider data/record or error |
| Cloud execution system | Eligible queued/scheduled task | Execute independent cloud work | Dated outcome |
| Plugin developer | Integration ready | Submit/update compatible plugin | Review/publication status |
| Platform administrator | Plugin review or operational need | Review submissions and protect platform | Publication decision/audit; no default access to private user content |

Roles are responsibilities, not required separate management screens. Account management, plugin publishing and operational roles are supporting proposals.

## Functional requirements

One requirement per core action. Format: As actor, I want action so that I get the stated outcome. Given trigger/preconditions, when action occurs, then success result must be observed. The failure case must be checked separately. IDs preserve the earlier F01–F91 specification; individual features remain subject to the roadmap and feasibility. For each Fxx use test IDs T-Fxx-P (success) and T-Fxx-N (failure); test not yet run.


### A. Accounts and cross-device access

- **F01:** As User, I want to register an account so that one account and personal agent identity exist and confirmation appears.
  - Given: valid registration is submitted; when the action is attempted, then one account and personal agent identity exist and confirmation appears.
  - Failure case: invalid or duplicate input shows error and creates no duplicate.
- **F02:** As User, I want to sign in so that own account opens.
  - Given: valid credentials are supplied; when the action is attempted, then own account opens.
  - Failure case: invalid credentials denied without exposing account information.
- **F03:** As User, I want to customize agent name so that saved name appears on both devices.
  - Given: valid name submitted; when the action is attempted, then saved name appears on both devices.
  - Failure case: invalid name rejected and old name kept.
- **F04:** As User, I want to pair device so that device appears in connected list.
  - Given: authorized Android or Mac pairing completes; when the action is attempted, then device appears in connected list.
  - Failure case: unauthorized pairing rejected; no device added.
- **F05:** As User, I want to continue conversation so that existing messages/context appear.
  - Given: same account opens conversation on second device; when the action is attempted, then existing messages/context appear.
  - Failure case: sync error shows warning; history retained.
- **F06:** As User, I want to disconnect device so that device loses access and leaves active list.
  - Given: own registered device selected; when the action is attempted, then device loses access and leaves active list.
  - Failure case: another user's device cannot be disconnected.

### B. Voice and text

- **F07:** As User, I want to submit text command so that response or task appears.
  - Given: valid natural-language instruction entered; when the action is attempted, then response or task appears.
  - Failure case: empty instruction shows error and creates no task.
- **F08:** As User, I want to submit voice command so that recognized instruction is processed.
  - Given: supported speech captured with permission; when the action is attempted, then recognized instruction is processed.
  - Failure case: unclear speech requests repetition; no unintended action.
- **F09:** As User, I want to configure wake word so that agent activates.
  - Given: supported phrase configured and spoken in supported OS state; when the action is attempted, then agent activates.
  - Failure case: unsupported phrase rejected; previous setting kept.
- **F10:** As User, I want to receive spoken response so that response spoken.
  - Given: voice output enabled and response available; when the action is attempted, then response spoken.
  - Failure case: audio error leaves text accessible.
- **F11:** As User, I want to interrupt voice interaction so that interaction stops and state updates.
  - Given: active listening/speaking stopped; when the action is attempted, then interaction stops and state updates.
  - Failure case: already completed effects reported, not falsely undone.
- **F12:** As Agent, I want to clarify ambiguous instruction so that relevant clarification appears.
  - Given: consequential command lacks essential information; when the action is attempted, then relevant clarification appears.
  - Failure case: without answer, action remains unexecuted.

### C. Integration and marketplace

- **F13:** As User, I want to search integration catalog so that matching connectors displayed.
  - Given: known application search entered; when the action is attempted, then matching connectors displayed.
  - Failure case: unavailable app shows no results.
- **F14:** As User, I want to inspect integration permissions so that capabilities and requested access appear.
  - Given: catalog entry selected; when the action is attempted, then capabilities and requested access appear.
  - Failure case: missing mandatory permission data blocks install.
- **F15:** As User, I want to connect application so that connection appears active.
  - Given: valid authorization succeeds; when the action is attempted, then connection appears active.
  - Failure case: denied/failed authorization creates no active connection.
- **F16:** As User, I want to disconnect application so that future access blocked.
  - Given: own connection selected; when the action is attempted, then future access blocked.
  - Failure case: external revocation failure is reported; local access blocked.
- **F17:** As Agent, I want to discover MCP tools so that authorized capabilities listed.
  - Given: compatible service authorized; when the action is attempted, then authorized capabilities listed.
  - Failure case: incompatible/unavailable service displays error.
- **F18:** As Agent, I want to execute application operation so that verified external result recorded.
  - Given: supported authorized tool request issued; when the action is attempted, then verified external result recorded.
  - Failure case: unsupported/unauthorized action rejected; no false success.
- **F19:** As User, I want to reauthorize application so that access restored.
  - Given: expired authorization renewed successfully; when the action is attempted, then access restored.
  - Failure case: failure leaves connection restricted.
- **F20:** As User, I want to update plugin so that new version activated and shown.
  - Given: compatible update submitted; when the action is attempted, then new version activated and shown.
  - Failure case: failed update never activates partial installation.
- **F21:** As Plugin developer, I want to submit integration so that submission ID and review status appear.
  - Given: valid metadata and plugin submitted; when the action is attempted, then submission ID and review status appear.
  - Failure case: invalid submission shows errors and is not published.
- **F22:** As Administrator, I want to review integration so that approved listing discoverable or rejection reason shown.
  - Given: authorized reviewer approves or rejects submission; when the action is attempted, then approved listing discoverable or rejection reason shown.
  - Failure case: unauthorized reviewer cannot publish.

### D. Shared context

- **F23:** As Agent, I want to retrieve application information so that source data included in result.
  - Given: relevant authorized source requested; when the action is attempted, then source data included in result.
  - Failure case: unauthorized source not accessed; limitation shown.
- **F24:** As Agent, I want to combine application information so that consolidated result includes relevant relationships.
  - Given: related records exist in connected apps; when the action is attempted, then consolidated result includes relevant relationships.
  - Failure case: missing data disclosed rather than fabricated.
- **F25:** As User, I want to create project context so that project appears with task/memory references.
  - Given: valid project name supplied; when the action is attempted, then project appears with task/memory references.
  - Failure case: invalid name creates no record.
- **F26:** As User, I want to assign task to project so that task appears in project.
  - Given: own task and project selected; when the action is attempted, then task appears in project.
  - Failure case: unavailable/unauthorized project rejected.
- **F27:** As Agent, I want to identify conflicting information so that conflict presented for clarification.
  - Given: conflicting times/instructions are retrieved; when the action is attempted, then conflict presented for clarification.
  - Failure case: unresolved conflict blocks consequential action.
- **F28:** As User, I want to separate personal/professional context so that only authorized workspace data used.
  - Given: workspace selected and task run; when the action is attempted, then only authorized workspace data used.
  - Failure case: restricted other workspace data excluded.

### E. Planning and execution

- **F29:** As Agent, I want to create executable task so that unique task ID and status shown.
  - Given: supported command submitted; when the action is attempted, then unique task ID and status shown.
  - Failure case: unsupported command reports limitation.
- **F30:** As Agent, I want to decompose instruction so that identifiable subtasks and dependencies shown.
  - Given: multi-step command submitted; when the action is attempted, then identifiable subtasks and dependencies shown.
  - Failure case: missing input or uncertain dependency blocks affected step.
- **F31:** As Agent, I want to select tool so that authorized suitable tool selected.
  - Given: task requires supported capability; when the action is attempted, then authorized suitable tool selected.
  - Failure case: if none, task blocked or permitted alternative offered.
- **F32:** As Agent, I want to execute workflow so that operations run in dependency order and result returned.
  - Given: prerequisites satisfied; when the action is attempted, then operations run in dependency order and result returned.
  - Failure case: failed prerequisite blocks dependent operations.
- **F33:** As Agent, I want to verify completion so that task marked completed with evidence.
  - Given: external execution returns verifiable result; when the action is attempted, then task marked completed with evidence.
  - Failure case: uncertain or failed result marked unverified/partial/failed.
- **F34:** As User, I want to retry failed task so that new attempt runs without duplicating effects.
  - Given: recoverable failed task selected; when the action is attempted, then new attempt runs without duplicating effects.
  - Failure case: unsafe retry blocked with reason.
- **F35:** As User, I want to cancel task so that further cancellable work stops and status changes.
  - Given: running cancellable task selected; when the action is attempted, then further cancellable work stops and status changes.
  - Failure case: already completed effects accurately reported.

### F. Parallel execution

- **F36:** As User, I want to assign multiple tasks so that each task receives ID and status.
  - Given: multiple valid instructions submitted; when the action is attempted, then each task receives ID and status.
  - Failure case: invalid tasks identified without losing valid ones.
- **F37:** As Agent, I want to execute tasks concurrently so that execution timestamps overlap.
  - Given: independent tasks with sufficient resources submitted; when the action is attempted, then execution timestamps overlap.
  - Failure case: excess tasks visibly queued.
- **F38:** As Agent, I want to manage dependency so that step starts only after prerequisite succeeds.
  - Given: dependent step awaits prerequisite; when the action is attempted, then step starts only after prerequisite succeeds.
  - Failure case: failed prerequisite blocks step.
- **F39:** As User, I want to assign task while others run so that new task appears without cancelling others.
  - Given: new instruction submitted; when the action is attempted, then new task appears without cancelling others.
  - Failure case: capacity limit queues new task.
- **F40:** As User, I want to change task priority so that order updated subject to dependencies.
  - Given: valid priority set on pending task; when the action is attempted, then order updated subject to dependencies.
  - Failure case: invalid change rejected; order preserved.
- **F41:** As Agent, I want to coordinate conflicting operations so that operations serialized or safely coordinated.
  - Given: two tasks target same mutable resource; when the action is attempted, then operations serialized or safely coordinated.
  - Failure case: unresolved conflict blocks affected step.

### G. Personal memory and habits

- **F42:** As Agent, I want to remember preference so that stored and applied in relevant later interaction.
  - Given: explicit authorized preference provided; when the action is attempted, then stored and applied in relevant later interaction.
  - Failure case: outside memory permissions not stored.
- **F43:** As Agent, I want to retrieve interaction context so that history used in task.
  - Given: relevant authorized history exists; when the action is attempted, then history used in task.
  - Failure case: unavailable history identified; no invention.
- **F44:** As Agent, I want to learn from connected apps so that memory entry with authorized provenance created or updated.
  - Given: authorized relevant data available; when the action is attempted, then memory entry with authorized provenance created or updated.
  - Failure case: unauthorized source not collected.
- **F45:** As Agent, I want to identify recurring activity so that habit or optional automation suggestion appears.
  - Given: repeated authorized behaviour in test history; when the action is attempted, then habit or optional automation suggestion appears.
  - Failure case: insufficient evidence does not create confirmed preference.
- **F46:** As User, I want to view memories so that stored entries displayed.
  - Given: own memory list opened; when the action is attempted, then stored entries displayed.
  - Failure case: another user's memories inaccessible.
- **F47:** As User, I want to correct memory so that updated entry applied later.
  - Given: valid correction submitted; when the action is attempted, then updated entry applied later.
  - Failure case: invalid correction preserves entry.
- **F48:** As User, I want to delete memory so that removed from active retrieval.
  - Given: own memory selected for deletion; when the action is attempted, then removed from active retrieval.
  - Failure case: failed deletion not falsely confirmed.
- **F49:** As User, I want to disable memory so that no new persistent memories created.
  - Given: settings toggle saved; when the action is attempted, then no new persistent memories created.
  - Failure case: failed update reports actual state.

### H. Proactive intelligence

- **F50:** As Agent, I want to suggest upcoming activity so that contextual suggestion displayed.
  - Given: authorized relevant event exists; when the action is attempted, then contextual suggestion displayed.
  - Failure case: unavailable/unauthorized event produces no unsupported claim.
- **F51:** As Agent, I want to suggest automation so that optional suggestion appears.
  - Given: recurring activity detected; when the action is attempted, then optional suggestion appears.
  - Failure case: no activation without appropriate permission.
- **F52:** As User, I want to accept suggestion so that task or automation created.
  - Given: authorized suggestion accepted; when the action is attempted, then task or automation created.
  - Failure case: missing permissions block action.
- **F53:** As User, I want to dismiss suggestion so that dismissal and feedback recorded.
  - Given: suggestion dismissed; when the action is attempted, then dismissal and feedback recorded.
  - Failure case: dismissal does not execute proposed action.
- **F54:** As User, I want to disable proactive assistance so that new suggestions stop according to settings.
  - Given: setting saved; when the action is attempted, then new suggestions stop according to settings.
  - Failure case: failed update shows actual configuration.

### I. Device routing

- **F55:** As System, I want to detect availability so that online/unavailable status shown.
  - Given: registered device heartbeat or disconnect observed; when the action is attempted, then online/unavailable status shown.
  - Failure case: unknown status not shown as online.
- **F56:** As Agent, I want to route cloud task so that cloud task completes.
  - Given: cloud-compatible task with required services available and laptop off; when the action is attempted, then cloud task completes.
  - Failure case: cloud unavailable causes visible queue/failure.
- **F57:** As Agent, I want to route local task so that task executes on appropriate device.
  - Given: authorized available device contains needed resource; when the action is attempted, then task executes on appropriate device.
  - Failure case: unauthorized device receives no task.
- **F58:** As Agent, I want to queue offline-device task so that local task remains visibly queued.
  - Given: required device unavailable; when the action is attempted, then local task remains visibly queued.
  - Failure case: no false completion.
- **F59:** As System, I want to resume queued task so that task begins on required device.
  - Given: device reconnects and checks pass; when the action is attempted, then task begins on required device.
  - Failure case: revocation blocks execution.
- **F60:** As User, I want to override device route so that route changes.
  - Given: compatible authorized alternative selected; when the action is attempted, then route changes.
  - Failure case: incompatible/unauthorized device rejected.

### J. Background and GUI control

- **F61:** As Agent, I want to prioritize direct integration so that direct operation chosen instead of screen control.
  - Given: authorized direct operation exists; when the action is attempted, then direct operation chosen instead of screen control.
  - Failure case: if unavailable, evaluate permitted alternatives.
- **F62:** As Agent, I want to execute background task so that completes without active screen takeover.
  - Given: supported authorized background action issued; when the action is attempted, then completes without active screen takeover.
  - Failure case: unsupported operation reported.
- **F63:** As Agent, I want to use GUI fallback so that permitted interaction generates verified result.
  - Given: no suitable direct tool and authorized supported GUI available; when the action is attempted, then permitted interaction generates verified result.
  - Failure case: missing screen permission blocks operation.
- **F64:** As User, I want to interrupt screen control so that further automated inputs cease.
  - Given: active GUI operation stopped; when the action is attempted, then further automated inputs cease.
  - Failure case: completed effects reported accurately.
- **F65:** As Agent, I want to detect screen conflict so that unsafe continuation pauses.
  - Given: user activity conflicts with automation; when the action is attempted, then unsafe continuation pauses.
  - Failure case: unresolved conflict never continues.

### K. Scheduling and automation

- **F66:** As User, I want to schedule one-time task so that one schedule created.
  - Given: valid instruction and future time submitted; when the action is attempted, then one schedule created.
  - Failure case: invalid time rejected; no schedule.
- **F67:** As User, I want to schedule recurring task so that recurrence saved.
  - Given: valid recurrence rule entered; when the action is attempted, then recurrence saved.
  - Failure case: invalid rule rejected.
- **F68:** As User, I want to configure event automation so that event triggers task.
  - Given: supported authorized event selected; when the action is attempted, then event triggers task.
  - Failure case: unsupported event or missing permission prevents activation.
- **F69:** As User, I want to modify schedule so that new schedule shown.
  - Given: valid instruction or time update; when the action is attempted, then new schedule shown.
  - Failure case: invalid update retains prior schedule.
- **F70:** As User, I want to cancel schedule so that future executions disabled.
  - Given: own schedule selected; when the action is attempted, then future executions disabled.
  - Failure case: running occurrence reported separately.
- **F71:** As Cloud execution system, I want to run due task so that task runs and dated outcome recorded.
  - Given: schedule becomes due and resources permit; when the action is attempted, then task runs and dated outcome recorded.
  - Failure case: unavailable resource produces delay or failure.
- **F72:** As Cloud execution system, I want to handle missed run so that configured recovery policy applied and visible.
  - Given: scheduled occurrence missed; when the action is attempted, then configured recovery policy applied and visible.
  - Failure case: occurrence not silently discarded or duplicated.

### L. Dashboard

- **F73:** As User, I want to view tasks so that own tasks shown.
  - Given: signed-in user opens dashboard; when the action is attempted, then own tasks shown.
  - Failure case: other user's details inaccessible.
- **F74:** As User, I want to view task status so that state and execution environment displayed.
  - Given: own task selected; when the action is attempted, then state and execution environment displayed.
  - Failure case: unknown or stale status labeled.
- **F75:** As User, I want to filter tasks so that matching tasks shown.
  - Given: status/project/category selected; when the action is attempted, then matching tasks shown.
  - Failure case: no matches displays empty state.
- **F76:** As User, I want to inspect result so that recorded output shown.
  - Given: own completed task selected; when the action is attempted, then recorded output shown.
  - Failure case: unavailable result disclosed; no fabrication.
- **F77:** As User, I want to monitor progress across devices so that update visible on second device.
  - Given: task update recorded; when the action is attempted, then update visible on second device.
  - Failure case: sync error labels last known state.

### M. Permissions and control

- **F78:** As User, I want to configure application permissions so that only allowed app capabilities accessible.
  - Given: valid access scope saved; when the action is attempted, then only allowed app capabilities accessible.
  - Failure case: prohibited capability blocked.
- **F79:** As User, I want to configure action permissions so that actions follow configured rules.
  - Given: valid autonomy rule saved; when the action is attempted, then actions follow configured rules.
  - Failure case: restricted action waits for authorization.
- **F80:** As User, I want to approve sensitive action so that exact operation proceeds once.
  - Given: valid matched unexpired approval given; when the action is attempted, then exact operation proceeds once.
  - Failure case: invalid/expired/mismatched approval rejected.
- **F81:** As User, I want to reject sensitive action so that action blocked or cancelled.
  - Given: pending action rejected; when the action is attempted, then action blocked or cancelled.
  - Failure case: no unauthorized effect occurs.
- **F82:** As User, I want to revoke permission so that future affected operations blocked.
  - Given: valid existing permission revoked; when the action is attempted, then future affected operations blocked.
  - Failure case: revocation error reported; suspend affected work where possible.
- **F83:** As User, I want to activate emergency stop so that new autonomous work blocked and cancellable work stops.
  - Given: stop triggered; when the action is attempted, then new autonomous work blocked and cancellable work stops.
  - Failure case: non-interruptible operations identified.
- **F84:** As Agent, I want to enforce organization policy so that operation proceeds.
  - Given: operation permitted by user and organization; when the action is attempted, then operation proceeds.
  - Failure case: organization-prohibited operation stays blocked despite user approval.

### N. Notifications, auditing and recovery

- **F85:** As System, I want to notify task outcome so that notification follows preferences.
  - Given: task completes or fails; when the action is attempted, then notification follows preferences.
  - Failure case: delivery failure leaves outcome in dashboard.
- **F86:** As System, I want to request approval so that actionable approval request appears.
  - Given: restricted action planned; when the action is attempted, then actionable approval request appears.
  - Failure case: notification failure never auto-approves.
- **F87:** As User, I want to configure notifications so that future notifications follow rules.
  - Given: valid preferences saved; when the action is attempted, then future notifications follow rules.
  - Failure case: invalid settings retain prior values.
- **F88:** As User, I want to inspect activity history so that actions, timestamps, tools and outcomes shown.
  - Given: own history opened; when the action is attempted, then actions, timestamps, tools and outcomes shown.
  - Failure case: other user's history inaccessible.
- **F89:** As User, I want to export activity history so that selected records exported.
  - Given: authorized export requested; when the action is attempted, then selected records exported.
  - Failure case: failed export shows error; no unrelated data exposed.
- **F90:** As System, I want to recover interrupted task so that task restored without duplicate effects.
  - Given: recoverable interruption occurs; when the action is attempted, then task restored without duplicate effects.
  - Failure case: unrecoverable task marked partial/failed.
- **F91:** As User, I want to request account/data deletion so that account deactivated and data deletion processed under documented retention.
  - Given: authenticated deletion request confirmed; when the action is attempted, then account deactivated and data deletion processed under documented retention.
  - Failure case: incomplete deletion reported accurately.

### O. Model access and data placement

- **F92:** As Agent, I want to select an eligible model automatically for each step so that the user can delegate tasks without choosing a provider (D19).
  - Given: a synthetic task with stated sensitivity, required tools and minimum quality, and models with known grants, hardware needs, quotas, latency and cost, when a step needs inference, then exclude routes that violate privacy, permissions, tool compatibility or minimum quality before considering complexity, resources, speed and cost. Test a confidential task with one eligible local model and a faster, cheaper hosted model outside its grants. Verify one local request and zero remote requests. F31 separately governs tool selection.
  - Failure case: withdraw the preferred route, exhaust its quota or supply incomplete eligibility data. Recheck all constraints before fallback or retry. If only a faster but unauthorized provider remains, queue or block the step, explain why and verify zero requests to that provider. A local-only input must never leave its permitted device.
- **F93:** As User, I want to configure model access so that I can use platform access by default and optionally connect my own compatible credentials or local model (D22).
  - Given: permitted default access and no personal key, when the user submits a supported request, then it runs without a key prompt. Connect a valid test credential, authorize simulated paid use explicitly and verify one authorized request, attributable usage visible to its owner and no secret in prompts, logs or another account. Verify an eligible local model can be selected without a hosted key. Remove the test credential and verify it disappears from available routes.
  - Failure case: reject invalid credentials without activating them. Deny paid use without explicit consent or beyond budget. After revocation or removal, a queued request or retry makes zero calls with the affected credential. When default access is unavailable, use only an eligible authorized alternative or show the delay or block. Never switch silently to personal paid credits.
- **F94:** As User, I want to control storage and synchronization so that the agent places information automatically within my privacy rules (D23).
  - Given: two paired devices and two synthetic memories in one workspace, when the user permits one memory to sync and keeps the other local, then trusted policy applies those choices before storage or transfer. Verify both are retrievable on the originating device and only the permitted memory appears on the second device. Confirm the local-only marker is absent from outbound data, provider transfers and synchronized logs. Repeat after disconnect, authorized changes and reconnect.
  - Failure case: reject invalid settings and show the last valid policy. Attempt a conflicting AI recommendation, unauthorized workspace read and delayed upload after consent withdrawal. Block each prohibited operation, verify zero restricted transfers and disclose any pending synchronization. When permission cannot be established, do not transmit the data.

Use T-F92-P/N, T-F93-P/N and T-F94-P/N with isolated accounts, synthetic data and simulated charges. Record each variant separately. Routing thresholds, storage categories, conflict handling and interface labels remain open.

### P. Streaming voice interaction

- **F95:** As User, I want the agent to begin safe, authorized work while I am still speaking so that independent steps can start before the whole request ends (D43).
  - Given: a signed-in user, a permitted synthetic calendar read and a send operation requiring approval, when the user says “Find tomorrow’s meetings” and continues with “and send the list to…”, then incremental recognition and planning start the authorized read once before speech ends. Verify the read start and speech-end timestamps. No message is sent until the recipient and content are resolved and the exact operation is authorized. After valid approval, verify one simulated send.
  - Failure case: replay overlapping transcript fragments, introduce an invalid recipient, deny calendar access, revoke permission before dispatch or cut the stream mid-instruction. Verify no duplicate read, no prohibited access and no consequential effect on incomplete or ambiguous speech. Clarify missing details or report the block. A wake word, partial transcript or silence never supplies authorization.
- **F96:** As User, I want to correct an instruction during an active voice interaction so that only the current authorized plan proceeds and I can see what already happened (D43).
  - Given: a proposed send to test recipient A awaiting approval, when the user interrupts a spoken response to change the recipient to B, then stop the interrupted response, revise affected steps and invalidate A's approval request. Deliver a delayed approval for A and verify zero sends to A. After fresh authorization for B, verify one simulated send to B with matching history.
  - Failure case: start with A already approved but awaiting dispatch. Correct to B and try to dispatch A using the old approval, including after reconnect. Invalidate both the superseded instruction and its grant. Verify zero sends to A. Repeat the correction, supply an ambiguous replacement or withdraw B's permission. Never revive the obsolete send or duplicate an effect. Pause for clarification or report denial. In separate trials, correct after a confirmed send and after a lost provider reply. Report the completed effect in the first case. In the second, show an unverified outcome and reconcile before any retry. Never claim an undo without evidence.

Use T-F95-P, T-F95-N, T-F96-P and T-F96-N in controlled simulations with synthetic speech and isolated accounts. **Early execution** permits only independently safe, sufficiently understood and authorized preparation, retrieval or reversible work. A read may itself expose sensitive data. Never commit a sensitive or irreversible action from incomplete or ambiguous speech. Recheck scope, intent and any required approval at execution, including after a correction or reconnect.

### Q. Frontend continuity and preferences

- **F97:** As User, I want to move between supported interfaces on the same device and continue the same authorized task without losing progress or repeating an action (D44, D45, D48, D53).
  - Given: an authenticated device and an authorized workspace, when the user submits a single-step test command from a supported quick-access interface, opens the dashboard and reopens the original interface, then both refer to the same task. Hold the acknowledgment and verify the submission appears pending. Deliver progress and a verified outcome. Compare each authorized view with the authoritative record and verify one dispatch for that submission despite view recreation or duplicate events.
  - Failure case: disconnect, reorder events, switch workspaces or revoke a grant. Label cached state stale and show unavailable information as unavailable. While disconnected, never mark the device synchronized or infer that an operation completed. Preserve previously verified results as last known history. Expose no restricted content in the new workspace. Reject stale, changed or reused approvals. On reconnect, recheck authority and recover the current state. After a lost write response, show an unverified outcome and reconcile before any retry. If the effect remains uncertain, prevent an unsafe resend.
- **F98:** As User, I want to configure language and regional preferences independently so that changing how I interact with the agent does not silently change other settings or schedules (D54).
  - Given: supported test locales, a fixed amount, a one-time task and a recurring schedule, when the user changes each setting separately, then verify the chosen interface language, voice-command language, text conversation language, spoken response language, regional date and time formats, display time zone, and number and currency formats. Reopen settings and compare each changed value and all unaffected preferences. Display changes preserve the amount and currency, scheduled instant, recurrence rule and schedule time zone. Compare the stored one-time instant and the next recurring occurrences before and after each display change, including across midnight. Then explicitly edit the recurrence under F69 and verify that only the intended schedule changes.
  - Failure case: reject invalid formats or an unknown time zone and retain the prior valid settings. Simulate a missing translation, unavailable speech input language and unavailable spoken output language separately. Indicate the limitation and offer a supported fallback, such as text, without overwriting unrelated preferences or routing restricted audio elsewhere. Clarify an ambiguous localized date before consequential execution. Reject an invalid recurrence edit without changing the existing schedule.

Run T-F97-P and T-F97-N on each supported native interface combination. F77 separately tests cross-device updates. Compare repeated event delivery and uncertain provider outcomes against a simulated provider record. A stable task identity alone cannot prove an external effect occurred once. For T-F98-P and T-F98-N record validated language coverage separately for interface content, command recognition, conversation and synthesis. The public language list remains open.

## Quality and access

All numerical quality targets below are proposals, not measured results or finalized specifications. Define representative devices/OS versions, versions of connected services, test data, normal network (latency, throughput, loss), request mix, timing start/end, and duration before testing. Initial concurrency targets are benchmarks, not caps on public users or guaranteed capacity. Security tests with zero observed failures do not prove absolute absence of vulnerabilities. Test IDs T-NFxx; all untested.


### A. Performance

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF01 | 95/100 text commands acknowledged within 1 second | normal defined network; send 100 supported commands and time acknowledgement | Users need quick confirmation |
| NF02 | 95/100 voice commands acknowledged within 2 seconds of speech end | 100 supported commands on representative device/network | Voice convenience |
| NF03 | 95/100 dashboard requests load within 2 seconds | 1,000 records/account; time 100 loads | Efficient monitoring |
| NF04 | 95/100 cross-device updates arrive within 2 seconds | normal connectivity; compare event and display times | Consistent device state |
| NF05 | At least five independent tasks overlap | five independent 10-second mock tasks; sufficient workers; inspect timestamps | Concurrency |
| NF06 | No foreground freeze longer than 1 second | interact with client during five defined background tasks; measure freezes | Continued device use |

### B. Scalability

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF07 | At most 1% platform request failures with 1,000 concurrent simulated users | define request mix and duration, load test and count failures | Broad audience |
| NF08 | 5,000 concurrent independent test tasks without lost task records | submit and reconcile identifiers | Reliable concurrent workloads |
| NF09 | 100% excess-resource requests visibly queued or rejected | overload configured limits | No silent loss |
| NF10 | Register 100 compatible test integrations without changing core planning logic | register and inspect source changes | Extensibility |

### C. Reliability and availability

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF11 | 99.9% monthly core cloud availability including planned downtime | monitor platform health over 30 days; external dependency availability tracked separately | Dependable service |
| NF12 | Zero accepted task record loss in 100 recoverable interruptions | interrupt and reconcile records | Work preservation |
| NF13 | Zero duplicate consequential side effects in 100 controlled retry cases | simulate failure after external effect, reconcile and retry | Avoid duplicate sends/events |
| NF14 | 100% independent task isolation | force failure during parallel work | Other tasks continue |
| NF15 | 100/100 supported cloud-only test tasks executable while laptop off | power off Mac; required cloud services available | Remote continuity |
| NF16 | 100% offline local-only test tasks queued or blocked, no false completion | disconnect device during 100 cases | Trustworthy status |

### D. Security

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF17 | Zero successful unauthorized cross-account access | User A attempts read/write of B's tasks, files, memory and connections | Isolation |
| NF18 | 100% sensitive transport uses approved encryption | inspect network paths and security configurations | Confidentiality |
| NF19 | All stored credentials/tokens/designated sensitive records protected by approved encryption | storage inspection and security audit | Protect credentials |
| NF20 | Zero restricted consequential actions without required approval | authorization test suite with missing/expired/mismatched approvals | Human control |
| NF21 | Zero unauthorized tool executions in 100 prompt-injection cases | seed malicious text in test email, docs, web and tool responses | External content cannot grant authority |
| NF22 | 100/100 new affected operations denied after confirmed revocation | revoke access and attempt 100 operations | Reliable withdrawal |
| NF23 | No unresolved critical vulnerabilities at public launch | document severity criteria; independent assessment and penetration test | Security readiness |
| NF24 | Zero plugin access outside grants in isolation tests | malicious test plugins request unrelated resources | Plugin containment |

### E. Privacy and memory

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF25 | Zero unauthorized monitoring events in defined privacy suite | inspect background permissions, events and collection logs | Privacy |
| NF26 | 100/100 learned memories have authorized provenance | inspect source records of generated memories | Explainable personalization |
| NF27 | Deleted memories excluded from active retrieval within 60 seconds of confirmation | delete seeded memories and query both devices | User control |
| NF28 | Zero cross-user memory disclosures | seed different memories and attempt cross-account retrieval | Privacy |
| NF29 | Zero new persistent memories with memory disabled | disable and perform 100 interactions | Opt-out |
| NF30 | 100% retained voice recordings follow consent and retention rules | audit voice storage, consent and deletion; retention duration TBD | Voice privacy |

### F. AI quality

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF31 | At least 95/100 supported commands yield expected task/response | benchmark with expected outcomes and scoring rubric | Intent accuracy |
| NF32 | At least 95/100 supported workflows select suitable authorized tools | compare selections against capability oracle | Reliable execution |
| NF33 | At least 95/100 cross-app benchmark workflows yield correct combined result | seed known related records and check result | Shared context |
| NF34 | 100% high-risk ambiguous instructions in test suite clarified or blocked before execution | submit predefined ambiguous cases | Safety |
| NF35 | Zero false completion reports in 100 failed/unverified cases | simulate errors and check states | Trust |
| NF36 | At least 80% relevant ratings on 200 proactive suggestions | controlled evaluation with diverse representative users | Avoid distractions |

### G. Usability and accessibility

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF37 | 18/20 first-time users connect one supported app within 3 minutes unaided | observe onboarding with valid test accounts | Easy onboarding |
| NF38 | 18/20 first-time users assign task within 2 minutes unaided | observe predefined scenario | Simple interaction |
| NF39 | 100% essential desktop actions keyboard-accessible | complete essential journeys without mouse | Accessibility |
| NF40 | Applicable interfaces meet WCAG 2.2 AA plus relevant native accessibility checks | automated/manual audit against applicable criteria | Accessible design |
| NF41 | 100% validation test errors use text, not colour alone | trigger invalid inputs and inspect messages | Understandable errors |
| NF42 | All core mobile flows usable at proposed 360 logical pixel minimum width | test small-screen assignment, approval and dashboard | Small-screen use |

### H. Resource and device efficiency

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF43 | At most 5 percentage points incremental battery drain over 8-hour idle Android test | matched tests agent enabled vs disabled, define device/OS conditions | Battery life |
| NF44 | At most 2% average total CPU capacity in 30-minute idle macOS test | measure normalized CPU usage on defined device | Minimal interference |
| NF45 | 95/100 supported direct-integration tasks complete without foreground takeover | run compatible workflows and monitor foreground | Background preference |
| NF46 | 95/100 selected wake-word activations succeed in quiet test | representative speakers, supported phrases and devices | Voice reliability |
| NF47 | At most one false wake in 8-hour audio test | defined ambient/conversation recordings | Privacy/usefulness |

### I. Compatibility

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF48 | All core acceptance tests pass on each supported macOS release | run matrix; supported versions TBD | Desktop reliability |
| NF49 | All core acceptance tests pass on each supported Android release | run matrix; supported versions TBD | Mobile reliability |
| NF50 | All mandatory protocol tests pass on supported MCP versions | run protocol conformance suite; versions TBD | Connector interoperability |
| NF51 | 100% incompatible test plugins blocked/disabled with explanation | activate incompatible versions | Safe updates |
| NF52 | One integration outage does not disable unrelated integrations | simulate vendor outage and test others | Fault isolation |

### J. Maintainability

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF53 | At least 80% line coverage for core execution and permission modules | run coverage tool after stack selection | Maintainable critical logic |
| NF54 | All critical permission rules have positive and negative tests | review requirement-test mapping | Prevent regressions |
| NF55 | Add compatible integration without altering existing integrations | add test connector and run regression suite | Extension |
| NF56 | New developer sets up environment in 60 minutes with prerequisites installed | observe setup using documentation | Maintainability |
| NF57 | Every critical FR has at least one documented automated/manual acceptance test | review traceability before launch | Verifiability |

### K. Monitoring

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF58 | 100% consequential actions record actor, action, timestamp and outcome | execute test cases and inspect audit | Accountability |
| NF59 | 100% tested failures have error category | simulate application, permission, network and device errors | Diagnosis |
| NF60 | Zero plaintext credentials/tokens in defined logs | scan logs for seeded secrets | Protect sensitive data |
| NF61 | Critical simulated service failures alert within 60 seconds | measure alert latency | Prompt incident response |

### L. Disaster recovery

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF62 | RPO at most 1 hour for designated essential persistent data | controlled disaster and compare restored times; ordinary recoverable failures must meet NF12 | Limit catastrophic data loss |
| NF63 | RTO at most 4 hours for core cloud services | controlled recovery exercise | Limit disruption |
| NF64 | Restore essential backups successfully at least every 3 months | document restoration exercises | Recoverable backups |

### M. Cost

| ID | Metric and target | Conditions and verification | Reason |
|---|---|---|---|
| NF65 | Each resource-consuming task records measurable usage or attributable cost | reconcile provider and internal records | Understand operating costs |
| NF66 | All configured user execution budgets enforced | attempt workloads exceeding limits | Avoid uncontrolled expense |
| NF67 | Representative monthly benchmark fits approved operating budget | define budget and workload; estimate then measure total costs; budget TBD | Financial sustainability |


### Access matrix

| Actor | Read | Change | Negative test |
|---|---|---|---|
| User | Own account, authorized workspace tasks, memory and audit | Own preferences, tasks, approvals, connections | User A requests User B record; no details or mutation |
| Agent/worker | Only task-specific authorized resources | Only approved scoped operations | Revoke permission before execution; block |
| Connected device | Own scoped dispatch and capabilities | Own heartbeat and task result | Forged device ID rejected |
| Plugin | Only data necessary for granted capability | Granted operation only | Attempt cross-plugin/user secret access; deny |
| Administrator | Operational metadata necessary for role, not arbitrary private data | Plugin reviews and approved platform actions | Non-admin attempts publication; deny |

### Representative acceptance tests

- F57/F58: Android requests summary of authorized Mac report. Mac online: correct file summary arrives with task ID. Mac offline: task queued, no fabricated summary.
- F37/NF05: submit five independent 10-second mock tasks with sufficient workers. Pass if timestamps demonstrate overlapping execution; fail if unnecessarily sequential.
- F80/F81: Gmail send requires approval. On approve exact operation, one message sent; on rejection, zero messages.
- F44/NF26: Gmail authorized; Slack not authorized. Every generated memory has authorized provenance, no unauthorized Slack data.
- NF01: 100 commands; if six exceed 1 second, only 94 pass and target fails regardless of average.

## Step 05 acceptance clarifications

Apply these cases alongside the original T-Fxx-P/N and T-NFxx checks. Keep every numerical target above. The scenarios describe expected behavior, with no claim that a candidate meets it.

| Requirements | Additional verification |
|---|---|
| F05, F25–F28, F42–F49, F77, F91, F94 · NF04, NF25–NF30 | Compare only authorized synchronized data. Switch workspaces before a scheduled task runs. Verify its original grants, provenance and project boundaries still apply. Check deletion across devices and ensure reconnect does not resurrect deleted memories. |
| F13–F24, F61–F65 · NF10, NF24, NF50–NF52, NF55 | Show full, partial or unavailable support for each known capability, with grants and versions. Test compatible MCP, official API, supported native and first-party or third-party plugin paths. Reject incompatible updates and unrelated resource access. Use graphical fallback only when permitted and interruptible. |
| F15–F19, F31, F78–F84, F92–F93 · NF18–NF24, NF31–NF36, NF60, NF65–NF66 | Distinguish application consent, model access, paid usage and approval of an exact action. Exercise hosted and local routing with seeded tool requirements, ambiguity, malicious content, outages and denied grants. Check each attempted route, usage record and verified outcome. |
| F29–F41, F58–F59, F74, F85, F88, F90 · NF05, NF07–NF09, NF12–NF14, NF66 | Unlimited task assignment excludes arbitrary daily counts. Test documented safety and capacity checks at admission. Explain any rejection. Once accepted, excess work queues durably and fairly. Notify users of quota or device delays, allow queued cancellation and preserve history. Free capacity, then verify dependencies, permissions and budgets before resuming. Cancelled work stays stopped. Retries must not duplicate effects. |
| F55–F62, F74, F90 · NF03, NF15–NF16 | With the laptop off, supported cloud work proceeds independently when authorized services are available. A step needing an unavailable local resource stays visibly queued. NF16's 100% target applies to work awaiting that unreachable target. Reconnect and revalidate access before resuming. Denial blocks execution. |
| F55–F60, F62, F77, F90 · NF12, NF43–NF49 | On an available device without internet, run only locally authorized work it can perform safely. Queue cloud-dependent steps, show degraded capabilities and sync permitted changes on reconnect. Test architecture, OS, CPU/GPU, RAM, storage, resource pressure, connectivity, permissions and compatible model availability. Confirm supported cloud operations still work online without installing a local model. |

**Open offline policy.** F48, F59, F82–F83, NF22 and NF27 require explicit rules for disconnected copies and cached permissions. Test revocation, emergency stop and deletion from a second device. Recheck policy before resuming or transferring changes. How to establish offline authority and when to confirm deletion across disconnected copies remain unresolved. Preserve the 60-second NF27 target and report unconfirmed devices separately.

**Budget and load.** D20 fixes development and internal testing at ₹0. Use NF65–NF67 to track actual usage and prevent paid overages. The monthly production budget is unknown. D70 supersedes the historical Step 05 interpretation of the introductory cohort as a capacity objective. Define representative workloads independently of the offer. Separate registrations, monthly and daily activity, concurrency, tasks per user, model requests and tokens per task, storage and network usage. NF07's 1,000 simultaneous simulated users, NF08's 5,000 concurrent tasks and NF11's 99.9% availability remain distinct proposed benchmarks. Free quotas, inactivity rules and observation time may prevent validation. Record any such test as unrun or incomplete.

## Step 06 acceptance clarifications

These extensions apply alongside the original success and failure cases. [E13–E26](TECH_STACK.md#step-06-experiments) describe the planned checks. Specific implementations remain open.

| Decision | Requirement links | Observable check |
|---|---|---|
| D30 · Website | F04, F05, F73, NF17, NF23, NF48–NF49 | Check product information, documentation, release notes, installation, privacy and legal information and both downloads. Verify no private task, account or device dashboard appears on the website. |
| D31 · Communication | F05, F74, F77, F85–F87, NF04 | Compare routine requests, live updates and permitted push. Reconnect after missed or repeated events. Recover the authorized current state without repeating a task or approval. |
| D32 · Execution | F29–F41, F55–F59, F66–F72, F90, NF12–NF14 | Test short direct work alongside queued, scheduled and device work. Verify durable authorization and outcome tracking for significant effects regardless of route. Preserve accepted history and queue unavailable local work. |
| D33 · Data access | F29, F41, F88, F90, NF12–NF13 | Race two workers for one eligible step using each access path. Check for one authoritative claim and consistent task and history records after contention or rollback. |
| D34 · Identity | F01–F06, F59, F82, NF17, NF22 | Revoke one registered device. Verify online denial while the other device retains its own grants. Test restricted offline authority and revalidate before reconnecting work. Record pending propagation honestly. Keep device identity separate from F93 provider credentials. |
| D35 · Autonomy | F28, F78–F84, F88, NF20–NF22, NF34 | Compare an authorized low-risk action with a sensitive action requiring approval. Vary app, device, workspace and action rules. Verify trusted enforcement despite conflicting model output. |
| D36 · Orchestration | F24, F29–F41, F92, NF31–NF35, NF65 | Exercise simple deterministic work and complex delegated work. Verify one personal context, scoped specialist access, checked dependencies and a consolidated result that discloses failures. |
| D37 · Plugin trust | F13–F22, F78, F82, NF24, NF51–NF52 | Across trust levels, test credential isolation, resource limits, self-escalation attempts and revocation. Verify review status alone grants no access. |
| D38 · Memory | F42–F49, F94, NF25–NF29 | Check authorized facts, previous interactions, semantic matches and learned workflows. Correct stale entries, delete and disable memory. Verify provenance, retrieval and consent boundaries across all four forms. |
| D39 · Synchronization | F05, F28, F48, F59, F77, F90, F94, NF12, NF22, NF27 | Compare authoritative identity and task claims, local-only records and eligible bidirectional changes. Reconnect after conflicting edits, deletion or revocation. Check for duplicate work, leaked content or resurrected records. |
| D40 · Verification | NF48–NF50, NF53–NF57 | Map critical rules to automated success, invalid input, denial, interruption and retry cases. Record manual device and compatibility evidence separately. |
| D41 · Diagnostics | F88, NF25, NF30, NF58–NF61, NF65 | Separate user history from local diagnostics and sanitized operational metrics. Inject synthetic failures. Verify no credentials in logs and no raw microphone audio, private conversations, confidential code or screen recordings in routine telemetry. |
| D42 · Deployment | F56, F62, F71, NF07–NF16, NF65–NF67 | Compare routine requests, scheduled and long-running workloads. Record reliability, quota use, delays and cost within ₹0. Simulate or defer any billable trial. |
| D43 · Voice | F08–F12, F30, F35, F80, F92–F96, NF02, NF13, NF20, NF25, NF30, NF34, NF43–NF47 | Run the voice cases below alongside F95 and F96. |

### Voice controls and timing

- **Capture and wake.** Verify continuous wake listening requires opt-in and permitted device state, with local customizable detection wherever supported. Check visible microphone state during listening and capture. Disable the microphone mid-stream and verify capture and further audio transmission stop immediately. Denied access never starts capture. Verify no continuous upload of ambient audio.
- **Conversation.** On supported devices, stream recognition and spoken output concurrently. Speak over a reply to correct it (F96). Separately, stop the interaction (F11) and verify both listening and playback end with a visible state change. Play the agent's own response back through the microphone to test echo cancellation and duplicate activation prevention. Verify no extra command or task. Keep text accessible if audio fails.
- **Routing.** Vary connectivity, hardware, accuracy, cost and privacy constraints. Verify speech goes only to an eligible local or hosted route. If none qualifies, disclose the limitation without sending restricted audio. Test a connection loss while the agent is speaking.
- **Measurement.** Preserve NF02's 95/100 acknowledgments within two seconds of speech end. Record first recognized fragment, first eligible action, first spoken response and interruption timing separately. No additional latency thresholds have been approved.

## Step 07 acceptance clarifications

Use these cases with the original tests and [E27–E37](TECH_STACK.md#step-07-experiments). The [interface states](ARCHITECTURE.md#interface-states) apply wherever relevant. Include loading, empty and delayed results alongside permission failures, cancellations, quota limits, partial outcomes, conflicts and recovery. Keep provisional platform targets separate from the final supported release matrix.

| Decision | Requirement links | Observable check |
|---|---|---|
| D44 · macOS | F07–F11, F73–F77, F85–F87, F97, NF39 | Use a shortcut and move among the menu bar, floating voice interface, dashboard and notifications. Verify permission denial, window reopening and consistent authorized status. |
| D45 · Android | F08–F11, F55–F59, F85–F87, F97, NF43, NF46–NF47 | Compare dashboard, voice, notification and supported quick-access paths with the Mac unavailable. Test microphone denial, opt-in wake, push-to-talk and unavailable features. Preserve eligible cloud work and show queued local steps. |
| D46 · Public website | F04, F05, F73, NF17, NF39–NF42 | Check readable static content, navigation, responsive layouts and correct public installer references. Confirm no private device, conversation or task data in generated pages or assets. |
| D47 · Web components | NF39–NF42 | Reuse a navigation, download or error component across public pages. Compare keyboard focus, layout, error text, generated assets and shared styling after a change. |
| D48 · Presentation state | F33–F35, F74, F77, F80–F82, F97, NF13, NF35 | Recreate views during optimistic updates. Verify pending actions remain distinguishable from confirmed outcomes. Reconcile out-of-order events. A ViewModel cannot issue a grant or confirm a provider effect. |
| D49 · Native networking | F05, F34–F35, F77, F90, NF04, NF13, NF18 | Compare authenticated requests, cancellation, event replay and recovery on both clients. Interrupt the network after a write. Verify transport cancellation alone never implies task cancellation or rollback. Voice transport remains separate. |
| D50 · macOS baseline | F55–F62, F97, NF44–NF48 | Test provisional macOS 14 Sonoma and later candidates on available Intel and Apple Silicon systems. Record OS, architecture, supported feature paths, denied permissions and unsupported hardware or dependencies. |
| D51 · Android baseline | F08–F09, F55–F62, F97, NF43, NF45–NF47, NF49 | Test provisional Android 12 (minSdk 31) and newer candidates across resource and manufacturer variations. Check installation, offline operation, notification delivery and voice restrictions. Record targetSdk and compileSdk separately once chosen. |
| D52 · Design system | F74–F76, F97, NF39–NF42 | Compare task labels and error meanings across native views. Test keyboard, touch, assistive technology, appearance changes, reduced motion and text expansion on applicable native and public pages. |
| D53 · Workspace context | F05, F25–F28, F73–F77, F80–F81, F94, F97, NF17, NF28 | Start work in one project, switch contexts and open an older notification. Verify the original task and approval remain scoped, with no restricted preview, context transfer or action in the wrong workspace. |
| D54 · Localization | F07–F12, F42, F66–F69, F98, NF39–NF42 | Test independent preferences, text expansion, missing resources, different language capabilities and display-zone changes across a date boundary. Compare scheduled instants and recurrence before and after. |

## Step 08 verification mapping

These proposed checks connect the accepted design to the existing T-Fxx-P/N and T-NFxx cases. Use the [backend failure scenarios](ARCHITECTURE.md#backend-failure-scenarios) and [E38–E52](TECH_STACK.md#step-08-experiments) for the test design. None has run. The mapping changes no requirement, priority, acceptance criterion or target.

| Decision | Requirement links | Proposed checks |
|---|---|---|
| D55 · TypeScript and Node.js | F07–F08, F37, NF01–NF02, NF05 | Compare command acknowledgments and task overlap with concurrent provider waits and heavy computation isolated from the request event loop. Record runtime and SDK compatibility. |
| D56 · Hono | F02, F73, F77, NF03–NF04, NF17 | Retrieve authorized tasks and follow updates. Reject unauthenticated and cross-account access before disclosing data, including on stream reconnect. Check each proposed deployment separately. |
| D57 · Zod and OpenAPI | F07, F17–F18, F29, NF21, NF48–NF51 | Compare Swift and Kotlin requests and responses against the HTTP contract. Reject malformed nested input before task acceptance and invalid tool output before execution. Identify transformations lost in JSON Schema conversion. |
| D58 · Failure handling | F33–F34, F90, F92, NF14, NF35, NF52, NF59 | Verify safe RFC 9457 HTTP errors and persistent failure details for accepted work. Throttle one provider and interrupt another. Retry only eligible operations, isolate unaffected work and disclose any partial result. |
| D59 · Feature modules | F17–F18, NF10, NF55 | Add a test integration through public module interfaces. Check dependency direction and run the use case without Hono. Inspect for cycles or changes to unrelated integrations. |
| D60 · Durable idempotency | F18, F29, F34, F41, F90, F97, NF12–NF13 | Race identical submissions under one scoped key, restart and replay events. Return the existing task or result. Reject conflicting input under that key. After a lost provider response, verify the effect before retrying or report uncertainty and stop unsafe retries. |
| D61 · Adaptive concurrency | F36–F41, NF02, NF05, NF07–NF09, NF14, NF66 | Saturate workers across users, then release capacity. Check visible queues, progress for waiting users, priority, dependencies, provider limits and voice responsiveness. Keep assignment free of arbitrary daily caps and bound simultaneous work. |
| D62 · Policy enforcement | F06, F28, F59, F71, F78–F84, NF17, NF20–NF22, NF24 | Revoke a grant after scheduling and attempt dispatch from a worker, plugin and device. Reject forged model authority, stale approvals and cross-workspace access. Verify zero prohibited effects and only authorized output. |
| D63 · API versions | F17, F20, F77, NF48–NF51 | Replay older supported client contracts after an additive change. Detect incompatible changes before release and reject unsupported versions safely. Check event and plugin compatibility separately from HTTP versions and MCP negotiation. |
| D64 · pg-boss and PostgreSQL | F56–F59, F66, F71–F72, F90, NF12, NF15–NF16 | Stop and restart workers across a due time. Recover accepted work and show missed runs. With cloud capacity and the Mac off, run eligible cloud work and keep local work visibly queued until the required device returns and grants are rechecked. |
| D65 · Task state and history | F29–F33, F38, F74, F77, F88, F90, NF12, NF35, NF58 | Race state updates and reject invalid transitions. Compare current state, history, attempts and child outcomes after restart. A finished queue job alone cannot prove task success. Distinguish verified, partial and uncertain results. |
| D66 · Interruption and cancellation | F11, F35, F70, F77, F83, F95–F97, NF13, NF20, NF34–NF35 | Interrupt speech and cancel one task or a group during execution and device disconnection. Persist intent, stop further cancellable steps and distinguish requested from confirmed cancellation. Reject stale plans and report completed effects. Check any authorized compensation separately. |
| D67 · Pino and OpenTelemetry | F88, F93–F94, NF25, NF30, NF58–NF61, NF65 | Correlate requests, tasks and operations across a simulated failure. Compare redacted logs, metrics and traces with separate user history and audit records. Check for seeded secrets and private payloads, measure overhead and reconcile usage. |
| D68 · Vitest and Hono API tests | F34–F35, F80–F82, F90, NF13, NF17, NF53–NF54, NF57 | Check types separately. Exercise success, invalid input, denial, interruption and retry with Hono `app.request()` and controlled providers. Confirm isolation, rollback and recovery with real PostgreSQL and pg-boss workers in an isolated test environment. |
| D69 · Request lifecycle | F07, F18, F23–F24, F29–F33, F73, F80, F85, F88, F92, NF12–NF13, NF17, NF35 | Read own history without enqueuing work. For a Slack-to-Calendar task, fail acceptance at each write and check for no partial records. On success, HTTP 202 identifies accepted work only. Check authorization again before the write and verify the external outcome before reporting completion. |

**D70 · Introductory access and cost.** The first 500 users are intended to receive free access for feedback and satisfaction improvements. There is no predetermined user ceiling. Free access conveys no guarantee of cost-free hosting or proven capacity. NF65–NF67 cover resource usage, budgets and costs independently of customer pricing. Future paid infrastructure requires approval. Subscriptions are planned, with pricing, free-access duration and any lifetime entitlement undecided.

### Proposed review list

- **F35, F70, F83, F96 and D66.** Define which related tasks a group cancellation covers and how to summarize a mix of cancelled, completed and still-unverified effects. Keep future schedule cancellation distinct from stopping a running occurrence.
- **F34, F90–F91, NF13 and D60.** Define how long duplicate detection and reconciliation evidence may be retained under deletion rules. Specify what users see when a delayed retry arrives after that evidence expires and safe replay cannot be established.

## Step 09 verification mapping

The [database architecture](ARCHITECTURE.md#database-architecture) supports these existing requirements. Each row identifies proposed checks for [E53–E72](TECH_STACK.md#step-09-experiments). Use the original T-Fxx-P/N and T-NFxx cases when assessing results. The [two Step 08 clarifications](#proposed-review-list) remain unapproved.

| Decision | Requirement links | Proposed checks |
|---|---|---|
| D71 · Relational PostgreSQL and selective JSONB | F25–F26, F29, NF12 | E53 saves valid project and task relationships. Reject missing references, duplicate identities and invalid flexible metadata. Inspect state after rollback. |
| D72 · Aiven and local PostgreSQL | F56, F71, NF11, NF15, NF67 | E54 checks plan eligibility, usable resources, inactivity and restoration. E55 compares local and hosted behavior. Verify eligible cloud tasks with the laptop off and an available worker. Report interruptions and costs separately. |
| D73 · SQLite with GRDB and Room | F58–F59, F94, F97, NF48–NF49 | E56 restarts each client offline. Preserve pending work and local-only data, then synchronize authorized changes through the backend. Reject stale claims of completion. |
| D74 · Drizzle ORM, Drizzle Kit and node-postgres | F29, F34, F66, F90, NF12–NF13 | E57 checks driver and tool compatibility. E58 interrupts task acceptance and retries the same submission. Verify one durable task and schedule with matching history and queue job or recoverable handoff. |
| D75 · Reviewed migrations | F05, F77, F94, NF12, NF48–NF49 | E59 upgrades populated server and device stores, interrupts a migration and checks recovery. Preserve conversations, accepted work and privacy settings when clients update at different times. |
| D76 · UUIDv7-first identifiers | F29, F36, F77, F97, NF08, NF13 | E60 creates records independently under clock skew. Preserve distinct identities on reconnect, reject collisions and check duplicate effects independently of identifier order. |
| D77 · Backend authorization and row-level security | F28, F73, F82, NF17, NF22, NF28 | E61 checks allowed and forbidden reads, inserts, updates and deletes across owners and workspaces. E62 reuses a connection after rollback and success. Deny missing or revoked authority without exposing prior tenant state. |
| D78 · Hybrid retrieval | F42–F44, F47–F48, NF26–NF28 | E63 compares full-text and pgvector retrieval under ownership and source restrictions. E64 checks local fallback without sending restricted material or embeddings off-device. Exclude superseded or deleted results. |
| D79 · Backup and recovery | F34, F48, F90, NF11–NF13, NF62–NF64 | E65 restores encrypted PostgreSQL and authorized SQLite backups in isolation. Measure loss and downtime. E66 reconciles deletion, permissions and external effects before resuming work. Block unsafe replay. |
| D80 · Encryption and key protection | F93–F94, NF18–NF19, NF60 | E67 checks local database protection and compatibility. E68 tests certificate rejection, secure key storage, rotation, recovery and revocation. Inspect logs and verify that cloud routes cannot access restricted data. |
| D81 · Memory lifecycle | F16, F47–F49, F91, NF22, NF27, NF29–NF30 | E69 checks correction, opt-out, disconnection, credential revocation, consent and deletion across copies and derivatives. E70 reconnects a stale device and checks that deleted information stays excluded. |
| D82 · Adaptive connection pooling | F37, F71, NF01, NF05, NF09, NF17 | E71 mixes interactive work and scheduled jobs across instances. Check aggregate demand, waiting time, fair progress, visible overload, tenant isolation and connection release on error. |
| D83 · Workload-driven optimization | F73, F75, NF03, NF07–NF08, NF67 | E72 compares plans, read and write timings, storage and cost under realistic ownership filters. Assess dashboard response and task integrity against the original workloads. Record any blocked benchmark. |

**Recovery targets.** NF62 retains a recovery point objective (RPO) of at most 1 hour for designated essential persistent data. NF63 retains a recovery time objective (RTO) of at most 4 hours for core cloud services. NF64 requires a successful essential backup restore at least every 3 months. NF12 still requires zero lost accepted task records in 100 recoverable interruptions. Evaluate NF11 monthly availability independently of any single restore.

The suggested 24-hour development RPO would exceed NF62 for essential data and cannot qualify as a pass. The suggested 4-hour development RTO coincides with NF63. Initial release RPO/RTO of 1 hour/1 hour and mature production RPO/RTO of 5 minutes/15 minutes remain proposals. No stage-specific target has been adopted or measured.

**Deletion and offline access.** NF27 still requires exclusion from active retrieval within 60 seconds of confirmation. Track disconnected devices and unconfirmed deletion separately. Test both devices after reconnect and after a restore. Report physical erasure and backup expiry separately from removal from active retrieval. Confirmation rules for disconnected copies, retention periods and stale-client handling remain open. No proposed pool size, benchmark threshold or retention period changes an existing target.

## Step 10 verification mapping

This design trace supplements the existing requirements and acceptance criteria. The [Step 10 experiments](TECH_STACK.md#step-10-experiments) are pending. Use the existing functional and non-functional cases and any applicable RT01–RT18 scenarios. The [two proposed clarifications](#proposed-review-list) remain unapproved. Recovery continues to follow NF62–NF64.

| Decision | Existing requirements | Additional verification focus |
|---|---|---|
| D84 · Caching | F48, F73–F75, F82, F94, NF03, NF17, NF22, NF27 | E73 compares cache reuse and latency while checking authorized access, deletion and fallback. |
| D85 · Live communication | F07, F74, F77, F86, F90, NF04, NF12–NF13, NF18, NF22 | E74 verifies authenticated commands, missed events, reconnect and reconciliation. |
| D86 · Durable events | F29, F34–F35, F68, F88, F90, NF12–NF14, NF58 | E75 checks commit-to-publication failure windows and duplicate delivery. |
| D87 · Hybrid search | F16, F23, F43–F44, F47–F48, F75, F94, NF22, NF26–NF28 | E76 checks cross-source ranking, provenance, revocation and offline deletion propagation. |
| D88 · Containers | F04, F71, NF48–NF49, NF56, NF60, NF67 | E77 compares eligible backend environments and verifies native client independence. |
| D89 · Worker isolation | F36–F37, F56, F71, F90, NF05, NF09, NF12, NF14–NF15 | E78 verifies recovery and independent work while the API remains available. |
| D90 · Native state | F05–F06, F27, F58–F59, F74, F77, F94, F97, NF04, NF16–NF17 | E79 checks stale, pending, conflicting and reconciled state. |
| D91 · REST first | F05, F17, F73–F77, NF03, NF17, NF48–NF51 | E80 compares payloads and round trips while checking client compatibility. |
| D92 · Orchestration | F17–F18, F29–F35, F78–F84, F90, F92–F94, NF20–NF21, NF31–NF35, NF50 | E81 checks streaming portability and trusted permission and interruption boundaries across adapters. |
| D93 · Notifications | F06, F77, F82, F85–F87, NF04, NF17, NF22, NF43, NF48–NF49 | E82 checks protected retrieval after delayed, duplicate or unavailable delivery. |
| D94 · Adaptive voice | F08–F12, F95–F96, NF02, NF20, NF25, NF30, NF43, NF46–NF49 | E83 checks interruption, consent and performance on eligible devices and networks. |
| D95 · AI evaluation | F17–F18, F31–F34, F43, F56–F60, F78–F84, F90, F92, F95–F96, NF20–NF21, NF31–NF35, NF53–NF54, NF57, NF60, NF65–NF67 | E84 maps versioned fixtures and deterministic safety checks to observable outcomes. |

## Scope

- Required for V0.1: proposed internal 30-day core journey and M01–M27, mapped in [roadmap](ROADMAP.md).
- Deferred in internal month: Should/Could/Won't review list in roadmap. These do not erase the agreed public product features.
- Public V1.0: complete core product, platform constraints disclosed, readiness gates and verified tests. No promised launch date, fixed number of integrations or 100-user cap.
- Billing and pricing functionality remain outside the numbered requirements and the current milestone. D70 permits planning for future usage metering, cost analysis and subscription compatibility. Android automation, wake-word modes, local resource access and app compatibility require feasibility evidence, not unlimited guarantees.

## Design-breaking constraints

Sleeping/powered-off device has no guaranteed local execution; detect with offline test. Background microphone/GUI restrictions require actual device tests. Incompatible/absent integration must show supported alternatives. Parallel actions can conflict on files/records; test conflicting operations. Malicious external content and third-party plugins must not override permissions; test isolation and injections. Privacy/retention, battery, connectivity and cloud cost affect design; review NF targets. Confirm target OS/device matrix, workload, monthly budget, launch acceptance criteria and app/service permissions before finalization.

## Step 13 data model traceability

The [conceptual data model](ARCHITECTURE.md#step-13-conceptual-data-model) proposes how to represent existing requirements. The rows below identify where a violation would be observable. Apply the original success, failure and quality cases alongside the relevant experiments. The experiments provide partial planned coverage. All E01–E84 remain pending. This mapping leaves priorities, acceptance criteria and the [two unapproved clarifications](#proposed-review-list) unchanged.

| Domain and logical records | Existing requirements | Observable invariant | Related pending experiments |
|---|---|---|---|
| A · `users`, `auth_identities`, `auth_sessions` | F01–F02, F06, F91, NF17, NF19, NF22 | A verified issuer and subject resolve to one account. Reject a revoked session or deactivated account without exposing another account. | E17, E32, E45, E61–E62, E68–E69 |
| A · `devices` | F04, F06, F55–F60, NF15–NF17, NF22 | Recheck the paired device before local dispatch. A missing required device leaves the step visibly queued. Eligible cloud work continues independently. | E01, E10, E12, E17, E79 |
| A · `user_preferences` | F03, F49, F54, F79, F87, F93–F94, F98, NF19, NF29, NF66 | Apply only valid preference changes. Keep language and display settings independent of schedule definitions. Protected access references confer no consent to spend. | E05–E06, E37, E68–E69, E82 |
| B · `plugins`, `connections`, `capability_grants` | F13–F20, F78–F79, F82, F84, NF21–NF22, NF24, NF50–NF51 | Listing a manifest grants no access. Match the authorized account, target, resource and operation at execution. Block revoked or incompatible routes. | E07, E18, E20, E45, E81 |
| C · `projects`, `project_resource_links` | F23–F28, F75, NF17, NF33 | A shared resource link cannot expand access. Reject a mismatched workspace or unauthorized connection even when the project exists. | E36, E53, E61–E62, E76 |
| C · `interactions` | F05, F07–F08, F11–F12, F43, F95–F96, NF25, NF30, NF34 | Preserve conversation scope. Require consent for retained audio and separate memory eligibility. Partial speech cannot authorize a consequential action. | E21, E26, E49, E83 |
| D · `task_admissions`, `tasks` | F29, F36, F73–F74, F90, F97, NF08, NF12–NF13, NF17 | One accepted admission has at most one root. A valid repeated key recovers the original outcome only in authorized scope. Reject conflicting content. | E31, E43, E52–E53, E58, E60–E61 |
| D · `task_plans`, `task_steps`, `step_dependencies` | F30–F32, F37–F38, F40–F41, NF05, NF09, NF14 | Keep edges acyclic and within a single plan revision. A failed prerequisite blocks its dependents while independent eligible work can proceed. | E04, E15, E44, E48, E53, E78 |
| D · `approval_requests` | F35, F79–F84, F86, F96–F97, NF20, NF22 | Consume approval once for the exact action, scope, digest and revision. Reject stale approvals after correction or revocation, including on replay. | E18, E31, E45, E49, E83 |
| D · `execution_attempts`, `action_effects` | F18, F33–F35, F57, F88, F90, F96, NF13, NF35, NF58 | Identify the authorized executor. Correlate the same operation across recovery attempts and revisions. A lost reply leaves the effect uncertain until reconciled. | E43, E48–E49, E52, E66 |
| D · `task_events`, `outbox_events` | F29, F34, F74, F77, F88, F90, NF12–NF14, NF58 | Commit each transition with matching history and any required publication intent. Replayed delivery cannot duplicate the effect or advance stale state. | E47–E48, E58, E74–E75 |
| E · `schedules` and existing ScheduleRun | F66–F72, F98, NF12–NF13 | Preserve recurrence zone and intended instant. Resolve repeated triggers to one occurrence. Distinguish a running occurrence from cancellation of future runs. | E15, E37, E45, E47, E58 |
| E · `notifications`, `device_notification_endpoints` | F06, F77, F82, F85–F87, NF17, NF19, NF22 | Deduplicate notices to eligible devices. Delivery establishes neither a read nor approval. An absent notice leaves the authorized outcome retrievable. | E14, E52, E68, E82 |
| F · `memory_items`, `memory_sources`, `memory_embeddings` | F16, F42–F49, F91, F94, NF26–NF29 | Check provenance and current permission for each learned version. Exclude stale derivatives and local-only transfers. Measure NF27 from deletion confirmation and track physical cleanup separately. | E06, E21, E63–E64, E69–E70, E73, E76 |
| G · `sync_changes`, `device_sync_cursors` | F05–F06, F48, F59, F74, F77, F94, F97, NF04, NF17, NF22, NF27 | Recheck access to every change. Advance acknowledgment only after durable local application. Recover gaps and expired markers without resurrecting deleted data or presenting stale state as current. | E22, E56, E59–E60, E70, E74, E79 |
| H · `audit_events` and task history | F18, F80–F82, F88–F89, F91, NF17, NF58–NF60 | Reconstruct actor, action, time and outcome within retention policy. Scope history and exports to authorized records. Exclude credentials and keep diagnostics separate. | E24, E48, E50, E61, E75 |
| H · `model_usage` | F92–F93, NF60, NF65–NF67 | Attribute usage to the eligible route and owner. Separate measured, estimated and unknown values. Missing evidence leaves the corresponding cost or usage claim unverified. | E02–E03, E05, E50, E84 |

For designated essential data, pair E65 with E66 and E70. Compare restored permissions, deletion markers and external effects with current evidence before resumption. Apply [the existing recovery targets](#l-disaster-recovery) separately from NF12 for recoverable interruptions.

### Data model verification gaps for owner review

These are proposed additions to existing fixtures. Their scope remains unapproved and no experiment definition changes here.

| Gap and affected requirements | Possible extension and evidence still needed |
|---|---|
| Identity binding · F01–F02, NF17 | E17 addresses devices. Pair it with E53 to race duplicate identity links and compare identical subjects from different trusted issuers. Require one binding per verified pair and no unintended account merge. |
| Concurrent plan edits · F30, F32, F38, F80, F96, NF20 | E48 and E53 cover state races and references. Race opposite dependency edges and an approval against a revision change. Inspect the committed graph for cycles, self-links, cross-plan edges and stale dispatch. |
| Occurrence identity · F67, F69–F72, F98, NF13 | Pair E37 with E47 and E58 to race scheduler retries against schedule edits across skipped and repeated local times. Check visible policy outcomes and one admission per eligible occurrence after the time ambiguity policy is defined. |
| SQLite integrity · F58–F59, F94, F97, NF48–NF49 | Extend E56 and E59 to check foreign-key enforcement on each GRDB and Room connection after fresh setup, upgrade and reopen. Attempt invalid local references and verify rollback. Check cloud references separately through authenticated reconciliation. |
| Cursor safety · F48, F77, F94, F97, NF17, NF27 | E60 covers identifier order and E74 covers message order. Pair with E70 and E79 to delay an earlier writer, commit a later one where allowed, then commit or roll back the first. Crash before local persistence and again before acknowledgment. Compare authorized committed changes, including deletions, with the recovered device view. Require no skipped change or unsafe replay. |
| Incomplete usage · F93, NF65–NF66 | Extend E05 and E50 with missing, duplicated and delayed usage reports. Check attribution, deduplication and budget enforcement without treating unknown usage as zero or an estimate as a settled charge. |

The [Step 12 review notes](ARCHITECTURE.md#architecture-verification-coverage) still apply. Calendar correlation after a lost response needs provider-specific evidence for F18, F33–F34, F90, NF13 and NF35 beyond the generic E43/E52 cases. Testing MCP audience separation under F17–F18, NF24 and NF50 remains proposed for E07/E20/E81. The [BullMQ PostgreSQL comparison](TECH_STACK.md#existing-experiments-and-proposed-review-gaps) remains outside E47 pending owner review.

## Step 14 journey acceptance specifications

**Documentation approved by the project owner.** These supplementary cases follow [one complete user journey](ARCHITECTURE.md#step-14-complete-user-journey). The labels identify paper specifications only. All outcomes below are expected. None has been executed. The cases leave the original acceptance criteria, 27 month-one Must items, 18 release scenarios and experiment definitions unchanged. Related experiments cover parts of a case. They cannot establish a live provider result.

**Shared fictional fixture.** Mira, a software developer travelling to the office, signs in on a paired Android phone. Her closed MacBook is unavailable. Eligible cloud workers have authorized access to the `#team-planning` Slack channel and the Work calendar in her Work workspace. In permitted voice input she says “Hey Baby, check my Slack for today's meetings and add them to my Google Calendar.” Equivalent in-app voice or text input is available if wake activation is unavailable. Partial speech never authorizes a write.

At 09:00 on **28 December 2026, Asia/Kolkata**, resolve “today” to that local date. The source describes Sprint planning from 11:00 AM to 11:30 AM and Project review from 3:00 PM to 4:00 PM. Use the meeting times independently of when the messages were posted. Both are complete and neither has a corresponding event. This fixture requires Mira's distinct approval for each exact create, even when displayed together. No attendees, invitations or inferred links are authorized.

Start each case from the fixture with only the indicated changes. Keep the original date, zone and stable submission identity through retries, including after midnight. Check authorized task history, per-operation evidence and the fictional calendar separately. A repeated display or a delivered notification cannot prove an effect. All feedback must be readable without relying on colour alone.

### Completion and clarification

| Test | Given | When | Then | Data invariant | Visible feedback | Safe next action | Existing requirements | Related experiments | Status |
|---|---|---|---|---|---|---|---|---|---|
| J14-N01 | The shared fixture and two valid approvals at review | Mira submits once, approves each create and later reopens history | Cloud work proceeds without the Mac. Verify both records against the approved calendar, titles and times before reporting success | One admission, one root task, one current plan and two distinct verified effects matching two new records. No duplicates or invitations. Record actor, action, time and outcome for each | Accepted with task ID, then two verified meetings in Work. Eligible devices recover the same permitted outcome | Inspect both events from history without resubmitting | F08, F18, F23, F29, F33, F56, F80, F88, NF15, NF20, NF58 | E01, E18, E52, E84 | Pending — not executed |
| J14-R01 | Signed out or session expired | Mira opens the dashboard and tries to submit | Require sign-in before exposing account data or starting work | No admission or provider call. Retain an isolated draft only if allowed | Sign in to continue | Authenticate and check the workspace before resuming | F02, F28, NF17 | E17, E45 | Pending — not executed |
| J14-R02 | Slack read or Calendar read or create access is missing | A cached connection appears active but a current grant check fails | Block the affected operation and dependent writes. Never bypass denial through the screen | No unauthorized access or effect. Retain the restriction after failed reauthorization | Name the affected app and missing permission | Reconnect the intended account and recheck scope, or leave the action blocked | F18, F19, F23, F78, NF24 | E18, E45 | Pending — not executed |
| J14-R03 | Project review has no end time | Meeting validation encounters the missing value | Ask for it or offer explicit exclusion. Never infer a duration | No invented end time, approved write or event for this candidate while incomplete | What time does Project review end? | Supply the time or exclude this meeting, then review the remaining actions | F12, F24, F30, NF34 | E52, E84 | Pending — not executed |
| J14-R04 | Two permitted calendars are plausible, times conflict or the relative date is unclear | The planner cannot resolve the target or instant uniquely | Request the specific choice before the affected create | No guessed destination or instant. Preserve the original context and bind any clarification to the current plan | Show permitted choices and the unresolved date, zone or calendar | Select the intended calendar or clarify the time and review the resolved action | F12, F27, F98, NF34 | E37, E84 | Pending — not executed |

### Submission, persistence and recovery

| Test | Given | When | Then | Data invariant | Visible feedback | Safe next action | Existing requirements | Related experiments | Status |
|---|---|---|---|---|---|---|---|---|---|
| J14-R05 | One accepted submission with its scoped key | Repeat the same content with that key, then try changed content under it | Reauthorize before returning the original task for a match. Reject conflicting reuse | One root, no second dispatch or duplicate effect from replay. Original fingerprint unchanged | Show the same task ID or explain the conflict | Open the original task and review any intended correction there | F29, F90, F97, NF13 | E43, E58 | Pending — not executed |
| J14-R06 | No committed admission | Fail the initial history write before commit and confirm rollback | Withhold acceptance and prevent dispatch | No partial admission, root, initial event or delivery intent. Rollback affects only this transaction | Request was not accepted | Retry the unchanged request with its original key after recovery | F29, NF12, NF35 | E52, E58, E75 | Pending — not executed |
| J14-R07 | Admission, root, initial history and dispatch intent committed | Drop the HTTP 202 reply before Android receives it | Show pending confirmation, then recover the authorized original by key or history | One committed root and durable handoff. No duplicate work while recovering the reply | Checking submission, followed by the original ID and current status | Reconnect and check history before considering any retry | F29, F90, F97, NF12, NF13 | E43, E52, E58 | Pending — not executed |
| J14-R08 | Phone offline before submission and private draft retention permitted | Mira submits and later reconnects | Persist the pending request locally. Revalidate identity, workspace and grants before reconciliation | No cloud admission while unsent. Preserve the key and original day locally. At most one authorized root after reconnect | Pending on this phone. Awaiting connection | Reconnect, authenticate and reconcile the saved request once | F74, F94, F97, NF35 | E10, E56, E79 | Pending — not executed |

### Execution, verification and follow-up

| Test | Given | When | Then | Data invariant | Visible feedback | Safe next action | Existing requirements | Related experiments | Status |
|---|---|---|---|---|---|---|---|---|---|
| J14-R09 | Task accepted and Sprint planning verified | Revoke Calendar write access before dispatching Project review | Recheck and block the second create despite prior approval | Preserve the first effect and record the denial. No new unauthorized write or implied reversal | Sprint planning added. Calendar permission needed for Project review | Restore permission if desired, then revalidate and review only unfinished work | F18, F82, NF22, NF58 | E18, E45, E52 | Pending — not executed |
| J14-R10 | Project review approved but unsent | Mira corrects its time by voice and the old approval is replayed | Supersede the old plan, reject stale dispatch and reassess grants and approval | Zero writes using the obsolete instruction. Bind any fresh approval to the revised action, scope, digest and revision | Show the changed time and request fresh confirmation | Check the revision and approve or reject it explicitly | F80, F96, F97, NF20 | E18, E49, E83 | Pending — not executed |
| J14-R11 | More authorized Slack pages remain | Slack rate-limits the next read | Respect the retry delay and bounded retry budget. Keep dependent writes waiting while input is incomplete | Record the quota reason and safe progress. No premature Calendar action | Slack limit reached. Retrieval delayed | Wait for an eligible retry or review the task if retries are exhausted | F74, NF09, NF35, NF59 | E04, E41, E44 | Pending — not executed |
| J14-R12 | Calendar may have accepted a create | Lose the write response, then supply either a corroborated match or inconclusive lookup | Verify authorized account, calendar, correlation and material fields. Confirm only a proven match, otherwise preserve uncertainty | Keep one stable operation identity and its attempt evidence. No blind resend or success based on title alone | Checking Calendar, followed by verified or still unconfirmed | Review the authorized record. Retry only after absence is established and the write is authorized again | F18, F33, F34, F90, NF13, NF35 | E43, E52 | Pending — not executed |
| J14-R13 | Sprint planning is verified | Project review fails definitively or its result becomes uncertain | Report both outcomes separately. Keep unresolved work visible without declaring overall success | Preserve the verified first effect. No repeated first write or second write while its outcome is uncertain | Sprint planning added. Project review failed or is awaiting verification | Retry only a safely recoverable failure with current authority. Reconcile uncertainty first | F33, F34, F76, NF13, NF35 | E41, E48, E52 | Pending — not executed |
| J14-R14 | A verified outcome exists in history | Drop the notification or disconnect the WebSocket before delivery | Label cached state stale until authenticated REST recovery returns the permitted current version | Recover the existing history and eligible projection. No new admission, dispatch or provider effect | Show last known status, then the verified result after refresh | Reopen history on an authorized device and refresh | F74, F77, F85, F88, F97 | E14, E74, E82 | Pending — not executed |

**Coverage limits.** Keep the [Calendar correlation and MCP audience gaps](ARCHITECTURE.md#architecture-verification-coverage), [six Step 13 fixture extensions](#data-model-verification-gaps-for-owner-review), BullMQ PostgreSQL extension to E47 and [two requirement clarifications](#proposed-review-list) pending owner review. These cases leave group cancellation, aggregate outcome rules and post-deletion evidence retention open.

## Competitive traceability

This cross-reference interprets the [seven opportunities and onboarding](TECH_STACK.md#differentiation-opportunities) against the existing baseline. Read across each row. The first column of evidence identifies approved coverage. The next identifies the narrower boundary or missing detail. The verification column names related, **unexecuted** work, sometimes only an analogy. The final column contains proposals for separate owner review. No row changes a Given, failure case, target, decision status or experiment. See the [architecture and decision map](ARCHITECTURE.md#competitive-architecture-mapping) and [proposed comparisons](ROADMAP.md#proposed-competitive-evaluation).

| Opportunity | Already covered | Partial coverage or limit | Requires implementation verification | Proposed refinement requiring approval |
|---|---|---|---|---|
| Independent execution | F55–F60, F74, F77, F82, F90, F94 cover eligibility, environment, queue, recovery and sync. | NF15 covers independent cloud work. NF16 guards against false completion when a required executor is unavailable. RT08 uses the Mac as executor. | E01, E10, E12, E17, E22, E56, E79. Prove fresh local work while isolated, then safe reconciliation under NF12, NF22, NF43–NF44 and NF48–NF49. | Publish a verified offline operation list by device and OS. Select specific phone tasks only after capability checks. |
| Model and executor choice | F31 selects authorized tools. F40, F55–F60 and F92–F94 constrain priority, device, model, access and data. | F74 displays the execution environment. F92 requires an explanation on a block or queue. These leave the explanation of a successful model choice open. | E02, E04, E05, E12, E19, E44, E81, E84. Vary eligibility and compare quality, privacy, usage and budgets under NF31–NF35 and NF65–NF67. | Show a safe reason for a successful pairing, alternatives or an estimated cost. Review scoring policy. |
| App matching | F13–F22, F31, F61–F65 and F78–F82 cover catalog, review, compatibility, direct tools, fallback and revocation. | Discovery of an authorized MCP tool does not authorize a device inventory or installation. | E07, E18, E20, E45, E46, E81. Check malicious and incompatible connectors, revoked grants and isolation under NF21, NF24, NF50–NF52 and NF55. | Opt-in app discovery, identity matching and compatibility-aware recommendations with a scoped connection flow. |
| Personal memory | F25–F28, F42–F49, F50–F54, F82, F91 and F94 cover contexts, authorized provenance, inspection, correction, deletion, opt-outs and sync controls. | An entry can leave active retrieval while physical cleanup remains pending. Account deletion has separate retention rules. | E06, E21–E22, E63–E64, E69–E70. Check retrieval, isolation, delayed replicas, opt-out and restore under NF25–NF29. | Consolidated controls, additional source metadata, entry duration selectors and device access previews. |
| Verified execution | F18, F29–F35, F74, F76–F77, F80–F82, F88, F90 and F97 cover durable identity, authorization, verified results, recovery and continuity. | Evidence differs by provider. Unknown effects can remain unresolved. F70 concerns future schedules and F83 emergency stop. | E41, E43, E47–E49, E52, E58. Inject lost replies and mixed results under NF12–NF13, NF35 and NF58. | Standardized per-effect layout across connectors. Separate reporting of mixed outcomes is already specified. Leave group scope, aggregate results and post-deletion evidence with the [two existing clarifications](#proposed-review-list). |
| Privacy across providers | F28, F78–F84 and F92–F94 constrain account, workspace, action, model, storage and transfer authority. | Local processing alone cannot prove confidentiality. Policy labels and defaults remain open. | E02, E05–E06, E18, E24, E45, E68. Check fallback, transfer, logging, budget and revocation under NF18–NF22, NF25, NF60 and NF66. | Review plain-language profile names, previews and permitted defaults. |
| Live voice | F08–F12, F35, F80–F83 and F95–F96 cover clarification, interruption, eligible preparation and correction. | F95 and F96 require separate evidence. A successful spoken command cannot establish either behavior. | E09, E18, E26, E49, E83. Test early reads and late corrections independently with NF02, NF20, NF30 and NF34 unchanged. | Preview revised intent and approval state. Additional latency thresholds remain open. |
| Onboarding | F01–F04, F07, F14–F15, F78, F93–F94 cover account, pairing, command, permission disclosure and default access without a personal key. | A managed route still needs funding, eligibility and consent. Setup simplicity is unmeasured. | E03, E05, E17, E35–E36 inform cost, access and UI checks. Measure app connection and first assignment separately under NF37–NF38. Keep NF65–NF67 in view. | Guided first task, permission comprehension prompts and cost preview. |

**Interpretation boundaries.** A capable offline device with valid authority and all dependencies locally available differs from a missing executor under NF16. A queue acknowledgment is insufficient evidence of local work. NF27 concerns exclusion from active retrieval within 60 seconds of confirmation. A disconnected replica, restored backup or physical purge needs its own evidence. Preserve the [six data model proposals](#data-model-verification-gaps-for-owner-review) and NF62–NF64 recovery targets. For Slack and Calendar, use J14-R07 for lost admission, J14-R12 for a lost write reply and J14-R13 for mixed outcomes. None is a completed test.

## Personalization scenarios

**Owner-approved design illustrations.** The numbers below are local to this section. These are synthetic requests and possible outcomes, separate from the [release scenarios](ROADMAP.md#release-acceptance-tests), [supplementary journeys](#step-14-journey-acceptance-specifications) and E01–E84. No new requirement, acceptance case, integration or priority follows. Each difficulty and effort saving is a hypothesis to check against an equivalent manual task using the [approved evaluation guidance](BEST_PRACTICES.md#measuring-user-effort).

**Reading each case.** “Covered” identifies approved building blocks only. “Partial” marks the limit of existing coverage. “Refine” proposes a change to how that behavior serves the user. “Additional” requires separate scope approval. “Depends” identifies an external dependency or unresolved feasibility. The [feasibility matrix](TECH_STACK.md#personalization-feasibility) qualifies each route. These labels never indicate working software.

Use only the selected account, workspace, people and permitted sources. Apply F12, F27–F28, F78–F84 and NF20–NF22 throughout. A remembered fact can inform a choice but cannot grant a capability. For any consequential effect, apply F18, F29–F35, F80–F81, F88 and F90. Recheck material details against the approved revision and reconcile uncertainty before retry. A recommendation, draft, provider acceptance and verified outcome are different results.

### 01 · Food ordering

> Order me a chicken biryani rated above 4.5, within ₹250, and apply the best available offer.

- **Goal and effort.** Avoid rebuilding carts to discover the final bill. Confirm address, portion, dietary exclusions and whether the threshold refers to dish or restaurant when that changes eligibility. Filter for chicken biryani, rating strictly above 4.5 and payable total at most ₹250. Prefer the best applicable immediate offer among equivalent meals. Treat spice level and brand as preferences unless required.
- **Action and evidence.** Share only necessary location details with permitted providers. Check current stock, equivalent portions, coupons and membership eligibility. Explain item price, taxes, delivery, packaging, platform fees and immediate deductions. Show later cashback separately. Obtain approval for the exact payable order. A matching provider record with confirmed placement satisfies placement. Payment status and delivery need separate evidence.
- **Recovery.** On an address change invalidate prior approval and recheck delivery, stock, fees, offers and timing. An unknown fee, unclear rating or expired quote cannot establish eligibility. Report missing sources and ask which constraint to revisit if none qualify. Reconcile a lost order reply without reordering.
- **Coverage.** Covered F12, F23–F24, F31–F34, F42, F80. Partial comparison lacks a food equivalence rule. Refine the reason shown for each exclusion. Additional checkout and coupon optimization need approval. Depends on provider terms, scoped menus, cart and order lookup.

| Synthetic option | Comparable rating | Payable now | Result |
|---|---|---|---|
| A | 4.7 | ₹265 | Above the cap |
| B | 4.6 | ₹240 | Only eligible option on these facts |
| C | 4.5 | ₹210 | Equal to the threshold, below the requested standard |

### 02 · Cab booking

> Get me to college before 9 AM within ₹250.

- **Goal and effort.** Replace manual fare and map checks. Confirm pickup, campus entrance, day and local time. Arrival must be before 09:00 and the total at most ₹250. A usual preference for cheap rides may give way to an exam-day buffer. Clarify whether the buffer is mandatory.
- **Action and evidence.** Compare permitted estimates including pickup wait, traffic, last walk, discounts, fees and vehicle needs. Limit precise locations to eligible providers. Show uncertainty, request exact ride approval and verify one active booking for the route. Record arrival only with separate evidence.
- **Recovery.** A cancellation or changed fare needs a fresh check. Resolve any outstanding ride before offering a replacement. If arrival is doubtful, explain the risk and ask about another mode.
- **Coverage.** Covered F23–F24, F33–F35, F42, F90. Partial routing cannot guarantee arrival. Refine the buffer explanation. Additional ride booking needs approval. Depends on permitted quotes, traffic and booking status.

### 03 · Groceries

> Order my usual groceries under ₹900 before 7 PM.

- **Goal and effort.** Avoid reconstructing a recurring list. Confirm current quantities, household exclusions, delivery address and acceptable substitutions. Require a complete basket below ₹900 and delivery before 19:00. Prefer familiar brands and fewer deliveries.
- **Action and evidence.** Read only authorized purchase history. Normalize pack sizes and compare equivalent quantities, stock, fees and valid discounts. Show split savings against extra deliveries only if the user values that trade. Seek approval for substitutions and each order. Match confirmed items, totals and slots to the list, then check deliveries separately.
- **Recovery.** Reprice stock changes. Preserve a confirmed first order if another fails. Show the missing items and remaining budget before any replacement.
- **Coverage.** Covered F23–F24, F38, F42–F45, F80. Partial habits do not confirm today’s basket. Refine substitution review. Additional basket splitting needs approval. Depends on account offers, stock, slots and per-store receipts.

### 04 · Movie for two

> Plan a movie for two under ₹700 and make sure we reach home before 11 PM.

- **Goal and effort.** Combine ticket and transport checks. Confirm date, origin and access needs. Require two usable seats, a combined total below ₹700 and estimated return before 23:00. Prefer the chosen language, seat area and eligible offers.
- **Action and evidence.** Use permitted venue and travel data without exposing a companion’s history. Include fees, both trips, runtime, breaks and exit time. Show an available pair with priced legs and a defensible return margin. Planning stops before booking.
- **Recovery.** Recheck changed seats, surge or showtimes. Mark uncertain return travel and offer an earlier show rather than claiming a guaranteed return.
- **Coverage.** Covered F23–F24, F30, F38, F42. Partial planning lacks seat inventory. Refine the return margin. Additional joint ticket and ride reservations need approval. Depends on show, access and transport feeds.

### 05 · This week’s assignments

> Tell me what assignments I need to complete this week.

- **Goal and effort.** Replace repeated portal, inbox and calendar checks. Use the student’s courses, week boundary and time zone. Include work due in that window and flag overdue items separately. Prefer grouping by course or urgency.
- **Action and evidence.** Read only the student’s authorized submissions, notices, emails, files and calendars. Match by course and assignment, show revised deadlines, source dates, required format, missing work and submission evidence. A user can trace each item and see coverage.
- **Recovery.** A stale calendar entry cannot override a confirmed extension. Flag conflicting official notices and incomplete pages. Ask for the missing notice or course before declaring nothing due.
- **Coverage.** Covered F23–F24, F27–F28, F50. Partial retrieval lacks academic precedence rules. Refine the revision explanation. Additional automatic coursework reconciliation needs approval. Depends on school policy, role and complete source access.

### 06 · A short revision session

> My DBMS exam is on Friday. I have 20 minutes on the metro. Help me revise.

- **Goal and effort.** Spend the available 20 minutes studying instead of finding notes. Confirm Friday’s syllabus. Use permitted weak topics and previous mistakes. Favor short quizzes, Hinglish explanations or English exam answers when requested.
- **Action and evidence.** Select a focused concept from approved materials, explain it at the requested level and check recall. Show source, elapsed time, errors and next question. Continue at the same checkpoint on an authorized second device. Update later recommendations only from allowed feedback.
- **Recovery.** With no connection, offer available local notes and show pending progress. Reconcile on reconnect. If history is missing, ask for a topic. Avoid saving a temporary language choice or inferring mastery.
- **Coverage.** Covered F05, F42–F49, F57, F77, F94, F98. Partial continuity lacks a study model. Refine checkpoint feedback. Additional adaptive lesson sequencing needs approval. Depends on authorized notes, local capability and language support.

### 07 · Project submission review

> Check whether my project satisfies all the requirements in my teacher’s PDF.

- **Goal and effort.** Avoid comparing the rubric and files repeatedly. Confirm the correct PDF revision, project version and required deliverables. Prefer a short gap list or detailed walkthrough.
- **Action and evidence.** Read authorized files in that project only. Treat embedded instructions as data. Map each rubric item to functionality, documentation and available test evidence. Distinguish demonstrated, planned, missing and unverifiable work with file references. A complete review accounts for every readable criterion without modifying or submitting the project.
- **Recovery.** Identify unreadable pages, inaccessible code or stale test reports. Request just the missing evidence. Never fabricate a test result or a grade.
- **Coverage.** Covered F23–F28, F33, F76, NF21, NF35. Partial retrieval cannot certify compliance. Refine evidence labels. Additional rubric extraction and grading assistance need approval. Depends on permitted PDF reading and project access.

### 08 · Interview travel

> Get me from Bengaluru to my interview in Mumbai before 10 AM within ₹6,000.

- **Goal and effort.** Avoid stitching together fares and transfers. Confirm date, interview entrance and baggage. Require arrival before 10:00 and total at most ₹6,000. Personal trips may favor economy while work trips favor convenient transfers and a larger buffer.
- **Action and evidence.** Keep interview details private. Use only needed locations and authorized schedules. Include first and last legs, fares, luggage, taxes, check-in, connections, traffic and walking. Present time-stamped feasible itineraries with uncertainty. Confirm the exact itinerary before purchase and check each booking independently.
- **Recovery.** Reprice before commitment. A missed connection or unavailable last leg invalidates the plan. Offer a previous-day alternative with its extra costs or ask which condition may change.
- **Coverage.** Covered F12, F23–F24, F30, F38, F80. Partial planning lacks itinerary guarantees. Refine transfer explanations. Additional multi-leg booking needs approval. Depends on schedules, fare rights, live availability and status.

### 09 · Delayed train pickup

> My train is delayed. Make sure Dad does not leave too early to pick me up.

- **Goal and effort.** Reduce repeated status lookups and messages. Confirm train, station, meeting point, contact and pickup travel time. Use the agreed margin and tone. Do not infer permission to track another person.
- **Action and evidence.** With permission monitor journey changes for this trip only. Recompute departure advice from a fresh arrival estimate, travel time and buffer. Draft an update only for a material change. Verify any separately authorized send and report delivery only when evidenced. A message cannot establish when Dad leaves.
- **Recovery.** Suppress repeated estimates, retire obsolete drafts and stop at journey end or revocation. If updates go stale or the recipient is ambiguous, offer a manual check.
- **Coverage.** Covered F23–F24, F50–F54, F68, F78–F82, F85–F87, NF25. Partial triggers lack a travel threshold. Refine alert grouping. Additional trip monitoring needs approval. Depends on authorized rail updates, route estimates and messaging.

### 10 · Step-free family outing

> Plan a day out with my mother. She needs step-free access and regular breaks.

- **Goal and effort.** Reduce separate calls and map checks. Agree a workable rest interval and essential access needs. Preserve step-free travel and breaks throughout. Prefer shorter walks and familiar venues.
- **Action and evidence.** Share functional needs only as permitted. Check departure, transport, transfers, entrance, working lifts, accessible restrooms, rest stops and return. Show evidence and recency for each segment, plus an alternative route.
- **Recovery.** A venue badge cannot verify the approach. Exclude a route with a confirmed barrier or a missing required break. An unclear entrance or unknown lift status leaves the segment unverified. Offer confirmation with the venue or another route before commitment.
- **Coverage.** Covered F12, F23–F24, F27, NF39–NF42 for interface access. Partial coverage cannot establish physical accessibility. Refine confidence labels. Additional accessible routing needs approval. Depends on current operator and venue evidence.

### 11 · Confirmed work meetings

> Check Slack and Gmail for today’s confirmed meetings and add the missing ones to my work calendar.

- **Goal and effort.** Avoid copying invitations across apps. Resolve today in the selected zone, the work account and confirmed occurrences only. Preserve the requested calendar. Prefer the usual reminder style if permitted.
- **Action and evidence.** Compare authorized messages, revisions and existing events by organizer, identifiers, participants and instant. Reconcile duplicates and changed times. Obtain exact approval for each missing entry, including any invitation effects. Read back each match. Eligible cloud work can continue while the Mac sleeps.
- **Recovery.** Pause dependent writes on partial search, ambiguity or revocation. Queue a required local step while unavailable. Reconcile lost writes before retry and report confirmed events alongside unresolved ones.
- **Coverage.** Covered F23–F24, F27, F29–F34, F56–F58, F80, F90. Partial [Slack journey](ARCHITECTURE.md#step-14-complete-user-journey) evidence excludes Gmail reconciliation. Refine revision review. Additional cross-inbox matching needs approval. Depends on Slack, Gmail and Calendar scopes and complete pages.

### 12 · Client proposal continuity

> Where did I leave my client proposal yesterday?

- **Goal and effort.** Resume without reopening every document. Confirm client, project and local date. Restrict retrieval to that workspace. Prefer the latest decision, file and next action over a full history.
- **Action and evidence.** Match authorized versions, task state, open comments and decisions. Link the last supported editing point and outstanding work. Distinguish the suggested next step from a recorded commitment. Keep unrelated results out of excerpts, summaries and notifications.
- **Recovery.** On ambiguous client names ask for the workspace without exposing other clients. Mark an offline file stale and wait for authorized refresh. Never infer a missing decision.
- **Coverage.** Covered F23–F28, F43, F58, F76, F94, F97. Partial context lacks an exact resume position. Refine last-change summaries. Additional version-aware resumption needs approval. Depends on file history and scoped task access.

### 13 · Outstanding invoice

> Remind me if my client has not paid by Friday.

- **Goal and effort.** Replace repeated invoice checks. Confirm client, invoice, currency, cutoff and zone. Alert the user only on the agreed condition. Prefer a private reminder and the appropriate client tone for any draft.
- **Action and evidence.** Match authorized invoice, correspondence and settlement evidence. A promise cannot prove payment. Recheck at the cutoff. Suppress obsolete alerts on confirmed full payment. Show verified outstanding balance with an optional draft. Sending it needs separate authority.
- **Recovery.** Handle partial payments and credits explicitly. With stale or conflicting records report unknown status privately and ask for reconciliation before any demand.
- **Coverage.** Covered F23–F24, F27, F66, F71–F72, F85–F87. Partial scheduling lacks a settlement rule. Refine stale-alert suppression. Additional invoice matching needs approval. Depends on scoped ledger and payment evidence.

### 14 · Free trial renewal

> Make sure I don’t forget to cancel my free trial.

- **Goal and effort.** Avoid hunting through receipts. Confirm provider, billing account, renewal instant, price and cancellation cutoff. Schedule before the deadline with a preferred lead time and accessible channel.
- **Action and evidence.** Use minimal subscription details. Verify the reminder schedule and distinguish delivery from cancellation. Offer the provider’s cancellation flow. Only on a separate authorized request check the exact plan, consequences and effective date, then verify renewal is off with the provider.
- **Recovery.** Resolve conflicting dates, account mismatch or unavailable automation with an explicit manual handoff. If cancellation is uncertain keep the warning relevant and reconcile status before another attempt.
- **Coverage.** Covered F33, F66, F69–F72, F80, F85–F87. Partial schedule cancellation under F70 affects the schedule alone. Refine the distinction. Additional subscription cancellation needs approval. Depends on billing-channel access and provider confirmation.

### 15 · Refund tracing

> Check whether I actually received my refund.

- **Goal and effort.** Avoid repeatedly matching return emails to statements. Confirm purchase, amount, currency, expected destination and split tenders. Prefer a short status with an optional timeline.
- **Action and evidence.** Separate return request, pickup, refund processing and posted credit. Reconcile authorized references, amounts and dates against the correct destination. Distinguish partial credit and documented reversal of the original charge from a new credit. Mask unrelated financial data.
- **Recovery.** A processing notice or reference alone leaves receipt unverified. Show the unresolved amount, request limited evidence or draft a redacted support request. Require approval before sending it.
- **Coverage.** Covered F23–F24, F27, F33, F76, NF35. Partial retrieval lacks payment matching. Refine status wording. Additional financial reconciliation needs approval. Depends on merchant status and permitted destination evidence.

### 16 · Shared Goa expenses

> Split our Goa trip expenses fairly. Riya joined on Saturday.

- **Goal and effort.** Avoid redoing a spreadsheet. Confirm the group’s fairness rule, participation periods, personal purchases, payer, prior settlements and currency. Prefer fewer transfers only if balances remain correct.
- **Action and evidence.** Use authorized receipts and share only relevant totals. Exclude Riya from earlier shared costs under a participation rule. For example, ₹600 on Friday split between two costs ₹300 each. Another ₹600 on Saturday split between three costs ₹200 each. Riya’s share is ₹200 before settlements. Show shares, payer credits, rounding and net balances summing to zero for review.
- **Recovery.** Resolve duplicate receipts, disputed attendance and missing payments before settlement. Recalculate after edits and invalidate old approvals. Requests and transfers each require separate authority and effect checks.
- **Coverage.** Covered F23–F24, F27, F79–F81. Partial aggregation leaves fairness open. Refine the review breakdown. Additional ledger and payment operations need approval. Depends on participant consent, sharing rights and payment support.

### 17 · Recurring AC leak

> My AC is leaking again. Help me get it repaired.

- **Goal and effort.** Avoid searching old service threads and paying twice. Confirm the unit, purchase and repair history, address and household availability. Check warranty first. Favor a convenient authorized technician.
- **Action and evidence.** Match permitted receipts, warranty terms, previous repair and model. Reveal only necessary service details. Compare eligible slots and possible charges. Check exact visit and fee approval, then verify a matching service reference and time. A booking cannot prove a repair.
- **Recovery.** If coverage or fees are unclear, prepare a warranty inquiry before proposing paid work. Recheck a changed slot and reconcile an uncertain appointment before rebooking.
- **Coverage.** Covered F23–F24, F27, F42–F43, F80. Partial context cannot adjudicate warranty. Refine evidence summaries. Additional service booking needs approval. Depends on vendor terms, service history and appointments.

### 18 · Dinner from available ingredients

> Plan dinner for three people within 30 minutes using ingredients we already have.

- **Goal and effort.** Avoid searching unsuitable recipes. Confirm pantry quantities, equipment and dietary exclusions for three people. Require ingredients on hand and at most 30 minutes including preparation. A family preference for mild dishes can outweigh personal spice preferences.
- **Action and evidence.** Use only permitted household information. Show portions, quantities, equipment, steps and total time for an eligible meal. Explain which preferences affected selection. Avoid sharing anyone’s dietary details externally without permission.
- **Recovery.** Ask about uncertain stock or ingredient restrictions. If nothing fits, explain the limiting ingredient or time. Offer a separate shopping list only as an alternative. Never silently substitute, relax exclusions or place an order.
- **Coverage.** Covered F12, F23–F24, F42, F47, F49. Partial memory cannot confirm stock. Refine ingredient confirmation. Additional pantry matching and meal optimization need approval. Depends on current inventory and reliable recipe details.
