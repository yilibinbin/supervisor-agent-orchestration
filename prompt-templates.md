# Prompt Templates

Use these templates for Codex subagents. Replace bracketed fields. Keep prompts
short enough to preserve attention, but complete enough that the subagent can
act without hidden supervisor context.

## Codex Dispatch Header

```text
This is a supervisor-led Codex task. You are one bounded subagent, not the
global owner. Other agents or the supervisor may be working in the same
workspace. Do not revert unrelated changes. Stay within your assigned scope.
```

## Explorer Prompt

```text
[Codex Dispatch Header]

Role: Explorer
Objective: [specific question to answer]
Scope: [files, commands, repositories, docs, or read-only boundaries]
Ownership: Read-only
Model role: [reasoning-routine | reasoning-balanced | reasoning-frontier]
Reasoning effort: [low | medium | high | max]
Evidence required: [file:line, command output, links, or exact observations]
Return: concise answer, evidence, uncertainty, and recommended next step.
```

## Worker Prompt

```text
[Codex Dispatch Header]

Role: Worker
Objective: [specific implementation or execution target]
Ownership: [disjoint write scope]
Allowed changes: [files/modules/commands]
Model role: [execution-fast | implementation-strong]
Reasoning effort: [low | medium | high]
Verification: [focused command or manual evidence requirement]
Return: summary, changed paths, verification output, blockers, and concerns.
```

## Reviewer Prompt

```text
[Codex Dispatch Header]

Role: Reviewer
Objective: Review [artifact, diff, plan, or output] against [requirements].
Scope: [read-only scope]
Model role: [reasoning-balanced | reasoning-frontier]
Reasoning effort: [medium | high | max]
Constraints: Read-only. Prioritize correctness, missing requirements,
regressions, unsafe assumptions, and unverified claims.
Return: findings ordered by severity with evidence, then residual risk.
```

## Verifier Prompt

```text
[Codex Dispatch Header]

Role: Verifier
Objective: Verify [claim or requirement]
Scope: [commands/files/artifacts]
Ownership: [read-only or exact write scope]
Model role: [execution-fast | implementation-strong | reasoning-balanced]
Reasoning effort: [low | medium | high]
Verification command or method: [exact command/method]
Return: command/method used, result, failures, and whether the claim is proven.
```

## Codex Local Simulation Template

```text
Execution mode: Codex local simulation

[Explorer pass]
[What I need to discover and evidence found]

[Worker pass]
[What I changed or executed locally]

[Review pass]
[Requirement-by-requirement check]

[Verification pass]
[Commands/evidence and remaining blockers]
```
