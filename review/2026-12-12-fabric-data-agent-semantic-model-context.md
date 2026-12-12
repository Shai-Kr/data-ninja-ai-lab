---
layout: post
title: "Make Fabric Data Agents Understand Your Semantic Model Better"
date: 2026-12-12
description: A practical guide to semantic model source configuration, Prep data for AI imports, query templates, and acceptance testing in Fabric data agents.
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

Fabric data agents can now carry much more useful context for Power BI semantic models.

The new semantic model source configuration lets an agent work with a focused schema, a source description, model-specific instructions, and tested example queries. Advanced DAX generation is generally available in the standard runtime, while source configurations and query templates are currently in preview.

That sounds like a collection of authoring options. The more useful way to see it is as a context contract.

The contract tells the agent which model to use, what the business terms mean, which measures are authoritative, when a tested query should run, and how the team will prove that the answer is correct.

Without that contract, a well-formed answer can still use the wrong measure, the wrong date, or the wrong source.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-semantic-model-context/01-path-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-semantic-model-context/01-path.webp" alt="Flow from a business question through source routing, semantic context, DAX execution, and answer validation"></picture></figure>

{% include yt-embed.html id="Ybn1boUXbt4" title="Make Power BI Copilot Answer Right: Prep Data for AI" duration="8:38" kicker="Related PBI 101 walkthrough" %}

## The agent needs three different kinds of context

It is easy to put every instruction into one large prompt. Fabric now gives us a cleaner separation.

**Data agent instructions** apply across the agent. Use them for the agent's objective, source-routing rules, shared terminology, and response format.

**Data source description** helps the agent decide whether a semantic model is the right source. Keep it focused on what the model contains and which questions it can answer.

**Data source instructions** apply after the model is selected. Put model-specific rules here: preferred measures, business definitions, relationship guidance, default filters, and date logic.

For example, “use the Sales model for revenue questions” belongs at the agent or source-selection level. “Use Net Sales instead of Gross Sales, and use Order Date unless the user asks about shipping” belongs in the semantic model source instructions.

That separation reduces conflicting guidance. It also makes review easier because each rule has a clear scope.

## Start with a focused schema

Microsoft's guidance is direct: do not expose the entire semantic model by default.

Select the tables and columns needed for the questions the agent should answer. Remove helper objects and overlapping fields that add noise. Give measures and columns business-friendly names and descriptions. Keep explicit measures for calculations users are expected to ask about.

This is not a security boundary. Schema selection helps the agent reason over a smaller surface, but semantic model permissions and security still control data access.

There is also a current preview limitation worth planning around: hidden columns are not supported in data agent schema selection. If your AI behavior depends on hidden columns, test the path before moving away from Prep data for AI.

The model itself still matters. A star schema, clear relationships, explicit measures, sensible data types, and predictable performance make generated DAX easier to validate and faster to run. Source instructions cannot repair a confusing model design.

## Treat the Prep data for AI import as a switch

Teams already using Prep data for AI have an important decision.

Before import, the data agent can continue to use the semantic model's AI data schema, AI instructions, and verified answers. After importing the supported settings into the data agent, that agent stops reading Prep data for AI for this source. It uses only its agent-side source configuration.

The import copies the supported schema and instructions. It does not merge both configurations, and later edits in Prep data for AI do not flow into the data agent automatically.

Verified answers are not imported. Scenarios that depend on them need to be recreated as tested example queries or query templates.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-semantic-model-context/02-switch-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-semantic-model-context/02-switch.webp" alt="Comparison of Prep data for AI before import and data agent source configuration after import"></picture></figure>

I would put a short acceptance checklist around that switch:

1. record the current Prep data for AI schema, instructions, and verified-answer scenarios;
2. import the supported settings;
3. review the selected schema and any hidden-column dependencies;
4. recreate critical verified answers as authored DAX examples or parameterized templates;
5. run the same question set and compare the executed DAX and results;
6. save the configuration and test evidence in the normal release process.

The semantic model's Prep data for AI settings remain available to other experiences that use them. The switch is about what this data agent reads for this semantic model source.

## Use generated DAX and templates for different work

The agent now has two useful query paths.

**Advanced DAX generation** handles questions that need a new query. The tool uses model metadata and active source configuration to identify measures, columns, filters, and business rules. It generates and validates DAX, executes it, and can inspect the result.

**Query templates** handle repeated questions where the calculation structure should stay fixed and only values change. A matched template fills parameters into authored DAX and runs that query directly. It does not generate a different DAX statement.

That makes templates a good fit for questions such as “What were net sales in [region] for fiscal year [year]?” The measure, grouping, and filter logic remain stable while the parameter values change.

Use generated DAX for exploration. Use templates when a common business question needs a controlled query contract.

Do not treat every question as a template. A library of overlapping templates creates another routing problem. Keep the matching boundaries explicit and let generated DAX handle questions outside those boundaries.

## Test the query path, not only the prose

A polished natural-language answer is not proof of a correct result.

For each representative question, capture:

- the source the agent selected;
- the measure and date logic it used;
- whether it generated DAX or matched a saved query;
- the executed DAX and parameter values;
- the returned result;
- the expected result from a trusted comparison.

Include ambiguous terms such as revenue, customer, order date, and fiscal year. Include questions that should route to another source. Include variations of template questions so you can see where matching starts and stops.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-semantic-model-context/03-test-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-semantic-model-context/03-test.webp" alt="Five-part acceptance test set for Fabric data agent semantic model context"></picture></figure>

Run the set again after schema changes, instruction edits, imports, measure changes, and model deployments. Fabric data agent evaluations can support repeatable checks, while source control and deployment pipelines can manage validated configuration changes.

The useful outcome is not a longer prompt. It is a smaller, clearer configuration with evidence that the agent chooses the right source and executes the intended logic.

## A practical operating model

For each semantic model source, keep one short record:

| Area | Decision to record |
| --- | --- |
| Scope | Questions this model should answer |
| Schema | Tables, columns, and measures exposed to the agent |
| Definitions | Preferred measures, dates, fiscal rules, and terminology |
| Query path | Generated DAX, static examples, and templates |
| Migration | Prep data for AI retained or imported |
| Validation | Test questions, expected results, and last run |
| Ownership | Model owner, agent owner, and review date |

This turns semantic context into a maintainable part of the solution. A model change has an owner. An import has an acceptance test. A wrong answer has a traceable configuration path.

Fabric data agents are becoming more capable, but capability alone does not make an agent trustworthy. A focused model, explicit source context, tested DAX, and a repeatable acceptance set do.

## Sources

- [Configure semantic model sources in Fabric data agent](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-semantic-model-sources)
- [MicrosoftDocs change adding semantic model source configuration guidance](https://github.com/MicrosoftDocs/fabric-docs/commit/ab0ef0c39ceb6f2302766339a22a1e769373b529)
- [Add example queries and query templates](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-example-queries)
- [Prepare your data for AI in Power BI](https://learn.microsoft.com/en-us/power-bi/create-reports/copilot-prepare-data-ai)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**<br>
Data, Microsoft Fabric, Power BI, and practical AI<br>
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
