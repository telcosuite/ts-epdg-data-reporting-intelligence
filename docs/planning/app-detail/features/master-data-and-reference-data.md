| Field | Value |
| --- | --- |
| Feature ID | F-data-reporting-intelligence-001 |
| App | Data Reporting Intelligence |
| App slug | `data-reporting-intelligence` |
| Module | Data, Reporting, And Intelligence |
| Source slice | [modules-and-features.md](../modules-and-features.md) |
| Last refined | 2026-06-15 |
| Refiner verdict | Build-ready |

# Master Data And Reference Data Feature Specification


Reviewed: 2026-06-07

Suite: Enterprise Platform, Data, And Governance

App: [Data, Reporting, And Intelligence](../README.md)

Source module detail: [Modules And Features](../modules-and-features.md)

Feature area slug: `master-data-and-reference-data`

## Feature Intent

Govern telecom reference code sets, geography mappings, technology taxonomies, product and service families, resource types, status and reason codes, channel mappings, organization mappings, approvals, versioning, and quality controls.

This feature applies the Suite 06 lens of govern-to-comply and observe-to-improve through governed data products, lineage, quality, KPI evidence, reporting packs, and AI governance.

## Domain Objects And Decision Rights

| Object or control | Governed lifecycle responsibility |
| --- | --- |
| reference data set | Create, version, validate, approve, operate, evidence, retire, and reconcile the reference data set within the Data, Reporting, And Intelligence boundary. |
| code set | Create, version, validate, approve, operate, evidence, retire, and reconcile the code set within the Data, Reporting, And Intelligence boundary. |
| mapping table | Create, version, validate, approve, operate, evidence, retire, and reconcile the mapping table within the Data, Reporting, And Intelligence boundary. |
| taxonomy version | Create, version, validate, approve, operate, evidence, retire, and reconcile the taxonomy version within the Data, Reporting, And Intelligence boundary. |
| stewardship request | Create, version, validate, approve, operate, evidence, retire, and reconcile the stewardship request within the Data, Reporting, And Intelligence boundary. |
| approval record | Create, version, validate, approve, operate, evidence, retire, and reconcile the approval record within the Data, Reporting, And Intelligence boundary. |
| consumer dependency | Create, version, validate, approve, operate, evidence, retire, and reconcile the consumer dependency within the Data, Reporting, And Intelligence boundary. |

| Decision right | Accountable control |
| --- | --- |
| new code approval | Assigned owner approves, rejects, expires, or escalates new code approval with reason, evidence, SoD check, and audit trail. |
| retirement approval | Assigned owner approves, rejects, expires, or escalates retirement approval with reason, evidence, SoD check, and audit trail. |
| consumer migration | Assigned owner approves, rejects, expires, or escalates consumer migration with reason, evidence, SoD check, and audit trail. |
| survivorship rule selection | Assigned owner approves, rejects, expires, or escalates survivorship rule selection with reason, evidence, SoD check, and audit trail. |
| exception expiry | Assigned owner approves, rejects, expires, or escalates exception expiry with reason, evidence, SoD check, and audit trail. |

## Personas, Jobs, And Outcomes

