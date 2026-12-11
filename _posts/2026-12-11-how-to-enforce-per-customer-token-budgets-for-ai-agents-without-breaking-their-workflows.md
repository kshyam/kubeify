---
title: "How to Enforce Per-Customer Token Budgets for AI Agents Without Breaking Their Workflows"
description: "A practical business guide to how to enforce per-customer token budgets for ai agents without breaking their workflows"
image: /images/blog/how-to-enforce-per-customer-token-budgets-for-ai-agents-without-breaking-their-workflows.webp
layout: post
permalink: blog/:title
author: Shyam
category: Kubernetes
date: 2026-12-11T10:00:00+05:30
---

Per-customer token budgets sound simple: give each customer an allowance, subtract usage, stop at zero. The hard part is deciding where enforcement lives, what counts as usage, and what happens to an agent halfway through a multi-step job. Get it wrong and you either leak margin or break workflows customers depend on.

A token budget is a spending control, not a throughput control. Provider rate limits are usually per organization and per minute, shared by every customer you serve. Anthropic's API applies requests-per-minute and input/output-tokens-per-minute limits at the organization level, using a token bucket and returning 429 errors when exceeded ([Anthropic rate limits](https://platform.claude.com/docs/en/api/rate-limits)). That protects your provider account, but not one customer from consuming another's paid allowance. You need a layer that maps usage to a tenant and a billing period.

## Decide what the budget measures

"Tokens" is ambiguous: input, output, cached input, reasoning tokens, embeddings, tool schemas. If you bill in dollars, convert at call time because prices differ by model and cache status. If you bill in tokens, define a weighted unit and publish it.

Cached input is a trap. Anthropic's docs note that cache reads do not count toward input-tokens-per-minute, while cache writes and uncached input do, and cache reads are still billed at a lower rate. A budget that mirrors rate-limit accounting undercounts cache-heavy agents. Measure billed units. Also count what the provider reports for failed calls, then reconcile.

## Put enforcement in front of the model

The reliable pattern is a small gateway between your agent code and the provider. It authenticates the caller, resolves tenant identity server-side, checks the ledger, reserves budget, forwards the request, then settles actual usage. Clients should never send a tenant id that the gateway trusts.

Reservation matters. If you check "budget remaining" and then forward, two concurrent requests can both pass and overspend. Reserve an upper bound atomically: estimated input tokens plus max_tokens for output. Use a Redis counter with a Lua script or a database transaction with a row lock. On response, replace the reservation with actual usage from the provider's usage object.

```text
reserve = estimate_input(prompt) + max_output_tokens
if ledger.try_reserve(tenant, period, reserve) == false:
    return 402 or 429 with reset time
response = provider.call(...)
ledger.settle(tenant, period, reserve, response.usage)
```

The estimate is where accuracy and safety trade off. Local tokenizers drift from provider tokenizers across model versions. Use the provider's token-counting endpoint where one exists, keep a margin, and treat max_tokens as a real commitment. A high max_tokens with a low estimate is how budgets get blown by one long completion.

Streaming makes usage final only at the end. Reserve worst case up front, settle when the stream closes, and reconcile from provider logs if the connection drops.

## Scope budgets to a run, not a call

Agents make many calls. A support agent might retrieve context, call three tools, summarize, retry a failed tool, then answer. A per-call cap can stop step nine and throw away the work of steps one through eight. That is the failure mode customers experience as "the product broke."

Give each user-initiated run a parent budget and each step a child cap. Track step count, wall-clock time, and cumulative tokens. When the run nears its limit, degrade before you deny: shorten context, switch to a cheaper model, lower max_tokens, skip optional tool calls, or return a partial answer with a resume token. Checkpoint after meaningful steps so a customer who tops up can resume, and make writes idempotent so retries do not double-charge.

## Choose failure semantics deliberately

There are four common responses when budget runs out: reject, degrade, queue, or ask for approval. Reject is predictable but breaks in-flight work. Degrade preserves completion at lower quality, which is often right for internal agents and a bad surprise for customers who paid for a specific model. Queue suits batch jobs, not interactive chat. Approval fits high-value workflows where an overage is cheaper than a failed job.

Whatever you choose, make it visible. Return a machine-readable error code, the period, the limit, the used amount, and when the budget resets. Separate "out of budget" from "rate limited" and "provider unavailable" so client code can react correctly. A generic 429 teaches customers to retry blindly, which burns more budget.

