---
layout: post
title: "The Fabric Ontology Upgrade That Gives Your AI Agents a Stronger Base"
date: 2026-12-29
description: A practical five-step plan to move Fabric IQ ontology items from the old experience to the new one before March 31, 2027, without breaking the agents, dashboards and pipelines that depend on them.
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

If you built a Fabric IQ ontology early, you built it on what Microsoft now calls the **old experience**.

On December 29, 2026 Microsoft updated the ontology overview with a clear plan: the old experience retires on **March 31, 2027** (the date moved from January 31), and the page now spells out exactly what stops working on that day.

That is about 90 days. Enough time to do this properly, and a good reason to do it in January instead of the last week of March.

The upside is real. The new experience is where every ontology investment is going: keyless entity types, relationships without join tables, namespaces, inheritance, shared properties, DAX measures from your semantic models as metrics, a proposal-first ontology agent, and a .NET SDK that only works with new-experience items.

The copy itself is one button. The work is everything that points at the old item.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-ontology-new-experience/01-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-ontology-new-experience/01-flow.webp" alt="Five migration moves: inventory old items, create a copy, reconnect consumers, rebuild rules and alerts, remove the original"></picture></figure>

## What changed in the docs

The update to the ontology overview added three things worth reading slowly:

- **A firm target date.** Plan to finish the migration and remove the old item by March 31, 2027.
- **What happens at retirement.** The item cannot be edited or used in connected applications. REST calls such as `Get Item`, `Get Definition` and `Update Definition` fail with `OntologyGen1Retired`. Deployment pipelines fail when they try to read, update, restore or redeploy a retired item, and redeploying the old definition does not bring it back.
- **The escape hatches.** If something blocks you, ask Microsoft Support for an extension **before** the date. After retirement, Support can recover an item temporarily, with three months to finish.

One detail is easy to miss: you can no longer create old-experience items in the Fabric UI, but the docs say you **still can through the ontology APIs and CI/CD**. A deployment pipeline or a script written last summer may still be producing old items today.

## Step 1: Inventory every old item and what uses it

Start with a list, not with the copy button.

For each old-experience ontology item, write down:

- the workspace and the owner;
- the agents that use it as context;
- the Real-Time Dashboards or other experiences bound to it;
- the deployment pipelines, Git integrations and scripts that read or deploy its definition;
- the rules that drive Activator alerts.

The last two are the ones teams forget. An agent connection is visible in the UI. A pipeline stage that deploys the ontology to test and prod is not something anyone looks at until it fails.

## Step 2: Create the copy and keep the original

Each old item shows a banner with an in-product action to create a copy in the new experience. The copy is a **separate item**, and the original stays untouched.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-ontology-new-experience/02-compare-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-ontology-new-experience/02-compare.webp" alt="The copy carries entity types, properties and bindings, and relationship types; you re-create agent, dashboard and pipeline connections plus rules and Activator alerts"></picture></figure>

According to the docs, the copy brings over:

- entity types;
- properties and their bindings;
- relationship types.

It does not move the wiring around the model. The new item has its own identity, so anything that references the old item keeps referencing the old item until you change it.

That is also the good news. Because the original stays in place, you can build and test the new item next to it without a cutover weekend.

## Step 3: Reconnect every consumer

Go back to the list from step 1 and repoint each consumer:

1. **Agents.** Switch the ontology source, then ask the same five or six business questions you used when you first validated the agent. Compare the answers, not just whether it responds.
2. **Dashboards.** Rebind and check that the entity views and relationships still render the way users expect.
3. **Deployment pipelines.** Replace the old item in every stage and run a full deployment to a test workspace. A pipeline that still carries the old item is exactly what breaks on March 31.

If you want this step to be repeatable, the new [Fabric IQ Ontology .NET SDK (preview)](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-ontology-sdk) can read and replace a new-experience model in code. Two details from its docs matter for migration scripts: `ReplaceOntologyModelAsync` replaces the **entire** model and is not retried automatically, and support for the SDK goes through GitHub, not Microsoft Support.

{% include yt-embed.html id="mV1OPelTtIQ" title="What Is Microsoft Fabric IQ? A Beginner's Guide + Real Demo" duration="12:24" kicker="Related video" %}

## Step 4: Rebuild rules and alerts on purpose

This is the step with the biggest behavior change.

The old experience could raise alerts on rules through Fabric Activator. The new experience **does not currently integrate directly with Activator**, and migration does not move existing Activator workflows.

In the new experience, a business rule is a natural-language definition linked to entity types, properties and relationships. Ontology does not run it against data and does not execute actions. Agents and other consumers read it as context.

So split each old rule into two pieces:

- **The meaning** ("a pump is at risk when vibration is above the site threshold for 30 minutes") goes into an ontology business rule, where every agent can use it.
- **The action** (send the alert, open the ticket) goes into an Activator rule configured directly on the data source.

I like this split. It forces you to decide which part is business definition and which part is operations, and the definition stops living inside one alert.

## Step 5: Verify, then remove the original

The docs are clear about the order: verify that every downstream consumer uses the new item, then remove the original.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-ontology-new-experience/03-cards-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-ontology-new-experience/03-cards.webp" alt="What stops working on March 31, 2027: REST API calls, deployment pipelines, the workspace item, and the support-only way back"></picture></figure>

My exit check before deleting:

- no agent, dashboard or pipeline references the old item;
- no script or CI/CD job can still create an old-experience item;
- every old alert has a working Activator rule or a recorded decision to drop it;
- the new item has an owner and sits in source control.

If one of these cannot be met by March, that is the moment to request the extension, not April 1.

## A realistic schedule

For a team with a handful of ontology items, I would plan it like this:

- **January:** inventory, copies, and agent validation in a test workspace.
- **February:** pipelines, dashboards and Activator rules rebuilt and tested end to end.
- **Early March:** production cutover, then removal of the originals.

That leaves the last weeks of March for whatever surprises the inventory missed.

## The practical payoff

This is a migration with a deadline, but the reason to do it early is not the deadline. The new experience is the version Microsoft is building agents, tooling and the SDK on. Moving now gives your agents the richer model sooner, and it gives your team a clean, documented ontology instead of an early experiment nobody wants to touch.

The copy takes a minute. Plan the rewiring, and the rest is routine.

## Sources

- [What is ontology (preview)? Migrate from old experience (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/iq/ontology/overview#migrate-from-old-experience)
- [MicrosoftDocs change: retirement timeline and migration guidance for the old ontology experience](https://github.com/MicrosoftDocs/fabric-docs/commit/9ae4b883f8cc)
- [Create and manage business rules in ontology: Migrate Activator rules (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-rules)
- [Fabric IQ Ontology .NET SDK (preview) (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-ontology-sdk)
- [microsoft/fabric-iq-ontology-sdk-net (GitHub)](https://github.com/microsoft/fabric-iq-ontology-sdk-net)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
