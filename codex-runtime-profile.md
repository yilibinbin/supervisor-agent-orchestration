# Codex Runtime Profile

Build this profile before dispatching Codex subagents. Use the active Codex
tool schema and session instructions as the source of truth. Do not rely on
install-time model tables.

## Capability Fields

| Field | Values | Why it matters |
|-------|--------|----------------|
| `subagents_authorized` | yes/no | Codex subagents may be used only when the user explicitly requested subagents, delegation, or parallel agent work |
| `spawn_agent_available` | yes/no | Determines whether real Codex delegation is possible |
| `agent_types` | list | Determines whether to use `explorer`, `worker`, or default agents |
| `model_overrides` | list/none | Determines which concrete model override ids can be used |
| `reasoning_efforts` | list/none | Determines which effort overrides can be used |
| `can_wait` | yes/no | Determines whether the supervisor can block on subagent results |
| `can_close` | yes/no | Determines whether completed subagents can be cleaned up |
| `can_interrupt` | yes/no | Determines whether mis-scoped subagents can be redirected |
| `shared_workspace` | yes/no | Codex subagents usually share a workspace or fork; conflicts still require supervisor review |
| `write_permissions` | none/read-only/workspace/broad | Determines whether worker subagents may edit files |
| `sandbox_mode` | read-only/workspace-write/broad | Determines whether commands or writes can proceed |
| `approval_model` | none/manual/automatic/policy | Determines whether commands may pause for approval |
| `network_access` | none/restricted/available | Determines whether research/install subtasks need fallback |
| `max_safe_agents` | number | Caps fan-out for this session |

If a field is unknown, choose the safer behavior: fewer subagents, no parallel
writes, omitted model overrides, omitted effort overrides, and stronger
supervisor verification.

## Codex Agent Type Mapping

| Work type | Prefer | Notes |
|-----------|--------|-------|
| Read-only codebase question | `explorer` | Ask specific questions and require exact evidence |
| Bounded implementation | `worker` | Assign disjoint ownership and changed-path reporting |
| Verification/test triage | `worker` or `explorer` | Use worker for commands/patches, explorer for read-only diagnosis |
| Adversarial review | `explorer` or default | Keep read-only unless the user requested fixes |
| Integration/final answer | local supervisor | Supervisor owns merge, verification, and reporting |

## Codex Execution Mode Selection

Use the cheapest safe mode whose gates pass:

1. **Codex multi-agent**
   - `subagents_authorized=yes`
   - `spawn_agent_available=yes`
   - ROI, ownership, lifecycle, and verification gates pass
2. **Codex restricted multi-agent**
   - subagents are available, but model overrides, effort controls, wait/close,
     write permissions, or approvals are constrained
   - use fewer agents, prefer read-only agents, and encode missing controls in
     prompts
3. **Codex local simulation**
   - subagents are unavailable or unsafe, but the supervisor can run sequential
     local passes such as `[Explorer pass]`, `[Worker pass]`, `[Review pass]`
4. **Codex local checklist**
   - delegation is unauthorized, unavailable, unsafe, or not worth the overhead
   - keep all work local and report that no subagents were used

## Current Runtime Rule

At every use, re-read the currently exposed Codex model override and reasoning
effort list. A skill installed last week must not assume that today's Codex
model catalog is unchanged.
