# aireal-agent-excellence

An evidence-first agent skill for reliable coding work, adversarial review,
read-only-first operational triage, gated migrations and rollouts, durable
long-task state, and runtime-enforced agent design.

This skill turns lessons from public engineering agents, skills, harnesses,
and review pipelines into operating procedures. It is procedural guidance for
an agent, not a model, library, or hosted service.

## What It Covers

| Mode | Reference |
| --- | --- |
| Fixes, verification, artifact checks, and evidence quality | [references/verification.md](references/verification.md) |
| Code, security, and patch review with false-positive control | [references/review.md](references/review.md) |
| Incident, CI, deployment, log, metric, and on-call triage | [references/operations.md](references/operations.md) |
| Large migrations, ports, and repeated bulk changes | [references/migration.md](references/migration.md) |
| Multi-session work, handoffs, resume checks, and drift detection | [references/long-running.md](references/long-running.md) |
| Tools, prompts, isolation, permission hooks, and agent loops | [references/agent-design.md](references/agent-design.md) |
| Prompt and skill iteration, graders, evals, and promotion gates | [references/skill-iteration.md](references/skill-iteration.md) |
| Repository revisions, absorbed lessons, and deliberate exclusions | [references/sources.md](references/sources.md) |

The entrypoint is [SKILL.md](SKILL.md). It loads only the reference needed for
the current task so ordinary work does not pay for unrelated procedures.

## Core Ideas

- Treat acceptance criteria as unproven until an observed artifact, result,
  log, or test backs them.
- Separate noisy discovery from verification that actively tries to disprove
  each candidate.
- Investigate read-only by default. External mutations, production actions,
  and guardrail changes need explicit authorization for that scope.
- Enforce sandboxing, permissions, budgets, and stop conditions in the
  runtime. Prompt text explains a boundary; it does not enforce one.
- Write durable handoffs for long work: what changed, current understanding,
  evidence, blockers, drift, and the single best place to start.
- Prefer one main loop. Delegate only when authorized and justified by
  context isolation, independent verification, or genuine parallel work.
- Promote workflows only after held-back examples, shadow or review runs,
  evidence of helpful outcomes, and no harmful regressions.

## Installation

Clone the repository into a personal skills directory:

```bash
git clone https://github.com/aireal217/aireal-agent-excellence.git \
  ~/.agents/skills/aireal-agent-excellence
```

For hosts that use a different skills directory, place the repository in that
directory under the same folder name. Keep the folder name
`aireal-agent-excellence`; it matches the `name` in `SKILL.md`.

## Repository Layout

```text
aireal-agent-excellence/
|-- SKILL.md
|-- README.md
|-- agents/openai.yaml
`-- references/
    |-- agent-design.md
    |-- long-running.md
    |-- migration.md
    |-- operations.md
    |-- review.md
    |-- skill-iteration.md
    |-- sources.md
    `-- verification.md
```

## Example Prompts

```text
Use $aireal-agent-excellence to investigate this failing CI job read-only,
separate checked findings from inaccessible evidence, and propose the smallest
safe next step.
```

```text
Use $aireal-agent-excellence to review this pull request for concrete bugs,
path-scoped project-rule violations, and regressions in the proposed fix.
```

```text
Use $aireal-agent-excellence to plan this large migration with a parity judge,
deterministic dependency map, gap inventory, and a pilot before any bulk edit.
```

```text
Use $aireal-agent-excellence to compare this skill revision with its baseline
on realistic held-out tasks and decide whether it is ready to promote.
```

## Provenance

[references/sources.md](references/sources.md) records each reviewed public
repository revision, the ideas selected, and what was deliberately not
imported. The repository bundles no exploit payloads, vendor-specific
credential flows, product personas, or third-party source code.
