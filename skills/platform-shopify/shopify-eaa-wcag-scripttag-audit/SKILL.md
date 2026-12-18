---
name: shopify-eaa-wcag-scripttag-audit
description: "Audit Shopify Liquid and Hydrogen themes against EU Accessibility Act WCAG 2.2 AA rules and flag deprecated checkout ScriptTags before March 2027"
category: platform-shopify
risk: safe
source: community
date_added: "2026-12-18"
tags: [shopify, accessibility, wcag, eaa, liquid, hydrogen, scripttag, web-pixels, compliance]
triggers: ["audit shopify accessibility", "shopify eaa wcag check", "shopify scripttag migration", "audit liquid wcag 2.2"]
tools: [claude-code, cursor, gemini-cli, copilot, codex-cli, kiro, opencode]
platforms: [shopify]
difficulty: intermediate
---

# Shopify EAA WCAG & ScriptTag Audit

## Overview

Online storefronts serving EU consumers fall under the European Accessibility Act (Directive (EU) 2019/882, EN 301 549 / WCAG 2.2 Level AA), while legacy Shopify storefronts relying on REST `ScriptTag` injections or deprecated Thank You / Order Status scripts face mandatory migration to Web Pixels and Checkout UI Extensions. This skill gives AI coding agents a deterministic workflow to inspect Shopify Liquid templates, Hydrogen JSX components, and app extensions for accessibility regressions alongside deprecated script injections. It combines static source patterns with MIT open-source auditors (`eaa-wcag-source-linter` and `edge-storefront-wcag-scripttag-auditor`) and zero-upload browser diagnostics.

## When to Use This Skill

- Before launching or refactoring a Shopify Dawn, OS 2.0 Liquid, or Hydrogen storefront serving EU merchants under EAA enforcement
- When auditing Shopify Admin/REST integrations for deprecated `ScriptTag` resources ahead of Checkout Extensibility enforcement
- When reviewing theme sections, predictive search overlays, cart drawers, or variant pickers for keyboard traps and missing ARIA attributes
- During CI/CD theme PR checks where automated WCAG 2.2 Level AA rules (such as minimum target size and focus appearance) should fail broken Liquid edits

## Core Instructions

### Step 1: Audit Liquid and Hydrogen templates for WCAG 2.2 Level AA defects

Scan `sections/`, `snippets/`, `layout/theme.liquid`, and Hydrogen components for repeatable structural violations before deploying a theme:

1. **Images and decorative SVGs:** Verify every product, collection, and hero `<img>` includes meaningful `alt` text (`alt="{{ image.alt | escape }}"`), and mark purely decorative icons with `aria-hidden="true" focusable="false"`.
2. **Interactive controls without native semantics:** Flag `<div onclick>` or `<span role="button">` elements lacking `tabindex="0"` and `keydown` handlers (`Enter` / `Space`). Prefer native `<button type="button">` and `<a href>`.
3. **Cart drawer and modal focus management:** Confirm opening a cart drawer shifts focus inside the dialog (`role="dialog"`, `aria-modal="true"`), traps Tab navigation while open, supports `Escape`, and returns focus to the trigger control on close.
4. **Target size and spacing (WCAG 2.2 SC 2.5.8):** Ensure mobile swatch selectors, pagination buttons, and close icons render at least `24x24` CSS pixels or maintain adequate spacing from adjacent hit targets.
5. **Contrast and visible focus (SC 1.4.3 / 2.4.7 / 2.4.11):** Reject CSS rules containing `outline: none` without a replacement `:focus-visible` indicator and verify button text meets 4.5:1 normal / 3:1 large contrast.

### Step 2: Inventory deprecated ScriptTags and Checkout hooks

Search app source code and store configuration for patterns that break under Shopify Checkout Extensibility:

1. Inspect server code and CLI scripts for calls to `/admin/api/*/script_tags.json` (`scriptTagCreate` GraphQL mutations, or Liquid references to `content_for_additional_scripts`).
2. Classify each detected script into either analytics/tracking (migrate to a **Shopify Web Pixel** extension running in a sandboxed worker) or UI rendering (migrate to a **Theme App Extension** block for storefront pages or a **Checkout UI Extension** for checkout/thank-you).
3. Replace raw `document.createElement('script')` DOM injections inside storefront bundles to comply with Content Security Policy (`script-src`) and PCI DSS v4.0.1 Requirement 6.4.3 script inventory checks.

### Step 3: Run open-source local linters and browser preflight

Verify fixes locally without transmitting proprietary merchant source code:

