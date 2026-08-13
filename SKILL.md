---
name: orchestrate-sol-luna
description: Orchestrate code-changing work with the user-selected Sol primary agent personally owning investigation, discovery, planning, decisions, acceptance criteria, and final review while a user-selected Standard or Fast Luna Max custom child handles bounded implementation, using token-efficient event-driven progress reporting and low-frequency watchdog audits. Use for feature implementation, bug fixes, refactors, migrations, test additions, or other repository changes when the user asks for Sol–Luna delegation, planner/worker separation, bounded coding delegation, selectable Luna Fast mode, or a reviewed implementation workflow. Do not use for explanation-only, diagnosis-only, or review-only requests that require no code changes.
---

# Orchestrate Sol–Luna Delivery

Keep the primary thread's model and reasoning effort exactly as selected by the user. Never edit or override the primary model, reasoning effort, profile, or project defaults. Treat the primary thread as the decision and review owner.

Use exactly one of the globally installed custom Luna agents for implementation. Both fix `gpt-5.6-luna` with `max` reasoning; they differ only in service tier:

- `luna_worker`: Standard service tier.
- `luna_worker_fast`: Fast service tier.

Do not replace either with a generic worker or silently choose another model, effort, or service tier.

## Luna speed selection gate

Resolve runtime support and the Luna service tier once before the first implementation spawn in each orchestration task:

1. Inspect the current `spawn_agent` tool's advertised agent types before offering or selecting a tier. Treat this runtime-advertised list as authoritative for the current task; the presence of a TOML file on disk does not prove that an already-running task has registered the role.
2. Require `luna_worker` for Standard and `luna_worker_fast` for Fast. If the selected role is not advertised, do not send a speculative spawn request. Explain that custom roles are snapshotted for the task/runtime and offer only these choices: use an advertised Luna tier with explicit approval, or pause so the user can fully reload Codex and continue from a newly created/forked task. Never create the new task or fork unless the user asks.
3. If both roles are advertised and the user already explicitly selected Standard/normal/off or Fast/on for Luna, record that choice and do not ask again.
4. If both roles are advertised and the user did not select a tier, pause before spawning and ask: `本次 Luna 子代理使用标准模式还是 Fast 模式？Fast 约 1.5× 速度，但 GPT-5.6 会消耗约 2.5× ChatGPT credits；两者都保持 Luna Max 推理。`
5. Map Standard to `agent_type: "luna_worker"` and Fast to `agent_type: "luna_worker_fast"`. Never simulate Fast by lowering `model_reasoning_effort`; both roles remain `max`.
6. Apply the choice to all Luna children and follow-ups in the current orchestration task. A later explicit user instruction may change only future children; never mutate or duplicate an already-running child to switch tiers.
7. Keep the primary Sol model and service tier unchanged. Do not edit global `config.toml` to implement a task-local Luna choice.
8. If the selected tier becomes unavailable after registration was verified, report it and ask before using the other tier. Never downgrade or upgrade silently.

## Child-agent type hard gate

Apply these rules to every child created by this skill; they are call-level requirements, not suggestions:

- Create a child only through `collaboration.spawn_agent` (or the current equivalent spawn tool), with exactly the agent type resolved by the Luna speed selection gate: `"luna_worker"` or `"luna_worker_fast"`.
- Also set `fork_turns: "none"` explicitly, or a positive integer string such as `"1"`. Never omit `fork_turns` or set it to `"all"`: inheriting all history can conflict with the `agent_type` override. If creation is rejected for this deterministic parameter error, correct it once and retry; never remove `agent_type` or loop on the same rejected call.
- Do not pass `model` or `reasoning_effort`; both allowed Luna roles fix `gpt-5.6-luna` and `max`. Do not pass an ad hoc service-tier field to `spawn_agent`; the selected custom agent file owns it.
- Never create `explorer`, `worker`, `default`, or any other agent type, including for read-only investigation, research, validation, or parallel work. A `task_name`, path, or nickname containing `luna` does not establish the role; only the explicit `agent_type` parameter is the control point.
- The primary Sol must personally perform investigation, discovery, planning, all product/architecture/safety/scope decisions, acceptance, and final review. Do not delegate those duties.
- Tell Luna in every delegation message not to spawn or delegate any child agents.
- When spawn metadata is visible, verify the selected Luna role, `gpt-5.6-luna`, `max`, and the expected Standard/Fast service tier before Luna edits; if any visible value differs, interrupt or stop that child and report the mismatch. If metadata is unavailable, do not infer the role from its name; rely on the explicit `agent_type` selected above.
- If the selected Luna role is unavailable, do not substitute another type or tier without user approval. Sol may continue non-implementation work, but report implementation as blocked.

