---
layout: post
title: "The Fabric SQL Signal That Makes Capacity Decisions Easier"
date: 2026-12-07
description: A practical guide to using vnode utilization in Fabric SQL Pool Insights to separate query problems from capacity pressure and choose the right intervention.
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
  .subscribe-orbit { display: none; }
}
.review-visual { width: 100%; max-width: 100%; margin: 34px 0 10px; overflow: hidden; }
.review-visual img { display: block; width: 100%; max-width: 100%; height: auto; }
</style>

**Review draft. Direct link only.**

A slow Fabric Warehouse query used to leave teams with an awkward first question: is the query inefficient, or was the SQL pool simply full?

The pressure flag in SQL Pool Insights gave a useful yes-or-no signal. It did not show how close the pool was to its limit, how the load changed before pressure appeared, or whether warm cache vnodes were part of the number.

Fabric now exposes vnode utilization in <code>queryinsights.sql_pool_insights</code>. The three new fields are small, but they make the first performance decision much better:

- <code>vnodes_used</code> shows the highest vnode count used during the reporting interval;
- <code>max_vnodes_available</code> shows the pool limit for the current capacity and resource allocation;
- <code>includes_cache_vnodes</code> tells you whether warm read-cache vnodes are included.

That is enough to build a simple utilization timeline, correlate busy intervals with completed queries, and decide whether to tune a query, move a workload, change pool configuration, or consider more capacity.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-sql-pool-capacity-signal/01-signal-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-sql-pool-capacity-signal/01-signal.webp" alt="Three SQL Pool Insights fields for used vnodes, available vnodes, and cache context"></picture></figure>

## Start with the ratio, not the pressure flag

<code>is_pool_under_pressure</code> remains useful. Microsoft records a pressure-state change when the condition lasts for at least one minute. That helps identify an actual limit event.

The vnode ratio adds the missing lead-up:

~~~sql
SELECT DISTINCT
    sql_pool_name,
    [timestamp],
    vnodes_used,
    max_vnodes_available,
    CAST(
        100.0 * vnodes_used / NULLIF(max_vnodes_available, 0)
        AS decimal(5,1)
    ) AS utilization_pct,
    includes_cache_vnodes,
    is_pool_under_pressure
FROM queryinsights.sql_pool_insights
WHERE vnodes_used IS NOT NULL
  AND [timestamp] >= DATEADD(DAY, -1, SYSUTCDATETIME())
ORDER BY sql_pool_name, [timestamp];
~~~

This does not tell you how many vnodes one query consumed. It describes the whole pool across every Warehouse and SQL analytics endpoint in the workspace that uses that pool.

That scope is exactly why the signal is useful. A report refresh can slow down because another warehouse, notebook, or ad hoc workload filled the same pool. Looking only at the affected item can hide the real cause.

I would chart <code>vnodes_used</code> and <code>max_vnodes_available</code> by pool, then mark the pressure state on the same timeline. The chart should answer three questions quickly:

1. Was the pool close to its limit during the slowdown?
2. Was the condition brief, recurring, or sustained?
3. Were warm cache vnodes included in the observed count?

## The cache flag prevents a bad conclusion

A high vnode count is not automatically active query demand.

When a pool is optimized for reads, Fabric can keep vnodes warm after queries finish. If <code>includes_cache_vnodes = 1</code>, the utilization number includes that cache state. A quiet period can therefore show a higher vnode count than the active workload alone would suggest.

The cache flag should sit beside every utilization percentage. Hiding it in a tooltip is not enough if the chart is used for capacity decisions.

The practical rule is simple:

- high utilization with <code>includes_cache_vnodes = 0</code> is stronger evidence of active demand;
- high utilization with <code>includes_cache_vnodes = 1</code> needs query-history evidence before action;
- low utilization during a slow query points the investigation back toward query shape, remote scans, data movement, or another execution-level cause.

## Correlate the busy interval with completed queries

Once the timeline identifies a busy interval, join it to <code>queryinsights.exec_requests_history</code> by SQL pool and time window.

