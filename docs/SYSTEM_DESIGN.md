# System Design - DataEngineX (kernel + three pillars)

Rewritten 2026-11-23 for the Project Charter; status lines
updated 2026-11-30. Currency checked
against the Nov 2026 competitive/stack research (versions and
risks below are as of Nov 2026). Decisions marked DEFAULT are
the recommended defaults in design/ADR_LOG.md (all PROPOSED
until adopted as a set - charter open item 1).

## Whiteboard 1 - the whole system on one page (ASCII)

  USERS: SMB technical staff (run it) / SMB owners (read it)
  SOURCES: file exports first (POS, e-commerce, accounting,
           CRM), then light connectors, then databases
                          |
                          v
  +--------------------------------------------------------+
  | LAYER 2: APPS + CLOUD                                  |
  | cloud: pooled control plane (accounts, scheduling,     |
  | catalog + receipt explorer, billing meters) ->         |
  | per-tenant data plane (ephemeral container, tenant     |
  | bucket + catalog)                                      |
  | apps: Retail Growth (P6) -> Services (P7); website P8  |
  +-------------------------+------------------------------+
                            | dispatches jobs (same image)
  +-------------------------v------------------------------+
  | LAYER 1: RUNTIME (dex-studio; one image, local = cloud)|
  | init / check / run / receipt / serve + read-only MCP   |
  +-------------------------+------------------------------+
                            | depends on (PyPI pins)
  +-------------------------v------------------------------+
  | LAYER 0: KERNEL (definitions, gates, receipts, state,  |
  | serving)                                               |
  |   +--------------+ +--------------+ +--------------+   |
  |   | CLARITY      | | FORESIGHT    | | ACTION       |   |
  |   | Data System  | | ML System    | | AI System    |   |
  |   +--------------+ +--------------+ +--------------+   |
  +-------------------------+------------------------------+
  STORAGE: DuckLake (default) / Iceberg / Parquet -
  bronze/ silver/ gold/ quarantine/ _receipts/ + model
  registry + eval sets. SPINE (vertical, all layers):
  Security & Networking - isolation, egress, secrets.

## Whiteboard 2 - one run, any pillar (the shared discipline)

  Every pillar runs the same shape:
  DEFINITIONS (as code, versioned) -> GATE -> EXECUTE ->
  RECEIPT. Data: contract gate (failures quarantined with
  the rule named). ML: evaluation gate (ship only if the
  model beats the agreed baseline; margin in the training
  receipt). AI: eval gate (groundedness, citation coverage,
  refusal correctness; failures are failed eval runs, never
  silently shipped). EVERY receipt: inputs, definition and
  code versions, gate results, duration, cost - files are
  the record, databases only index.
  TRUST BOUNDARIES: (a) user definitions: trusted on a
  laptop; in cloud they run ONLY inside the tenant's
  ephemeral, egress-restricted container; (b) the control
  plane never holds customer data - only job specs and
  receipts cross; (c) tenant isolation is storage +
  credentials + compute, never just a filter.

## The kernel (Layer 0 core) - detailed design

- Definition models: Pydantic v2 (ADR-003). Data checks are
  OUR checks compiled to DuckDB SQL - neither Pandera nor
  Great Expectations is a hard core dependency.
- Contracts: Avro/Confluent compatibility vocabulary;
  backward at Silver, full at Gold (ADR-004); breaking
  change = new major dataset version. Export target is
  ODCS v3.2.0 (ADR-024; v3.2 also adds AI-agent context
  blocks, which the Action pillar uses).
- State store from DAY ONE (ADR-005): SQLite local /
  Postgres cloud, ONE schema: intervals, snapshots,
  registries, receipt index. Owned state is what makes
  re-runs idempotent in all three pillars.
- Receipts (ADR-006, revised): versioned JSON; EMIT
  standard OpenLineage run events (the industry-standard
  run receipt) and carry our facets on top - rows per
  layer, per-rule quality results, eval scores, definition
  versions, duration, cost. Designed for verification by
  the customer, not only for our debugging.
