---
layout: post
title: "The Fabric Policy Pattern That Makes Governance Repeatable"
date: 2026-12-17
description: A practical source-controlled rollout pattern for Microsoft Fabric item creation policies, with test capacity validation, complete-rule deployment, and release evidence.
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

Fabric governance usually starts as a list of decisions in a document: which teams can create which item types, where experimentation belongs, and what stays out of production capacities.

The hard part is making those decisions repeatable across capacities without turning every change into a manual admin exercise.

The new Fabric policies preview gives administrators a useful control point. A policy set is a Fabric item. When it is activated on a capacity, its rules can restrict item creation by item type and workspace. The stronger opportunity is to treat that policy as a versioned release artifact, with a template, capacity-specific inventory, test evidence, and an owner.

That is how a governance decision becomes an operating model.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-policies-release-pattern/01-policy-evaluation-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-policies-release-pattern/01-policy-evaluation.webp" alt="Flow showing how Fabric evaluates an item creation request through rules, conditions, and an allow or block decision"></picture></figure>

## Start with the decision, not the rule syntax

Before writing a policy, define the operating boundary in plain language.

For example:

- engineering teams can create approved data engineering items in named engineering workspaces;
- approved automation teams can create Activator items and Fabric data agents in named business automation workspaces;
- covered item types are blocked everywhere else on that capacity;
- experimental workloads belong on a test capacity, away from production capacity pressure.

This forces three ownership questions into the open: who owns each workspace, which item types are approved there, and who can approve an exception.

Only then should the team translate the decision into Fabric policy rules.

## Understand the three layers of the decision

The Allow item creation policy has three configurations: Allow all, Blocked, and Advanced. Advanced is where the practical governance pattern appears because a request must match an Allow rule. A covered request that matches no Allow rule is blocked.

The evaluation logic is specific:

- Fabric uses OR between policy rules. One complete Allow rule must match.
- Fabric uses AND between conditions inside a rule. Every condition in that rule must match.
- AnyOf uses OR inside a condition. One listed value can satisfy that condition.

This is easy to misread when a policy grows. A user may match the right item type but the wrong workspace. That is a blocked request because the complete rule did not match.

There is another boundary worth keeping explicit: policies do not grant workspace access, and they do not override the effective **Users can create Fabric items** setting. Testers need the required permissions and settings before a policy test is meaningful. Otherwise, a permission failure can be mistaken for a policy decision.

## Separate the reusable pattern from capacity configuration

Microsoft's example uses around 100 capacities. Rebuilding the same rules by hand would create drift almost immediately.

I would keep two artifacts in source control:

1. **A policy template** that defines the rule pattern, naming, approved item types, and deployment sequence.
2. **A capacity inventory** that supplies the workspace IDs, owners, environment, and exception contact for each target capacity.

The template answers, “What is our governance design?” The inventory answers, “Where does this design apply on this capacity?”

That separation matters because a shared design does not mean every capacity has identical workspace IDs or owners. It also makes review cleaner. A change to the rule pattern deserves architecture review. Adding a newly approved workspace is a configuration change with a different owner and risk profile.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-policies-release-pattern/02-rollout-loop-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-policies-release-pattern/02-rollout-loop.webp" alt="Governance rollout flow from a reusable policy template and capacity inventory through validation, deployment, and drift maintenance"></picture></figure>

## Validate one capacity before scaling the rollout

Choose a test capacity and create a small acceptance matrix. Test the paths that should work and the paths that should fail.

| Creation request | Engineering workspace | Automation workspace | Unlisted workspace |
| --- | --- | --- | --- |
| Approved engineering item | Allow | Block | Block |
| Activator or Fabric data agent | Block | Allow | Block |
| Another governed item type | Block | Block | Block |

Run the matrix with a user who has the underlying workspace permissions. Record the user, workspace, item type, expected result, actual result, policy version, and timestamp.

Negative tests are as important as successful creation. A governance policy is doing useful work when the approved path remains open and the adjacent paths stay closed.