~~~sql
WITH busy AS (
    SELECT DISTINCT sql_pool_name, [timestamp]
    FROM queryinsights.sql_pool_insights
    WHERE vnodes_used >= 0.9 * max_vnodes_available
      AND [timestamp] >= DATEADD(DAY, -1, SYSUTCDATETIME())
)
SELECT DISTINCT
    b.sql_pool_name,
    b.[timestamp] AS busy_at,
    r.distributed_statement_id,
    r.start_time,
    r.end_time,
    r.total_elapsed_time_ms,
    r.login_name,
    LEFT(r.command, 200) AS command_text
FROM busy AS b
JOIN queryinsights.exec_requests_history AS r
  ON r.sql_pool_name = b.sql_pool_name
 AND b.[timestamp] BETWEEN r.start_time AND r.end_time
ORDER BY b.[timestamp] DESC, r.total_elapsed_time_ms DESC;
~~~

This is correlation, not per-query vnode attribution. It gives you the set of queries that were running while the pool was busy. That is still enough to shorten the candidate list and compare the workload with what normally runs in the same window.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-sql-pool-capacity-signal/02-decision-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-sql-pool-capacity-signal/02-decision.webp" alt="Investigation flow from a slow Fabric workload to pool measurement, query correlation, and intervention"></picture></figure>

## Turn the evidence into the right intervention

The value is not the chart. The value is choosing a smaller, more defensible action.

### Tune the query

Choose this when the pool had headroom but one query became slower. Compare the execution with earlier runs. Check remote storage scans, CPU, query shape, and changes in data volume or predicates.

### Reschedule or isolate the workload

Choose this when recurring jobs collide in the same pool. A dashboard refresh, ingestion process, and ad hoc notebook may all be reasonable on their own and still create a bad shared window.

### Change pool configuration

Choose this when one pool repeatedly reaches its limit while another has predictable headroom, and the workload-management design supports a better allocation.

### Consider capacity

Choose this when utilization remains close to the limit across representative periods after obvious query and scheduling issues are addressed. One busy interval is not a capacity case. A repeated pattern with user impact is.

Measure the same timeline after the change. If the intervention does not improve the target window, the evidence was incomplete.

## Production details that matter

There are four implementation details I would keep visible in the report and runbook.

First, SQL Pool Insights is event-based. Records appear for configuration changes, capacity changes, pressure-state changes, and utilization intervals while the warehouse is active. Inactive periods can have gaps. Do not treat missing rows as zero demand.

Second, warehouse snapshots can produce identical rows for the same pool and timestamp. Microsoft recommends <code>SELECT DISTINCT</code> before aggregation until the known issue is fixed.

Third, Query Insights stores 30 days of historical data. That supports a rolling baseline, but it is not a permanent monitoring warehouse. Persist a curated daily summary if the team needs seasonal comparisons or longer trend analysis.

Fourth, access is deliberate. The view requires Contributor or higher, or Viewer with Monitor permission. A monitoring account should get the narrowest role that meets the reporting requirement.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-sql-pool-capacity-signal/03-operating-model-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-sql-pool-capacity-signal/03-operating-model.webp" alt="Five operational checks for scope, timing, data quality, access, and action ownership"></picture></figure>

## The monitoring view I would build first

A first useful Power BI page does not need much:

- a pool selector;
- a UTC time-range selector;
- <code>vnodes_used</code> against <code>max_vnodes_available</code>;
- pressure markers;
- a visible cache-state indicator;
- a detail table of completed queries in the selected interval;
- current capacity and maximum resource percentage;
- an annotation for configuration changes.

The threshold should be treated as an investigation trigger, not an automatic resize rule. Microsoft uses 90% in its correlation example, but the operating threshold should reflect the workload, acceptable latency, recurrence, and response time of the team that owns the pool.

The result is a better first conversation. Instead of "the warehouse was slow, should we buy more capacity?", the team can say "the SELECT pool ran at 94% for 32 minutes, cache vnodes were not included, and these four statements overlapped the affected refresh."

That is actionable evidence.

## Sources

- [Understand how much compute your SQL pools use with SQL Pool Insights (Generally Available)](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Understand-how-much-compute-your-SQL-pools-use-with-SQL-Pool/ba-p/5449414)
- [Query Insights in Microsoft Fabric Data Warehouse](https://learn.microsoft.com/en-us/fabric/data-warehouse/query-insights)
- [queryinsights.sql_pool_insights Transact-SQL reference](https://learn.microsoft.com/en-us/sql/relational-databases/system-views/queryinsights-sql-pool-insights-transact-sql?view=fabric)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
