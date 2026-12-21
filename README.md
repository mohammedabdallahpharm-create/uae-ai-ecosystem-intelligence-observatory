# UAE AI Ecosystem Intelligence Observatory

An evidence-led observatory tracking how the UAE's artificial intelligence ecosystem is developing, connecting, and reshaping the economy.

> We do not simply track who is building AI in the UAE. We investigate how the ecosystem is evolving, interacting, and reshaping what comes next.

## Interactive observatory

The application provides:
- **Ecosystem map:** interactive entity and signal nodes, with documented relationships and evidence detail panels.
- **Signal registry:** dated developments with source links and validation notes.
- **Infrastructure lens:** eight cross-sector layers and an evidence-labelled registry of healthcare, insurance, financial, identity, cloud, security and AI infrastructure assets.
- **Relationship Intelligence:** inspect the institutional, operational, technical, partnership and transaction dimensions of documented links, with explicit evidence boundaries and agent-interpretation safeguards.
- **Seven research radars:** browse the ecosystem through the seven research lenses.
- **Cross-Radar Intelligence:** impact hypotheses linked to signals, clearly distinguished from established facts.
- **English / Arabic interface:** language toggle with RTL layout.

## What this project demonstrates

This observatory is the flagship research artefact in an evolving portfolio on agentic systems and intelligence design. It demonstrates several capabilities relevant to AI product and systems teams:

- **Decomposition:** breaking a broad ecosystem question into bounded research lenses.
- **Structured context:** maintaining entities, signals, relationships, sources and hypotheses as linked records.
- **Orchestration-ready workflow design:** defining how discovery, evidence capture, validation, synthesis and monitoring can be separated into coordinated stages.
- **Traceability:** preserving source provenance and the evidence behind each material relationship.
- **Observability:** exposing missing links, uncertain claims, validation questions and changes in the evidence base.
- **Human oversight:** keeping interpretation and consequential decisions reviewable rather than presenting machine-generated hypotheses as established facts.

**Important scope boundary:** the current application is an evidence-led research observatory. It is not itself a production multi-agent runtime, and it does not claim that autonomous agents are deployed to perform these research stages. Agent orchestration is a design direction being explored through the wider portfolio.

## Research architecture

Seven research radars organize the evidence:

1. Government, Strategy & Policy
2. Infrastructure & Compute
3. Models, Research & Innovation
4. AI Platforms & Agentic Systems
5. Industry Adoption & Transformation
6. Capital, Investment & Partnerships
7. Talent, Workforce & Education

Cross-Radar Intelligence connects records across these lenses. It is an analytical layer, not an eighth radar.

## Evidence discipline

Every factual record should be traceable to a source. We distinguish verified evidence from analysis and hypotheses. An announcement or stated target is not treated as proof of implementation, operational capacity, adoption, or outcomes.

## Original baseline (v0.1)

- 30 entities
- 9 dated signals
- 14 documented relationships
- 4 impact hypotheses under monitoring

The v0.1 baseline is a historical first research cut, not a complete census of the UAE AI ecosystem. Known gaps include operational commissioning evidence, production adoption, procurement, partner-role detail, and geographic coverage across all emirates.

## Latest audited registry snapshot — 7 December 2026

- 40 entity records
- 27 infrastructure/platform assets
- 17 entity-to-record relationships
- 39 entity-to-infrastructure or infrastructure-to-infrastructure relationships
- 35 infrastructure source records
- 67 functional taxonomy records

All 39 infrastructure relationship endpoints and all 16 entity-relationship endpoints resolve to registered entities or assets. Two entities remain unconnected because no sufficiently specific relationship is documented yet.

See [the national AI infrastructure and relationship audit](docs/national-ai-infrastructure-audit-2026-12-01.md), [the healthcare and agentic infrastructure expansion](docs/healthcare-agentic-map-expansion-2026-12-07.md), and [the Relationship Intelligence Layer methodology](docs/relationship-intelligence-layer-2026-12-07.md) for scope, evidence limits, corrections and remaining gaps. These counts describe the current research registry, not a complete census of the UAE ecosystem.

## Local development

```bash
npm install
npm run dev
npm run build
```

## Repository structure

- `src/App.tsx` — interactive observatory interface
- `src/data/` — application data copied from the canonical research registries
- `data/registry/` — canonical entity, signal, relationship and impact records
- `data/infrastructure/` — infrastructure layers, assets, relationships and source index
- `docs/healthcare-agentic-ecosystem-thesis.md` — cross-sector healthcare and agentic AI research thesis
- `docs/healthcare-agentic-map-expansion-2026-12-07.md` — evidence-backed healthcare infrastructure map expansion
- `docs/` — methodology and research notes

The canonical research records remain in `data/`. The application copies under `src/data/` are the build-time interface data source and should be refreshed when the registries change.