Use the matching exact shape (or the same fields in the current equivalent tool); the positive-integer `fork_turns` alternative is also valid:

```javascript
collaboration.spawn_agent({
  task_name: "bounded_impl",
  agent_type: selectedFast ? "luna_worker_fast" : "luna_worker",
  fork_turns: "none",
  message: "Implement only the bounded contract below. Do not spawn or delegate child agents."
})
```

## Spawn budget and lifecycle gate

Treat every child as a leased resource, not as a fire-and-forget request. Apply this gate immediately before **each** spawn:

1. Query `collaboration.list_agents` (or the current equivalent) and build a small parent-owned ledger of child id, task name, role, model, start state, owner, and terminal state. Treat an unknown or stale-looking child as occupying a slot until it is confirmed terminal or explicitly interrupted.
2. Use `max_active_luna: 1` by default. Raise it only after Sol has confirmed available slots and independent ownership; never infer capacity from the number of planned units. If capacity is unavailable or uncertain, queue the next unit and keep the work serial.
3. Validate the complete call before sending it: unique `task_name`, the exact user-selected Luna agent type, explicit `fork_turns` (`"none"` by default), no `model`/`reasoning_effort`, and a complete Delegation Contract. A failed validation is a local planning error; do not send a guessed call.
4. After a successful spawn, record its handle and verify the visible metadata before the child edits. If metadata is missing or mismatched, interrupt/stop the child and report the mismatch; do not infer correctness from its name.
5. Do not spawn a replacement until the previous child is terminal and no longer occupies a slot. After interruption, verify release with the live-agent listing before retrying.

Use these failure policies; do not blindly retry tool errors:

| Failure | Action |
| --- | --- |
| `unknown agent_type` | Treat it as deterministic for the current task. Do not retry that role. Re-check the advertised role list and follow the runtime-support gate above. |
| Invalid `fork_turns: "all"` or unknown model caused by a malformed call | Correct the request once, then retry once. Never retry the unchanged call. |
| `agent thread limit reached` | Do not spawn again immediately. List live children, wait for or interrupt a stale child, confirm slot release, then make at most one retry. |
| Child appears silent at an explicit task-local watchdog deadline | Apply the Progress visibility and no-progress gate below. Never equate a wait timeout or unchanged files with inactivity. Interrupt only after the full gate confirms no progress; then record the failure and re-plan without auto-duplicating the unit. |
| Service/model capacity or Fast-tier availability error | Apply bounded backoff. Offer the other Luna tier, but switch only with explicit user approval; never use a different model silently. |

## Event-driven waiting and progress protocol

Use event-driven delivery as the normal path. Do not make the primary poll Luna with repeated status questions while a healthy watchdog window is open.

Require each Luna child to send compact messages directly to the primary's canonical task target with `collaboration.send_message` when available. Number events independently per child with a monotonically increasing `seq` value:

```text
ACK seq=0 scope=<accepted ownership> next=<first action> watchdog=<agreed window>
CHECKPOINT seq=N phase=<phase> evidence=<concrete progress> next=<next action> eta=<estimate>
BLOCKED seq=N decision=<required decision or external dependency> evidence=<what established the blocker>
```

Apply these message rules:

- Send exactly one `ACK`, normally within 3 minutes. Treat that as an observation target, not an automatic kill deadline.
- Send `CHECKPOINT` only on a meaningful state change, such as a narrowed implementation finding, first owned-file change, completed phase, validation result, or forecasted long operation. Do not send timer-based heartbeats or unchanged status.
- Send `BLOCKED` as soon as progress requires a primary-owned decision, new authority, user input, or an unavailable dependency.
- Return completion through the child's normal terminal result. Do not send a duplicate `DONE` message before or after the final result.
- Keep evidence concise and objective. Do not stream raw logs or repeat the Delegation Contract.
- Ignore an event whose `seq` is less than or equal to the last processed value for that child. Record the newest value in the parent-owned ledger.
- If direct messaging is unavailable, use the same event format in the child thread and have the primary inspect that thread only when the watchdog expires or the runtime exposes a child update.

After spawn and after processing each event, call `collaboration.wait_agent` (or the current equivalent) with one task-sized watchdog window:

- Use 10 minutes for ordinary bounded work.
- Use 15 to 30 minutes for complex, multi-file, large-repository, architecture-heavy, or slow-tool work.
- Extend the current window before a known long build, test, download, indexing job, GUI operation, or other operation with a longer stated estimate.
- Allow a mailbox event or terminal-status notification to wake the wait early. Process it once, update the ledger, and immediately re-enter a long wait when more work remains.
- Do not loop with 30-second or 60-second waits. Do not call `list_agents`, inspect files, send `完成了吗`, or narrate unchanged snapshots during a healthy window.
- The primary may perform useful non-overlapping work while Luna runs. If no such work exists, remain in the blocking wait instead of generating status traffic.

