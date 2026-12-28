---
layout: post
title: "Answer Who Moved the Number Faster with Fabric Model Explorer"
date: 2026-12-28
description: How the new Attribution and Distribution panes in Fabric Planning Model Explorer turn a variance into a named, defensible driver.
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

Every monthly review has the same moment.

Someone points at a number and asks: why is Home Appliances up so much against last year?

The honest answer is usually "give me a day". Somebody exports the model to Excel, builds a bridge by subcategory, notices that two products did not exist last year, rebuilds the bridge, and comes back with a chart nobody can reproduce next month.

Microsoft just documented two panes in Fabric Planning Model Explorer that shorten that loop: **Attribution** ("who caused the change?") and **Distribution** ("is any member far from the rest?"). Both run against the semantic model you already have. Neither needs a new "vs. prior year" measure.

Used together, they turn a variance into a named driver you can defend.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-model-explorer-attribution/01-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-model-explorer-attribution/01-flow.webp" alt="A five-step Model Explorer workflow from selecting a cell and a reference through Attribution and Distribution to a named action"></picture></figure>

## What changed in the docs

The Model Explorer guide gained two new sections on December 28, 2026:

- **Trace the measure shift.** Attribution shows Actual, Reference, and Delta, a waterfall of upward and downward drivers, and a Contributors table controlled by **Top K**. It includes members that are new or discontinued.
- **Spot outliers across sibling categories.** Distribution summarizes spread with median, IQR, MAD, and an outlier count, plus a graph and a member table with rank and robust z-score.

The same change added **Configure Table** options for the grid: Full or Compressed view, a title that shows the assigned dimensions and measures, and rotated column headers. Small, but useful when you screenshot the grid into a review deck.

Comparisons, Composition, and Pareto were already in the guide. This piece is only about the two new panes and how to use them without fooling yourself.

## Attribution needs a reference first

Attribution explains a difference. A difference needs two numbers.

So the first step is not Attribution at all. Add a reference measure to the **Compare Measures** well and set up a comparison. The docs use **Prior Period**. A baseline measure or a frozen selection works the same way.

Then select a cell and open **Attribution**. In Microsoft's example, the pane breaks the 2026 Home Appliances total against 2025 into each product subcategory's contribution to the change.

Three controls decide what you see:

1. **The reference.** Prior period, budget, and last forecast tell three different stories. Write down which one you used.
2. **Top K.** How many contributors appear in the chart and the table. Too few and the "rest" hides a second driver. Too many and the chart stops being an explanation.
3. **Breakdown.** The dimension used to split the change. You can pick any dimension in the semantic model, even one that is not in the grid.

That last point is the one I would use most. The grid can stay at Category by Year for the meeting, while the breakdown answers the question by Customer Type, Region, or Channel.

## Composition and Attribution are different questions

This is where most variance explanations go wrong, with or without Fabric.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-model-explorer-attribution/02-compare-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-model-explorer-attribution/02-compare.webp" alt="Composition answers what a number is made of; Attribution answers who caused the change against a reference"></picture></figure>

**Composition** asks what the number is made of. A subcategory can be 40% of Home Appliances and still contribute almost nothing to this year's growth.

**Attribution** asks what moved. A subcategory with a 5% share can explain most of the delta if it doubled.

If the meeting question is "why did it change?", start with Attribution. If the question is "where should we focus?", start with Composition. If you report the largest share as the cause of the change, you have answered the wrong question with a correct chart.

## Treat new and lost members as their own story

The docs call out that the Contributors table includes **new or discontinued members**.

That matters more than it sounds. A product launched this year contributes its full value to the delta, because the reference is zero. A product retired last year contributes its full prior value as a decline.

Neither is "performance" in the usual sense. It is portfolio churn.

Before naming a driver, split the delta into two parts:

- movement from members that exist in both periods;
- movement from members that appeared or disappeared.

If most of the growth comes from launches, the conversation is about the launch plan, not about the existing catalog doing better.

## Distribution tells you if the driver is unusual

Attribution gives you a ranked list of drivers. It does not tell you whether the top driver is unusual or just big.

Distribution answers that. Select a cell, open the pane, and it summarizes how the measure spreads across sibling members.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-model-explorer-attribution/03-stack-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-model-explorer-attribution/03-stack.webp" alt="Median, IQR, MAD, robust z-score, and outlier count as the Distribution pane's robust statistics"></picture></figure>

The useful design choice here is that the pane uses **median and rank-based statistics**, so one giant member does not mask the rest:

- **Median:** the middle value when members are sorted.
- **IQR:** the width of the middle 50% (Q3 minus Q1).
- **MAD:** the median absolute deviation, `median(|x - median|)`, a typical distance from the median.
- **Robust z-score:** `z = 0.6745 × (x - median) / MAD`, per member.
- **Outliers:** members far enough from the median to count as unusual.

Why this beats a mean and standard deviation: in a category with one dominant member, that member inflates the standard deviation so much that nothing looks unusual, including itself. MAD does not bend that way.

One caution. The guide explains the z-score formula but does not state the cutoff it uses for the outlier count in that section. Before you put "0 outliers" in a review deck as a rule, confirm the threshold in your tenant and write it down.

## A worked reading

Here is how I would read the two panes together for the Home Appliances question. The findings below are illustrative, to show the reasoning, not results from a real model:

1. Select the 2026 Home Appliances cell, reference Prior Period.
2. Attribution by subcategory: two subcategories explain most of the delta; one of them is new this year.
3. Change the breakdown to Customer Type without touching the grid: the growth sits almost entirely in one segment.
4. Distribution across subcategories: the existing subcategory driver sits well above the median but is not flagged as an outlier.

The conclusion writes itself, and it is a much better one than "Home Appliances did well": growth came from one launch and one existing subcategory, concentrated in one customer segment, and the existing driver is strong but within the normal spread.

That is something a sales lead, a planner, and a finance partner can all act on.

## A five-check variance explanation

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-model-explorer-attribution/04-gate-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-model-explorer-attribution/04-gate.webp" alt="Five checks before a variance meeting: fixed cell, named reference, right breakdown, new and lost members, outlier check, plus owner and date"></picture></figure>

### 1. Fixed cell

Measure, period, and filters are written down, so the same cell can be reopened next month.

### 2. Named reference

Prior period, budget, or forecast. Never "versus before".

### 3. Right breakdown

The dimension that owns the decision. If nobody can act on a Region answer, break down by the dimension someone can act on.

### 4. New and lost members

Churn separated from real movement.

### 5. Outlier check

Distribution confirms whether the top driver is unusual or simply large.

### Out: owner and date

Every named driver gets an owner and a follow-up date. Otherwise it is a nice waterfall and nothing else.

## The practical payoff

The old way to answer "who moved the number?" was an export, a hand-built bridge, and a chart that lived in someone's downloads folder.

Attribution and Distribution keep the explanation on the semantic model, next to the grid, with the reference and breakdown visible. That is faster, but the real gain is that next month's answer can be produced the same way.

A variance is a number. A named driver, checked against the spread, with an owner, is an explanation.

## Sources

- [Model Explorer guide for Planning data analysis (Microsoft Learn)](https://learn.microsoft.com/en-us/fabric/iq/plan/core-capabilities/how-to-use-model-explorer)
- [MicrosoftDocs change adding Attribution, Distribution, and Configure Table](https://github.com/MicrosoftDocs/fabric-docs/commit/0f18b5b9e8b4a18e91c9e16811cdbfa95038b60f)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
