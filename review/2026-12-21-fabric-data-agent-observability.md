---
layout: post
title: "The Observability Layer That Makes Fabric Data Agents Easier to Trust"
date: 2026-12-21
description: A practical release pattern for monitoring Microsoft Fabric data agents with Application Insights while keeping telemetry, access, privacy, and published endpoints under control.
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

Fabric data agents can now send telemetry to Azure Monitor Application Insights.

That sounds like a monitoring feature. The more useful interpretation is that Microsoft has exposed a real operating boundary for data agents: what the agent sends, where it is stored, who can read it, and which version of the agent produces the trace.

This is the difference between a demo that answers questions and a production service that can explain its own behavior.

The implementation is straightforward. The governance decision is not. Operational metadata is enabled at the tenant level by default. User-level usage data is off by default because it can include prompts, responses, generated queries, and underlying data.

I would design the telemetry contract before connecting the first agent.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-observability/01-data-boundary-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-observability/01-data-boundary.webp" alt="Comparison of operational metadata and user-level usage data for Fabric data agent observability"></picture></figure>

{% include yt-embed.html id="aBbjOcO4z0Y" title="Fabric Data Agent for Beginners: Step by Step" duration="14:16" kicker="Related PBI 101 walkthrough" %}

## Start with the telemetry boundary

Fabric uses two tenant settings.

The first allows operational metadata. It includes the data agent display name, data source names, reasoning step IDs, and conversation IDs. This is the safer starting point for health, routing, and reliability analysis.

The second allows user-level usage data. Microsoft also calls this trace data. It can include:

- user prompts and inputs;
- restated questions;
- agent responses and outputs;
- generated SQL, DAX, or KQL;
- underlying data used during the run.

That second tier can be extremely useful when an answer is wrong. It also creates a much larger privacy and access surface.

The important detail is that the agent has one **Send usage data** switch. If the tenant permits user-level usage data, enabling observability can include that content automatically. The agent creator does not choose metadata-only versus full trace inside the item.

That means the tenant setting is not background configuration. It is the effective data boundary for every enabled data agent in scope.

Before enabling user-level usage data, I would write down four decisions:

1. Which agent scenarios are allowed to send customer content?
2. Which Application Insights resource receives it?
3. Who can read the resource and its Log Analytics workspace?
4. What retention and residency requirements apply?

If those answers are missing, stay with operational metadata.

## Fabric permissions stop at the telemetry boundary

One of the strongest details in the new documentation is easy to miss: Fabric permissions do not carry over to telemetry stored in Azure.

A person with read access to the Application Insights resource can view the traces even if they cannot open the data agent or its underlying Fabric data sources. If user-level usage data is enabled, that reader might see prompts, responses, generated queries, and data values.

So the reader model needs its own review.

Use Azure roles such as Monitoring Reader or Log Analytics Reader for approved readers. If protected Log Analytics tables are involved, the reader might also need Privileged Monitoring Data Reader. Foundry access adds another requirement: the person needs both Application Insights read access and the Foundry User role or higher on the project.

Test both sides:

- an approved operator can see the expected trace;
- a Fabric user without Azure telemetry access cannot;
- an Azure reader who should not see customer content is denied.

A green agent run does not prove that the access model is right.

## The connection has two production constraints

The current preview uses an Application Insights instrumentation key. It does not support Microsoft Entra authentication for this connection.

If local authentication is disabled on the Application Insights resource, the Fabric data agent cannot export traces to it.

There is also a workspace networking constraint. If outbound access protection is enabled for the agent's workspace, the Application Insights connection cannot be added in the data agent settings, even when a data connection rule would otherwise allow it.

Those two limitations should be part of the architecture review, not discovered during rollout.

The decision is not simply “turn on observability.” It is whether the current authentication and outbound network model fit the workspace where the agent runs. If they do not, record the gap rather than weakening a security control to make the preview work.

## Save, republish, then prove the trace

The connection is created under **Manage connections and gateways** using values from the Application Insights connection string:

- ingestion endpoint;
- live endpoint;
- application ID;
- instrumentation key.

The agent creator then enables **Send usage data** under **Agent observability** and selects that connection.

Saving the connection updates only the draft.

