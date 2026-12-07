# Healthcare and agentic infrastructure map expansion — 7 December 2026

## Purpose

Extend the UAE AI Ecosystem Intelligence Observatory with evidence-backed healthcare-sector institutions, platforms and relationships. The expansion connects the clinical-data layer, health-insurance transaction layer and emerging AI clinical platforms without implying that they form one fully integrated or autonomous system.

## Added institutional entities

- **Department of Health — Abu Dhabi (DoH):** Abu Dhabi healthcare regulator and strategic authority.
- **Dubai Health Authority (DHA):** Dubai healthcare and health-insurance regulator.
- **Abu Dhabi Health Data Services (ADHDS):** M42 company and operator of Malaffi.
- **M42:** Abu Dhabi-headquartered healthcare group that launched Ossi.

Each entity has a dedicated registry record and a functional-layer taxonomy entry. Institutional mandates, platform operation and technology provision are represented as separate roles.

## Added infrastructure assets

### eClaimLink / Dubai Health Post Office

- Layer: Healthcare–Insurance Transaction Infrastructure.
- Scope: Dubai.
- Status: operational.
- Evidence supports eClaims, eEligibility, eAuthorisation, ePrescription, eReferral and standardised data sets.
- DHA's investment guide describes exchange among providers, payers, patients, authorities and external systems, including financial institutions.
- The eClaimLink portal displayed current standard-data updates dated 7 December 2026 when reviewed.

**Boundary:** Electronic transaction exchange and remittance advice are not, by themselves, evidence of automated adjudication, direct bank settlement or autonomous claims decisions. The eClaimLink About page names Dimensions Healthcare as an implementation partner; it is not added as a separate entity in this expansion because its canonical legal identity and current operating role have not yet been independently resolved.

### OSSI — M42 Multi-Agent AI Clinical Platform

- Layer: AI & Agentic Systems Infrastructure.
- Scope: UAE facilities, with M42 also reporting activation in Bahrain.
- Status: operational, based on M42's reported activation across seven facilities in the UAE and Bahrain.
- Initial agents: Ambient Scribe, Health Record, Clinical Q&A and Coding.
- M42 documents HL7, FHIR or custom API integration options.
- M42 states that clinicians review and approve generated documentation before it enters the EMR.

**Boundary:** Ossi is a multi-agent clinical platform, but this does not establish autonomous clinical decision-making. Coding outputs are suggestions for review; no payer adjudication or claims-payment authority is inferred.

## New evidence-backed relationships

1. DoH regulates/oversees the Abu Dhabi healthcare environment in which Malaffi is a strategic initiative.
2. ADHDS operates Malaffi.
3. M42 develops and launched Ossi.
4. Microsoft Azure provides the cloud and AI infrastructure underpinning Ossi, as described by M42.
5. Ossi powers the specific AI physician-assistant capability integrated into Malaffi, as reported by WAM.
6. DHA is institutionally associated with eClaimLink as its eClaim project.
7. M42 identifies ADHDS as one of its group companies.
8. DoH and ADHDS are identified as public-private partners for building and operating Malaffi.

The infrastructure relationship registry now contains 39 records; the entity relationship registry contains 16 records.

## Additional payer, provider-contract and payment-system links — 7 December 2026

- Added **Central Bank of the UAE (CBUAE)** and **Al Etihad Payments (AEP)** as institutional entities, using CBUAE's own descriptions of its payment-system mandate and AEP's subsidiary/operator role.
- Linked CBUAE to **UAEFTS** as owner, host and manager, consistent with the official UAEFTS page.
- Linked AEP to **Aani** as the instant-payment platform operator. Aani's documented participants are licensed financial institutions and payment service providers.
- Added **Abu Dhabi Standard Provider Contract (SPC)** as a regulatory-framework asset and linked DoH as the issuer of the updated framework under Circular 2024/180.
- Updated Aani and UAEFTS operator references to the named entity records and added the corresponding official sources to the canonical source registry.

**Critical boundary:** These additions document the institutional and technical payment infrastructure. They do not establish that Aani or UAEFTS is integrated with health-insurance claim adjudication, provider reimbursement, or payer-provider settlement. The SPC template is an agreement between an insurance company and a provider; the circular is addressed to providers, insurers and DoH-licensed TPAs, which does not mean every TPA is a party to every provider contract.

## Validation update

- Canonical and application copies match for entities, infrastructure assets, infrastructure sources and infrastructure relationships.
- No duplicate IDs were found in the updated entity, asset or infrastructure-relationship registries.
- All 39 infrastructure relationships have valid entity/asset endpoints.
- Aani and UAEFTS operator entity references resolve to the new entity records.
- The eight previously unresolved target IDs in the entity relationship registry now resolve to evidence-backed records for Stargate UAE, Falcon Perception and the UAE National AI Strategy 2031. A further CBUAE-to-AEP subsidiary relationship is now recorded. Two entities (AIDA and the Ministerial Council for AI and Development) remain without documented graph relationships; they are intentionally left unconnected rather than assigned speculative edges.

## Important distinctions preserved

- **Malaffi / NABIDH / Riayati:** clinical health-information exchange and national-record connectivity.
- **Shafafiya:** Abu Dhabi health-data standards and exchange infrastructure, with specific reporting obligations; it is not represented as a complete insurer adjudication or payment-settlement platform.
- **Riayati e-Claims Post Office:** payer-provider insurance transaction exchange in the Northern Emirates.
- **eClaimLink:** Dubai health-insurance transaction exchange.
- **Ossi:** clinical workflow assistance and multi-agent platform; it is not represented as an autonomous clinical decision-maker or insurance adjudicator.

No direct production integration is asserted between eClaimLink, Shafafiya, Riayati e-Claims, Aani, UAEFTS or any named insurer/TPA unless a workflow-specific source establishes it.

## Registry snapshot after expansion

- 40 entities
- 27 infrastructure/platform assets
- 35 infrastructure sources
- 17 entity relationship records
- 39 infrastructure relationship records
- 67 functional taxonomy records

These are registry counts, not a complete census of UAE healthcare or AI infrastructure.

## Sources

- DHA, About DHA: https://www.dha.gov.ae/en/AboutUs
- eClaimLink, About: https://www.eclaimlink.ae/about.aspx/default.aspx
- eClaimLink portal: https://www.eclaimlink.ae/
- DHA, Dubai Health Investment Guide 2024: https://www.dha.gov.ae/uploads/122024/Dubai%20Health%20Investment%20Guide20241247378.pdf
- DoH, About: https://www.doh.gov.ae/en/about
- DoH, Malaffi: https://www.doh.gov.ae/en/featured/malaffi.aspx
- M42, About M42: https://m42.ae/who-we-are/about-m42/
- M42, Ossi launch, 22 October 2026: https://m42.ae/media-resources/news/m42-launches-ossi-in-abu-dhabi-future-health-the-ai-platform-transforming-clinician-patient-connections/
- M42, Ossi platform: https://m42.ae/what-we-do/digital-health-solutions/ossi/
- WAM, Malaffi AI physician assistant, 10 November 2026: https://www.wam.ae/en/article/c36osyl-department-health-abu-dhabi-integrates-physician
- M42, Digital Health Solutions: https://m42.ae/what-we-do/digital-health-solutions/
