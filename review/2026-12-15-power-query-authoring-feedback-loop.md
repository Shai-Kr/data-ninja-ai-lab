---
layout: post
title: "Make Power Query Authoring Feel Twice as Fast"
date: 2026-12-15
description: A practical pilot for Power BI's faster Power Query editor, with separate evidence for interaction time, preview work, query folding, and production refresh.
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

Power Query work is iterative. Open a model, inspect a query, change a step, check the preview, and repeat.

That loop gets expensive when a model has dozens of queries and the editor makes you wait before it becomes usable. Microsoft is previewing a faster Power Query editor that becomes interactive while previews continue loading. In Microsoft's comparison with 30 queries, time before interaction dropped from 69.8 seconds to 31.8 seconds.

That is a meaningful authoring improvement. It is also easy to measure the wrong thing.

The preview targets the time before an author can work. It does not, by itself, prove that a scheduled refresh, query folding, source execution, or data load became faster. Teams should treat it as a shorter authoring feedback loop and validate production behavior separately.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/power-query-authoring-feedback-loop/01-loop-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/power-query-authoring-feedback-loop/01-loop.webp" alt="Comparison of a blocked Power Query authoring loop with an editor that becomes interactive while previews load"></picture></figure>

## The useful change is earlier interaction

Power Query performs more work than the visible table preview suggests. It evaluates M, reads source metadata, requests preview data, supports profiling and filter menus, and can evaluate referenced queries. A complex model can trigger several of these operations before the author makes the next change.

The new editor changes when the interface becomes available. Preview work can continue without holding the entire editing experience hostage.

That matters because authoring time is made of many small waits. Saving 38 seconds once is useful. Saving it repeatedly while opening models, moving between queries, editing connector settings, and testing parameters changes the working day.

The December update also improves the surrounding connection workflow. Supported connectors can reopen their settings from the gear icon in Applied steps. OData and Web API connections can compose dynamic URLs from fixed text and parameters. The Get data experience can show returned columns and sample values before the author chooses to load or transform them.

These are not isolated conveniences. Together, they reduce the distance between a connection decision and visible evidence.

## Measure three clocks, not one

I would not benchmark this preview with a single end-to-end stopwatch.

**Time to interactive** starts when the editor opens and stops when the author can perform the next intended action. This is the metric the preview is designed to improve.

**Time to useful preview** stops when the specific preview, schema, or profile needed for the decision is ready. Some edits can start before this point. Others still need the data.

**Production refresh duration** covers evaluation and load in the target environment. It depends on source performance, query folding, transformations, gateways, network behavior, and destination work. It needs its own baseline.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/power-query-authoring-feedback-loop/02-clocks-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/power-query-authoring-feedback-loop/02-clocks.webp" alt="Three separate clocks for editor interaction, preview completion, and production refresh"></picture></figure>

If the editor becomes interactive in half the time but a folded filter stops folding, the authoring experience improved while the solution regressed. Both facts can be true.

## Build a representative pilot

The right pilot is not an empty file. Choose a model that reflects how the team actually works:

- enough queries to make startup and navigation meaningful;
- referenced queries and custom functions;
- parameters and at least one connector setting the team changes;
- one foldable source and one slower or less predictable source;
- transformations that include both streaming and expensive operations.

Record the product version, machine, gateway path where relevant, source state, and query count. Then perform the same short script before and after enabling the preview.

My test script would be:

1. open the editor and record time to the first successful interaction;
2. move between several queries while previews are still loading;
3. change a source parameter and reopen supported connector settings;
4. edit an early filter and a later expensive operation;
5. inspect the preview needed to confirm the result;
6. run Query Diagnostics for one representative action;
7. refresh the model through the normal production path.

Repeat the script enough times to separate a real pattern from source variance or cache effects. A small table with median timings is more useful than one impressive run.

## Keep query design discipline

A responsive editor removes waiting. It does not remove the need to design a good query.

Microsoft's Power Query guidance still applies:

- use the purpose-built connector when one is available;
- filter early so foldable sources can do less work;
- keep expensive operations later when possible;
- develop against a safe subset when the source is large;
- use correct data types;
- split large queries into understandable modules;
- name steps and queries so another person can maintain them.

Query folding deserves an explicit check. Power Query attempts to translate supported transformations into work the source can perform. Operations that do not fold run in the Power Query engine. Query Diagnostics can show source requests, operations, timings, and the query associated with an evaluation.

The faster editor should make those checks easier to reach. It should not become a reason to skip them.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/power-query-authoring-feedback-loop/03-pilot-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/power-query-authoring-feedback-loop/03-pilot.webp" alt="Five-check pilot for evaluating the faster Power Query editor with representative evidence"></picture></figure>

## Turn the result into a team decision

At the end of the pilot, the decision should fit on one page.

| Question | Evidence |
| --- | --- |
| Did authors start working sooner? | Median time to first successful interaction |
| Were required previews still trustworthy? | Expected columns, sample values, and profile checks |
| Did common edits stay responsive? | Timings for navigation, step changes, and connector settings |
| Did query behavior stay correct? | Folding and Query Diagnostics evidence |
| Did refresh behavior change? | Separate refresh baseline and result validation |

If the preview shortens the edit loop without changing query results or refresh behavior, roll it out to a small author group and keep one rollback path. If results vary by connector or model shape, document the boundary instead of declaring the editor universally fast or slow.

The useful outcome is not a benchmark screenshot. It is less waiting between a technical question and the next verified change.

Power Query is already the interface where many teams turn source data into repeatable transformation logic. Making that interface available sooner can return real engineering time, provided the team keeps authoring speed, preview completion, and production execution as three separate measurements.

## Sources

- [Power BI December 2026 Feature Summary](https://community.fabric.microsoft.com/blog/fbc_pbiupdatesblog/power-bi-december-2026-feature-summary/5452242)
- [Best Practices When Working with Power Query](https://learn.microsoft.com/en-us/power-query/best-practices)
- [Understanding Query Evaluation and Query Folding in Power Query](https://learn.microsoft.com/en-us/power-query/query-folding-basics)
- [Query Diagnostics](https://learn.microsoft.com/en-us/power-query/query-diagnostics)
- [What Is Power Query?](https://learn.microsoft.com/en-us/power-query/power-query-what-is-power-query)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**<br>
Data, Microsoft Fabric, Power BI, and practical AI<br>
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
