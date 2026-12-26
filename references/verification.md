# Verification

Verification is the load-bearing part of engineering work. The builder's
confidence is not evidence; an observed result is.

## Evidence Before Completion

Treat every acceptance criterion as false until direct evidence proves it.

Use the strongest evidence proportionate to the risk:

1. **Observed** - the produced file, rendered UI, command output, log, or test
   result was opened and inspected.
2. **Reproduced** - a concrete input or workflow demonstrates the behavior, and
   when relevant the same check was run against the previous version.
3. **Robust** - a focused test or executable oracle passes, neighboring
   regressions pass, and plausible variants or adjacent paths were checked.
4. **Independent** - a separate clean-context evaluator reaches the same
   conclusion without relying on the builder's explanation. Use only when
   authorized and proportionate to risk.

For subjective outputs, define the rubric before judging and inspect the
actual artifact. Make each criterion checkable and name the evidence that
satisfies it. When independence is justified, let a judge who did not build
the artifact apply the rubric without seeing the builder's reasoning. Keep
subjective scores advisory rather than pretending they are executable proof.

An empty or clean result is evidence only when the check covered the relevant
scope, time window, and symptom. Presence in a failing window can confirm a
failure; absence confirms health only after a completed healthy window that
could have observed it. Record missing or unreadable data as unknown, never
as a measured zero.

## Verification By Artifact Type

- **Code or CLI:** run the real entry point, not only an internal helper.
  Capture the exit status and relevant output.
- **Frontend or app:** drive the running app through user actions, inspect
  screenshots and console/network errors, and verify the complete workflow.
  A passing backend request does not prove the UI is usable.
- **Documents, slides, spreadsheets:** open and render the generated artifact,
  inspect the visible result, and validate structure/properties as well as
  content.
- **Data changes:** verify counts, invariants, and representative rows rather
  than only checking that a command exited zero.
- **Configuration or packaging:** reload or consume the configuration the same
  way the real host does. A syntactically valid file can still be ineffective.
- **Skills and prompts:** use realistic requests and compare behavior against a
  baseline; do not grade only by wording similarity.

## Bug-Fix Ladder

For a nontrivial defect, climb as many rungs as the environment supports:

1. **Build or parse** the affected code.
2. **Reproduce the failure** with a concrete input through the most relevant
   entry point. Record expected versus actual behavior.
3. **Identify the fault and its class.** State the changed line or root cause
   and the class of callers or inputs it reaches, not only the reported sample.
4. **Write or run an oracle that fails before the fix.** Prefer a focused test
   that asserts the right behavior without mocking the code under test. If a
   test is impossible, use the strongest reproducible command or observation.
5. **Fix the cause, not the symptom.** Avoid special-casing one payload,
   swallowing the error, or undoing the intended feature.
6. **Re-run the focused check.** It must now pass for the right reason.
7. **Run relevant regressions** and nearby tests, linters, or type checks.
8. **Hunt variants.** Search sibling call sites and adjacent paths for the same
   class of fault. Run two or three additional inputs from that class.
9. **Review adversarially.** Name one input variation that could still reach
   the bad state. In a fresh pass or authorized fresh context, ask whether the
   fix leaves harm, breaks prior behavior, or weakens the feature.
10. **Inspect the final diff.** Remove unrelated edits and simplify to the
    smallest coherent change.

No test suite proves the absence of every bug. Treat a clean run as evidence
for the tested behavior, not as a universal safety claim.

## Protect The Checks

- Never lower an assertion, delete a test, skip a check, edit a fixture, or
  change CI/project settings merely to make a result green.
- Change tests only when the intended contract changed, or when the test itself
  is demonstrably wrong. Explain the evidence.
- Do not let the code under test replace the expected value. Expected values
  must come from the contract, prior behavior, an independent oracle, or a
  verified user-approved outcome.
- Make checks discriminate. Ask: "Could a clearly wrong or empty output also
  pass this assertion?" If yes, it is weak evidence.
- A claim is evidence only when something observable backs it. Mark a claim
  that nobody can verify as unverified, not as passed.
- Grade test coverage by behavior, not line count. A useful test fails when
  the contract regresses and survives a refactor that preserves behavior.
  Prioritize gaps by the failure each test would catch.
- Record what was actually run. Clearly separate verified behavior, partial
  checks, skipped tests, and untested assumptions in the final report.

## One Change, One Comparison

When comparing an improvement:

- score the unchanged system first;
- change one meaningful variable at a time;
- pin the same model, inputs, and environment for both sides;
- use multiple repetitions when results are noisy;
- track outcome, failures, latency, token/context cost, and unintended path
  changes;
- read failing and unexpectedly passing cases, not only aggregate scores.

If a result is ambiguous, add targeted repetitions instead of declaring
victory.
