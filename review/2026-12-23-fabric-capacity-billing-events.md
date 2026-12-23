---
layout: post
title: "The Fabric Event Model That Makes Capacity Billing Traceable"
date: 2026-12-23
description: A practical Microsoft Fabric pattern for using capacity operation event schema 1.2 to trace billing paths back to workspaces, items, operations, and identities.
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

Fabric capacity operation events can now identify the billing path behind an individual operation.

Schema version 1.2 adds two fields:

- <code>billingMode</code>, which identifies <code>Capacity</code> or <code>OnDemand</code>;
- <code>billingCategory</code>, which groups the operation for billing attribution.

That sounds like a small schema update. It closes a much larger operating gap.

A capacity summary can tell you that on-demand usage exists in a category. The operation stream can now take you from that category to the workspace, item, operation, identity, CU consumption, duration, status, and throttling delay that produced it.

The catch is that schema version 1.1 events can still appear, and they do not carry those billing fields. A consumer that treats every missing value as provisioned capacity will produce a clean dashboard and the wrong answer.

The useful pattern is simple: preserve the event version, keep unknown values honest, and correlate summary and operation events without flattening their different time windows.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-capacity-billing-events/01-signal-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-capacity-billing-events/01-signal.webp" alt="Comparison of Fabric capacity summary events and per-operation events for billing analysis"></picture></figure>

{% include yt-embed.html id="p1v7tNulW38" title="Microsoft Fabric Eventstream for Beginners: Step by Step" duration="13:43" kicker="Related PBI 101 walkthrough" %}

## Start with the question each event can answer

Fabric exposes capacity signals at different levels.

Summary events are useful for detecting the shape of consumption. The on-demand summary reports usage by billing category. This is the right level for questions such as:

- Which category is growing?
- When did on-demand usage appear?
- Which capacity needs investigation?

Operation events are the drill-down layer. Each event represents a distinct operation rather than a time-window aggregate. The event includes fields such as:

- capacity, workspace, and item IDs;
- item type and operation name;
- CU consumption and duration;
- status and throttling delay;
- operation ID;
- identity type and value;
- billing mode and category in schema version 1.2.

This is the right level for a different question:

**Which operation produced the usage?**

Do not force both event types into one grain. Keep a summary table for category trends and an operation table for attribution. Connect them when an investigation needs detail.

## Treat the schema version as data

The top-level <code>dataschemaversion</code> field is part of the business meaning of the event.

In version 1.2, <code>billingMode</code> can identify the provisioned capacity path or on-demand billing. <code>billingCategory</code> carries the billing grouping assigned to the operation.

Version 1.1 has neither field.

That creates three valid states for a consumer:

1. <code>Capacity</code>
2. <code>OnDemand</code>
3. <code>Unknown</code>

Unknown is not a data-quality failure. It is the truthful result for an older event or a value the consumer does not recognize.

A safe classification rule looks like this:

<pre><code>if dataschemaversion supports billing attribution
   and billingMode is recognized:
       use the emitted billingMode
else:
       billingMode = Unknown</code></pre>

Do not replace missing <code>billingMode</code> with <code>Capacity</code>.

Do not infer it from <code>capacitySku</code>. Microsoft explicitly documents that both F0 and base capacities can produce on-demand usage in a hybrid consumption model.

Do not turn <code>billingCategory</code> into a fixed code list either. Categories can be added, split, or combined as workloads evolve. Store the observed value, surface new values, and let the semantic layer group known categories without rejecting the rest.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-capacity-billing-events/02-contract-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-capacity-billing-events/02-contract.webp" alt="Schema-safe processing flow for Fabric capacity operation event versions 1.1 and 1.2"></picture></figure>

## Correlate on-demand summaries to operations

Microsoft documents a direct investigation path.

Start with an <code>OnDemandSummary</code> event. It identifies usage by capacity and billing category.

Then filter capacity operation events to <code>billingMode = OnDemand</code>.

Match the two streams by <code>capacityId</code> and <code>billingCategory</code>.

This narrows the operation set to the workloads behind that category.

The time boundary still matters. Summary and operation events can describe different window shapes. Preserve <code>windowStartTime</code>, <code>windowEndTime</code>, <code>operationStartTime</code>, and <code>consumptionStartTime</code> rather than joining on a date label alone.