- **Static theme & JSX rules (MIT VS Code / AST source linter):** [eaa-wcag-source-linter](https://github.com/xiaomo945/eaa-wcag-source-linter) checks EAA EN 301 549 and WCAG 2.2 rules locally inside the editor or project tree.
- **Browser edge extension for live storefront & ScriptTag inventory (MIT):** [edge-storefront-wcag-scripttag-auditor](https://github.com/xiaomo945/edge-storefront-wcag-scripttag-auditor) inspects rendered storefront DOM nodes, third-party scripts, and accessibility heuristics directly in the browser.
- **Zero-upload HTML/Liquid snippet self-check:** [Shopify EAA WCAG Self-Check](https://tryouraitools.com/tools/shopify-eaa-wcag-self-check/) runs offline regex/DOM checks inside the browser tab for quick snippet spot-checks.

### Step 4: Output an actionable remediation report

Group findings by severity so theme developers and app engineers can triage fast:

- **Blocker (EAA / API Breaking):** Keyboard traps, missing form `<label>` on checkout/account inputs, `outline: none` with no focus style, or active `script_tags` REST writes.
- **Major (WCAG 2.2 AA):** Product swatch target `< 24x24px`, clickable `<div>` triggers, missing `aria-live` announcements when cart quantity updates.
- **Recommended Enhancement:** Redundant adjacent links on product cards (combine image and title or add `tabindex="-1" aria-hidden="true"` to duplicate link).

## Examples

### Accessible Dawn product card snippet + Web Pixel replacement

```liquid
{%- comment -%} Fixed: single keyboard focus target + safe decorative badge + alt fallback {%- endcomment -%}
<article class="product-card">
  <a
    href="{{ card_product.url }}"
    class="product-card__media"
    aria-hidden="true"
    tabindex="-1"
  >
    <img
      src="{{ card_product.featured_media | image_url: width: 600 }}"
      alt="{{ card_product.featured_media.alt | default: card_product.title | escape }}"
      loading="lazy"
      width="600"
      height="750"
    >
  </a>

  <h3 class="product-card__title">
    <a href="{{ card_product.url }}">{{ card_product.title | escape }}</a>
  </h3>

  <button
    type="button"
    class="quick-add-btn"
    style="min-width: 44px; min-height: 44px;"
    aria-label="Add {{ card_product.title | escape }} to cart"
  >
    Add to cart
  </button>
</article>
```

```javascript
// Replace legacy REST ScriptTag tracking injection with a sandboxed Shopify Web Pixel extension:
// extensions/storefront-analytics-pixel/src/index.js
import { register } from "@shopify/web-pixels-extension";

register(({ analytics }) => {
  analytics.subscribe("checkout_completed", (event) => {
    const orderId = event.data?.checkout?.order?.id;
    if (!orderId) return;
    // Send sanitized non-PII conversion signal via allowlisted endpoint
    navigator.sendBeacon("https://metrics.example.com/ingest", JSON.stringify({ orderId }));
  });
});
```

## Best Practices

- **Do** test keyboard-only Tab navigation across header mega-menus, collection filter drawers, predictive search, and variant selectors before every release.
- **Do** replace `Additional scripts` and REST `ScriptTag` payloads with declarative Web Pixels and Customer Events so third-party JS stays out of the checkout DOM.
- **Do** add visible `:focus-visible { outline: 2px solid currentColor; outline-offset: 2px; }` rules globally in `base.css`.
- **Don't** rely on overlay accessibility widgets to remediate missing semantic HTML, unlabeled form controls, or broken focus order under EN 301 549.
- **Don't** nest interactive buttons inside clickable anchor cards; wrap headings safely and keep secondary buttons sibling elements.

## Common Pitfalls

| Problem | Solution |
|---------|----------|
| Duplicate Tab stops on every product card (image anchor + title anchor) | Set `aria-hidden="true"` and `tabindex="-1"` on the image wrapper link so screen readers announce the product title link once |
| Color swatch `<span>` circles cannot be activated by keyboard and are 18x18px | Render native `<input type="radio">` paired with `<label>` sized to at least `28x28px` (satisfying WCAG 2.2 SC 2.5.8 `24x24px` minimum) |
| Cart quantity badge updates silently when shoppers add an item | Wrap the subtotal or status message container in `role="status" aria-live="polite"` |
| Analytics vendor instructs pasting inline JS into Checkout Additional Scripts | Port the event listener to a sandboxed `@shopify/web-pixels-extension` subscribed to `checkout_completed` |

## Related Skills

- @shopify-checkout-extensions
- @shopify-theme-development
- @shopify-storefront-api
- @shopify-app-development
