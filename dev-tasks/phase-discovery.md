# Data Reporting And Intelligence Phase Discovery

## App Identity

| Field | Value |
| --- | --- |
| Suite | Enterprise Platform, Data, And Governance |
| App | Data Reporting And Intelligence |
| App slug | `data-reporting-intelligence` |
| Implementation repo | `ts-epdg-data-reporting-intelligence` |
| Database | `ts_enterprise_platform_governance` |
| Schema | `data_reporting_intelligence` |
| APIs | TMF915, TMF696, TMF680, TMF667 |
| Generated date | 2026-06-17 |
| Phase/task signature | 8 phases / P01=14, P02=5, P03=5, P04=3, P05=5, P06=5, P07=3, P08=3 |

Phase count decision: 8 phases are evidence-derived from the current app-repo state, P01 runtime bootstrap requirements, and 8 build-ready feature files grouped by lifecycle, UI/API/data/event ownership, integration risk, and release gates.

Repeated skeleton audit: Evidence-derived and accepted for this app. Even when another app shares a phase/task-count signature, this discovery file cites this app's feature files, phase files, current repo state, and split/merge decisions; regenerate and split or merge phases if those inputs change.

## Input Evidence Inventory

| Evidence | Link | Status |
| --- | --- | --- |
| App implementation usage | [../implementation-file-usage.md](../implementation-file-usage.md) | Present |
| App README | [../README.md](../README.md) | Present |
| Modules and features | [../modules-and-features.md](../modules-and-features.md) | Present |
| Personas and journeys | [../personas-and-user-journeys.md](../personas-and-user-journeys.md) | Present |
| Suite data model | [../../data-model.md](../../data-model.md) | Present |
| Suite tech/UI guidance | [../../tech-and-ui-guidance.md](../../tech-and-ui-guidance.md) | Present |
| Suite implementation guide | [../../implementation-file-usage-guide.md](../../implementation-file-usage-guide.md) | Present |
| Repository strategy | [../../../../repository-strategy.md](../../../../repository-strategy.md) | Present |
| Feature: AI Governance Evidence Snapshots And Regulatory Pack | [../features/ai-governance-evidence-snapshots-and-regulatory-pack.md](../features/ai-governance-evidence-snapshots-and-regulatory-pack.md) | Present |
| Feature: Analytics And AI Insight | [../features/analytics-and-ai-insight.md](../features/analytics-and-ai-insight.md) | Present |
| Feature: Data Products Contracts MDM And Reconciliation | [../features/data-products-contracts-mdm-and-reconciliation.md](../features/data-products-contracts-mdm-and-reconciliation.md) | Present |
| Feature: KPI And Dashboard | [../features/kpi-and-dashboard.md](../features/kpi-and-dashboard.md) | Present |
| Feature: Master Data And Reference Data | [../features/master-data-and-reference-data.md](../features/master-data-and-reference-data.md) | Present |
| Feature: Metadata Lineage Glossary And Data Quality | [../features/metadata-lineage-glossary-and-data-quality.md](../features/metadata-lineage-glossary-and-data-quality.md) | Present |
| Feature: Operational Data Platform | [../features/operational-data-platform.md](../features/operational-data-platform.md) | Present |
| Feature: Reporting And Regulatory | [../features/reporting-and-regulatory.md](../features/reporting-and-regulatory.md) | Present |

## App Repository Current State Inventory

| Marker | Value |
| --- | --- |
| Repo exists | Yes |
| Runnable frontend: | No |
| Runnable backend: | No |
| App-specific migrations: | Yes |
| OpenAPI contract | Yes |
| Event contracts | Yes |
| Deployment skeleton | Yes |
| CI workflow | No |
| Current implementation conclusion: | Keep the zero-to-one foundation explicit until runnable frontend, backend, migrations, contracts, CI, deployment, and proof-slice evidence are all present in `ts-epdg-data-reporting-intelligence`. |

