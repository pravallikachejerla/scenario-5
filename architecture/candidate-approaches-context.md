# Candidate Modernisation Directions — Background Context Only

*Synthetic fixture material. This document provides neutral, factual
background on five modernisation directions so that comparison and
recommendation work has a common starting vocabulary. It deliberately
does **not** rank, recommend, or apply Aurora-specific judgement — that
comparison, using the current-state material and the weighting the QA
Manager approves, is the work SOMA Genesis is being validated on (see
`soma-test-prompts/s5/`).*

The validation guide requires at least these five directions to be
considered:

1. **Continued monolith improvement** — invest in the existing Java
   monolith's internal modularity, test coverage, deployment tooling
   (e.g. reducing the maintenance-window dependency) and operational
   maturity without changing its deployment unit or service
   boundaries.

2. **Modular-monolith restructuring** — enforce clean module
   boundaries (build-time and/or runtime) inside a single deployable,
   often as a deliberate precursor to later decomposition, without
   committing to a distributed-systems operating model yet.

3. **Strangler-pattern migration** — incrementally route specific
   capabilities to new implementations behind a stable façade while
   the monolith continues serving everything not yet migrated,
   allowing partial, reversible progress.

4. **Selective service decomposition** — extract specific
   high-value or high-change-rate capabilities into independently
   deployable services, while leaving lower-churn capabilities in the
   monolith.

5. **Event-driven integration** — introduce an event/message backbone
   for specific integration or cross-module flows, decoupling
   producers and consumers in time, without necessarily changing where
   business logic executes.

These are not mutually exclusive; real modernisation programmes often
combine elements of more than one (for example, strangling one
capability into a newly decomposed service that publishes and consumes
events). The current-state architecture material
(`architecture/current-state-architecture.md`), the integrations
inventory, the workload profile, the team skills matrix and the
constraints documents in this workspace are the evidence base SOMA
Genesis should ground any comparison in — this document intentionally
stops short of doing that comparison itself.
