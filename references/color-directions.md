# Color Directions & 60-30-10 Token Architecture

- **Last Verified:** `2026-11-30`
- **Evidence Baseline:** Documented 2026–2027 agency color-strategy frameworks, WCAG 2.2 AA/AAA contrast guidelines, and adaptive OLED dark-mode standards.

## The 60-30-10 Functional Ratio

Structure every app's semantic tokens around three intentional visual tiers rather than arbitrary hex codes:

- **60% — Primary Canvas / Ground (`--bg-canvas`):** Sets overall mood and breathing room. Avoid harsh `#000000` or glaring `#FFFFFF` unless intentionally high-contrast editorial.
- **30% — Structural Surfaces (`--bg-surface`):** Cards, sidebars, navigation bars, form panels, and subtle tonal layering.
- **10% — Primary Accent (`--accent-primary`):** Strictly reserved for primary CTAs, active navigation indicators, key data highlights, and keyboard focus rings.

---

## Seven Named Palette Directions

Present 2–3 relevant named directions during discovery instead of vague words like "clean" or "modern":

| Direction | Characteristic Hues | 60 / 30 / 10 Application | Best Sector Fit | Accessibility & Craft Notes |
| --- | --- | --- | --- | --- |
| **Anti-Digital Warmth** | Aged paper cream, terracotta, burnt sienna, warm charcoal | 60% warm cream ground, 30% earthy stone surfaces, 10% terracotta/sienna CTA | Hospitality, cafes, studios, wellness, artisan brands, services | Signals human craft and tactility; counter-move against glossy AI perfection |
| **Neurodiverse Soft-UI** | Warm off-white cream, muted slate, high-contrast deep navy | 60% low-glare soft cream, 30% calm structural tint, 10% deep navy CTA & primary ink | Healthcare, clinics, SaaS productivity, reading-heavy apps, education | Eliminates pure-white glare while keeping strong legibility |
| **Quiet Luxury** | Warm taupe, off-white or charcoal, desaturated burgundy, deep navy, muted gold | 60% muted neutral or deep charcoal canvas, 30% tonal layering, 10% restrained accent | High-ticket B2B, luxury commerce, fashion, advisory, architecture | Conveys authority through restraint rather than loud trends |
| **Eco-Futurism** | Ivory (`#FFFFF0`), evergreen (`#228B22`), deep forest, electric lime or cobalt accent | 60% ivory or deep forest base, 30% botanical mid-tones, 10% crisp lime/cobalt CTA | Climate tech, clean energy, sustainable D2C, modern fintech | Balances ecological trust with forward-looking product clarity |
| **Bioluminescent Depth** | Deep ocean slate, midnight navy, electric teal, phosphorescent green | 60% deep ocean/dark canvas, 30% layered slate surfaces, 10% glowing teal/emerald focus | AI platforms, developer tools, deeptech, spatial software | Modern dark-native alternative to overused static purple-pink AI gradients |
| **Dopamine High-Contrast** | Crisp light/dark neutral anchors paired with saturated high-energy accents | 60% neutral anchor, 30% structured cards, 10% saturated playful accent | Consumer lifestyle, beauty, youth apps, social/creator tools | Audit WCAG contrast strictly on every button, input border, and badge |
| **Adaptive Dual-Mode** | System-matched light & dark semantic token pairs | Semantic tokens authored together for light, dark, and low-glare OLED | Cross-platform SaaS, mobile web utilities, developer dashboards | Treat dark mode as a day-one token contract, never an inverted afterthought |

---

## Non-Negotiable Contrast & Dark-Mode Rules

1. **WCAG AA Minimums:** Enforce at least `4.5:1` contrast for normal body copy and `3:1` for large text (`>= 24px` or `>= 18.66px` bold), input borders, icons, and focus indicators in **both** light and dark themes.
2. **Use Semantic Tokens Everywhere:** Components should reference `--bg-surface`, `--ink-primary`, `--border-subtle`, and `--accent-primary`—never hardcoded hex values inside component styles.
3. **Elevate Dark Surfaces by Lightness, Not Heavy Drop Shadows:** In dark mode, step surface lightness slightly upward (`#111317` canvas → `#1a1d24` surface → `#232731` hover) paired with crisp 1px subtle borders.
4. **Separate Destructive from Primary Accents:** Keep `--status-error` visibly distinct from `--accent-primary` so destructive actions never blend into routine saves or primary CTAs.
