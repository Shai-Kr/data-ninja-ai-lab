---
layout: post
title: "See Which Customers Came Back with One Power BI Measure"
date: 2027-01-01
description: Compare two years of orders and check your repeat buyer rate with one extra sale.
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

Three people bought from you in 2025. Three bought in 2026. Sales wants to know who needs a call in January.

I'd ask for the names behind those two cards. In this example, A is the account I'd look up first.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/2027-01-01-power-bi-customer-overlap/lists-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/2027-01-01-power-bi-customer-overlap/lists.webp" alt="A, B and C bought in 2025. B bought twice in 2026 alongside C and D."></picture></figure>

B and C came back. A didn't buy in 2026. D might be a new customer, or someone who last bought in 2024. Two years of orders can't tell you which.

The question I want on the report is specific: **Of the customers who bought in 2025, what percentage bought again in 2026?**

## Build a seven-row test

In Power BI Desktop, use Enter data to create a table called Sales. Paste these two columns. Set OrderYear to Whole number and CustomerID to Text. Each row represents a completed order. Keep both B rows.

~~~text
OrderYear	CustomerID
2025	A
2025	B
2025	C
2026	B
2026	B
2026	C
2026	D
~~~

Start with a matrix. Put CustomerID on rows, OrderYear on columns and a count of CustomerID in Values. Look across the rows. Only B and C have numbers in both columns. That's your independent check before writing any DAX.

## Put the original buyers in the denominator

Create this measure on the sample table. Use it on a card without a year slicer and format it as a percentage with one decimal place.

~~~dax
2025 Buyers Back in 2026 =
VAR BaseBuyers =
    CALCULATETABLE (
        VALUES ( Sales[CustomerID] ),
        Sales[OrderYear] = 2025
    )
VAR NextBuyers =
    CALCULATETABLE (
        VALUES ( Sales[CustomerID] ),
        Sales[OrderYear] = 2026
    )
VAR BothYears =
    INTERSECT ( NextBuyers, BaseBuyers )
RETURN
    DIVIDE (
        COALESCE ( COUNTROWS ( BothYears ), 0 ),
        COUNTROWS ( BaseBuyers )
    )
~~~

The card should read **66.7%**. With an original group but no matches, the numerator becomes zero. Without an original group, DIVIDE leaves the result blank. I'd keep that distinction on a regional report. A region with no buyers in 2025 had nobody to bring back.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/2027-01-01-power-bi-customer-overlap/test-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/2027-01-01-power-bi-customer-overlap/test.webp" alt="VALUES reduces four orders to three customers. INTERSECT finds two buyers from the original three."></picture></figure>

## Give B another order

DAX INTERSECT keeps matching duplicates from its first input. Feed it the raw 2026 IDs and it can return B, B, C. Three matches divided by three original buyers looks like perfect retention. Try explaining that to the person responsible for A.

VALUES gives each buyer one row per year. Add another 2026 order for B. Order count goes up, the card stays at 66.7%.

## Now give E an order

This is the test I'd keep. Both years have three buyers in the original sample, so you can divide by the wrong year and still get the right answer.

Add E as a fourth distinct buyer in 2026. B and C are still the only matches.

* **2 out of 3 (66.7%)** of the original buyers returned. That's the number for the account manager.
* **2 out of 4 (50%)** of the 2026 buyers also bought in 2025. That's a useful breakdown of the current customer base.

If your retention card drops when E places a first order, check the denominator.

## Decide what counts as coming back

For a real model, use a stable customer key and exclude unidentified sales. A shared guest checkout ID can look like a very loyal customer. Agree on qualifying orders before loading the sample logic into a sales report.

If a calendar table filters Sales, use the calendar year in both calculations and clear conflicting calendar filters for this fixed annual comparison. A January slicer can otherwise narrow the question to purchases in January. Check that both years are fully loaded before drawing conclusions.

I'd also sit down with whoever owns the product slicer. If A bought a printer in 2025 and ink in 2026, the company kept a customer. A report filtered to printers will miss that second purchase. For a printer follow-up campaign, keep the product filter on the original group and clear it for the second year if any purchase qualifies.

That's why I'd put the matrix next to the percentage during review. Before anyone calls A, I want to see what A bought outside the selected category.

## Microsoft Learn

[INTERSECT and duplicate rows](https://learn.microsoft.com/en-us/dax/intersect-function-dax) · [VALUES on a column](https://learn.microsoft.com/en-us/dax/values-function-dax)

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
