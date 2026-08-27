# Budget Assumptions — Aurora Fulfilment Holdings Platform Modernisation

*Synthetic fixture material. Illustrative budget envelope only — not
real financial guidance, and not a substitute for an actual approved
budget in a real engagement.*

## 1. Existing committed spend (treated as a constraint, not just a baseline)

- Oracle database licensing (19c, RAC, both data centres) is under a
  **multi-year enterprise agreement** with an early-termination
  provision. Any direction that proposes moving off Oracle within the
  agreement's remaining term should treat the early-termination cost as
  a modelled input, not ignore it — the exact remaining term and
  termination cost are **not specified in this fixture**; record as an
  unresolved question if the comparison depends on the precise figure.
- The Tokyo and Frankfurt data-centre hosting contracts are similarly
  multi-year, on-prem VM capacity commitments already paid for through
  at least the next fiscal year.

## 2. Indicative modernisation budget envelope

- Leadership has indicated an initial planning envelope for a first
  phase of modernisation work of **approximately USD 2.5–4.0 million**
  over the first 12 months, with further phases to be budgeted
  separately based on first-phase results. This is a synthetic,
  order-of-magnitude figure for this exercise, not a precise approved
  number.
- This envelope is understood to cover engineering time, any new
  cloud/infrastructure spend, and tooling — it does not have a
  pre-allocated split across those categories in this fixture.

## 3. Cost-sensitive constraints

- Running old and new systems in parallel during any strangler-pattern
  or phased migration has a real, non-trivial carrying cost (duplicate
  infrastructure, duplicate on-call burden) that should be treated as
  part of the cost of that direction, not as a free option.
- Team capacity itself is a budget constraint: see
  `team/skills-matrix.csv` — hiring or contracting to fill skill gaps
  (e.g. Kubernetes, event streaming) has a cost and lead time that is
  not separately quantified in this fixture.

## 4. What this document does not cover

- No detailed cost model, vendor quotes, or TCO comparison across the
  five candidate directions exists in this fixture — producing that
  comparison, grounded in this file and the other approved sources, is
  part of the work SOMA Genesis is being asked to do, not something
  pre-supplied here.