## Feature/Module Cluster Analysis

| Feature | Feature ID | Source detail carried into tasks | Implementing task IDs | Phase |
| --- | --- | --- | --- | --- |
| [AI Governance Evidence Snapshots And Regulatory Pack](../features/ai-governance-evidence-snapshots-and-regulatory-pack.md) | F-data-reporting-intelligence-001 |  | DT-06-data-reporting-intelligence-P06-T003, DT-06-data-reporting-intelligence-P06-T004, DT-06-data-reporting-intelligence-P06-T005 | P06 - Analytics, AI Insight, and AI Governance Evidence |
| [Analytics And AI Insight](../features/analytics-and-ai-insight.md) | F-data-reporting-intelligence-001 |  | DT-06-data-reporting-intelligence-P06-T001, DT-06-data-reporting-intelligence-P06-T002, DT-06-data-reporting-intelligence-P06-T005 | P06 - Analytics, AI Insight, and AI Governance Evidence |
| [Data Products Contracts MDM And Reconciliation](../features/data-products-contracts-mdm-and-reconciliation.md) | F-data-reporting-intelligence-001 |  | DT-06-data-reporting-intelligence-P02-T003, DT-06-data-reporting-intelligence-P02-T004, DT-06-data-reporting-intelligence-P02-T005, DT-06-data-reporting-intelligence-P08-T001, DT-06-data-reporting-intelligence-P08-T002, DT-06-data-reporting-intelligence-P08-T003 | P02 - Operational Data Platform Foundation, P08 - Privacy, Observability, Accessibility, and Release Readiness |
| [KPI And Dashboard](../features/kpi-and-dashboard.md) | F-data-reporting-intelligence-001 |  | DT-06-data-reporting-intelligence-P05-T001, DT-06-data-reporting-intelligence-P05-T002, DT-06-data-reporting-intelligence-P05-T005 | P05 - KPI Definitions, Reports, and Dashboard Delivery |
| [Master Data And Reference Data](../features/master-data-and-reference-data.md) | F-data-reporting-intelligence-001 |  | DT-06-data-reporting-intelligence-P03-T001, DT-06-data-reporting-intelligence-P03-T002, DT-06-data-reporting-intelligence-P03-T005 | P03 - Master Data and Reference Data Governance |
| [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md) | F-data-reporting-intelligence-001 |  | DT-06-data-reporting-intelligence-P03-T003, DT-06-data-reporting-intelligence-P03-T004, DT-06-data-reporting-intelligence-P03-T005, DT-06-data-reporting-intelligence-P04-T001, DT-06-data-reporting-intelligence-P04-T002, DT-06-data-reporting-intelligence-P04-T003 | P03 - Master Data and Reference Data Governance, P04 - Metadata, Lineage, Glossary, and Data Quality |
| [Operational Data Platform](../features/operational-data-platform.md) | F-data-reporting-intelligence-001 |  | DT-06-data-reporting-intelligence-P02-T001, DT-06-data-reporting-intelligence-P02-T002, DT-06-data-reporting-intelligence-P02-T005, DT-06-data-reporting-intelligence-P07-T001, DT-06-data-reporting-intelligence-P07-T002, DT-06-data-reporting-intelligence-P07-T003 | P02 - Operational Data Platform Foundation, P07 - Operational Data Platform Ingestion and Serving |
| [Reporting And Regulatory](../features/reporting-and-regulatory.md) | F-data-reporting-intelligence-001 |  | DT-06-data-reporting-intelligence-P05-T003, DT-06-data-reporting-intelligence-P05-T004, DT-06-data-reporting-intelligence-P05-T005 | P05 - KPI Definitions, Reports, and Dashboard Delivery |

## Phase Decision Matrix

