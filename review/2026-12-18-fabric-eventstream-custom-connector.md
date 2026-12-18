---
layout: post
title: "The Fastest Safe Path to a Custom Fabric Eventstream Connector"
date: 2026-12-18
description: A practical release path for building, testing, versioning, and operating a custom Kafka Connect source in Microsoft Fabric Eventstream.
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

Microsoft Fabric can now run a custom Kafka Connect source inside Eventstream's managed connector runtime. That opens a useful path for proprietary systems, partner products, and niche sources that do not have a built-in connector.

The shortcut is real, but so is the engineering boundary. Fabric runs the connector. Your team still owns the code, package, configuration contract, payload shape, tests, and release evidence.

The new starter kit is the part I find most useful. It turns connector development into a testable path instead of an upload-and-hope exercise.

{% include yt-embed.html id="p1v7tNulW38" title="Microsoft Fabric Eventstream for Beginners: Step by Step" duration="13:43" kicker="Related PBI 101 walkthrough" %}

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-eventstream-custom-connector/01-release-path-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-eventstream-custom-connector/01-release-path.webp" alt="Release path from source decision through local testing, package upload, Eventstream deployment, and production evidence"></picture></figure>

## Start with the built-in connector decision

Before writing Java, check whether Eventstream already has a built-in connector for the source.

A custom connector adds ownership. Someone must maintain its dependencies, authentication behavior, offsets, error handling, package versions, and compatibility with the source system. That can be the right trade when the source is proprietary or the available connector does not meet the requirement. It should still be an explicit trade.

I would capture five lines before development starts:

- why the built-in catalog does not cover the source;
- who owns the connector code and package;
- which payload format Eventstream should receive;
- how offsets and restart behavior will be validated;
- what evidence is required before a package version reaches production.

This keeps the connector from becoming anonymous integration code.

## Use the starter kit as the executable contract

Microsoft's starter kit is a working Kafka Connect source connector. It includes a local Docker environment, contract tests, package checks, and scripts that exercise the connector end to end.

```bash
mvn verify
bash scripts/local-e2e.sh
```

The local end-to-end test builds the package, starts Kafka and Kafka Connect, creates the connector, reads records from the eventstream topic, and restarts the connector. That last step matters. A source connector is not ready because it emitted one record. It needs to resume from the correct position after a restart.

Keep the kit's platform tests. Add source-specific tests around authentication expiry, rate limits, malformed responses, empty polls, cursors, duplicate delivery, and restart position.

The kit also includes guidance files for AI coding agents. That can speed up implementation, but the acceptance criteria still need to come from the connector contract. An agent can write code. It cannot decide what data loss, duplication, or replay behavior is acceptable for the business.

## Make the payload choice before the package choice

Eventstream offers two built-in value converters for custom connectors:

| Connector output | Data converter | Result |
| --- | --- | --- |
| Kafka Connect `Schema` and `Struct` | JSON | Structured JSON, with schema behavior controlled by configuration |
| Raw `byte[]` containing JSON, CSV, or Avro | None | Bytes pass through to Eventstream |

Avoid doing both. Serializing JSON inside the connector and then selecting the JSON converter can double-encode the value. Sending a `Struct` while using the byte-array converter fails because the output type does not match the converter.

This is not a UI detail. It is the event contract downstream consumers will receive.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-eventstream-custom-connector/02-package-contract-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-eventstream-custom-connector/02-package-contract.webp" alt="Four parts of a custom Eventstream connector package contract covering discovery, configuration, payload, and runtime behavior"></picture></figure>

## Treat `ConfigDef` as a product interface

Fabric reads the connector's `ConfigDef` and uses it to populate the settings designer. Every setting the connector needs should be declared there with a type, default, documentation, group, and display name.

That makes `ConfigDef` more than Java configuration. It becomes the contract between the connector author and the Eventstream user.

Keep constructors, static initialization, and `config()` free of network calls and file I/O. Fabric instantiates the connector and calls `config()` during upload. A hidden dependency at that point can prevent discovery before the source ever starts.

Use system variables for the eventstream topic and connection values where supported. Do not expect uploaded single message transforms or custom converters to run. The current preview supports source connectors with Fabric's built-in converters, not a full arbitrary Kafka Connect installation.

## Package one connector and prove it locally

The uploaded ZIP must contain exactly one concrete source connector and its runtime dependencies. Do not package Kafka Connect, Kafka clients, or SLF4J as normal runtime dependencies. The managed runtime already provides them, and bundled plugin classes can create class-loading conflicts.

A useful pre-upload gate should prove:

1. the package discovers exactly one source connector;
2. every required setting is declared and documented;
3. records use the selected converter contract;
4. offsets advance across filtered and delivered source records;
5. restart resumes from the expected source position;
6. credentials refresh or fail visibly;
7. the connector writes to the single Eventstream topic;
8. payloads stay within the Eventstream event-size boundary.

For third-party connectors, add license, dependency, and vulnerability review. Reuse does not remove software supply-chain ownership.

## Release a new source, not an in-place surprise

Fabric stores multiple package versions in the custom stream connector item. Existing Eventstream sources keep running on the package version they were created with. They do not switch to a new version automatically.

That creates a clean release pattern:

1. upload the new package version;
2. design its settings again because settings do not carry across versions;
3. create a new Eventstream source on the new version;
4. run both versions against a controlled validation window where the source permits it;
5. compare event shape, volume, latency, offsets, and errors;
6. cut over downstream routing;
7. retain rollback evidence before retiring the old source.

Do not treat the absence of an error as proof. Check source status, metrics, runtime logs, and representative records at the destination.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-eventstream-custom-connector/03-release-evidence-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-eventstream-custom-connector/03-release-evidence.webp" alt="Release evidence checklist for a custom Fabric Eventstream connector version"></picture></figure>

## Keep preview and production behavior separate

Data preview creates a connector and task, calls `poll()` once, and does not save offsets. Enable it only when reading is side-effect free, starts quickly, and does not consume or acknowledge source data.

A queue-like source may be valid for production but unsafe for preview. In that case, leave preview off and validate through a controlled Eventstream deployment.

Also test the network boundary explicitly. Private sources can use the streaming virtual network data gateway. Workspace outbound access protection can affect custom connector sources. Connectivity belongs in the acceptance matrix, not in a late production troubleshooting session.

## The practical starting point

Take one low-risk source with a clear cursor or offset. Start from Microsoft's starter kit. Write the payload and restart contract first. Keep the platform tests, add source-specific failure tests, and run the local end-to-end path until restart behavior is repeatable.

Then upload version 1 to a nonproduction workspace, create an Eventstream source, and capture the evidence: package hash, settings version, sample event, offset before and after restart, source metrics, runtime logs, and destination record count.

The feature makes custom connectivity easier. The value comes from using that convenience without giving up release discipline.

## Sources

- [Custom stream connector overview](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/custom-connector-overview)
- [Custom stream connector end-to-end workflow](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/custom-connector-end-to-end-workflow)
- [Develop and deploy a custom stream connector with the starter kit](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/custom-connector-develop-deploy-starter-kit)
- [Custom stream connector design guidance and limitations](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/custom-connector-design-guide-limitations)
- [Microsoft Fabric Eventstreams starter kit](https://github.com/microsoft/fabric-event-streams/tree/main/Custom%20Stream%20Connector/starter-kit)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**<br>
Data, Microsoft Fabric, Power BI, and practical AI<br>
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
