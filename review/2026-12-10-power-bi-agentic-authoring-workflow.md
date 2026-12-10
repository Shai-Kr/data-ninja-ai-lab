---
layout: post
title: "The Power BI Shortcut to Reviewable AI Authoring"
date: 2026-12-10
description: A practical workflow for moving a PBIP project from Power BI Desktop into VS Code with GitHub Copilot, then reviewing and validating the exact change before release.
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

Power BI Desktop can now open the current Power BI Project directly in VS Code, with GitHub Copilot and the Power BI Authoring plugin ready to work with the same project context.

That sounds like a small launcher feature. It is more useful than that.

The new path removes the context-switching work between Power BI Desktop and an AI-assisted development environment. A developer no longer has to leave Desktop, locate the right PBIP folder, open it in VS Code, and reconnect the authoring tool to the project.

The important part is what happens next. Faster authoring is valuable only when the generated change remains visible, reviewable, and testable before it reaches a shared workspace.

PBIP gives teams the right foundation for that workflow because the report and semantic model are stored as project files. GitHub Copilot can help create or edit the content. The team can then inspect the exact files that changed, reload the project in Desktop, validate the result, and release it through the normal source-control path.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/power-bi-agentic-authoring-workflow/01-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/power-bi-agentic-authoring-workflow/01-flow.webp" alt="A reviewable flow from Power BI Desktop to VS Code, PBIP diff review, and validation back in Desktop"></picture></figure>

{% include yt-embed.html id="nTnlCX3A_UM" title="AI Skills for Power BI: One Prompt Redesigned My Report" duration="8:46" kicker="Related PBI 101 walkthrough" %}

## What Microsoft added

The new **Open in VS Code** entry point appears in the Power BI Desktop Home ribbon and the project-name flyout when the current file is a Power BI Project.

The prerequisites are explicit:

- the work must be saved as PBIP, not only PBIX;
- VS Code must be installed;
- agentic authoring requires GitHub Copilot access;
- organization policies must allow the required tools;
- the Power BI Authoring plugin must be installed.

The launcher carries the current report and semantic-model context into VS Code. The Power BI Authoring plugin can help create and edit semantic models, report pages, and report visuals. Microsoft's example asks Copilot to add a visual using fields already in the model and the report's existing theme.

Microsoft also notes that detecting and reloading external PBIP changes in Power BI Desktop is generally available. That closes the loop. VS Code is the authoring surface, while Desktop remains the place where the team can inspect the loaded report and model behavior.

This is the right direction for Power BI development. The interface between the two tools is becoming easier, but the project remains file-based and reviewable.

## Treat the prompt as a change request

A prompt is not a specification and it is not acceptance evidence.

“Add a sales visual” leaves too much open. Which page? Which measure? Which dimension? Which visual type? Which sort order? Which theme settings? What should happen to the existing layout?

A stronger request defines a narrow target:

> On the Executive Summary page, add a clustered bar chart using the existing Sales Amount measure by Product Category. Apply the current report theme, sort by Sales Amount descending, and do not move or resize existing visuals.

That is still not enough to publish the result, but it gives the authoring agent a bounded task and gives the reviewer something concrete to inspect.

Before accepting the change, compare the PBIP diff with the requested scope. If the task was one visual, unrelated measure, relationship, theme, or page changes need an explanation or removal.

The diff is where agentic authoring becomes engineering work. It turns “Copilot changed my report” into “these project files changed for this reason.”

## Use five gates before release

I would put every AI-assisted PBIP change through five gates.

**1. Scope**

Name the exact page, visual, measure, table, relationship, or property the agent may change. Record what must remain untouched.

**2. Diff**

Inspect every changed project file. Confirm that the edit matches the requested scope and that no unrelated objects were modified.

**3. Model validation**

For semantic-model changes, check measure logic, relationships, data types, format strings, descriptions, and security-sensitive metadata. Run trusted test cases for any calculation that changed.

