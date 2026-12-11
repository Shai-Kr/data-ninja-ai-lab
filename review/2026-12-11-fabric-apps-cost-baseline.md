---
layout: post
title: "Plan Fabric App Costs Before the New Meters Start"
date: 2026-12-11
description: A practical Fabric Apps cost baseline covering site hosting, telemetry, SQL Database, GraphQL, User Data Functions, and OneLake before new billing dates arrive.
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

Fabric Apps now has a much clearer cost model, and two dates deserve attention.

Application telemetry starts billing on **January 1, 2027**. Site hosting starts billing on **February 1, 2027**. Until each start date, that meter has no additional charge. The existing charges behind SQL Database, GraphQL, User Data Functions, and OneLake continue.

This gives teams a useful window to measure real application behavior before those new meters affect capacity.

The wrong response is to guess a monthly number from one demo. A Fabric App is made of several services, and each service responds to a different usage pattern. Frontend traffic, telemetry volume, database activity, API calls, function execution, and file operations should not be collapsed into one vague estimate.

Build a baseline by meter. Then connect each meter to a technical control and an owner.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-apps-cost-baseline/01-meters-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-apps-cost-baseline/01-meters.webp" alt="Six service categories that contribute to Fabric Apps capacity usage"></picture></figure>

{% include yt-embed.html id="ueqCxFe_tI8" title="Fabric Apps: Save Data from Your App, with Permissions" duration="12:04" kicker="Related PBI 101 walkthrough" %}

## The app is one product, but the bill has several parts

Microsoft's current pricing guidance lists six service areas behind a capacity-backed Fabric App:

- **SQL Database** for database compute and operations;
- **GraphQL API** for API requests;
- **Fabric User Data Functions** for backend function execution;
- **OneLake** for static-content storage and read/write operations;
- **site hosting** for frontend requests and data transferred;
- **telemetry** for Application Insights ingestion when application telemetry is enabled.

That distinction matters because the useful optimization is different for each area.

A large JavaScript bundle increases hosting delivery. A noisy diagnostic event increases telemetry ingestion. An inefficient query increases database compute. A chatty frontend can increase GraphQL traffic. A backend loop can increase function execution. Treating all of that as “the app used too many CUs” does not tell the team what to change.

The Capacity Metrics app is where Microsoft says to monitor usage per item and operation. That should become part of the application review, not something checked only after capacity pressure appears.

## Two new meters, two start dates

The dates are not the same.

**January 1, 2027:** the Fabric App telemetry meter starts billing for Application Insights data ingestion. Microsoft states that telemetry queries have no additional charge and that this meter does not apply to the built-in App Metrics charts.

**February 1, 2027:** site-hosting meters start billing for requests to static content and the volume of content delivered in GB.

Site hosting is also separate from OneLake storage and OneLake operations. Storing a frontend file, writing it during deployment, and serving it to users are different activities.

That separation is good. It gives engineering teams a cleaner way to connect capacity usage to application behavior. It also means the baseline needs more than one total.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-apps-cost-baseline/02-timeline-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-apps-cost-baseline/02-timeline.webp" alt="Timeline for measuring Fabric Apps usage before telemetry and site hosting billing begins"></picture></figure>

## Build a baseline before changing anything

Start with a representative application and record at least two operating windows:

1. a normal business period;
2. a peak period with realistic concurrency and data volume.

For each window, capture:

- active users and sessions;
- frontend requests and data delivered;
- telemetry ingestion volume;
- GraphQL request volume;
- User Data Function executions and duration;
- SQL Database activity;
- OneLake reads, writes, and stored content;
- the Fabric App item and operation names shown in Capacity Metrics.

Do not use a developer test session as the forecast. Developer traffic often has more logging and fewer concurrent users. A public or broadly shared app can have the opposite profile: many frontend requests, repeated static-asset delivery, and short backend interactions.

The first useful output is not a perfect cost forecast. It is a meter map that shows which behavior drives each part of the workload.

## Give every meter a technical control

Once the baseline exists, connect the high-volume meters to changes the team can actually make.

For **site hosting**, inspect caching, asset size, compression, unused frontend bundles, and repeat downloads. The goal is not to make the UI minimal at any cost. It is to stop paying capacity for bytes that add no value.

For **telemetry**, decide which events help operate the app. Sample noisy success events, remove duplicate logs, keep correlation identifiers, and retain errors and latency evidence. Turning off telemetry to save capacity removes the evidence needed to support the app. Better instrumentation is the target.

For **GraphQL and functions**, look for repeated round trips, calls inside loops, large payloads, and work that can be batched. Track duration as well as count. Ten slow calls can matter more than hundreds of small ones.

For **SQL Database**, review the actual query pattern produced by the app. Indexing, filters, result size, and repeated polling still matter. The frontend should not turn a simple screen into a continuous database workload.

For **OneLake**, separate storage growth from operational reads and writes. Static files that change rarely should not be redeployed or rewritten unnecessarily.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-apps-cost-baseline/03-controls-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-apps-cost-baseline/03-controls.webp" alt="Cost controls for Fabric Apps hosting, telemetry, and backend services"></picture></figure>

## Use a small cost contract

I would keep one short table next to the app's operational documentation:

| Meter | Baseline | Threshold | Technical control | Owner | Review date |
| --- | ---: | ---: | --- | --- | --- |
| Site-hosting requests | measured value | agreed limit | caching and bundle review | frontend owner | date |
| Site-hosting delivery | measured GB | agreed limit | compression and asset policy | frontend owner | date |
| Telemetry ingestion | measured GB | agreed limit | sampling and event policy | app owner | date |
| GraphQL | measured operations | agreed limit | request batching | API owner | date |
| User Data Functions | measured operations | agreed limit | function and duration review | backend owner | date |
| SQL Database | measured CU signal | agreed limit | query review | data owner | date |

The exact thresholds depend on the app, capacity, audience, and business value. The structure should stay the same.

This turns capacity planning into an operating decision. If usage rises, the team knows whether growth is expected, which service changed, who owns the response, and when the assumption will be reviewed.

## A practical rollout plan

Before January 1:

1. enable only the telemetry the team will use;
2. run normal and peak tests;
3. capture telemetry ingestion and backend usage;
4. tune noisy instrumentation;
5. save the baseline and owner.

Before February 1:

1. measure frontend requests and delivery volume;
2. inspect the largest static assets;
3. test caching and repeat navigation;
4. confirm what OneLake stores versus what site hosting delivers;
5. set thresholds for requests and GB delivered.

Then review the full application in Capacity Metrics after a representative production period. The purpose is not to chase the smallest possible number. It is to understand what the product costs to operate and which engineering decision can change that number.

Fabric Apps is becoming a real application platform. A real application platform needs a cost model that engineering teams can observe and manage. Microsoft has now made the next billing steps explicit. The useful move is to use the remaining window to collect evidence.

## Sources

- [Pricing for Fabric Apps on capacity](https://learn.microsoft.com/en-us/fabric/apps/pricing)
- [MicrosoftDocs change documenting site-hosting and telemetry billing](https://github.com/MicrosoftDocs/fabric-docs/commit/fa3456f3dbab3f214b1bc7ac90659d6a6927abdb)
- [Fabric Apps documentation](https://learn.microsoft.com/en-us/fabric/apps/)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**<br>
Data, Microsoft Fabric, Power BI, and practical AI<br>
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
