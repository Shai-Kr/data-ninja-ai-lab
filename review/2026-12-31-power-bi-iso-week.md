---
layout: post
title: "Keep All Seven Days of Week 53 Together in Power BI"
date: 2026-12-31
description: Use Thursday to assign the ISO year and test the result with seven rows in a matrix.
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

Give a warehouse one shipment a day from Monday, December 28, 2026 through Sunday, January 3, 2027. Ask Finance how many shipped in December. Four. Ask Operations how many shipped in the last ISO week of 2026. Seven.

I'd keep both answers in the same model. The part I'd change is the year field on the weekly report.

## Reproduce the split

In Power BI Desktop, create this small Import table with **New table**. Each row represents one shipping day. The extra Monday gives us a control.

```dax
ShippingDays =
CALENDAR ( DATE ( 2026, 12, 28 ), DATE ( 2027, 1, 4 ) )
```

Add these calculated columns separately:

```dax
Calendar Year = YEAR ( ShippingDays[Date] )
```

```dax
ISO Week = WEEKNUM ( ShippingDays[Date], 21 )
```

Put Calendar Year above ISO Week in the rows of a matrix. Count Date in Values, using the date itself rather than the automatic hierarchy. Expand both levels.

Week 53 appears twice. Four days sit under 2026 and three under 2027. The grand total still comes to eight, so a reconciliation that checks only the total passes.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/2026-12-31-power-bi-iso-week/week1-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/2026-12-31-power-bi-iso-week/week1.webp" alt="One week, two calendar years"></picture></figure>

## Use Thursday to pick the year

ISO week 1 contains the first Thursday of the year. That gives us a shortcut: find the Thursday of any week and read its calendar year.

With Monday numbered 1, Thursday is 4. On Friday, January 1, subtract one day. On Sunday, January 3, subtract three. Both land on December 31.

```dax
ISO Year =
VAR d = ShippingDays[Date]
RETURN YEAR ( d + 4 - WEEKDAY ( d, 2 ) )
```

Watch the second argument. I use **2** in WEEKDAY to number the days from Monday. In WEEKNUM I use **21** because starting on Monday alone doesn't tell Power BI which week is week 1.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/2026-12-31-power-bi-iso-week/week2-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/2026-12-31-power-bi-iso-week/week2.webp" alt="Find the Thursday"></picture></figure>

## Test the report the way a manager will use it

Replace Calendar Year with ISO Year in the matrix. Expect **2026 / 53: 7** and **2027 / 1: 1**. Now add a Calendar Year slicer and select 2026. Week 53 drops to four again. The slicer excluded the January rows before the matrix counted them.

That's the test I'd keep. A correct label can still sit over a partial week.

On a production model, put these columns on the shared date dimension, include complete boundary weeks and count shipments from the related fact table. Use ISO Year for the weekly page and Calendar Year for the financial page. Check synced slicers before signing off.

If Operations follows a company trading calendar, ask for the approved week mapping first. A Monday start alone tells you very little about the reporting year.

## Microsoft Learn

[WEEKNUM: the two week numbering systems](https://learn.microsoft.com/en-us/dax/weeknum-function-dax) · [WEEKDAY: Monday as day 1](https://learn.microsoft.com/en-us/dax/weekday-function-dax)

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
