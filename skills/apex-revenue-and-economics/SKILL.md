---
name: apex-revenue-and-economics
description: Reconciles revenue, refunds, product costs, recurring revenue, contest settlement and channel economics in Apex. Use for double-counting, source selection, margin, CAC, payback or deciding what the next dollar can earn.
---

# What did the business keep?

Confirm the workspace, currency, environment, time window and question. Money moving this month and the lifetime return from people acquired this month are different reports. Show the basis next to the figures. Treat missing spend, costs or settlement evidence as unknown.

## Reconcile before advising

1. `get_revenue_sources` shows the actual sources. A connection is not evidence of duplicate sales. Follow one order or entry through a stable external ID, amount, currency, time, producer and reversal. Keep personal data and payment details out of the report.
2. Compare `get_efforts` and `get_source_performance` against the same Key Event definitions. Use `get_efforts` with `key_event_ids` or `credit_model` to try another view. Reporting never requires a change to the main Key Event, funnel or attribution setting.
3. Use `get_channel_economics` for lifetime **revenue** per acquisition cost (LTV:CAC) and lifetime **gross profit** per acquisition cost (LTGP:CAC) where costs are known. Don't divide organic results by paid spend. Check `list_next_moves` before budget advice; report what evidence would change a held recommendation.
4. Attribution assigns credit, not causality. For incremental impact check `get_growth_reality` against the global holdout. For one paid campaign use a verified Ad holdout. Report both populations and uncertainty. Do not extrapolate a winner from a lead.

## Check the model

- **E-commerce:** A confirmed server `order_placed` carries a stable `order_id`, value, currency and the purchased product IDs. Use `list_product_costs`, `get_product_detail`, `get_ecommerce_product_sales` and `get_ecommerce_returns`. A return moves goods; `purchase_refunded` reverses money. Don't deduct both. Historical costs require evidence for the effective date.
- **SaaS:** Use `get_saas_recurring_revenue` and `get_saas_expansion`. Check billing period and the recurring amount after a change. Annual revenue is not monthly revenue. A cancellation is not a refund. Don't double-report a charge through manual events and a connected billing source.
- **Marketplace:** Check `get_marketplace_metrics`. The buyer's payment is volume. The platform's `fee_amount` is revenue. Preserve seller and buyer identity separately. A missing take is not a 100% take.
- **Gaming & Contests:** Check `get_gaming_metrics`. A wallet deposit belongs to the player. A free entry is not a purchase. A $10 pooled buy-in with a $0 fee is $10 of Handle and $0 of fee revenue. Reconcile refunded entries, operator-funded prizes, promotions, taxes and variable costs separately. A player's result, end of play and an independently verified settlement are three different facts. Partner commissions are not player winnings.
- **Sales-led:** A qualified lead or pipeline amount is not collected revenue. Check account membership before counting companies, then reconcile the actual invoice or sale.

## Decisions with consequences

Separate streams, processor mirrors and source-of-truth changes affect reports. Preview `set_connector_revenue_role` or `set_revenue_source_of_truth` without confirmation only when requested. For contests use the actual `contest_environment` and `contest_revenue_source`, separately from store sales. Name the affected people, period, orders, payouts and before/after totals. Stop on missing comparisons. Only the authorized owner can approve the exact preview. Don't retry a changed preview as confirmed.

Report: what reconciles, what differs, what is still unknown, and one next check. No source edits, ad sends, refunds, approvals or transfers during an audit.
