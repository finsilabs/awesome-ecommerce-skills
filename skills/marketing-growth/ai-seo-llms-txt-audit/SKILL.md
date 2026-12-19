---
name: ai-seo-llms-txt-audit
description: "Audit online storefronts across 10 Technical SEO and AI-Search readiness checks (/llms.txt, AI bot robots.txt, JSON-LD, sitemaps, WAF 403) and generate deployment fixes."
category: marketing-growth
risk: safe
source: community
date_added: "2026-12-19"
tags: [seo, llms-txt, ai-search, json-ld, ecommerce]
tools: [claude-code, cursor, gemini-cli, codex]
platforms: [platform-agnostic, shopify, woocommerce, headless-modern]
difficulty: intermediate
---

# AI-Search & Technical SEO Storefront Auditor

## Overview

This skill audits public e-commerce storefronts and documentation sites across 10 Technical SEO and AI-Search readiness checks so ChatGPT Search, Perplexity, Claude, and search engines can index product catalogs reliably. It detects soft-200 SPA HTML fallbacks on /llms.txt and /robots.txt, resolves 1-hop same-host <sitemapindex> catalogs, flags CDN WAF 403 challenges, and outputs ready-to-deploy configuration patches.

## When to Use This Skill

- Before launching a new online storefront or migrating a theme/domain to verify AI crawler access (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot).
- When a store passes basic SEO checks yet fails to appear in AI assistant recommendations or rich product answers.
- When you need a CI/CD quality gate (min-score threshold) to prevent broken obots.txt, canonical tags, or Schema.org JSON-LD from shipping.

## Core Instructions

1. **Run a live 10-point domain scan** using the zero-dependency MIT CLI (Node.js >= 20) or the stateless Streamable HTTP MCP endpoint:
   - CLI: 
px github:thanvantuan/llms-txt-seo-auditor https://yourstore.com --json
   - MCP (https://radar-day-gia.radardaygia.workers.dev/mcp): invoke udit_website_seo_ai with { "url": "https://yourstore.com" }.
2. **Triage blocking signals first:**
   - Check wafChallenge: if HTTP 403/429/503 returns a CDN challenge page, whitelist verified search/AI crawler user-agents before tuning content.
   - Check obots_ai_crawlers and llms_txt: confirm neither returns a soft-200 HTML fallback (	ext/html) masquerading as plain text/Markdown.
3. **Apply structured fixes:**
   - Generate starter root files (obots.txt, /llms.txt using discovered sitemapUrls, Schema.org WebSite/Offer JSON-LD) or run 
ode bin/cli.mjs https://yourstore.com --write-sample.
   - For Shopify Online Store themes, customize obots.txt.liquid / llms.txt.liquid rather than relying on fragile root redirects.
4. **Verify score recovery** by re-running the audit until --min-score 80 passes cleanly.

## Examples

`yaml
# GitHub Actions CI gate (.github/workflows/ai-seo.yml)
- uses: thanvantuan/llms-txt-seo-auditor@v1
  with:
    url: https://yourstore.com
    min-score: "80"
`

`ash
# Quick CLI scan & local starter export
npx github:thanvantuan/llms-txt-seo-auditor https://yourstore.com --write-sample
`

## Best Practices

- Never stuff thousands of raw SKUs into /llms.txt; keep core categories, top collections, shipping/return policy URLs, and canonical domain links concise.
- Pair /llms.txt with complete HTML product metadata and valid Schema.org JSON-LD (Product, Offer, Organization) on every product page.
- Separate search/AI user-agent rules (GPTBot, ClaudeBot, PerplexityBot, Googlebot) cleanly from abusive scraper rate limits at your CDN edge.
