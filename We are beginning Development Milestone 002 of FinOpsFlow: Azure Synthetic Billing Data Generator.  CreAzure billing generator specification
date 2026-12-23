We are beginning Development Milestone 002 of FinOpsFlow: Azure Synthetic Billing Data Generator.

Create a new documentation file:

`documentation/AZURE_BILLING_README.md`

Do not overwrite the main README.md, ARCHITECTURE.md, or any existing AWS documentation.

Use the following specification:

# FinOpsFlow – Azure Billing Generator

## 1. Project Overview
Develop a reproducible synthetic Azure billing data generator for Nexora Cloud, our fictional SaaS company.

The generator will simulate cloud expenditure and usage across Azure subscriptions, services, resources and business units.

## 2. Business Objectives
- Simulate Azure cloud expenditure.
- Generate realistic resource-level billing records.
- Support multi-cloud cost comparison.
- Prepare data for FOCUS normalization.
- Support unit economics and anomaly detection.

## 3. Azure Services

Simulate:
1. Azure Virtual Machines
2. Azure Blob Storage
3. Azure SQL Database
4. Azure Functions

Preserve Azure-specific terminology and billing characteristics.

## 4. Dataset Scope

- Billing period: January–December 2026.
- Three Azure subscriptions.
- Twenty configured resources.
- Four business units: Engineering, Analytics, Marketing and Operations.
- Three environments: Production, Development and Staging.
- Daily usage and billing records.
- Reporting currency: USD.

## 5. Required Data Fields

Include appropriate Azure-specific fields:

- BillingAccountId
- SubscriptionId
- ResourceId
- ResourceName
- ServiceName
- MeterCategory
- MeterName
- UsageStart
- UsageEnd
- BillingPeriod
- Quantity
- UnitOfMeasure
- UnitPrice
- PretaxCost
- Currency
- BusinessUnit
- Environment

Clearly distinguish simulated Azure source fields from internal synthetic metadata.

## 6. Synthetic Data Generation

- Use reproducible random seeds.
- Generate logically consistent usage and expenditure.
- Introduce documented synthetic anomalies.
- Keep anomaly ground-truth labels separate from model features.
- Ensure resource-day completeness.
- Avoid negative usage and invalid costs.

## 7. Data Quality and Testing

Implement:
- Missing-value validation.
- Duplicate resource-day detection.
- Resource metadata consistency.
- Service-specific usage-unit validation.
- Financial calculation checks.
- Anomaly label separation.
- CSV and Parquet round-trip verification.
- Automated unit tests.

## 8. Expected Deliverables

- Azure billing generator Python module.
- Synthetic CSV dataset.
- Synthetic Parquet dataset.
- Separate anomaly labels.
- Automated tests.
- Dataset documentation.

## 9. Integration Strategy

The Azure dataset will initially retain its provider-specific structure.

It will subsequently be mapped into a common FOCUS-compatible analytical schema alongside AWS billing records.

Do not claim FOCUS compliance at the generation stage.

## 10. Development Principles

- Modular implementation.
- Reproducible generation.
- Financial consistency.
- Transparent assumptions.
- Independent validation.
- Version-controlled development.

## 11. Project Status

Status: Azure development specification completed; implementation pending.

All generated billing data is synthetic and does not represent actual Microsoft Azure customer billing records.

---

After creating the file, inspect it for completeness.

Do not modify other files. Do not commit or push anything. Wait for my approval.
