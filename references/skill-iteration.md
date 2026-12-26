# Skill And Prompt Iteration

Improve skills and prompts the way you improve code: define intended behavior,
compare against a baseline, inspect the transcript, and make one justified
change at a time.

## Improvement Loop

1. **Capture intent.** What should change, when should it trigger, what output
   or behavior shows success, and what must remain untouched?
2. **Write a lean draft.** State the outcome, non-obvious context, real
   constraints, and why the rule matters. Remove generic advice already known
   to a capable agent.
3. **Create realistic tests.** Use requests a real user would make, including
   messy wording and near-misses. For subjective work, define a rubric and
   inspect actual artifacts.
4. **Run a baseline.** Compare against the prior skill or no skill on the same
   tasks, with the same tools and model. Keep inputs isolated.
5. **Inspect outputs and transcripts.** Note wasted steps, shortcuts, repeated
   helper code, missed requirements, and checks the agent gamed.
6. **Improve and rerun.** Generalize from the failure instead of overfitting a
   single example. Remove instructions that are not earning their context.
7. **Expand only after the small set is stable.** Save a verified output as a
   regression case when no private benchmark exists.

Do not claim improvement from a single attractive example. Report what was
compared, what changed, and what is still uncertain.

## Golden Cases And Promotion

- Turn "done" into three to six independently checkable criteria. Use one real
  input to build against and hold two to four back when history exists. With
  no golden set, save the first verified output as regression case one.
- Keep review or shadow mode for a changed workflow before live automation.
  Promote on evidence such as enough helpful cases, zero harmful cases, and
  human confirmation; a quiet period lengthens observation instead of
  lowering the bar.
- Before enabling a schedule, run once manually and use relative windows such
  as "the last seven days as of this run", never literal dates. Pin the tested
  version when rerunning held-back cases.

## Rubrics And Graders

Subjective or multi-part deliverables need a rubric written before judging and
a judge that inspects the artifact, not the builder's reasoning. A builder
grading its own work will believe it passed.

- Make every criterion more specific than the task and give it a named proof:
  a file and line, a fetched page, a traced calculation, an observed result.
- Describe what counts as proof, not the exact command, so the check survives
  tool differences.
- Name the plausible shortcuts and rule them out: wrong source type, mirrors
  instead of the cited page, tests edited to pass, a summary standing in for
  the artifact.
- Tell the judge what not to flag: style nits, pre-existing issues, and items
  outside scope.
- Require a per-criterion verdict, then one line per failure saying what is
  wrong and what to do next. Cap revision rounds; if the same failure repeats,
  the feedback is not actionable and more rounds will not converge.
- When no rubric exists, analyze a known-good example of the artifact and turn
  that analysis into criteria.

Audit the rubric itself: which requirement would an obviously bad artifact
still pass, which goal is missing, and which criterion cannot be verified?
Extract the factual and process claims from the artifact and check each one;
a claim that cannot be verified is reported unverified, never passed.

## Prompt Craft

- Describe the desired behavior and reason, not only uppercase commands.
- Use examples that clarify a real decision or format.
- Keep the main prompt for rules needed in every call. Move conditional detail
  into skill references or deterministic scripts.
- When three test runs independently invent the same helper, consider
  bundling that helper as a script.
- Remove rules that cause busywork even if they look thorough.
- Avoid carrying instructions for retired models or obsolete workflows.

## Skill Trigger Evaluation

Write a mix of realistic should-trigger and should-not-trigger requests:

- about half should trigger: vary phrasing, urgency, file context, and whether
  the user names the skill;
- about half are near-misses that share keywords but need a different skill or
  a direct answer;
- split examples into tuning and held-out sets so the description is not
  overfit to a few phrases;
- keep the description focused on capability and applicability, not a long
  keyword list.

## Benchmark Quality

When reading benchmark numbers, surface anomalies:

- assertions that always pass regardless of quality are non-discriminating;
- a high-variance case may be flaky or underspecified;
- higher pass rate can still be worse if latency, tool errors, or token cost
  explode;
- reading the actual outputs can reveal a failure the aggregate metric hides.

For A/B comparison, generate the rubric per task before seeing either arm,
judge blind, and treat output quality as primary with assertion pass rate as
supporting evidence. Start both arms in the same round, repeat enough to
report mean and variance, and read the failures and unexpected passes rather
than only the average. Use blind comparison only when its cost is justified
and independent judging is available; otherwise use objective checks for what
can be measured and explicit rationales for what is subjective.

## Outcome Telemetry

- Measure accepted outcomes and guardrails, not activity volume. Useful series
  include task success, human correction or acceptance, retries, latency,
  errors, tokens or cost, and tool calls.
- Attribute cost to a stable unit such as a session or project. Do not invent
  dollar or hours-saved figures from token counts, and do not assign a
  context-heavy turn's cost to whichever tool happened to run. Report
  unavailable as unknown, distinct from a measured zero.
- Mine large transcript sets with a deterministic local script into a compact
  JSON summary; do not paste raw transcripts into a model just to compute
  totals.

## Maintenance

Rerun the with/without check when the underlying model, tools, or project
changes. Retire instructions and skills the agent no longer needs. One owner
should maintain shared prompts and the shared evaluation set so local changes
do not silently conflict.
