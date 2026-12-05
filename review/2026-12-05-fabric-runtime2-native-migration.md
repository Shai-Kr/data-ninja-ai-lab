---
layout: post
title: "The Fabric Spark Upgrade That Gives Teams More Speed and Support Runway"
date: 2026-12-05
description: A practical migration playbook for moving Fabric Spark workloads to Runtime 2.0 with the Native Execution Engine, including correctness, compatibility, fallback, and release evidence.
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

Microsoft has made the direction for Fabric Spark clearer.

The Native Execution Engine is generally available. Native acceleration for CSV and JSON is generally available. Microsoft now recommends Runtime 2.0 with the native engine for supported workloads, while Runtime 1.3 is in the end of support announced stage.

That is more than a version update. It is a new production baseline: Spark 4.1, Delta Lake 4.2, Python 3.13, Java 21, and a vectorized execution path that can keep supported work columnar.

I would still avoid treating this as a global toggle exercise. The right migration proves four things in order: the workload still produces the same result, its dependencies still work, the physical plan actually uses native execution, and the team has a tested JVM fallback for the cases the native engine does not support.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-runtime2-native-migration/01-baseline-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-runtime2-native-migration/01-baseline.webp" alt="Migration from Fabric Runtime 1.3 to Runtime 2.0 with native execution as a controlled platform release"></picture></figure>

## The baseline has changed

Runtime 2.0 has been generally available since August 2026. The important December update is that Microsoft has now aligned the guidance across the runtime, native-engine, monitoring, troubleshooting, and Lakehouse documentation.

For supported workloads, the recommended combination is Runtime 2.0 with the Native Execution Engine. Runtime 1.3 remains compatible with the engine, but its lifecycle status is now end of support announced. Microsoft has not published an end date in this guidance, so the useful response is a planned migration, not an invented deadline.

The native engine is based on a vectorized path. Microsoft documents generally available native readers for CSV and JSON, plus support for Parquet and Delta workloads. The environment-level acceleration setting can make the choice inheritable by new notebook sessions and Spark job definitions.

That inheritance is useful, but it raises the blast radius. One environment change can affect several workloads. I would promote the new baseline through a representative pilot before changing a shared production environment.

## Start with a workload inventory

List every notebook and Spark job definition attached to the environment. For each one, capture:

- the current runtime and environment;
- libraries and pinned versions;
- source and destination formats;
- whether it uses Structured Streaming, ANSI mode, XML, or managed private endpoints;
- expected row counts, schemas, and business totals;
- current duration, compute profile, and failure history;
- an owner who can approve the output.

This inventory quickly separates migration candidates from workloads that should remain on the standard Spark JVM engine for now.

Microsoft's current limitations are explicit. Native execution does not support Structured Streaming, XML acceleration, ANSI SQL mode, or storage access through managed private endpoints. Some Python libraries and deeply nested complex-type operations can also fall back to the JVM path.

That does not make the feature weak. It gives the team a usable routing decision.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-runtime2-native-migration/02-admission-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-runtime2-native-migration/02-admission.webp" alt="Five-part admission test for dependencies, correctness, native coverage, fallback, and operations"></picture></figure>

## Build one representative pilot

Choose a workload with enough complexity to expose compatibility issues, but not the most critical job in the estate.

A good pilot might read Delta and JSON data, perform joins and aggregations, call one approved UDF, and write a Delta result that feeds a known report or reconciliation query.

Run the current production baseline first. Save:

- input versions or timestamps;
- output schema and row count;
- key business totals;
- the Spark physical plan;
- execution duration and compute settings;
- job and session identifiers.

Then move the pilot to Runtime 2.0 without enabling native execution. Republish the environment, start a new session, and run the same inputs. Resolve runtime and dependency differences before adding another variable.

Only after that baseline passes would I enable native execution.

## Prove that the engine is doing work

