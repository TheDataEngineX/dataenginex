# DataEngineX - Design Docs

The public design of the platform, versioned with the code
and changed through the same pull-request flow. Governance
(the project charter, objectives, OKRs) is maintained by
the org internally; what is here is the design anyone can
build against.

## The platform in one line

Three pillars on one discipline: CLARITY (what is true,
Data System), FORESIGHT (what will happen, ML System), and
ACTION (what to do, and help doing it, AI System) - every
definition as code, every run gated, every run receipted.

## Index

- VISION.md - the vision, the official statement, the
  market and the gap it answers.
- ARCHITECTURE.md - the layered architecture: kernel +
  three pillar systems, runtime, cloud and apps, and the
  rules (R1-R5) that keep the layers real.
- DATA_LAYER_SYSTEM.md - the Clarity pillar in detail: the
  9 abstractions, contracts and gates, tiers of scope.
- SYSTEM_DESIGN.md - the system design for the kernel and
  all three pillars, the runtime, and the cloud.
- PRODUCT_DESIGN.md - product design: onboarding, trust
  features, the Retail Growth Brief, milestones M0-M5 on
  three pillar tracks, and the risk register.
- decisions/ADR_LOG.md - the architecture decision log
  (ADR-001..ADR-026, all PROPOSED until adopted as a set);
  individual decision records live beside it.

## Status honesty

These documents describe a platform under construction.
The foundation kernel (M0) is complete and tested:
definitions, the local engine, the state store, receipts,
and the retail golden dataset. The Foresight and Action
systems are design with named gates, proven in Phase 1.
Claims about what works are made only for what has passed
its gate.