- Alerting (ADR-023): gate failures and freshness breaches
  alert through the kernel (local output; cloud email/
  webhook/Slack-class), so every pillar inherits it.
- Kernel contents stay deliberately short: definitions,
  loader, DAG builder, gate machinery (contract +
  compatibility checker, eval runner harness), check
  compiler, executor, table-format adapters, state store,
  receipt writer, ODCS exporter. Everything else is a
  pillar or app concern.

## Clarity - Data System (P1) - summary

Full design: DATA_LAYER_SYSTEM.md. Headlines: fixed
medallion first (reversible default); 9 abstractions
(Source, Structure, Contract, Layer, Transform, Pipeline,
Metric, Serving, Run); PII as a gate type (ADR-022);
Metric definitions are the semantic layer (ADR-017
revised) - defined in-system, emitted to open semantic
formats, never a second engine; ingestion merge/SCD2
delegated to dlt 1.32 (ADR-007).

## Foresight - ML System (P2) - design (Phase 0 pack)

- Definitions: FeatureSet (declared against Gold structures,
  point-in-time correct), Model (algorithm, target, training
  data reference), Evaluation (metrics, baseline, thresholds),
  Prediction (serving contract: inputs, outputs, freshness).
- The gate: a model ships only if it beats the agreed naive
  baseline on the agreed metric on held-out data; the
  comparison is recorded in the TRAINING RECEIPT (data
  snapshot, code version, features, metrics vs baseline).
  A model that fails is reported as an honest negative -
  that report is a product feature (charter OBJ-2, OKR
  KR5.5).
- MLflow boundary (ADR-026): MLflow is used UNDER our
  definitions for experiment tracking and registry storage.
  It is a component, not the platform: our definitions,
  gates, and receipts are the record of truth; if MLflow
  were removed, the system's claims would still stand.
  This boundary matters because MLflow 3.x is converging
  on GenAI eval/tracing itself - we integrate it without
  being absorbed by it. Operational note: MLflow's monthly
  cadence and coordinated DB upgrades are an ops cost we
  accept knowingly, isolated behind the integration.
- Drift: prediction receipts carry drift readings from the
  first model; drift alerts ride the kernel alerting.
- v0 proof (Phase 1): retail demand forecast on the golden
  dataset, end to end, receipted, gated.

## Action - AI System (P3) - design (Phase 0 pack)

- Definitions: KnowledgeSource (corpus, refresh, access
  rules), Retrieval (chunking/embedding as declared config),
  Agent (task, tools allowed - declared scopes, guardrails),
  EvalSet (questions, expected grounds, thresholds).
- The gates: groundedness, citation coverage (claims carry
  sources or the system refuses), refusal correctness -
  implemented ON established scorers (MLflow GenAI scorers /
  DeepEval / Ragas-class metrics, ADR-026 applies: scorers
  are components; our EvalSet definitions and AI receipts
  are the record). Eval failures quarantine like bad data.
- Model access ONLY through the ROUTING INTERFACE
  (ADR-021): an internal abstraction over model providers.
  No single gateway is a hard dependency or a point of
  trust - the Nov 2026 research flags LiteLLM after two
  reported 2026 supply-chain compromises; any gateway used
  (LiteLLM, Bifrost, OpenRouter, Cloudflare AI Gateway) is
  pinned, scanned, isolated, and swappable behind the
  interface.
- Vectors (ADR-025): start with DuckDB VSS (zero new
  dependency; known limits: index in RAM, not top-tier for
  production RAG); step up to LanceDB (embedded, hybrid
  search) when a workload proves the need; pgvector in
  cloud mode, where Postgres already runs the catalog and
  state store. Chroma is not used (its cloud is winding
  down Dec 2026; governance signal noted).
- Agents: LangGraph-class orchestration (LangGraph 1.x is
  GA and mature); "LangGraph-style" behind our Agent
  definitions, so the graph model serves the definitions,
  not the reverse. AI works ONLY from governed Gold data,
  metrics, and documents through platform APIs - never raw
  sources (charter Section 4 boundary).
