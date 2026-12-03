---
layout: post
title: "The Fabric Upgrade That Makes Lakehouse SQL Fresh in Seconds"
date: 2026-12-03
description: A practical migration playbook for moving existing Fabric SQL analytics endpoints to the new metadata sync without treating a partial upgrade as success.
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

Microsoft Fabric's new metadata sync for SQL analytics endpoints is generally available. New endpoints use it by default. Existing endpoints now have a preview upgrade path with a read-only assessment, a controlled upgrade, and a result for every table.

The headline benefit is simple: lakehouse data can become queryable through T-SQL within seconds. If a query reaches a stale table before the background refresh does, the endpoint refreshes that table at query time.

That can remove routine metadata-refresh calls from data pipelines. It also enables per-table sync status, full `varchar(max)` support, V2 checkpoints, and time travel.

The migration needs more care than the feature announcement suggests. A workspace can contain both legacy and new endpoints. An upgrade can partially succeed. In that state, the endpoint reports V2 while some tables remain on legacy sync and do not refresh automatically.

I would treat this as a table-level migration, not an endpoint toggle.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-sql-metadata-sync-upgrade/01-upgrade-path-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-sql-metadata-sync-upgrade/01-upgrade-path.webp" alt="Four-stage upgrade path for moving an existing Fabric SQL analytics endpoint to new metadata sync"></picture></figure>

## Start with an endpoint inventory

The workspace setting affects endpoints created after the setting is enabled. It does not convert the endpoints already serving reports, notebooks, SQL clients, or downstream applications.

For each existing endpoint, record:

- workspace and endpoint identifiers;
- current metadata sync version;
- the reports, notebooks, apps, and pipelines that depend on it;
- existing refresh API or stored procedure calls;
- table count, shortcut paths, and current sync failures;
- an owner and a maintenance window.

The new status API makes this inventory automatable. It returns the sync version, whether an upgrade is running, the previous result, and tables that failed.

This is also the point to find pipeline steps that call the refresh API after every load. Do not remove them yet. Mark them as candidates and preserve the current behavior until the endpoint and every required table pass validation.

## Use the preflight as a repair backlog

The preflight API is read-only. It evaluates every table without changing the endpoint and reports eligible tables, blockers, and suggested corrections.

Microsoft calls out several common blockers:

- multi-part checkpoints;
- more than 1,000 commits since the last checkpoint;
- column mapping by ID;
- broken paths or shortcuts;
- tables that already fail to sync under the legacy architecture.

A clean HTTP response is not the acceptance criterion. The useful output is the table list. Every business-critical table should be eligible, or its exclusion should be explicit and owned.

Run the assessment, fix the table health or path issue, and run it again. Keep both results. They show what changed and stop the migration from becoming a one-time portal exercise that nobody can reproduce.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-sql-metadata-sync-upgrade/02-result-model-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-sql-metadata-sync-upgrade/02-result-model.webp" alt="Result model for succeeded, partially succeeded, and failed Fabric metadata sync upgrades"></picture></figure>

## Plan for partial success

The upgrade is a long-running operation. Send one request per endpoint and track it to completion. A busy endpoint can return `LockConflict`, so parallel retries against the same endpoint are a bad recovery strategy.

The final state matters:

| Result | Endpoint version | What to do |
| --- | --- | --- |
| `Succeeded` | V2 | Validate every required table and downstream workload |
| `PartiallySucceeded` | V2 | Fix failed tables, rerun the same upgrade, validate again |
| `Failed` | V1 | Keep legacy behavior, correct blockers, repeat preflight |

Partial success is the state that deserves the most attention. Tables already converted stay on V2. Failed tables remain on legacy sync and do not sync automatically. A green endpoint-level version is therefore not enough.

Build the release decision from the per-table result. If one failed table feeds the executive revenue report, the migration is not complete.

## Validate freshness with evidence

After the upgrade, query `sys.dm_db_external_tables_log_status`. The DMV exposes the last update time, latest Delta log version, latest checkpoint version, and whether the last attempt was blocked.

I would use a small acceptance pack for each endpoint:

1. Append a known row to a Delta table.
2. Query it through the SQL analytics endpoint and record time to visibility.
3. Add a column in a controlled test table and verify schema visibility.
4. Confirm the DMV advances to the expected log and checkpoint versions.
5. Run the downstream report, notebook, or application with its normal identity.
6. Exercise one known blocked or unhealthy table and confirm monitoring catches it.

The negative test matters. Monitoring that only proves a healthy table is current does not prove the team will notice the next blocked checkpoint.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-sql-metadata-sync-upgrade/03-release-evidence-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-sql-metadata-sync-upgrade/03-release-evidence.webp" alt="Five-part evidence pack for releasing a Fabric SQL analytics endpoint after metadata sync upgrade"></picture></figure>

## Remove refresh steps last

Once every required table and downstream path passes, simplify the pipeline.

Routine calls to the Refresh SQL analytics endpoint metadata API are no longer needed for tables on new metadata sync. Keep explicit refreshes only where the workflow really requires immediate coordination:

- use `sys.sp_dw_refresh_ext_table` for one table's data;
- use the REST API with the `tables` parameter for targeted schema changes;
- keep the downstream start condition explicit when seconds still matter.

Then run the full pipeline again. Confirm the report sees the current load without the removed refresh step, and keep the old pipeline version available for rollback.

This sequence is slower than deleting every refresh call after reading the announcement. It is also much safer.

## The practical payoff

New metadata sync closes a real operational gap between Delta tables in OneLake and their T-SQL consumers. Teams get faster visibility, query-time freshness, better status evidence, and fewer pipeline steps that exist only to keep the SQL catalog current.

The upgrade APIs make the migration manageable because they separate assessment from change and report results per table.

Use that granularity. Inventory the endpoints. Repair the tables. Upgrade in a window. Validate freshness and downstream behavior. Remove the old refresh steps only after the evidence is complete.

That is how a platform improvement becomes a reliable production change.

## Sources

- [Upgrade existing SQL analytics endpoints with the new metadata sync upgrade APIs (Preview)](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Upgrade-existing-SQL-analytics-endpoints-with-the-new-metadata/ba-p/5446936)
- [New metadata sync on SQL analytics endpoint (Generally Available)](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/New-metadata-sync-on-SQL-analytics-endpoint-Generally-Available/ba-p/5446933)
- [SQL analytics endpoint metadata sync](https://learn.microsoft.com/en-us/fabric/data-engineering/sql-analytics-endpoint-metadata-sync)
- [Get SQL Endpoint Metadata Sync Migration Status](https://learn.microsoft.com/en-us/rest/api/fabric/sqlendpoint/items/get-sql-endpoint-metadata-sync-migration-status)
- [Preflight SQL Endpoint Metadata Sync Upgrade](https://learn.microsoft.com/en-us/rest/api/fabric/sqlendpoint/items/preflight-sql-endpoint-metadata-sync-upgrade)
- [Upgrade SQL Endpoint Metadata Sync](https://learn.microsoft.com/en-us/rest/api/fabric/sqlendpoint/items/upgrade-sql-endpoint-metadata-sync)
- [Monitor external table log status](https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-db-external-tables-log-status-transact-sql?view=fabric)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
