# DataEngineX - Layered Architecture (kernel + three pillars)

Rewritten 2026-11-23 to match the Project Charter; status
lines updated 2026-11-30. The layering
verdict from Oct 2026 stands (foundation -> runtime -> apps,
rules R1-R5); what changed is what sits in the foundation: a
SHARED KERNEL plus THREE PILLAR SYSTEMS of equal standing -
Clarity (Data), Foresight (ML), Action (AI). Governing doc:
PROJECT_CHARTER.md. Pillar detail: DATA_LAYER_SYSTEM.md
(Clarity) and SYSTEM_DESIGN.md (all three), both in this
folder.

## The layers

LAYER 0 - THE KERNEL AND THE PILLAR SYSTEMS (open source).
  THE KERNEL (package `dataenginex` on PyPI): the shared
  discipline as code - definition machinery (Pydantic v2
  models, loader, versioning), the contract/gate machinery,
  the receipt format and writer (OpenLineage-compatible:
  standard run events plus our facets), the state store
  (SQLite local / Postgres cloud, one schema), table-format
  adapters, and serving primitives. The kernel knows no
  domain and no pillar's specifics.
  PILLAR SYSTEMS (siblings on the kernel, equal standing):
  - CLARITY / Data System (in `dataenginex` today): Source,
    Structure, Contract, Metric (semantic definitions),
    Layer, Transform, Pipeline; fixed medallion executor;
    DuckDB engine. Status: M0 complete; M1 in progress.
  - FORESIGHT / ML System (own package when it starts):
    FeatureSet, Model, Evaluation, Prediction definitions;
    training/evaluation runner; registry integration
    (MLflow under our definitions - ADR-026 boundary);
    drift readings. Status: design Phase 0, v0 Phase 1.
  - ACTION / AI System (own package when it starts):
    KnowledgeSource, Retrieval, Agent, EvalSet definitions;
    eval runner on established scorers; model access ONLY
    through the routing interface (ADR-021); vector step-up
    path VSS -> LanceDB -> pgvector (ADR-025). Status:
    design Phase 0, v0 Phase 1.
  Forbidden in Layer 0: UI, accounts, HTTP servers beyond
  serve primitives, cloud/tenant concepts, domain logic.
  Character: small, boring, stable; changes reluctantly.

LAYER 1 - RUNTIME (repo dex-studio; the command is
  `dataenginex`, decision 0012). Depends on the
  Layer 0 packages, pinned by minor version. Contents:
  project loader, CLI (init / check / run / receipt /
  serve) for ALL pillars' definitions, one container image
  (identical local and cloud), local serve API, and - from
  M2 - the read-only MCP server over serve (ADR-018 as
  revised: built against the stateless MCP spec 2026-07-28).
  Character: the developer-facing product; may change faster
  than Layer 0; uses ONLY Layer 0 public APIs (R2).

LAYER 2 - CLOUD AND APPS.
  (a) Cloud service: pooled control plane (accounts,
      scheduling, catalog + receipt-explorer UI, billing
      meters) dispatching to a siloed per-tenant data plane
      (ephemeral container, tenant bucket + catalog).
  (b) Domain apps (ours): Retail Growth App first - it
      COMPOSES the pillars (Clarity numbers, Foresight
      outlook, Action narrative + assistant) through public
      APIs only; Services App second.
  (c) Third-party apps: anyone can install the foundation
      and build; the layering simply stops forbidding it.
  Character: fastest-moving; an app can be rewritten without
  touching the foundation. That disposability is the point.

THE SPINE (not a layer - a cross-cutting program, P9):
  Security & Networking practice: tenant isolation (storage
  + credentials + compute), egress-restricted job container
  standard, secrets handling, release signing, access
  reviews. Gates the cloud (charter OBJ-8).

## The rules that make layering real (R1-R5, unchanged)

R1 ONE-WAY DEPENDENCIES. Apps -> runtime -> pillars ->
   kernel. Nothing imports upward, ever.
R2 DOGFOOD RULE. Our apps and runtime use ONLY the public
   APIs, with the pinning a stranger would use; shipped
   builds install the foundation FROM PyPI. A gap is a
   foundation API proposal, never an import of internals.
R3 RULE OF TWO. Code starts in the consumer that needs it;
   it is promoted DOWN only when a SECOND consumer needs
   it - at most one promotion per milestone. This rule now
   also governs the kernel: a mechanism enters the kernel
   only when a second PILLAR needs it (the gate machinery
   qualified the day ML needed gates, not before).
R4 TWO SPEEDS. Foundation and pillar-system releases are
   rare and careful; apps release whenever; consumers pin
   and upgrade deliberately.
R5 THE PROJECT FORMAT BELONGS TO LAYER 0. Definition files
   are the foundation's contract; runtime and cloud are
   replaceable executors. If every app vanished, user
   projects would still be valid and runnable.

## Repo shape (as built 2026-10-28, supersedes the monorepo sketch)

  GitHub org TheDataEngineX:
    dataenginex/   Layer 0: kernel + Clarity system
                   (src/dataenginex), docs/decisions/
    dex-studio/    Layer 1: runtime (src/dex_studio)
    website/       TheDataEngineX.org (rewrite after the
                   first release, charter P8)
    .github/       org profile
  Both packages start at version 0.0.1; dex-studio pins
  dataenginex>=0.0.1,<0.1. Branch protection on main in
  both repos; SDLC = main + feature branches, PR review
  (decision 0002 in the dataenginex repo). Foresight and
  Action get their own repos when their Phase 0 designs are
  adopted - not before there is something to put in them.

## Build order

Sequencing lives in the charter roadmap (Phase 0-4) and
PRODUCT_DESIGN.md in this folder (milestones M0-M5 on three pillar
tracks). The architectural constraint on that order: kernel
mechanisms land only via R3, pillar systems prove themselves
on the retail scenario before any app composes them, and no
app ships on an ungated pillar.

## What this structure buys (and costs) - honestly

BUYS: both audiences from one core (import-it developers,
never-see-code owners); change isolation (apps disposable,
foundation stable); an open-core shape that never needs a
retroactive license closure; three pillars that can advance
in parallel under three practices without three different
quality religions - the kernel IS the shared religion.
COSTS: API stability is a duty to ourselves first (R2 makes
us our own first victim - a feature wearing a cost's
clothes); multiple release rhythms to run; the standing
temptation to over-abstract the kernel "for the pillars
coming later" - mitigated by R3, enforced at review.