- v0 proof (Phase 1): ask-your-data assistant over retail
  Gold + documents, passing its eval gates (OBJ-3).

## Runtime (Layer 1) - detailed design

- Project format: folder + manifest pinning the foundation
  (`requires-dataenginex`), so incompatible projects fail
  with a readable error, not a traceback.
- NO in-process Python sandbox exists that is safe
  (ADR-009): locally definitions are trusted code; in
  cloud, the ephemeral egress-restricted container per
  tenant job IS the sandbox.
- Distribution (ADR-010): container-first (signed,
  multi-arch, DuckDB extensions baked in) + a thin PyPI
  shim carrying the `dataenginex` command (decision 0012).
  Binaries deferred with a named trigger.
- Parity (ADR-016): the cloud runs the IDENTICAL image at
  the IDENTICAL pins. Never-cloud-only list is contractual:
  parse, check, local run, receipts, serve.
- MCP (ADR-018, revised sequencing): a READ-ONLY MCP server
  over serve ships in the M2 era, built against the
  STATELESS MCP spec 2026-07-28 (handshake/session removed)
  under the Linux Foundation's Agentic AI Foundation. Row
  limits + receipt citation required on answers. Rationale
  for moving it earlier than the original later-phase plan:
  every
  comparable ships MCP early because coding agents are the
  distribution channel (Nov 2026 research). No write tools.

## Cloud (Layer 2) - detailed design

- Isolation (ADR-011): pooled control plane (Postgres +
  row-level security), SILOED data plane: per-tenant
  bucket with scoped credentials, per-tenant DuckLake
  catalog, per-job ephemeral compute.
- Scheduling (ADR-013): Postgres job table + own
  dispatcher; no Airflow/Temporal until a named limitation
  is written into an ADR amendment.
- Secrets (ADR-014): never in definitions, receipts, or
  images; short-lived tenant-scoped credentials per job.
- Cost reality (ESTIMATE, labeled): published PaaS rows put
  a small production stack around $54-82/month and S3 at
  $0.023/GB-month; the all-in estimate for single-digit
  tenants is roughly $75-250/month. ADR-012 sets a monthly
  infra budget cap with alert - the bill must be boring.
  Per-tenant/per-run costs come from receipts (OKR annex
  Section 3), with budget alerts on top (ADR-023).
- Backup/DR: DuckLake snapshots natively; RPO/RTO targets
  set at cloud launch and restore-tested quarterly (OKR
  KR1.5).
- Engine scaling: DuckDB scales vertically and covers the
  SMB range; Spark enters only on a named per-tenant escape
  trigger, never as a platform rewrite.

## Format and version currency (Nov 2026, load-bearing)

- DuckDB 2.0.1 LTS (supported to Oct 2027); NOTE: 2.0 files
  are unreadable by 1.x - pin 2.0.x and plan upgrades.
  DuckLabs joined AWS (Aug 2026); DuckDB stays MIT under
  its Foundation - governance watched, technology sound.
- DuckLake spec 1.0 (Apr 2026) is production-ready with a
  backward-compatibility guarantee, but remains
  DuckDB-centric with no PKs/indexes - the Iceberg path is
  therefore load-bearing insurance, not decoration
  (ADR-002). The market has settled: Iceberg = neutral
  standard, Delta = Databricks default (read-only
  elsewhere is exactly market-aligned).
- The DuckDB `delta` extension still cannot UPDATE/DELETE/
  MERGE/ALTER - the original correction stands: no medallion
  write path on Delta.

## Licensing

RESOLVED (decision 0003): Apache-2.0 + DCO + trademark
policy for the foundation. Both package repositories carry
the Apache-2.0 LICENSE and declare it in their package
metadata. Standing rule: every candidate core dependency's
LICENSE file is read before adoption (the Nov 2026
landscape moved under several tools - Soda Core went ELv2,
GX Cloud was acquired and withdrawn - which is exactly why
the rule exists).
