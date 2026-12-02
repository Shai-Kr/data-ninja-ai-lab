---
layout: post
title: "A Safer Way to Test dbt Fusion in Microsoft Fabric"
date: 2026-12-02
description: A practical pilot for validating dbt Fusion 2.0.0 in Fabric dbt Job before changing scheduled or pipeline-driven transformations.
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
  .article-body pre code { white-space: pre-wrap; overflow-wrap: anywhere; }
  .subscribe-orbit { display: none; }
}
.review-visual { width: 100%; max-width: 100%; margin: 34px 0 10px; overflow: hidden; }
.review-visual img { display: block; width: 100%; max-width: 100%; height: auto; }
</style>

**Review draft. Direct link only.**

Microsoft Fabric dbt Job now supports dbt Fusion 2.0.0 in public preview for Fabric Data Warehouse and Snowflake.

That is useful, but the runtime selector is the least interesting part of the change. The real work is proving that an existing project produces the same trusted result when its parser, compiler, and execution engine change.

Fabric gives teams a practical starting point. The job can stay on **Compatible**, which uses the supported dbt Core runtime, or move to **Latest Fusion**. The saved version belongs to the dbt Job, so schedules and pipeline activities use it too. You cannot override the version inside an individual pipeline activity.

This makes the dbt Job the release boundary. I would test the preview with one representative project, preserve a known Core baseline, and require explicit evidence before changing any scheduled production path.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-dbt-fusion-pilot/01-runtime-choice-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-dbt-fusion-pilot/01-runtime-choice.webp" alt="Comparison of the Compatible dbt Core runtime and Latest Fusion preview in Fabric dbt Job"></picture></figure>

## Start with a representative project

Do not begin with the easiest project in the workspace. Pick a small project that still exercises the features that can change the decision:

- packages and macros used in real transformations;
- incremental models and their merge behavior;
- tests that check both schema and business rules;
- seeds, snapshots, or selectors if the team depends on them;
- the Fabric Warehouse or Snowflake adapter used in production;
- at least one scheduled or pipeline-driven execution path.

The preview documentation requires a project and packages compatible with dbt Fusion 2.0.0. That compatibility should be demonstrated, not assumed from a successful parse.

A run that completes but skips an expected model is not a pass. Neither is a run that creates tables with different types or produces a different incremental result.

## Freeze the Core baseline first

Before switching versions, run the project on **Compatible** and retain enough evidence to compare the result:

| Evidence | What to retain |
| --- | --- |
| Job configuration | Adapter, connection, schema, threads, fail-fast, full-refresh setting |
| Project scope | Commit, package versions, selectors, model and test counts |
| Output | Target objects, row counts, data types, key business totals |
| Execution | Start and end time, status, failed node, logs |
| Operations | Schedule or pipeline path and the identity that runs it |

Use the same project commit and input data window for the Fusion run. Otherwise, a runtime comparison becomes a comparison of several changes at once.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-dbt-fusion-pilot/02-pilot-flow-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-dbt-fusion-pilot/02-pilot-flow.webp" alt="Four-step pilot flow for testing dbt Fusion against a compatible runtime baseline"></picture></figure>

## Treat the version as job configuration

The current setup flow is short:

1. Open the Fabric dbt Job.
2. Hard-refresh the page if the Fusion option is not visible.
3. Open **dbt configurations**, then **General**.
4. Change **Version** from **Compatible** to **Latest Fusion (preview)**.
5. Apply the setting and run the job.

The saved choice also affects future schedule and pipeline executions for that job. This is why a preview test should use a dedicated job or a controlled test window. Switching a shared job can change more than the manual run in front of you.

The rollback is equally explicit: return the version to **Compatible**, apply it, and rerun the known baseline. Record who owns that decision before the pilot starts.

## Compare correctness before speed

dbt Fusion is rebuilt in Rust and is designed for faster parsing, compilation, and execution. That is a reason to test it, not evidence that a specific project will improve.

Compare in this order:

1. **Project compatibility:** Did packages, macros, selectors, and materializations behave as expected?
2. **Output correctness:** Are object names, types, row counts, tests, and business totals equivalent?
3. **Incremental behavior:** Did the second run process only the intended change and preserve keys?
4. **Operational behavior:** Did the schedule or pipeline activity use the saved version and expose useful failure evidence?
5. **Timing:** Only after the first four pass, compare parse, compile, and total job duration across repeated runs.

One fast run is noise. Use several runs with the same project, same selector, and comparable source state. Report the median and the slowest run, not only the best result.

## Define a promotion contract

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-dbt-fusion-pilot/03-release-gates-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-dbt-fusion-pilot/03-release-gates.webp" alt="Five release gates for promoting a Fabric dbt Job to the Fusion preview runtime"></picture></figure>

I would promote a project only when all five conditions are true:

- the adapter is supported by the preview;
- the project and its packages pass the compatibility run;
- generated objects and business checks match the Core baseline;
- scheduled and pipeline-driven runs use the intended saved version;
- the team has tested the return to **Compatible** and named the rollback owner.

Keep the first production promotion narrow. One job, one owner, one observation window. Do not switch an entire workspace because one project completed successfully.

## What this preview changes

The useful part of Fabric's implementation is that teams can test Fusion inside the managed dbt Job experience instead of building a separate orchestration path. Scheduling, monitoring, connections, and the existing job boundary stay in place.

The tradeoff is that the runtime choice becomes shared job configuration. That deserves the same discipline as an adapter, package, or deployment change.

Start with a known Core baseline. Test the project that represents real complexity. Compare correctness before timing. Keep **Compatible** as a tested recovery path until the preview has earned a wider rollout.

## Sources

- [Configure dbt Fusion 2.0.0 in dbt Job (Preview)](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-v2-public-preview)
- [dbt Job in Microsoft Fabric overview](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-job-overview)
- [Configure a dbt Job in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-factory/dbt-job-configure)
- [MicrosoftDocs change adding dbt Fusion guidance](https://github.com/MicrosoftDocs/fabric-docs/commit/dae72b4d)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