I would keep four checks in the correlation query:

- the same <code>capacityId</code>;
- the same <code>billingCategory</code>;
- <code>billingMode = OnDemand</code>;
- an operation or consumption timestamp inside the investigation window.

The result can then be grouped by workspace, item, operation name, identity, status, or CU consumption.

This is where the event model becomes operationally useful. A billing category stops being an isolated total and becomes a path to the exact Fabric activity behind it.

## Keep the raw event beside the model

Capacity event schemas will continue to evolve.

A production design should retain the raw event, then project a curated operation table from it. That gives you two advantages:

- new fields are not discarded before the model knows about them;
- historical events can be replayed after the parser or semantic model changes.

A practical operation table might include:

| Field group | Recommended columns |
|---|---|
| Event contract | id, type, time, dataschemaversion |
| Capacity | capacityId, capacityName, capacitySku, activationId |
| Ownership | workspaceId, itemId, itemKind, identityType, identityValue |
| Operation | operationId, operationName, status, utilizationType |
| Consumption | capacityUnitMs, durationMs, throttlingDelayMs |
| Billing | billingMode, billingCategory, classification status |
| Time | operationStartTime, consumptionStartTime, windowStartTime, windowEndTime |

The classification status is worth adding even though it is not emitted by Fabric. Values such as <code>Recognized</code>, <code>LegacySchema</code>, and <code>UnrecognizedValue</code> make the consumer's decision visible.

That is better than silently changing the source event.

## Build the stream for investigation, not only collection

The Eventstream source can capture capacity operation events for a capacity where the user is a capacity admin.

The consumer item must be in the same region as the event source. The connector can route data to an Eventhouse for history or to Activator for alerts. Filters can be applied on fields shared by the selected event types.

There is also a current delivery constraint: the capacity operation event source does not support Eventstream Git integration or deployment pipelines.

That changes the release checklist. The configuration needs evidence outside the normal CI/CD path:

- selected capacity;
- source and destination names;
- active filters;
- destination table or alert;
- screenshot or export of the configuration;
- one captured version 1.1 event when available;
- one captured version 1.2 event;
- proof that unknown values remain queryable.

If the source is recreated manually in another workspace, treat the configuration as a release artifact even if the platform cannot yet move it through Git.

## Test the failure paths

A working event preview proves that events arrive. It does not prove that the billing model is correct.

I would test at least these cases:

### Version 1.2, provisioned path

The event lands as <code>Capacity</code>, with the category preserved.

### Version 1.2, on-demand path

The event lands as <code>OnDemand</code>, correlates to the matching summary category, and retains the operation details.

### Version 1.1

The event lands as <code>Unknown</code>, not <code>Capacity</code>.

### New category

The event is accepted, the original category is preserved, and the monitoring layer flags it for semantic review.

### Unrecognized billing mode

The event is accepted as unknown and does not disappear from the report.

### Capacity pause and restart

The stable <code>capacityId</code> remains available while <code>activationId</code> changes, so an investigation can distinguish activation periods.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-capacity-billing-events/03-acceptance-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-capacity-billing-events/03-acceptance.webp" alt="Five production acceptance checks for a Fabric capacity billing eventstream"></picture></figure>

## The practical payoff

Capacity management often starts with a total and ends with a manual search across monitoring views.

Schema version 1.2 creates a better route.

Use summary events to find the billing category. Use operation events to identify the workspace, item, workload, identity, and operation behind it. Keep the event version in the model so older records remain honest. Preserve unknown values so a schema change becomes visible instead of becoming a false classification.

This turns capacity billing telemetry into an investigation path.

The important design choice is not the dashboard layout. It is the event contract underneath it.

## Sources

- [Explore Fabric capacity operation events](https://learn.microsoft.com/en-us/fabric/real-time-hub/explore-fabric-capacity-operation-events)
- [Add Fabric capacity operation events to an eventstream](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/add-source-fabric-capacity-operation-events)
- [Add Fabric capacity overview events to an eventstream](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/add-source-fabric-capacity-overview-events)
- [Capacity consumption for Fabric eventstreams](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/monitor-capacity-consumption)
- [MicrosoftDocs change for capacity operation events and billing attribution](https://github.com/MicrosoftDocs/fabric-docs/commit/9e2dccd5ba8e3ee4d3284e5dd05c196f543b688b)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
