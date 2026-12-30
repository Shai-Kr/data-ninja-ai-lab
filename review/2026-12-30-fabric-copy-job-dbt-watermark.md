---
layout: post
title: "One Fabric Pipeline, Two Watermarks: Incremental dbt Loads That Recover on Their Own"
date: 2026-12-30
description: How to combine a Fabric Copy job and a dbt job so each run copies only changed rows, merges only what arrived, and recovers from failed models, late rows and hard deletes with a known playbook.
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
  .article-body pre { max-width: 100%; overflow-x: auto; white-space: pre-wrap; }
  .article-body pre code { white-space: pre-wrap; overflow-wrap: anywhere; }
  .subscribe-orbit { display: none; }
}
.review-visual { width: 100%; max-width: 100%; margin: 34px 0 10px; overflow: hidden; }
.review-visual img { display: block; width: 100%; max-width: 100%; height: auto; }
</style>

**Review draft. Direct link only.**

Most incremental pipelines I review have one watermark and one hope: that nothing ever arrives late, fails halfway, or gets deleted.

On December 29, 2026 Microsoft published a new Fabric tutorial that does something better. It wires a **Copy job** and a **dbt job** into one pipeline, and it gives each job its **own** watermark. The Copy job follows the source clock. dbt follows the pipeline clock. Together they move only changed rows, and when something goes wrong, the fix is a known move instead of a rebuild from scratch.

This is the pattern I would hand to a team that wants a medallion layout in Fabric without writing its own state tables.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-copy-job-dbt-watermark/01-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-copy-job-dbt-watermark/01-flow.webp" alt="Pipeline flow: source tables with updated_at, Copy job incremental copy with extracted_at, dbt incremental silver models, and a gold table rebuilt every run"></picture></figure>

## The setup in one paragraph

The tutorial uses two warehouses. `Zava_Source` stands in for the operational database. `Zava_Analytics` holds three layers: `bronze` (written by the Copy job), `dbt_silver` and `dbt_gold` (written by the dbt job). A pipeline runs the Copy job, and the dbt job runs only on its **On success** handle. Bronze keeps the latest version of each source row, not history, so silver and gold can always be rebuilt without touching the source again.

## Watermark 1: the Copy job follows `updated_at`

The Copy job is set to **Incremental copy** with `updated_at` as the incremental column on each table. Three settings matter:

- **Audit column `extracted_at`** with the value *Data extraction time*. This is the second clock, and the whole pattern depends on it.
- **Write method: Merge (Preview)** with the business key per table (`customer_id`, `order_id`, `product_id`), so bronze keeps one row per key.
- **Overwrite destination on full load** stays selected. You will need it later for reloads.

One detail that will save you a failed first run: Copy job writes `extracted_at` as UTC **text** (for example `2026-12-14T08:57:53.8178784Z`). Map it to `varchar` (length 8000) in bronze. Mapping it to `datetime2` makes the copy fail. The silver models do the cast.

## Watermark 2: dbt follows `extracted_at`

Silver models are `incremental` with `incremental_strategy: merge` and a `unique_key`. Each one reads only the bronze rows that arrived after its own newest row:

```sql
{{ config(unique_key='order_id') }}

select
    order_id,
    customer_id,
    product_id,
    order_date,
    quantity,
    unit_price,
    cast(quantity * unit_price as decimal(12, 2)) as order_amount,
    order_status,
    updated_at,
    cast(extracted_at as datetime2(6)) as extracted_at
from {{ source('bronze', 'orders') }}

{% if is_incremental() %}
where cast(extracted_at as datetime2(6)) > (select coalesce(max(extracted_at), '1900-01-01') from {{ this }})
{% endif %}
```

Gold is a plain `table`, rebuilt on every run. The job keeps the default `build` command, so the `unique` and `not_null` tests in `schema.yml` run with the models.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-copy-job-dbt-watermark/02-compare-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-copy-job-dbt-watermark/02-compare.webp" alt="Two clocks compared: updated_at is the Copy job watermark set by the application; extracted_at is the dbt silver watermark set by Copy job at extraction"></picture></figure>

## Why two clocks beat one

If silver filtered on `updated_at`, it would inherit every weakness of the source clock. Filtering on `extracted_at` gives you three useful properties:

