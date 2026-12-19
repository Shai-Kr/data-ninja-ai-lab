---
layout: post
title: "The Safer Way to Connect Fabric Spark to External Services"
date: 2026-12-19
description: A practical release contract for Microsoft Fabric outbound IP firewall rules, from destination choice to enforcement evidence.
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

Microsoft Fabric now has a more precise way to let protected Spark workloads reach selected public services.

Outbound IP firewall rules are in preview. They let a workspace admin allow one FQDN or IPv4 address, with specific ports, while workspace outbound access protection remains enabled. That is much better than treating security as an all-or-nothing switch.

The useful part is not the rule form. It is the operating model around it.

A rule can be saved but not enforced. An FQDN is enforced at the resolved IP level. A shared endpoint can still reach multiple tenants. A workspace move can leave rules behind in the original region. Those details decide whether the control works safely in production.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-outbound-ip-firewall-contract/01-access-choice-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-outbound-ip-firewall-contract/01-access-choice.webp" alt="Decision path for choosing an outbound IP firewall rule or a managed private endpoint in Microsoft Fabric"></picture></figure>

## Start with the destination, not the firewall rule

The first decision is whether the destination should be reached over the public internet.

Use an outbound IP firewall rule for a public destination that does not offer a private connection path, such as a public package repository or an external API. If the Azure service supports managed private endpoints, use that private path instead.

This keeps two different controls from being mixed together:

| Requirement | Better fit |
| --- | --- |
| Reach a specific public FQDN or IPv4 address | Outbound IP firewall rule |
| Reach a supported Azure service privately | Managed private endpoint |
| Restrict which tenant or account the application can access | Application identity and authorization |
| Prove the intended path works and other paths remain blocked | Positive and negative workload tests |

Before creating a rule, record the workload, destination, ports, business reason, owner, identity method, test plan, and review date. The rule should be the implementation of an approved connection, not the place where the connection is first discovered.

## Treat the rule as a release artifact

Fabric supports individual and bulk rule creation through REST APIs. Bulk creation is atomic. If one rule is invalid, duplicates another rule in the same request, or conflicts with an existing rule, the whole request fails.

That behavior is useful for source-controlled releases. Keep the intended rule set in a versioned file, validate it before deployment, apply it as one controlled change, and capture the resulting rule IDs and statuses.

A simple release record should contain:

- workspace and capacity;
- rule name and destination;
- FQDN or IPv4 address;
- port list;
- request commit or change ticket;
- effective rule status;
- positive and negative test results;
- owner and next review date.

Do not store secrets in the rule definition. The firewall rule controls a network path. The workload still needs its own authentication and authorization.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-outbound-ip-firewall-contract/02-rule-lifecycle-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-outbound-ip-firewall-contract/02-rule-lifecycle.webp" alt="Lifecycle from a saved Fabric outbound firewall rule to Active enforcement and workload evidence"></picture></figure>

## A successful API request is not the release gate

Rule persistence and rule enforcement are separate operations.

A new or updated rule starts in `Pending`. Fabric applies it in the background. The rule is ready for dependent workloads only after its status becomes `Active`.

Use the list or get API with `include=Status`, then handle each state deliberately:

- `Pending`: wait and poll again. Do not release the dependent workload.
- `Active`: run the positive and negative acceptance tests.
- `Failed`: capture `enforcementErrorCode`, correct the rule, and repeat the release.
- `Deleting`: wait until the rule disappears before reusing the same host.

This is the same distinction good deployment pipelines make everywhere else. A successful write proves that the desired configuration was accepted. It does not prove that the effective system state changed.

## Test both the allowed path and the denied path

A positive test should run from the actual Spark-based workload and prove that the approved destination and port are reachable. A negative test should use a nearby unapproved destination or port and prove that the workspace protection still blocks it.

Capture both results. Without the negative test, a team can prove connectivity while missing an overly broad path.

For an FQDN rule, also record the resolved addresses during testing. Fabric periodically refreshes DNS resolution, but enforcement happens at the IP level. Other hostnames that resolve to the same IP addresses can become reachable on the configured ports.

