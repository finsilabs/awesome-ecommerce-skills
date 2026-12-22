---
name: firecrawl-alexandria-retail
description: "Monitor retail catalogs, competitor pricing, and store inventory by pairing Firecrawl Alexandria retail providers with live Firecrawl Search and Scrape."
category: catalog-inventory
risk: safe
source: community
date_added: "2026-12-22"
tags: [retail-intelligence, competitor-pricing, catalog-monitoring, product-data, firecrawl-alexandria]
triggers: ["competitor price monitoring", "retail catalog comparison", "shopify store catalog", "ecommerce product data", "firecrawl alexandria retail"]
tools: [claude-code, cursor, gemini-cli, copilot, codex-cli, kiro, opencode]
platforms: [shopify, woocommerce, bigcommerce, platform-agnostic]
difficulty: intermediate
---

# Firecrawl Alexandria Retail Catalog and Competitor Pricing

## Overview

E-commerce teams need accurate competitor prices, variant availability, and store catalog records without maintaining fragile per-store scrapers. This skill pairs structured retail and e-commerce data providers in [Firecrawl Alexandria](https://alexandria.firecrawl.dev/categories/retail) with live Firecrawl `/search` and Firecrawl `/scrape` workflows through the `firecrawl-alexandria` CLI skill, API, or MCP server. It produces normalized SKU comparisons, offer tables, and change alerts that connect directly to catalog enrichment and repricing pipelines.

## When to Use This Skill

- When tracking competitor SKU prices, discounts, shipping costs, and stock status across multiple online retailers
- When auditing product catalogs, variants, and merchandising taxonomy across Shopify stores or niche DTC brands
- When enriching an internal PIM or catalog with structured specifications, ratings, and live storefront offers
- When building scheduled price-monitoring workflows that combine structured retail providers with live web page checks

## Core Instructions

### Step 1: Pick the right Firecrawl route for each retail source

Use structured providers first when coverage exists, and fall back to live web reads for custom storefronts or campaign pages:

| Need | Firecrawl route | Notes |
|------|-----------------|-------|
| Cross-store product search and retailer offers | Firecrawl Alexandria `firecrawl-shopping` (`products/search`, `products/offers`) | Returns normalized store name, price, previous price, shipping, estimated tax, total, stock, and rating across online stores |
| Shopify merchant and storefront catalog inspection | Firecrawl Alexandria `shopify` (`catalog/search_catalog`, `catalog/get_product`, `storefront/search_catalog`, `storefront/get_product`) | Reads product catalogs, variants, and availability across Shopify merchants or inside a specific `store_domain` |
| Major US retail storefront lookup | Firecrawl Alexandria `walmart-com` (`products/search`, `products/product`, `products/reviews`) | Returns structured prices, variants, fulfillment options, and buyer reviews |
| Custom DTC storefronts, promo banners, or collection pages | Firecrawl `/search` and `/scrape` (`firecrawl-shop` workflow) | Handles any public storefront page in clean Markdown or structured JSON; `firecrawl-shop` uses ordinary web search and page reads rather than a separate Firecrawl Alexandria Shop skill |

Check listed Firecrawl credit prices before running a large batch, and require an authenticated Firecrawl API key for Firecrawl Alexandria calls (keyless mode covers Firecrawl `/search`, `/scrape`, and `/parse`, not Firecrawl Alexandria providers).

### Step 2: Run cross-store offer comparison

1. Start with a product query or model identifier through `firecrawl-shopping` (`products/search`) to get candidate listings and their `product_token` values.
2. Filter by country, price range, condition, or free shipping to eliminate accessories and refurbished mismatches.
3. Pass each matched `product_token` to `firecrawl-shopping` (`products/offers`) to pull every store's price, shipping, estimated tax, total landed cost, and stock text.
4. Inspect pagination (`stores_next_page_token`) because retailers are not guaranteed to arrive sorted cheapest first.

### Step 3: Inspect competitor Shopify catalogs and variants

1. For broad category benchmarking across Shopify merchants, call `shopify` (`catalog/search_catalog`) with a query and country filter.
2. For one named competitor store, call `shopify` (`storefront/search_catalog`) with `store_domain` and inspect individual variants via `shopify` (`storefront/get_product`).
3. Keep `store_domain` consistent between storefront search and product detail calls, and never mix Global Catalog IDs with storefront IDs.

### Step 4: Fill coverage gaps with live Firecrawl `/search` and `/scrape`

When a competitor runs on WooCommerce, Magento, BigCommerce, or a custom headless storefront not covered by a dedicated provider:

1. Use Firecrawl `/search` with `site:<competitor-domain>` and the SKU or product name to locate canonical product URLs.
2. Run Firecrawl `/scrape` with `formats: ["markdown"]` or `formats: ["json"]` plus a strict schema (`title`, `sku`, `currency`, `price`, `compareAtPrice`, `inStock`, `promoText`).
3. Keep the HTTP observation timestamp (`observed_at`) on every scraped record so downstream pricing engines reject stale snapshots.

### Step 5: Normalize and validate records before downstream use

Normalize every provider and page-read output into one canonical schema before sending it to a PIM or repricing rule:

- Convert all prices to integer minor units (cents) alongside ISO 4217 currency code.
- Separate item price, shipping fee, and estimated tax so margin floors compare like for like.
- Match SKUs by GTIN, UPC, MPN, or exact variant attributes (size, color, pack count) before computing price deltas.
- Log provider name, capability slug, source URL, and `observed_at` UTC timestamp on every row.

## Examples

### CLI workflow with `firecrawl-alexandria` and live page fallback

```bash
# 1. Discover matching retail capabilities in Firecrawl Alexandria
npx firecrawl-cli@latest search "retail product offers and shopify catalog" --sources alexandria

# 2. Run a live page read on a custom DTC product page when no store provider exists
npx firecrawl-cli@latest scrape "https://store.example.com/products/trail-runner-v2" --format markdown
```

### TypeScript pipeline combining Firecrawl Alexandria and Firecrawl `/scrape`

```typescript
interface NormalizedOffer {
  sku: string;
  retailer: string;
  currency: string;
  priceCents: number;
  shippingCents: number | null;
  inStock: boolean;
  source: string;
  sourceUrl: string;
  observedAt: string;
}

async function fetchAlexandriaOffer(
  apiKey: string,
  provider: string,
  capability: string,
  options: Record<string, unknown>
): Promise<unknown> {
  const res = await fetch("https://api.firecrawl.dev/v2/scrape", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${apiKey}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      alexandria: { provider, capability, options },
    }),
  });

  const payload = await res.json();
  if (!res.ok || payload?.error) {
    throw new Error(`Firecrawl Alexandria call failed: ${JSON.stringify(payload)}`);
  }
  return payload;
}

export async function compareRetailOffers(apiKey: string, query: string, sku: string): Promise<NormalizedOffer[]> {
  const observedAt = new Date().toISOString();

  // Step 1: Query cross-store products via Firecrawl Alexandria firecrawl-shopping
  const searchResult = (await fetchAlexandriaOffer(apiKey, "firecrawl-shopping", "products/search", {
    query,
    country: "us",
  })) as { data?: { products?: Array<{ product_token?: string; store?: string; price?: number; link?: string }> } };

  const topMatch = searchResult?.data?.products?.find((p) => p.product_token);
  if (!topMatch?.product_token) return [];

  // Step 2: Pull retailer offers for the matched product token
  const offersResult = (await fetchAlexandriaOffer(apiKey, "firecrawl-shopping", "products/offers", {
    product_token: topMatch.product_token,
    more_stores: true,
  })) as { data?: { stores?: Array<{ name: string; price?: number; shipping?: number; in_stock?: boolean; link?: string }> } };

  return (offersResult?.data?.stores ?? [])
    .filter((s) => typeof s.price === "number")
    .map((store) => ({
      sku,
      retailer: store.name,
      currency: "USD",
      priceCents: Math.round((store.price ?? 0) * 100),
      shippingCents: typeof store.shipping === "number" ? Math.round(store.shipping * 100) : null,
      inStock: store.in_stock ?? true,
      source: "firecrawl-alexandria:firecrawl-shopping/products/offers",
      sourceUrl: store.link ?? "",
      observedAt,
    }));
}
```

## Best Practices

- **Do** validate HTTP 200 response bodies for provider-level errors before updating catalog or pricing tables.
- **Do** compare total landed price (item + shipping) when benchmarking against free-shipping marketplaces.
- **Do** pin currency, country, and variant attributes (size, color, pack count) so multi-pack listings never corrupt unit prices.
- **Don't** run automated repricing on unmatched product titles without an identifier check (GTIN, MPN, or confirmed variant).
- **Don't** assume keyless mode reaches Firecrawl Alexandria providers; configure a Firecrawl API key and log credit usage per batch.

## Common Pitfalls

| Problem | Solution |
|---------|----------|
| Accessory or bundle matched against core SKU | Filter by price band, condition, and pack quantity before passing `product_token` to `products/offers`. |
| Cheapest retailer missed on offer lookup | Paginate through `stores_next_page_token` because returned store lists are not sorted by price. |
| Shopify product lookup fails across endpoints | Keep `store_domain` consistent for storefront calls and never pass Global Catalog IDs to `storefront/lookup_catalog`. |
| Stale competitor prices trigger bad markdowns | Attach `observedAt` timestamps to every offer and reject rows older than your pricing freshness window. |
| Silent provider error inside HTTP 200 response | Always inspect the response body for provider error objects before writing normalized rows to your database. |

## Related Skills

- @dynamic-pricing
- @product-content-enrichment
- @product-data-modeling
- @catalog-import-export
