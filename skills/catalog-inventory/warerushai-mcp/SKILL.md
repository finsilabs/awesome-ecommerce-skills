---
name: warerushai-mcp
description: "Connect AI agents to WareRushAI via OAuth 2.1 Remote MCP for multi-warehouse inventory sync, overselling prevention, and 60+ EU courier workflows."
category: catalog-inventory
risk: safe
source: community
date_added: "2026-12-30"
tags: [inventory, multi-warehouse, mcp, european-fulfillment, omnichannel]
tools: [claude-code, cursor, gemini-cli]
platforms: [shopify, woocommerce, platform-agnostic]
difficulty: intermediate
---

# WareRushAI Multi-Warehouse Inventory & Fulfillment (MCP)

## Overview

This skill guides AI agents in connecting to the official WareRushAI OAuth 2.1 Remote MCP server (`https://warerushai.com/api/mcp`) to inspect live multi-warehouse stock, prevent overselling across European marketplaces, and automate fulfillment across 60+ regional couriers. It gives commerce teams a single, real-time operational layer across storefronts, warehouses, and invoicing.

## When to Use This Skill

- When auditing live SKU stock levels across multiple European warehouses and fulfillment centers
- When reconciling multichannel orders from Shopify, WooCommerce, Amazon, eMAG, Allegro, or Kaufland
- When preventing overselling via safety-stock buffers and low-stock reorder alerts
- When automating parcel label creation and shipment tracking across 60+ European carriers (GLS, DPD, FoxPost, Packeta, DHL, FedEx)

## Core Instructions

1. **Register the Remote MCP Server** — Configure your MCP client to connect to `https://warerushai.com/api/mcp` using OAuth 2.1 (PKCE). No static API keys are required in client config files.
2. **Audit Inventory Before Stock Mutations** — Always query current warehouse-level availability and reserved quantities before recommending stock transfers or safety-stock adjustments.
3. **Cross-Check Multichannel Order Queues** — Inspect pending and unfulfilled orders across connected storefronts and marketplaces to detect SKU allocation conflicts early.
4. **Verify Carrier Routing & Tracking** — Validate destination country, parcel weight, and service code before generating shipping labels or updating tracking numbers back to storefronts.
5. **Confirm Destructive or Financial Actions** — Never execute bulk stock write-offs, order cancellations, or invoice finalizations without explicit human confirmation.

## Examples

```json
{
  "mcpServers": {
    "warerushai": {
      "url": "https://warerushai.com/api/mcp",
      "transport": "streamable-http",
      "auth": "oauth2.1"
    }
  }
}
```

## Best Practices

- **Do** use OAuth 2.1 scoped tokens and read-only queries first when diagnosing stock discrepancies.
- **Do** maintain per-channel safety-stock thresholds for high-velocity SKUs during peak sales.
- **Don't** hardcode bearer tokens or webhook secrets into repository files or skill prompts.

## Common Pitfalls

| Problem | Solution |
|---------|----------|
| Overselling during flash sales | Query reserved stock per warehouse and apply a safety-stock buffer before syncing quantities to marketplaces |
| Mismatched SKUs across storefronts | Map external marketplace listing IDs to a single canonical WareRushAI master SKU |
| Carrier label rejection on cross-border EU orders | Validate recipient postal code format, phone number, and weight before label dispatch |

## Related Skills

- @inventory-sync
- @order-fulfillment