If the data agent is already published, it must be published again before calls to the published endpoint use the new observability connection. This is a useful release boundary because draft tests and production tests are not the same thing.

I would validate both explicitly:

1. Ask a known question in the draft.
2. Confirm a new record appears in the Application Insights `dependencies` table.
3. Check the agent, conversation, reasoning step, and data source identifiers.
4. Publish the agent again.
5. Ask the same question through a published consumption channel.
6. Confirm the published run appears in the expected resource.

New telemetry can take a few minutes to appear. Tenant setting changes can take up to an hour. Put those delays into the runbook so a normal delay is not mistaken for a broken connection.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-observability/02-release-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-observability/02-release-flow.webp" alt="Release flow from Fabric tenant policy through Application Insights connection and agent publication to trace verification"></picture></figure>

## Foundry adds a useful trace view, not a second telemetry store

The same telemetry can be viewed in Microsoft Foundry when the Foundry project is connected to the same Application Insights resource.

The Fabric data agent is registered as an external agent. Foundry uses the Fabric data agent ID as the OpenTelemetry ID to match traces to the registration. It does not host or run the Fabric agent.

This creates a simple identity test:

- copy the agent ID from the Fabric URL;
- register the external agent in Foundry with that exact OpenTelemetry ID;
- confirm the Foundry project points to the same Application Insights resource;
- run the agent;
- verify the trace appears under the registered agent.

If the ID does not match, the trace can still exist in Application Insights while remaining invisible in Foundry. That is a mapping problem, not an ingestion problem.

This distinction matters during support. Check the telemetry store first, then the Foundry registration.

## What I would monitor first

Application Insights exposes the records in the `dependencies` table. A first dashboard does not need dozens of charts.

Start with questions operators can act on:

- How many agent runs produced traces today?
- Which agents or published channels are producing no telemetry?
- Which data sources are selected most often?
- Where do reasoning steps fail?
- How long does it take for traces to appear?
- Are draft and published runs going to the intended resource?
- Are full prompts and responses appearing when the tenant policy says they should not?

Use a small set of known-answer prompts as synthetic checks. For each one, record the expected data source, expected answer shape, and expected telemetry tier. Run them after an agent change, a tenant setting change, a connection change, or a republish.

Observability becomes useful when it can detect a release regression before a user reports a strange answer.

## A practical acceptance checklist

I would not mark the setup complete until five gates pass.

### 1. Data boundary

Confirm whether the tenant allows operational metadata only or user-level usage data. Inspect a real trace to verify the effective result.

### 2. Reader access

Test an approved Azure reader and a denied user. Review Log Analytics access and protected-table requirements.

### 3. Trace identity

Match the Fabric data agent ID, Application Insights resource, Foundry project, and OpenTelemetry registration.

### 4. Release state

Verify one draft run and one published run after republishing the agent.

### 5. Failure path

Test a missing trace, delayed tenant setting, invalid registration ID, unpublished draft change, and blocked export. Give each failure an owner and a clear next check.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-observability/03-production-gates-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-observability/03-production-gates.webp" alt="Five production acceptance gates for Fabric data agent observability"></picture></figure>

## The bigger opportunity

Data agents need more than answer quality tests.

They need an operating model that can show which version ran, which sources were used, which identity can inspect the evidence, and whether customer content crossed into the telemetry store.

Application Insights gives Fabric data agents a practical observability path. The current preview also exposes the decisions teams need to make around tenant policy, Azure roles, retention, residency, authentication, outbound access, and publication state.

That is a good thing.

Start with metadata. Prove the draft and published paths. Keep Azure reader access narrow. Add user-level trace data only when the investigation value is worth the privacy surface.

The goal is not to collect every prompt. It is to make the agent easier to operate and easier to trust.

## Sources

- [Monitor a Fabric data agent with Application Insights (preview)](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-application-insights)
- [Observability for Fabric data agents in Microsoft Foundry](https://learn.microsoft.com/en-us/fabric/data-science/fabric-data-agent-foundry-observability)
- [MicrosoftDocs change adding Application Insights observability](https://github.com/MicrosoftDocs/fabric-docs/commit/29054bb748c74786b292f45f16df09b2297bf2f3)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
