---
layout: post
title: "The Two Monitoring Tables That Make Fabric RTI Operations Easier"
date: 2026-12-01
description: A practical evidence model for monitoring KQL querysets and Real-Time Dashboards without confusing item activity, query performance, and user engagement.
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

Fabric Real-Time Intelligence now has two useful workspace-monitoring tables for KQL querysets and Real-Time Dashboards:

- `QuerysetOperationLogs`
- `RealTimeDashboardOperationLogs`

They give operators an evidence trail for item activity. You can see the item, operation, status, principal, timing, failure details, and investigation identifiers when those fields are populated.

The important part is knowing what the tables do not prove.

They are not query-performance logs. They do not measure viewing duration or distinct viewers. A high operation count is not an adoption metric, and a successful dashboard operation does not prove that every tile rendered quickly.

Used with the right boundaries, these tables can shorten an investigation. Used without those boundaries, they can produce confident answers to the wrong question.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-rti-monitoring-evidence/01-evidence-lanes-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-rti-monitoring-evidence/01-evidence-lanes.webp" alt="Three monitoring evidence lanes for KQL querysets, Real-Time Dashboards, and Eventhouse query execution"></picture></figure>

{% include yt-embed.html id="SFLM0AAo1ks" title="Fabric Real-Time Dashboard for Beginners: Step by Step" duration="13:15" kicker="Related PBI 101 walkthrough" %}

## Start with the question, not the table

The first monitoring decision is simple: what are you trying to prove?

| Question | Best evidence |
| --- | --- |
| Who performed an operation on a KQL queryset? | `QuerysetOperationLogs` |
| Which Real-Time Dashboard operation failed? | `RealTimeDashboardOperationLogs` |
| Which KQL statement ran slowly? | Eventhouse query logs |
| How long did a user view a dashboard? | Not provided by these operation tables |
| How many distinct users adopted the dashboard? | Not provided by operation counts |

That separation matters during incidents. If a user says a dashboard was slow, the dashboard operation log can help identify the item, status, principal, and related operation IDs. It cannot replace query-execution evidence from the Eventhouse source.

The fastest investigation usually carries the same time window, item identity, and operation context into the next evidence source.

## What the two tables give you

Both tables include a useful common core:

- UTC timestamp and operation start or end time, when populated;
- operation name and completion status;
- item, workspace, and capacity identity;
- executing principal information, when populated;
- duration and failure reason, when populated;
- `OperationId` and `CorrelationId` for follow-up investigation.

The dashboard table also includes `TileCount`, `DataSourceCount`, and `PageCount` when available. Those fields describe the item involved in the operation. They still do not measure tile rendering performance or viewing duration.

Microsoft also notes that fields are not guaranteed to be populated in every record. Build KQL and alert logic that tolerates missing values. A blank `FailureReason` should not break the monitoring query or be treated as proof that no failure occurred.

## Enable collection before you need the evidence

Workspace monitoring does not backfill earlier activity. Collection begins after monitoring is configured and data collection is turned on.

That turns setup timing into an operational decision. If the team waits for an incident, the exact history it wants may not exist.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-rti-monitoring-evidence/02-evidence-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-rti-monitoring-evidence/02-evidence-flow.webp" alt="Flow from enabling Fabric workspace monitoring to collecting, triaging, and routing Real-Time Intelligence evidence"></picture></figure>

A practical setup sequence is:

1. Configure workspace monitoring for the workspace that contains the querysets and dashboards.
2. Confirm that the intended operator can query the destination monitoring KQL database.
3. Perform one known operation on a test queryset and one on a test dashboard.
4. Verify that each record lands in the expected table with the correct item and status.
5. Record the default retention window and decide whether 30 days is enough.

Workspace Contributors can query the monitoring item. Other users need shared access. That access boundary should be part of the runbook because monitoring data contains identity and operational details.

## Use small KQL queries with clear intent

Start with a narrow time window and only the fields needed for triage.

```kusto
QuerysetOperationLogs
| where Timestamp >= ago(24h)
| project Timestamp, OperationName, ItemName, ItemId,
          Status, ExecutingPrincipalId, OperationId, CorrelationId
| order by Timestamp desc
```

For dashboards, use the same structure against `RealTimeDashboardOperationLogs`:

```kusto
RealTimeDashboardOperationLogs
| where Timestamp >= ago(24h)
| where Status != "Succeeded"
| project Timestamp, ItemName, ItemId, Status, FailureReason,
          OperationId, CorrelationId, TileCount, DataSourceCount
| order by Timestamp desc
```

Do not turn this into one giant monitoring query too early. Keep three views:

1. recent operations for normal activity;
2. failed or incomplete operations for triage;
3. one-item history for investigation.

That structure is easier to validate and easier to hand to an on-call operator.

## Build a handoff between item and query evidence

A useful Real-Time Intelligence runbook separates ownership:

- **Item owner:** confirms the queryset or dashboard definition, permissions, and recent item changes.
- **Eventhouse owner:** checks query execution, data availability, and performance evidence.
- **Workspace operator:** confirms monitoring collection, retention, access, and incident identifiers.

For each incident, retain the UTC time window, `ItemId`, `OperationId`, and `CorrelationId` when available. Then record which evidence source answered the question.

This avoids a common failure mode: someone sees a completed dashboard operation and closes a query-performance investigation without checking the query path.

## A compact acceptance test

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-rti-monitoring-evidence/03-acceptance-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-rti-monitoring-evidence/03-acceptance.webp" alt="Five acceptance checks for a trusted Fabric Real-Time Intelligence monitoring setup"></picture></figure>

Before treating the logs as production evidence, I would require this test:

1. Create a test KQL queryset and Real-Time Dashboard in the monitored workspace.
2. Perform a known successful operation on each item.
3. Trigger a safe, controlled failure that should produce a failed status.
4. Confirm the item name, item ID, principal, status, and timestamps.
5. Confirm that `OperationId`, `CorrelationId`, and `FailureReason` are retained when populated.
6. Run a real KQL statement and verify that query-execution evidence is investigated separately.
7. Test access with the operator role that will use the logs during an incident.
8. Document the retention setting and any export requirement.

The acceptance result should say what each table proves and where the investigation continues next.

## The practical takeaway

The two new RTI monitoring guides make item activity easier to inspect because querysets and dashboards now have explicit operation-log schemas and working KQL examples.

The larger win is an evidence model that stays honest.

Use workspace monitoring for item operations. Use Eventhouse query logs for query execution. Use another source for adoption or viewing behavior. Connect the evidence with the same item, time window, and investigation identifiers.

That is enough to turn a vague report that "the dashboard was slow" into a shorter, testable investigation.

## Sources

- [Monitor KQL querysets with workspace monitoring](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/monitor-kql-querysets-with-workspace-monitoring)
- [Monitor Real-Time Dashboards with workspace monitoring](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/monitor-real-time-dashboards-with-workspace-monitoring)
- [Workspace monitoring overview](https://learn.microsoft.com/en-us/fabric/fundamentals/workspace-monitoring-overview)
- [MicrosoftDocs update adding the two RTI monitoring guides](https://github.com/MicrosoftDocs/fabric-docs/commit/ad689e4b20135fffb290742aec05e6dc2398bfbb)
- [Fabric November 2026 Feature Summary](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Fabric-November-2026-Feature-Summary/ba-p/5414311)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
