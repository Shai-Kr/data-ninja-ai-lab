---
layout: post
title: "The Fabric Fast Lane for Repeat Analytics Questions"
date: 2026-12-09
description: A practical guide to using query templates in Fabric data agents for faster, more consistent answers while preserving security, fallback, and operational evidence.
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

Most analytics questions are not unique.

People ask for the same metric by a different region, product, period, or top-N value. A Fabric data agent can generate a fresh query every time, but that is unnecessary work when the business logic is already known and trusted.

Microsoft has introduced query templates for Fabric data agents in preview. A template turns one approved SQL, DAX, or KQL pattern into a reusable answer path with parameters. When a question matches, the agent fills in the values and runs that query instead of generating a new one.

Microsoft reports a 20 to 30 percent latency decrease for matching questions. The more important benefit is consistency: the same question family follows the same query logic.

This gives teams a useful middle ground. Keep natural-language access for users. Keep generative querying for new questions. Add a governed fast lane for the questions that matter most.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-query-templates/01-routing-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-query-templates/01-routing.webp" alt="Routing flow from a user question to a matching query template or generative fallback"></picture></figure>

{% include yt-embed.html id="aBbjOcO4z0Y" title="Fabric Data Agent for Beginners: Step by Step" duration="14:16" kicker="Related PBI 101 walkthrough" %}

## A template is an executable example query

Fabric data agents already use example queries to connect representative questions with query logic. Query templates extend that idea.

A static example query answers one exact question. A template represents a family of questions by adding parameters. One “top products by revenue” template can support different regions, fiscal years, and result counts without asking the agent to rebuild the query each time.

The preview supports:

- SQL sources, including Lakehouses, Warehouses, SQL databases, and mirrored databases;
- Power BI semantic models through DAX;
- Eventhouse KQL databases.

Static example queries can now run directly as well. If a question does not fit a static query or template, the agent falls back to its normal NL2SQL, NL2DAX, or NL2KQL path. The examples still help ground that generated query.

That fallback matters. A template catalog should cover stable, high-value demand. It should not try to predict every question a user might ask.

## Start with the questions that deserve a contract

I would not begin by templating everything in the model.

Start with a small set of recurring questions where the definition matters and the query is stable. Revenue by region, open orders by age band, inventory below threshold, or top products for a fiscal period are better candidates than exploratory questions with shifting business meaning.

A good candidate has five characteristics:

1. Users ask it repeatedly.
2. The metric definition is agreed.
3. The parameters have clear types and valid values.
4. The result shape is predictable.
5. A named owner can validate changes.

The template then becomes a lightweight analytics contract. It captures the question family, the approved query, the inputs it accepts, and the columns it returns.

That is more useful than treating it as a prompt optimization trick.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-query-templates/02-lifecycle-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-query-templates/02-lifecycle.webp" alt="Lifecycle for finding, authoring, validating, and operating a Fabric data agent query template"></picture></figure>

## Use AI to draft, not to approve

Microsoft provides two assisted authoring paths.

**Build with AI** works inside the data agent. It can suggest templates for a topic, review existing examples for gaps or overlap, and draft changes. Nothing is added until the creator confirms it.

The **context authoring skill** in Skills for Fabric provides a review-first workflow from Copilot CLI or another supported coding assistant. It can start from a requirement or schema, and it can use existing examples and successful SQL query history. For semantic models, it can also work with measures, relationships, report fields, and Verified Answers.

The skill shows the proposed questions, query, parameters, valid values, and returned columns. It can run sample values before publication.

That is the right boundary. AI can shorten the authoring work. The metric owner still needs to decide whether the query is correct.

For a semantic model, reuse existing measures instead of recreating business logic inside the template. For SQL or KQL, keep joins, filters, time logic, and grain explicit enough that another practitioner can review them.

## Test matching and non-matching questions

A template can return a correct result and still be unsafe to release if its routing boundary is vague.

For every template, test four groups:

- a direct match using normal parameter values;
- a paraphrased match that should use the same template;
- boundary values, such as an unknown region or an unusually large top-N request;
- a near miss that must fall back, such as profit margin when the template only defines revenue.

Then inspect the agent's run steps. Fabric exposes which example query or template was selected and which parameter values were applied. Save that evidence with the test result.

The acceptance question is not only “did the agent answer?” It is “did it choose the right path, apply the right values, and return the expected business result?”

## Security still follows the user

Template queries run with the user's identity and existing permissions. A reusable query does not bypass the security rules of the source.

That is good, but it still needs testing.

Run the same matching question as users with different permissions. Verify row-level and object-level behavior where relevant. Check that the summary does not reveal information the returned result did not expose.

Keep the security test beside the logic test. A template should not be promoted because it is fast and correct for an administrator.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-query-templates/03-gates-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-query-templates/03-gates.webp" alt="Six production checks for intent, parameters, logic, security, routing, and ownership"></picture></figure>

## Operate the catalog like code

Templates can drift when the source schema, semantic model, measure definition, fiscal calendar, or naming changes.

Each production template should have:

- an owner;
- a short business definition;
- representative and near-miss questions;
- parameter boundaries;
- expected result evidence;
- a security test;
- a review trigger for model or business-rule changes.

Watch the run steps after release. If a template matches too broadly, narrow its representative questions or usage guidance. If users keep falling back for the same stable question family, that is a candidate for another template.

Do not use the reported latency improvement as the only success metric. Track match quality, result correctness, fallback rate, and the number of recurring questions that now use reviewed logic.

## A practical first pilot

The preview runtime is required for the new template experience. For a first pilot, I would choose one data agent and three to five question families.

Use a mix of simple and meaningful logic. Include one template with a time parameter, one with a business dimension, and one top-N result. Test them against trusted reports or query outputs. Add near misses deliberately. Review the run steps with the metric owner.

Then compare the pilot with the previous generated path:

- Did matching questions use the intended template?
- Did paraphrases still match correctly?
- Did near misses fall back?
- Did users receive the same answer across repeated runs?
- Did the security result stay correct for each test identity?
- Was the response time improvement visible in the actual user experience?

If those checks pass, expand from observed demand. Do not fill the catalog speculatively.

Query templates make Fabric data agents more useful because they separate two kinds of work. Known questions can use reviewed logic. New questions can still use generation.

That is a better production model than forcing every request through the same path.

## Sources

- [Query templates in Fabric data agents: Faster, more consistent answers for SQL and semantic models (Preview)](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Query-templates-in-Fabric-data-agents-Faster-more-consistent/ba-p/5462763)
- [Data Agent example queries and query templates](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-example-queries)
- [Skills for Fabric](https://github.com/microsoft/skills-for-fabric)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
