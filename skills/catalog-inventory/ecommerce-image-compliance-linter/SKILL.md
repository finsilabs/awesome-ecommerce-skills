---
name: ecommerce-image-compliance-linter
description: "Audit product catalog imagery against Amazon #FFFFFF 85% frame-fill, Google Merchant Center 500x500px minimums, and mobile Core Web Vitals WebP weight budgets in CI or locally"
category: catalog-inventory
risk: safe
source: community
date_added: "2027-01-01"
tags: [images, compliance, amazon, google-merchant-center, webp, core-web-vitals, catalog, linter, ci-cd]
triggers: ["audit product images", "check Amazon white background", "Google Merchant Center 500px", "product image compliance", "optimize ecommerce WebP LCP", "lint catalog photos"]
tools: [claude-code, cursor, gemini-cli, copilot, codex-cli, kiro, opencode]
platforms: [shopify, woocommerce, bigcommerce, custom]
difficulty: intermediate
---

# E-Commerce Image Compliance Linter

## Overview

Marketplace image rejections and oversized hero assets silently suppress Shopping impressions and inflate mobile bounce rates across Amazon, Google Merchant Center, Shopify, and WooCommerce. This skill guides you through auditing local or CI product image directories against hard 2027 compliance rules—including Google Merchant Center's 500×500px disapproval floor, Amazon's pure-white `#FFFFFF` 85% frame-fill standard, and `<135KB` WebP mobile LCP budgets—before publishing a catalog update.

## When to Use This Skill

- When preparing a product catalog feed for Google Merchant Center (500×500px minimum enforcement) or Amazon Seller Central (`#FFFFFF` Slot 1 rules)
- When migrating supplier photos into Shopify, WooCommerce, or a headless storefront and verifying mobile Core Web Vitals (LCP < 1.6s)
- When setting up automated CI/CD image checks in GitHub Actions so non-compliant assets never reach production
- When batch-generating or upgrading product imagery via remote MCP visual pipelines and validating outputs prior to upload

## Core Instructions

### Step 1: Audit compliance rules by target channel

| Channel / Standard | Minimum Resolution | Recommended Master | Background & Framing | File Size / Format |
|--------------------|--------------------|--------------------|----------------------|--------------------|
| **Amazon Main (Slot 1)** | 1000×1000px | 2000×2000px (1:1) | Pure `#FFFFFF`, ≥85% product fill, zero text/badges | sRGB JPEG/WebP |
| **Google Merchant Center** | 500×500px hard floor | 1600–2000px | Clean uncluttered background, zero watermarks | JPEG/WebP/PNG |
| **Shopify / WooCommerce PDP** | 1200px long edge | 1600–2048px (4:5 or 1:1) | Consistent studio lighting (5500K neutral) | WebP `<135KB` for LCP hero |
| **Zalando / Fashion** | 1000×1500px | 1600×2400px (2:3) | Neutral studio gray `#F4F4F4` | sRGB JPEG/WebP |

### Step 2: Run an automated local or CI compliance lint

