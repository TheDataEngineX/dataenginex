# DataEngineX - The Data Layer System (Pillar 1: CLARITY)

Rewritten 2026-11-23 as the design of P1 in the Project
Charter: the CLARITY pillar's system ("what is true?"), owned by
the Data practice. It stands on the shared kernel
(docs/ARCHITECTURE.md) beside its equal siblings, the
Foresight (ML) and Action (AI) systems, whose designs live
in docs/SYSTEM_DESIGN.md. Status: design adopted as the
M0 build spec; the M0 kernel is complete and tested
(definitions, check, state store, receipts, the DuckDB +
DuckLake run, and the retail golden dataset). Contract
gates with quarantine are M1 work, in progress.

## Design principle

DEFINITIONS AS CODE, ENGINES AS PLUGINS. A user defines WHAT
their data is and what correct means - structures, contracts,
metrics, layers, transforms - in versioned, Python-first
definition models (ADR-003: Pydantic v2; YAML/JSON/ODCS are
exports, not the authoring format). The system compiles
definitions to the engine (DuckDB locally and in cloud
workers). Users own their definitions forever, in open
formats, readable without our software. That is the trust
contract: their structures, never our hostage format.

## The 9 core abstractions

Everything a user writes is one of these; a feature that
fits none of them is an app feature, not a system feature -
that test keeps the kernel small.

1. SOURCE - where data comes from: file, database, API,
   SaaS export. Declares connection BY REFERENCE to a secret
   (never the secret itself), format, arrival mode (batch,
   incremental; CDC delegated to dlt, ADR-007).
2. STRUCTURE - the shape of a dataset: fields, logical types
   (string/integer/long/double/decimal/boolean/date/
   timestamp), keys, user-defined domain types built from
   base types. Named, versioned, reusable - users build a
   small library of THEIR structures (Customer, Order...)
   and every layer references them. (Built: M0 slice 1.)
3. CONTRACT - what a dataset PROMISES: its structure, plus
   freshness SLA, quality rules, semantics in words,
   ownership, sensitivity tags, and compatibility mode
   (backward at Silver, full at Gold, ADR-004). Enforced at
   the gate: violations are QUARANTINED with the failed rule
   named, never silently passed. Contracts export to ODCS
   v3.2.0 (ADR-024). Sensitivity is a GATE TYPE, not a tag
   alone: a contract can require PII columns to be masked or
   excluded before a dataset publishes (ADR-022) - retail
   customer data is the first app's input, so this is Tier 1
   behavior, designed now, built with the gate machinery.
4. LAYER - a named stage data passes through. DEFAULT AND
   ONLY SHIPPED SET IN V1: the fixed medallion - Bronze
   (raw, immutable), Silver (conformed), Gold (domain-
   ready), plus Quarantine. Fixed-first is a deliberate,
   reversible default (design pack, decision log): juniors
   need one proven shape, and user-defined layer sets are a
   later, evidence-gated extension - not a v1 promise.
5. TRANSFORM - SQL first, Python where SQL is the wrong
   tool; incremental strategies built in (append, merge/
   upsert, SCD Type 2 via dlt semantics at ingestion).
   Idempotent by construction: re-running is safe by
   default, guaranteed by the state store, not by user
   discipline.
6. PIPELINE - sources -> layers -> outputs, with scheduling
   hooks, dependencies, retries, and backfill/reprocess as
   first-class operations (re-run March with the fixed rule
   is a normal action, not an incident).
7. METRIC (the semantic layer, ADR-017 as revised) - a
   business quantity defined ONCE, in the same definitions
   system: revenue, margin, sell-through - one meaning in
   every brief, dashboard, and AI answer. Metrics compile
   to SQL over Gold; the system can also EMIT them to open
   semantic formats (OSI / MetricFlow-shaped) rather than
   building a second engine. Nov 2026 research verdict:
   table stakes, and load-bearing for the Action pillar -
   semantic definitions measurably raise AI answer accuracy.
   Sequenced: defined with the Retail app (M2 era), designed
   now so Gold is modeled to receive them.
