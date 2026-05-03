# Orchestration Quality Gates

Apply these gates before dispatch, while Codex subagents run, and before
claiming work is complete.

## Delegation ROI Gate

Delegate only when at least one condition is true:

- The subtask can run while the supervisor advances non-overlapping work.
- The subtask needs independent judgment, adversarial review, or separate
  evidence gathering.
- The subtask owns a disjoint write scope and should reduce wall-clock time.
- The subtask is slow verification or test triage that can run in parallel.

Keep work local when any condition is true:

- The next supervisor action is blocked on that result.
- Prompting, waiting, review, and merge cost likely exceeds local completion
  cost.
- The write scope overlaps unresolved work.
- The task is too under-specified to delegate safely.
- The user or Codex session has not authorized delegation.

## Fan-Out Caps

- Default execution fan-out: 1 agent.
- Default implementation plus verification fan-out: 2 agents.
- Default exploration fan-out: up to 3 agents for genuinely independent
  questions.
- Exceed 3 only when each task has a separate objective, ownership boundary, and
  verification path, and the supervisor can review every result.

## Critical Path Rule

Keep the next blocking decision or action local. Delegate sidecar work that can
proceed without blocking the supervisor.

## Ownership Rule

- Assign each Codex worker a disjoint file, module, or responsibility.
- Require every writer to list changed paths.
- Tell every subagent that other agents may be working and that unrelated
  changes must not be reverted.
- If write isolation is unavailable, prefer one writer at a time.

## Shared-Workspace Conflict Protocol

Use this protocol whenever Codex subagents can write into a shared workspace:

- Before dispatch, record the dirty state and decide which existing changes are
  user-owned or supervisor-owned.
- Assign a path ownership manifest for every writer.
- Record a baseline diff or file list before each writer starts when Codex
  exposes that information.
- Reject or re-review output that changes paths outside assigned ownership.
- After each worker returns, inspect changed paths before launching another
  writer or integrating results.
- If a path changed both inside and outside the assigned scope, stop delegation
  for that path and resolve locally.
- If Codex cannot support these checks in the current session, allow only one
  writer at a time or keep implementation local.

## Wait Policy

- Do not wait reflexively.
- Wait only when a result is required for the next supervisor step.
- While subagents run, do meaningful non-overlapping local work.
- Close or mark done subagents whose results have been reviewed and integrated.

## Retry And Escalation Budget

- Retry at most once at the same model role and effort.
- A second failure must change prompt, scope, model role, effort, evidence
  source, decomposition, or execution mode.
- Escalate from execution to implementation role when shared behavior, tests, or
  contracts are involved.
- Escalate from routine/balanced reasoning to frontier reasoning only when
  ambiguity, adversarial risk, or high reversal cost justifies it.

## Agent Failure Gate

- Subagent spawn failure: downgrade execution mode and continue locally.
- Timeout or missing wait support: use bounded agents only; ignore late output
  unless it can still be verified before synthesis.
- Empty or evidence-free output: retry once with narrower scope or keep local.
- Interrupted or approval-blocked subagent: inspect partial work and do not
  trust completion claims.
- Partial edits: run the shared-workspace conflict protocol before any further
  dispatch.

## Verification Gate

Before reporting success:

- Re-read the user request and relevant plan/checklist.
- Inspect subagent outputs and changed files directly.
- Run the focused verification command or explain why it cannot run.
- Confirm scans for stale model names, placeholder markers, and non-Codex scope
  leftovers when editing this skill.
- Report unresolved blockers separately from completed work.

Concrete checks for this skill package:

```bash
python3 /Users/fanghao/.codex/skills/.system/skill-creator/scripts/quick_validate.py /path/to/supervisor-agent-orchestration
PATTERN='TO''DO|\[TO''DO|gpt-''[0-9]|codex-''fast|codex-''strong|general-''frontier|general-''balanced|general-''routine|model ''tier|Current ''example'
rg -n "$PATTERN" /path/to/supervisor-agent-orchestration
SCOPE_PATTERN='other ''CLI|other ''app|cross-''platform|platform-''neutral|platform-''adaptive|provider-''neutral'
rg -n "$SCOPE_PATTERN" /path/to/supervisor-agent-orchestration
rg -n 'references/(codex-runtime-profile|routing-policy|orchestration-quality-gates|prompt-templates)\.md' /path/to/supervisor-agent-orchestration/SKILL.md
```
