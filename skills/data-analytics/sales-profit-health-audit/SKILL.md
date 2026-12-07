---
name: sales-profit-health-audit
description: "Audit two adjacent 7-day merchandise windows from line-item order CSVs for net sales, gross margin, AOV, refunds, channel comparison, and SKU exception flags."
category: data-analytics
risk: safe
source: community
date_added: "2026-12-07"
tags: [sales-audit, gross-margin, refunds, unit-economics, shopify, multi-channel]
triggers:
  - "weekly sales profit audit"
  - "compare two weeks net sales"
  - "sku gross margin exceptions"
  - "channel refund rate audit"
  - "merchandise health check"
tools: [claude-code, cursor, gemini-cli, copilot, codex-cli]
platforms: [shopify, amazon, etsy, tiktok-shop, woocommerce]
difficulty: intermediate
---

# Sales & Profit Health Audit

## Overview

This skill runs a repeatable, read-only **14-day merchandise health audit** comparing the most recent 7-day window against the immediately preceding 7-day window from normalized line-item order data. Unlike open-ended margin overviews, it enforces a single 10-column line-item contract across Shopify, Amazon, Etsy, TikTok Shop, and WooCommerce, exact pre-refund denominators, and three deterministic exception flags so operators can isolate loss-making SKUs and spiking channel returns in minutes.

