# dataenginex

The foundation package of TheDataEngineX - the data layer system for
small and medium business data work.

Define your data structures, contracts, and layers in Python. Run them
into a fixed Bronze / Silver / Gold medallion on DuckDB, with contract
checks, quarantine for bad rows, idempotent re-runs, and one receipt
per run.

We help small businesses know what is true, see what is coming, and
act on it. This package is where "what is true" is built: it is the
home of CLARITY (the Data System) and of the shared kernel the other
two pillars - FORESIGHT (ML) and ACTION (AI) - stand on.

## Where this sits

Layer 0 of the platform. Definitions and one local engine. No UI, no
accounts, no cloud, no domain logic. The runtime (dex-studio), the
future cloud service, and the domain apps depend on this package
through its public API - never the other way around.

Design documents live in [docs/](docs/): the vision, the layered
architecture, the data layer system, the system and product designs,
and the decision log (docs/decisions/, records 0001-0023).

## Status

Initial version 0.0.1, Apache-2.0. The M0 kernel is complete on main:

- Structure and Contract definitions (Python-first, Pydantic models)
- `check`: validate a project without running it
- State store (SQLite: pipeline intervals, snapshots, receipt index),
  owned from day one (decision 0007)
- Receipt v1 (OpenLineage-shaped superset with cost/quality facets)
- One pipeline run on DuckDB + DuckLake with a run receipt
- Retail golden dataset as the canonical example (examples/retail/)
- Test suite covering the kernel end to end

In progress (Phase 0, December 2026):

- M1a contract gates with quarantine, on the feature/m1-local-loop
  branch
- The Phase 0 gate: build the retail starter using only the public
  API (issue #6). If the starter cannot be built on the public API,
  the API is wrong (decision 0021)

Delivery across the organization is tracked on the
[TheDataEngineX - Delivery](https://github.com/orgs/TheDataEngineX/projects/3)
board.

## Quick start

Requires Python 3.11+.

```bash
git clone git@github.com:TheDataEngineX/dataenginex.git
cd dataenginex
pip install -e ".[dev]"
pytest
```

Then read examples/retail/ - the golden dataset is the fastest way
to see what a project looks like and what a run produces.

## Contributing

Contributions are welcome under the Apache-2.0 license; sign-off is
by the Developer Certificate of Origin (DCO, decision 0003). Design
changes go through the decision log in docs/decisions/ - propose the
record before the code that depends on it.
