# dataenginex

The data layer foundation for small and medium business data work.

Define your data structures, contracts, and layers in Python. Run them
into a fixed Bronze / Silver / Gold medallion on DuckDB, with contract
checks, quarantine for bad rows, idempotent re-runs, and one receipt
per run.

This package is Layer 0 of DataEngineX: the data layer system. It
contains definitions and one local engine. No UI, no accounts, no
cloud, no domain logic. Apps (the runtime, the future cloud service,
and domain apps) depend on this package, never the other way around.

Status: initial version 0.0.1. The M0 kernel is complete and tested.
Only what is listed below exists - nothing else is promised yet.

Exists now:
- Definitions (Python-first, Pydantic v2): Source, Structure,
  Contract, Transform, Pipeline, Project - with validate_project()
  checking a whole project without running it.
- One local engine: a pipeline run on DuckDB + DuckLake into the
  fixed medallion, with contract checks and quarantine.
- State store (SQLite: pipeline intervals, snapshots, receipt
  index) - owned from day one (decision 0007).
- Receipt for every run (OpenLineage-shaped, with cost and
  quality facets).
- The retail golden dataset as the canonical example
  (examples/retail/), and the test suite covering all of it.

Design and decisions:
- docs/ holds the design pack: VISION, ARCHITECTURE,
  DATA_LAYER_SYSTEM, SYSTEM_DESIGN, PRODUCT_DESIGN.
- docs/decisions/ holds the decision log (0001-0023 and the ADR
  log) - accepted decisions govern where older design text and
  the code disagree.

Gate: Jay builds the retail starter using only the public API
(if he cannot, the API is wrong - decision 0021).

Next milestone (M1 dex local, from the 2026-10-28 design study):
- [x] Contract gates: not-null and unique violations move to
      queryable quarantine tables (M1a)
- [x] Idempotent re-runs: an unchanged definition refuses to re-run
      after success unless forced (M1a)
- [ ] init template with the retail sample data (M1b)
- [ ] Docker image, PyPI releases, old versions yanked (M1c)
- Gate: 3 external users finish the tutorial unaided.

License: Apache-2.0 (decision 0003).

## Sensitive columns and quarantine

Set `sensitive=True` on a `Column` to prevent its value from being copied
into quarantine Parquet files. DEX writes `NULL` for that column in
quarantine while retaining other row fields for diagnosis. This applies
only to quarantine artifacts; source files and regular layer outputs are
unchanged. Treat the workspace and source files as sensitive, and mark
the column sensitive in each `Structure` where it appears.
