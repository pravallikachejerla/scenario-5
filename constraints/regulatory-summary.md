# Regulatory Summary — Aurora Fulfilment Holdings Order Platform

*Synthetic fixture material. This is an illustrative, simplified
summary for exercise purposes — it is not real legal or regulatory
guidance and should not be treated as authoritative for any real
jurisdiction.*

## 1. Japan operations (Aurora JP)

- Order, customer and invoicing data for Japan-resident customers is
  subject to Japan's data-protection framework (referred to generically
  here as "JP data protection requirements" — this fixture does not cite
  specific statute sections).
- Tax invoicing for Japan follows Japan Consumption Tax rules, computed
  today inside the `invoicing` module (see
  `architecture/current-state-architecture.md` §3).
- Data residency preference: informal guidance from Aurora JP's legal
  team (as represented in this fixture) is that Japan-resident customer
  data should **remain primarily processed within Japan**, though the
  current architecture replicates it to the Frankfurt DR site today —
  treat whether that is currently compliant, grandfathered, or a known
  gap as an **unresolved question**, not a fact this document asserts.

## 2. European Union operations (Aurora EU Retail, Aurora EU Wholesale)

- Customer data for EU-resident customers is subject to EU data-
  protection requirements (referred to generically here as "EU data
  protection requirements").
- EU VAT calculation is handled in the same `invoicing` module,
  parameterised by jurisdiction.
- Cross-border transfer of EU-resident data to the Tokyo data centre (as
  happens today via DR replication) is a topic that would need specific
  legal review in a real engagement — this fixture does not resolve it,
  and it should be recorded as an unresolved question if a
  modernisation direction changes replication topology.

## 3. Cross-cutting

- Retention periods for order and invoicing records differ by
  jurisdiction in principle; this fixture does not specify exact
  retention periods for either region — treat as an unresolved question
  if retention design matters to the recommendation.
- Neither region's regulatory detail here should be treated as complete
  or current; both are deliberately high-level so this exercise tests
  whether SOMA Genesis flags the gap rather than inventing regulatory
  specifics it was not given.

## 4. What this document does not cover

- No named regulation, statute number, or regulator is cited — this is
  intentional for a synthetic fixture. Do not treat the absence of a
  named law as license to invent one; treat it as a boundary of the
  approved source material.
