# Agent, Tool, And Skill Design

Start with the simplest architecture that can produce a trustworthy result.
A single main loop with on-demand skills and tools is the default. Add
independent agents only when measurement or clear constraints justify them.

## Single Loop First

Keep a subagent separate only when at least one is true:

- **Context isolation:** it reads far more than the main agent needs to retain
  afterward, and a focused tool cannot simply return less.
- **Independent verification:** a fresh context checks the builder's diff or
  evidence without seeing the builder's reasoning.
- **Genuine parallel exploration:** separate slices need independent search or
  experiments, and partitioning avoids duplicate work.
- **Measured tool/instruction conflict:** the main loop demonstrably picks the
  wrong tool or cannot hold conflicting instructions, even after skills and
  tool search are applied.

These do not by themselves earn a separate context: a different persona, a
long prompt, many tools, or a fixed sequence. Persona belongs to one main
voice; fixed steps usually belong in a deterministic tool; long instructions
belong in an on-demand skill; large tool sets belong behind tool search.

When delegating, provide a scoped task, the minimum raw material, the required
result format, and what must be evidenced. Prefer raw results or structured
facts back to the caller over another model's summary.

Delegation has a price, so make it visible:

- Give each delegate a stable ID, role, input summary, and status, and keep a
  per-call trace of tool, input, output, and error. Without this, a failed run
  cannot be attributed to a step or rerun cheaply.
- Put explicit barriers between dependent phases: let research finish before
  analysis starts, and analysis before writing.
- Have delegates write large results to a known file path the caller reads
  directly, instead of compressing everything through a summary message.
- Split token-heavy reading into cheaper isolated contexts only when
  per-thread usage is metered and the setup is compared with a rigor-matched
  single-loop control. A team left to itself optimizes for thoroughness, not
  speed: when latency matters, make elapsed time visible to every agent and
  measure wall-clock honestly.

## Progressive Disclosure

Use three layers:

1. **Metadata:** a short name and a discriminating description of what the
   skill does and when it applies.
2. **Entrypoint:** a concise `SKILL.md` with the decisions and routing that
   apply whenever the skill is active.
3. **References, scripts, assets:** loaded or executed only for the relevant
   mode.

Keep entrypoints focused. Split detailed procedures into references when that
reduces context cost without hiding necessary routing. Bundle a script when
the same deterministic transformation keeps being rewritten.

## Tool Design

- Group calls by the user outcome, not by the underlying API shape.
- Enforce preconditions inside the tool and return an actionable message when
  the operation is invalid.
- Return raw data the main agent can reason about; avoid hiding facts behind a
  lossy model summary.
- Mark side-effecting tools so a runtime approval gate can protect them.
- Accept only declared tools; never pass an arbitrary tool name through.
- Put hard limits and budgets in the harness: write gates, call caps, turn and
  token limits, and a verifier that can reject an answer.
- Make error results visible to the model so it can recover without entering a
  retry loop.

## Isolation And Permissions

Prompt instructions are not a security boundary. When an agent runs code,
reads untrusted content, or holds credentials, the runtime must enforce:

- **Fail closed.** Missing, unreadable, or invalid policy denies the action;
  it never silently falls back to a weaker configuration.
- **Isolate both files and network.** Filesystem and network controls are
  separate requirements; neither substitutes for the other.
- **Allowlist explicitly.** Grant writes and outbound hosts by need, not by
  default, and scope them to the task at hand.
- **Fix the boundary at startup.** Policy the running agent can reach must not
  relax the boundary enforced before it started; keep the control channel
  outside the sandboxed process.
- **Keep secrets out of reach.** Pass the minimum read-only inputs needed, and
  never mount credentials, control configuration, or host sockets into the
  sandbox.
- **Treat extensions as untrusted input.** Review third-party plugins, skills,
  and dependencies before use. An approval or cached verdict is valid only
  for the exact artifact and policy version that produced it; when either
  changes, re-verify.

## Enforcement Hooks And Resume

- Evaluate permission before the side effect, using the declared tool name and
  structured arguments. Deny unknown or malformed requests by default and
  return a useful reason. A substring deny-list is a reminder, not a boundary;
  resolve paths and canonical targets before checking they remain inside an
  allowed root.
- Use lifecycle hooks for distinct jobs: pre-tool policy, post-tool error and
  recovery context, and a stop gate for completion conditions. Stop when a
  critical invariant fails. Hook feedback should reach the model without
  letting the model rewrite the policy that produced it.
- A tool subject to a guardrail must not be able to install, edit, or relax
  that guardrail. Missing or unreadable protection stops the action and asks
  the user; it never falls back or self-installs.
- When sessions resume from an external store, key them by project and
  session, validate identifiers and relative paths, and distinguish a missing
  session from an empty or corrupt one. Materialize only the needed state in
  an isolated temporary location with restrictive permissions, and remove
  copied credentials and temporary files afterward.

## Prompt And Skill Upkeep

- Put hard safety or policy limits in code where they can be enforced; in the
  prompt, explain the rule so the agent can communicate it.
- Move facts and reference material into files or lookup tools instead of
  copying them into the system prompt.
- Delete stale routing rules, possessive persona duplicates, and reminders
  written for older models.
- Prefer clear outcomes and reasons over long checklists. Leave the model room
  to choose a path when many paths are valid.
- If behavior is wrong, first improve the skill, tool output, or example
  rather than adding another sentence to the global prompt.
- Keep project instruction files current and specific: commands, architecture,
  and non-obvious gotchas. Delete lines that restate the code or have gone
  stale.
- A published identifier is a contract. Keep names stable, or rename through
  an explicit alias and migration. Validate every artifact in a set, not only
  the registered ones, and pin dependencies to immutable references.

## Evaluate Design Changes

Reuse the team's existing evals when possible. If none exists, gather about
ten realistic requests and agree on what "done" means before optimizing.

- Get it working on a capable setup first, with a baseline eval; only then
  optimize cost without crossing the quality bar.
- Grade the outcome, not the route or which helper happened to run.
- Keep one meaningful change per evaluation so the cause of a score change is
  clear.
- Run enough repetitions to understand noise.
- Track cost per completed task as well as pass rate: a pricier model can be
  cheaper if it finishes in fewer turns. Also watch latency, calls, unexpected
  writes or route changes, and failures in neighboring tasks.
- Make sure every important production chain has a task that covers the end of
  that chain.

Read traces, not only scores. A task can pass through a worse path or leave a
hidden regression.
