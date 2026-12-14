---
layout: post
title: "Make OneLake the Access Path for Iceberg Without Moving the Table"
date: 2026-12-14
description: A practical production contract for using OneLake shortcut path rewriting to read existing Apache Iceberg tables without copying data or changing source metadata.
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

Apache Iceberg tables carry paths inside their metadata. A shortcut can expose the files through OneLake, but an absolute path inside a metadata JSON file or manifest can still send the reader back to the original storage account.

That detail decides whether the design is genuinely governed through OneLake or only starts there.

Microsoft has now made Iceberg path rewriting for OneLake shortcuts generally available. OneLake rewrites supported absolute references as the metadata is read. Snowflake, PyIceberg, and other Iceberg readers can stay on the OneLake access path while the original table remains in Amazon S3, Azure Data Lake Storage, or Google Cloud Storage.

No second data copy. No rewritten metadata tree to maintain. No change to the source files.

The useful architecture is bigger than the feature checkbox. It is an access contract that covers the source connection, OneLake permissions, metadata behavior, reader configuration, and acceptance evidence.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/onelake-iceberg-access-path/01-access-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/onelake-iceberg-access-path/01-access.webp" alt="Existing Iceberg table accessed by a reader through a OneLake shortcut and read-time path rewriting"></picture></figure>

## Why the shortcut needs path rewriting

An Iceberg table is a graph of metadata and data files.

The top-level metadata points to snapshots. Snapshots point to manifest lists. Manifest lists point to manifests. Manifests point to data files and delete files. Many existing tables store those references as absolute paths.

Suppose a table lives in S3 and a OneLake shortcut exposes its folder. A reader opens the metadata through OneLake. Without rewriting, the next reference can still be an `s3://` path. The reader now needs direct S3 connectivity and credentials, or the read stops.

The shortcut exposed the folder, but the table's own metadata bypassed the intended route.

Path rewriting fixes that at read time. OneLake returns supported references as OneLake paths, so the reader continues through the shortcut. Microsoft documents coverage across metadata JSON, manifest lists, manifests, data-file references, and supported position-delete files.

That turns OneLake from an entry point into the actual access path.

## The source remains the source

The part I like most is what the feature does not create.

There is no second metadata tree that needs synchronization. OneLake does not modify the source table. It does not convert the table to another format. Existing engines and pipelines that use the original location can continue to do so.

The rewrite exists in the response returned through OneLake.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/onelake-iceberg-access-path/02-boundary-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/onelake-iceberg-access-path/02-boundary.webp" alt="Iceberg metadata references rewritten in the OneLake response while source files remain unchanged"></picture></figure>

That distinction gives teams a cleaner operating model:

| Concern | Owner |
| --- | --- |
| Table snapshots and source files | Existing Iceberg platform |
| Source connectivity | OneLake shortcut connection |
| Access through Fabric | OneLake permissions |
| Reader endpoint | OneLake table path |
| Rewritten metadata response | OneLake |
| Validation and support evidence | Platform team |

The table can remain owned by the platform that writes it. OneLake can provide a consistent route for supported readers without introducing a copy pipeline between them.

## Zero-copy still needs a production contract

"No copy" is an architecture property. It is not proof that the table is ready for production consumption.

I would start with one representative table, not the easiest table in the estate. Pick one with multiple snapshots and the delete behavior your workloads actually use. Connect it with a OneLake shortcut, configure one reader against the OneLake path, and record the expected result.

Then test six things.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/onelake-iceberg-access-path/03-contract-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/onelake-iceberg-access-path/03-contract.webp" alt="Six-check production acceptance contract for Iceberg path rewriting through a OneLake shortcut"></picture></figure>

### 1. Prove the source connection

The shortcut still needs a valid connection to its source. Path rewriting does not replace source authentication or network access. Record which connection the shortcut uses, who owns it, and how its credentials are rotated.

### 2. Prove the OneLake identity

The reader needs the intended OneLake permissions. Test with the production identity, not an administrator account that can hide a missing permission.

### 3. Prove the current snapshot

Read a known snapshot through the OneLake path and compare row counts or a stable business aggregate with the source platform. The acceptance result should say which snapshot and which query were checked.

### 4. Prove delete behavior

Microsoft specifically calls out supported position-delete references. Use a table that exercises the delete pattern you expect, then verify the returned rows. Do not infer delete compatibility from a simple append-only table.

### 5. Prove a source update

Create or wait for a new source snapshot. Confirm that the reader sees it through OneLake without a copy job or manually rewritten metadata. This is the practical test of the operating benefit.

### 6. Keep evidence

Record the source location, shortcut, reader, identity, test query, expected result, actual result, owner, and review date. If a future snapshot fails, the support team has a known-good contract to compare against.

## Where this fits in an open lakehouse

An open lakehouse has several independent choices:

- where the data files live;
- which table format describes them;
- which catalog helps users find them;
- which identity controls access;
- which path readers use.

Iceberg path rewriting changes the last choice without forcing a change to the first three.

That is useful in mixed estates. A team can keep an Iceberg table where it is produced, continue using its existing workloads, and give selected consumers a OneLake path. The benefit is not a vague promise of openness. It is a smaller integration surface: one governed route instead of direct source access for every reader.

The source connection and permissions still matter. The reader still needs to use the OneLake path. Unsupported table behavior still needs testing. Those are normal production responsibilities, and they are easier to manage when they are written down.

## The practical rollout

My rollout would be intentionally small:

1. choose one representative Iceberg table;
2. create the OneLake shortcut at the table folder;
3. point one supported reader at the OneLake path;
4. validate the current snapshot and delete behavior;
5. validate one new source snapshot;
6. save the evidence and assign an owner;
7. turn the result into a reusable onboarding checklist.

The general availability milestone matters because it removes the need to maintain another set of rewritten metadata for this access pattern. The engineering value comes from the contract around it.

When that contract is repeatable, OneLake can become the access path for existing Iceberg tables without becoming another place where the table has to live.

## Sources

- [Iceberg path rewriting for OneLake shortcuts (Generally Available)](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Iceberg-path-rewriting-for-OneLake-shortcuts-Generally-Available/ba-p/5464414)
- [Use Apache Iceberg tables in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/onelake/onelake-iceberg-tables)
- [OneLake and the Open Lakehouse: Apache Iceberg, Polaris, and Ossie](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/OneLake-and-the-Open-Lakehouse-Celebrating-progress-and-what-s/ba-p/5465560)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**<br>
Data, Microsoft Fabric, Power BI, and practical AI<br>
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