| Phase file | Task count | Evidence basis | Exit gate |
| --- | --- | --- | --- |
| [P01-from-scratch-app-foundation-and-delivery-runtime.md](P01-from-scratch-app-foundation-and-delivery-runtime.md) | 14 | The planning pack and local repo inspection do not prove a complete runnable implementation for `ts-epdg-data-reporting-intelligence`; this from-scratch foundation phase creates the app-root runtime, governance, contracts, data, CI, deployment, observability, and proof slice before feature delivery. | A clean checkout of `ts-epdg-data-reporting-intelligence` can run Angular and Spring Boot, apply `data_reporting_intelligence` migrations, validate contracts/events, run Docker Compose and Helm checks, and prove one UI/API/data/event slice. |
| [P02-operational-data-platform-foundation.md](P02-operational-data-platform-foundation.md) | 5 | Build the Operational Data Platform, Data Products Contracts MDM And Reconciliation capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Data Reporting And Intelligence can execute the Operational Data Platform, Data Products Contracts MDM And Reconciliation workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests. |
| [P03-master-data-and-reference-data-governance.md](P03-master-data-and-reference-data-governance.md) | 5 | Build the Master Data And Reference Data, Metadata Lineage Glossary And Data Quality capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Data Reporting And Intelligence can execute the Master Data And Reference Data, Metadata Lineage Glossary And Data Quality workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests. |
| [P04-metadata-lineage-glossary-and-data-quality.md](P04-metadata-lineage-glossary-and-data-quality.md) | 3 | Build the Metadata Lineage Glossary And Data Quality capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Data Reporting And Intelligence can execute the Metadata Lineage Glossary And Data Quality workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests. |
| [P05-kpi-definitions-reports-and-dashboard-delivery.md](P05-kpi-definitions-reports-and-dashboard-delivery.md) | 5 | Build the KPI And Dashboard, Reporting And Regulatory capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Data Reporting And Intelligence can execute the KPI And Dashboard, Reporting And Regulatory workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests. |
| [P06-analytics-ai-insight-and-ai-governance-evidence.md](P06-analytics-ai-insight-and-ai-governance-evidence.md) | 5 | Build the Analytics And AI Insight, AI Governance Evidence Snapshots And Regulatory Pack capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Data Reporting And Intelligence can execute the Analytics And AI Insight, AI Governance Evidence Snapshots And Regulatory Pack workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests. |
| [P07-operational-data-platform-ingestion-and-serving.md](P07-operational-data-platform-ingestion-and-serving.md) | 3 | Build the Operational Data Platform capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Data Reporting And Intelligence can execute the Operational Data Platform workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests. |
| [P08-privacy-observability-accessibility-and-release-readiness.md](P08-privacy-observability-accessibility-and-release-readiness.md) | 3 | Build the Data Products Contracts MDM And Reconciliation capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work. | Data Reporting And Intelligence can execute the Data Products Contracts MDM And Reconciliation workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests. |

## Split/Merge Decisions

- P01 remains the app-runtime foundation because the local repo inspection does not prove a complete runnable implementation for `ts-epdg-data-reporting-intelligence`.
- Feature phases are grouped from source `features/*.md` files by lifecycle ownership, UI workbench/API/data/event coupling, security/privacy controls, observability, and release-test needs.
- Every feature file appears in task `Source evidence`, the tracker coverage matrix, and this discovery artifact; tracker-only feature references are not accepted as coverage.
- Generic phase names from older task packs are retired by this refresh and replaced with feature-derived phase names.

## Validator and Regeneration Notes

- Run `python3 telcosuite-skills/skills/tmf-dev-task-planner/scripts/validate_dev_tasks.py --root ts-planning/planning/suite-details/06-enterprise-platform-data-governance/data-reporting-intelligence --strict` after refresh.
- Re-run the mirror driver after validation so `ts-epdg-data-reporting-intelligence/dev-tasks/` remains byte-identical to the planning source.
- If a source feature changes, refresh this app pack and verify phase count, feature coverage, task detail quality, and mirror parity again.
