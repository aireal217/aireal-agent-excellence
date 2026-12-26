# Long-Running Work

Long tasks lose quality when progress exists only in a context window that
may be compacted or replaced. Use lightweight external state when work is
genuinely multi-session, multi-workstream, or likely to exceed one context.
Do not create extra files for small tasks.

## Working State

Prefer an existing project progress or plan file. If none exists, create one
focused note in the workspace or temporary directory and name it in updates.
A compact format is enough:

```markdown
# Work State

## Goal
What outcome the user asked for.

## Acceptance
- Criterion and the evidence that will prove it.

## Done
- Completed item - evidence path or command result.

## Next
1. Start here: highest-priority unfinished action, why it matters now, and the
   evidence needed to close it.

## Decisions And Constraints
- User choices, project rules, compatibility constraints.

## Blockers And Drift
- Missing or expired access, invalidated assumptions, changed commands, and
  dependencies that can change the next action.
```

Keep it short. It is a handoff for a competent fresh session, not a diary.

## Handoff Rules

- Write for a fresh reader: what changed, the current best understanding, what
  was tried, where things stand, and the single best place to start. Do not
  pad with a no-change update or repeat ruled-out ideas unless they affect the
  next decision.
- Rank open items by likelihood of blocking the next milestone, not age.
  Separate verified state from plans and assumptions.
- Run a drift check at each handoff: access or tools that failed, commands or
  docs that no longer match the environment, assumptions changed outside the
  workspace, and tasks with no recent evidence. Fix only what is within
  authority and propose the rest.

## Resume Checklist

Before doing new work:

1. Read the existing work state.
2. Check `git status`, the recent log, and relevant diffs for unexpected or
   user-made changes.
3. Run a small smoke check or core regression to confirm the starting point.
4. Re-probe permissions, bindings, or commands that the state marks uncertain;
   do not trust a stale saved command.
5. Fix a broken baseline before adding new features.
6. Pick the highest-priority unfinished item from the agreed criteria.

## Work Loop

- Work on one main item at a time; note new requests instead of silently
  changing scope.
- After each meaningful checkpoint, update Done, Next, decisions, and evidence.
- Mark an item complete only after opening or running the evidence.
- Before context gets tight, externalize exact file paths, commands already
  run, key observations, and unresolved questions.
- When a resolved problem is likely to recur, leave a durable lesson or a
  proposed update to the relevant runbook, test, or skill.
- Leave code, configuration, and running processes in a known state.

Persist work with git only when the user asked for commits or the project
workflow expects them. Otherwise keep the working tree intact and never commit
unrelated changes, secrets, or generated transcripts.

## Long-Run Controls

- Set a practical stop condition: acceptance met, no progress after a retry,
  missing permission, or a blocker that requires the user.
- An unattended loop has no natural stopping point on cost. Set an enforced
  spend and iteration ceiling before it starts and record usage at each
  checkpoint. Hitting the ceiling is a pause that preserves state, not a
  failure: report what was spent and what remains.
- A self-reported "done" signal is only useful if it can be checked against
  the artifact. Pair it with the ceiling and a fallback that records what is
  blocked and what was already tried.
- Do not enter a retry spiral on the same failing command. Change the
  hypothesis or report the blocker.
- When a fresh-context evaluator is authorized and available, let it inspect
  the diff and evidence without trusting the builder's summary. Otherwise do
  an explicitly adversarial second pass yourself.
- Tell the user what changed and what evidence exists at meaningful
  checkpoints; do not dump raw tool output.