A faster run does not prove that the Native Execution Engine handled the query. Cache state, source variability, cluster startup, and data layout can all change timing.

Microsoft recommends checking the Spark UI for native operators such as `Transformer`, `NativeFileScan`, or `VeloxColumnarToRowExec`. The execution graph also distinguishes native and JVM work. `df.explain()` gives another view of the physical plan.

Capture the plan with native execution enabled. Then compare it with the standard engine path.

The release evidence should answer:

1. Which operators stayed on the native path?
2. Where did the workload fall back to the JVM engine?
3. Did both paths return the same schema, row count, and business totals?
4. Was the timing improvement repeatable across several warm runs?
5. Did retries, monitoring, and downstream consumers behave the same way?

Do not lead with a speedup percentage unless the test controls the same inputs, configuration, and output. Microsoft cites benchmarks of up to six times faster for some TPC-DS workloads. That is a product benchmark, not a promise for an individual pipeline.

## Make the fallback explicit

The standard Spark engine remains part of the design.

For a reproducible native-engine error, Microsoft recommends running the affected query with native execution disabled to isolate the issue. If the JVM path succeeds, keep the full error, code, and results from both runs for the support case. That comparison helps diagnosis, but it does not prove the root cause by itself.

For notebooks, query-level configuration can switch the engine for the affected work. For a Spark job definition, use the Spark Compute configuration rather than notebook magic. Keep those two configuration paths separate in the runbook.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-runtime2-native-migration/03-lanes-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-runtime2-native-migration/03-lanes.webp" alt="Three workload lanes for native execution, standard JVM Spark, and engine comparison during investigation"></picture></figure>

## Use a staged promotion

I would promote the change in four steps.

### 1. Compatibility

Move the pilot to Runtime 2.0 with native execution off. Republish the environment and prove libraries, connectors, schemas, and outputs.

### 2. Native coverage

Enable the native engine for the pilot. Inspect the physical plan and record the operators that use the native path or fall back.

### 3. Operational acceptance

Run scheduled and manual paths. Test one retry. Check monitoring, ownership, alerts, output timing, and downstream consumers.

### 4. Controlled expansion

Promote one workload family at a time. Keep a dated exception list for workloads that still need the JVM engine or Runtime 1.3 while their dependencies are corrected.

The rollback should be simple: preserve the prior environment configuration, know which sessions require a restart, and keep the output comparison query ready.

## The practical payoff

Fabric teams now have a stronger Spark baseline and a clearer support direction.

Runtime 2.0 gives the platform a newer engine and longer support runway. Native execution can accelerate supported work without rewriting the transformation logic. CSV and JSON acceleration being generally available makes the value relevant to ingestion and ETL workloads, not only curated Delta tables.

The useful move is a measured platform upgrade. Inventory the estate. Prove Runtime 2.0 compatibility first. Add native execution second. Inspect the physical plan. Keep a JVM lane. Promote only after the same business result survives the change.

That is how a performance feature becomes a production standard.

## Sources

- [Native execution engine for Fabric Data Engineering](https://learn.microsoft.com/en-us/fabric/data-engineering/native-execution-engine-overview)
- [Fabric Runtime 2.0](https://learn.microsoft.com/en-us/fabric/data-engineering/runtime-2-0)
- [Migrate from Fabric Runtime 1.3 to Runtime 2.0](https://learn.microsoft.com/en-us/fabric/data-engineering/runtime-2-0-migration-guide)
- [Spark monitoring best practices in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-engineering/spark-monitoring-best-practices)
- [MicrosoftDocs change recommending Runtime 2.0 with native execution](https://github.com/MicrosoftDocs/fabric-docs/commit/9bc029ef76aba73d4d99ae89a950d59abb4e6bb7)
- [MicrosoftDocs change documenting Native Execution Engine general availability](https://github.com/MicrosoftDocs/fabric-docs/commit/e78a9d16205212ada496ea052a519d4ccd0f3171)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