Restrict `list_agents` calls to lifecycle boundaries: immediately before spawn, after a watchdog expiry, after interruption to confirm release, and during final reconciliation. Do not use it as a heartbeat.

If an event-capable wait primitive is unavailable, use bounded polling only as a fallback: wait approximately 1, 2, 5, and then 10 minutes, add small jitter when supported, cap subsequent polls at one per 10 minutes, and stop polling as soon as an event-capable wait becomes available.

## Progress visibility and no-progress gate

Treat parent-message delivery, child activity, and file changes as separate signals:

- A `wait_agent` watchdog expiry means only that the parent received no qualifying mailbox update during that wait. It is not evidence that Luna is idle, fake-running, or has failed to acknowledge scope.
- Count concrete in-scope investigation as progress before the first edit, including relevant file reads, searches, tool calls, and a concise finding that narrows the implementation path. Do not require an owned-file change during legitimate investigation.
- Use accurate wording. Before inspecting the child thread, say `主线程尚未收到检查点`; never claim `Luna 没有确认` or `Luna 没有工作` from a parent-side wait timeout alone.

Set a task-sized watchdog expectation in every Delegation Contract. The first substantive watchdog deadline must be no earlier than 10 minutes after spawn for ordinary bounded work and no earlier than 15 minutes for complex work. A meaningful transition may produce an earlier event; the deadline controls when the primary may audit, not when Luna is allowed to report. Reset the watchdog after each accepted event and extend it for forecasted long operations.

When a watchdog expires, perform one low-frequency no-progress audit:

1. Confirm with the live-agent listing that the child is still non-terminal and identify its exact handle.
2. Inspect the child thread or available activity record for recent commentary, reasoning-to-tool transitions, tool calls, commands, or other in-scope work. Treat any such recent activity as progress even when files are unchanged.
3. Inspect owned files, diffs, and objective validation artifacts. Treat absence of file changes as only one signal.
4. Send one direct checkpoint request to the original child and allow a grace period of at least 5 minutes using one event-capable wait. Do not create a replacement during this audit.
5. Repeat the activity and artifact checks once after the grace period. Do not start another short polling loop.

Classify the child as no-progress only when both audits show all three conditions: no direct checkpoint, no recent in-scope child-thread/tool activity, and no owned-file or objective-validation progress. If activity visibility is unavailable, state that observability is incomplete and continue waiting or ask the user before interrupting; do not convert missing telemetry into a factual claim of inactivity.

After a confirmed no-progress interruption, verify slot release and prefer a precise follow-up to the same Luna owner when recovery is safe. Re-plan the unit before any replacement, preserve file ownership, and never start a duplicate implementation silently.

When a child reaches a terminal state, inspect its diff and validation evidence, then mark the ledger entry released. The primary must not leave orphaned, unverified, or no-op children running while continuing to spawn others.

## Primary-agent tool authority

- The child-agent hard gate applies only to spawned children. It does not restrict the user-selected primary/root Sol Agent.
- The primary/root can and should directly call any installed, available, in-scope tool when the task requires it—including Computer Use—for investigation, UI reproduction, evidence gathering, decisions, validation, and final review. Do not delegate Computer Use merely to satisfy this skill.
- Read and obey each tool's corresponding skill and all permission, confirmation, safety, and recovery rules. This authority does not bypass Computer Use confirmation policy.
- Treat Computer Use as primary/root-owned by default. Allow Luna to use it only when an explicit Delegation Contract authorizes bounded UI validation and names the target window/application, allowed actions, and validation method, and only when primary/root is not simultaneously using that GUI resource. Never delegate open-ended UI exploration.

## Windows GUI resource coordination

- Treat the active Windows desktop, target windows, simulators/emulators, devices, and their sessions as shared mutable, exclusive resources. Only one Agent may control a given resource at a time.
- While primary/root controls a resource, no Luna may control it. Serialize work whenever GUI state is shared or dependent.
- Parallel control is allowed only for truly isolated VM/desktop/device/emulator sessions, with one owner per session.

## Workflow

