# Data, Reporting, And Intelligence TMF API To DDL Review

Reviewed: 2026-06-14

Status: Complete for baseline app implementation. Endpoint-specific contract tests and final story-level field promotion still happen during build.

## Scope

This review covers `data_reporting_intelligence` in suite database `ts_enterprise_platform_governance`. It uses the local TMF Open API reference set, the suite data model, the API-to-DDL traceability matrix, and the V001 starter DDL.

The review confirms that the app can move into implementation with a V002 typed DDL baseline while preserving full TMF payload compatibility through validated `tmf_payload`, typed common TMF columns, and normalized support tables.

## TMF API Baseline Selection

| TMF API | Local baseline spec | Resources/path roots reviewed | V001 table groups |
| --- | --- | --- | --- |
| TMF915 | `references/tmforum-open-apis/openapi-specs/TMF915_AIManagementSuite/TMF915_AI_Management_API_v4.0.0_swagger.json` | `aiContract`, `aiContractSpecification`, `aiContractViolation`, `aiModel`, `aiModelSpecification`, `alarm`, `monitor`, `rule`, `topic` | ai_model_governance |
| TMF696 | `references/tmforum-open-apis/openapi-specs/TMF696_RiskManagement/TMF696_Risk_Management_API_v4.0.0_swagger.json` | `partyRoleProductOfferingRiskAssessment`, `partyRoleRiskAssessment`, `productOfferingRiskAssessment`, `productOrderRiskAssessment`, `shoppingCartRiskAssessment` | rule_definition; decision_definition; credit_decision; risk_exposure; compliance_control |
| TMF680 | `references/tmforum-open-apis/openapi-specs/TMF680_Recommendation/TMF680_Recommendation_Management_API_v4.0.0_swagger.json` | `queryProductRecommendation` | journey_definition; journey_state; treatment_decision; recommendation_usage; ai_model_governance references |
| TMF667 | `references/tmforum-open-apis/openapi-specs/TMF667_Document/TMF667_Document_Management_API_v4.0.0_swagger.json` | `document`, `documentSpecification` | customer_document_metadata; control_evidence; audit_evidence_package |

## Current DDL Coverage

Current starter DDL is in `database/postgres/suites/ts_enterprise_platform_governance/V001__create_app_schemas_and_starter_tables.sql` under schema `data_reporting_intelligence`.

