---
layout: post
title: "Build Fabric Data Agents That Understand Your Business"
date: 2026-12-26
description: A practical Microsoft Fabric context architecture for more accurate, reviewable data agent answers across SQL sources.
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

A data agent cannot infer your business from table names alone.

It needs to know that `OrderDate` means submission date, not fulfillment date. It needs the approved join path, the fiscal calendar, the definition of an active customer, and the query pattern that prevents a many-to-many join from doubling revenue.

Microsoft Fabric now has a stronger production answer for that problem. Data agent topics and schema object descriptions are generally available on the standard runtime. Together with schema selection, data source instructions, and example queries, they create a practical context architecture for SQL sources.

The useful part is not the number of configuration options. It is the ability to put each kind of knowledge in the right place, retrieve it when needed, and inspect how it affected the generated query.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-context-architecture/01-layers-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-context-architecture/01-layers.webp" alt="Five-layer context architecture for a Fabric data agent covering schema selection, object descriptions, source instructions, topics, and example queries"></picture></figure>

{% include yt-embed.html id="aBbjOcO4z0Y" title="Fabric Data Agent for Beginners: Step by Step" duration="14:16" kicker="Related PBI 101 walkthrough" %}

## Context is part of the data product

Most agent quality problems are described as prompt problems. That diagnosis is often too shallow.

If the agent selects the wrong table, misunderstands grain, uses the wrong date, or applies the wrong business definition, a better response prompt will not fix the query path. The missing control belongs closer to the data source.

Fabric now gives teams several context surfaces:

- **Schema selection** limits which objects the agent can query.
- **Schema object descriptions** explain the meaning of individual tables, columns, and other SQL schema elements.
- **Data source instructions** provide rules that must apply whenever the source is used.
- **Topics** hold large, subject-specific instructions and retrieve only the relevant sections for a question.
- **Example queries** demonstrate a complete query pattern when prose is not enough.

These are not five versions of the same text box. Each solves a different ambiguity.

Treating context as part of the data product changes the ownership question. A data engineer may own schema and grain. An analytics engineer may own calculations and join paths. A business owner may approve definitions. The agent owner should not invent all three in one prompt.

## Start by reducing the search space

The first control is the selected schema.

Only expose the objects needed for the agent's intended questions. Staging tables, archived copies, technical audit tables, and alternative facts make the query-generation problem harder. If two selected objects contain similar data, document which one is authoritative and when the other should be used.

This is both a quality and governance decision. Schema selection limits generated queries to approved objects. It also removes paths the agent should never consider.

A useful starting inventory records:

| Object | Include? | Why | Owner |
|---|---:|---|---|
| Current sales fact | Yes | Approved source for sales analysis | Analytics engineering |
| Archived sales fact | No | Historical storage, not an analytical source | Data engineering |
| Customer dimension | Yes | Approved customer attributes and keys | Data product owner |
| Raw CRM export | No | Duplicate and unstandardized values | CRM platform owner |

Do this before writing long instructions. A smaller, intentional schema is easier to explain and test.

## Put object meaning next to the object

Schema object descriptions are built for ambiguity at table and column level.

A good table description states the business entity or event, the grain, and the primary purpose. A good column description defines meaning, format, unit, expected values, or special null behavior when those details affect query generation.

For example:

- `AdoptionEvents`: one row for each completed pet adoption. Use `AdoptionDate` as the completion date.
- `StatusCode`: `AP` means approved, `PD` means pending, and `CN` means canceled.
- `Weight`: current animal weight in kilograms. Null means no measurement is available.

Descriptions are especially useful when the schema contains abbreviations, generic names, similar objects, codes, flags, or dates tied to different business events.

Fabric can inherit available descriptions from the source. If a description is edited inside the data agent, that change applies only to the agent and stops receiving updates from the source for that object. That is a useful override, but it creates a maintenance decision. Record why the override exists and who owns it.

Descriptions can also be managed through the Fabric data agent Python SDK. That makes them versionable and repeatable, which matters when the same context must be applied across environments.

## Use source instructions for rules that always apply

Some knowledge spans several objects and must be present every time the agent queries a source.

That belongs in data source instructions:

- authoritative tables and required join paths;
- table grain and deduplication rules;
- default filters, such as current or active records;
- fiscal calendar and time-zone assumptions;
- data freshness and reporting caveats;
- calculations or output fields that must always be included.

Write direct instructions. "Join `EmployeeStatusFact` to `EmployeeDim` on `EmployeeID`" is stronger than "Avoid incorrect employee joins."

