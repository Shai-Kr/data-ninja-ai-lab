---
layout: post
title: "The Dataflow Takeover Pattern That Keeps Scheduled Refreshes Running"
date: 2026-12-22
description: A practical Microsoft Fabric runbook for separating Dataflow Gen2 ownership, schedule identity, and connection access after an item takeover.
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

Taking over a Fabric Dataflow Gen2 looks like one administrative action.

Operationally, it can leave three different owners behind:

- the current dataflow owner;
- the identity stored on an existing schedule;
- the identities allowed to use the source and destination connections.

Microsoft has now documented the failure pattern this creates. An on-demand refresh can succeed after takeover while the scheduled refresh continues to fail with a missing or invalid credentials error.

The useful lesson is not “recreate the schedule.”

It is to prove which schedule submitted the failed run, decide who should own it, and replace only that schedule when the evidence says the stored identity is wrong.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/dataflow-takeover-schedule/01-ownership-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/dataflow-takeover-schedule/01-ownership.webp" alt="Comparison of the current Dataflow Gen2 owner and the identity retained by an existing Fabric schedule"></picture></figure>

## The green manual refresh proves less than it appears

A Dataflow Gen2 refresh can run on demand or through the Fabric job scheduler.

For either path, the executing identity needs the required workspace role and permission to use every connection referenced by the dataflow. Workspace membership does not automatically grant access to connection credentials.

After a takeover, the manual test runs as the current owner. That is useful evidence that the item and that user's connection access work.

It does not prove that the existing schedule uses the same identity.

Fabric tracks schedule ownership separately from item ownership. Taking over the item does not transfer the existing schedule or update its authentication context. A schedule can continue submitting runs as the previous user.

That is why this pattern is possible:

1. A new owner takes over the dataflow.
2. The new owner refreshes it successfully on demand.
3. The next scheduled run is submitted by the previous identity.
4. The scheduled run fails because that identity cannot use one or more connections.

The error can look like a connection problem because it is one. The missing detail is which identity attempted the connection.

## Start with identity, not deletion

Open the failed scheduled run in the Monitoring hub and record:

- **Submitted by**;
- the job instance ID;
- the timestamp;
- the Activity ID and Request ID;
- the full error details.

Then ask one operational question:

**Is the submitter the identity that should own this schedule?**

If the answer is yes, recreating the schedule is not the first move. Investigate the connection permissions, stored credentials, and source or destination authorization for that identity.

If the answer is no, the schedule might need replacement. But first you still need to identify the exact schedule that created the run.

This matters when an item has multiple schedules. Timing is not a reliable key. The submitter is not a reliable key either. Two schedules can run near each other or use the same owner.

Delete the wrong one and you have created a second incident.

## Correlate the run to the schedule

Microsoft's documented path uses three identifiers.

First, get the failed run's job instance ID from the Monitoring hub or the **List Item Job Instances** API.

Second, find that value as `JobInstanceId` in the workspace monitoring **item job event logs**. The matching record contains `JobDefinitionObjectId`.

Third, list the item's schedules through the **List Item Schedules** API. Match `JobDefinitionObjectId` to the schedule `id`.

That produces an evidence chain:

`failed run → JobInstanceId → JobDefinitionObjectId → schedule id`

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/dataflow-takeover-schedule/02-correlation-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/dataflow-takeover-schedule/02-correlation.webp" alt="Correlation flow from a failed Dataflow Gen2 scheduled run to the exact Fabric schedule ID"></picture></figure>

The correlation requires workspace monitoring logs collected for that run.

If those logs are unavailable and the schedule cannot be identified unambiguously, stop. Do not guess from the run time and delete a schedule. Microsoft explicitly recommends contacting support before deleting anything in that case.

That is a good operational boundary. A recovery step should reduce uncertainty, not hide it.

## Replace only when the ownership evidence requires it

Once the schedule is identified, compare its actual submitter with the intended owner.

If they differ, record the schedule configuration before changing it:

- recurrence and frequency;
- local time zone;
- start and end times;
- selected days or dates;
- parameter values;
- current schedule ID.

The intended owner then needs:

- the required workspace permissions;
- access to every source connection;
- access to every destination connection;
- valid credentials for those systems.

Only after those checks should that person remove the identified schedule and create its replacement.

Record the new schedule ID. It becomes part of the acceptance evidence.

This is narrower and safer than deleting every schedule or repeatedly taking over the dataflow. The item takeover is not the missing operation. The schedule identity is.

## Verify the replacement schedule, not the dataflow in general

A successful on-demand refresh after the change is still not enough.

A successful run from another schedule is not enough either.

The acceptance test needs to prove that the replacement schedule triggered the run:

1. Wait for, or trigger according to, the replacement schedule.
2. Capture the new run's job instance ID.
3. Find its `JobDefinitionObjectId` in the item job event logs.
4. Match that value to the replacement schedule ID.
5. Confirm **Submitted by** shows the intended owner.
6. Confirm the scheduled run completed successfully.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/dataflow-takeover-schedule/03-acceptance-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/dataflow-takeover-schedule/03-acceptance.webp" alt="Five acceptance gates for replacing a Dataflow Gen2 schedule after takeover"></picture></figure>

If the new schedule submits as the intended identity but the run still fails, move back to the error details and connection permissions. The ownership issue is no longer the leading explanation.

That separation prevents a common support loop where teams keep recreating a schedule even though the current owner still lacks a required connection permission.

## Put takeover into the release checklist

Ownership changes are normal. People move teams, service ownership changes, and operational responsibilities shift.

The problem is treating takeover as the whole transition.

For a scheduled Dataflow Gen2, I would make the handover checklist explicit:

### Item

- Who owns the dataflow now?
- Can that identity edit and refresh it?
- Is the expected version deployed?

### Connections

- Which source and destination connections are referenced?
- Who can use each connection?
- Are the stored credentials still valid?

### Schedules

- How many schedules exist?
- Who owns each schedule?
- Which identity submits each run?
- Are frequency, time zone, parameters, and notifications documented?

### Evidence

- Does one on-demand run succeed as the new owner?
- Does each scheduled path run under the intended identity?
- Can every run be correlated to its exact schedule ID?
- Are Activity ID and Request ID retained for support?

This turns an administrative takeover into a controlled operational release.

## The bigger point

Fabric items increasingly have identities around them, not only inside them.

The identity that owns an item, the identity that schedules it, the identity that executes it, and the identity allowed to use a connection can be different. A green test on one path says nothing about another path unless those identities are part of the evidence.

The new Dataflow Gen2 guidance makes that boundary visible.

Use it.

After a takeover, test the item and every scheduled path separately. Correlate the failed run to the exact schedule before changing anything. Replace only the schedule whose stored owner is wrong, then prove the replacement with IDs rather than assumptions.

That is a small runbook. It can prevent a long refresh incident.

## Sources

- [Dataflow Gen2 refresh](https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-refresh)
- [Job Scheduler in Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/fundamentals/job-scheduler)
- [Item job event logs](https://learn.microsoft.com/en-us/fabric/fundamentals/item-job-event-logs)
- [List Item Job Instances API](https://learn.microsoft.com/en-us/rest/api/fabric/core/job-scheduler/list-item-job-instances)
- [List Item Schedules API](https://learn.microsoft.com/en-us/rest/api/fabric/core/job-scheduler/list-item-schedules)
- [MicrosoftDocs change documenting scheduled refresh failures after takeover](https://github.com/MicrosoftDocs/fabric-docs/commit/1576b9bba7ed173320dc9520ba1ee868a2a57226)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
