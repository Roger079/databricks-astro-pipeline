# Taco Bueno | Pricing & Promotion Analytics

**Team Astro**

Technical guide and operating manual

> **Which promotions should continue, stop or return?**  
> Start by identifying what customers bought together, how much they paid and how often discounts appeared. Use those patterns to choose a pilot. A controlled comparison with cost data is the next step before a rollout decision.

## Reading guide

| If you want to… | Start here |
| --- | --- |
| Understand the evidence | [1. Results and scope](#1-results-and-scope) |
| Follow a receipt through the system | [2. Data flow](#2-data-flow) · [3. Financial rules](#3-financial-rules) |
| Build a report | [4. Reporting guide](#4-reporting-guide) |
| Investigate an offer | [5. Promotion analysis](#5-promotion-analysis) |
| Run the project | [6. Deployment](#6-deployment) · [7. Verification and recovery](#7-verification-and-recovery) |

## 1. Results and scope

The [project baseline](README.md) covers **December 31, 2025 and January 1, 2026**. A point-of-sale (POS) system records several lines for one purchase. Throughout this guide, *check*, *ticket* and *transaction* mean one receipt. A *basket* is the collection of items on it.

| Measure | Recorded result |
| --- | ---: |
| Stores represented | 114 |
| Source lines | 284,428 |
| Identifiable checks | 40,306 |
| Published checks | 40,257 |
| Checks held for financial review | 49 |
| Publication coverage | 99.87843% |
| Customer amount including tax | 615,846.68 |
| Merchandise after discounts, excluding tax | 571,874.16 |

**How to read the figures.** The 40,257 published checks and 49 held checks account for every identifiable receipt. Coverage divides published checks by identifiable checks. A line with a missing receipt key cannot enter that denominator. Inspect line quality alongside coverage.

Both amounts cover published checks only. Their difference, **43,972.52**, is the implied tax. The source currency is unconfirmed. The team inferred the accounting rules from POS behavior, so these figures should be described as reconciled POS amounts. An audit would require independent financial records.

Two adjacent holiday dates can describe the observed baskets. They cannot establish normal weekly demand, seasonality, incremental sales or profitability. The figures above are a reference for the original extract. The job reads the latest available source version on each run.

---

## 2. Data flow

A Databricks job coordinates four tasks. Lakeflow builds the intermediate and reporting tables as materialized views, which store query results for readers.

```text
Delta POS source
    |
    v
ingest       Bronze   Snapshot and source version
    |
    v
transform    Silver   Type lines and reconstruct checks
    |                   |-- Invalid lines -> quarantine
    |                   |-- Held checks   -> review
    |        Gold     Sales, baskets and quality measures
    v
validate              Compare counts and amounts
    |
    v
analysis              Display tables and charts
```

### Source contract

[Ingestion](resources/jobs/01_ingest.py) expects a nonempty Delta table with these exact column names. Each row describes a line. The receipt amounts may repeat across lines.

| Purpose | Source fields |
| --- | --- |
| Receipt identity | `Store #`, `Date`, `Check Number` |
| Receipt amounts | `Total`, `Tax`, `Total Discount` |
| Item details | `Menu Item`, `Menu Price`, `Quantity`, `Report Group` |
| Adjustments | `Item Discount`, `Item Voided`, `Order Voided` |
| Classification | `Transaction Type`, `Tender Type` |
| Clock readings | `Begin Time`, `End Time` |
| Optional channel | `Pop` becomes `Unknown` in Silver when absent or blank |

The job reads the latest Delta history version and pins that version for the read. It converts `Store #` to `store_id`, normalizes other names to lowercase with underscores and preserves clock fractions as text. Empty or colliding normalized names stop ingestion.

**Each run replaces `bronze_pos`**, including its schema. A daily file containing one day will replace the previous snapshot. Supply the full intended reporting window. Bronze records the source table, version, load time, amount grain and demo flag in `_astro_` columns. Only `_astro_demo` is accepted as an incoming marker with that prefix.

### From lines to receipts

The [Silver transformations](src/transformations/silver) keep line quality and financial eligibility separate.

| View | What one row represents |
| --- | --- |
| `silver_store_financial_profiles` | One versioned rule for a store, date range and data environment |
| `silver_pos_typed` | One source line with parsed values and its matching rule, if available |
| `silver_pos_classified` | One typed line with a role, quality flags and duration status |
| `silver_pos_quarantine` | One invalid line with a `reject_reason` |
| `silver_pos` | One structurally valid line, possibly from a held receipt |
| `silver_checks_profile` | One identifiable receipt with its financial verdict |
| `silver_checks_review` | One held receipt with one or more reasons |
| `silver_checks` | One published receipt with comparable amounts |

Silver parses store IDs as integers, trims check numbers as text and accepts month/day/year dates or values convertible to a date. Amounts and quantities use four decimal places. Missing keys or unparseable required numeric values send a line to quarantine.

Receipt reconstruction uses **all classified lines with a complete key**. An invalid line with a readable key can therefore put its entire receipt on hold. Group by store, business date and check number, keeping the demo flag and amount grain separate. When joining published checks back to lines, include `is_demo` and all three key fields.

Duplicate-looking lines remain visible. Two identical taco lines can represent two purchases on one receipt. A hash flags repeated rows for investigation without deleting either occurrence.

## 3. Financial rules

The same source field can describe different stages of a sale. The [profile map](src/transformations/silver/mv_store_financial_profiles.py) selects a rule by store, demo flag and inclusive date range. Version `pos-two-day-v1` covers only the two study dates.

### Two receipts with the same merchandise amount

These examples come from the [synthetic fixture](resources/jobs/00_demo_source.py). Both have a 2.00 discount. Different tax amounts explain the difference in what each customer paid.

| Measurement | Store 1 · Check 101 | Store 2 · Check 200 |
| --- | ---: | ---: |
| Rule | A · Tax included | B · Before discount |
| Source total | 8.64 | 10.00 |
| Discount | 2.00 | 2.00 |
| Tax | 0.64 | 0.80 |
| Merchandise after discount | 8.00 | 8.00 |
| Customer total | 8.64 | 8.80 |

Under **A**, the customer amount already includes tax and reflects the discount. Subtracting the discount again would understate the purchase. Under **B**, two tacos at 5.00 produce a source total of 10.00. Subtract 2.00 and add 0.80 tax to recover the customer amount. The modifier priced at 99 has quantity zero and contributes nothing to the extended price.

### Publication rules

The [receipt logic](src/transformations/silver/mv_pos_checks.py) checks that total, tax and discount agree across lines, then takes each once. It compares the reported total with the expected amount below.

| Profile | Expected source total |
| --- | --- |
| `A_TAX_INCLUSIVE` | Sum of menu prices minus item voids minus receipt discount plus tax |
| `B_PRE_DISCOUNT` | Sum of each menu price multiplied by its quantity |

The residual is the reported total minus the expected total. An absolute difference above **0.011** holds the receipt. Profile B also checks that item discounts sum to the receipt discount within the same tolerance. Profile A requires quantity one on every line.

Other review triggers include missing rules, unsupported transaction types, unresolved negative prices, order voids, negative normalized amounts and a zero source total with positive tax. A negative line named `Item Promo` is a recognized adjustment. It can affect the receipt equation without counting as a sold unit.

**Reporting identity**  
`customer_total = merchandise_after_discount + reported_tax`

Use `reported_total` to trace the source. Use `customer_total` to compare what customers paid across stores.

---

## 4. Reporting guide

Start with quality and coverage. Then choose the [Gold view](src/transformations/gold) whose rows match the question. Separate real and synthetic data throughout.

| View | Question and level of detail |
| --- | --- |
| `gold_quality_summary` | Which line issues occurred by source, demo flag and amount grain? |
| `gold_publication_coverage` | How many receipts were identifiable and published per store and day? |
| `gold_daily_sales` | How much did customers pay per store and day? |
| `gold_hourly_sales` | How many receipts started in each reported hour per store and day? |
| `gold_channel_hourly` | How does hourly demand split by order channel? |
| `gold_menu_performance` | How many units appeared per store, day, category and item? |

### Daily performance

Run the examples in Databricks SQL after selecting the intended catalog and schema. The examples below use real data. For the synthetic tables, change `false` to `true`.

```sql
SELECT business_date,
       SUM(transactions) AS tickets,
       SUM(customer_total) AS customer_amount,
       SUM(merchandise_after_discount) AS merchandise,
       ROUND(SUM(customer_total) /
             NULLIF(SUM(transactions), 0), 2) AS average_ticket
FROM gold_daily_sales
WHERE is_demo = false
GROUP BY business_date
ORDER BY business_date;
```

Dividing totals gives each receipt equal weight. Averaging store averages would give a store with ten tickets as much influence as one with a thousand. For average service time, divide the sum of `duration_seconds_sum` by the sum of `duration_observations`, guarding against zero.

### Time, channels and units

- **Time.** The start hour is the minimum reported beginning hour on the check. Clock values lack a calendar date. Durations from zero through four hours qualify. A negative interval may cross midnight if it starts at or after 20:00, ends in hours 00 through 04 and fits the four-hour limit after adjustment. Check 101 runs from 23:59 to 00:02, or 180 seconds.
- **Missing observations.** A receipt gets the longest line duration only when every line has a usable duration. Missing time alone does not exclude its money. Retain the null-hour group when reconciling totals.
- **Channel.** Blank values become `Unknown`. Multiple channels on a receipt produce `Mixed/Unknown`.
- **Units.** Menu performance excludes voids and monetary adjustments from units. Free components can still contribute quantity. The field `reported_line_total` is intentionally null because a receipt total cannot be assigned to every item.

The [analysis notebook](resources/jobs/04_analysis.py) displays quality, coverage, daily figures and selected store, category and channel charts. The README also describes an AI/BI dashboard and Genie space. Those workspace assets are outside the bundle. For a dashboard or a Genie query, specify the dates, data environment, amount definition and denominator.

## 5. Promotion analysis

A **discounted ticket** has `reported_discount > 0`. A **zero-discount ticket** has `reported_discount = 0`. These groups describe receipts. An item on a discounted receipt may have sold at full price. A separate promo adjustment can also appear on a zero-discount ticket, as in demo check 102.

### How often did an item appear?

`gold_menu_discount_scorecard` counts a named, positive-price sale or discounted item once per receipt, even when the customer bought several units. It divides by all published tickets in the same discount group, store and day.

For example, if tacos appear on 12 of 40 discounted tickets and 10 of 50 zero-discount tickets, the rates are 30% and 20%. The gap is **10 percentage points**. This illustration measures basket presence. It does not estimate additional tacos sold because of a promotion.

`gold_menu_discount_comparison` keeps store-days with both groups. It multiplies each store-day's zero-discount item rate by its discounted ticket count, sums those expected counts and divides by total discounted tickets. This gives both groups the same store-day mix. The unadjusted rate remains available for comparison.

```sql
SELECT report_group, menu_item, comparable_store_days,
       discounted_tickets, zero_discount_tickets,
       discounted_per_100, zero_discount_per_100,
       matched_gap_pp, stores_higher, stores_lower
FROM gold_menu_discount_comparison
WHERE is_demo = false
ORDER BY ABS(matched_gap_pp) DESC
LIMIT 10;
```

Check the actual item counts and store consistency before interpreting a large gap. Matching adjusts for store and date. Customers can still differ in order size, channel or offer eligibility.

### What changed elsewhere in the basket?

| View | How to interpret it |
| --- | --- |
| `gold_menu_pairs` | For an anchor such as a taco, compare the share of taco tickets containing a drink with the share of all tickets containing a drink. Reversing the pair changes the denominator. |
| `gold_menu_pair_discounts` | Repeat the pairing calculation within each discount group. An absent anchor gives an undefined rate. |
| `gold_menu_category_substitution` | Compare priced units per 100 tickets for one item, its peers and the category. Filter to one anchor before summing because category totals repeat. |

A higher item rate alongside lower peer units and flat category units is a reason to investigate substitution. Establishing that the offer displaced another purchase requires a credible comparison group.

### Would a smaller discount be worth testing?

`gold_discount_depth_baskets` divides receipt discount by merchandise before discount, calculated as after-discount merchandise plus discount. A 2.00 discount on 8.00 of after-discount merchandise has 20% depth. A nonpositive denominator produces an undefined band. The other bands separate zero, below 10%, 10% to below 25%, 25% to below 100%, and 100%.

`gold_discount_pilot_candidates` flags a store, date and known channel when all of these conditions hold.

1. At least 20 tickets have moderate discounts (10% to below 25%) and at least 20 have deep discounts (25% or more).
2. Average priced units per ticket differ by at most 0.25 in absolute terms.
3. Deep-discount tickets have no higher average after-discount merchandise amount than moderate tickets.

Filter on `review_for_smaller_discount = 1` and sort by `discount_amount_per_100_tickets` descending. That amount uses all published tickets in the segment. The thresholds prioritize investigation. They provide no statistical significance test.

### How to evaluate a planned campaign

Run [evaluate_campaign.sql](resources/jobs/evaluate_campaign.sql) separately in the reporting schema. The daily job does not create its two additional inputs.

- **`campaign_store_days`** needs one row per offer, store and planned date, including baseline days. Supply `offer_id`, `store_id`, `business_date`, `is_demo`, `arm` (test or control), `phase` (before or during), `target_category` and `other_variable_cost`.
- **`menu_unit_costs`** needs one nonnegative `unit_cost` per store, date, demo flag, report group and menu item. Use the POS currency. Include free components and use zero when their cost is already included in the parent. Record other variable costs once per store-day.

The query compares the change in the test group with the change in the control group. If test stores average six more tickets per day and controls average two more, the estimated difference is four tickets per store-day.

Check `comparable` first. The design needs both arms in both periods, stable assignments, a shared calendar, one target category, ordered periods and complete observed store-days. Invalid comparisons return null estimates. Incomplete costs also suppress the margin estimate. Merchandise already reflects discounts, so deducting them again would understate margin. Review baseline trends and competing changes before treating a difference as an offer effect.

---

## 6. Deployment

### Before running

Use an authenticated Databricks CLI profile with access to the workspace in [databricks.yml](databricks.yml). The examples use the project's `datathon` profile. Run commands from the repository root. The executing identity needs access to the catalog, source history and data, permission to create or use the target schema and grant privileges, and access to jobs and serverless Lakeflow.

**Review access before deployment.** The bundle grants configured users `CAN_MANAGE`. Ingestion grants every configured team principal `ALL PRIVILEGES` and `MANAGE` on the target schema. Review both lists when moving to a new workspace. Use a dedicated schema beginning with `astro_`.

| Target | Schema in the `workspace` catalog | Input |
| --- | --- | --- |
| `demo` | `astro_taco_main_demo` | Synthetic `demo_pos_source` in the same schema |
| `dev` (default) | `astro_taco_main_real` | `default.tb_daily_tld_01_01_2026_m` |

### Run the synthetic demo

The [seed job](resources/jobs/demo_seed_job.yml) exists only on the demo target. It overwrites the synthetic source in a schema ending in `_demo`. Run it before the daily job.

```sh
databricks bundle validate -t demo -p datathon --strict
databricks bundle deploy -t demo -p datathon
databricks bundle run -t demo -p datathon seed_demo
databricks bundle run -t demo -p datathon daily_orchestration
```

### Run the real extract

Confirm the source table and target schema first. The development target writes to the real project schema.

```sh
databricks bundle validate -t dev -p datathon --strict
databricks bundle deploy -t dev -p datathon
databricks bundle run -t dev -p datathon daily_orchestration
```

The [daily job](resources/jobs/daily_orchestration_job.yml) allows one concurrent run. Its 06:00 schedule in `America/Monterrey` is **paused**. Ingestion has a two-hour timeout and one retry after at least 60 seconds. Transformation allows four hours. Validation and analysis allow one hour each.

The [Lakeflow configuration](resources/pipelines/lakeflow_pipeline.yml) uses serverless Advanced edition in triggered mode with full refresh disabled for the job. It discovers files under `src/transformations/**`. Keep optional queries that depend on external tables outside that directory.

## 7. Verification and recovery

### Confirm the demo

The [validation notebook](resources/jobs/03_validate.py) asserts these expected results for the synthetic fixture.

| Check | Expected |
| --- | ---: |
| Bronze lines | 12 |
| Structurally valid lines | 11 |
| Quarantined lines | 1 |
| Published checks | 5 |
| Held checks | 2 |
| Sum of reported totals | 38.76 |
| Normalized customer amount | 37.96 |
| After-discount merchandise | 35.00 |

Check 202 has an invalid date and cannot form a receipt key. Check 300 has no store profile. Check 203 reports 9.00 against a calculated 5.00. The latter two belong in financial review. Check 100 retains both identical taco lines and counts its 10.80 customer amount once.

### Verify any run

Validation checks line conservation, profile join cardinality, receipt uniqueness, publication coverage, duration bounds and financial equations. It compares daily results by store and date and checks hourly and channel totals against Silver. A failed validation blocks the analysis task. Gold views may already have refreshed, so check job status before sharing results.

```sql
SELECT is_demo, SUM(identifiable_checks) AS identifiable,
       SUM(published_checks) AS published,
       SUM(identifiable_checks - published_checks) AS held,
       ROUND(100.0 * SUM(published_checks) /
             NULLIF(SUM(identifiable_checks), 0), 5) AS coverage_pct
FROM gold_publication_coverage
GROUP BY is_demo;
```

```sql
SELECT business_date, store_id, review_reason, COUNT(*) AS held
FROM silver_checks_review
GROUP BY business_date, store_id, review_reason
ORDER BY held DESC;
```

For repeatability, record the target, job run ID, `_astro_source`, `_astro_source_version`, rule version and code revision. Compare business counts and amounts for the same snapshot. Load timestamps can change between runs.

### Local SQL tests

Use Node.js with built-in `node:test` and `node:sqlite` support. From PowerShell at the repository root, run all four test files.

```powershell
node --test (Get-ChildItem resources/jobs/*.test.cjs).FullName
```

The five cases cover menu counts and pairs, discount denominators and depth, category substitution, pilot selection and campaign estimates. They use in-memory SQLite fixtures. Run the Databricks demo separately to exercise Spark parsing, Lakeflow expectations, permissions and job dependencies.

### Troubleshooting

| Symptom | First action |
| --- | --- |
| Ingestion rejects the source | Check Delta history access, exact headers, empty inputs and normalized name collisions. Keep `amount_grain` set to `check`. |
| Destination is occupied | Compare existing Silver and Gold pipeline IDs with the deployed pipeline. Select the correct deployment or a separate schema. |
| Bronze and typed counts differ | Check for overlapping profile intervals for the same store and demo flag. |
| Coverage drops | Group held checks by reason. Inspect `silver_pos_quarantine.reject_reason` separately for missing keys. |
| A rate is null | Check whether the comparison group or anchor has any tickets. A missing denominator conveys different information from an observed zero. |
| Money increases after an item join | Count each check once before summing money. Use item rows for quantities and presence. |

### Extending the reporting window

Before adding stores or dates, verify the receipt equations against the new extract and assign nonoverlapping, versioned profile ranges. The profile module references a generator and configuration absent from this checkout. Recover those inputs or establish a reviewed replacement before regenerating the map. Recheck both the synthetic fixture and the original baseline, then inspect coverage for the new dates separately.

---

**Team Astro** · Taco Bueno Pricing & Promotion Analytics
