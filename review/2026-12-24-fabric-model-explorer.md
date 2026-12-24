---
layout: post
title: "Fabric Model Explorer Turns Planning Data Into Faster Answers"
date: 2026-12-24
description: A practical Microsoft Fabric workflow for using Model Explorer to compare planning measures, explain composition, and expose concentration without exporting to Excel.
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

A planning model usually reaches the point where somebody asks a simple question:

**Why did this number move?**

The answer often starts in a semantic model and ends in an export. Someone opens Excel, builds a pivot table, creates a few variance formulas, filters the data, and then tries to explain which products, regions, or channels drove the result.

Fabric Model Explorer offers a tighter path inside a plan item.

It provides a pivot-style grid over a connected semantic model. You can compare a value with a prior period, a baseline measure, or a frozen selection. You can then break the same cell into its contributors and inspect concentration with metrics such as K80, HHI, Pareto, ABC classification, and Gini.

The value is not the number of analysis options. It is the ability to keep the measure, filter context, comparison, and explanation in one place.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-model-explorer/01-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-model-explorer/01-flow.webp" alt="Workflow from a Fabric semantic model through comparison and composition to a planning decision"></picture></figure>

{% include yt-embed.html id="mV1OPelTtIQ" title="What Is Microsoft Fabric IQ? A Beginner's Guide + Real Demo" duration="12:24" kicker="Related PBI 101 walkthrough" %}

## Start with the analytical question

Model Explorer begins with a connected semantic model in a Fabric plan item.

You assign dimensions to rows and columns, add the primary measure to **Values**, and add a secondary measure to **Compare Values** when the question needs a baseline.

That sounds familiar because the grid behaves like the analytical canvas many teams already build in a spreadsheet. The difference is that the exploration stays connected to the governed model.

Before selecting an analysis feature, define the question in one sentence:

- Did the result improve compared with the prior period?
- Is actual performance above or below a baseline measure?
- How does one channel compare with the current selection?
- Which members contributed most to the selected number?
- Is the result concentrated in a small set of products or customers?

Each question needs a different reference. A clean grid with the wrong reference still produces the wrong conclusion.

## Use comparisons to make the reference explicit

Model Explorer supports three useful comparison patterns.

### Prior period

This shifts the measure by an offset and period. It is the natural choice for month-over-month or year-over-year analysis when matching historical data exists.

If the earlier period is absent, variance outputs remain blank. That is better than silently treating missing history as zero.

### Baseline measure

This compares the primary measure with a measure placed in **Compare Values**. Actual versus budget, revenue versus cost, and current forecast versus approved plan are typical examples.

### Frozen selection

This keeps a selected filter context as the reference. It can compare one channel, region, or business segment with the broader view without creating another permanent measure.

The output columns depend on the comparison type. Model Explorer can expose the value, rank, delta, delta percentage, percent contribution, and an index where 100 represents the reference.

The useful practice is to show only the outputs that answer the question. Six calculated columns are not automatically better than one clear delta.

## Move from variance to explanation

A variance tells you that the number changed. It does not tell you what made it change.

Select a cell and open **Composition** to break it down by another dimension. A revenue cell might be decomposed by product, region, channel, or customer segment.

The summary includes:

- total value;
- top share;
- K80, the number of top members needed to reach 80 percent of the total;
- HHI, a measure of concentration based on squared member shares;
- individual member shares.

This moves the discussion from "sales are down" to a testable explanation such as "most of the change is concentrated in two product groups."

That distinction matters. A broad decline needs a different response from a decline caused by one large account or one product family.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-model-explorer/02-lenses-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-model-explorer/02-lenses.webp" alt="Three Model Explorer analysis lenses for variance, composition, and concentration"></picture></figure>

## Read Pareto and concentration together

The **Pareto & ABC** view adds another layer to the selected cell.

Members are sorted from highest to lowest contribution and grouped by cumulative share:

