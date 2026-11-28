---
layout: post
title: "Keep Fabric Materialized Lake Views Fast Through Updates and Deletes"
date: 2026-11-28
description: A practical production contract for using CDF, refresh hints, unique keys, partitioning, and release evidence with Fabric materialized lake view optimal refresh.
author: Shai Karmani
author_url: https://www.linkedin.com/in/shai-kr
sitemap: false
---

<style>
@media (max-width: 760px) {
  .site-shell { width: min(100% - 24px, var(--max)); }
  .site-header { gap: 12px; margin-bottom: 18px; }
  .brand { font-size: 0.94rem; }
  .brand-mark { width: 32px; height: 32px; border-radius: 10px; }
  .nav { display: none; }
  .article { max-width: 100%; overflow-x: hidden; }
  .article-header { padding: 20px 14px; border-radius: 18px; }
  .article-header h1 { font-size: clamp(1.12rem, 5vw, 1.6rem); line-height: 1.17; }
  .article-header .dek { font-size: 0.94rem; margin-top: 14px; }
  .article-body { overflow-x: hidden; font-size: 0.98rem; }
  .article-body img { width: 100%; max-width: 100%; height: auto; border-radius: 16px; }
  .article-body table { display: block; max-width: 100%; overflow-x: auto; }
  .article-body pre { max-width: 100%; overflow-x: auto; }
  .article-body pre code { white-space: pre-wrap; overflow-wrap: anywhere; }
  .subscribe-orbit { display: none; }
}
.review-visual { width: 100%; max-width: 100%; margin: 34px 0 10px; overflow: hidden; }
.review-visual img { display: block; width: 100%; max-width: 100%; height: auto; }
</style>

**Review draft. Direct link only.**

Fabric materialized lake views can now process source updates and deletes incrementally.

That changes the useful question. It is no longer only, "Can this view refresh incrementally?" The production question is, "Can the engine identify every changed output row correctly, and can the team prove it after the view changes?"

Fabric needs three things for this path: Change Data Feed on every source Delta table, a refresh hint that declares a unique output key, and a Spark setting enabled before the materialized lake view is created. The view definition and change pattern still need to be compatible with optimal refresh.

The capability can reduce refresh work on large, frequently changing datasets. The unique key is also a correctness contract that Fabric trusts without validating at runtime.

That deserves a release test, not only a syntax change.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-mlv-change-aware-refresh/01-requirements-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-mlv-change-aware-refresh/01-requirements.webp" alt="Four requirements for incremental materialized lake view refresh across updates and deletes"></picture></figure>

## Start with the row identity

For append-only sources, Change Data Feed gives Fabric the inserted rows. Updates and deletes need more information because the engine must find the corresponding row in the materialized output.

The refresh hint supplies that identity:

```sql
CREATE OR REPLACE MATERIALIZED LAKE VIEW gold.order_items
(
    REFRESH_HINT order_item_key UNIQUE (order_id, item_id)
)
PARTITIONED BY (order_date)
AS
SELECT
    order_id,
    item_id,
    order_date,
    quantity,
    unit_price,
    quantity * unit_price AS line_total
FROM silver.order_line_items;
```

The key can be one column or a composite. It must identify rows in the **view output**, not merely in one source table.

That distinction matters after a join or aggregate. A source primary key can stop being unique in the result. A new many-to-many join can duplicate it. A changed grouping level can alter the grain. A nullable key can hide duplicate problems because NULL values do not compare as equal.

Before adding the hint, I would run two checks against the output:

```sql
SELECT order_id, item_id, COUNT(*) AS row_count
FROM gold.order_items
GROUP BY order_id, item_id
HAVING COUNT(*) > 1;

SELECT COUNT(*) AS null_keys
FROM gold.order_items
WHERE order_id IS NULL OR item_id IS NULL;
```

Both queries should return zero problem rows. Re-run them after any change to joins, filters, aggregates, or source grain.

## Build the complete refresh path

The unique key is one part of the setup.

Enable Change Data Feed on every source Delta table referenced by the materialized lake view:

```sql
ALTER TABLE silver.order_line_items
SET TBLPROPERTIES ('delta.enableChangeDataFeed' = 'true');
```

Before creating the view with a refresh hint, set:

```text
spark.materialized.lake.views.dv.auto.create.enabled = true
```

Then create or replace the Spark SQL materialized lake view with the `REFRESH_HINT`.

