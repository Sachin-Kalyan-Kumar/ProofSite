# ProofSite
### Evidence Intelligence & Verification for Public Infrastructure Projects

> Every claim should lead back to its evidence.

ProofSite is an evidence-reconciliation and verification layer for infrastructure projects. It helps project owners, auditors, project-management consultants and engineering teams trace public-works claims to the contract, Bill of Quantities (BOQ), Measurement Book (MB / e-MB), invoices, quality records and site evidence that support them.

ProofSite is designed to work **alongside existing project-management, e-measurement and construction ERP systems**, not replace them. It extracts information from project records, connects related evidence, runs explainable checks and routes exceptions to human reviewers.

**Status:** Concept / pre-development  
**Initial use case:** Road construction and resurfacing  
**Initial prototype target:** GOA BUILDATHON '27  
**Core principle:** Source-linked evidence, deterministic verification and human accountability.

---

## Contents
- [The problem](#the-problem)
- [Product vision](#product-vision)
- [What ProofSite is and is not](#what-proofsite-is-and-is-not)
- [Users and use cases](#users-and-use-cases)
- [End-to-end workflow](#end-to-end-workflow)
- [Core modules](#core-modules)
- [Verification rules](#verification-rules)
- [Evidence graph](#evidence-graph)
- [AI and human review](#ai-and-human-review)
- [Illustrative road-work scenario](#illustrative-road-work-scenario)
- [Architecture and technology](#architecture-and-technology)
- [Initial data model](#initial-data-model)
- [API outline](#api-outline)
- [Prototype scope](#prototype-scope)
- [Testing and quality](#testing-and-quality)
- [Security and responsible use](#security-and-responsible-use)
- [Data strategy](#data-strategy)
- [Roadmap](#roadmap)
- [Success criteria](#success-criteria)
- [Repository structure](#repository-structure)
- [Research and prior art](#research-and-prior-art)
- [Team principles](#team-principles)

---

## The problem

Infrastructure projects produce many related records: tender documents, contract agreements, BOQs, schedules of rates, approved variations, MB/e-MB entries, contractor invoices, material receipts, quality-control reports, laboratory certificates, inspection notes, daily progress reports and photographs.

Reviewing a claim can require a reviewer to follow references across these documents and systems. A claimed quantity may differ from the recorded measurement. An extra item may lack a linked approved variation. A mandatory quality report may be missing. A photo may be duplicated or associated with the wrong work item.

The hard problem is not simply extracting text from PDFs. It is determining **which evidence supports which claim, whether records agree, what is missing and what still requires physical verification**.

Digital systems for public-works management, e-measurement, billing and construction monitoring already exist. ProofSite does not assume every record is paper-based or disconnected. Its product hypothesis is that an independent, cross-record verification layer can make relationships and exceptions easier to inspect using documents and exports from existing systems.

## Product vision

Turn project records into a traceable evidence model:

1. **Ingest** contracts, BOQs, variations, invoices, measurements, quality documents and site evidence.
2. **Extract** fields and tables while retaining exact source references.
3. **Normalize** work-item identifiers, quantities, units, rates, dates and references.
4. **Link** records referring to the same project, BOQ item, claim or work location.
5. **Verify** relationships through explicit, testable rules.
6. **Explain** each finding with calculations and source pages.
7. **Route** incomplete or contradictory cases to human review.
8. **Preserve** original records, document versions and review history.

The output is not a black-box AI score. It is a set of findings a reviewer can reproduce and inspect.

## What ProofSite is and is not

### ProofSite is
- An evidence-intelligence and verification layer for infrastructure projects.
- A document extraction and cross-reference system.
- A deterministic quantity, amount, date and evidence-checking engine.
- A traceability graph connecting claims to source records.
- A human review workspace with an auditable activity history.
- An integration-friendly layer that can consume exports from existing systems.

### ProofSite is not
- A replacement for CPWD, PWD or municipal e-measurement and ERP systems.
- A system that automatically declares a contractor fraudulent.
- A substitute for qualified engineering inspection or laboratory testing.
- A guarantee that a photo proves physical construction quality.
- An autonomous payment approval or rejection system.
- A blockchain product without a concrete need for blockchain.

**Design rule:** ProofSite identifies what available records support, contradict or fail to establish. It does not make accusations or final payment decisions.

## Users and use cases

| User | Need |
|---|---|
| Public works / municipal project team | Review claims and supporting records consistently |
| Project Management Consultant (PMC) | Track evidence completeness across projects |
| Internal audit team | Trace an assertion to its original source |
| Infrastructure owner or lender | Understand claim support and unresolved exceptions |
| Site engineer | Submit structured progress and inspection evidence |
| Contractor project/accounts team | Identify missing or inconsistent documents before submission |

**Initial customer wedge:** a private infrastructure owner, PMC or engineering consultancy is a more practical pilot target than immediate government-wide deployment, where procurement and integration cycles may be long.

## End-to-end workflow

1. **Create project:** record project reference, client, contractor, location, contract value, dates and project type.
2. **Upload documents:** PDF, scanned PDF, JPG/PNG and structured CSV/XLSX exports.
3. **Extract and review:** identify document type, extract fields and tables, display original pages beside extracted values, allow corrections.
4. **Build evidence links:** connect BOQ items, variations, measurement entries, invoice lines, quality tests, inspections and photos.
5. **Run checks:** execute applicable verification rules and store inputs, rule version, calculations and source references.
6. **Review findings:** inspect pages, confirm or correct links, mark evidence insufficient, request more evidence and record a decision.
7. **Report:** generate a project-level and claim-level evidence report that separates record consistency, missing evidence and physical-inspection requirements.

Every extracted field should retain its raw value, normalized value, document ID, page number, table/row or bounding-box reference when available, extraction method/version and review status.

## Core modules

### 1. Project Workspace
Project metadata, contract summary, document register, versions, milestones, BOQ items, claims and review status.

### 2. Contract Intelligence
Contract/work-order extraction; BOQ table extraction; item codes, descriptions, units, quantities and rates; specifications; mandatory test requirements; approved variations and amendments; contract dates.

### 3. Evidence Intelligence
Invoice and bill extraction; MB/e-MB entry extraction; inspection and quality report extraction; material receipt and delivery records; daily progress reports and site photos; page-level source references.

### 4. Verification Engine
Quantity and unit reconciliation; rate and amount calculations; variation/approval checks; date-sequence checks; duplicate/conflicting records; mandatory evidence completeness.

### 5. Evidence Graph
Visual links between claims and evidence; trace paths from BOQ item to invoice; unlinked documents; unsupported assertions; contradictory evidence; graph traversal for investigation.

### 6. Review and Reporting
Prioritised exception queue; finding severity and calculable financial exposure; reviewer notes and decisions; evidence requests; PDF/CSV exports; activity history.

## Verification rules

The initial product should prioritise a small number of reliable checks rather than many shallow AI features.

| Rule | Inputs | Example outcome |
|---|---|---|
| Quantity reconciliation | BOQ, MB, invoice | Claimed quantity differs from measured quantity |
| Unit compatibility | BOQ, MB, invoice | `m³` and `tonnes` cannot be directly compared |
| Amount calculation | Quantity, contract rate, claim | Claim amount differs from quantity × rate |
| Variation authorisation | BOQ, variation order, claim | Extra item has no linked approved variation |
| Mandatory test evidence | Specification, test register, report | Required test document not found |
| Date consistency | Contract, MB, invoice, inspection | Dates conflict with project sequence |
| Duplicate photo | Hashes, image similarity | Same/highly similar image appears multiple times |
| Project identity | Project refs and document metadata | Record may belong to another project |
| Measurement traceability | BOQ, MB, location and date | Measurement has no defined work-item link |
| Evidence completeness | Claim requirements and links | Required evidence type is missing |

### Calculation safeguards
- Use decimal-safe arithmetic for quantities and money; avoid binary floating point for reconciliation.
- Every quantity must carry an explicit unit.
- Compare only compatible units. Any conversion must be explicit and reviewable.
- Respect contract-specific rounding and tolerance rules.
- Apply approved variations and amendments before calculating quantities or amounts.
- Account separately for taxes, deductions, retention, escalation and other contractual adjustments.
- Missing documents do not prove that work did not happen.
- Passing arithmetic checks does not prove physical quality.

### Finding statuses
- `CONSISTENT`: available records passed the defined check.
- `INCONSISTENT`: records conflict under a defined rule.
- `EVIDENCE_INCOMPLETE`: required supporting evidence was not found.
- `PHYSICAL_INSPECTION_REQUIRED`: documentary checks cannot establish a physical fact.
- `MATCH_REVIEW_REQUIRED`: candidate records could not be linked confidently.
- `NOT_APPLICABLE`: the check does not apply.
- `NOT_RUN`: insufficient structured inputs.

These statuses describe checks and evidence, not guilt or payment eligibility.

## Evidence graph

The evidence graph is the central product concept.

**Entities:** Project, Contract, ContractClause, BOQItem, VariationOrder, Claim, Invoice, InvoiceLine, MeasurementBook, MeasurementEntry, QualityTest, Inspection, DailyProgressReport, SitePhoto, Document, DocumentPage, VerificationRun, Finding and ReviewAction.

**Relationships:** `CONTAINS`, `GOVERNS`, `AMENDS`, `CLAIMS_AGAINST`, `MEASURES`, `SUPPORTED_BY`, `TESTS`, `INSPECTS`, `LOCATED_AT`, `SUPERSEDES`, `CONTRADICTS`, `REQUIRES_REVIEW`.

Example:

```text
Contract
  └── defines → BOQ Item 4.2: Bituminous layer
        ├── measured by → MB Entry 18
        ├── claimed in → Invoice Line 7
        ├── supported by → Quality Test Report 03
        ├── evidenced by → Site Photo 12
        └── checked by → Verification Run 2027-001
                              └── produces → Finding QTY-001
```

Each edge should record how it was created (manual, exact identifier, rule-based or model-suggested), its supporting references and review status. A graph relationship is not automatically proof.

## AI and human review

AI helps interpret unstructured information; deterministic code handles calculations and rule outcomes.

| Task | Method |
|---|---|
| Document classification | ML/LLM assistance with fallback |
| Clause and field extraction | OCR, layout-aware parsing, schema-constrained LLM |
| BOQ table extraction | Table extraction plus validation |
| Normalization | Deterministic normalization |
| Candidate record linking | Exact identifiers first, then fuzzy/semantic ranking |
| Quantity and amount calculations | Deterministic Python rules with Decimal |
| Mandatory evidence checks | Explicit rules |
| Duplicate image detection | File hash and perceptual/embedding similarity |
| Hidden construction quality | Physical inspection/laboratory evidence |
| Final payment or misconduct decision | Authorised human reviewer |

LLM output must be schema-validated. Unknown or unreadable fields remain null/unknown; the model must not silently invent values. Preserve source text and page references. Uncertain matches go to review. Corrections retain the original extraction and record who changed what, when and why.

## Illustrative road-work scenario

**Synthetic example only. These figures do not describe an actual government project.**

| Field | Value |
|---|---:|
| BOQ work item | Granular sub-base |
| Contract quantity | 400 m³ |
| Contract rate | ₹1,200 / m³ |
| Invoice quantity claimed | 500 m³ |
| Measurement Book quantity | 420 m³ |

The invoice exceeds the MB by 80 m³. At the illustrative rate, the difference is ₹96,000. The claim also exceeds the original BOQ quantity by 100 m³. ProofSite checks whether an approved variation/revised quantity exists and whether required quality evidence is linked.

Example finding:

```text
Finding: QTY-001
Status: INCONSISTENT
Work item: Granular sub-base
Invoice claim: 500 m³
Measurement entry: 420 m³
Difference: 80 m³
Illustrative value difference: ₹96,000

Evidence:
- BOQ: Document A, page 12
- Measurement Book: Document B, page 8
- Invoice: Document C, page 2

Next action:
Review the measurement entry and check for an approved variation.
This is not a fraud determination or payment decision.
```

Demo scenarios should include: consistent claim; quantity mismatch; missing quality report; potentially duplicated photo; unapproved variation; ambiguous BOQ match requiring human confirmation.

## Architecture and technology

```text
                    ┌────────────────────────┐
                    │       Next.js UI       │
                    │ Project / Review / Graph│
                    └───────────┬────────────┘
                                │ REST
                    ┌───────────▼────────────┐
                    │     FastAPI Backend    │
                    │ Auth / Projects / Docs │
                    └───────────┬────────────┘
                                │
           ┌────────────────────┼───────────────────┐
           │                    │                   │
    ┌──────▼──────┐      ┌──────▼──────┐     ┌──────▼──────┐
    │ Document    │      │ Verification│     │ Evidence    │
    │ Extraction  │      │ Rules Engine│     │ Graph       │
    └──────┬──────┘      └──────┬──────┘     └──────┬──────┘
           └────────────────────┼───────────────────┘
                                │
                    ┌───────────▼────────────┐
                    │ PostgreSQL + File Store│
                    └────────────────────────┘
```

| Layer | Proposed technology | Role |
|---|---|---|
| Frontend | Next.js, React, TypeScript | Dashboard and review |
| UI | Tailwind CSS, shadcn/ui | Responsive components |
| Backend | Python, FastAPI | API and orchestration |
| Schemas | Pydantic | Strict data validation |
| PDF | PyMuPDF, pdfplumber | Text/table extraction |
| OCR | Tesseract or hosted OCR | Scanned documents |
| LLM | Provider adapter (Gemini initially) | Extraction and candidate matching assistance |
| Rules | Python, Decimal | Reproducible verification |
| Database | PostgreSQL | Projects, records, findings and audit history |
| Graph | Relational edge tables; NetworkX initially | Evidence relationships |
| Images | OpenCV, perceptual hashing | Similarity checks |
| Storage | Local dev; S3-compatible object storage in deployment | Original files |
| Tests | Pytest and frontend test framework | Quality |
| Deployment | Vercel frontend; Render or equivalent backend | Prototype hosting |

Start with relational tables and explicit evidence links. A dedicated graph database is not required for the first prototype.

## Initial data model

| Table | Core fields |
|---|---|
| `projects` | id, name, reference, client, contractor, location, status |
| `contracts` | id, project_id, number, value, start_date, end_date |
| `documents` | id, project_id, type, filename, content_hash, version, uploaded_at |
| `document_pages` | id, document_id, page_number, extracted_text |
| `extracted_fields` | id, document_id, page, field, raw_value, normalized_value, status |
| `boq_items` | id, contract_id, item_code, description, unit, quantity, rate |
| `variation_orders` | id, contract_id, reference, approval_status, effective_date |
| `claims` | id, project_id, reference, period, status |
| `claim_lines` | id, claim_id, boq_item_id, quantity, unit, rate, amount |
| `measurement_entries` | id, project_id, boq_item_id, quantity, unit, date, source_document_id |
| `quality_records` | id, project_id, boq_item_id, test_type, result, date, source_document_id |
| `evidence_links` | id, source, target, link_method, review_status |
| `verification_runs` | id, project_id, rule_version, inputs_hash, timestamp, status |
| `findings` | id, run_id, rule_code, severity, status, explanation, impact |
| `review_actions` | id, finding_id, reviewer_id, action, reason, created_at |
| `audit_events` | id, actor, event_type, entity_type, entity_id, timestamp, metadata |

Use UUIDs for externally exposed IDs, foreign keys and suitable indexes. Store quantities with explicit units and decimal precision. Evolve the schema after examining real sample documents.

## API outline

```text
POST   /api/projects
GET    /api/projects
GET    /api/projects/{project_id}
PATCH  /api/projects/{project_id}

POST   /api/projects/{project_id}/documents
GET    /api/projects/{project_id}/documents
GET    /api/documents/{document_id}
GET    /api/documents/{document_id}/pages/{page_number}

POST   /api/projects/{project_id}/extract
GET    /api/documents/{document_id}/extractions
PATCH  /api/extractions/{extraction_id}

GET    /api/projects/{project_id}/boq
POST   /api/projects/{project_id}/boq/import

POST   /api/projects/{project_id}/verification-runs
GET    /api/projects/{project_id}/findings
GET    /api/findings/{finding_id}
POST   /api/findings/{finding_id}/review-actions

GET    /api/projects/{project_id}/evidence-graph
GET    /api/projects/{project_id}/reports/verification
```

All write endpoints must validate permissions, preserve audit events and return stable errors. Uploads must enforce size and content-type limits.

## Prototype scope

### P0 — Required
- Project workspace and PDF upload.
- Extract a basic BOQ table, invoice lines and MB entries.
- Allow users to correct extracted fields.
- Link records to BOQ items.
- Deterministic quantity and amount checks.
- Missing quality-evidence check.
- Source document and page references for every finding.
- Human review queue and downloadable report.
- Complete synthetic demo dataset, clearly labelled.

### P1 — Valuable
- Scanned PDF OCR.
- Approved variation handling.
- Duplicate image detection.
- Geo-tag photo metadata display.
- Evidence graph visualisation.
- Document versioning and append-only activity timeline.
- CSV/XLSX import.

### P2 — Later research
- Integration with existing e-MB/public-works systems.
- Drawing and plan interpretation.
- Geospatial comparison.
- Specific computer-vision checks for visible construction stages.
- Multi-project analytics.

### Out of scope for the first prototype
Autonomous payment decisions, automatic fraud accusations, live satellite monitoring, custom blockchain, full construction ERP, image-only claims of physical quality, and training a bespoke foundation model.

## Testing and quality

The verification engine must be testable without an LLM.

**Unit tests:** quantity parsing and precision; unit compatibility; rate × quantity; variation handling; date rules; missing evidence; duplicate detection; finding status transitions.

**Integration tests:** upload → extraction → correction → verification → finding; multiple records linked to one BOQ item; amendment → new version → affected checks rerun; reviewer action → audit event; report export with source references.

Maintain versioned synthetic golden cases with expected outputs.

Quality gates:
- No calculation without known inputs and compatible units.
- No finding without a rule identifier and explanation.
- No extracted value without a source reference or explicit unavailable-source status.
- No silent overwrite of source documents or extraction results.
- No LLM-generated pass/fail decision.
- Core verification tests must not require live paid API calls.

## Security and responsible use

Project files can contain commercially sensitive information, financial details, signatures, personal data and location metadata. Initial controls should include authentication; project-level authorisation; reviewer/contributor roles; secure secret management; file type/size and malware checks; private object storage; encryption in transit and at rest where supported; audit events for uploads, corrections, verification runs, exports and review decisions; retention/deletion policies agreed with the data owner; and no use of customer files for model training without explicit permission.

A file hash can help detect whether stored bytes changed. It does not prove authorship, when physical work happened or whether the contents are truthful.

ProofSite can only evaluate supplied information and configured rules:
- An internally consistent measurement may still not reflect the site.
- A photo may show a different place, date or work item.
- A geotag is metadata, not proof of physical work.
- A missing report does not prove a test was not conducted.
- A duplicate-photo alert is a review lead, not proof of deliberate reuse.
- A quantity difference may have a valid variation or contractual adjustment.
- OCR/LLM extraction can be wrong and must be reviewable.

Reports must state the checks performed, documents reviewed, unavailable records, rule version and unresolved limitations.

## Data strategy

Potential public sources:
- [Central Public Procurement Portal](https://eprocure.gov.in/eprocure/app)
- [Government Open Data Platform](https://www.data.gov.in/)
- [Comptroller and Auditor General of India](https://cag.gov.in/)
- [CPWD](https://cpwd.gov.in/)

Public tenders may provide contracts, BOQs and specifications, but a complete set of internal invoices, MB entries, quality records and site evidence is unlikely to be publicly available.

Use synthetic invoices, measurement records, test reports and photos where necessary. Label them in the UI, exports and demo narration. Never present generated documents as authentic government records or real audit findings.

Tag sources as `PUBLIC_SOURCE`, `CUSTOMER_AUTHORISED`, `SYNTHETIC_DEMO` or `INTERNAL_TEST_FIXTURE`. Retain source URL, retrieval date, usage/licence notes and transformations where applicable.

## Roadmap

1. **Foundation:** confirm demo scenario and documents; define schemas/statuses; set up frontend/backend skeleton and synthetic fixtures.
2. **Document intake:** project creation; file upload; classification; text/table extraction; extraction review UI.
3. **Verification core:** BOQ normalisation; invoice and MB extraction; matching; quantity and amount checks; missing evidence rules; tests.
4. **Evidence and review:** graph; source-linked findings; human review queue; audit timeline; reports.
5. **Demo polish:** duplicate photo feature; responsive UI; seeded end-to-end cases; error handling; performance and deployment.

**36-hour build principle:** complete one vertical slice—upload files, extract records, link evidence, detect a meaningful discrepancy with reproducible maths, show original pages, record a human review action and run the flow in the deployed demo.

## Success criteria

A reviewer should be able to create a project, upload documents, inspect extracted BOQ/invoice/measurement data, see how a claim was matched, reproduce every calculation, identify missing/inconsistent evidence, open the exact source page, correct an extraction without losing the original, record a reasoned review action and export an evidence-linked report.

Measure (do not assume): field extraction accuracy on a labelled set; BOQ-to-claim matching precision; rule correctness; findings with complete source traceability; reviewer time per test case; and end-to-end demo completion rate. Do not claim accuracy or time savings until measured on a documented dataset.

## Repository structure

```text
proofsite/
├── README.md
├── LICENSE
├── .gitignore
├── .env.example
├── docs/
│   ├── architecture.md
│   ├── data-model.md
│   ├── verification-rules.md
│   └── demo-scenarios.md
├── frontend/
│   ├── app/
│   ├── components/
│   ├── features/
│   │   ├── projects/
│   │   ├── documents/
│   │   ├── boq/
│   │   ├── claims/
│   │   ├── evidence-graph/
│   │   └── review/
│   ├── lib/
│   └── tests/
├── backend/
│   └── app/
│       ├── api/
│       ├── core/
│       ├── models/
│       ├── schemas/
│       ├── services/
│       ├── extraction/
│       ├── matching/
│       ├── verification/
│       ├── evidence_graph/
│       ├── reporting/
│       └── audit/
├── data/
│   ├── synthetic/
│   │   ├── contracts/
│   │   ├── boq/
│   │   ├── invoices/
│   │   ├── measurements/
│   │   ├── quality/
│   │   └── photos/
│   └── manifests/
└── scripts/
    ├── seed_demo.py
    └── verify_demo.py
```

The structure may evolve as the first working vertical slice is implemented.

## Research and prior art

ProofSite does not claim to invent OCR, e-measurement, construction ERP, photo monitoring or invoice matching. These sources informed the concept and must be independently checked before product or commercial claims are made.

### Public-works systems and guidance
- [CPWD Annual Report 2023–24](https://cpwd.gov.in/AnnualReport/Annual_Report_2023_24.pdf) — describes CPWD e-MB and related works-management capabilities.
- [Manual for Procurement of Works, Second Edition 2025](https://doe.gov.in/files/manuals_documents/Works_Manual_SE_2025.pdf) — guidance on measurement, interim payment certification and electronic measurement records.
- [IGCAR Works Contract Management System](https://www.igcar.gov.in/cmwd.html) — works-management reference including BOQ, measurement books and bill workflows.
- [Probity LiveWorks](https://www.probitysoftware.org/e-governance/liveworks) — public-works ERP reference.
- [OneEye](https://oneeye.in/) — construction monitoring and site evidence reference.
- [NirmanIQ](https://nirmaniq.com/track) — progress-photo and tracking reference.

### Audit context
- [CAG study report compendium](https://saiindia.gov.in/uploads/StudyReports/SR-StudyReports-06194a9b1d64a15-04023925.pdf) — includes an audit example involving road measurements and physical verification.
- [CAG Chhattisgarh audit report](https://cag.gov.in/uploads/download_audit_report/2023/11_-Chapter-III-_CA-of-General%2C-Social-and-Economic-Sectors-06942922ce4ce11.13784536.pdf) — includes examples of measurement-book irregularities.

### Open-source implementation references
Architectural references only; not endorsements or proof of production readiness.
- [IntelliRecon — AI Invoice Reconciliation](https://github.com/AATHTHIPANDI/IntelliRecon-AI-Invoice-Reconciliation) — extraction, matching, deterministic validation, human review and audit records.
- [Audit Evidence Graph + Tie-Out Workbench](https://github.com/imranrkhan13/audit-evidence-graph) — evidence links, deterministic tie-outs, review routing and append-only audit events.
- [DPRsnap — Daily Progress Report](https://github.com/Sreenivas-Sadhu-Prabhakara/dprsnap-daily-progress-report) — scope-linked daily records, unit-aware quantities, geotagged photos and record-integrity concepts.
- [Construction Progress Monitoring using Image Processing](https://github.com/terrsoshi/construction-progress-monitoring-image-processing) — image-comparison reference.
- [Quantity Takeoff & BOQ System](https://github.com/jffranco1202/quantity-takeoff-boq-system) — basic BOQ and quantity-estimation reference.

## Team principles

1. **Evidence over presentation:** a working traceable check matters more than a flashy dashboard.
2. **Deterministic where possible:** calculations and rule outcomes must be reproducible.
3. **Human accountability:** the system supports reviewers; it does not replace them.
4. **No invented data:** unknown values remain unknown.
5. **Transparent limitations:** distinguish document consistency from physical verification.
6. **Small vertical slices:** complete one end-to-end workflow before adding breadth.
7. **Real engineering:** tests, error handling, clear commits, documentation and deployment matter.
8. **Honest demos:** label synthetic data and never present simulated integrations as live.

---

## License

**To be decided.** Confirm ownership, third-party dependencies, intended commercial use and hackathon/institutional requirements before selecting a licence. Check the licences of reference repositories before reusing code or assets.

---

<p align="center">
  <strong>ProofSite</strong><br/>
  <em>Every claim should lead back to its evidence.</em>
</p>
