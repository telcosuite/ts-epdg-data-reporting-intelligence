# Data Reporting And Intelligence P03 - Master Data and Reference Data Governance Development Tasks

Suite: Enterprise Platform, Data, And Governance

App: Data Reporting And Intelligence

App slug: `data-reporting-intelligence`

Implementation repository: `ts-epdg-data-reporting-intelligence`

Phase: P03 - Master Data and Reference Data Governance

Phase file: `P03-master-data-and-reference-data-governance.md`

Phase rationale: Build the Master Data And Reference Data, Metadata Lineage Glossary And Data Quality capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Data Reporting And Intelligence can execute the Master Data And Reference Data, Metadata Lineage Glossary And Data Quality workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Master Data And Reference Data](../features/master-data-and-reference-data.md)
- [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md)

## Phase Tasks

### DT-06-data-reporting-intelligence-P03-T001: Build Master Data And Reference Data API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P03 - Master Data and Reference Data Governance |
| Priority | P0 |
| Source evidence | [Master Data And Reference Data](../features/master-data-and-reference-data.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../data-reporting-intelligence.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Master Data And Reference Data |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/enterpriseplatformdatagovernance/datareportingintelligence/MasterDataAndReferenceDataController.java`, `data_reporting_intelligence.master_data_and_reference_data`, `contracts/events/MasterDataAndReferenceDataStateChangedEvent.json`, and `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/master-data-and-reference-data` |
| Dependencies | DT-06-data-reporting-intelligence-P01-T013 |
| Outputs | `MasterDataAndReferenceDataController`, `MasterDataAndReferenceDataService`, `data_reporting_intelligence.master_data_and_reference_data` migration, `MasterDataAndReferenceDataStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/master-data-and-reference-data` using TMF620, TMF629, TMF632, TMF633, TMF634, TMF637, TMF638, TMF639, TMF667, TMF673, TMF674, TMF675, TMF680, TMF696, TMF915, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Master Data And Reference Data` state in `data_reporting_intelligence.master_data_and_reference_data` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `MasterDataAndReferenceDataStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: Code-set change request, Domain owner approval, Consumer impact review, Reference-data publication.
- Carry source details into code and tests for personas CDO / data governance owner, Data product owner, Reporting analyst and objects reference data set, code set, mapping table, taxonomy version; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/master-data-and-reference-data`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `data_reporting_intelligence.master_data_and_reference_data.id`, and appends `MasterDataAndReferenceDataStateChangedEvent` to `data_reporting_intelligence.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/master-data-and-reference-data/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Master Data And Reference Data` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `data_reporting_intelligence.master_data_and_reference_data` is required.

#### Definition Of Done

- `MasterDataAndReferenceDataController`, service, repository, DTOs, validation, error model, and migration for `data_reporting_intelligence.master_data_and_reference_data` are committed under `ts-epdg-data-reporting-intelligence`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/master-data-and-reference-data`, `data_reporting_intelligence.master_data_and_reference_data`, and `MasterDataAndReferenceDataStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/master-data-and-reference-data` return `403` and write a denial audit row instead of exposing `Master Data And Reference Data` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `data_reporting_intelligence.master_data_and_reference_data` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `MasterDataAndReferenceDataStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Master Data And Reference Data` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `data_reporting_intelligence.master_data_and_reference_data` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `MasterDataAndReferenceDataService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/master-data-and-reference-data` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `data_reporting_intelligence.master_data_and_reference_data` columns and indexes; event replay tests validate `contracts/events/MasterDataAndReferenceDataStateChangedEvent.json` and `data_reporting_intelligence.event_outbox` ordering.

### DT-06-data-reporting-intelligence-P03-T002: Build Master Data And Reference Data workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P03 - Master Data and Reference Data Governance |
| Priority | P1 |
| Source evidence | [Master Data And Reference Data](../features/master-data-and-reference-data.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../data-reporting-intelligence.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Master Data And Reference Data |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/master-data-and-reference-data/`, `tests/e2e/master-data-and-reference-data.spec.ts`, Grafana panel `master-data-and-reference-data`, and `docs/operations-runbook.md#master-data-and-reference-data` |
| Dependencies | DT-06-data-reporting-intelligence-P03-T001 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/master-data-and-reference-data/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas CDO / data governance owner, Data product owner, Reporting analyst.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows Code-set change request, Domain owner approval, Consumer impact review, Reference-data publication, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/data-reporting-intelligence/master-data-and-reference-data`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Master Data And Reference Data` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `master-data-and-reference-data` refreshes, then it shows the metric and links to `docs/operations-runbook.md#master-data-and-reference-data`.

#### Definition Of Done

- `frontend/src/app/pages/master-data-and-reference-data/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/master-data-and-reference-data.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Master Data And Reference Data` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Master Data And Reference Data` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/master-data-and-reference-data.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-06-data-reporting-intelligence-P03-T003: Build Metadata Lineage Glossary And Data Quality API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P03 - Master Data and Reference Data Governance |
| Priority | P0 |
| Source evidence | [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../data-reporting-intelligence.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Metadata Lineage Glossary And Data Quality |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/enterpriseplatformdatagovernance/datareportingintelligence/MetadataLineageGlossaryAndDataQualityController.java`, `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality`, `contracts/events/MetadataLineageGlossaryAndDataQualityStateChangedEvent.json`, and `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/metadata-lineage-glossary-and-data-quality` |
| Dependencies | DT-06-data-reporting-intelligence-P03-T001 |
| Outputs | `MetadataLineageGlossaryAndDataQualityController`, `MetadataLineageGlossaryAndDataQualityService`, `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality` migration, `MetadataLineageGlossaryAndDataQualityStateChangedEvent` outbox schema, OpenAPI operations, unit/contract/migration/event replay tests |
| Missing evidence | No |

#### Implementation Notes

- Implement command and query APIs for `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/metadata-lineage-glossary-and-data-quality` using TMF632, TMF637, TMF638, TMF639, TMF667, TMF678, TMF680, TMF688, TMF696, TMF915, with create, update, search, detail, lifecycle transition, timeline, evidence, and exception endpoints where the feature lifecycle requires them.
- Persist `Metadata Lineage Glossary And Data Quality` state in `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality` with tenant, brand/market, lifecycle state, source authority, idempotency key, correlation ID, actor, reason code, audit fields, and `tmf_payload` JSONB.
- Publish `MetadataLineageGlossaryAndDataQualityStateChangedEvent` through the transactional outbox with changed fields, replay metadata, consumer acknowledgement state, and reconciliation status for workflows: Metadata harvesting, Glossary approval, Quality rule execution, Stewardship remediation.
- Carry source details into code and tests for personas CDO / data governance owner, Data product owner, Reporting analyst and objects metadata asset, lineage edge, glossary term, quality rule; keep cross-app references read-only unless they arrive through governed APIs/events/projections.

#### Acceptance Criteria

1. Given an authorized persona submits `POST /api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/metadata-lineage-glossary-and-data-quality`, when required fields and policy checks pass, then the API returns `201` with `$.state`, persists `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality.id`, and appends `MetadataLineageGlossaryAndDataQualityStateChangedEvent` to `data_reporting_intelligence.event_outbox`.
2. Given a stale, duplicate, or out-of-order request hits `PATCH /api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/metadata-lineage-glossary-and-data-quality/{id}`, when optimistic locking or idempotency validation fails, then the API returns `409` with `$.error.code='stale-or-duplicate-command'` and no second event is emitted.
3. Given another app needs `Metadata Lineage Glossary And Data Quality` state, when it requests data, then it receives TMF-aligned API/event/projection output and no direct database access to `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality` is required.

#### Definition Of Done

- `MetadataLineageGlossaryAndDataQualityController`, service, repository, DTOs, validation, error model, and migration for `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality` are committed under `ts-epdg-data-reporting-intelligence`.
- OpenAPI contract tests, unit tests, Flyway migration tests, event schema tests, and event replay tests cover `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/metadata-lineage-glossary-and-data-quality`, `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality`, and `MetadataLineageGlossaryAndDataQualityStateChangedEvent`.
- `development-task-tracker.md` records command output, source feature link, PR/evidence links, and any blocked downstream consumer.

#### Negative Scenarios

- Unauthorized, cross-tenant, or wrong-purpose requests to `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/metadata-lineage-glossary-and-data-quality` return `403` and write a denial audit row instead of exposing `Metadata Lineage Glossary And Data Quality` data.
- Missing source authority, stale dependency state, invalid lifecycle transition, or failed policy decision keeps `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality` in blocked/exception state with owner and due date.
- Downstream outage or consumer rejection queues retry/replay for `MetadataLineageGlossaryAndDataQualityStateChangedEvent` and prevents silent completion.

#### Edge Cases

- Bulk or project-scale updates to `Metadata Lineage Glossary And Data Quality` use preview, partial-failure reporting, idempotency keys, rollback/repair notes, and async export where needed.
- Historical correction preserves previous `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality` values, audit reason, source timestamp, actor, and downstream recalculation/replay instructions.
- Multi-tenant, market, residency, localization, and high-volume queue cases include pagination, back-pressure, circuit breaker, and replay controls.

#### Test Expectations

- `mvn test` covers `MetadataLineageGlossaryAndDataQualityService`, validation, authorization, idempotency, and lifecycle transition rules.
- OpenAPI contract tests call `POST/GET/PATCH /api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/metadata-lineage-glossary-and-data-quality` and verify `$.state`, `$.id`, error payloads, and pagination/filter behavior.
- Flyway migration tests verify `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality` columns and indexes; event replay tests validate `contracts/events/MetadataLineageGlossaryAndDataQualityStateChangedEvent.json` and `data_reporting_intelligence.event_outbox` ordering.

### DT-06-data-reporting-intelligence-P03-T004: Build Metadata Lineage Glossary And Data Quality workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P03 - Master Data and Reference Data Governance |
| Priority | P1 |
| Source evidence | [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../data-reporting-intelligence.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Metadata Lineage Glossary And Data Quality |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/metadata-lineage-glossary-and-data-quality/`, `tests/e2e/metadata-lineage-glossary-and-data-quality.spec.ts`, Grafana panel `metadata-lineage-glossary-and-data-quality`, and `docs/operations-runbook.md#metadata-lineage-glossary-and-data-quality` |
| Dependencies | DT-06-data-reporting-intelligence-P03-T003 |
| Outputs | Angular workbench, queue/detail/timeline/evidence panels, role-aware guards, accessibility states, E2E tests, dashboard JSON, alert rules, runbook section |
| Missing evidence | No |

#### Implementation Notes

- Create `frontend/src/app/pages/metadata-lineage-glossary-and-data-quality/` with search/intake, detail, lifecycle timeline, exception queue, evidence drawer, dependency freshness panel, and allowed-next-action controls for personas CDO / data governance owner, Data product owner, Reporting analyst.
- Wire route guards, tenant/brand/market context, masking, no-permission states, keyboard navigation, PrimeNG table/form patterns, and saved filters using `ts-shared-ui-design-system`.
- Add dashboard metrics and runbook steps for workflows Metadata harvesting, Glossary approval, Quality rule execution, Stewardship remediation, event replay backlog, queue aging, policy denials, consumer lag, and completion quality.

#### Acceptance Criteria

1. Given an authorized persona opens `/app/data-reporting-intelligence/metadata-lineage-glossary-and-data-quality`, when records exist, then the workbench returns `$.uiState='ready'` and renders `Metadata Lineage Glossary And Data Quality` rows with lifecycle state, owner, freshness, SLA/OLA timer, and action menu.
2. Given the persona lacks permission, when the same route loads, then the UI shows a no-permission state and the backend returns `403` with `$.error.code='access-denied'`.
3. Given replay backlog or queue aging exceeds threshold, when Grafana dashboard `metadata-lineage-glossary-and-data-quality` refreshes, then it shows the metric and links to `docs/operations-runbook.md#metadata-lineage-glossary-and-data-quality`.

#### Definition Of Done

- `frontend/src/app/pages/metadata-lineage-glossary-and-data-quality/` includes route, component, service, state, fixtures, empty/loading/error/no-permission states, and accessibility labels.
- `tests/e2e/metadata-lineage-glossary-and-data-quality.spec.ts`, accessibility checks, security tests, dashboard checks, and runbook review pass and are linked from the tracker.
- `development-task-tracker.md` captures screenshots, command output, PR links, dashboard/runbook links, and unresolved blockers.

#### Negative Scenarios

- Do not render `Metadata Lineage Glossary And Data Quality` details across tenant/residency boundaries; masked values stay masked in table, detail, export, timeline, and dashboard paths.
- Do not close UI actions when backend validation, event publication, reconciliation, or required evidence is incomplete.
- Do not hide downstream outage, stale source data, policy denial, or manual override behind a generic success toast.

#### Edge Cases

- Mobile or constrained layouts for `Metadata Lineage Glossary And Data Quality` collapse tables into accessible cards without losing lifecycle, owner, SLA/OLA, or evidence fields.
- Bulk/replay actions require preview, explicit confirmation, partial-failure details, rollback/repair notes, and operator evidence.
- High-volume dashboard and queue views use pagination, saved filters, async export, trace IDs, and back-pressure indicators.

#### Test Expectations

- `npm run lint`, `npm test`, and `tests/e2e/metadata-lineage-glossary-and-data-quality.spec.ts` validate route, forms, guards, workbench states, and API integration.
- Accessibility tests cover keyboard navigation, focus order, screen-reader labels, color contrast, density, and responsive layout.
- Operational-readiness tests validate Grafana dashboard JSON, alert rules, event replay panel, runbook links, and release evidence.

### DT-06-data-reporting-intelligence-P03-T005: Prove Master Data and Reference Data Governance release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P03 - Master Data and Reference Data Governance |
| Priority | P1 |
| Source evidence | [Master Data And Reference Data](../features/master-data-and-reference-data.md), [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../data-reporting-intelligence.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Master Data and Reference Data Governance |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/master-data-and-reference-data-governance.spec.ts`, `docs/release-notes/master-data-and-reference-data-governance.md`, Grafana dashboard `master-data-and-reference-data-governance`, and replay fixtures |
| Dependencies | DT-06-data-reporting-intelligence-P03-T002, DT-06-data-reporting-intelligence-P03-T004 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `master-data-and-reference-data-governance` covering Master Data And Reference Data, Metadata Lineage Glossary And Data Quality, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `data_reporting_intelligence.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/master-data-and-reference-data-governance.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P03-master-data-and-reference-data-governance.md` are complete, when `tests/release/master-data-and-reference-data-governance.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `master-data-and-reference-data-governance`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/master-data-and-reference-data-governance.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/master-data-and-reference-data-governance.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `master-data-and-reference-data-governance` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/master-data-and-reference-data-governance.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
