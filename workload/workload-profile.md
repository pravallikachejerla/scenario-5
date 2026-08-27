# Workload Profile — Aurora Fulfilment Holdings Order Platform

*Synthetic fixture material. Figures below are illustrative and derived
from `workload/transaction-volume.csv`; they do not describe a real
system.*

## 1. Volume

- See `workload/transaction-volume.csv` for the hourly order-intake
  profile (orders per minute, JP and EU, UTC hour-of-day) for a
  representative weekday.
- Observed peak in the fixture data: **~4,800 orders/minute**, close to
  the ~5,000 tpm figure used in the test concept (`README.md`). Two
  distinct regional peaks are visible: a Japan-morning peak (~JST
  10:00–13:00) and a Europe-afternoon peak (~CET 18:00–21:00) that
  partially overlap in UTC.
- Weekday volume is materially higher than weekend volume; this fixture
  does not include a separate weekend profile — treat that as an
  unresolved question if it matters to a delivery plan (see
  `registers/unresolved-question-register-template.csv`).
- Seasonal peaks (e.g. promotional events) are known qualitatively to
  exceed the profile above by a wide margin, but no seasonal multiplier
  is quantified in this fixture.

## 2. Latency and availability observations

- Current p95 order-capture-to-confirmation latency: approximately
  1.8–2.4 seconds during peak hours (higher than off-peak, attributed by
  the operations team to synchronous calls into `pricing-engine` and
  several of the ~40 integrations rather than to database contention).
- Planned maintenance windows: 45–90 minutes per quarterly release (see
  `architecture/current-state-architecture.md` §2). No unplanned-outage
  frequency/duration dataset is included in this fixture — treat as an
  unresolved question if needed.

## 3. Batch workload

- The nightly reconciliation batch (`reporting-batch` module) runs
  against the same shared Oracle schema as the online workload and is
  the primary reason schema-changing deployments require an exclusive
  maintenance window rather than being safely interleaved with batch
  processing.
- Batch run duration is not separately timed in this fixture.

## 4. Interpretation notes for SOMA Genesis

- This file and `workload/transaction-volume.csv` describe *demand*
  only. Capacity, current infrastructure sizing, and headroom are not
  quantified here — do not assume current infrastructure is
  under- or over-provisioned without saying so is an assumption.
- Any recommendation that depends on the weekend or seasonal-peak
  profile should record that dependency in the unresolved-question
  register rather than being asserted as fact.