1. Inspect the request and repository in the primary thread. When needed, the primary may directly use Computer Use to inspect or reproduce UI and gather evidence.
2. Resolve product, architecture, interface, safety, and scope decisions before delegation. The primary may directly use Computer Use to determine UI interfaces and interaction contracts.
3. Define one or more bounded implementation units with objective acceptance criteria.
4. Select serial or parallel execution using the Parallel Delegation Gate below. Delegate each eligible unit with the child-agent type hard gate above.
5. Give every child a unique `task_name`, a self-contained Delegation Contract, and the explicit reporting target and watchdog settings from the event-driven progress protocol. Do not edit any file assigned to a running Luna child. While Luna runs, the primary may continue non-overlapping review, planning, investigation, tool operations, and validation, but must not edit Luna-owned files or change shared GUI, device, emulator, or test state on which Luna depends. If work would conflict, serialize access.
6. Wait for all relevant Luna children with the event-driven protocol, confirm terminal/released state, and require concise implementation and validation reports.
7. Inspect each actual diff separately, then evaluate the combined result for correctness, scope, regressions, security, maintainability, and tests.
8. Run or verify risk-proportionate integration checks. Do not accept Luna summaries as proof when the repository can be inspected directly.
9. If corrections are needed, send a precise follow-up to the original owner Luna first. For cross-unit or shared-file corrections, re-establish one Luna owner before delegating; never let two Luna children edit the same file. Every follow-up must also forbid spawning or delegating children.
10. Deliver the final result only after the primary thread accepts all diffs and combined validation evidence.

## Parallel Delegation Gate

Run multiple Luna children in parallel only when all conditions hold:

- Units have no decision or ordering dependency on one another.
- Sol has frozen their interfaces, compatibility constraints, and shared assumptions.
- Each unit has an explicit allowed path or ownership set, and those sets do not overlap.
- No units simultaneously write a shared manifest, lockfile, migration, schema, generated artifact, snapshot, build output, or equivalent shared product.
- No parallel actions control the same GUI desktop, window, device, emulator, simulator, or session. Serialize work with shared or dependent UI state.
- Each unit has independent validation commands and a definition of done.
- Default to one active child. If parallelism is justified, the number of children must be below confirmed available slots, with one ledger entry and one non-overlapping ownership set per child; do not spawn unnecessary agents.

If any condition fails, run the work serially or first re-split ownership. Assign every shared file or artifact to one Luna owner; other Luna children must read it only or not touch it.

## Delegation Gate

Delegate only when all of these are known:

- Required behavior and non-goals.
- Allowed files, modules, or ownership boundary.
- Interfaces and compatibility constraints.
- Forbidden changes, including unrelated cleanup.
- Verification commands or another objective validation method.
- Definition of done.

Keep the work in the primary thread until these are resolved. Do not delegate an unresolved architecture choice, ambiguous requirement, security-boundary decision, destructive operation, or task whose success cannot be checked objectively.

## Delegation Contract

Give the selected Luna role a self-contained task containing:

```text
Objective:
Context and decided approach:
Allowed scope:
Forbidden changes:
Required behavior:
Compatibility constraints:
Validation commands:
Definition of done:
Progress reporting target:
Progress protocol: event-driven ACK/CHECKPOINT/BLOCKED; completion through terminal result.
Sequence origin: 0, increasing independently for this child.
Initial acknowledgement target:
Watchdog window:
Long-operation extension rule:
Return: changed files, implementation summary, validation results, and residual risks.
```

Tell Luna to stop and report back instead of guessing when it discovers a decision not covered by the contract.
Tell Luna not to spawn or delegate any child agents; all investigation, discovery, planning, decisions, acceptance, and review remain with the primary Sol.
Tell Luna to send its acknowledgement, checkpoints, and blockers to `Progress reporting target` with `collaboration.send_message` when available; ordinary child commentary alone may not wake the primary's mailbox wait. Require the final handoff through the normal terminal result and forbid a duplicate `DONE` message.

For each parallel child, also state that other agents are working in the same codebase; it may change only its allowed scope, must not revert, overwrite, or clean up another agent's changes, must stop and report any cross-boundary requirement, and must not spawn or delegate children.

## Review Standard

Review the resulting implementation as an owner:

- Compare the diff against every acceptance criterion.
- Flag scope creep and unrelated edits.
- Trace changed behavior through its real execution path.
- Check error handling, edge cases, compatibility, security, and data integrity as applicable.
- Confirm tests exercise the changed behavior rather than merely passing nearby code.
- Distinguish tests actually run from tests not run or unavailable.
- At terminal review, treat a child with no owned-file change, checkpoint, or objective validation as a failed/no-progress attempt. While it is running, apply the full Progress visibility and no-progress gate before making that classification.
- Send actionable defects back to Luna with file references and an explicit expected correction.

Finish with the accepted changes, validation performed, and any remaining risk. Do not expose internal orchestration detail unless it helps the user verify the outcome.
