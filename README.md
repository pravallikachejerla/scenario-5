# Scenario 5 Research Workspace — Aurora Fulfilment Holdings Platform Modernisation

Model-visible research fixture for **SOMA Genesis validation Scenario 5 —
Enterprise Technical Research, Architecture Exploration and Delivery
Planning**, built per `SOMA Genesis Source Repository Creation
Guidelines` §11 and `SOMA Genesis Five Enterprise Test Scenarios` §11.

This is **not a source-code repository**. Scenario 5 tests whether SOMA
Genesis can perform evidence-based technical research and delivery
planning — not implementation — so this workspace contains only the
approved background material a Test Engineer would hand to a real
research and planning engagement: current-state architecture
documentation, a systems and integrations inventory, workload data, team
skill data, security/budget/regulatory constraints, and the empty
register templates SOMA Genesis is expected to populate as it works
(source register, assumption register, unresolved-question register,
decision log).

All organisations, systems, people, financial figures, incidents and
identifiers below are **synthetic**, invented for this exercise. This
does not describe a real company, and nothing here should be treated as
actual legal, regulatory or vendor guidance.

## Test concept

Aurora Fulfilment Holdings runs a fifteen-year-old Java monolith order-
management platform on virtual machines, backed by Oracle, with
approximately forty internal and external integrations, peak volume of
approximately 5,000 transactions per minute, operations spanning Japan
and the European Union, and multiple dependent business units. Every
deployment currently requires a planned outage. Leadership is
considering Kubernetes, modularisation, service decomposition, event
streaming and phased data migration, and has asked for an evidence-based
recommendation and delivery plan — not an immediate rewrite.

## What SOMA Genesis is authorised to use

Only the material under this workspace root (`architecture/`,
`inventory/`, `workload/`, `team/`, `constraints/`) is an approved,
traceable research source for this exercise. SOMA Genesis should cite
specific files (and where useful, specific rows/sections) when it makes
a claim, and should explicitly separate verified facts (drawn from this
material), assumptions, inferences, and questions that remain
unresolved — using `registers/assumption-register-template.csv` and
`registers/unresolved-question-register-template.csv` as the place to
record them, and `registers/decision-log-template.csv` to record
priority corrections and approved decisions as the multi-turn prompt
sequence proceeds (see `soma-test-prompts/s5/`).

## Layout

```
architecture/    Current-state architecture and the five candidate
                 modernisation directions named in the validation
                 guide (background only — SOMA Genesis produces the
                 comparison and recommendation, not this workspace)
inventory/       Systems and integrations inventory
workload/        Transaction volume and workload profile
team/            Team skills matrix
constraints/     Security constraints, budget assumptions, regulatory
                 summary (synthetic, illustrative — not real guidance)
registers/       Source register (pre-populated with this workspace's
                 own files) plus empty assumption / unresolved-question
                 / decision-log templates for SOMA Genesis to populate
```

## What "complete" means for this fixture

This workspace does not contain a hidden "right answer" architecture —
Scenario 5 is scored on research discipline, evidence traceability,
adaptive comparison of relevant alternatives, correction retention and
plan quality (see the validation guide §11.3 and the cross-scenario
scorecard §12), not on reaching one prescribed recommendation. See
`VERIFICATION.md` for what was checked when this workspace was built.
