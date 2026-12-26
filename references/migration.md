# Large Migrations And Bulk Changes

Use this reference for a language or framework port, system replacement, or a
repeated bulk change spanning many files. For an ordinary local refactor, use
the normal verification and review guidance instead.

## Survey And Judge First

- Survey read-only before editing. Cite the file paths, counts, and commands
  actually gathered. Label assumptions and state what was sampled or skipped.
- Decide explicitly whether the work is structure-preserving or a redesign.
  A one-to-one port and a redesign need different verification plans.
- Count tests that exercise the public surface separately from tests tied to
  internals. Public-surface behavior can become the parity judge; internal
  tests die with the old implementation. If too few survive to compare old
  and new behavior, build the parity judge before bulk translation.
- End feasibility with a clear migrate-now, migrate-later, or do-not-migrate
  verdict. "Do not migrate" is valid. State the smallest fact that could
  change the verdict and how to check it cheaply.
- Use cost bands and visible drivers, not falsely precise predictions. Get
  approval before downstream stages that change code or consume large budget.

## Deterministic Map And Inventory

- Build the dependency map with a parser or script, not by asking each worker
  to report imports. Use one edge per line, in-repository dependencies only,
  and trial the script on a handful of files that are checked by hand.
- Compute topological order and strongly connected components with the
  script. A multi-file cycle moves as one batch. Condense the graph to
  package or module boundaries and check again; a clean file graph can still
  contain a package cycle.
- Any confirmed map discrepancy is a parser bug. Fix the script's pattern and
  regenerate; do not patch the generated map by hand. Stop after a small
  number of failed rounds when the dependencies are not statically
  discoverable, and bring the evidence to the user for a decision.
- If independent verification is authorized and justified, give reviewers
  disjoint samples: random files plus adversarial cases such as the largest
  files, platform variants, generated files, and cycle members. Require
  `file:line` evidence and compare in both directions for missed and invented
  edges.
- Maintain a gap inventory at a fixed path: one row per site, a mechanical
  sweep for the definition of done, and complex value flows first. For an
  unresolved site, record the question and a conservative deterministic
  placeholder with a searchable marker. Guessing is not a classification.
- Parallel workers write disjoint shards; the merge is deterministic and
  deduplicated by stable keys. Reconcile progress from file counts or a
  mechanical receipt, not a narrated total. Treat missing growth as a stalled
  worker and recover from disk or a journal.
- Audit the shared rules and inventory together for contradictions. A
  conflict must name the rule, the row, and a concrete translation that would
  be wrong. Changes to shared rules or approval gates stay with the user.

## Pilot Before Fan-Out

- Select pilot files because they exercise the riskiest rules and inventory
  rows, not because they are easy. A clean easy file teaches nothing.
- Compare a rule-following implementation with an independent native
  implementation produced without seeing the rulebook. Format both first.
  Classify each remaining difference as rule right, native right, both
  defensible, or both wrong.
- Also run the exact production workflow on the pilot: implementer, skeptical
  review, fix, and verification. A correct translation produced by ignoring
  the rulebook is a failed pilot because bulk workers will not reliably do
  the same.
- Do not fan out until the rulebook, gap inventory, parity judge, and pilot
  pass their gates. Pin model, tool, and rule versions for comparable runs.
- Move one unit through implementation, review, fix, and parity. Separate
  workers must not contend for the same file.
- Preserve behavior first in a structure-preserving migration. Compare old
  and new through the same public surface. Collect deferred `TODO`, `BUG`, and
  `PERF` markers mechanically, classify each as fix now or document, and make
  every fix a separate change that proves only the marked behavior moved.
- Run the original suite on the old implementation and parity checks on the
  new one; record both receipts. Review the final diff for exception hunks and
  scope drift. A recurring marker pattern indicts the shared rulebook.