That does not make FQDN rules useless. It means the review needs to consider the hosting model behind the name, not only the name itself.

## Keep tenant boundaries separate from network boundaries

A shared endpoint such as `login.microsoftonline.com` can serve many tenants. Allowing that endpoint does not restrict the workload to your tenant.

The firewall rule answers one question: which network destination can the workload reach?

Identity answers a different question: which tenant, account, subscription, database, or API resource can the workload use after it arrives?

Keep both controls. Use the smallest practical network destination and port set, then keep application authentication, authorization, token audience, and resource scope explicit.

<figure class="review-visual"><picture><source media="(max-width: 600px)" srcset="/data-ninja-ai-lab/assets/blog/fabric-outbound-ip-firewall-contract/03-boundaries-mobile.webp"><img src="/data-ninja-ai-lab/assets/blog/fabric-outbound-ip-firewall-contract/03-boundaries.webp" alt="Three operating boundaries for Fabric outbound firewall rules covering IP resolution, identity, and lifecycle"></picture></figure>

## Design for the current limits

The preview has practical limits that belong in the design:

- 20 outbound IP firewall rules per workspace;
- one IPv4 address or one FQDN per rule;
- no CIDR ranges, IPv6 addresses, or wildcard FQDNs;
- up to 20 port entries per rule;
- no rule for an Azure service domain that should use a managed private endpoint;
- current scope is supported Spark-based workloads, such as notebooks.

These limits reward deliberate consolidation, but broadening a rule just to save a slot is the wrong optimization. If a design needs many destinations or wildcard behavior, revisit the integration boundary before turning the allow list into a proxy for unrestricted egress.

## Include workspace lifecycle in the runbook

Rules remain stored when outbound access protection is disabled, but they are not enforced or manageable while protection is off. If protection is enabled again, retained rules are reapplied.

A regional workspace move has a different behavior. The rules remain in the original region and do not move automatically. If the workspace moves back, those original rules return.

That means a capacity or region move needs a networking step:

1. inventory the effective rules;
2. decide which rules are still required;
3. recreate and activate the intended rules in the destination region;
4. rerun positive and negative tests;
5. document the rules that remain in the original region.

The workspace move is not complete when the Fabric items appear. It is complete when the dependent network paths are proven again.

## The practical starting point

Pick one low-risk notebook that currently needs a public destination. Keep outbound access protection enabled. Define one narrow rule with the required FQDN or IPv4 address and ports. Wait for `Active`, then test the allowed and denied paths from the notebook.

Save the rule definition and evidence together. After that works, automate the same contract for the next workspace.

The feature gives Fabric teams a useful middle ground: public connectivity where it is genuinely needed, without reopening the whole workspace. The quality of the result depends on treating that exception as a release, not a checkbox.

## Sources

- [Create an allow list using IPs or FQDNs (preview)](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-ip-firewall-rules)
- [Workspace outbound access protection overview](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-access-protection-overview)
- [Enable workspace outbound access protection](https://learn.microsoft.com/en-us/fabric/security/workspace-outbound-access-protection-set-up)
- [Managed private endpoints](https://learn.microsoft.com/en-us/fabric/security/security-managed-private-endpoints-overview)
- [MicrosoftDocs change adding outbound IP firewall guidance](https://github.com/MicrosoftDocs/fabric-docs/commit/0380dee0eda8a4f8e70befb1069e04f0fc924635)
- [Fabric Updates Blog](https://community.fabric.microsoft.com/t5/Fabric-Updates-Blogs/bg-p/fbc_fabricupdatesblogs)
- [Power BI Updates Blog](https://community.fabric.microsoft.com/t5/Power-BI-Updates-Blog/bg-p/fbc_pbiupdatesblog)

---

**Shai Karmani**<br>
Data, Microsoft Fabric, Power BI, and practical AI<br>
[Connect with me on LinkedIn](https://www.linkedin.com/in/shai-kr)