8. SERVING - how finished data is used: dataenginex serve API over
   Gold and metrics, extracts, and the read-only MCP server
   (runtime concern, ADR-018). Apps read through serving,
   never by scraping a layer's files.
9. RUN - every execution leaves a RECEIPT (inputs, versions
   of every definition used, rows per layer, per-rule
   quality results, duration, cost) and lineage. Receipts
   are OpenLineage-compatible (ADR-006 as revised: standard
   run events emitted, our facets on top), files are the
   record, any database is only an index. Runs are data,
   queryable like everything else - the receipt explorer in
   the cloud is a viewer over this, not a second system.

## Gates and alerting

- Gate severities: block / quarantine / warn. Write-audit-
  publish: new data lands in a staging snapshot, gates run,
  only then does it publish to the layer.
- A gate that fails silently is not a gate (ADR-023):
  gate failures and freshness breaches raise ALERTS -
  locally in the run output and receipt, in the cloud via
  email/webhook/Slack-class channels. Alerting is part of
  the gate machinery in the kernel, so all three pillars
  inherit it (model and eval gates alert the same way).

## Concept coverage (tiered; tiers map to charter phases)

TIER 1 (M0-M1, the credible kernel): files + DB batch and
  incremental ingestion (dlt for merge/SCD2); DuckLake
  tables over Parquet (Iceberg interoperable, Delta
  read/append only, ADR-002); structures + custom types;
  fixed medallion; contracts + compatibility + quarantine;
  PII gate type; batch SQL/Python transforms; idempotent
  re-runs on the owned state store; receipts + OpenLineage
  emission; freshness/volume status per dataset; alerting;
  CLI over the same definitions; local mode identical to
  cloud mode.
TIER 2 (M2, expected by serious users): Metric definitions
  + semantic emission; compatibility checker tooling; ODCS
  v3.2 export; catalog generated FROM definitions (never
  hand-maintained); quarantine replay; per-run/per-tenant
  cost accounting surfaces; environments (dev/prod overlays).
TIER 3 (later, evidence-gated): user-defined layer sets;
  CDC/streaming profiles beyond dlt; anomaly detection on
  metrics; contract registry shared across projects;
  orchestration export (Airflow/Dagster) - export, never a
  dependency; dbt project importer (adoption lever named by
  the Nov 2026 research - candidate for promotion on
  evidence, via the rule of two).

## The feel of it (what a user writes)

Python-first definitions (the M0 models, retail example):
a Structure `orders` with typed columns and a primary key;
a Contract referencing it with not-null and unique rules
and compatibility mode; a Project tying sources, structures
and contracts together - validated by `dataenginex check` before
anything runs, exported to JSON/ODCS without loss. A junior
starts from the retail starter and edits; an experienced
developer writes exactly these models and nothing more.
Same system, two altitudes.

## Our apps on top (the proof loop)

Apps use ONLY the public definitions and serving APIs - no
back doors (ADR-019). Each app = a definition pack (sources,
structures, contracts, metrics for that domain) + a thin
experience. Retail Growth first (charter P6): its pack is
the M0 golden dataset grown up - orders, inventory,
payments, customers, accounting summary - with the growth
metrics defined once as Metric definitions, consumed
identically by the brief and by the Action pillar's
assistant.

## Standing concerns (on record)

1. Scope: the Tier 1 list is already a serious build. The
   tier order is the discipline; promoting a Tier 3 item
   casually is how this dies. Promotions go through the
   decision log with their evidence.
2. A data layer becomes a standard only if OTHER people's
   definitions run on it unchanged. From the first external
   user onward, their definitions are compatibility tests
   we do not get to edit.
3. Small-data honesty applies here too: contracts state
   what the data can promise; where a source cannot meet a
   freshness or quality promise, the system reports the
   gap in the receipt rather than papering over it.