Use the MIT-licensed [`ecommerce-image-compliance-linter`](https://github.com/keblezhu-eng/ecommerce-image-compliance-linter) CLI (or run an equivalent Pillow/Sharp audit script) against your product image directory:

1. Check pixel dimensions (`width >= 500` and `height >= 500` for GMC; `>= 1600` for Amazon zoom).
2. Sample border pixels on Slot 1 main images to verify pure `#FFFFFF` (RGB `>= 252` across all four corners).
3. Calculate bounding-box occupancy on cutout main images to confirm the product fills roughly `80%–88%` of the frame.
4. Flag any storefront hero file exceeding `150KB` so oversized PNGs are converted to WebP/AVIF before deploy.

### Step 3: Fix flagged assets without distorting packaging labels

- **Undersized thumbnails (`<1000px`)**: Replace with native 2000px studio masters rather than relying on marketplace auto-upscalers, which can warp small packaging typography.
- **Oversized hero PNGs (`>500KB`)**: Re-encode to WebP (quality `82–86`, `fetchpriority="high"`, never `loading="lazy"` on the first PDP image).
- **Non-white or off-center Slot 1 images**: Re-center the cutout to 85% occupancy on pure `#FFFFFF` with subtle natural contact shadows.

### Step 4: Automate ongoing checks in CI or agent workflows

Wire the compliance linter into GitHub Actions on pull requests modifying catalog assets, or pair your catalog pipeline with an MCP-connected visual production server (such as [Rewarx Studio Remote MCP](https://www.rewarx.com/lang/en/rewarx-mcp)) and browser-local verification tools so every new SKU ships compliant on Day 1.

## Examples

### Run a batch Pillow compliance check across `./catalog-images`

```python
from pathlib import Path
from PIL import Image

def audit_catalog(folder: str, min_px: int = 500, max_hero_kb: int = 150):
    issues = []
    for path in sorted(Path(folder).glob("*.*")):
        if path.suffix.lower() not in {".jpg", ".jpeg", ".png", ".webp"}:
            continue
        size_kb = path.stat().st_size / 1024
        with Image.open(path) as img:
            w, h = img.size
            rgb = img.convert("RGB")
            corners = [rgb.getpixel((0, 0)), rgb.getpixel((w - 1, 0)),
                       rgb.getpixel((0, h - 1)), rgb.getpixel((w - 1, h - 1))]
            is_white = all(min(c) >= 250 for c in corners)
        if min(w, h) < min_px:
            issues.append((path.name, f"FAIL GMC resolution: {w}x{h} < {min_px}px"))
        if size_kb > max_hero_kb:
            issues.append((path.name, f"WARN LCP weight: {size_kb:.0f}KB > {max_hero_kb}KB"))
        if path.stem.endswith("_main") and not is_white:
            issues.append((path.name, "FAIL Amazon Slot 1: corners not pure #FFFFFF"))
    return issues

for fname, msg in audit_catalog("./catalog-images"):
    print(f"{fname}: {msg}")
```

### GitHub Actions workflow using `ecommerce-image-compliance-linter`

```yaml
name: Lint Catalog Images
on:
  pull_request:
    paths: ["assets/products/**"]
jobs:
  image-compliance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"
      - run: pip install pillow
      - run: git clone https://github.com/keblezhu-eng/ecommerce-image-compliance-linter.git /tmp/linter
      - run: python /tmp/linter/lint_catalog.py assets/products --min-px 500 --max-kb 150
```

## Best Practices

- **Do** standardize master product files at 2000×2000px sRGB and derive lightweight `<135KB` WebP renditions for storefront PDPs.
- **Do** remove `loading="lazy"` and set `fetchpriority="high"` on the first product gallery image to keep mobile LCP under 1.6s.
- **Do** verify corner whiteness (`#FFFFFF`) and 85% bounding-box fill programmatically before uploading bulk Amazon flat files.
- **Don't** rely on generic auto-upscaling for skincare, supplement, or beverage bottles with small ingredient text—provide native high-resolution masters.
- **Don't** ship promotional stickers, watermarks, or borders on Slot 1 marketplace main images.

## Common Pitfalls

| Problem | Solution |
|---------|----------|
| Variant/swatch images fall below 500×500px and trigger GMC feed disapprovals | Run the directory linter across *all* variant images, not only parent hero images |
| Pure white background check passes locally, but Amazon flags gray shadows | Ensure outer 10px margin pixels are `#FFFFFF` (`RGB 255,255,255`) while keeping contact shadows tight beneath the base |
| 4K product photos slow mobile PDP load time above 3.5s | Serve 1200–1600px WebP (`q=82–85`) for PDP display and load full 2000px zoom images on user interaction |
| Packaging typography blurs after AI background replacement | Use pixel-locked foreground cutouts rather than regenerating the entire product in text-to-image prompts |

## Related Skills

- @catalog-import-export
- @product-feed-optimization
