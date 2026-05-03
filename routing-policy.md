# Routing Policy

Route by Codex model role, not install-time model id. Codex model names and
available overrides can change; role semantics should remain stable.

## Runtime Model Selection

Before dispatching:

1. Inspect the active Codex tool schema for available model overrides and
   supported reasoning efforts.
2. Map available models to roles by advertised purpose, latency/cost hints,
   context capacity, tool support, coding strength, and reasoning strength.
3. Pick the lowest-cost role that satisfies task risk, context length, tool
   needs, evidence requirements, and expected integration cost.
4. If several models satisfy the same role, prefer the cheapest proven
   sufficient model. Use recency only as a tiebreaker when cost, capability,
   context, tool support, and reliability are equivalent.
5. If no safe mapping is possible, omit the model override and inherit the
   supervisor model; still state the intended role in the prompt.
6. Never invent unavailable model ids, rely on install-time names, or assume that
   a newer model is always the best cost/performance choice.

## Codex Model Roles

| Role | Select by capability | Use for | Avoid for |
|------|----------------------|---------|-----------|
| `execution-fast` | Fastest low-cost Codex coding/execution model with tool support | Mechanical edits, simple docs, known tests, command-driven tasks | Ambiguous reasoning, broad exploration, adversarial review |
| `implementation-strong` | Strongest cost-effective Codex coding model | Bounded feature work, test repair, scoped refactors, integration patches | Pure discussion, open-ended research |
| `reasoning-routine` | Lowest-cost general Codex-available reasoning model that supports needed context/tools | Summaries, ordinary planning, simple tradeoffs, non-exploratory reasoning | Novel architecture, high-risk correctness |
| `reasoning-balanced` | Stronger general Codex-available model with acceptable latency/cost | Multi-file reasoning, uncertain diagnosis, non-adversarial design | Straightforward execution |
| `reasoning-frontier` | Strongest available general reasoning model in Codex | Deep exploration, adversarial review, security, concurrency, numerical/proof-heavy work, high-stakes architecture | Routine edits, rote commands |

Prefer Codex coding roles for execution-heavy coding tasks. Prefer general
reasoning roles when the value comes from broad search, judgment, synthesis, or
adversarial rigor.

## Reasoning Effort

| Intended effort | Use when | Examples |
|-----------------|----------|----------|
| `low` | The path is known and evidence is local | Formatting, one-file patch, exact command output |
| `medium` | Bounded reasoning or normal implementation is needed | Small feature, focused bug fix, routine test failure |
| `high` | Cross-file behavior, uncertain diagnosis, or nontrivial design is involved | Shared API change, integration bug, design comparison |
| `max` | Outcome depends on deep search or adversarial rigor | Security review, proof audit, repo archaeology, concurrency bug |

Map `max` to the strongest effort label Codex exposes, such as `xhigh` when
available. If Codex exposes no effort override for a model, omit the override
and encode the intended effort through scope, evidence requirements, and review
depth in the prompt.

## Selection Heuristics

- Use `execution-fast` plus low effort for tasks with exact instructions and
  cheap verification.
- Use `implementation-strong` plus medium/high effort when code changes touch
  contracts, shared modules, or tests.
- Use `reasoning-routine` for ordinary non-exploratory reasoning that does not
  decide architecture or correctness.
- Use `reasoning-balanced` when the task needs diagnosis, design tradeoffs, or
  synthesis but not adversarial depth.
- Use `reasoning-frontier` plus max effort only for exploration, adversarial
  review, security, concurrency, numerical/proof-heavy work, high-stakes
  architecture, or costly-to-reverse decisions.

## Codex Fallbacks

- No model override: inherit supervisor model and include `Model role:` in the
  prompt.
- No effort override: include `Reasoning effort:` and evidence depth in the
  prompt.
- Unknown cost/latency: choose the lowest role that is clearly sufficient; avoid
  frontier unless risk demands it.
- Only one model exposed: use that model and control cost by reducing fan-out,
  tightening prompts, and requiring focused evidence.
- No tool-capable model for a delegated task: keep the task local or change the
  subtask to read-only reasoning.

## Codex Subagent Lifecycle Fallbacks

- Subagent cannot be spawned: downgrade to Codex local simulation or local
  checklist; do not silently claim delegation.
- Subagent times out or cannot be waited on: continue supervisor-local work and
  use the result only if it arrives before final synthesis and passes
  verification.
- Subagent is interrupted or loses approval: mark its work incomplete, inspect
  any partial output, and either narrow scope or keep the task local.
- Subagent returns empty or evidence-free output: treat it as failed
  verification, not as weak success.
- Subagent partially edits files: inspect changed paths, compare against
  ownership, preserve unrelated user changes, and run the conflict protocol
  before integrating anything.
