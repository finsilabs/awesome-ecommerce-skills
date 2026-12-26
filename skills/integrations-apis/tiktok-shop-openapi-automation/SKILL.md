---
name: tiktok-shop-openapi-automation
description: "Automate TikTok Shop multi-account publishing, 1-15 photo carousels, showcase sync, comment replies, affiliate pipelines, and Spark Ads codes via OpenAPI 3.1."
category: integrations-apis
risk: safe
source: community
date_added: "2026-12-25"
tags: [tiktok-shop, openapi, n8n, social-commerce, affiliate-marketing, spark-ads]
tools: [claude-code, cursor, gemini-cli, codex-cli]
platforms: [platform-agnostic]
difficulty: intermediate
---

# TikTok Shop OpenAPI Automation

## Overview

This skill guides AI coding assistants to integrate multi-account TikTok Shop commerce workflows using a verified OpenAPI 3.1 REST contract (`https://api.ailingtu.com`, spec v1.14.0). It covers OAuth creator discovery across 22 global markets, creator showcase product syncing, hash-deduplicated media uploads, scheduled commerce videos and 1–15 image photo carousels, TikTok Business comment moderation, affiliate order pipelines, and Spark Ads authorization code lifecycle management.

## When to Use This Skill

- When building backend or n8n workflows that schedule shoppable TikTok Shop videos or 1–15 image photo carousels across multiple creator accounts
- When syncing seller or affiliate SKUs into creator showcases (`addToShowcase`) and attaching product anchors (`productInfo` / `productLinks`)
- When automating TikTok Business video comment polling, keyword-based replies, and timeout-safe deduplication
- When extracting creator-scoped affiliate orders and daily shop/SKU GMV analytics into a data warehouse (BigQuery, Snowflake, PostgreSQL)
- When automating Spark Ads authorization code generation, status auditing, and expiration renewal

## Core Instructions

1. **Authenticate server-side only** — Send `x-api-key: <YOUR_API_KEY>` from backend services or workflow runners; never expose API keys in browser code, logs, or version control.
2. **Verify authorized creators and shops first** — Call `GET /openapi/creatorAccount/pageList` (filtering `valid=true` and `authSource=TIKTOK_SHOP_CREATOR` for commerce publishing or `TIKTOK_BUSINESS_ACCOUNT_API` for comment APIs) to obtain `creatorId`, and `GET /openapi/tiktokshop/listAuthorized` for `thirdShopId`.
3. **Sync showcase products before attaching anchors** — Query `GET /openapi/tiktokshop/creatorAccount/product/listByShop` or `listByShowcase`. When adding SKUs via `POST /openapi/tiktokshop/creatorAccount/product/addToShowcase`, pass both `creatorId` and `addType` (`"PRODUCT_ID"` with 1–20 `productIds`, or `"PRODUCT_LINK"` with `productLink`), and always inspect `data.errors` even when HTTP `200` and `code === 0`.
4. **Upload videos and 1–15 photo slides via hash-deduplicated presign** — Call `POST /openapi/file/presign` with `fileName`, `contentType`, `size`, and `hash`. If `isNew=false`, reuse `fileId` directly and skip upload; if `isNew=true`, `PUT` raw bytes to `uploadUrl` (without `x-api-key`) and call `POST /openapi/file/confirm` with `{"fileId": "..."}`. Use `POST /openapi/tiktokshop/creatorAccount/photo/upload` strictly for custom video covers, not photo carousel slides.
5. **Schedule directly via `createCreatorPost`** — Pass `scheduledAt` (Unix ms) and `scheduledTz` (IANA timezone) directly inside `POST /openapi/creatorPost/create`. Keep `productInfo.title` / `productLinks[].title` at or under 30 characters. Do not call `POST /openapi/creatorPost/submit` (`{"postId": "..."}`) for scheduled tasks—`submit` is strictly for publishing an existing commerce video task immediately.
6. **Enforce non-idempotent timeout safety** — Never assume undocumented idempotency keys exist:
   - If `POST /openapi/creatorPost/create` times out, query `GET /openapi/creatorPost/pageList` before retrying.
   - If `POST /openapi/tiktok/comment/reply/create` times out, never rely solely on a single "latest `commentId`" watermark or blindly retry—persist every handled `commentId` and query `GET /openapi/tiktok/comment/replyPageList` to inspect the full reply thread first.
   - If `POST /openapi/tiktok/sparkAds/authorize/setting` or `/extend` times out, inspect state via `GET /openapi/tiktok/sparkAds/authorize/status` first.