For a production rollout, I would add a few operational cases:

- a workspace that was reassigned to another capacity;
- an empty approved-workspace list;
- a user with insufficient workspace permission;
- a rule update applied to an already-active policy set;
- a failed asynchronous operation that must be recorded and retried deliberately.

## Treat rule replacement as a release risk

The REST API guidance matters here: applying item creation rules replaces the existing rules rather than merging a partial update.

That changes the safe deployment model. Automation should build the **complete intended rule set** for a capacity, compare it with the current active set, and apply the full replacement only after validation.

A sensible sequence is:

1. discover the target capacities;
2. read the active policy set;
3. create or inspect the capacity-scoped set in the management workspace;
4. generate the complete intended rules from the template and inventory;
5. validate rule and condition limits;
6. apply the rules and wait for asynchronous operations;
7. activate the set when needed;
8. record the outcome and continue to the next capacity.

Updates to an already-active set do not require reactivation, which makes write access especially sensitive. Editors can change rules that are already enforcing a production boundary. Restrict policy-set write access and keep the deployment identity separate from casual administration.

The preview also has practical scale limits. Microsoft's example calls out batches of up to 50 workspace IDs per condition and no more than 50 rules for the capacity-scoped policy. Do not remove the workspace condition to represent an empty list. Generate the safe empty state explicitly.

## Keep release evidence with the policy version

The API response proves that Fabric accepted a request. It does not prove that the governance design is correct.

I would require a compact evidence package before activation:

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-policies-release-pattern/03-release-evidence-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-policies-release-pattern/03-release-evidence.webp" alt="Six release evidence checks for Fabric policies covering ownership, scope, positive and negative tests, replacement safety, and operations"></picture></figure>

| Evidence | What it should show |
| --- | --- |
| Ownership | Capacity admin, policy editor, workspace owner, exception owner |
| Scope | Covered item types and explicit workspace lists |
| Positive tests | Approved item types can be created in approved workspaces |
| Negative tests | Wrong item types, workspaces, and users fail as expected |
| Replacement safety | The generated payload contains the complete intended rules |
| Operations | Activation result, errors, communication, and rollback path |

Keep that evidence beside the policy template and capacity inventory. When a workspace is created, moved, or retired, update the inventory and rerun only the affected acceptance tests.

## Make the exception path part of the design

A restriction without an exception process becomes a support queue.

Tell teams what is governed, why it is governed, where experimental work belongs, and how to request a change. The exception owner should be visible in the capacity inventory. An exception should have a reason, scope, expiry or review date, and evidence that the broader pattern should or should not change.

This is also where adoption gets easier. A policy does not have to mean “no.” It can mean “yes, in the workspace designed for this workload, with the owner and capacity boundary already known.”

## The practical starting point

Pick one test capacity. Define two approved workspace groups and a small set of covered item types. Write the acceptance matrix before writing the rules. Store the template and inventory in Git. Deploy the complete intended rule set, then capture both successful and blocked creation evidence.

Once that works, the same pattern can scale capacity by capacity without pretending every capacity is identical.

Fabric policies provide the enforcement point. The real governance win comes from the release discipline around them: explicit ownership, source-controlled intent, negative testing, complete replacements, and a maintained inventory.

## Sources

- [Plan your Fabric governance architecture with policies (Preview)](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blog/Plan-your-Fabric-governance-architecture-with-policies-Preview/ba-p/5467448)
- [Microsoft Fabric policies overview](https://learn.microsoft.com/en-us/fabric/governance/fabric-policies-overview)
- [Item creation policies](https://learn.microsoft.com/en-us/fabric/governance/fabric-policies-item-creation)
- [Fabric policies REST API](https://learn.microsoft.com/en-us/fabric/governance/fabric-policies-rest-api)
- [Skills for Fabric policies CLI](https://github.com/microsoft/skills-for-fabric/blob/main/skills/fabric-policies-cli/SKILL.md)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**<br>
Data, Microsoft Fabric, Power BI, and practical AI<br>
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
