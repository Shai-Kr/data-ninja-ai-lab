---
layout: post
title: "The Fabric Pattern That Lets AI Agents Start Work Before You Prompt Them"
date: 2026-12-06
description: A practical production pattern for connecting Microsoft Fabric Activator triggers to local AI agents, with clear boundaries for detection, delivery, investigation, recovery, and human control.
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

Most AI agents still wait for someone to type a prompt.

Microsoft has now documented a different pattern for Fabric Activator: let Activator monitor an event or real-time stream, let a background caller retrieve a new activation, and deliver that activation into a local coding-agent session for investigation.

This changes where the workflow starts. A capacity threshold, failed job, workspace event, or operational condition can become the first message in the agent session.

The useful part is not the demo prompt. It is the separation of responsibilities. Fabric watches the condition. The caller handles delivery. The agent investigates with approved evidence. That boundary makes the workflow testable, replaceable, and much easier to govern.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-activator-triggered-agents/01-trigger-loop-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-activator-triggered-agents/01-trigger-loop.webp" alt="Flow from a Fabric event or real-time stream through Activator and a background caller to a local AI agent"></picture></figure>

{% include yt-embed.html id="R2eB3odh-OQ" title="Fabric Activator for Beginners: Step by Step" duration="13:06" kicker="Related PBI 101 walkthrough" %}

## The architecture is polling, not magic

Activator monitors the source continuously and records an activation when the rule fires. A background caller uses the Activator remote MCP server to poll the specific Activator item for new events. It saves a continuation cursor, then the agent host delivers the activation into the local session.

The local agent is not connected directly to the source. It also does not keep receiving work merely because the Activator rule is running.

Microsoft is explicit about that boundary: Activator continues monitoring while the local agent is closed, but the agent receives and investigates activation messages only while its application and background poller are running.

That distinction matters for production design. A stopped poller is a delivery outage, not a monitoring outage. The runbook needs to tell operators how to detect the gap, restart the caller, and decide what to do with activations that accumulated while it was unavailable.

## Start with one condition and one investigation

The new guidance includes two useful examples:

- a Fabric capacity event fires when `interactiveDelayThresholdPercentage` crosses above 80;
- a bicycle-station stream fires when a station has no empty docks for one minute.

The first is a good platform-operations example. The second shows that the same pattern works with operational data from Eventstream.

For a first implementation, I would choose a condition with a clear grouping key, a measurable threshold, and a known evidence source. A capacity rule grouped by `capacityId` is better than a vague alert that asks the agent to “investigate performance.”

Define the investigation before the rule goes live:

1. What exact activation should start the work?
2. Which metrics or records may the agent read?
3. What evidence must appear in its answer?
4. Which recommendations are safe to make automatically?
5. Which action still needs a person?

An event without an investigation contract is only a smarter notification.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-activator-triggered-agents/02-responsibilities-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-activator-triggered-agents/02-responsibilities.webp" alt="Responsibility split across Fabric Activator, the background caller, and the AI investigation workflow"></picture></figure>

## Keep the three identities visible

This pattern touches at least three access boundaries.

First, someone needs permission to create Activator items in the workspace. A capacity scenario also needs Capacity Admin permission, access to the Fabric Capacity Metrics app, and a supported way for the agent to read the relevant metrics.

Second, the background caller needs access to the Activator remote MCP server and each Activator item it polls. Treat that identity as an operational component. Record who owns it, where it runs, and how its access is revoked.

Third, the investigation needs access to its evidence. Receiving a capacity activation does not automatically give the agent access to the Capacity Metrics app. Receiving a station alert does not supply all recent station readings or location data.

I would keep these permissions separate. The delivery component should not inherit every data permission the investigation might use. That gives the team a smaller blast radius and clearer audit evidence.

## Design for restarts and duplicates

The continuation cursor is part of the production state.

If the caller loses that state, restarts unexpectedly, or runs twice, the team needs a defined outcome. At minimum, capture:

- the Activator item and rule being polled;
- the last successful poll time and continuation cursor;
- the activation identifier delivered to the agent host;
- the agent-session or run identifier;
- the evidence sources queried;
- the final disposition, such as acknowledged, escalated, or ignored.

The practical test is not only “did the agent receive one message?” Stop the caller, allow the rule to fire, restart it, and verify how the workflow handles the missed interval. Then start a second caller accidentally and verify that one activation does not create two uncontrolled investigations.

Microsoft documents the polling mechanism, but your operating model still owns idempotency, retention, alerting, and recovery.

## Treat the agent response as evidence, not authority

For the capacity example, the agent can inspect whether usage recently increased, identify a high-consuming item, and suggest next steps. That is a useful investigation outcome.

It should not automatically move capacity, stop workloads, or change limits unless a separately approved action policy covers those operations.

The same applies to operational streams. Recommending bicycle rebalancing is different from dispatching a crew. Keep the first release read-heavy: gather evidence, rank the likely causes, propose an action, and route it to a person.

This is where event-driven agents become credible. The system should show what fired, what the agent read, what it concluded, and who approved the next action.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-activator-triggered-agents/03-acceptance-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-activator-triggered-agents/03-acceptance.webp" alt="Five-part acceptance checklist for an Activator-triggered AI agent workflow"></picture></figure>

## A practical release sequence

I would release this pattern in five steps.

### 1. Prove the rule

Use a controlled event to fire the condition. Verify the grouping key, threshold, running state, and the activation in the rule's History tab.

### 2. Prove delivery

Start the background caller. Confirm that it polls the correct Activator item, retrieves the activation once, saves its cursor, and delivers the expected context.

### 3. Prove the investigation

Give the agent access to named evidence sources. Require identifiers, timestamps, and supporting values in the response. A plausible explanation without traceable evidence does not pass.

### 4. Prove recovery

Stop and restart the caller. Test a missed interval, duplicate delivery, expired access, and an unavailable evidence source. Decide which failures retry and which ones escalate.

### 5. Prove human control

Document how to stop the rule, stop the caller, revoke access, cancel an investigation, and review the result. Keep external changes behind an explicit approval boundary until the action policy is mature.

## The bigger opportunity

Fabric Activator can now be more than the last step before a Teams notification.

It can become the detection layer for an agent workflow. The agent does not need to scan every source repeatedly or wait for a human to notice the issue. It can start with a specific activation and a defined investigation contract.

The architecture is still simple enough to reason about: monitor, deliver, investigate, control.

That is a strong foundation for practical AI operations. Start with one rule. Keep the permissions narrow. Preserve the cursor and evidence. Prove recovery. Let the agent recommend before it acts.

## Sources

- [Connect a local AI agent to Activator triggers (preview)](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/data-activator/activator-trigger-driven-agents)
- [Get started with the remote MCP server for Activator](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/mcp-remote-activator)
- [MicrosoftDocs change adding the trigger-driven agent guidance](https://github.com/MicrosoftDocs/fabric-docs/commit/3b640a6d01fd02f29b387420561a48551c4a6d86)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**  
Data, Microsoft Fabric, Power BI, and practical AI  
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
