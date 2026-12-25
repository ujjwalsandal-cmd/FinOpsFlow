# FinOpsFlow — Exploratory Data Analysis and Value Handling Strategy

Status: Proposed analytical design | December 25, 2026

## 1. Objective

Move beyond reporting infrastructure expenditure. Explain where Nexora Cloud spends, why costs change, which resources warrant investigation, and how expenditure relates to business activity. This is a proposed design, not a claim that EDA has been executed.

Analyze synthetic AWS and Azure daily billing records for 2026 after verification. Examine each provider independently before comparing validated common dimensions. Preserve provider-specific semantics and identify all outputs as synthetic.

## 2. Business questions

1. What is daily and monthly expenditure?
2. Which services, accounts/subscriptions, business units and environments drive spending?
3. How concentrated is expenditure across resources?
4. Is change driven by usage, effective price or resource mix?
5. Are spikes isolated, persistent, recurring or widespread?
6. Which resources deviate from their own historical behavior?
7. Does non-production expenditure warrant investigation?
8. Which costs can eventually be attributed to customer activity?
9. Are conclusions robust to aggregation and outlier treatment?
10. Which data quality limitations change the interpretation?

## 3. Data inventory and grain

| Source | Expected grain | Use | Status |
| --- | --- | --- | --- |
| AWS billing | Resource-meter-day, verify | Provider EDA | Pending inspection |
| Azure billing | Resource-meter-day, verify | Provider EDA | Pending inspection |
| Anomaly labels | Generator-defined event/record | Offline evaluation | Separate |
| Daily active users | Date and business scope | Unit economics | Future |
| Resource mapping | Resource and effective period | Attribution | Verify coverage |

Do not assume resource-day uniqueness. Multiple legitimate meters may exist. Candidate key: provider, date, account/subscription, resource ID, service, meter, unit and relevant billing dimensions. Confirm against actual files. Never join DAU directly to detailed billing before aggregation: it would multiply denominators.

## 4. Layered architecture

Raw → validation → provider staging → analytical marts → EDA → executive outputs.

- Raw: immutable generator outputs and record counts.
- Validation: schema, types, uniqueness, coverage, arithmetic and reconciliation.
- Staging: provider-specific typed tables with lineage.
- Marts: explicit common fields, documented mappings and aggregation grain.
- EDA: reproducible notebook and reusable SQL.
- Executive outputs: concise metrics, visual evidence and investigation priorities.

Compare CSV and Parquet before selecting a canonical source. Proposed canonical source: Parquet after equivalence validation. CSV remains an audit artifact. Use DuckDB for aggregation and Pandas for diagnostics. Introduce dbt once staging semantics are stable.

## 5. Provider mapping contract

| Common concept | AWS candidate | Azure candidate |
| --- | --- | --- |
| Provider | AWS | Azure |
| Account scope | Account ID | SubscriptionId |
| Resource | Resource identifier | ResourceId |
| Service | Service name | MeterCategory/service mapping |
| Usage | Usage quantity | Quantity |
| Unit | Usage unit | UnitOfMeasure |
| Effective price | Unit price | EffectivePrice |
| Analytical cost | Source cost | PretaxCost, verify |
| Currency | Source currency | BillingCurrency |
| Business unit | Tag | Metadata |
| Environment | Tag | Metadata |

Candidate mappings are not a claim of FOCUS conformance. Retain raw columns and document transformations. Define one primary cost measure per analysis. Do not sum alternative cost representations. Confirm the AWS cost field and Azure pretax semantics from actual outputs.

## 6. Value handling principles

Preserve → diagnose → classify → transform only with justification.

Maintain raw source values, validated analytical values and explicitly named derived features. Record each transformation, affected rows, reason and financial impact. Missing, zero, negative, duplicate and anomalous values are different cases. Do not remove a value merely because it is extreme.

## 7. Missing values

| Field | Treatment |
| --- | --- |
| Date/provider/resource key | Quarantine or fail validation |
| Cost | Do not impute financial totals |
| Quantity | Preserve missingness; assess valid cost-only charges |
| Unit | Flag; prohibit incompatible usage aggregation |
| Business unit/environment | Preserve null; use Unallocated reporting bucket |
| Price | Derive cost/quantity only when meaningful and nonzero; label derived |
| Optional metadata | Keep null and report coverage |

Calculate missingness by provider, service, date and business unit. Report both row-level and cost-weighted missingness. Preserve original values before standardizing empty strings or placeholders. Never use mean or median imputation for financial facts.

## 8. Zero values