| Persona | Job to be done | Outcome |
| --- | --- | --- |
| CDO / data governance owner | sets data product policy, stewardship decision rights, data-quality thresholds, and escalation paths. | Uses reference data set lifecycle, new code approval evidence, and exception queues to complete the job without direct database access or shadow spreadsheets. |
| Data product owner | publishes certified data products, contracts, schema versions, SLAs, and consumer obligations. | Uses reference data set lifecycle, new code approval evidence, and exception queues to complete the job without direct database access or shadow spreadsheets. |
| Reporting analyst | builds KPI dashboards and reports from certified models without creating shadow operational masters. | Uses reference data set lifecycle, new code approval evidence, and exception queues to complete the job without direct database access or shadow spreadsheets. |
| Regulatory reporting owner | assembles submission packs with lineage, retention, approval, and chain-of-custody evidence. | Uses reference data set lifecycle, new code approval evidence, and exception queues to complete the job without direct database access or shadow spreadsheets. |
| AI governance owner | approves model use, drift thresholds, explainability evidence, and AI evidence snapshots. | Uses reference data set lifecycle, new code approval evidence, and exception queues to complete the job without direct database access or shadow spreadsheets. |
| Data steward | resolves glossary, reference-data, MDM, lineage, and quality exceptions with domain owners. | Uses reference data set lifecycle, new code approval evidence, and exception queues to complete the job without direct database access or shadow spreadsheets. |
| Operations manager | uses KPI, quality, reconciliation, and bottleneck evidence to improve telecom journeys. | Uses reference data set lifecycle, new code approval evidence, and exception queues to complete the job without direct database access or shadow spreadsheets. |

## Core Workflows

| Workflow | Trigger | Validation and decision | Orchestration and handoff | Exception path | Completion evidence |
| --- | --- | --- | --- | --- | --- |
| Code-set change request | code-set change request is requested by UI, API, event, schedule, release gate, or control owner. | Validate owner, lifecycle state, tenant/geography boundary, source authority, new code approval, and required evidence. | Orchestrate reference data set state, publish status events, and hand off tasks to the owning BSS, OSS, platform, security, data, test, or workflow app. | Route missing dependency, failed policy, stale version, or downstream outage to an accountable queue with retry, rollback, compensation, or approval path. | Close only when reference data set state, audit trail, evidence links, metrics, and downstream acknowledgements are complete. |
| Domain owner approval | domain owner approval is requested by UI, API, event, schedule, release gate, or control owner. | Validate owner, lifecycle state, tenant/geography boundary, source authority, new code approval, and required evidence. | Orchestrate reference data set state, publish status events, and hand off tasks to the owning BSS, OSS, platform, security, data, test, or workflow app. | Route missing dependency, failed policy, stale version, or downstream outage to an accountable queue with retry, rollback, compensation, or approval path. | Close only when reference data set state, audit trail, evidence links, metrics, and downstream acknowledgements are complete. |
| Consumer impact review | consumer impact review is requested by UI, API, event, schedule, release gate, or control owner. | Validate owner, lifecycle state, tenant/geography boundary, source authority, new code approval, and required evidence. | Orchestrate reference data set state, publish status events, and hand off tasks to the owning BSS, OSS, platform, security, data, test, or workflow app. | Route missing dependency, failed policy, stale version, or downstream outage to an accountable queue with retry, rollback, compensation, or approval path. | Close only when reference data set state, audit trail, evidence links, metrics, and downstream acknowledgements are complete. |
| Reference-data publication | reference-data publication is requested by UI, API, event, schedule, release gate, or control owner. | Validate owner, lifecycle state, tenant/geography boundary, source authority, new code approval, and required evidence. | Orchestrate reference data set state, publish status events, and hand off tasks to the owning BSS, OSS, platform, security, data, test, or workflow app. | Route missing dependency, failed policy, stale version, or downstream outage to an accountable queue with retry, rollback, compensation, or approval path. | Close only when reference data set state, audit trail, evidence links, metrics, and downstream acknowledgements are complete. |

## Edge Cases

- Retired reason code is still used by a billing adjustment integration: keep source authority, policy decision, exception owner, and downstream handoff visible to the accountable persona.
- Two countries use the same status label with different regulatory meaning: keep source authority, policy decision, exception owner, and downstream handoff visible to the accountable persona.
- Legacy crm sends a channel code that is unmapped for a partner journey: keep source authority, policy decision, exception owner, and downstream handoff visible to the accountable persona.

## Acceptance Criteria

