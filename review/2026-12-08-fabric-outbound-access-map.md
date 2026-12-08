---
layout: post
title: "The Fabric Outbound Access Map Worth Building Now"
date: 2026-12-08
description: A practical guide to turning Microsoft Fabric Outbound Access Protection into a workload-by-workload connection inventory, exception model, and release test.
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

Microsoft Fabric just expanded Workspace Outbound Access Protection across more of the platform.

Real-Time Intelligence and Graph coverage are generally available. Mirrored Catalog items and Snowflake databases are in preview. The RTI scope includes Eventhouse, KQL Queryset, Activator, Real-Time Dashboard, and Fabric Maps.

That is useful coverage, but the feature list is not the security design.

The practical design is an outbound access map: which Fabric item initiates the connection, which workspace policy controls it, which destination is approved, who owns the exception, and how the team proves that another destination remains blocked.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-outbound-access-map/01-control-path-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-outbound-access-map/01-control-path.webp" alt="Four-stage Fabric outbound access path from item origin through workspace policy and approved route to release evidence"></picture></figure>

## Start with the connection, not the checkbox

OAP applies at the workspace boundary. When it is enabled, supported outbound connections are restricted unless the required route is allowed through the supported configuration mechanism.

The control becomes useful when the team can answer five questions for each connection:

1. Which item starts the outbound request?
2. Which workspace owns the policy decision?
3. Which connector or destination is required?
4. Which identity and permissions are involved?
5. What proves the approved path works and an unapproved path does not?

A workspace can contain several outbound behaviors. An Eventhouse can reach another Fabric item. Activator can invoke supported actions or notifications. A semantic model can connect to a source. A report can query a model in another workspace. A mirrored database can connect to an external system.

Those paths should not be collapsed into one statement such as "OAP is enabled." Each one needs its own owner, exception, and evidence.

## Coverage is now broader, but maturity still matters

Microsoft's December 8 announcement groups several workloads under the same expansion. Their maturity levels are different.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-outbound-access-map/02-coverage-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-outbound-access-map/02-coverage.webp" alt="Coverage cards separating generally available Real-Time Intelligence and Graph protection from preview Mirrored Catalog and Snowflake support"></picture></figure>

### Real-Time Intelligence and Fabric Maps

OAP for Real-Time Intelligence is generally available across Eventhouse, KQL Queryset, Activator, and Real-Time Dashboard. Fabric Maps is included in the expanded RTI coverage described by Microsoft.

This matters because RTI does more than read data. It can process streams, run queries, render operational dashboards, and trigger supported actions. The outbound inventory should include both data connections and action destinations.

For Eventhouse, Microsoft gives the example of approved connections to cross-workspace Fabric items such as a Lakehouse, Eventstream, or another Eventhouse. That is a useful reminder that an outbound route can remain inside Fabric and still cross a workspace policy boundary.

### Graph

OAP for Graph is generally available. Supported Graph outbound connections can now follow the same workspace-level restriction model.

The operating question is not whether Graph has OAP support. It is which source and destination relationships the Graph workload actually needs, and whether those routes are recorded and tested.

### Mirrored Catalogs and Snowflake databases

OAP support for Mirrored Catalog items and Snowflake databases is in preview.

Preview should change the rollout lane. Use a controlled workspace, document supported connection types and current limitations, keep a rollback path, and recheck the documentation before moving the pattern into a production standard.

GA and preview can appear in the same architecture. They should not share the same readiness claim.

## Build a workload-by-workload access map

A useful inventory can stay small. One row per outbound path is enough:

| Field | What to record |
|---|---|
| Workspace | Policy boundary and workspace owner |
| Fabric item | Eventhouse, KQL Queryset, Activator, Graph, model, report, or database |
| Connection purpose | The business or operational reason for the route |
| Destination | Exact approved resource or supported destination class |
| Identity | Connection identity and required permission |
| Maturity | GA, preview, unsupported, or unknown |
| Exception owner | Person responsible for approval and review |
| Positive test | Expected connection that must succeed |
| Negative test | Unapproved destination that must remain blocked |
| Review date | Date to remove, renew, or revalidate the route |

The negative test is important. A successful connection only proves that access exists. It does not prove that the workspace boundary rejects a route that was not approved.

## Treat cross-workspace paths as two policy decisions

Power BI already shows why the map matters.

An interactive report in one workspace can query a semantic model in another workspace. The report workspace controls whether that cross-workspace model connection is allowed. If the model then connects to a data source, the model workspace controls that second outbound path.

Allowing the first path does not allow the second one.

The same reasoning is useful across Fabric: identify every policy boundary the request crosses. Do not assume that one exception grants an end-to-end route.

This also makes failures easier to diagnose. The team can ask which boundary rejected the request instead of treating the whole data path as one connection.

## Use a release contract, not a one-time setup

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-outbound-access-map/03-rollout-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-outbound-access-map/03-rollout.webp" alt="Six-step Fabric outbound access rollout covering inventory, classification, design, testing, observation, and review"></picture></figure>

I would roll this out in six steps.

### 1. Inventory

List current Fabric items, their outbound connectors and destinations, the connection identities, and the owners. Include actions and notifications, not only data reads.

### 2. Classify

Mark the OAP status for each workload and connection as GA, preview, unsupported, or unknown. Do not infer support from another artifact in the same workload.

### 3. Design

Create the narrowest supported rule for each required route. Record the business purpose and expiry or review date beside the rule.

### 4. Test

Run the normal workload through the approved path. Then test one route that should be denied. Capture the result, timestamp, item, workspace, and policy state.

### 5. Observe

Add OAP failures to the operational runbook. The record should identify the rejected connection, the owning team, and whether the correct response is a configuration fix, a new exception request, or no change.

### 6. Review

Remove stale exceptions. Revalidate preview workloads after service updates. Re-run the positive and negative tests when an item changes destination, identity, workspace, or deployment stage.

## A practical pilot

Choose one workspace with a small but representative set of connections.

For an RTI pilot, that might include an Eventhouse query, an Activator action, a Real-Time Dashboard, and one cross-workspace destination. For a Power BI pilot, it might include one report-to-model route and one model-to-source route.

The pilot passes when:

- every required route has an owner and purpose;
- GA and preview paths are labeled correctly;
- approved connections succeed;
- at least one unapproved connection is blocked;
- the team can identify which workspace policy made the decision;
- failures produce enough evidence for the owner to act;
- stale exceptions have a removal date.

This is the opportunity in the expanded OAP coverage. Fabric teams can move from isolated security settings toward one repeatable outbound access contract across analytics, real-time, graph, and database workloads.

The best first artifact is not another architecture diagram. It is the access map the operations and security teams can actually test.

{% include yt-embed.html id="-dYfZbnaf30" title="Fabric Eventhouse and KQL for Beginners: Step by Step" duration="13:14" kicker="Related PBI 101 walkthrough" %}

## Sources

- [Strengthening security in Microsoft Fabric: Outbound Access Protection expands to more workloads](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Strengthening-security-in-Microsoft-Fabric-Outbound-Access/ba-p/5454801)
- [Workspace outbound access protection overview](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-access-protection-overview)
- [Workspace outbound access protection for Eventhouse](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-access-protection-eventhouse)
- [Workspace outbound access protection for Graph](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-access-protection-graph)
- [Workspace outbound access protection for Mirrored Catalogs and Snowflake Database](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-access-protection-mirrored-catalogs-snowflake-database)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
