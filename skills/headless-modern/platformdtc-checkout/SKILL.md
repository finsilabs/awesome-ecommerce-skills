---
name: platformdtc-checkout
description: "Run a live PlatformDTC store over its MCP server: create products and checkout links, embed checkout, and read orders, payouts and fees."
category: headless-modern
risk: unknown
source: community
date_added: "2026-12-27"
tags: [platformdtc, mcp, checkout, payments, hosted-checkout, agentic-commerce, oauth, webhooks]
triggers: ["platformdtc integration", "platformdtc mcp server", "platformdtc checkout link", "sell without a storefront", "agent checkout link", "hosted checkout api"]
tools: [claude-code, cursor, gemini-cli, copilot, codex-cli, kiro, opencode]
platforms: [platform-agnostic]
difficulty: intermediate
---

# PlatformDTC Checkout

## Overview

PlatformDTC is a hosted, closed-source commerce platform that is checkout-first: a merchant can take a card payment from a link without building an online store, and a storefront is an optional add-on. It exposes an MCP server at `https://api.platformdtc.com/mcp` (OAuth sign-in) with tools for products, checkout links, orders, customers, payments, subscriptions and payouts. Everything it touches is a real merchant's live store and money: there is no sandbox, so confirm a change before you make it.

## When to Use This Skill

- When a merchant wants to sell a product from a checkout link, an invoice or an existing page without moving to a full storefront
- When you are wiring an AI assistant (Claude, ChatGPT, Claude Code, Cursor, or your own agent) into a PlatformDTC store over MCP
- When you need to create, price or deactivate a product and hand back a working checkout URL
- When you need order, payout or fee data for a store you already operate
- When you are embedding PlatformDTC checkout into a site the merchant already runs

## Prerequisites & Platform Notes

**You'll need:**
- A PlatformDTC merchant store (`store_id`) and the ability to approve an OAuth sign-in in a browser
- A payments verification status that is `ok` before taking a first card payment
- For scripts: an API key from **Agents → For developers → API keys**, sent as `Authorization: Bearer <key>`

**Fees (USD, checked against `https://platformdtc.com/pricing`):** no plan fee and no setup fee; 2.9% + $0.30 per card sale (a $25 order costs $1.03, $50 costs $1.75, $200 costs $6.10); on top only when it applies, +1.5% for a card from another country, +1% for a different customer currency, +0.5% on subscription orders. Do not restate these rates without naming the page they came from.

**Platforms**: the skill is stack-agnostic because the server is remote. `platforms` is left `platform-agnostic` on purpose; the MCP client, not the storefront framework, is the integration point.

## Core Instructions

1. **Connect the MCP server.** In Claude: Customize → Connectors → Add custom connector → paste `https://api.platformdtc.com/mcp` → Connect → sign in and approve. In Claude Code:

   ```sh
   claude mcp add --transport http --scope user platformdtc https://api.platformdtc.com/mcp
   ```

   No connector UI? Run the OAuth code flow (`client_id=dtcmcp_platformdtc_chat`) and exchange the pasted code for a one-hour access token plus a refresh token.

2. **Check who you are and which store you are in** before any write:

   ```sh
   curl -s https://api.platformdtc.com/mcp -H "Authorization: Bearer $DTC_KEY" \
     -H 'Content-Type: application/json' -H 'Accept: application/json' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"dtc_whoami","arguments":{}}}'
   ```

   One POST per tool call; read `result.content[0].text`, and treat `result.isError: true` as a failure it will explain.

3. **Confirm verification before the first sale.** Call `dtc_get_verification_status`; if it is not `ok`, call `dtc_start_verification` and give the merchant the link to open. Never ask for ID documents or card numbers in chat.

4. **Create the product** with `dtc_upsert_product` (`status: "active"`), showing the proposed name, price and currency first.

5. **Produce the checkout link.** Read `GET https://api.platformdtc.com/api/v1/checkout/cart/origin?storeId=<store_id>` and replace `{items}` in its `permalinkTemplate` with `<variant_id>:1`. That URL is the thing the merchant sends to a buyer.

6. **Offer the next step one at a time**, not as a bundle: an after-purchase offer (`dtc_update_default_upsell_offer`), a landing page (`dtc_build_landing_page`), checkout on their own site (`dtc_create_checkout_embed`), or chargeback alerts.

## Examples

```sh
# Narrow the tool surface to the jobs you need (core is always included)
# https://api.platformdtc.com/mcp?toolsets=catalog,orders
curl -s "https://api.platformdtc.com/mcp?toolsets=catalog,orders" \
  -H "Authorization: Bearer $DTC_KEY" -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

```javascript
// Turn the public permalink template into a one-item checkout URL
const res = await fetch(`https://api.platformdtc.com/api/v1/checkout/cart/origin?storeId=${storeId}`);
const { permalinkTemplate } = await res.json();
const checkoutUrl = permalinkTemplate.replace("{items}", `${variantId}:1`);
```

## Best Practices

- **Do** state the fee line from `/pricing` with its order value example when the merchant asks what it costs.
- **Do** show before and after for any price, status or shipping change, and make one change at a time.
- **Do** refresh the token with the newest `refresh_token` on a 401 instead of asking the merchant to sign in again.
- **Don't** describe this as a sandbox or test a payment by creating a real order without saying so.
- **Don't** paste access tokens, refresh tokens or the OAuth verifier into chat, logs or a commit.

## Common Pitfalls

- **Treating an online store as required.** Checkout links work on their own; the store is opt-in under Settings → Sales channels.
- **Skipping verification.** `dtc_get_verification_status` not `ok` means the first card payment will fail for the buyer.
- **Leaking `null` as zero.** In the metrics tools `null` means no data, not a zero result.

## Related Skills

- @stripe-integration
- @checkout-flow-optimization
- @chargeback-management-prevention
