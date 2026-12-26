# Sources And Selection Notes

Revision 1.2.0, reviewed on 2026-12-26 from public repositories in
[github.com/anthropics](https://github.com/anthropics). The notes below are a
synthesis of operating principles, not copied manuals or claims of affiliation.

| Repository and revision | Material studied | Main ideas absorbed |
| --- | --- | --- |
| [anthropics/skills](https://github.com/anthropics/skills) @ `719bc4d770751e89b8937629f83a2f87bcdef070` | `README.md`, `skills/skill-creator/SKILL.md`, `agents/grader.md`, `agents/comparator.md`, benchmark-analysis guidance | Progressive disclosure; discriminating skill descriptions; baseline-versus-skill evaluation; evidence-based grading; critique the eval itself; blind comparison; remove instructions that do not carry weight |
| [anthropics/single-agent-loop-kit](https://github.com/anthropics/single-agent-loop-kit) @ `c43796287b83bec847db923f07131d1cc8de750d` | `README.md`, `skill/SKILL.md`, audit/baseline/fold/upkeep steps, `reference_loop/loop.py` | Single-loop-first; subagent only when context is earned; one change per eval; batch read-only tools, serialize writes, enforce budgets and write gates; compare task outcome, latency, tokens, calls, and routes |
| [anthropics/cwc-long-running-agents](https://github.com/anthropics/cwc-long-running-agents) @ `ad107a974bced5244f74dd283dbf2bfd3baee3a1` | `README.md`, `CLAUDE.md`, evaluator and hook descriptions | Default-FAIL acceptance contract; inspect evidence before marking done; fresh-context evaluator where authorized; durable progress handoff; resume by checking current state before adding work |
| [anthropics/defending-code-reference-harness](https://github.com/anthropics/defending-code-reference-harness) @ `d3bea6b5793b5f3d59a75ebe69a58efa88383145` | `docs/best-practices.md`, `docs/patching.md`, `docs/triage.md`, `docs/prompting.md`, verify skill | Separate discovery from verification; executable oracles; reproduce, build, regression, and re-attack; variant hunting; de-duplicate by root cause; derive severity from reachable impact and preconditions; treat model findings as leads |
| [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) @ `9089c6a3c9cee90dcc882aacad5a7b79589d890d` | `pr-review-crew/README.md`, `GUIDE.md`, `autonomous-coding` prompts | Concrete doubt format; prove a finding with a controlled failing test; skeptic pass for false positives; review fixes for leftover harm, breakage, and preserved feature; long-task progress files and evidence-first checklists |
| [anthropics/claude-cookbooks](https://github.com/anthropics/claude-cookbooks) @ `6456e20168a6041444f863c702f8b742497b27a1` | `managed_agents/README.md`, PR-review `find.md`, `patch.md`, `prove.md`, `patterns/agents/README.md`, outcome-grader, session-budget, spend-cap, human-gate, PR-review, cost and multi-agent latency notebooks | Treat PR text as untrusted evidence; write the class of failing input into the test; fix the cause for the class; report not-checked work explicitly; use the simplest workflow pattern that meets the outcome; make rubric criteria checkable and evidence-bearing; unattended loops need enforced budget ceilings; track pass rate with cost per completed task; meter delegation against a rigor-matched single-loop control; make elapsed time visible when latency matters |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) @ `c9308d8f85c0dd11919e9c9620743e5246980241` | `README.md`, plugin validation and policy-scan workflows, `plugin-dev` skill and agent development guidance, `pr-review-toolkit`, `feature-dev`, `code-review`, and `claude-security` verifiers, `hookify` rule writing, `claude-md-improver`, `session-report`, `receipts` | High-signal review lenses (silent failures, behavioral test gaps, type invariants, comment accuracy); path-scoped project rules; concrete source-to-sink security proof; scratch-worktree patch verification and isolated absolute paths; concise current project instruction files; deterministic transcript mining and honest unknown-versus-zero metrics |
| [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) @ `47408b1994099a3c42dbb849e95d225dbfabaf2b` | `README.md`, `docs/srt-proxy.md` | Isolation enforced by the runtime rather than prompt promises; fail-closed configuration; filesystem and network isolation both required; explicit allowlists; dynamic policy cannot widen startup boundaries; keep the control channel outside the sandbox |
| [anthropics/claude-agent-sdk-demos](https://github.com/anthropics/claude-agent-sdk-demos) @ `826b268506a5f3707623c9e6140b200befcbebae` | research agent lead and researcher prompts, `subagent_tracker.py`, `message_handler.py` | Stable per-delegate identity, input summary, and status; structured per-tool-call trace; explicit barriers between dependent phases; file artifacts the caller reads by path; kept single-loop-first instead of the demo's delegate-everything prompt |
| [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) @ `6194733ee06e0a032d1c34afaafe0363d23aeb1e` | hooks and tool-permission examples, session resume and session store internals | Pre-tool and post-tool lifecycle hooks; structured permission decision before side effects; stop-on-critical; session resume keyed and validated, isolated temporary state, and cleanup of copied credentials |
| [anthropics/launch-your-agent](https://github.com/anthropics/launch-your-agent) @ `d5d0ffbca3abe857478165a7c48f4cfc39a50920` | `.claude/skills/launch-your-agent/SKILL.md`, `references/interview.md`, `wrap-up/SKILL.md` | Smallest useful v0; outcome criteria and one real case plus held-back cases; first verified output becomes regression case one; drafts before external writes; shadow or evaluation before scheduling; manual run and relative dates before activation; fresh-reader close-out |
| [anthropics/code-migration-kit-with-claude-code](https://github.com/anthropics/code-migration-kit-with-claude-code) @ `cf91c9d5068d9aaf95a36164169f08c3e636c909` | `prompts/00-feasibility.md`, `01-dependency-map.md`, `02-gap-inventory.md`, `03-stress-test.md`, `06-post-parity.md` | Read-only feasibility and parity-judge-first gate; deterministic dependency graph with cycles at file and package level; complete gap inventory with explicit unknowns; dual-translator rulebook stress test; pilot before fan-out; isolated post-parity fixes |
| [anthropics/oncall-kit](https://github.com/anthropics/oncall-kit) @ `c03282cd5381a5a2e12e32bfb3c8957d52ce01f1` | `skills/triage/SKILL.md`, `handoff/SKILL.md`, `oncall-setup/SKILL.md`, `eval/replay.md` | Read-only-first investigation; capability probes and explicit `CANNOT_ACCESS`; correlate before classifying; checked/found/not-found/cannot-access evidence; completed-window rule for absence; re-derive under pushback; propose rather than execute; fresh-reader handoff and drift check; shadow grading |
| [anthropics/claude-code-monitoring-guide](https://github.com/anthropics/claude-code-monitoring-guide) @ `02777441f2a3fa38a187b57872ca9dc5e0411b48` | `README.md`, `report-generation-prompt.md`, sample reporting structure | Track accepted outcomes together with usage, cost, latency, retries, and tool activity; stable attribution unit; do not infer impact or dollar/hour savings from activity counts alone |
| [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) @ `cda82fc853026cda5cfac488ea6d931cf5c89859` | `engineering/README.md`, `code-review`, `debug`, `testing-strategy`, and `architecture` skills | Structured debugging from reproduction to prevention; risk-based testing; ADR trade-offs and consequences; keep standalone workflows usable without optional connectors |
| [anthropics/claude-code-security-review](https://github.com/anthropics/claude-code-security-review) @ `a0362462011c6751cb518d56f8343738fa10e960` | `README.md` | Contextual semantic review of changed code, false-positive filtering, conservative handling of untrusted PRs, and explicit sandbox/permission limits |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) @ `12922d7e5f82e34763a16a680690f654dc9ac214` | repository structure, plugin layout, `mods/agents-md/README.md`, `plugins/README.md` | Instructions are hierarchical and path-scoped; keep global instruction files compact; package repeatable capabilities as isolated skills/resources instead of bloating the base prompt |

## Deliberately Not Imported

- Product-specific Claude Managed Agents API mechanics and hosting controls;
  they do not change the correct behavior of this local coding agent.
- The retired prompt-engineering tutorial's model-specific phrasings. Its
  repository explicitly marks itself unmaintained; only durable principles
  such as separating data from instructions and using examples remain useful.
- Exploit payloads, attack procedures, or vendor-specific credential flows.
- Anthropic model personas, product voice, or claims about internal model
  architecture. The goal is better engineering behavior, not imitating another
  assistant's identity.
- Product mechanics of hosted agents (sessions, vaults, webhooks, inference
  geography), marketplace bump automation, and Claude Code tool names or UI
  colors; only the transferable engineering principles were kept.
- The research demo's prompt that delegates all research, analysis, and
  writing to subagents, and model-specific latency-steering wording whose
  authors note limited testing. Only the durable ideas, delegation that pays
  for itself and visible elapsed time, were kept.
- Hook regex catalogs and scanner pattern lists. Reviews should reason about
  the behavior; copied pattern lists go stale and invite false confidence.
- Fixed model-tier or numeric-confidence defaults from hosted workflows,
  product-specific session/vault/deployment APIs, and automatic multi-agent
  fan-out. Use the lowest enough model or parallelism for the measured task
  and keep evidence, not a self-reported score, as the acceptance rule.
- Raw transcript dumps into a model for aggregation, inferred dollar or
  hours-saved claims, and per-tool attribution of context-heavy spend. Use a
  deterministic miner for totals and report only stable units.

## Scope Of The Change

This package adds persistent procedural guidance in two places:

1. a compact global `AGENTS.md` baseline for always-on habits;
2. this skill for on-demand detailed playbooks.

It does not retrain model weights and cannot guarantee identical behavior to
any other model or product. Its value is measured by whether future tasks have
clearer evidence, fewer false completions, stronger reviews, and healthier
long-running workflows.

Revision 1.1.0 extends these principles with evidence-bearing rubrics and
graders, fail-closed runtime isolation, delegation traceability and economics,
and enforced budget ceilings for unattended work.

Revision 1.2.0 adds read-only-first operational triage, permissioned rollouts,
large-migration gates, lifecycle hooks and session-resume safeguards,
path-scoped review, fresh-reader handoff drift checks, and outcome-centered
promotion telemetry.
