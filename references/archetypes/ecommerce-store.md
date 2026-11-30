# Archetype — E-Commerce Storefront & Product Catalog

- **Last Verified:** `2026-11-30`
- **Trade / Surface:** Physical Product / D2C Commerce · Storefront & Checkout Flow
- **Typical Products:** Brand storefronts, multi-SKU catalogs, product configurators, digital goods shops, boutique retail.

## Recommended Taste Dial Starting Ranges
- **Design Variance:** `4–7` (editorial hero storytelling paired with predictable, high-trust catalog and checkout grids)
- **Motion Intensity:** `2–5` (smooth contained `1.02–1.03` product photo zoom, crisp add-to-cart feedback, fast drawer/dialog transitions)
- **Visual Density:** `4–6` (airy product presentation on landing/PDP; clear compact specs on filters, variants, and cart summary)

## Named Starting Directions (Offer 2–3 During Discovery)
1. **Quiet Luxury Editorial:** `Instrument Serif` + `Inter` (or `Switzer`), warm taupe/off-white ground, muted charcoal surfaces, restrained burgundy or deep navy CTA.
2. **Anti-Digital Warmth Craft:** Warm aged-paper cream canvas, earthy neutral cards, terracotta CTA, uncaptioned studio photography.
3. **Dopamine D2C High-Contrast:** Neutral light/dark anchor with a single vibrant saturated brand accent—strictly WCAG contrast-verified on every price tag, badge, and checkout button.

## Layout, Navigation & Media
- **Navigation:** Clean desktop top header with search, category index, and live cart badge; mobile sticky header with easy-reach filter/cart controls.
- **Product Storytelling:** Lead with crisp, real `AVIF`/`WebP` product photography (zero captions underneath photos). Keep variant selectors, pricing (`tabular-nums`), stock state, and primary *Add to cart* CTA visibly grouped above the fold on Product Detail Pages.
- **Checkout & Cart:** Progressive, low-friction forms with explicit labels, clear shipping/tax totals, and unmistakable error recovery for payment/address validation.

## High-Priority Verification & Traps to Avoid
- **Complete 6 UI states:** Out-of-stock/disabled variants, empty cart with helpful browse link, loading skeleton on filter updates, coupon/payment error recovery, and clear order confirmation.
- **Mobile `390px` check:** Sticky add-to-cart or thumb-reachable checkout action; zero clipped prices or overlapping variant pills.
- **Avoid:** Auto-advancing hero carousels, aggressive popup traps, fake scarcity countdowns, or unrequested WebGL unless building an explicit 3D product configurator with static fallback.
