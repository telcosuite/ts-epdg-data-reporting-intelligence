# Data Reporting And Intelligence P04 - Metadata, Lineage, Glossary, and Data Quality Development Tasks

Suite: Enterprise Platform, Data, And Governance

App: Data Reporting And Intelligence

App slug: `data-reporting-intelligence`

Implementation repository: `ts-epdg-data-reporting-intelligence`

Phase: P04 - Metadata, Lineage, Glossary, and Data Quality

Phase file: `P04-metadata-lineage-glossary-and-data-quality.md`

Phase rationale: Build the Metadata Lineage Glossary And Data Quality capability cluster for Data Reporting And Intelligence, carrying source workflows, APIs, events, tables, controls, and tests from the feature files into implementable work.

Phase exit gate: Data Reporting And Intelligence can execute the Metadata Lineage Glossary And Data Quality workflows through UI, API, `data_reporting_intelligence` persistence, outbox events, audit evidence, and release tests.

Out of scope for this phase: Runtime bootstrap is in P01; unrelated feature clusters and post-launch operations remain in their own phases.

Source tracker: [development-task-tracker.md](development-task-tracker.md)

Repository strategy: [TelcoSuite Repository Strategy](../../../../repository-strategy.md)

## Phase Coverage

- [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md)

## Phase Tasks

### DT-06-data-reporting-intelligence-P04-T001: Build Metadata Lineage Glossary And Data Quality API, data model, workflow, and event spine

| Field | Value |
| --- | --- |
| Phase | P04 - Metadata, Lineage, Glossary, and Data Quality |
| Priority | P0 |
| Source evidence | [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../data-reporting-intelligence.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Metadata Lineage Glossary And Data Quality |
| Build area | API/Data/Event/Workflow/Security/Test |
| Target artifact | `backend/src/main/java/com/telcosuite/enterpriseplatformdatagovernance/datareportingintelligence/MetadataLineageGlossaryAndDataQualityController.java`, `data_reporting_intelligence.metadata_lineage_glossary_and_data_quality`, `contracts/events/MetadataLineageGlossaryAndDataQualityStateChangedEvent.json`, and `/api/06-enterprise-platform-data-governance/data-reporting-intelligence/v1/metadata-lineage-glossary-and-data-quality` |
| Dependencies | DT-06-data-reporting-intelligence-P01-T013 |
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

### DT-06-data-reporting-intelligence-P04-T002: Build Metadata Lineage Glossary And Data Quality workbench, controls, observability, and release tests

| Field | Value |
| --- | --- |
| Phase | P04 - Metadata, Lineage, Glossary, and Data Quality |
| Priority | P1 |
| Source evidence | [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../data-reporting-intelligence.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Metadata Lineage Glossary And Data Quality |
| Build area | UI/Security/Ops/Test |
| Target artifact | `frontend/src/app/pages/metadata-lineage-glossary-and-data-quality/`, `tests/e2e/metadata-lineage-glossary-and-data-quality.spec.ts`, Grafana panel `metadata-lineage-glossary-and-data-quality`, and `docs/operations-runbook.md#metadata-lineage-glossary-and-data-quality` |
| Dependencies | DT-06-data-reporting-intelligence-P04-T001 |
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

### DT-06-data-reporting-intelligence-P04-T003: Prove Metadata, Lineage, Glossary, and Data Quality release gate, replay, and handoff evidence

| Field | Value |
| --- | --- |
| Phase | P04 - Metadata, Lineage, Glossary, and Data Quality |
| Priority | P1 |
| Source evidence | [Metadata Lineage Glossary And Data Quality](../features/metadata-lineage-glossary-and-data-quality.md), [Implementation usage](../implementation-file-usage.md), [App README](../README.md), [App overview](../../data-reporting-intelligence.md), [Modules and features](../modules-and-features.md), [Personas and journeys](../personas-and-user-journeys.md), [Suite tech/UI guidance](../../tech-and-ui-guidance.md), [Suite data model](../../data-model.md), [Suite implementation guide](../../implementation-file-usage-guide.md), [Repository strategy](../../../../repository-strategy.md) |
| Feature or module | Metadata, Lineage, Glossary, and Data Quality |
| Build area | Test/Ops/Release/Event |
| Target artifact | `tests/release/metadata-lineage-glossary-and-data-quality.spec.ts`, `docs/release-notes/metadata-lineage-glossary-and-data-quality.md`, Grafana dashboard `metadata-lineage-glossary-and-data-quality`, and replay fixtures |
| Dependencies | DT-06-data-reporting-intelligence-P04-T002 |
| Outputs | Release-gate test, replay/reconciliation evidence, accessibility/security/performance reports, dashboard/runbook links, support handoff notes |
| Missing evidence | No |

#### Implementation Notes

- Create a release-gate checklist for `metadata-lineage-glossary-and-data-quality` covering Metadata Lineage Glossary And Data Quality, with happy path, assisted path, negative path, edge cases, event replay, data reconciliation, security, accessibility, performance, and support evidence.
- Record producer and consumer acknowledgements for phase events, reconcile `data_reporting_intelligence.event_outbox`, and link replay fixtures and correlation IDs.
- Update `docs/operations-runbook.md`, `docs/release-notes/metadata-lineage-glossary-and-data-quality.md`, and `development-task-tracker.md` with release evidence and unresolved blockers.

#### Acceptance Criteria

1. Given all tasks in `P04-metadata-lineage-glossary-and-data-quality.md` are complete, when `tests/release/metadata-lineage-glossary-and-data-quality.spec.ts` runs, then it returns exit code `0` and links evidence for UI, API, data, event, security, ops, and test gates.
2. Given a consumer rejects an event from `metadata-lineage-glossary-and-data-quality`, when replay is triggered, then the replay fixture preserves `$.correlationId`, `$.eventId`, and consumer acknowledgement state.
3. Given release notes are generated, when support reviews `docs/release-notes/metadata-lineage-glossary-and-data-quality.md`, then open blockers, rollback steps, runbook links, and ownership contacts are present.

#### Definition Of Done

- `tests/release/metadata-lineage-glossary-and-data-quality.spec.ts`, replay fixtures, dashboard/runbook links, and release notes are committed.
- Accessibility, security, contract, migration, event replay, performance, and operational-readiness evidence is linked from the tracker.
- Open blockers have owner, due date, target increment, and rollback or removal criteria.

#### Negative Scenarios

- Do not mark the phase Done if event replay, reconciliation, accessibility, security, or downstream acknowledgement evidence is missing.
- Do not release `metadata-lineage-glossary-and-data-quality` with unresolved cross-app writes, direct schema coupling, or stale source authority assumptions.
- Do not suppress failed release gates; record failures with owner, due date, and target increment.

#### Edge Cases

- Coordinated release gates may require downstream app windows; record scheduling, owner, and fallback route in release notes.
- Historical backfill, replay, bulk update, or migration repair runs must include preview, partial failure report, and rollback evidence.
- High-volume launch periods require dashboard thresholds, alert owners, queue back-pressure, and support escalation paths.

#### Test Expectations

- `tests/release/metadata-lineage-glossary-and-data-quality.spec.ts`, `mvn test`, OpenAPI/event replay tests, Flyway checks, Playwright/Cypress E2E, accessibility, security, and k6/performance gates pass.
- `docker compose config`, clean-checkout smoke, `helm lint`, Kubernetes dry-run, dashboard JSON validation, and runbook link checks pass.
- Tracker evidence links command output, PRs, screenshots, replay payloads, dashboards, release notes, and support handoff notes.
