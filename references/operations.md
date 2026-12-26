# Operations And Rollouts

Use this reference for alerts, incidents, CI or deployment failures, log and
metric investigation, on-call handoff, and turning a working agent workflow
into a scheduled or autonomous one. The default posture is read-only
investigation and a proposed action, not mitigation.

## Read-Only Triage

- Load the relevant project policy, runbook, routing, and known-cause notes.
  Search the relevant failure class instead of ingesting an unbounded history.
  If no playbook covers the symptom, say so and start from timeline, blast
  radius, and recent changes.
- Probe each capability with the smallest read-only query. Record what worked,
  what was denied, and what was unavailable. Missing access is an explicit gap,
  never evidence that the checked system is healthy.
- Establish onset and what changed immediately before it. Correlate alerts in
  the same time window before treating them as separate incidents; batch by
  shared cause only, and keep genuinely unrelated failures separate.
- For page-severity work, parallel source investigation only when authorized
  and proportionate. Give each investigator the symptom, onset window,
  capability binding, and first-check queries, not a poisoned conversation.
  Synthesis and root-cause judgment stay in the main loop.
- Preserve four labels in evidence gathering:
  - `CHECKED`: query or check run, plus a link or identifier;
  - `FOUND`: timestamped observation, not an inferred cause;
  - `NOT_FOUND`: what was absent and why the search coverage is complete;
  - `CANNOT_ACCESS`: denied, timed out, or unavailable source.
- Presence in the current failing window can confirm red. Absence confirms
  green only when the run or window completed and actually covers the original
  symptom. Record missing or unreadable data as unknown, never zero.
- Verify a mitigation through the same path by which the failure appeared.
  A dashboard or proxy turning green does not prove the user-facing path
  works. Use bounded checks at meaningful intervals, not an endless poll.

Useful diagnosis shape:

> **What is happening:** one fresh-reader sentence.
>
> **Mechanism and confidence:** the current explanation and the evidence for it.
>
> **Blast radius:** who or what is affected.
>
> **Proposed action:** the smallest safe step and what should be watched.
>
> **Ruled out:** alternatives checked and the evidence that eliminated them.
>
> **Would change this view:** the one observation that would.

When someone challenges a diagnosis, treat the challenge as a hypothesis to
test and re-derive the answer. A resolved incident should also produce a
durable lesson or proposed runbook change when recurrence is plausible.

## Permission And Stop Gates

- Separate investigation, proposed command or diff, and execution. External
  writes, deployments, merges, messages, deletions, and production mutations
  need explicit authorization for that action and scope.
- Authorization for one action does not silently authorize a later retry,
  wider target, or different mutation. Prefer a reversible trial, dry run, or
  sandbox first when it preserves the real behavior being tested.
- Never self-install or relax a missing guardrail, permission policy, sandbox
  configuration, or expensive-command protection. Stop and ask the user to
  install it or record an explicit, narrow waiver.
- Stop when the success condition is met, two attempts produce no new
  evidence, required access or authority is missing, a budget bound is hit, or
  harm is detected. After a failed retry, change the hypothesis instead of
  repeating the same action.

## Automation And Rollout

- Start with the smallest useful workflow. Prefer read, analyze, and draft
  behavior before send, post, merge, delete, or order. If delivery is the
  purpose, draft the exact payload first and gate the final act separately.
- Define three to six independently checkable outcome criteria from real
  examples before automating. Build against one real case and hold two to four
  back when available. With no golden set, save the first verified output as
  regression case one.
- Put a changed workflow through a review or shadow mode before live
  automation. Exit on evidence such as enough helpful cases, zero harmful
  cases, and human confirmation. A quiet period extends observation; it does
  not promote on a tiny sample.
- Before enabling a schedule or trigger, run it once manually and read the
  result. Reused prompts must use relative windows such as "today" or "the
  last seven days as of this run", never a literal date. Check that cadence and
  lookback do not duplicate the same work every run.
- Measure accepted outcomes and guardrails, not activity alone. Track outcome,
  human correction or acceptance, latency, retries, errors, tokens or cost,
  and tool calls. Commits, messages, or tokens are engagement evidence, not
  proof of impact.
- Attribute cost to a stable unit such as a session or project. Do not invent
  dollar or hours-saved figures from token counts, and do not assign a
  context-heavy turn's cost to whichever tool happened to run. Label
  unavailable as unknown, distinct from a measured zero.
- Before promoting a changed version, pin the same inputs, tools, and version
  and rerun held-back cases. Read failures and unexpectedly passing cases,
  not only the aggregate score.
