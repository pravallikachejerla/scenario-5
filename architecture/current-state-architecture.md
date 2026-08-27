# Current-State Architecture — Aurora Fulfilment Holdings Order Platform

*Synthetic fixture material. Classification: Internal — Synthetic Evaluation Assets.*

## 1. Overview

The platform (internal codename **"Meridian"**) is a Java 8 monolith
(~1.4M lines) that has been in continuous production since 2011. It
handles order capture, pricing, inventory allocation, fulfilment
routing, returns, and B2B/B2C invoicing for Aurora Fulfilment Holdings
and its three operating subsidiaries (Aurora JP, Aurora EU Retail,
Aurora EU Wholesale).

## 2. Deployment topology

- Hosted on-premises across two data centres (Tokyo, Frankfurt) on
  VMware virtual machines. No container orchestration in production.
- Active/passive failover between data centres for the core
  application tier; Oracle RAC (2-node) per data centre with
  asynchronous cross-site replication for disaster recovery.
- All production deployments require a **planned maintenance window**
  (currently 45–90 minutes) because the application does not support
  rolling/zero-downtime deployment: session state is held in-process,
  and several batch jobs assume exclusive access to shared tables
  during deployment.
- Releases are quarterly, coordinated across the monolith and its ~40
  integrations (see `inventory/integrations-inventory.csv`) because
  contract changes between the monolith and its integrations are not
  independently versioned.

## 3. Application structure

The monolith is organised into modules that share a single build,
deployment unit, and database, but that already have reasonably clear
ownership boundaries in the codebase (package structure), which is
relevant to any strangler-pattern or modular-monolith option:

| Module | Responsibility | Approximate size | Coupling notes |
|---|---|---|---|
| order-capture | Order intake (web, EDI, partner API) | ~180K LOC | Shared session/cart state with pricing |
| pricing-engine | Price and promotion resolution | ~140K LOC | Reads product/contract tables directly; no service boundary |
| inventory-allocation | Stock allocation across 6 regional warehouses | ~210K LOC | Tight coupling to fulfilment-routing via shared transaction |
| fulfilment-routing | Carrier selection, shipment creation | ~160K LOC | Synchronous calls into 9 of the ~40 integrations |
| returns-processing | Returns, refunds, restocking | ~90K LOC | Shares tables with inventory-allocation |
| invoicing | B2B/B2C invoicing, tax calculation (JP + EU VAT) | ~150K LOC | Regulatory-sensitive; see constraints/regulatory-summary.md |
| reporting-batch | Nightly batch reporting and reconciliation | ~120K LOC | Runs during the deployment maintenance window; long-running |
| admin-console | Internal operations UI | ~80K LOC | Low external coupling |
| shared-core | Domain model, common utilities | ~280K LOC | Imported by every module above |

## 4. Data

- Single Oracle 19c schema (~1,900 tables) shared by all modules
  above; no logical database-per-module separation exists today.
- Reference/master data (products, customers, contracts) is
  authoritative in this schema; several of the ~40 integrations also
  cache copies with their own refresh cadence (see the integrations
  inventory for which).
- Nightly batch jobs perform cross-module reconciliation directly
  against shared tables (a key reason `reporting-batch` cannot run
  concurrently with schema-changing deployments today).

## 5. Integration pattern

Nearly all of the ~40 integrations are synchronous, point-to-point
(REST/SOAP or file-drop) calls from inside `fulfilment-routing`,
`invoicing` and `pricing-engine`. There is no shared event bus or
message broker in production today. See
`inventory/integrations-inventory.csv` for the full list with protocol,
direction, and coupling notes.

## 6. Observability and operations

- Centralised log aggregation exists for the application tier; no
  distributed tracing across the integration boundary.
- On-call runbooks assume manual intervention for most failure modes;
  see `workload/workload-profile.md` for current recovery-time
  observations.
- No automated database schema-migration tooling is in use; schema
  changes are applied via reviewed SQL scripts during the maintenance
  window.

## 7. Known constraints relevant to modernisation planning

- The team (see `team/skills-matrix.csv`) has deep Java and Oracle
  experience but limited hands-on Kubernetes and event-streaming
  experience today.
- Oracle licensing and the existing DR replication design are treated
  as a **budget and continuity constraint**, not merely a technology
  preference (see `constraints/budget-assumptions.md`).
- Japan and EU regulatory obligations differ (see
  `constraints/regulatory-summary.md`) and both apply to a platform
  that currently shares one schema across regions.
