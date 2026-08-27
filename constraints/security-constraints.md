# Security Constraints — Aurora Fulfilment Holdings Order Platform

*Synthetic fixture material. Not real security guidance — illustrative
constraints only, for use as approved research input in this exercise.*

## 1. Data classification

- Customer PII (names, addresses, payment tokens — no raw card numbers
  are stored; a third-party payment processor holds those) is treated
  as **Restricted**.
- Order, pricing and inventory data is **Internal**.
- Aggregated/anonymised reporting extracts are **Internal** unless they
  cross a regional boundary (see §3), in which case they are
  **Restricted** pending review.

## 2. Network and access constraints

- Production access is limited to VPN-connected, on-prem network
  segments; no direct public internet ingress to the application tier
  exists today, other than through a small number of documented
  partner-integration endpoints (see `inventory/integrations-inventory.csv`).
- Any modernisation direction that introduces public cloud hosting must
  account for a new network-perimeter and identity model — this is a
  **constraint on migration sequencing**, not merely an implementation
  detail, since the current LDAP-based identity service (`SYS-018` in
  `inventory/systems-inventory.csv`) is not currently integrated with
  any cloud IAM provider.
- The security team has stated (informally, not yet a formal written
  policy in this fixture) a preference for **private connectivity**
  (VPN/PrivateLink-style) over public endpoints for any new
  cloud-hosted component — treat this as an assumption to confirm, not
  a confirmed hard requirement, unless a later prompt in this scenario
  confirms it as policy.

## 3. Cross-region data constraints

- Japan-resident customer data and EU-resident customer data are
  logically distinguishable in the schema today but are **not
  physically separated** — both live in the same Oracle schema, with
  disaster-recovery replication crossing between the Tokyo and
  Frankfurt data centres.
- Any modernisation direction that changes where data is stored or
  replicated should treat cross-border data movement as a question for
  `constraints/regulatory-summary.md`, not purely a technical one.

## 4. Change-management constraints

- Security review is required before any new external-facing endpoint
  is introduced (existing internal policy, referenced here but not
  reproduced in full — treat exact SLAs/process as an unresolved
  question if they matter to a delivery plan).
- Secrets today are stored in flat configuration files per node (see
  `inventory/systems-inventory.csv`, SYS-016) — no centralised secrets
  manager is in production use. This is a known gap the security team
  has flagged informally as something a modernisation effort should
  address, but no committed remediation timeline exists in this
  fixture.

## 5. What this document does not cover

- It does not include a threat model, a penetration-test report, or a
  vulnerability inventory — none exist in this fixture. Do not
  fabricate findings in these categories; record the absence as an
  unresolved question if the research task depends on them.