Zero cost may indicate valid free usage or a pricing rule; investigate context. Zero usage with nonzero cost may be a cost-only charge or a defect. Do not force either to zero. Zero denominator in cost per active user is undefined. Percentage change from zero is undefined; report absolute change instead.

Produce counts and cost sums for zero/zero, zero quantity/nonzero cost, positive quantity/zero cost, negative values and missing values.

## 9. Negative values

Negative cost may represent credits, refunds or corrections. Do not clip it. Determine whether the generator supports adjustments and whether cost is gross or net. Report gross positive spend, negative adjustments and net spend separately when applicable. Negative usage requires source-semantic review. If the generator guarantees nonnegative values, flag unexpected negatives as quality exceptions.

## 10. Duplicates and coverage

Check exact duplicates and business-key duplicates separately. Report before removal. Deduplicate only when the source contract confirms invalidity. Same-key records with conflicting values require investigation.

Construct expected resource-meter-day coverage from actual configuration and active dates. 2026 has 365 days. Missing rows are not automatically zero: distinguish inactivity, expected zero activity, missing export and incomplete generation. Label partial monthly periods.

## 11. Usage units

Never add hours to GB/Month or millions of requests. Analyze usage within provider, service, meter and unit cohorts. Normalize only with documented conversions. Azure Blob GB/Month and Functions execution units require generator-specific interpretation. Compare providers by defensible service families, not identical meter names. Validate quantity × price ≈ cost with explicit rounding tolerances.

## 12. Descriptive statistics

For each comparable cohort calculate count, null count, zero count, resource count, sum, mean, median, standard deviation, quartiles, P90/P95/P99, IQR and median absolute deviation. Report positive/negative/net totals where relevant.

Weighted effective price = sum(cost)/sum(quantity), only within comparable units and nonzero aggregate quantity. Avoid simple averages of heterogeneous row-level prices. Calculate top 5/10 resource shares and cumulative contribution. Consider Lorenz curves and Gini only for suitable nonnegative populations.

## 13. Outlier strategy

Outliers are investigation candidates, not errors. Baseline analysis uses original validated values without winsorization.

- IQR screen within comparable cohorts.
- Median absolute deviation with fallback when MAD is zero.
- Trailing resource-level median and robust spread.
- Relative change plus minimum USD materiality.
- Persistence: single-day spike versus sustained shift.
- Context: environment, service and known synthetic events.

Thresholds are diagnostics, not universal truth. Test sensitivity and false positives. If winsorization or log1p is useful for modeling, retain original financial values and compare results against baseline. Never report transformed values as actual spend.

## 14. Time-series analysis

Daily: total cost, absolute and percentage change, trailing 7/28-day summaries, day-of-week profiles and resource-level change candidates.

Monthly: total and average daily cost, month-over-month change, service contribution, year-to-date spend and resource mix. Include coverage and day-count context.

Use trailing windows and chronological validation for forward-looking scoring. Do not infer causality from correlation.

## 15. Cost-driver decomposition

For comparable quantity and price cohorts:

ΔCost = (Q1 − Q0) × P0 + Q0 × (P1 − P0) + (Q1 − Q0) × (P1 − P0).

Separate quantity, price and interaction effects. Aggregate only after cohort-level calculation. Report resource entry/exit separately. Reconcile decomposition to observed change. Distinguish price movement from mix changes.

## 16. Segmentation and allocation

Required cuts: provider → service → account/subscription → resource; business unit → environment → service; production versus non-production; resource concentration; shared/unallocated versus directly attributable costs.

Do not assign shared infrastructure without an explicit rule. Candidate allocation bases: direct ownership, usage share or active-user share. Report unallocated costs as a first-class category. Keep denominator definitions consistent for cost shares.

## 17. Unit economics roadmap

Proposed KPI: infrastructure cost per active user = allocated cost / distinct active users for matching date and scope.

1. Validate DAU grain, distinctness and coverage.
2. Aggregate billing to matching scope.
3. Define direct and shared allocation.
4. Avoid duplicate joins and mismatched time zones.
5. Mark zero/missing DAU as undefined.
6. Report direct, shared and unallocated cost separately.
7. Reconcile allocated plus unallocated to source total.

For periods, distinguish cost per active-user-day from cost per unique monthly active user. Do not average daily ratios blindly. Unit economics remains provisional until operational data exists.

## 18. Anomaly detection roadmap

Phase A: descriptive EDA and candidate flags.
Phase B: transparent rolling median and robust deviation baselines.
Phase C: evaluate models such as Isolation Forest only after feature design and chronological splits.
Phase D: event-level investigation and cost impact ranking.