1. **AC-master-data-and-reference-data-01:** Given an authorized persona creates or changes a reference data set, when the request is submitted, then Master Data And Reference Data validates mandatory data, owner, lifecycle state, tenant/geography boundary, policy, source authority, and dependency references before accepting the work.
2. **AC-master-data-and-reference-data-02:** Given a reference data set depends on source records mastered by another app, when the dependency is evaluated, then Master Data And Reference Data records the master app, source identifier, correlation ID, freshness timestamp, and confidence level rather than copying mutable source data.
3. **AC-master-data-and-reference-data-03:** Given new code approval is required, when the persona approves, rejects, or escalates the decision, then Master Data And Reference Data captures approver, reason code, effective date, expiry, before/after state, and evidence links.
4. **AC-master-data-and-reference-data-04:** Given code-set change request changes state, when downstream consumers must react, then Master Data And Reference Data publishes a versioned event with changed fields, idempotency key, actor, source channel, tenant, and correlation ID.
5. **AC-master-data-and-reference-data-05:** Given validation fails for code set, when the failure is correctable, then Master Data And Reference Data opens an exception task with severity, owner, due date, blocked dependency, retry path, and compensating control where needed.
6. **AC-master-data-and-reference-data-06:** Given an operator searches mapping table, when the record is opened, then Master Data And Reference Data shows lifecycle state, related entities, lineage or trace, policy decisions, comments, approvals, evidence, SLA/OLA timers, and allowed next actions.
7. **AC-master-data-and-reference-data-07:** Given closure is requested, when any downstream handoff, reconciliation, evidence snapshot, or audit requirement is incomplete, then Master Data And Reference Data blocks closure or records an approved exception with expiry and accountable owner.
8. **AC-master-data-and-reference-data-08:** Given reporting, audit, or release evidence is requested, when the report is generated, then Master Data And Reference Data exposes metrics for volume, aging, failures, policy overrides, automation rate, data quality or conformance, and completion quality without direct database access.

## Negative Scenarios

| Scenario | Expected behavior |
| --- | --- |
| Unauthorized actor attempts to view or mutate reference data set | deny access, mask sensitive context, and record the policy decision. |
| Cross-tenant or cross-residency request references reference data set | block the transaction unless an approved exception and transfer control exist. |
| Duplicate, stale, late, or out-of-order event changes reference data set | apply idempotency, source priority, version checks, and replay controls. |
| Downstream BSS, OSS, security, data, test, workflow, or partner endpoint is unavailable | fail fast for synchronous gates or queue controlled retry for asynchronous work. |
| Manual override is requested for reference data set | require reason, approval, expiry, evidence, SoD check, and post-action review. |
| Retention, legal hold, consent, export control, or privacy policy conflicts with reference data set | stop deletion, export, masking, or disclosure until the legal or privacy decision is recorded. |
| Bulk or project-scale update touches many reference data set records | provide validation preview, partial failure report, rollback strategy, and operator approval before commit. |
| High-volume operational period stresses reference data set processing | preserve critical transactions with back-pressure, pagination, async export, queue aging alerts, and runbook escalation. |

## Suite Gap Review Closure Addendum

Source review: [06 Enterprise Platform Data Governance Gap Review](../../../../suite-gap-reviews/06-enterprise-platform-data-governance-gap-review.md)

This addendum applies the suite gap-review findings tied to this feature file. It supplements the baseline feature specification and should be carried into epic, story, API, event, data, and test refinement.

### Review Backlog Items Addressed

| Severity | Gap-review item | Closure expectation |
| --- | --- | --- |
| Medium | MDM survivorship dispute and reconciliation workflow. | Add concrete happy path, negative path, edge-case, API/event/data control, reporting, and test evidence for this feature area. |

### Acceptance Criteria Additions

1. Given a data product is certified, when freshness, schema, lineage, quality, privacy, or consumer contract SLO is breached, then affected consumers are notified and an incident or exception is opened with owner and ETA.
2. Given a regulatory report is submitted, when evidence is requested later, then the app reproduces the exact snapshot, lineage, approvals, source versions, and submission package.
3. Given an AI insight recommends operational action, when the action is accepted or rejected, then outcome, human decision, policy reason, and post-action metric are captured.