**4. Report validation**

Reload the project in Power BI Desktop. Check field bindings, layout, theme, sorting, filters, interactions, accessibility, and the behavior of nearby visuals.

**5. Release**

Commit the reviewed files with a useful message. Use the existing pull-request, deployment-pipeline, or workspace release process. The AI-assisted path should not bypass the team's normal release controls.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/power-bi-agentic-authoring-workflow/02-gates-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/power-bi-agentic-authoring-workflow/02-gates.webp" alt="Five validation gates for scope, diff, semantic model, report, and release checks"></picture></figure>

## Start with changes that are easy to prove

The best first pilot is not a broad report redesign or a semantic-model refactor.

Start with one visible, bounded change. Adding a visual with existing fields and the current theme is a good candidate because the intended result is easy to describe, the diff should stay small, and the output is easy to inspect in Desktop.

Then try a controlled measure edit. Use a named measure, a clear business rule, and a few trusted expected results. Review the dependency impact and format string before accepting the change.

Broader work should come later, after the team trusts the review path. A multi-page redesign or model refactor can touch many objects and needs a wider regression test.

For the first pilot, collect a small evidence pack:

- the original request;
- the final prompt;
- the PBIP files changed;
- the reviewed diff;
- screenshots or test results from Desktop;
- the reviewer and release decision.

That may sound heavy for one visual. It is not meant to be permanent paperwork. It is how a team learns where the tool is reliable, where prompts need more precision, and which checks can later be automated.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/power-bi-agentic-authoring-workflow/03-pilot-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/power-bi-agentic-authoring-workflow/03-pilot.webp" alt="A staged Power BI agentic-authoring pilot from one visual to a measure edit and broader refactoring"></picture></figure>

## Keep business logic in the model

AI-assisted report authoring can make it tempting to solve each request at the visual layer. That creates the same maintenance problem as manual self-service BI, only faster.

If the requirement introduces reusable business logic, put that logic in the semantic model. Use existing measures when they already define the metric. Do not let a report-page edit create a second definition of revenue, margin, active customer, or fiscal period.

The launcher carries the project context into VS Code, but context is not the same as intent. A well-structured model, useful object names, descriptions, explicit measures, and a consistent report theme give the authoring tool better material to work with. They also make the output easier for a human to review.

The quality of agentic authoring will depend as much on the condition of the PBIP project as on the wording of the prompt.

## A practical operating model

For teams adopting this workflow, I would separate three responsibilities:

- **The author** defines the task, uses Copilot, and explains the resulting change.
- **The reviewer** checks the diff and validates the model or report behavior.
- **The release owner** confirms that the approved commit follows the normal deployment path.

One person can hold more than one role on a small team. The decisions should still be visible.

Track a few practical signals during the pilot:

- time from request to reviewed change;
- number of files changed outside the requested scope;
- defects found during Desktop validation;
- prompt revisions needed before acceptance;
- percentage of proposed changes accepted without manual repair.

These numbers tell you whether the shortcut is reducing delivery time or only moving the effort into cleanup.

## The useful shift

The most useful part of this release is not that Power BI Desktop gained another button.

It gives developers a shorter path from the current PBIP project to an AI-assisted authoring environment, while keeping the result in files that can be inspected and versioned.

That makes a better development loop possible:

1. start from the real project in Desktop;
2. open the same context in VS Code;
3. ask for a bounded change;
4. review the PBIP diff;
5. reload and validate in Desktop;
6. release through source control.

The launcher makes the path faster. PBIP, review, and validation make it production-worthy.

## Sources

- [Agentic Analytics Launcher from Power BI Desktop with VS Code](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/Agentic-Analytics-Launcher-from-Power-BI-Desktop-with-VS-Code/ba-p/5438369)
- [Edit Power BI Desktop project files outside Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-external-editing)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)

---

**Shai Karmani**<br>
Data, Microsoft Fabric, Power BI, and practical AI<br>
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
