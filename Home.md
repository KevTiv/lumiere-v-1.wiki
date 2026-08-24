# Lumiere ERP — Wiki

Reference documentation for the Lumiere ERP project (SpacetimeDB + Next.js).
Mirrors `docs/` in the main repo (excluding `docs/plans/`, which stays as
in-repo planning history — see
[docs/plans](https://github.com/KevTiv/lumiere-v-1/tree/main/docs/plans)
on `main` for that).

## Getting started & operations

- [Lumiere architecture](ARCHITECTURE)
- [Security operations](SECURITY)
- [Lumiere environment configuration](ENVIRONMENT)
- [Production deployment](PRODUCTION_DEPLOY)
- [Docker development with OrbStack](DOCKER_DEVELOPMENT)
- [Pilot runbook](PILOT_RUNBOOK)
- [Import rollback](IMPORT_ROLLBACK)

## MVP scope & roadmap

- [Lumiere V1 Roadmap](V1_ROADMAP)
- [MVP workflow contract](MVP_WORKFLOW_CONTRACT)
- [MVP params cohesion audit](MVP_PARAMS_COHESION_AUDIT)
- [Reducer Coverage Matrix](reducer-coverage-matrix)
- [Fix Plan: `company_id IN (...)` SQL Pattern in `api-server/src/query_exec.rs`](company-id-in-sql-fix-plan)

## Module investigations

- [CRM Investigation — Account & Contact Lifecycle](CRM_LIFECYCLE_INVESTIGATION)
- [Sales & Order Management Investigation — Quote-to-Cash](SALES_ORDER_MANAGEMENT_INVESTIGATION)
- [Purchasing & Procurement Investigation — Procure-to-Pay](PURCHASING_PROCUREMENT_INVESTIGATION)
- [Inventory & Warehouse Management Investigation](INVENTORY_WAREHOUSE_MANAGEMENT_INVESTIGATION)
- [Accounting — NetSuite-quality gap ledger](ACCOUNTING_NETSUITE_GAP)
- [Subscriptions & Billing Investigation — Plans, Usage Rating, Recurring Invoices & Entitlements](SUBSCRIPTIONS_BILLING_INVESTIGATION)
- [HR & Payroll Investigation — Employee Lifecycle, Leave & Country-Pack Payroll](HR_PAYROLL_INVESTIGATION)
- [Expenses Investigation — Employee Spend, Approvals & Reimbursement](EXPENSES_INVESTIGATION)
- [Projects & Professional Services Automation — Investigation](PROJECTS_PSA_INVESTIGATION)
- [Proposals & Tenders — Investigation](PROPOSALS_TENDERS_INVESTIGATION)
- [Documents & Knowledge Management Investigation](DOCUMENTS_KNOWLEDGE_INVESTIGATION)
- [Workflow and approvals investigation](WORKFLOW_APPROVALS_INVESTIGATION)
- [Fleet & Field Assets — Investigation](FLEET_FIELD_ASSETS_INVESTIGATION)
- [Forms & Customization Platform — Investigation](FORMS_CUSTOMIZATION_PLATFORM_INVESTIGATION)
- [Multi-Entity Platform Inventory](MULTI_ENTITY_PLATFORM_INVENTORY)

## Data integrity audits

- [Integrity readiness (module e2e)](integrity_readiness)
- [ERP Relational Integrity & Mutation Provenance Audit](integrity_relational_audit)
- [Integrity adversarial re-inspection](integrity_adversarial_review)
- [Integrity remediation plan (post-adversarial)](integrity_remediation_plan)
- [CRM identity verification proof contract](Integrity-crm-identity-verification-contract)
- [CRM Relational-Integrity Inventory — Baseline](Integrity-crm-integrity-inventory-baseline)
- [Purchasing Relational-Integrity Inventory — Baseline](Integrity-purchasing-integrity-inventory-baseline)

## Guides

- [Dev Seed Data](Guides-dev-seed-data)
- [Form Configuration Developer Guide](Guides-form-configuration)
- [SpacetimeDB HTTP SQL limitations (Lumiere)](Guides-spacetimedb-http-sql-limitations)
- [Tenant scoping: organization vs company](Guides-tenant-scoping-organization-vs-company)

## API reference

- [Form Configuration API Documentation](Api-form-configuration)

