---
layout: post
title: "The Fabric Planning Pattern That Makes Priorities Obvious"
date: 2026-12-27
description: A practical Top N decision pattern for Microsoft Fabric Planning that keeps ranking rules, context, and action aligned.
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

A planning sheet with 400 rows can be accurate and still be useless in a decision meeting.

The problem is not the amount of data. It is the absence of a defensible rule for attention. Which customers need review first? Which products explain most of the margin? Which cost categories deserve action this month?

Microsoft Fabric Planning now documents a Top N filter that can show the highest performers, the lowest performers, or both. It can rank by a fixed number or percentage, group the remaining members into **Others**, and apply nested rules across hierarchy levels.

That sounds like a small analysis feature. Used properly, it creates a practical decision surface. The ranking rule stays visible, the remainder can remain in context, and the shortlist can move directly into action.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-planning-top-n/01-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-planning-top-n/01-flow.webp" alt="A four-step Fabric Planning workflow from choosing a measure through ranking and context to a decision"></picture></figure>

## Start with the decision, not the number

Top N is often treated as a formatting shortcut. Pick 10, hide the rest, and make the sheet easier to read.

That is the weakest use of it.

The stronger approach starts with the decision:

- **Review capacity:** We can investigate five customer accounts this week.
- **Concentration:** We need to know which products generate 80% of gross profit.
- **Exception management:** We need the bottom three regions by forecast accuracy.
- **Balanced comparison:** We need both the strongest and weakest performers before reallocating budget.

Each question implies a different ranking direction, threshold, and treatment of the remainder.

A fixed count fits constrained review capacity. A percentage fits a population whose size changes. Top and bottom together fit a comparison. The **Others** bucket matters when the shortlist must still reconcile to the total.

If the business question is not clear, the filter can produce a clean but arbitrary answer.

## Define the measure before ranking it

The ranking is only as good as the measure behind it.

Before applying Top N, confirm:

1. **Definition:** What does the measure mean?
2. **Grain:** At what level is it calculated?
3. **Unit:** Currency, percentage, count, hours, or something else?
4. **Period:** Which month, quarter, forecast version, or scenario?
5. **Direction:** Does a high value mean success, risk, or simply volume?

Gross profit, revenue, spend, and variance can rank the same products in completely different orders. A high variance might be good in one planning process and bad in another.

The Planning Top N workflow begins by selecting a measure column. That choice should be visible in the decision record. "Top five products" is incomplete. "Top five products by gross profit for the approved Q1 forecast" is reviewable.

## Three settings change the question

Fabric Planning gives the analyst three important choices.

### 1. Top, bottom, or both

Top performers help with investment and concentration questions. Bottom performers help with exceptions and recovery. Both help compare operating patterns without running separate reviews.

### 2. Value or percentage

A fixed count answers "How many can we handle?" A percentage answers "How much of the population should remain visible?"

The distinction matters when the hierarchy changes. Top five customers in a region with 12 customers is not equivalent to top five in a region with 900.

### 3. Show the rest as Others

Hiding the remainder creates focus. Grouping it into **Others** preserves context.

If the top five products contribute 92% of gross profit, that is one decision. If they contribute 27%, it is another. The shortlist is identical in length, but the concentration story is not.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-planning-top-n/02-model-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-planning-top-n/02-model.webp" alt="Three Fabric Planning Top N choices covering direction, threshold, and whether to show the remainder as Others"></picture></figure>

## Use Others as a control, not a dumping ground

The **Others** bucket is useful when it answers a specific question:

- How concentrated is the result?
- Does the shortlist explain most of the total?
- Is the long tail stable or moving?
- Did a hierarchy or scope change alter the remainder?

It can also hide detail. A single **Others** row might contain 12 members or 12,000. The label is not a substitute for reconciliation.

Record the number of grouped members and compare the subtotal to the full population. Fabric can suffix the **Others** label with the category name, which helps when several dimensions appear in the same planning sheet.

My rule is simple: use **Others** when the remainder is analytically meaningful. Hide it only when the meeting genuinely needs a constrained action queue and the full result is available elsewhere.

## Nested rules are powerful, but easy to misread

Fabric Planning supports multiple Top N rules across hierarchy levels. Microsoft's example shows the bottom two variants for each of the top five categories within the top three regions.

That can answer a precise question. It can also create a result that looks global when it is actually conditional.

Consider these two statements:

- Bottom two products overall.
- Bottom two products inside each top-performing region.

They are not interchangeable. The second intentionally excludes products outside the selected regions.

For every nested rule, state:

| Level | Ranking measure | Direction | Threshold | Scope |
|---|---|---|---:|---|
| Region | Gross profit | Top | 3 | All active regions |
| Category | Revenue | Top | 5 | Within each selected region |
| Variant | Forecast variance | Bottom | 2 | Within each selected category |

Read the rule from the outside inward. Then test one member at every boundary. Nested filtering is useful when the hierarchy mirrors the decision path, not when it merely makes the sheet shorter.

## Check ties and boundary behavior

Ranked views create a boundary. The member just inside the shortlist is visible. The member just outside is not.

That boundary deserves review when values are equal or nearly equal.

If the fifth and sixth products have the same gross profit, a five-item view can imply a difference that does not exist. If the values differ by 0.1%, the decision might depend more on data freshness or measurement tolerance than on rank.

Before taking action:

- inspect equal values at the cutoff;
- confirm the current filter and scenario context;
- check whether blanks or nulls participate;
- verify that the measure uses the intended aggregation;
- record the refresh or planning version behind the result.

Top N is an attention mechanism. It should not manufacture precision.

## Build a six-check release gate

A shared Planning view can drive budget, staffing, pricing, or forecast conversations. Treat the ranking rule as part of the analytical contract.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-planning-top-n/03-gate-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-planning-top-n/03-gate.webp" alt="Six checks for a trustworthy Fabric Planning Top N view covering measure, scope, ties, reconciliation, nested rules, and action"></picture></figure>

### 1. Approved measure

Definition, unit, grain, direction, and owner are known.

### 2. Explicit scope

Period, scenario, filters, and hierarchy level are visible to the reviewer.

### 3. Stable boundary

Ties and near-ties at the cutoff have been checked.

### 4. Reconciled remainder

The **Others** bucket is understood, or its exclusion is intentional.

### 5. Tested nested rules

Every hierarchy level answers the intended conditional question.

### 6. Recorded action

The output has an owner, a next step, and a follow-up date. Otherwise, it is only a ranked display.

## The practical payoff

Top N is valuable because it converts a broad planning surface into a bounded review without forcing the team to abandon context.

The useful pattern is:

1. choose an approved measure;
2. make the scope explicit;
3. select top, bottom, or both;
4. use count or percentage to match the business question;
5. preserve the remainder when concentration matters;
6. test nested rules and cutoff behavior;
7. attach the result to an action.

That is more than filtering.

It is a small, repeatable way to move from a planning sheet to a decision people can explain later.

## Sources

- [Apply Top n filter in Planning](https://learn.microsoft.com/en-us/fabric/iq/plan/planning-how-to-apply-top-n)
- [MicrosoftDocs change adding the Top N Planning guide](https://github.com/MicrosoftDocs/fabric-docs/commit/4b4efa9f511e006c7c94af4296e87cba1c45707a)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
