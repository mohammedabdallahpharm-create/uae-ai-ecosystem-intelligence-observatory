# National AI infrastructure and relationship audit — 1 December 2026

## Scope and method

This audit reviewed the registry and application copies on the `feat/unified-national-graph-taxonomy` branch. It checked record identity, source coverage, operational maturity, relationship coverage, and whether an edge states only what its cited evidence supports. Primary government, regulator and operator sources were preferred. Operator announcements are explicitly labelled as operator-reported where no independent commissioning, usage or performance evidence was found.

## Confirmed corrections and additions

### FedAI

The UAE Government's 27 November 2026 announcement names 17 first-cohort partners. The registry previously contained only 13 matching partner records (with source-era naming differences for Etisalat/e& and Inception/Inception42) and contained no cohort-membership edges.

- Added records for Saal.ai (the company brand named as SAAL in the government announcement), Arabic.AI, Open Innovation and EDC.
- Retained existing IDs for `eand` and `inception` to avoid breaking references; corrected the display names/aliases to e& (Etisalat) and Inception42.
- Added 17 `first_cohort_partner` edges from partner entity records to the typed FedAI infrastructure-platform node.
- Every edge explicitly states that cohort membership does not establish technical scope, contract, deployment or operational integration.
- Saal.ai and Arabic.AI now have direct company-source identity records. Open Innovation and EDC remain `under_review` for canonical legal identity; EDC is not expanded because the announcement gives only the acronym.

**Modelling correction:** FedAI is a national platform/ecosystem, not a legal entity. It has been moved out of the legacy entity registry and into the infrastructure/platform asset registry as `infrastructure:fedai`, with announced maturity. Its 17 cohort links now use explicit entity-to-infrastructure endpoints. This is a targeted typed-record correction; other project/model/strategy records still require the wider namespaced-record migration.

### du sovereign AI stack

Added three aggregate infrastructure records based on du's 16 November 2026 announcement:

- National HyperAI — sovereign AI inference, GPUaaS, MaaS and agentic workflows.
- National Hypercloud — the cloud platform on which du says HyperAI is built.
- du UAE data-centre footprint — five live data centres as one portfolio-level record because individual sites were not named in the announcement.

Added three edges: du operates HyperAI; HyperAI is built on National Hypercloud; du owns and operates the five-site data-centre footprint. The announcement is a first-party operator source. Status is recorded as operational/available as reported by du, with medium confidence; independent production usage and facility-level validation remain open.

NVIDIA GPU compute is retained as a described capability of the stack, not a separate named asset or a vendor relationship, because the source does not specify GPU models, procurement or the contractual supplier role.

### Khazna

Khazna was already present but had no source and was marked under review. Its official website identifies its data-centre design/build/operations business and reports 30 live data centres, six ongoing projects and 673 MW portfolio capacity across the UAE. The entity is now source-backed and the portfolio is represented as one aggregate asset. These figures are operator-reported and are not treated as independent proof of AI-ready capacity, individual site status or available GPU compute.

## Counts after this update

- Entity registry records: 33 (FedAI is excluded from organisation count; two provisional participant identities remain under review).
- Entity relationship records: 14 (unchanged; existing project/model/strategy links retained).
- Infrastructure assets: 22 (17 prior + 4 du/Khazna additions + FedAI platform).
- Infrastructure relationship records: 28 (7 prior + 4 du/Khazna edges + 17 FedAI cohort-membership edges).

## Items deliberately not changed

1. The 2020 UAE AI Hardware Infrastructure Report surveyed 40+ government, private and academic entities and listed more than 10 high-end systems. It is a historical discovery baseline, not a current 2026 inventory. Historical systems such as Artemis, POD3, Moro Cloud, ADNOC HPC, UAEU and NYUAD Dalma require current operator-level verification before being added as operational assets.
2. The UAE AI Office and AIDA are retained as separate historical/institutional records until the precise transition of mandates, staffing and functions is documented. No unsupported merge or deletion was made.
3. Stargate UAE and the Core42/e& sovereign AI cloud/compute announcements remain separate from commissioned infrastructure. Announcement status is not upgraded.
4. No healthcare workload has been inferred for National HyperAI, National Hypercloud, du's data centres or Khazna's portfolio.
5. No partner-specific technical roles have been inferred for FedAI beyond the government-confirmed first-cohort membership.

## Remaining high-priority gaps

- Resolve canonical legal identities and roles for SAAL, Open Innovation and EDC.
- Migrate FedAI, Stargate UAE, Falcon Perception, strategies, policies and programmes out of the legacy entity/loose target-record model into typed records.
- Build a current facility-level data-centre inventory across operators, including Khazna, du, Moro Hub, G42/Core42 and other UAE operators, with named sites, owner, operator, capacity, commissioning date and evidence.
- Independently validate cloud certifications, data residency boundaries, GPU inventory, service availability and production workloads.
- Expand relationships beyond public partnership announcements into documented ownership, operation, hosting, network, data exchange, procurement, research and customer deployments.
- Review the 11 previously isolated organisations for missing evidence-backed edges; absence of an edge in the registry is not evidence of no relationship.

## Primary sources used

- UAE Government / Dubai Protocol Department, first FedAI cohort announcement, 27 November 2026: https://www.protocol.dubai.ae/en/media-listing/news-events/in-the-presence-of-hamdan-bin-mohammed-the-uae-government-announces-the-first-cohort-of-partners-in-the-national-agentic-ai-technology-ecosystem-fedai/
- du, National HyperAI launch announcement, 16 November 2026: https://www.du.ae/about/media-centre/newsdetail/du-launches-national-hyperai-to-power-sovereign-ai
- Khazna Data Centers official homepage and portfolio overview: https://khaznadatacenters.com/
- UAE AI Office, AI Hardware Infrastructure Report UAE (2020): https://ai.gov.ae/infrastructure_report/