## Examples

```bash
# 1. Search creator-scoped TikTok Shop affiliate orders (divide commissionRate by 100)
curl -sS -X POST "https://api.ailingtu.com/openapi/tiktokshop/creatorAccount/affiliateOrders/search" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "startTime": "2026-12-01",
    "endTime": "2026-12-25",
    "pageSize": 100
  }'
```

```bash
# 2. Enable Spark Ads authorization and generate a 60-day authCode (7, 30, 60, or 365 days)
curl -sS -X POST "https://api.ailingtu.com/openapi/tiktok/sparkAds/authorize/setting" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "creatorId": "2077242233106595840",
    "itemId": "7300000000000000000",
    "isAdPromotable": true,
    "authorizationDays": 60
  }'
```

```bash
# 3. Poll TikTok Business video comments (use maxCount 1-30, not pageSize)
curl -sS -G "https://api.ailingtu.com/openapi/tiktok/comment/pageList" \
  -H "x-api-key: YOUR_API_KEY" \
  --data-urlencode "creatorId=2077242233106595840" \
  --data-urlencode "videoId=7300000000000000000" \
  --data-urlencode "status=PUBLIC" \
  --data-urlencode "sortField=create_time" \
  --data-urlencode "sortOrder=desc" \
  --data-urlencode "includeReplies=true" \
  --data-urlencode "maxCount=30"
```

## Best Practices

- **Validate every response envelope** — Check both HTTP `2xx` and JSON `code === 0`, plus endpoint-specific partial error arrays such as `data.errors` on `addToShowcase`.
- **Keep date windows immutable during cursor pagination** — When iterating `nextPageToken` on `affiliateOrders/search`, keep `startTime` and `endTime` fixed until `nextPageToken` is empty.
- **Normalize `commissionRate` and currencies** — Divide `commissionRate` by `100` (`3000` = `30%`) and pass `currency=LOCAL` for local-currency (BRL/EUR/GBP) reporting or `currency=USD` for consolidated BI warehouses.
- **Respect plan rate limits** — Apply exponential backoff on HTTP `429` (`20–100 req/min` depending on tier).
- **Reference live machine-readable specs** — Full OpenAPI 3.1 docs (`https://ailingtu.com/en/openapi`), `SKILL.md` (`https://ailingtu.com/SKILL.md`), and 6 MIT-licensed n8n templates (`https://github.com/JanineZheng/n8n-tiktok-shop-workflows`).

## Common Pitfalls

| Problem | Solution |
|---------|----------|
| Sending `creatorAccountId` or `accountId` instead of `creatorId` | Always use `creatorId` across all creator, showcase, publishing, comment, and Spark Ads endpoints |
| Sending `pageSize` on `GET /openapi/tiktok/comment/pageList` | Use `maxCount` (integer `1–30`) for comment list pagination |
| Calling `POST /openapi/creatorPost/submit` after creating a scheduled post | `submit` (`{"postId": "..."}`) is only for immediately publishing a commerce video task; scheduled posts run automatically from `/create` |
| Blindly retrying `POST /openapi/tiktok/comment/reply/create` after a timeout | Query `GET /openapi/tiktok/comment/replyPageList` first to verify whether the reply was already created |
| Uploading 1–15 photo carousel images to `/tiktokshop/creatorAccount/photo/upload` | Use `POST /openapi/file/presign` + `PUT uploadUrl` + `POST /openapi/file/confirm`; `/photo/upload` is for custom video covers only |
| Assuming `code === 0` on `addToShowcase` means every SKU succeeded | Always inspect `data.errors[]` for per-SKU rejection reasons |

## Related Skills

- @marketplace-connectors
- @webhook-architecture
- @analytics-integration
