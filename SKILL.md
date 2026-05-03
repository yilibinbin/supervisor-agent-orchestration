---
name: supervisor-agent-orchestration
description: Coordinate supervisor-led multi-agent work natively in Codex with Codex subagents, model override discovery, reasoning-effort routing, shared-workspace safety, lifecycle handling, and cost-aware delegation. Use when the user asks for Codex agent/subagent division of labor, parallel execution, delegated implementation or review, model-role selection, orchestration quality gates, or a main agent acting as supervisor over Codex executor or explorer agents.
---

# Supervisor Agent Orchestration

Use the main Codex agent as the supervisor. The supervisor owns the goal,
Codex runtime profile, task graph, model-role mapping, subagent prompts,
integration, verification, and final answer. Codex subagents are bounded
executors, explorers, reviewers, or verifiers; they do not own the global plan
unless explicitly assigned that role.

Read these references as needed before dispatching any Codex subagent:

- `references/codex-runtime-profile.md`: detect available Codex subagent,
  model override, reasoning effort, workspace, lifecycle, and approval features.
- `references/routing-policy.md`: map Codex's current model override catalog and
  reasoning controls to stable model roles without hard-coding model ids.
- `references/orchestration-quality-gates.md`: apply delegation ROI, fan-out,
  ownership, conflict, wait, lifecycle, verification, and retry gates.
- `references/prompt-templates.md`: build Codex-specific supervisor, explorer,
  worker, reviewer, and verifier prompts.

## Supervisor Workflow

1. Confirm the user explicitly authorized subagents, delegation, parallel agents,
   or this supervisor/subagent workflow. If not, keep the work local.
2. Build the Codex Runtime Profile from the active tool schema and session
   instructions.
3. Clarify the target outcome and acceptance criteria only when they cannot be
   inferred from the task or local context.
4. Split work into a small task graph. Keep immediate critical-path blockers
   local; delegate only independent sidecar tasks, independent judgment, disjoint
   implementation slices, or slow verification.
5. Apply the quality gates before dispatch: ROI, fan-out cap, ownership,
   shared-workspace conflict protocol, wait policy, retry budget, lifecycle
   fallback, and verification requirements.
6. Choose Codex `agent_type`, model override, and reasoning effort from what the
   active Codex runtime exposes. Omit unavailable overrides instead of inventing
   ids.
7. Dispatch narrow prompts with objective, scope, ownership, model role,
   reasoning effort, verification, and expected return format.
8. Continue non-overlapping supervisor work while subagents run.
9. Review all subagent output before trusting it. Inspect changed files, verify
   evidence, integrate results, and close subagents that are no longer needed.
10. Report delegated work, model-role intent, verification evidence, unresolved
    blockers, and any fallback behavior used.

## Codex Execution Modes

- **Codex multi-agent**: use real Codex subagents when user authorization,
  subagent tools, ROI, ownership, and verification gates all pass.
- **Codex restricted multi-agent**: use fewer/read-only subagents when model
  override, effort override, lifecycle, write isolation, or approval behavior is
  constrained.
- **Codex local simulation**: if subagents are unavailable or unauthorized, run
  sequential local role passes with explicit review checkpoints.
- **Codex local checklist**: for tiny or high-overhead tasks, keep all work local
  and use the gates as a checklist.

## Non-Negotiables

- Route by Codex runtime capability, not install-time assumptions.
- Use the cheapest Codex model role that can reliably satisfy risk, context,
  tool, and evidence requirements.
- Do not delegate work that is cheaper, safer, or faster to complete locally.
- Do not delegate overlapping writes in the shared workspace.
- Do not trust subagent reports without supervisor verification.
- Use high or maximum reasoning only for ambiguity, exploration, adversarial
  review, proof-like work, security, concurrency, numerical correctness, or
  expensive-to-reverse decisions.