Optimal refresh is enabled by default for a materialized lake view lineage. Without CDF, Fabric can choose no refresh or full refresh, but not incremental refresh. PySpark-defined materialized lake views and non-Delta sources always use full refresh.

The team should keep the Spark setting, source table properties, and view SQL together in the deployment record. Otherwise the SQL can look correct while an upstream table silently lacks the change feed it depends on.

## Understand what Fabric is choosing

Optimal refresh does not promise that every run will be incremental.

Fabric evaluates source changes and query compatibility, then chooses no refresh, incremental refresh, or full refresh. A full refresh is not automatically a failure. It can be required for correctness, or it can be cheaper than applying a large delta.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-mlv-change-aware-refresh/02-strategy-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-mlv-change-aware-refresh/02-strategy.webp" alt="Materialized lake view refresh strategies for no change, inserts, updates, deletes, and unsupported changes"></picture></figure>

The practical cases are:

| Source condition | Expected path |
| --- | --- |
| No new Delta commits | No refresh |
| Append-only inserts with CDF and compatible SQL | Incremental refresh |
| Updates or deletes with CDF, compatible SQL, and a valid refresh hint | Incremental refresh |
| Updates or deletes without a compatible key | Full refresh |
| Source schema change between runs | Full refresh |
| Unsupported expression or non-Delta source | Full refresh |

Partitioning can reduce the work further. If changes are isolated by date or region, `PARTITIONED BY` can let Fabric process only the affected partitions. Choose a partition that matches the change pattern and produces useful pruning. Do not add a high-cardinality partition only because partitioning is available.

## Test behavior, not only creation

A successful `CREATE MATERIALIZED LAKE VIEW` statement proves the definition compiled. It does not prove the declared key is unique or that every change path produces the right result.

Use a small acceptance dataset with known records and run this sequence:

1. Run with no source change and record the selected strategy.
2. Insert a row and verify it appears once in the output.
3. Update a non-key value and verify the existing output row changes.
4. Delete a source row and verify the output row is removed.
5. Introduce a duplicate candidate key in a safe test area and confirm the validation query catches it.
6. Reconcile row counts and at least one business total after every run.

Capture refresh duration and affected partitions as performance evidence. Keep reconciliation results as correctness evidence.

The two should stay together. A faster refresh that leaves a stale or duplicated Gold row is not an optimization.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-mlv-change-aware-refresh/03-release-contract-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-mlv-change-aware-refresh/03-release-contract.webp" alt="Five-step release contract for materialized lake view refresh hints"></picture></figure>

## Treat definition changes as contract changes

The refresh hint should be reviewed whenever the output grain can change.

Useful review triggers include:

- Adding or changing a join.
- Changing a filter that affects row identity.
- Adding or removing grouping columns.
- Renaming, adding, or removing source columns.
- Changing the partitioning scheme.
- Replacing one source table with another.
- Moving from append-only ingestion to merge, update, or delete behavior.

Fabric falls back to a full refresh when a source schema changes between refreshes. That protects correctness for the run. It does not prove the old unique-key declaration still matches the new output.

Source control should therefore hold more than the view SQL. Keep the candidate-key validation, the expected grain, the source CDF requirements, and the acceptance results with the definition.

## A compact production checklist

Before release:

- Confirm every source is Delta and has CDF enabled.
- Define the exact output grain in plain language.
- Prove the declared key has no duplicates or NULLs.
- Set the required Spark configuration before view creation.
- Use supported Spark SQL and keep the definition versioned.
- Test insert, update, delete, and no-change paths.
- Reconcile output counts and business totals.
- Record the actual strategy and duration.
- Re-run the contract after a definition or schema change.

## The practical takeaway

Incremental handling for updates and deletes makes Fabric materialized lake views much more useful for changing operational data.

The value comes from a precise contract: CDF tells Fabric what changed, the refresh hint tells it which output row changed, and the release test proves the result is still correct.

Get those pieces right and optimal refresh can reduce recomputation without turning the Gold layer into a trust exercise.

## Sources

- [Fabric November 2026 Feature Summary](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Fabric-November-2026-Feature-Summary/ba-p/5414311)
- [Enable optimal refresh for deletes and updates in materialized lake views](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/optimal-refresh-handling-deletes-updates)
- [Refresh materialized lake views in a Lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/refresh-materialized-lake-view)
- [Overview of materialized lake views](https://learn.microsoft.com/en-us/fabric/data-engineering/materialized-lake-views/overview-materialized-lake-view)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
