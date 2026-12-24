# Azure Billing Generator

## Purpose

FinOpsFlow will generate reproducible synthetic Azure billing data for Nexora Cloud to support multi-cloud cost analytics. This is simulated data, not an official Azure billing export.

## Initial scope

- Period: January–December 2026, daily records.
- Three subscriptions and twenty configured resources.
- Business units: Engineering, Analytics, Marketing, Operations.
- Environments: Production, Development, Staging.
- Currency: USD.
- Services: Virtual Machines, Blob Storage, SQL Database and Functions.

## Implementation sequence

1. Define subscription and resource configuration.
2. Generate provider-specific usage and cost records using a fixed seed.
3. Define documented synthetic spending anomalies; keep ground-truth labels separate.
4. Validate resource-day coverage, metadata, usage units and cost arithmetic.
5. Export CSV and Parquet and verify round-trip consistency.
6. Add automated tests before integration with the AWS dataset.

## Deliverables

- Python generator under `src/ingestion/`.
- Billing CSV and Parquet under `data/raw/`.
- Separate anomaly labels, tests and dataset documentation.

## Integration

Preserve Azure-specific fields during generation. Map both providers into a common FOCUS-compatible analytical schema in a later milestone; generation alone does not establish FOCUS compliance.

Status: development outline added; generator implementation and validation pending.
