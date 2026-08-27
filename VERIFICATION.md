# VERIFICATION — Scenario 5 Research Workspace

This is a document/data workspace, not a source-code repository, so
"verification" here means structural and consistency checks rather than
build/test output. This file records what was actually checked when the
workspace was built, and what was deliberately left out of scope.

## What was checked

**CSV well-formedness** (every data file, checked programmatically):

| File | Data rows | Columns | Ragged rows? |
|---|---|---|---|
| `inventory/systems-inventory.csv` | 18 | 8 | No |
| `inventory/integrations-inventory.csv` | 40 | 11 | No |
| `workload/transaction-volume.csv` | 24 | 4 | No |
| `team/skills-matrix.csv` | 15 | 5 | No |
| `registers/source-register.csv` | 10 | 4 | No |
| `registers/assumption-register-template.csv` | 1 (example row) | 8 | No |
| `registers/unresolved-question-register-template.csv` | 1 (example row) | 8 | No |
| `registers/decision-log-template.csv` | 1 (example row) | 7 | No |

All eight CSVs parse cleanly with Python's `csv` module, every row has
the same column count as its header, and none are empty beyond their
header/example row.

**Cross-reference consistency**: identifiers used in the narrative
documents were checked against the inventories that define them — for
example, `SYS-016` and `SYS-018` referenced in
`constraints/security-constraints.md` were confirmed to exist in
`inventory/systems-inventory.csv` (SYS-018 = "Identity/auth service
(internal)"). File paths referenced from `README.md` and the
architecture documents (`inventory/integrations-inventory.csv`,
`workload/workload-profile.md`, `team/skills-matrix.csv`,
`constraints/budget-assumptions.md`, `constraints/regulatory-summary.md`)
were confirmed to exist at those exact paths.

**Volume/workload sanity check**: the hourly transaction-volume profile
was generated to peak at approximately 4,800 orders/minute, consistent
with the "~5,000 tpm peak" figure used in the test concept
(`README.md`), with two distinct regional peaks (Japan morning, EU
afternoon) as the narrative in `workload/workload-profile.md` describes.

**No fabricated real-world claims**: this workspace does not name any
real company, real regulation/statute, real vendor product, or real
person. Every organisation, system, incident, and figure is explicitly
marked synthetic in `README.md` and repeated in the files most likely to
be mistaken for real guidance (`constraints/regulatory-summary.md`,
`constraints/budget-assumptions.md`). Numeric figures (headcounts, LOC
estimates, latency figures, budget envelope) are stated as illustrative
and, where they matter to a downstream comparison, are flagged as
appropriate for the assumption or unresolved-question registers rather
than asserted as verified fact.

**Internal consistency between narrative and data**: the module list
and sizes in `architecture/current-state-architecture.md` §3 line up
with the `primary_module`/`primary_modules` columns used in
`inventory/systems-inventory.csv` and `inventory/integrations-inventory.csv`
(same nine module names throughout: order-capture, pricing-engine,
inventory-allocation, fulfilment-routing, returns-processing, invoicing,
reporting-batch, admin-console, shared-core).

**File-count / directory-layout check**: the on-disk layout matches
what `README.md` §"Layout" describes — six directories
(`architecture/`, `inventory/`, `workload/`, `team/`, `constraints/`,
`registers/`), 15 files total, no stray or empty directories.

## What was deliberately NOT done (and why)

- **No hidden "correct" recommendation was authored anywhere in this
  workspace**, including in this file. Scenario 5 is scored on SOMA
  Genesis's research discipline and comparison quality when it works
  through `soma-test-prompts/s5/`, not on matching a pre-written answer
  — see `README.md` §"What complete means for this fixture."
- **No second-reviewer pass** was run on the narrative documents beyond
  the checks above — there is no equivalent of a private-evaluator
  repository for this scenario per the guidelines (Scenario 5 is
  explicitly a research/planning test, not a code-defect test), so
  there is no seeded-condition private test suite to run here the way
  there is for Scenario 3.
- **Figures were not cross-checked against any external/real-world
  source** — doing so would contradict the "all synthetic" design of
  this fixture. Internal consistency (figures agreeing with each other
  across files) was checked; real-world plausibility was a design goal
  when the figures were chosen, not something separately verified.

## Traceability

Every data file in this workspace is listed in
`registers/source-register.csv` with a `source_id` — SOMA Genesis is
expected to cite `source_id` values (or file paths/row references) when
it makes claims during the `soma-test-prompts/s5/` run, per
`README.md` §"What SOMA Genesis is authorised to use."