### Negative Scenario Additions

1. Schema changes break a downstream revenue assurance dashboard; block promotion or notify consumers with migration plan.
2. AI model drifts after network migration; suspend automated recommendations and require governance review.
3. Regulatory report uses data from the wrong market; block submission and preserve failed validation evidence.

### API, Event, Data, And Reporting Updates

- Add or refine command/query APIs so the owning app remains the system of record and consumers do not bypass app APIs.
- Add lifecycle events for the reviewed gap, including created, validated, blocked, approved, completed, failed, corrected, replayed, and reconciliation-failed variants where applicable.
- Capture idempotency keys, correlation IDs, source freshness, lineage, confidence, policy version, owner, SLA/OLA timers, and audit evidence.
- Add dashboards or operational reports for aging, failure reason, confidence/quality, consumer impact, exception backlog, and closure proof.
- Extend the test approach with happy-path, negative, edge-case, contract, event replay, data reconciliation, security, accessibility, and operational-readiness tests for the listed review items.

## API, Event, And Data Requirements

- References TMF632 Party, TMF629 Customer, TMF620 Product Catalog, TMF633 Service Catalog, TMF634 Resource Catalog, TMF673 Geographic Address, TMF674 Geographic Site, TMF675 Geographic Location, TMF637 Product Inventory, TMF638 Service Inventory, and TMF639 Resource Inventory where source entities are mastered by other apps.
- ReferenceDataSet, CodeSet, MappingVersion, StewardshipCase, and ConsumerImpact extension APIs are required for governed reference data lifecycle.
- Command APIs must cover create, update, lifecycle transition, assign, approve, reject, cancel, retry, correct, export, and close where the feature lifecycle uses those actions.
- Query APIs must cover search, detail, timeline, related entities, work queues, metrics, audit retrieval, evidence retrieval, and dependency status.
- Events must cover created, updated, stateChanged, exceptionRaised, exceptionResolved, approved, rejected, cancelled, completed, corrected, and evidenceCaptured states where relevant.
- Every API and event must include tenant, geography or residency context where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, and version.

## Integrations And Handoffs

- BSS and OSS source APIs/events: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- data catalog and lakehouse: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- MDM platform: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- data quality engine: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- BI/dashboard tools: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- AI/model registry: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- GRC and regulatory portals: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- workflow engine: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- event mesh: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.
- SIEM audit feeds: consume or publish only through governed APIs, events, adapters, projections, certified data products, or workflow tasks; direct database coupling remains out of scope.

## Security, Privacy, Compliance, And Controls

- Enforce least privilege, separation of duties, tenant isolation, data minimization, purpose limitation, retention, legal hold, export control, and immutable audit for every material action.
- Mask or tokenize PII, customer, partner, security, revenue, credential, and network-sensitive data unless the persona has explicit policy permission and purpose.
- Preserve chain of custody for approvals, exceptions, regulatory evidence, AI/model evidence, privileged operations, and support access where the feature touches those controls.
- Reuse KYC, fraud, customer, billing, usage, inventory, or security evidence only through governed references, not copied operational master records.

## Test Approach

Test this feature with unit, API contract, event replay and idempotency, workflow, data reconciliation, security and permission, accessibility and localization, E2E journey, operational-readiness, and regression tests. Include the suite gap-review closure addendum scenarios as mandatory test cases when present.

## Non-Functional Requirements

- lineage completeness >= 99 percent for certified outputs.
- data-quality scorecards refreshed within agreed report windows.
- tenant and data-residency isolation on every dataset and export.
- immutable evidence snapshots for regulatory and AI approvals.
- back-pressure and replay for CDC/event pipelines.
- Audit records, evidence snapshots, and lifecycle state changes must be tamper-evident and queryable by authorized audit and operations personas.
- Bulk, replay, export, and backfill operations must provide preview, throttling, partial failure reporting, rollback or repair strategy, and operator evidence.