Candidate features: daily cost, usage, trailing change, rolling dispersion, day-of-week, service/meter and environment. Keep ground-truth labels isolated until evaluation. Use precision, recall, F1, false positives per resource-month, cost-weighted recall and detection delay where supported. Fit preprocessing on training data only. Synthetic labels measure recovery of injected patterns, not real-world performance.

## 19. Visualization plan

| Visual | Question | Rule |
| --- | --- | --- |
| KPI cards | Total and coverage | Show period and currency |
| Daily line | When did spend change? | Mark incomplete dates |
| Stacked bars | Which services drive spend? | Consistent mapping |
| Pareto | Which resources dominate? | Cumulative contribution |
| Heatmap | Which periods stand out? | Robust scale |
| Box plots | How do distributions differ? | Comparable cohorts |
| Quantity-cost scatter | Is cost usage-driven? | Facet by unit |
| Waterfall | Why did cost change? | Reconcile to difference |
| Cost vs DAU | Is cost growing faster? | Only after aligned data |
| Anomaly timeline | Which events matter? | Show original values |

Use linear and log views when useful. Avoid high-cardinality pie charts. Show absolute values alongside percentages and provide drill-down tables.

## 20. Reproducible notebook structure

Proposed path: notebooks/01_billing_eda.ipynb.

1. Imports, versions and configuration.
2. Load billing and labels separately; record checksums.
3. Inspect schema, rows and coverage.
4. Validate keys, nulls, zeros, negatives and duplicates.
5. Reconcile arithmetic and CSV/Parquet.
6. Provider-specific descriptive analysis.
7. Time-series and driver analysis.
8. Segmentation and concentration.
9. Candidate anomaly screens without labels.
10. Offline label evaluation.
11. Cross-provider comparison after mapping.
12. Conclusions and limitations.

Use pathlib and project-relative configuration. Keep functions reusable. Clear transient notebook output before committing unless intentionally preserving reviewed results.

## 21. Quality gates

| Gate | Acceptance criterion |
| --- | --- |
| Schema | Required fields and types documented |
| Grain | Candidate key tested; conflicts reported |
| Coverage | Expected and observed records reconciled |
| Arithmetic | Cost discrepancies within declared tolerance |
| Formats | CSV/Parquet rows, keys and totals agree |
| Financial reconciliation | Aggregates match source totals |
| Attribution | Missing/unallocated costs visible |
| Reproducibility | Same inputs produce same outputs |
| Leakage | Labels excluded from features |
| Interpretation | Synthetic limitations stated |

Each gate should produce PASS/FAIL/WARN, affected rows, affected cost, sample identifiers and remediation. No executive metric without a reconciliation path.

## 22. Proposed implementation deliverables

- notebooks/01_billing_eda.ipynb — reproducible investigation.
- src/analytics/data_quality.py — reusable validation.
- src/analytics/cost_metrics.py — aggregation and concentration.
- src/analytics/anomaly_baselines.py — transparent scoring.
- tests/ — null, zero, negative, duplicate and denominator edge cases.
- EDA findings report — evidence, limitations and prioritized actions.
- Dashboard specification — KPI definitions and drill-down design.

These are proposed paths, not existing artifacts. Implement in reviewable commits after inspecting actual files.

## 23. Execution order

1. Pull latest changes and inspect AWS/Azure outputs.
2. Confirm whether Azure implementation exists locally but is not pushed.
3. Verify both generator test suites.
4. Freeze a representative fixture for analytics tests.
5. Implement quality checks before visual analysis.
6. Build provider-specific EDA and reconciliation.
7. Define and test common analytical schema.
8. Compare providers at cost and service-family level.
9. Add unit economics only after DAU and allocation rules exist.
10. Evaluate anomaly baselines against isolated labels.
11. Document findings and dashboard requirements.

## 24. Risks and mitigations

- Synthetic realism: document assumptions; avoid live pricing claims.
- Incomplete remote state: inspect local files before declaring ingestion complete.
- Incompatible meters: preserve units and map defensible families.
- False flags: combine deviation, persistence and materiality.
- Over-cleaning: retain raw values and report exclusions.
- Misleading unit economics: require aligned activity and explicit allocation.
- FOCUS overclaiming: validate normalization separately.
- Deadline pressure: prioritize trustworthy descriptive EDA over complex ML.

## 25. Definition of done

Both providers independently validated; keys and units documented; missing, zero, negative and duplicate cases handled; source totals reconciled; major cost drivers and concentration explained; candidate anomalies reproducible; labels isolated; evidence-backed findings documented. Cross-provider and unit economics claims remain provisional until prerequisites are met.