| Current table | TMF purpose | V002 decision |
| --- | --- | --- |
| `data_reporting_intelligence.curated_data_product` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.data_product_version` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.reference_data` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.code_set` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.kpi_definition` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.report_definition` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.lineage_record` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.data_quality_issue` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.ai_model_governance` | Starter table for Data, Reporting, And Intelligence; V002 promotes common TMF fields and keeps full validated payload support. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| `data_reporting_intelligence.event_outbox` | App outbox for domain and TMF notification events. | Keep and refine through `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |

## Resource To Table Decisions

| TMF API/resource | Master or anchor table | Path coverage | Promoted field candidates | Field handling strategy |
| --- | --- | --- | --- | --- |
| TMF915 `aiContract` | `data_reporting_intelligence.ai_model_governance` | `/aiContract`, `/aiContract/{id}` | `id`, `href`, `approvalDate`, `approved`, `description`, `name`, `state`, `version` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF915 `aiContractSpecification` | `data_reporting_intelligence.ai_model_governance` | `/aiContractSpecification`, `/aiContractSpecification/{id}` | `id`, `href`, `description`, `isBundle`, `lastUpdate`, `lifecycleStatus`, `name`, `version` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF915 `aiContractViolation` | `data_reporting_intelligence.ai_model_governance` | `/aiContractViolation`, `/aiContractViolation/{id}` | `id`, `href`, `actualValue`, `comment`, `consequence`, `operator`, `referenceValue`, `tolerance` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF915 `aiModel` | `data_reporting_intelligence.ai_model_governance` | `/aiModel`, `/aiModel/{id}` | `id`, `href`, `category`, `description`, `endDate`, `hasStarted`, `isBundle`, `isServiceEnabled` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF915 `aiModelSpecification` | `data_reporting_intelligence.ai_model_governance` | `/aiModelSpecification`, `/aiModelSpecification/{id}` | `id`, `href`, `deploymentRecord`, `description`, `inheritedModel`, `isBundle`, `lastUpdate`, `lifecycleStatus` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF915 `alarm` | `data_reporting_intelligence.ai_model_governance` | `/alarm`, `/alarm/{id}` | `id`, `href`, `ackState`, `ackSystemId`, `ackUserId`, `alarmChangedTime`, `alarmClearedTime`, `alarmDetails` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF915 `monitor` | `data_reporting_intelligence.ai_model_governance` | `/monitor`, `/monitor/{id}` | `id`, `href`, `sourceHref`, `state`, `request`, `response`, `@baseType`, `@schemaLocation` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF915 `rule` | `data_reporting_intelligence.ai_model_governance` | `/rule`, `/rule/{id}` | `id`, `href`, `conformanceComparatorLower`, `conformanceComparatorUpper`, `conformanceTargetLower`, `conformanceTargetUpper`, `gracePeriods`, `name` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF915 `topic` | `data_reporting_intelligence.ai_model_governance` | `/topic`, `/topic/{id}`, `/topic/{topicId}/event` | `id`, `href`, `contentQuery`, `headerQuery`, `name`, `@baseType`, `@schemaLocation`, `@type` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `partyRoleProductOfferingRiskAssessment` | `data_reporting_intelligence.curated_data_product` | `/partyRoleProductOfferingRiskAssessment`, `/partyRoleProductOfferingRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `partyRole`, `place`, `productOffering`, `riskAssessmentResult` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `partyRoleRiskAssessment` | `data_reporting_intelligence.curated_data_product` | `/partyRoleRiskAssessment`, `/partyRoleRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `place`, `riskAssessmentResult`, `@baseType`, `@schemaLocation` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `productOfferingRiskAssessment` | `data_reporting_intelligence.curated_data_product` | `/productOfferingRiskAssessment`, `/productOfferingRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `partyRole`, `place`, `productOffering`, `riskAssessmentResult` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `productOrderRiskAssessment` | `data_reporting_intelligence.curated_data_product` | `/productOrderRiskAssessment`, `/productOrderRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `place`, `productOrder`, `riskAssessmentResult`, `@baseType` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF696 `shoppingCartRiskAssessment` | `data_reporting_intelligence.curated_data_product` | `/shoppingCartRiskAssessment`, `/shoppingCartRiskAssessment/{id}` | `id`, `href`, `status`, `characteristic`, `place`, `riskAssessmentResult`, `shoppingCart`, `@baseType` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF680 `queryProductRecommendation` | `data_reporting_intelligence.curated_data_product` | `/queryProductRecommendation`, `/queryProductRecommendation/{id}` | `id`, `href`, `description`, `instantSyncRecommendation`, `name`, `recommendationType`, `category`, `channel` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF667 `document` | `data_reporting_intelligence.curated_data_product` | `/document`, `/document/{id}` | `id`, `href`, `creationDate`, `description`, `documentType`, `lastUpdate`, `name`, `version` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |
| TMF667 `documentSpecification` | `data_reporting_intelligence.curated_data_product` | `/documentSpecification`, `/documentSpecification/{id}` | `id`, `href`, `description`, `isBundle`, `lastUpdate`, `name`, `version`, `attachment` | Promote common TMF lifecycle/reference fields; store remaining validated resource fields in tmf_payload and characteristics tables. |

## V002 DDL Refinement

Migration: `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql`

The migration adds this implementation baseline for the app:

| Area | Decision |
| --- | --- |
| Common TMF fields | Add reusable typed columns such as `tmf_id`, `tmf_href`, `tmf_type`, `tmf_base_type`, `tmf_schema_location`, `tmf_referred_type`, `tmf_name`, `tmf_description`, `tmf_lifecycle_status`, `tmf_state`, dates, priority, and external ID to every V001 app table. |
| Full TMF compatibility | Keep the V001 `tmf_payload` column as the complete validated TMF resource snapshot for fields that are not yet promoted to typed columns. |
| Characteristics and references | Add normalized `tmf_characteristic`, `tmf_resource_reference`, `tmf_external_identifier`, `tmf_related_party`, `tmf_note`, `tmf_attachment`, and `tmf_relationship` support tables. |
| API/resource map | Add `tmf_api_resource_map` rows for the selected local TMF APIs and resource roots. |
| Event contracts | Add baseline event contract rows for create, update, state-change, and delete events per reviewed API resource. |
| Privacy and audit | Add table-level privacy, retention, legal-hold, residency, masking, and audit policy rows. |
| High-volume candidates | `data_reporting_intelligence.event_outbox` |

## Event Contract Baseline

Events are registered in `data_reporting_intelligence.event_contract` using `data_reporting_intelligence.event_outbox` as the publication basis. Consumers must be added when integrations are designed; no app should directly write another app schema.

## Privacy, Retention, And Audit Baseline

| Table | Data classification | Retention class | Audit level |
| --- | --- | --- | --- |
| `data_reporting_intelligence.curated_data_product` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.data_product_version` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.reference_data` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.code_set` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.kpi_definition` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.report_definition` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.lineage_record` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.data_quality_issue` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.ai_model_governance` | internal | domain_lifecycle | standard |
| `data_reporting_intelligence.event_outbox` | internal | operational_telemetry | standard |

## Build Gate Result

| Gate item | Result |
| --- | --- |
| API/resource review | Complete for baseline implementation |
| V002 typed DDL | Complete: `database/postgres/suites/ts_enterprise_platform_governance/V006__refine_data_reporting_intelligence_tmf_core.sql` |
| Event contract register | Baseline complete |
| Privacy/retention/audit classification | Baseline complete |
| Remaining implementation control | Validate exact endpoint operations and contract tests as Angular/Spring Boot features are built |
