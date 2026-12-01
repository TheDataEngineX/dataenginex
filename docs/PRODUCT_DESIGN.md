# Product Design - DataEngineX (three pillar tracks)

Rewritten 2026-11-23 for the Project Charter; status lines
updated 2026-11-30. Milestones run
on THREE PILLAR TRACKS (Clarity / Foresight / Action) over
one kernel, inside the charter's Phase 0-4 roadmap. Evidence
honesty: items marked THIN come from single/blog/vendor
sources and are treated as hypotheses, not facts. Public
claims follow the charter's claims discipline (Section 12) -
a milestone's gate passing is what turns its claims on.

## Who meets what (audience sequencing, unchanged)

- Developers + entry-level technical staff -> the pillars
  and runtime (Layers 0/1).
- SMB owners -> Layer 2 apps only. They never see a schema.
Every design choice is checked against one question: does
this reduce the small team's support burden, or add to it?
Features that add burden need paying proof first.

## Onboarding - the 10-minute promise

- The starter ships WITH SAMPLE DATA (the retail golden
  dataset) so the first run teaches the tool, not the
  user's own data problems. Bar: install -> first Gold
  table -> first receipt in under 10 minutes, guide only.
  (TTFV benchmark evidence is THIN, so 10 minutes is our
  chosen bar, not a cited industry fact - charter OBJ-4.)
- For real SMB data: FILE UPLOAD BEFORE OAUTH. Accept the
  CSV/export the business already has on day one; API
  connections are step two, after value. Setup burden is
  the documented killer of SMB analytics adoption.
- Concierge before self-service: the cloud runs MANUALLY
  for 3-5 paid design partners before any self-service
  signup is built; manual support minutes per tenant are
  the metric that decides (charter OBJ-6/OBJ-7).

## Trust is a feature, designed in

- RECONCILIATION VIEW: every brief number traces to its
  sources and compares against the source system's own
  totals (the classic traps: timezones, proration, refunds
  counted differently). Ships WITH the brief, not after
  the first complaint.