The instruction should be testable. If a reviewer cannot inspect a generated query and decide whether the rule was followed, the wording is too vague.

## Use topics for subject-specific business logic

Topics solve a different problem. They let a SQL data source carry up to one million characters of guidance organized by subject. The agent searches that content and passes only the relevant sections to NL2SQL.

That makes topics a good fit for large definitions that should not be sent with every question:

- customer retention;
- inventory availability;
- workforce capacity;
- regulatory reporting;
- regional sales allocation.

A retention topic might define the starting cohort, paid subscription rules, cancellation behavior, region mapping, empty-cohort handling, and the difference between customer retention and revenue retention.

The headings matter. Use the same language people use in questions, and keep each topic self-contained. A topic that depends on three other topics to define one metric is difficult to retrieve and harder to review.

After a test question, Fabric exposes an **Open Data Source Topic** run step. It shows the heading path selected, why it was selected, and the content passed to NL2SQL. That is valuable evidence. You can see whether the agent retrieved the intended business rules instead of guessing from the final answer.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-context-architecture/02-routing-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-context-architecture/02-routing.webp" alt="Decision guide for placing business knowledge in object descriptions, source instructions, topics, or example queries"></picture></figure>

## Show complex query patterns with examples

Some rules are easier to prove with a query than with a paragraph.

Example queries pair a representative natural-language question with a valid query. They are useful for:

- multi-table joins and required preaggregation;
- fiscal periods and relative dates;
- business-specific calculations;
- ranking and window functions;
- filters that map user language to stored values.

Keep each example focused on one reusable pattern. Overlapping examples can pull generation in different directions. An example also ages with the schema, so it needs the same review discipline as production SQL.

Static example queries are available on the standard runtime. Query templates and improved datetime awareness remain preview-runtime features. Runtime selection therefore belongs in the release record. A published agent continues using the runtime configured at publication until it is republished with a different selection.

For production, I would use the standard runtime by default and evaluate preview behavior in a separate acceptance lane.

## Avoid the context duplication trap

The fastest way to make this architecture hard to maintain is to repeat the same rule everywhere.

If the definition of an active customer appears in a column description, source instructions, two topics, and three examples, the next policy change creates five chances for drift.

Use a simple placement rule:

| Knowledge | Best location |
|---|---|
| Meaning of one object | Schema object description |
| Rule that applies to every source query | Data source instruction |
| Large guidance for one business subject | Topic |
| Complex reusable query shape | Example query |
| Allowed query surface | Schema selection |

Cross-reference concepts in your operating documentation, but keep the executable rule in one context surface whenever possible.

## Build a context release gate

Context changes can alter generated SQL without changing the underlying model. They deserve a small release process.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-data-agent-context-architecture/03-gate-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-data-agent-context-architecture/03-gate.webp" alt="Six production checks for Fabric data agent answers covering source, retrieved context, approved objects, business logic, evidence, and regression testing"></picture></figure>

### 1. Source routing

Confirm the question reaches the intended data source. Test similar sources and ambiguous wording, not only the obvious happy path.

### 2. Context retrieval

For topic-based questions, inspect the run step. Verify the expected heading path and instructions were passed to NL2SQL.

### 3. Object selection

Review the generated query. It should use only approved tables, columns, views, and join paths.

### 4. Business logic

Check grain, dates, time zones, filters, status values, calculations, and empty-set behavior against the approved definition.

### 5. Evidence

Keep the test question, generated query, result, expected outcome, and reviewer together. A polished answer without its query path is weak release evidence.

### 6. Regression

Test direct questions, alternate phrasing, ambiguity, boundary dates, and questions requiring more than one topic. Repeat the suite when schema, definitions, examples, or runtime changes.

A context change is ready when both the query path and the answer still hold up.

## The practical payoff

The GA milestone matters because topics and schema object descriptions are now available on the stable standard runtime, alongside static examples and the broader instruction model.

That gives teams a cleaner way to separate scope, meaning, always-on rules, subject knowledge, and complex query patterns. It also provides review points before the answer reaches a user.

The result is not an agent that magically understands the company.

It is an agent whose understanding can be designed, inspected, tested, and maintained.

That is the production advantage.

## Sources

- [What's new in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/fundamentals/whats-new)
- [Data agent context](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-context)
- [Use topics in a Fabric data agent](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-topics)
- [Add schema object descriptions to a data agent](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-schema-object-descriptions)
- [Best practices for improving data agent query generation](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-configuration-best-practices)
- [Fabric data agent runtime](https://learn.microsoft.com/en-us/fabric/data-science/data-agent-runtime)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
