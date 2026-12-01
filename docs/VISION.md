# DataEngineX - Vision (aligned to the Project Charter)

Rewritten 2026-11-23; status lines updated 2026-11-30.
This document states the vision and the
reasoning under it. The governing document is
PROJECT_CHARTER.md; where any older project document differs
from the charter, the charter wins. Earlier versions of this
file framed the product as a developer workbench - that
framing survives, in its proper place: the workbench is the
daily experience of the runtime (Layer 1), not the vision
itself.

## The vision (Jay's canonical statement, 2026-10-28)

Help different domains of small and medium scale businesses
get insights to help their businesses grow, from their
different sources of data and information, using Data, ML and
AI. Cloud based, so they can access it from anywhere. Built
as a product/service they can make use of themselves.

## The official statement (how we say it publicly)

Vision: We help small businesses know what is true, see what
is coming, and act on it - AI working on their own data,
turning it into growth.

How we are different: Other tools give you pieces - a
dashboard here, a forecast there, a generic chatbot somewhere
else - and ask you to trust them. TheDataEngineX is one
platform where Clarity, Foresight, and Action work together,
and its AI works only from your own data and documents: every
number, forecast, and answer carries its proof - where it
came from, how it was checked, what it cost.

What it means to you: You stop running your business on gut
feel and stale spreadsheets. You see your business as it
really is, you see problems and opportunities before they
arrive, and you get help acting while there is still time -
including asking your business a question in plain words and
getting an answer you can check.

Benefits you get: Sell more of what sells. Stop stocking what
does not. Catch problems early instead of at month-end. Get
back the hours lost to manual reports - ask in plain words,
get a cited answer in seconds. Make decisions you can defend
- to yourself, your team, your bank - because every one comes
with evidence. All without hiring a data team or buying
enterprise software.

(Full text lives in PROJECT_CHARTER.md Section 2; the claims
discipline in charter Section 12 governs its use.)

## Three pillars, equal importance (per the charter)

The vision is carried by three pillars of EQUAL standing,
named in business terms, each delivered by one system:

- CLARITY - what is true? Delivered by the Data System:
  scattered sources become one trustworthy, contracted,
  provable picture of the business.
- FORESIGHT - what will happen? Delivered by the ML System:
  forecasts and scores the business can plan on, honestly
  evaluated against simple baselines - including the honest
  answer "your data cannot support this yet."
- ACTION - what should we do, and can you help us do it?
  Delivered by the AI System: assistants and agents that
  work from the business's own data and documents, cite
  their sources, refuse what they cannot ground, and stay
  inside declared guardrails.

Equal is structural, not rhetorical: each pillar has its own
system, definitions, quality gates, receipts, practice owner
(Data / ML / AI), and roadmap track - all standing on ONE
shared discipline, the kernel: definitions as code,
contracts and eval gates, a receipt for every run, one owned
state store, and serving. Security & Networking is the spine
across all three.

## Market and scale (unchanged from the Oct 2026 analysis)

- WHO uses it: the developers and entry-level technical
  staff AT an SMB - very often a solo developer, or a team
  of 1-5, where the same person is analyst, engineer, and
  support. There is no platform team and there never will
  be. The SMB OWNER reads the outputs (briefs, answers);
  the developer runs the platform.
- WHAT scale: SMB data - megabytes to low terabytes,
  thousands to hundreds of millions of rows. Stated as a
  design target: the range a single strong laptop or small
  server running DuckDB is built for, which is why
  local-first works here and an enterprise cluster is
  usually wasted money at this scale.
- WHERE the data lives: files and exports first - Excel/CSV
  from accounting, POS and e-commerce exports, payment
  exports, CRM spreadsheets, vendor CSVs, plus one or two
  databases. Files and light connectors first; enterprise
  integrations are not the entry point.
- WHY SMBs first: they feel the pains below daily, enterprise
  tools are priced and staffed out of reach, and one SMB can
  pilot on real work - the honest path from open source to
  production use. The economics are arithmetic: a mid-level
  data hire costs roughly $204k/year fully loaded (US,
  published wage data, Nov 2026 research), while a year of
  comparable tooling runs $3-9k.

## The real gap (why this needs to exist)

A data developer's actual day, especially an entry-level one:
1. Every project starts from an empty folder; hours go to
   boilerplate, and tests never get written.
2. Local development is broken: test against a slow, costly
   cluster, or test in pandas and pray production agrees.
3. Nobody teaches the failures: the double-run that doubled
   revenue, the 3-days-late file, the column that changed
   type, the bad rows that silently passed. Juniors meet
   them first at work, on the record.
4. Checking a file should take 5 seconds and takes 20
   minutes of notebook plumbing.
5. Proof of work is scattered: what did my run do, what did
   it cost, did the numbers change? Logs, memory, and hope.
6. AI help is unmeasured: copilots produce confident output
   a junior cannot check against the data.
The three pillars answer these directly: Clarity makes the
picture trustworthy, Foresight makes the future plannable,
Action makes help itself checkable (gates + receipts), and
the kernel's receipts answer #5 for every run of every kind.

## The daily experience (the workbench, in its place)

The developer-facing experience is the runtime: one
install, local-first, the same container image in the cloud.
init a project from a starter (not an empty folder), check
definitions before running, run locally in seconds, read the
receipt, serve Gold to apps and assistants. Failure drills
(double-run, late data, schema drift, bad-row quarantine)
remain a designed feature of the runtime roadmap - the way
juniors practice production failures safely. Tagline for
this experience: "Build it locally. Break it safely. Ship
it proven."

## Starter kits and domain order

A kit = realistic synthetic dataset with labelled hard cases
+ a working end-to-end project + drills + a guided path.
Domain order (charter Section 5; decision 0022): RETAIL first
(sales, stock, expenses - the golden dataset and first app),
SERVICES second (scheduling + invoicing), HEALTHCARE third
through a non-PHI wedge only.

## What success looks like (pointers, not new numbers)

- The measurable goals live in the charter (OBJ-1..OBJ-10)
  and the OKR annex (GOALS_AND_OKRS.md): the 10-minute
  onboarding bar, 100% receipt completeness, the baseline
  gate on every production model, citation coverage on AI
  answers, time-to-first-proof, support minutes per tenant.
- The habit we are building: a developer opens the runtime daily;
  an owner reads a brief whose every number carries proof;
  a junior can honestly say "I have handled a double-run,
  late data, and schema drift - here is my run history."

## Relationship to the old dataenginex

Do NOT follow the live dataenginex - not its approach,
structure, or way of working. What carries over, reframed:
medallion thinking, correctness and failure testing, run
receipts, domain projects, AI with evals, reuse-first open
source (licenses read before any core adoption; ELv2/BSL
tools stay out of the core). The unit changed: from a
library you import for one job to a platform a small team
runs its data, models, and AI on - with proof.
