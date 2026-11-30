# UAE AI Ecosystem Intelligence Observatory

An evidence-led observatory tracking how the UAE's artificial intelligence ecosystem is developing, connecting, and reshaping the economy.

> We do not simply track who is building AI in the UAE. We investigate how the ecosystem is evolving, interacting, and reshaping what comes next.

## Interactive observatory

The application provides:
- **Ecosystem map:** interactive entity and signal nodes, with documented relationships and evidence detail panels.
- **Signal registry:** dated developments with source links and validation notes.
- **Infrastructure lens:** eight cross-sector layers and an evidence-labelled registry of healthcare, insurance, financial, identity, cloud, security and AI infrastructure assets.
- **Seven research radars:** browse the ecosystem through the seven research lenses.
- **Cross-Radar Intelligence:** impact hypotheses linked to signals, clearly distinguished from established facts.
- **English / Arabic interface:** language toggle with RTL layout.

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

## Current baseline (v0.1)

- 30 entities
- 9 dated signals
- 14 documented relationships
- 4 impact hypotheses under monitoring

The baseline is a first research cut, not a complete census of the UAE AI ecosystem. Known gaps include operational commissioning evidence, production adoption, procurement, partner-role detail, and geographic coverage across all emirates.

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
- `data/infrastructure/` — infrastructure layers, assets and source index
- `docs/healthcare-agentic-ecosystem-thesis.md` — cross-sector healthcare and agentic AI research thesis
- `docs/` — methodology and research notes

The canonical research records remain in `data/`. The application copies under `src/data/` are the build-time interface data source and should be refreshed when the registries change.
