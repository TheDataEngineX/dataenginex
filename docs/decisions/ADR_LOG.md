# ADR Log - DataEngineX (design defaults, updated 2026-11-23)
Each ADR gets its own full file in the repo at build time
(docs/decisions/). Here: the decisions + recommended defaults
in one view, for adoption as a set (Project Charter open
item 1). Status for all: PROPOSED until adopted.
Updates in this pass: currency (DuckLake 1.0, DuckDB 2.0 LTS,
ODCS v3.2, MCP stateless spec) and the Nov 2026 research
(ADR-006/017/018 revised; ADR-021 to ADR-026 added).

ADR-001 Licence + contributors: Apache-2.0 + DCO (not CLA)
  + separate trademark policy + public no-relicense pledge.
  (Repos currently declare MIT - skeleton placeholder;
  decide before the first release.)
ADR-002 Table formats: DuckLake default (spec 1.0,
  production-ready Apr 2026; still DuckDB-centric, no
  PKs/indexes - the Iceberg path is load-bearing); Iceberg
  interoperable; Delta read/append-only (DuckDB delta has
  no MERGE - verified from DuckDB docs). Pin DuckDB 2.0.x
  LTS; 2.0 files are unreadable by 1.x.
ADR-003 Definition API: Pydantic v2 models, Python-first;
  data checks compiled to DuckDB SQL; YAML/JSON/ODCS are
  exports only.
ADR-004 Compatibility: Avro/Confluent vocabulary; backward
  at Silver, full at Gold; breaking = new major dataset ver.
ADR-005 State store: owned from day 1 (SQLite local /
  Postgres cloud, one schema): intervals, snapshots,
  registries, receipt index.
ADR-006 Receipts (REVISED): versioned JSON; EMIT standard
  OpenLineage run events (the industry-standard run
  receipt) with our facets on top (rows, per-rule quality,
  eval scores, versions, duration, cost); files = record,
  DB = index. One receipt schema across all four run kinds:
  pipeline, training, prediction, AI session.
ADR-007 Ingestion: delegate to dlt (1.32) merge/SCD2
  semantics; no home-built source connectors in Layer 0.
ADR-008 Transforms: native SQL + Python in v1; no dbt/
  SQLMesh compile target until demanded (importer is a
  separate later candidate - see PRODUCT_DESIGN LATER).
ADR-009 Trust model: local = trusted import; cloud = one
  ephemeral egress-restricted container per tenant job.
ADR-010 Distribution: container-first (signed, multi-arch)
  + thin PyPI dex shim; binaries deferred w/ named trigger.
ADR-011 Tenant isolation: bridge model - pooled control
  plane, siloed data plane (bucket + catalog + compute).
ADR-012 Cloud platform + cost: PaaS-class + S3-API storage;
  monthly infra budget cap with alert (band is an ESTIMATE:
  roughly $75-250/month at single-digit tenants).
ADR-013 Scheduling: Postgres job table + own dispatcher;
  no Airflow/Temporal until a named limitation is hit.
ADR-014 Secrets: never in definitions/receipts/images;
  per-job short-lived tenant-scoped credentials only.
ADR-015 Versioning: SemVer, 12-month support window,
  requires-pin in project file, deprecate >=2 minors.
ADR-016 Cloud-only boundary: the never-cloud-only list is
  contractual (parse, check, local run, receipts, serve).
ADR-017 Semantic layer (REVISED): Metric definitions live
  IN the definitions system from M2 (one meaning of revenue
  in every brief, dashboard, and AI answer); emit to open
  semantic formats (OSI / MetricFlow-shaped); never build
  a second semantic engine.
ADR-018 MCP/agents (REVISED sequencing): read-only MCP over
  serve ships in the M2 era, built against the STATELESS
  MCP spec 2026-07-28 (LF Agentic AI Foundation); no write
  tools; row limits + receipt citation required on answers.
ADR-019 Domain apps: public APIs only; a needed private
  API is a Layer 0 bug and blocks the app milestone.
ADR-020 Vertical order: retail -> services -> healthcare
  (non-PHI wedge only), each gated by a readiness audit.
ADR-021 Model routing (NEW): model access ONLY through an
  internal routing interface; no gateway is a hard
  dependency or single point of trust. Any gateway used
  (LiteLLM - flagged after two reported 2026 supply-chain
  compromises - Bifrost, OpenRouter, Cloudflare AI Gateway)
  is pinned, scanned, isolated, and swappable.
ADR-022 PII gate (NEW): sensitivity is a gate type in the
  contract system - a contract may require PII columns to
  be masked or excluded before a dataset publishes.
  Designed in Tier 1; retail customer data is the driver.
ADR-023 Alerting (NEW): gate failures and freshness
  breaches alert through the kernel (local output; cloud
  email/webhook/Slack-class), inherited by all pillars.
  A gate that fails silently is not a gate. Cost budget
  alerts ride the same machinery.
ADR-024 ODCS target (NEW): contracts export to ODCS
  v3.2.0 (Bitol, LF AI & Data; v3.2 adds AI-agent context
  blocks used by the Action pillar). Supersedes the v3.1.0
  pin in earlier drafts.
ADR-025 Vectors (NEW): DuckDB VSS first (zero dependency;
  RAM-bound index, known limits); LanceDB as the embedded
  step-up on proven need; pgvector in cloud mode (Postgres
  already runs catalog + state). Chroma not used.
ADR-026 MLflow boundary (NEW): MLflow serves UNDER our
  definitions (experiment tracking, registry storage, GenAI
  scorers as components). Our definitions, gates, and
  receipts are the record of truth; the system must still
  stand if MLflow is removed. Boundary reviewed at each
  MLflow upgrade (monthly cadence; coordinated DB upgrades
  are an accepted, isolated ops cost).