- Class A reaches the first 80 percent;
- Class B extends the cumulative share to 95 percent;
- Class C contains the remaining long tail.

Model Explorer also exposes the top 20 percent share and Gini coefficient. Gini runs from 0, where contribution is evenly distributed, to 1, where one member dominates.

These metrics answer related but different questions.

K80 asks how many members are needed to explain most of the value. HHI summarizes concentration across all members. Gini describes inequality in the distribution. Pareto and ABC turn the distribution into practical groups.

I would not treat any single threshold as a universal rule. A concentrated customer portfolio can be normal for one business and a serious risk for another. Use the metrics as evidence, then apply business context.

## Use the tree view when hierarchy matters

The grid can switch to a tree layout for hierarchical relationships and contributions.

That is useful when the analytical path matters as much as the final member. A product category can be expanded into subcategories. A region can be opened into countries or territories. The composition pane can also drill into child members.

This supports a more disciplined path:

1. identify the variance at the top level;
2. choose the dimension most likely to explain it;
3. drill only where contribution is material;
4. stop when the next level no longer changes the decision.

Without that stop condition, exploration becomes another long click path. The goal is not to expand every hierarchy. It is to find enough evidence to support the next action.

## Keep the result reviewable

Interactive analysis is fast, but speed creates a familiar governance problem: the conclusion can outlive the context that produced it.

A useful planning note should capture:

| Evidence | What to record |
|---|---|
| Cell | Measure and selected intersection |
| Context | Rows, columns, filters, and time period |
| Reference | Prior period, baseline measure, or frozen selection |
| Output | Delta, delta percent, rank, percent, or index |
| Driver | Composition dimension and top contributors |
| Concentration | K80, HHI, top share, Pareto class, or Gini when relevant |
| Decision | Owner, action, and review date |

This does not need to become a large documentation exercise. One concise record is enough to prevent a later discussion from comparing two results that came from different filters.

Bookmarks can help preserve useful analysis states inside Fabric Planning. The operating discipline still matters: name the question, preserve the context, and state what decision the evidence supports.

## A practical five-check runbook

I would use Model Explorer in this order.

### 1. Define the cell

Choose the measure, dimensions, filter context, and time period. Make sure the grid represents the business question before adding calculations.

### 2. Choose the reference

Use a prior period for time comparison, a baseline measure for plan-versus-actual analysis, or a frozen selection for contextual comparison.

### 3. Read the variance

Select the smallest set of outputs that explains the gap. Delta and delta percentage are usually enough. Add rank or index only when they clarify the decision.

### 4. Explain the driver

Open Composition and choose the dimension that can plausibly explain the selected cell. Use concentration metrics when the distribution matters.

### 5. Capture the conclusion

Record the context, the dominant driver, and the next action. If the analysis does not change a decision, it may not need another layer of drill-down.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-model-explorer/03-runbook-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-model-explorer/03-runbook.webp" alt="Five-check runbook for reviewable planning analysis in Fabric Model Explorer"></picture></figure>

## The practical payoff

Model Explorer is most useful before a full report or planning view exists, and during the moments when a team needs to explain a number quickly.

The capability brings familiar pivot-style exploration closer to the semantic model. Comparisons make the reference visible. Composition exposes the contributors. Pareto, ABC, K80, HHI, and Gini help distinguish a broad pattern from a concentrated one.

That can shorten the path from "the number moved" to "this is what drove it, this is the evidence, and this is what we will do next."

The tool provides the analytical controls. The quality of the answer still depends on choosing the right reference and preserving the context.

## Sources

- [Model Explorer Guide for Planning Data Analysis](https://learn.microsoft.com/en-us/fabric/iq/plan/core-capabilities/how-to-use-model-explorer)
- [MicrosoftDocs change that added Model Explorer guidance](https://github.com/MicrosoftDocs/fabric-docs/commit/7df9f9a092a91d45a3dd695bb18011a0fdbabd0f)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
