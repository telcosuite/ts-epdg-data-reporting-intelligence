# Data, Reporting, And Intelligence Feature Specifications

Reviewed: 2026-06-07

This folder contains the Suite 06 feature specifications for the app. Each specification is written as an implementation-ready telecom operating model covering intent, personas, decision rights, workflows, acceptance criteria, negative scenarios, APIs/events/data, NFRs, observability, controls, and definition of done.

Parent app: [Data, Reporting, And Intelligence App](../README.md)

## Suite 06 Operating Lens

Govern-to-comply and observe-to-improve through governed data products, lineage, quality, KPI evidence, reporting packs, and AI governance.

## App Data Ownership Boundary

Owns curated analytical models, data products, reference data governance records, KPI definitions, reports, insights, metadata, lineage, data-quality results, and AI governance evidence. It does not master BSS, OSS, billing, inventory, party, security, or partner operational records.

## Decision Rights

- CDO / data governance owner: sets data product policy, stewardship decision rights, data-quality thresholds, and escalation paths.
- Data product owner: publishes certified data products, contracts, schema versions, SLAs, and consumer obligations.
- Reporting analyst: builds KPI dashboards and reports from certified models without creating shadow operational masters.
- Regulatory reporting owner: assembles submission packs with lineage, retention, approval, and chain-of-custody evidence.
- AI governance owner: approves model use, drift thresholds, explainability evidence, and AI evidence snapshots.
- Data steward: resolves glossary, reference-data, MDM, lineage, and quality exceptions with domain owners.
- Operations manager: uses KPI, quality, reconciliation, and bottleneck evidence to improve telecom journeys.

## Feature Specification Index

| Feature specification | Intent | Primary governed objects | Decision rights |
| --- | --- | --- | --- |
| [Operational Data Platform](operational-data-platform.md) | Ingest, model, curate, and serve operational data from BSS, OSS, digital, partner, platform, and external systems with batch, streaming, CDC, event-sourced pipelines, and certified common domain models. | source feed, CDC subscription, event stream, curated domain model | source certification, pipeline promotion, schema compatibility |
| [Master Data And Reference Data](master-data-and-reference-data.md) | Govern telecom reference code sets, geography mappings, technology taxonomies, product and service families, resource types, status and reason codes, channel mappings, organization mappings, approvals, versioning, and quality controls. | reference data set, code set, mapping table, taxonomy version | new code approval, retirement approval, consumer migration |
| [KPI And Dashboard](kpi-and-dashboard.md) | Provide governed KPI definitions, metric lineage, dashboards, drill-down views, thresholds, and dashboard certification for executive, commercial, OSS, assurance, capacity, billing, revenue, partner, and platform operations. | KPI definition, metric formula, dashboard, threshold | KPI owner approval, formula version promotion, dashboard certification |
| [Analytics And AI Insight](analytics-and-ai-insight.md) | Detect anomalies, risk, recommendations, churn, capacity hotspots, service degradation, revenue leakage, operational bottlenecks, and explainable insights with governed handoff to planning, sales, assurance, care, fraud, and automation owners. | insight, model version, feature set, risk score | model promotion, insight severity, action recommendation |
| [Reporting And Regulatory](reporting-and-regulatory.md) | Produce scheduled, ad hoc, regulatory, operational, partner, finance, and compliance reports with access control, lineage, evidence, retention, approval, and external submission integration. | report catalog item, report run, regulatory obligation, submission pack | report certification, submission approval, evidence adequacy |
| [Metadata Lineage Glossary And Data Quality](metadata-lineage-glossary-and-data-quality.md) | Create enterprise metadata, lineage graphs, business glossary terms, quality rules, stewardship queues, and domain ownership evidence for operational and analytical data. | metadata asset, lineage edge, glossary term, quality rule | glossary approval, source authority confirmation, quality rule threshold |
| [Data Products Contracts MDM And Reconciliation](data-products-contracts-mdm-and-reconciliation.md) | Publish governed domain data products, data contracts, MDM survivorship rules, and finance or operational reconciliation dashboards without becoming the master of operational records. | data product, data contract, consumer subscription, MDM match group | contract approval, consumer onboarding, survivorship approval |
| [AI Governance Evidence Snapshots And Regulatory Pack](ai-governance-evidence-snapshots-and-regulatory-pack.md) | Govern AI model lifecycle, model cards, training data lineage, drift thresholds, explainability, approvals, immutable evidence snapshots, and regulatory packs for AI-assisted telecom decisions. | AI use case, model card, training dataset snapshot, drift result | AI use-case approval, model deployment approval, drift escalation |

## Cross-Feature Controls

- All feature APIs and events must carry tenant, geography or residency context where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, and version.
- All features must preserve ODA boundaries: app-owned writes stay in the owning app, while cross-app access uses APIs, events, workflow tasks, governed projections, or certified data products.
- All feature evidence must be audit-ready: actor, policy decision, before/after state, approval, exception, expiry, and chain-of-custody metadata are mandatory for material actions.
- All features must define negative scenarios for authorization failure, tenant/residency violation, stale or duplicate events, downstream outage, manual override, retention/legal hold conflict, and bulk replay or export.

## How To Use These Feature Specs

- Use each feature specification as the starting point for epics, stories, API contracts, event contracts, permissions, operational dashboards, test cases, and release gates.
- Confirm TMF API fit before implementation. Where no TMF Open API owns the platform/data/security/test/workflow lifecycle, document the extension API and keep it aligned to TMF resource and event patterns where practical.
- Keep app-owned writes inside the app boundary; direct database sharing, hidden spreadsheets, and undocumented manual controls are not acceptable implementation paths.

## Feature Detail Review Alignment (2026-06-14)

Source: [Suite Feature Detail Review](../../feature-detail-review.md) and [Critical Feature Review Enhancements](../modules-and-features.md#critical-feature-review-enhancements-2026-06-14).

The 2026-06-14 review upgrades this app feature set with required scope: certified data product SLAs, consumer-impact incidents, immutable regulatory snapshots, AI outcome monitoring, MDM survivorship disputes, and reconciliation workflows.

Apply this scope when refining the feature specifications in this folder:

- Add or update epics, stories, UI workbenches, APIs, events, app-owned data fields, DDL gaps, test cases, observability, runbooks, and definition-of-done evidence for the review scope.
- Preserve the app data ownership boundary. Cross-app access must use APIs, events, workflow tasks, governed projections, or certified data products rather than direct database sharing.
- If this scope needs technology beyond Angular, Spring Boot, PostgreSQL, and PrimeNG, offer open-source options with pros, cons, and a recommendation before implementation.