*Canonical open-source bundle (MIT, includes an offline Node.js 20+ CLI runner `scripts/run.mjs`, sample dataset, and eval contract): [`gmvdotdev/skills/sales-profit-health-audit`](https://github.com/gmvdotdev/skills/tree/main/sales-profit-health-audit) ([tool reference](https://gmv.dev/tools/sales-profit-health-audit)).*

## When to Use This Skill

- When running a weekly executive check of net sales, gross margin, contribution margin, and AOV week-over-week
- When reconciling multi-channel performance across Shopify, Amazon, Etsy, TikTok Shop, and WooCommerce under one accounting basis
- When isolating specific SKUs with negative gross profit after discounts and refunds
- When triaging a channel whose refund rate jumped after a promo, fulfillment change, or listing edit
- When using Shopify Sidekick or a read-only MCP/plugin to audit weekly performance without modifying store records

*For broader long-horizon margin waterfall design or overhead allocation, see `@profit-margin-analysis`.*

## Core Instructions

### 1. Gather read-only itemized order data

Choose one read-only intake path and keep all source files untouched:

- **Connected plugin or MCP (preferred for Shopify):** Read order lines for both 7-day windows, line discounts, merchandise refunds, and item unit costs via the host's authenticated read-only tools. Join actual payment processing fees from Shopify Payments or Stripe and allocate order-level fees proportionally to merchandise lines.
- **Local platform export:** Export itemized order and settlement reports from Shopify, Amazon, Etsy, TikTok Shop, or WooCommerce and map them to the UTF-8 CSV contract below.

### 2. Normalize to the 10-column line-item contract

Write one UTF-8 CSV row per merchandise line item (`order_id` repeats across lines in the same order and must be unique across sources):

```text
order_id,date,sku,channel,market,gross_sales,discount,refund,payment_fee,cogs
```

| Source | Mapping Guidance |
| --- | --- |
| **Shopify** | `Order Name` + `Created at` → `order_id`/`date`; line `SKU`, `price × quantity`, line discounts, and allocated merchandise refunds → `sku`/`gross_sales`/`discount`/`refund`; allocate order-level payment fees across lines and convert unit cost to total recognized line COGS. |
| **Amazon** | Amazon order ID, purchase date, seller SKU; derive pre-discount merchandise gross using order/item promotion fields; join or allocate settlement refund and fee lines by order + SKU, and compute total recognized line COGS. |
| **Etsy** | Order ID, `Date Paid`, SKU; use pre-discount item totals, allocate order-level payment account fees across lines, and compute total recognized line COGS. |
| **TikTok Shop** | Order ID, `Created Time`, seller SKU; reconcile item prices, seller-funded discounts, returns, settlement fees (allocated if order-level), and total recognized line COGS. |
| **WooCommerce** | Order ID, date, SKU; use line subtotal before coupons, allocated coupon/refund totals, allocated order-level gateway fees, and total recognized line COGS. |

Accounting constraints:
- All monetary columns must be **non-negative**, in a **single reporting currency**, rounded to at most 2 decimal places.
- **Exclude** taxes, shipping charges, shipping refunds, and duties from `gross_sales`.
- **Total recognized line COGS (`cogs`):** Because the 10-column contract omits `quantity`, always scale per-unit cost to **total recognized line cost** before exporting: `cogs = unit_cogs × (quantity_sold - restocked_returned_units)`. Retain `unit_cogs` for damaged or non-restockable returned units so unrecovered return losses surface under `NEGATIVE_SKU_GROSS_PROFIT`. *(Example: 3 units sold at `$10` with `$12` unit COGS and 0 returns → `gross_sales = 30.00`, `cogs = 36.00`, `gross_profit = -6.00`.)*
- **Order-level payment fee allocation (`payment_fee`):** When a payment processor supplies one transaction fee per order, **never** repeat the full order fee on every line item sharing `order_id`. Allocate the order's total fee proportionally across its merchandise lines by each line's share of order `gross_sales - discount` (falling back to `gross_sales`, or equal split if all merchandise amounts are `0`). Round each line share to 2 decimal places and assign any rounding residual to the largest line (deterministic tie-break: first line) so `sum(line.payment_fee)` equals the order's exact transaction fee.
- Attribute merchandise refunds to the **order date** for clean cohort comparability (or explicitly disclose if the source export only supports refund-date attribution; never mix both).

### 3. Anchor the two adjacent 7-day windows

Take the newest ISO `date` present (`max_date`) and split records into two inclusive windows:
- **Current window:** `[max_date - 6 days, max_date]`
- **Prior window:** `[max_date - 13 days, max_date - 7 days]`

State both exact date ranges, the reporting currency, row counts, and any omitted channels or rows with missing COGS/fees.

### 4. Compute exact merchandise metrics

Calculate overall, daily, per-channel, and per-SKU figures using these exact definitions:

- `pre_refund_sales = gross_sales - discount`
- `net_sales = pre_refund_sales - refund`
- `gross_profit = net_sales - cogs`
- `gross_margin_pct = gross_profit / net_sales` *(null if `net_sales <= 0`)*
- `contribution = gross_profit - payment_fee`
- `contribution_margin_pct = contribution / net_sales` *(null if `net_sales <= 0`)*
- `distinct_orders = count(distinct order_id)`
- `net_aov = net_sales / distinct_orders`
- `refund_rate_pct = refund / pre_refund_sales` *(uses pre-refund sales, **not** gross or net sales)*
- `wow_net_sales_pct = (current_net_sales - prior_net_sales) / prior_net_sales` *(null if `prior_net_sales <= 0`)*

### 5. Emit deterministic exception flags

Flag and rank every breach across the current window:

| Flag Code | Trigger Rule | Action Focus |
| --- | --- | --- |
| `NEGATIVE_SKU_GROSS_PROFIT` | SKU `gross_profit < 0` | Inspect unrecovered return COGS, over-discounting, or stale unit cost mapping. |
| `HIGH_CHANNEL_REFUND_RATE` | Channel `refund_rate_pct >= 0.12` (12%) | Check sizing/fit notes, carrier damage, listing accuracy, or promo abuse. |
| `NET_SALES_DROP_WOW` | Overall or channel `wow_net_sales_pct <= -0.10` (−10%) | Separate traffic/order-count drop from AOV compression or refund spikes. |

### 6. Deliver summary + next checks

Present:
1. Executive window summary (current vs. prior: gross, discounts, refunds, net sales, distinct orders, net AOV, gross profit/margin, payment fees, contribution, refund rate, WoW delta).
2. Channel comparison table + daily net sales / gross profit series.
3. Top 3 and bottom 3 SKUs by gross profit.
4. Full exception list with exact dollar and percentage evidence.
5. Three concrete, read-only follow-up checks (plus explicit data-gap notes if COGS or fees were estimated/missing).

*Optional prompt-only mode (Shopify Sidekick):* If the operator has no local export, provide the inline Sidekick prompt requesting weekly metrics for `{{week_ending}}` vs. prior 7 days filtered to `{{market_or_channel}}` with the same 12% refund and −10% WoW thresholds.

## Examples

### Sample normalized CSV (`current` window excerpt)

```csv
order_id,date,sku,channel,market,gross_sales,discount,refund,payment_fee,cogs
FW-51040,2026-10-12,FW-PK22,Online store,US,232.00,12.00,0.00,6.68,98.00
FW-51041,2026-10-12,FW-BT60,Amazon,CA,34.00,0.00,34.00,1.29,12.00
FW-51042,2026-10-12,FW-TP01,TikTok Shop,GB,42.00,0.00,0.00,1.52,15.00
FW-51045,2026-10-13,FW-PK22,WooCommerce,US,116.00,0.00,0.00,3.66,49.00
```

### Reference aggregation snippet (Node.js 20+, zero dependencies)

```javascript
export function summarizeWindow(rows) {
  const orders = new Set();
  let gross = 0, discount = 0, refund = 0, fee = 0, cogs = 0;

  for (const r of rows) {
    orders.add(r.order_id);
    gross += r.gross_sales;
    discount += r.discount;
    refund += r.refund;
    fee += r.payment_fee;
    cogs += r.cogs;
  }

  const preRefund = gross - discount;
  const netSales = preRefund - refund;
  const grossProfit = netSales - cogs;
  const contribution = grossProfit - fee;

  return {
    distinctOrders: orders.size,
    grossSales: +gross.toFixed(2),
    discount: +discount.toFixed(2),
    refund: +refund.toFixed(2),
    netSales: +netSales.toFixed(2),
    netAov: orders.size ? +(netSales / orders.size).toFixed(2) : null,
    refundRatePct: preRefund > 0 ? +((refund / preRefund) * 100).toFixed(2) : null,
    grossProfit: +grossProfit.toFixed(2),
    grossMarginPct: netSales > 0 ? +((grossProfit / netSales) * 100).toFixed(2) : null,
    paymentFee: +fee.toFixed(2),
    contribution: +contribution.toFixed(2),
    contributionMarginPct: netSales > 0 ? +((contribution / netSales) * 100).toFixed(2) : null,
  };
}
```

### Illustrative output on the 4-row excerpt

```json
{
  "summary": {
    "distinctOrders": 4,
    "grossSales": 424.0,
    "discount": 12.0,
    "refund": 34.0,
    "netSales": 378.0,
    "netAov": 94.5,
    "refundRatePct": 8.25,
    "grossProfit": 204.0,
    "grossMarginPct": 53.97,
    "paymentFee": 13.15,
    "contribution": 190.85,
    "contributionMarginPct": 50.49
  },
  "flags": [
    {
      "code": "NEGATIVE_SKU_GROSS_PROFIT",
      "sku": "FW-BT60",
      "grossProfit": -12.0,
      "detail": "Full $34.00 refund with $12.00 unrecovered COGS and $1.29 fee"
    },
    {
      "code": "HIGH_CHANNEL_REFUND_RATE",
      "channel": "Amazon",
      "refundRatePct": 100.0,
      "detail": "Meets/exceeds 12% channel refund threshold ($34.00 / $34.00)"
    }
  ]
}
```

### Optional offline CLI execution (from upstream MIT bundle)

```sh
npx skills add gmvdotdev/skills --skill sales-profit-health-audit
node scripts/run.mjs --input assets/sample-orders.csv --out ./out
```

## Best Practices

- **Keep source records read-only:** Write intermediate normalized files only to a private local temporary path and never mutate live store orders, costs, or tags.
- **Separate fee drag from product margin:** Always show both `gross_profit` (before payment fees) and `contribution` (after payment fees) so processor/marketplace fee changes are visible.
- **Disclose missing inputs explicitly:** If COGS or gateway fees are unavailable for a channel, report the exact coverage percentage instead of silently treating missing values as `$0`.
- **Use distinct `order_id` counts for AOV:** Counting line-item rows instead of unique order IDs artificially lowers AOV on multi-item carts.
- **Verify currency conversion date:** Convert foreign-currency channels before aggregation and note the FX basis used.

## Common Pitfalls

| Problem | Solution |
| --- | --- |
| Mixing tax and shipping into `gross_sales` | Strip taxes, shipping, and duties before mapping so gross margin reflects true merchandise economics. |
| Using `net_sales` as the refund-rate denominator | Divide `refund` by `gross_sales - discount` (`pre_refund_sales`) so 100% refunds do not divide by zero. |
| Counting duplicate `order_id` values across channels | Prefix source IDs (e.g., `SHP-`, `AMZ-`, `WOO-`) when two platforms share overlapping numeric order sequences. |
| Silently dropping partial refunds on older orders | Explicitly state whether refunds are cohort-attributed to `order_date` or cash-attributed to `refund_date`, and do not mix both. |
| Treating unrecoverable returns as zero COGS | Keep COGS on damaged/non-restockable refunds so negative-margin SKUs surface under `NEGATIVE_SKU_GROSS_PROFIT`. |

## Related Skills

- @profit-margin-analysis
- @sales-reporting-dashboard
- @marketplace-fee-reconciliation
- @unit-economics-tracking