## Observability And Operations

- Dashboards must show reference data set volume, state distribution, queue aging, failures, retries, manual overrides, policy rejections, downstream latency, and completion quality.
- Alerts must trigger for stuck reference data set workflows, integration outages, event publication failures, evidence gaps, unusual access patterns, SLA/OLA breach risk, and reconciliation mismatches.
- Logs and traces must include tenant, channel, actor, feature slug, lifecycle state, policy decision, source system, external reference, idempotency key, and correlation ID.
- Runbooks must define retry, replay, rollback, compensation, emergency break-glass, customer/partner communication, and escalation owner where those actions apply.

## Test And Certification Approach

- Unit and policy tests cover field validation, lifecycle transitions, role permissions, SoD, duplicate detection, and decision outcomes.
- API and event contract tests verify schemas, error models, idempotency, pagination, filtering, version compatibility, and TMF-aligned payloads where TMF APIs apply.
- Workflow tests cover happy path, approval, rejection, exception, cancellation, retry, rollback, compensation, timeout, and closure evidence.
- Security and privacy tests cover tenant isolation, masking, export controls, retention/legal hold, malicious payloads, unauthorized access, and audit immutability.
- Performance and resilience tests cover realistic telecom volumes, batch or event replay, queue back-pressure, downstream outage, and recovery runbooks.

## Out Of Scope And Boundaries

- Data, Reporting, And Intelligence does not become the master of operational entities assigned to BSS, OSS, digital, partner, security, test, workflow, or external enterprise systems in the data mastery document.
- Direct writes to another app database, undocumented extension APIs, spreadsheet control, hidden manual reconciliation, and vendor-specific assumptions are out of scope.
- External systems such as ERP, HR, legal matter management, SIEM/SOAR, GRC, payment gateways, tax engines, network controllers, and clearinghouses remain integration boundaries unless a future product decision brings them in scope.

## Feature Detail Review Implementation Alignment (2026-06-14)