## Security is part of the budget design

The gateway holds provider credentials, so it becomes a high-value target. Keep provider keys server-side in a secrets manager and rotate them. Authenticate every request and derive tenant identity from the credential, not from a spoofable header. Enforce authorization on budget reads and top-ups, and rate-limit admin endpoints separately.

Log enough to investigate disputes without creating a privacy problem. Prompts and completions often contain customer data. Store token counts, model, tenant, timestamps, and request ids; redact or hash prompt content by default. Treat the ledger as financial data with append-only entries, reconciliation jobs, and alerts on negative balances.

Prompt injection is a budget risk too. It can turn a cheap request into an expensive tool loop. Cap tool calls per run, allowlist destinations, and require confirmation for spending or infrastructure changes. A token budget limits the blast radius; it is not authorization.

## Model the cost before you set the cap

Every enforcement layer has a cost: gateway instances, a low-latency counter store, a durable ledger, observability storage, and engineering time. Then there is the cost of being wrong. A cap too low creates tickets and churn. A cap too high produces overages you may not be able to bill.

Start from unit economics. Measure tokens per successful task, not per call, because retries and tool loops dominate. Add cache pricing, infrastructure cost per request, and a margin for failed runs. Set the allowance from the price the customer pays.

Reserve headroom for concurrency. If ten runs start at once, each reserving its max output, the ledger can show a tenant as exhausted while actual usage is far lower. That is safe for margin and bad for utilization. Two-phase reservation with periodic reconciliation, or a soft reservation that blocks only at a higher watermark, reduces false denials. Pick based on whether you would rather explain a denial or an invoice.

## Roll it out in stages

Run in shadow mode first. Compute what each tenant would have spent, store it, and compare against invoices and provider bills without enforcing. This exposes tokenizer drift, missing call paths, and tenants whose usage differs from your model.

Then enforce soft limits with alerts, visible in the product. Show usage against allowance, burn rate, and projected end-of-period spend. Stripe's usage-based billing documentation describes recording usage against meters and setting threshold alerts, a reasonable pattern for informing customers before an invoice surprises them ([Stripe usage-based billing](https://docs.stripe.com/billing/subscriptions/usage-based)).

Move to hard limits for new tenants first, and grandfather existing ones. Publish the policy: what counts, when it resets, what happens at the limit, how to raise it. A budget is a product surface, not just a backend guard. Watch four metrics: budget-denied rate, tokens and cost per successful task, and overage frequency. If denials rise without a corresponding drop in cost, your limits are aimed at the wrong unit.

## FAQ

**Is a token budget the same as a rate limit?**
No. A rate limit controls how fast usage happens, usually per minute and per organization. A budget controls how much a specific customer may consume over a period. You generally need both.

**What happens to an agent mid-task when the budget is exhausted?**
Checkpoint the run, degrade gracefully, and return a resumable error. A hard stop without checkpointing loses work.

**Should I budget tokens or dollars?**
Dollars if models have different prices. Tokens if you sell a simple allowance and can define a weighted unit. Either way, measure billed units, including cached reads and failed calls.

**Do cached tokens count against the budget?**
They may not count against provider rate limits, but they are still billed. Budget the billed amount, not the rate-limited amount.

**Can I enforce budgets without a gateway?**
You can approximate it in application code, but every service must share the same atomic counter and tenant mapping. A gateway centralizes that and keeps provider keys out of clients. Without one, expect drift and race conditions.

## Getting the enforcement layer right

The goal is not to stop customers at zero. It is to make spend predictable without making the product unpredictable: enforce at one trusted point, reserve atomically, settle from real usage, scope limits to a run, and degrade before denying.

Kubernetes' quota model makes a similar tradeoff: it rejects violating requests at admission and does not retroactively change resources that already exist, which is why you plan for enforcement rather than assume it ([Kubernetes Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)). Envoy's rate limiting makes a related point: local token buckets per instance are cheap but not global, while a shared limit service gives you one number for the whole fleet ([Istio rate limiting](https://istio.io/latest/docs/tasks/policy-enforcement/rate-limit/)).

If you are building this on Kubernetes and want a second set of eyes on the gateway, ledger, and rollout plan, Kubeify can help you design it without turning every agent request into a support ticket. [Talk to Kubeify](https://kubeify.com/contact).
