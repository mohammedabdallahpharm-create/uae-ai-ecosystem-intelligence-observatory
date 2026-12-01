# Unified National Ecosystem Graph — Data Model

**Status:** additive design baseline  
**Version:** 1.0.0  
**Scope:** national AI ecosystem now; healthcare, health insurance and other sectors later.

## 1. Design objective

Represent the UAE ecosystem as one evidence-backed graph without conflating organisations, infrastructure assets, programmes, policies, projects, platforms, standards and AI models.

The graph must answer two different questions:

1. **What exists, who owns or operates it, and what is its evidenced status?**
2. **How can these capabilities connect across sectors as AI adoption scales toward agentic workflows?**

The graph must never turn thematic similarity, a partnership announcement, or a vendor's general capability into an asserted operational relationship.

## 2. Canonical record kinds

| Record kind | Represents | Example |
|---|---|---|
| `entity` | Legal or institutional actor | AIDA, G42, TII, MBZUAI |
| `infrastructure_asset` | A deployed or developing physical/digital asset or service | Khazna data centre, Riayati, UAE PASS |
| `project` | Bounded delivery initiative | Stargate UAE |
| `platform` | Shared software/platform capability | FedAI, National AI Gateway |
| `model` | Named AI model or model family release | Falcon Perception |
| `programme` | Time-bounded or ongoing organised programme | AI upskilling programme |
| `policy` | Policy direction or instrument | National Smart Health Services and AI Policy |
| `strategy` | Strategic framework | National AI Strategy 2031 |
| `standard` | Technical or data standard | Abu Dhabi HIE standards |
| `regulatory_requirement` | Legal or regulatory obligation | Healthcare cloud resilience circular |

An organisation must not be modelled as an infrastructure asset simply because it supplies, funds, or partners with an infrastructure project.

## 3. Namespaced IDs

Use globally unique IDs:

- `entity:<id>`
- `infrastructure:<id>`
- `project:<id>`
- `platform:<id>`
- `model:<id>`
- `programme:<id>`
- `policy:<id>`
- `strategy:<id>`
- `standard:<id>`
- `requirement:<id>`

All relationship endpoints must resolve to one canonical namespaced ID. This removes the current ambiguity where `target_record_id` can refer to an entity, project, model or strategy without declaring its kind.

## 4. Functional layers

The taxonomy in `src/data/record-taxonomy.json` assigns each current entity and infrastructure asset to one or more functional layers:

1. `governance-policy`
2. `compute-connectivity`
3. `models-research`
4. `platforms-agentic`
5. `capital-investment`
6. `adoption-workforce`
7. `health-data-interoperability`
8. `health-insurance-transactions`
9. `payments-financial-markets`
10. `digital-identity-trust`
11. `cybersecurity-privacy-governance`
12. `ai-agentic-systems`
13. `cloud-compute-data`

A record can participate in multiple layers. Its primary layer is a UI/navigation default, not an exclusive classification.

## 5. Recommended canonical record fields

### 5.1 Entity

```json
{
  "id": "g42",
  "record_kind": "entity",
  "name": "G42",
  "entity_type": "enterprise_group",
  "headquarters": { "country": "United Arab Emirates", "city": "Abu Dhabi" },
  "uae_presence": { "status": "headquartered", "evidence_ids": [] },
  "functional_layers": ["compute-connectivity", "capital-investment"],
  "capabilities": [],
  "evidence_status": "verified",
  "sources": [],
  "last_verified_at": "YYYY-MM-DD"
}
```

Do not use one `geography.country` field to mean both headquarters and UAE relationship. For international companies, preserve headquarters/origin separately from UAE offices, projects, customers, deployments and partnerships.

### 5.2 Infrastructure, project, platform or model asset

```json
{
  "id": "project:stargate-uae",
  "record_kind": "project",
  "name": "Stargate UAE",
  "asset_type": "ai_compute_campus",
  "operational_status": "under_construction",
  "operator_ids": [],
  "owner_ids": [],
  "developer_ids": [],
  "sector_scope": ["cross_sector"],
  "geography": { "country": "United Arab Emirates", "emirate": "Abu Dhabi" },
  "capabilities": [],
  "source_ids": [],
  "last_verified_at": "YYYY-MM-DD",
  "confidence": "medium"
}
```

Ownership, development, operation, technology supply, hosting and customer use are separate roles and must not be collapsed into a generic partner relationship.

## 6. Relationship model

Recommended relationship record:

```json
{
  "id": "rel-xxx",
  "source_record_id": "entity:g42",
  "target_record_id": "project:stargate-uae",
  "relationship_type": "builder",
  "evidence_status": "verified",
  "valid_from": null,
  "valid_to": null,
  "source_ids": [],
  "evidence_note": "Describe exactly what the cited source supports."
}
```

Relationship types should be controlled and role-specific, including:

- `owns`, `operates`, `develops`, `hosts`
- `builds`, `supplies_technology_to`, `connects_to`
- `integrates_with`, `exchanges_data_with`
- `regulates`, `governs`, `funds`, `invests_in`
- `researches_with`, `develops_model`, `publishes_model`
- `cohort_partner_of`, `programme_partner_of`
- `announced_partnership_with`

Avoid ambiguous values such as `partner` when the source identifies a more precise role.

## 7. Evidence and maturity are separate dimensions

Do not encode all confidence in one `verified` flag.