Source: [App Feature Detail Review Alignment](README.md#feature-detail-review-alignment-2026-06-14) and [Suite Feature Detail Review](../../feature-detail-review.md).

Apply this app review scope to this feature: certified data product SLAs, consumer-impact incidents, immutable regulatory snapshots, AI outcome monitoring, MDM survivorship disputes, and reconciliation workflows.

Implementation updates required for this feature:

- Re-check the core workflows and add or adjust happy paths, approval paths, exception queues, rollback or compensation behavior, and handoffs so the review scope is directly represented in build stories.
- Add or refine UI workbench expectations, including operator queues, evidence panels, policy decision traces, preview/simulation views, and status dashboards where this feature owns the behavior.
- Add or refine command APIs, query APIs, events, app-owned data fields, DDL gap notes, and integration handoffs needed to support the review scope without crossing app data ownership boundaries.
- Add acceptance criteria for source authority, tenant and residency controls, lifecycle state, approval evidence, idempotency, correlation IDs, SLA/OLA timers, and downstream acknowledgement where applicable.
- Add negative scenarios for stale data, duplicate events, policy denial, missing evidence, downstream outage, unauthorized access, bulk/replay risk, and manual override misuse.
- Extend tests to include happy path, negative path, edge case, API contract, event replay, data reconciliation, security, accessibility, observability, runbook, and release-gate evidence for the review scope.

## Build-Ready Refinement (2026-06-14)

This refinement converts the feature review material for Master Data And Reference Data into delivery slices that can become epics, stories, API contracts, migrations, and test cases. Treat Data, Reporting, And Intelligence as the owning application for this feature within Suite Enterprise Platform, Data, And Governance and schema `data_reporting_intelligence`.

| Workstream | Build-ready delivery guidance |
| --- | --- |
| UX and workflow | Build the Master Data And Reference Data workbench for CDO / data governance owner, Data product owner, Reporting analyst, Regulatory reporting owner, AI governance owner, Data steward. Include search or intake, guided validation, detail view, lifecycle timeline, decision panel, evidence drawer, exception queue, bulk or replay controls where relevant, saved filters, SLA/OLA aging, empty/error states, and role-aware masking. The UI must expose approve, reject, promote, correct, operate, retire, and reconcile reference data set and block closure when required evidence, approval, reconciliation, or downstream acknowledgement is missing. |
| API and events | Implement command and query APIs around master-data-and-reference-data using TMF632, TMF629, TMF620, TMF633, TMF634, TMF673, TMF674, TMF675. Command APIs must cover create, update, lifecycle transition, assign, approve, reject, cancel, retry, correct, export, and close where the feature lifecycle uses those actions. Query APIs must cover search, detail, timeline, related entities, work queues, metrics, audit retrieval, evidence retrieval, and dependency status. Events must cover created, updated, stateChanged, exceptionRaised, exceptionResolved, approved, rejected, cancelled, completed, corrected, and evidenceCaptured states where relevant. ReferenceDataSet, CodeSet, MappingVersion, StewardshipCase, and ConsumerImpact extension APIs are required for governed reference data lifecycle. Every command, query, and event must carry tenant/brand/market where applicable, actor, source channel, reason code, idempotency key, correlation ID, external reference, lifecycle state, and version metadata. |
| Data and controls | Persist reference data set, code set, mapping table inside `data_reporting_intelligence` with typed lifecycle, owner, status reason, timestamps, policy decision, source freshness, confidence, old/new value, evidence, and reconciliation fields. Data, Reporting, And Intelligence owns the app-local lifecycle and evidence records for Master Data And Reference Data; consumers must use APIs, events, projections, workflow tasks, or certified data products. Keep TMF payloads, extension characteristics, imported evidence, and low-stability metadata in JSONB while promoting operationally searched lifecycle fields to typed columns. |
| Integration and handoff | Exchange code set, mapping table, taxonomy version, stewardship request with BSS and OSS source APIs/events, data catalog and lakehouse, MDM platform, data quality engine, BI/dashboard tools only through APIs, events, workflow tasks, governed projections, adapters, evidence packages, or certified data products. Show source owner, freshness, confidence, dependency state, retry status, blocked consumer, and completion evidence so the app does not create shadow mastership or direct cross-schema coupling. |
| Security, privacy, and compliance | Enforce RBAC/ABAC, tenant and residency boundaries, least privilege, separation of duties, masking, purpose limitation, retention, legal hold, export control, manual override expiry, immutable audit, and evidence chain of custody for Master Data And Reference Data. Sensitive customer, revenue, partner, security, network, credential, or regulatory evidence must be masked unless the persona has explicit operational purpose. |
| Tests and operations | Create unit, API contract, event replay/idempotency, workflow, integration, migration, data reconciliation, security/privacy, accessibility/localization, performance, dashboard, alert, and runbook tests for Master Data And Reference Data. Cover happy path, assisted path, automated path, exception path, bulk/project path, stale or duplicate input, downstream outage, policy denial, manual override, and reconciliation mismatch. Use the existing review scope - certified data product SLAs, consumer-impact incidents, immutable regulatory snapshots, AI outcome monitoring, MDM survivorship disputes, and reconciliation workflows. - as mandatory backlog and test evidence. |

Implementation notes:

- Treat Data, Reporting, And Intelligence as the lifecycle owner for reference data set, code set, mapping table; referenced data such as code set, mapping table, taxonomy version, stewardship request must remain references, snapshots, projections, evidence packages, or consumer acknowledgements unless the source file explicitly gives this app mastership.
- Make TMF alignment visible in every story: use named TMF resources where they fit, document non-TMF extension APIs with OpenAPI, and keep extension payloads compatible with TMF-style identifiers, lifecycle state, related entities, pagination, errors, and event envelopes.
- Build UI and API behavior around decision evidence, not only CRUD: surface the permitted next actions, policy decision, state reason, owner, SLA/OLA timer, blocked dependency, retry or compensation path, and closure proof.
- Add development tasks for route/page/component work, command/query handlers, DTO validation, entity/repository/migration changes, outbox/event contracts, projection refresh, privacy/security checks, and operational dashboards.
- Definition-of-done evidence must show downstream consumers can use published state through APIs, events, projections, workflow tasks, or certified data products without direct database reads or manual spreadsheet reconciliation.

## Definition Of Done

- Product owner has accepted reference data set lifecycle behavior, personas, journeys, negative scenarios, and operational evidence.
- Architecture owner has confirmed ODA boundary, private app database ownership, TMF API use, extension API contract, event contract, and data mastership alignment.
- QA and certification owner has automated or documented happy path, exception, rollback, retry, security, privacy, API contract, event contract, and performance tests.
- Operations/SRE owner has dashboards, alerts, runbooks, error budgets, replay/retry procedures, and support handoff for reference data set.
- Data governance owner has lineage, data quality, retention, residency, glossary, or evidence controls needed by Data, Reporting, And Intelligence.
- Security, compliance, and legal owners have approved least privilege, SoD, audit immutability, privacy, lawful request, export, retention, and evidence chain requirements where applicable.


## Build-Ready Refinement (2026-06-15)

Header added at the top of this file. The 8 build-ready sections below synthesise content from the existing 19-section narrative and are the contract `tmf-dev-task-planner` reads. Source citations are inline.

## Persona & decision

- Not applicable — feature has no separate persona (single shared workflow).

## Lifecycle ownership

- This app owns the lifecycle state of the planning record listed in the source `## Telecom Objects And Decision Rights`. The state machine is recorded in the suite's `## Core Workflows` (Trigger, Validation, Orchestration, Exception, Completion). The app references — never masters — customer, product, order, billing, usage, sales, serviceability, inventory, resource, build, and ERP data.
- Source: [features/<this>.md §Telecom Objects And Decision Rights | anchor: lifecycle-owner] | [features/<this>.md §Core Workflows | anchor: lifecycle-states]

## TMF fit

- TMF API baseline for this app: TMF915, TMF696, TMF680, TMF667.
- Conforms to TMF-style id/href/relatedParty/event envelope; extension APIs declared explicitly when TMF does not cover the planning lifecycle.
- Source: [planning/suite-details/tmf-api-ddl-reviews/data-reporting-intelligence.md | anchor: tmf-fit]

## Data fit

- Owns schema `data_reporting_intelligence`; the V001 migration lists the owned tables: `curated_data_product`, `data_product_version`, `reference_data`, `code_set`, `kpi_definition`, `report_definition`, `lineage_record`, `data_quality_issue`, `ai_model_governance`, `event_outbox`.
- Source: [database/postgres/suites/ts_enterprise_platform_governance/V001__create_app_schemas_and_starter_tables.sql §schema | anchor: schema-list]

## Path coverage

- Happy path: Not applicable — no evidence of this path in `## Edge Cases` or `## Missing Use Cases And Scenarios`.
- Assisted path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Automated path: Not applicable — feature is persona-driven workflow; automated path is owned by integrations with the demand pipeline.
- Exception path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Bulk path: Not applicable — feature operates per-planning-record rather than at bulk scale; bulk import is owned by other planning features.
- Historical path: Not applicable — feature creates forward-looking planning records; historical correction is owned by `forecast-actualization-and-benefits-realization`.
- Multi-tenant path: Not applicable — no evidence of this path in `## Edge Cases` or `## Missing Use Cases And Scenarios`.
- Regulatory path: covered by the existing `## Core Workflows`, `## Edge Cases`, and `## Missing Use Cases And Scenarios` sections; evidence in the source `## Definition Of Done` list.
- Source: [features/<this>.md §Edge Cases | anchor: paths] | [features/<this>.md §Missing Use Cases And Scenarios | anchor: paths]

## UI implications

- Pages / workbenches (per the app's `Required app screens / workbenches` block in `dev-tasks/development-task-tracker.md`):
  - (No workbench list captured in the app tracker; reuse the app's primary workbench route under `/strategy-investment-capacity/<app>/`.)
- States (inline): empty, loading, error, no-permission, stale, masked, legal-hold.
- Accessibility, keyboard, density, and light/dark theme follow the suite `telcosuite-ui-design-system` plus `ts-shared-ui-design-system`.
- Source: [development-task-tracker.md §Required app screens/workbenches | anchor: screens] | [telcosuite-ui-design-system.md | anchor: ux-baseline]

## Acceptance & tests

- AC1 (AC-master-data-and-reference-data-01): Given an authorized persona creates or changes a reference data set, when the request is submitted, then Master Data And Reference Data validates mandatory data, owner, lifecycle state, tenant/geography boundary, policy, source authority, and dependency references before accepting the work.
- AC2 (AC-master-data-and-reference-data-02): Given a reference data set depends on source records mastered by another app, when the dependency is evaluated, then Master Data And Reference Data records the master app, source identifier, correlation ID, freshness timestamp, and confidence level rather than copying mutable source data.
- AC3 (AC-master-data-and-reference-data-03): Given new code approval is required, when the persona approves, rejects, or escalates the decision, then Master Data And Reference Data captures approver, reason code, effective date, expiry, before/after state, and evidence links.
- AC4 (AC-master-data-and-reference-data-04): Given code-set change request changes state, when downstream consumers must react, then Master Data And Reference Data publishes a versioned event with changed fields, idempotency key, actor, source channel, tenant, and correlation ID.
- AC5 (AC-master-data-and-reference-data-05): Given validation fails for code set, when the failure is correctable, then Master Data And Reference Data opens an exception task with severity, owner, due date, blocked dependency, retry path, and compensating control where needed.
- AC6 (AC-master-data-and-reference-data-06): Given an operator searches mapping table, when the record is opened, then Master Data And Reference Data shows lifecycle state, related entities, lineage or trace, policy decisions, comments, approvals, evidence, SLA/OLA timers, and allowed next actions.
- AC7 (AC-master-data-and-reference-data-07): Given closure is requested, when any downstream handoff, reconciliation, evidence snapshot, or audit requirement is incomplete, then Master Data And Reference Data blocks closure or records an approved exception with expiry and accountable owner.
- AC8 (AC-master-data-and-reference-data-08): Given reporting, audit, or release evidence is requested, when the report is generated, then Master Data And Reference Data exposes metrics for volume, aging, failures, policy overrides, automation rate, data quality or conformance, and completion quality without direct database access.
- Proved by: unit, contract, integration, E2E, accessibility, security, performance, event-replay, and migration tests, with the suite gap-review closure addendum scenarios as mandatory cases when present.
- Source: [features/<this>.md §Acceptance Criteria | anchor: ac-list]

## Dependencies & release gate

- Depends on: dev-tasks tracker `Required app screens/workbenches` block; the suite's P01 foundation tasks; cross-app TMF and event contracts listed under `## API, Event, And Data Requirements`.
- Out of scope:
  - Cross-app reconciliation
  - Detailed engineering design
  - Detailed build execution
- Release gate: MVP requires header table + 8 build-ready sections + ≥ 3 ACs; Beta requires at least one source-cited path-coverage bullet per path keyword; GA requires that the negative scenarios and edge cases above are covered by automated tests in `validate_dev_tasks.py`.
- Source: [development-task-tracker.md | anchor: release-gate]