1. **Reloads flow through.** When you reload a table in the Copy job, every copied row gets a new `extracted_at`, so silver picks it up even if `updated_at` is old.
2. **Failures are safe.** If a silver model fails, its newest `extracted_at` does not move. The next run simply retries what the failed run left behind.
3. **Empty runs are cheap.** The pipeline runs dbt every time, even when nothing was copied. A run with nothing new merges nothing.

In the tutorial's change test, 5 new and 3 updated orders arrive. The Copy job copies those 8 rows, silver merges those 8, and the other 17 orders keep their original `extracted_at`. No setting changes between runs.

## The recovery playbook

This is the part I like most, because it is the part most incremental designs skip.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-copy-job-dbt-watermark/03-cards-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-copy-job-dbt-watermark/03-cards.webp" alt="Recovery playbook: failed model, late row and hard delete, each with its fix"></picture></figure>

**A model fails.** In the tutorial an order with a quantity of 2,000,000,000 overflows `order_amount`. The `orders` model errors, `daily_sales` is **skipped**, and `customers` and `products` succeed. You fix the source row (setting a new `updated_at` so the Copy job picks it up) and run the pipeline again. No reset. And because `dbt build` skips models downstream of a failure, gold is never built from incomplete silver.

**A row arrives late** with an `updated_at` older than the watermark. Select **Reset** in the Copy job for that one table. The next run reloads it in full, every row gets a new `extracted_at`, and silver and gold pick up the late row.

**A row is hard-deleted.** A merge only inserts and updates, so the deleted rows stay in silver. Reset the table in the Copy job, then run the dbt job once with **Full refresh** under Advanced settings. Two things to remember:

- On a large project a full refresh of every model can hit the dbt job's **one-hour run limit**. Set **Select** to something like `orders+` to rebuild only that model and its dependents.
- **Clear Full refresh and Select afterwards.** Leave Full refresh on and every run rebuilds silver and gold. Leave Select on and later runs skip the other models.

## When to pick CDC instead

The tutorial is honest about the limits. A watermark works when every insert and update sets `updated_at` and deletes are soft. It cannot see hard deletes, it cannot see late rows, and incremental runs skip rows where `updated_at` is NULL.

If deletes must reach reports on **every** run and your source is on the supported list, use **CDC in Copy job** with delete-aware silver models. If deletes are rare or soft, the watermark pattern plus a scheduled reload is simpler to run and easier to explain.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-copy-job-dbt-watermark/04-stack-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-copy-job-dbt-watermark/04-stack.webp" alt="Five production checks: updated_at on every write, deletes are soft, keys tested, reload runbook, end-to-end run evidence"></picture></figure>

## My checklist before production

- **Every write sets `updated_at`.** Check triggers, ORMs, bulk loaders and manual fixes. One path that skips it is a silent data gap.
- **Deletes are soft, or reloads are planned.** Put the Reset plus Full refresh run on a calendar, or move to CDC.
- **Keys are unique and tested.** Merge in both bronze and silver depends on them.
- **The reload runbook is written down.** Reset, Full refresh, Select, then clear both. Whoever is on call should not discover these settings during an incident.
- **Runs leave evidence.** Rows copied, rows merged, test results and run time per run. That is how you prove the pipeline is incremental and not just fast today.

## The payoff

You get an incremental medallion pipeline in Fabric built from two managed items, no custom state tables, tests on every run, and a documented answer for the three things that break incremental loads. That is a pattern you can explain to an auditor and hand to a new engineer on day one.

Start with the tutorial as written, run all four scenarios once, and then swap in one real table.

## Sources

- [Tutorial: Copy and transform data incrementally with a watermark in Copy job and dbt job (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/data-factory/copy-job-dbt-job-watermark-tutorial)
- [MicrosoftDocs change: Dbt copyjob watermark tutorial](https://github.com/MicrosoftDocs/fabric-docs/commit/43dacfa85f26)
- [Incremental copy in Copy job (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/data-factory/incremental-copy-job)
- [Audit columns in Copy job (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/data-factory/audit-columns-copy-job)
- [Change data capture (CDC) in Copy job (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/data-factory/cdc-copy-job)
- [dbt job in Microsoft Fabric: limitations (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-job-overview#limitations)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