- Every number carries "how this was computed": the receipt
  chain (sources, definition versions, gate results, cost).
  Freshness is printed on the brief ("data through Tue
  11:40 PM"), never implied.
- Insight feedback: each brief item has "right / wrong /
  not useful" - the data that tells us which insights
  deserve to exist.
- RECEIPT EXPLORER: receipts need a viewer. The cloud's
  catalog UI includes a receipt explorer (runs of all four
  kinds - pipeline, training, prediction, AI session - in
  one list, each opening to its proof). Locally, `dataenginex
  receipt` is the same view in the terminal. This is the
  lite catalog/observability surface the Nov 2026 research
  calls table stakes - built from receipts, not a second
  metadata system.

## The Retail Growth Brief (first app) - spec, three pillars

Canonical domain model: orders, order lines, products,
inventory snapshots, payments/refunds, customers, accounting
summary - mapped from Shopify / Square / QuickBooks /
Stripe; FILE EXPORTS are the v1 ingestion path, APIs follow.
KPIs are defined ONCE as Metric definitions in Gold
(ADR-017 revised): sell-through, inventory turnover, gross
margin %, GMROI, repeat purchase rate, stockout rate, plus
revenue/units by day. Where retail sources define a KPI
differently (e.g. stockout-rate denominators conflict), OUR
definition is printed on the brief wherever the number
appears.

The brief has SEVEN parts - the original six, now composed
from all three pillars:
  1. (Clarity) Yesterday / last-7-days headline numbers vs
     prior period, from contracted Gold.
  2. (Clarity) Top opportunity, with dollar estimate + basis.
  3. (Clarity) Top leak (stockouts, margin erosion, refund
     spike).
  4. (Foresight) The outlook: demand forecast and stockout
     risk for the coming period - ONLY where the model
     passed its baseline gate; where it did not, this part
     says so plainly, with the numbers (honest negative).
  5. (Action) The narrative + the assistant: the brief in
     plain words, and ask-your-data over the same Gold and
     metrics - every answer cited or refused.
  6. Inventory actions (reorder / slow movers), named SKUs.
  7. Data freshness + reconciliation status line, and
     one-tap feedback per item.
Delivered by email and the web view. (Research note: no
primary evidence compares daily-brief vs dashboard retention
for SMB retail - the brief is a labelled bet; the concierge
pilots generate the real evidence: renewal + feedback.)

## Second and third apps (decision 0022)

- SERVICES (scheduling + invoicing shapes): second, reusing
  the same three-pillar composition.
- HEALTHCARE: third, ONLY a non-PHI wedge (operations /
  scheduling / finance data). Full HIPAA scope waits for
  revenue and a separately approved compliance chain.

## Pricing shape (design intent, not a launch decision)

- Foundation, pillar systems, runtime: free, open source
  (Apache-2.0, decision 0003).
- Cloud/apps: per-BUSINESS subscription (not per-seat -
  SMB owners share logins anyway; per-seat punishes the
  tiny teams we serve). Usage is metered from receipts for
  cost visibility and budget alerts, not necessarily billed
  per unit at first.
- Concierge pilots are PAID (even cheaply): a paying design
  partner is the cheapest market research that exists.
- Services (from the company blueprint) are the other
  revenue leg: the Data Readiness Audit is the front door;
  every pilot starts with one (see risk 5).

## Milestones (pillar tracks; charter phases in brackets)

M0 KERNEL SPIKE [Phase 0] - Clarity track: COMPLETE -
   definition models, dataenginex check, state store,
   receipt v1, DuckDB + DuckLake run on the retail golden
   dataset, kernel alerting hooks. In parallel, Foresight and Action
   tracks deliver their DESIGN PACKS (definitions, gates,
   receipts) for adoption. GATE: the retail starter builds
   using ONLY the public API; both pillar design packs
   adopted (charter OBJ-1..OBJ-3, design half).
M1 RUNTIME LOCAL + PILLAR V0 PROOFS [Phase 1] - runtime:
   init/check/run/receipt/serve over all pillars'
   definitions; starter with sample data; quarantine;
   Docker image + PyPI release (OBJ-4). Foresight v0: the
   retail demand forecast, trained + evaluated end to end,
   baseline gate, training receipt (OBJ-2). Action v0:
   ask-your-data over retail Gold + documents, eval gates
   passing (OBJ-3). GATE: 3 external users finish the
   tutorial unaided; 10-minute bar met.
M2 CONTRACTS, FORMATS, SEMANTICS [Phase 2] - compatibility
   checker, ODCS v3.2 export, Iceberg adapter - verified on
   PUBLISHED packages. Metric definitions + semantic
   emission live. Read-only MCP server over serve (stateless
   2026 spec, ADR-018 revised). Foresight: registry +
   prediction serving + drift readings in production shape.
   Action: agent definitions with declared tool scopes;
   eval sets grow with real partner questions.
M3 RETAIL APP + CONCIERGE CLOUD [Phases 2-3] - the Retail
   Growth App (P6) composed of all three pillars (OBJ-5);
   cloud opens manually for 3-5 PAID design partners
   (OBJ-6). Security sign-off (OBJ-8) precedes the first
   external tenant - hard gate.
M4 SELF-SERVICE DECISION [Phase 4] - opens only if support
   minutes per tenant hold under the OBJ-7 budget for 4
   consecutive weeks; otherwise concierge continues.
M5 SECOND APP [Phase 4] - Services App spike on public
   APIs only; GATE: it ships without touching pillar
   internals.
LATER (each needs its own ADR + demand evidence): reverse
   ETL / activation from brief outputs (push segments back
   to CRM/ad tools - named by the research as fast becoming
   expected for a growth product), dbt project importer,
   notebooks story, MotherDuck serving option, standalone
   binaries, plugin marketplace, healthcare non-PHI wedge.

## Risks, each with its cheap gate

1. Over-abstraction -> the M0 gate (a real starter built on
   the public API only; failure = simplify the API).
2. Pillar sprawl (three systems = 3x surface) -> one shared
   kernel, thin v0 proofs on one scenario, WIP limit 1 per
   track, no app on an ungated pillar.
3. Cloud too early -> concierge is manual on purpose;
   self-service gated by measured support minutes.
4. SMB support burden -> measured by the 3-5 partner sample
   before any self-service build.
5. Data-readiness reality -> every pilot starts with a
   data-readiness AUDIT deliverable; if SMB data mess is
   not templatable, the app model changes before more code.
6. Gravity of dbt/Dagster/MotherDuck -> if developers route
   around us, the kept-open pivot is a dbt-ecosystem ADD-ON
   (contracts/receipts for dbt projects; the importer in
   LATER is the bridgehead).
7. Component absorption -> MLflow converges on the Action
   pillar's territory; the ADR-026 boundary (their
   components, our definitions/gates/receipts as the
   record) is the defence, reviewed at each MLflow upgrade.
8. Supply chain -> the routing interface (ADR-021) means no
   single gateway is a point of trust; pinned, scanned,
   isolated dependencies; patch-latency KR in the OKR annex.
9. DuckDB/DuckLake concentration (incl. DuckLabs joining
   AWS) -> table-format adapter + Iceberg path is the
   insurance; formats are open even if vendors move.
10. AI-built-code debt -> the test suites (golden, contract,
    property, idempotency, eval) are the spec; code without
    a passing suite does not merge, whoever wrote it.