### Evidence status
- `verified`: the specific claim is supported by a cited source.
- `partially_verified`: some attributes are supported; material details remain unknown.
- `announced`: source confirms an announcement, not delivery.
- `under_review`: evidence is insufficient or contradictory.
- `unverified`: no adequate source has been established.
- `retired`: historical record; no longer current.

### Operational maturity
- `proposed`
- `announced`
- `in_development`
- `under_construction`
- `pilot`
- `commissioned`
- `operational`
- `partially_operational`
- `suspended`
- `retired`
- `not_applicable`

A source can verify that a project was announced while its operational maturity remains `announced`. A high-confidence announcement is not an operational asset.

## 8. Evidence rules

1. Cite the source that supports the exact claim, not merely a related organisation.
2. Government cohort membership proves cohort membership only.
3. A memorandum or partnership announcement does not prove commissioning, capacity, usage, production deployment or outcomes.
4. A published standard does not prove conformance by every participant.
5. A data exchange integration does not prove universal access, semantic equivalence or full workflow interoperability.
6. A cloud provider's UAE presence does not prove a particular healthcare workload is hosted there.
7. Each edge must have its own evidence; do not infer edges from shared membership or thematic similarity.
8. Preserve source publication date, retrieval/verification date and claim scope.

## 9. Geography model

Keep these concepts distinct:

- entity headquarters / country of origin
- UAE legal presence or office
- UAE service availability
- UAE project footprint
- emirate-level footprint
- data residency / hosting location
- customer or deployment footprint

Do not set an international company's headquarters country to UAE merely because it is a FedAI partner or has a UAE project.

## 10. Current classification baseline

`src/data/record-taxonomy.json` provides additive classifications for all 30 current entity records and all 17 current infrastructure-asset records (47 mappings total).

It deliberately does not rewrite existing source records or change the graph renderer. It is a safe taxonomy baseline for a subsequent, separately tested migration.

## 11. Known migration priorities

1. Resolve the institutional transition between UAE AI Office and AIDA without deleting historical programme evidence or assuming all responsibilities transferred.
2. Reconcile the `Inception` record with the `Inception42` name used by the FedAI announcement; do not silently rename until identity is confirmed.
3. Preserve `Etisalat` as a source-era name/alias where appropriate while distinguishing the current `e&` brand and relevant legal entity.
4. Add missing FedAI cohort entities only after canonical identity resolution; cohort membership alone must not assign technical capabilities.
5. Model Stargate UAE as a project and Falcon Perception as a model, not as untyped graph endpoints.
6. Add a Khazna-to-Stargate relationship with the precise role and source-supported maturity; do not infer commissioned capacity.
7. Represent National AI Gateway as a platform/component under FedAI only when the source and graph semantics are explicit.
8. Separate entity registry, asset registry and graph endpoint resolution while preserving existing UI compatibility.

## 12. Safe implementation sequence

- **Phase A — completed in this change:** add the functional taxonomy and this model document; do not change production records or UI behaviour.
- **Phase B:** migrate graph records to typed namespaced endpoints and add schema validation.
- **Phase C:** update the graph renderer to consume typed records and display record kind, role, maturity and evidence separately.
- **Phase D:** add cross-sector links only when directly evidenced, then introduce healthcare and health-insurance dependencies.
- **Phase E:** add automated checks for unresolved endpoints, duplicate IDs, missing sources, invalid statuses and stale verification dates.

## 13. Acceptance criteria for the next migration

- Every node has exactly one canonical namespaced ID and a declared record kind.
- Every edge resolves both endpoints.
- Every edge has a specific relationship type and at least one supporting source.
- Announcement status is never displayed as operational.
- Entity headquarters and UAE presence are not conflated.
- Models, programmes, policies and projects are not rendered as companies.
- Existing graph counts and views remain stable until migration tests pass.

## 14. Layered concentric map presentation

The primary interface is one national graph presented through concentric visual layers. The rings are a navigation and visual grouping device; they do **not** assert that every record in one ring is directly connected to every record in another.

- **Inner layer — UAE AI infrastructure and ecosystem:** national AI ecosystem entities and AI/cloud infrastructure initiatives classified in the functional taxonomy.
- **Middle layer — shared national enablers:** cross-sector payment rails, open-finance infrastructure and digital identity/trust capabilities.
- **Outer sector layer — healthcare and health insurance:** health information exchanges, payer-provider transaction infrastructure, health data standards, healthcare security/resilience requirements and healthcare AI capabilities.
- **Future sector layers:** additional sectors can be introduced as new typed records and evidence-backed relationships without creating a separate graph or changing the meaning of existing records.

The current baseline places 2 AI/cloud infrastructure assets in the inner infrastructure layer, 4 shared enablers in the middle layer and 11 healthcare/health-insurance assets in the outer sector layer. All 30 current entity records remain part of the national AI ecosystem core. These counts describe the current registry and its presentation, not completeness of the UAE ecosystem.

### Relationship inspection

Every rendered relationship edge is selectable. Selecting an edge opens its relationship type, evidence note, evidence status, confidence where available, endpoints and source links. Relationship records remain separate from node records.

Infrastructure relationship endpoints use namespaced IDs such as `entity:core42` and `infrastructure:core42-sovereign-ai-cloud-mou`. The renderer resolves entity aliases against the existing entity registry so cross-layer links are visible without duplicating entity records or changing source data.

The rings are not evidence. Only explicit relationship records with supporting sources produce edges. Announced initiatives remain visibly distinct in their asset detail from operational infrastructure.
