# Modern Web Platform & Baseline Guardrails

- **Last Verified:** `2026-11-30`
- **Purpose:** Keep coding agents up to date with modern HTML, CSS, and browser standards so generated UIs avoid bloated legacy JS workarounds, obsolete CSS hacks, and fragile polyfills.

> **Companion Skill Note:** If the user's environment also has `GoogleChrome/modern-web-guidance` installed, consult it for deep API-level browser guidance and combine it with this skill's design blueprint and anti-slop direction. If it is not installed, follow the Baseline standards below and research live MDN / web.dev Baseline status whenever adopting newly shipped features.

---

## 1. Browser Support & Fallback Policy

- **Default policy:** Treat **Baseline Widely Available** features as safe to use directly without fallbacks.
- **Newly Available / Limited features:** Wrap progressive enhancements behind `@supports` (CSS) or feature detection (JS), and ensure the core layout and interaction remain fully usable without them.
- **Record per-app policy:** Document the project's explicit browser target inside `DESIGN.md` (for example: *Baseline Widely Available*, *Baseline 2026+*, or *Modern Chromium/Safari/Firefox last 2 versions*).

---

## 2. Prefer Native Modern Platform Features Over Heavy JS

| UI Need | Outdated Pattern to Avoid | Modern Web Standard | Fallback / Adoption Note |
| --- | --- | --- | --- |
| **Modals & Confirmation Dialogs** | Custom portal divs + manual focus-trap + manual Escape listeners | Native `<dialog>` with `showModal()`, `::backdrop`, and `closedby` (when supported) | Baseline Widely Available; progressive check for `closedby="any"` light-dismiss |
| **Popovers, Menus & Tooltips** | Heavy positioning libraries for simple popovers | HTML **Popover API** (`popover`, `popovertarget`) + `@starting-style` for entry animation | Baseline Widely Available for core Popover API; pair with CSS Anchor Positioning only with graceful fallback |
| **Expandable Disclosures / Credits** | Custom JS accordion state for simple show/hide | Native `<details>` + `<summary>` (with shared `name` attribute for exclusive accordions) | Baseline Widely Available; zero JS required |
| **Component-Scoped Responsive Layouts** | Viewport media queries alone for reusable cards/widgets | **CSS Container Queries** (`container-type: inline-size`, `@container`) | Baseline Widely Available; ideal for Bento grids and reusable dashboard cards |
| **Parent/State-Aware Styling** | Extra JS class toggles just to style a parent based on child state | CSS **`:has()`** selector (e.g., form field validation styling, card focus-within states) | Baseline Widely Available |
| **Light & Dark Theme Tokens** | Duplicating entire stylesheets or brittle JS theme swaps | Semantic CSS custom properties + `color-scheme: light dark` + `light-dark()` where supported | Use standard `@media (prefers-color-scheme: dark)` + `[data-theme]` overrides for broadest compatibility, or `light-dark()` when targeting Baseline 2024+ |
| **Smooth Entry / Exit Transitions** | JS animation libraries for basic dialog/popover reveal | `@starting-style` + `transition-behavior: allow-discrete` | Progressive enhancement; falls back cleanly to instant show/hide |
| **Scroll-Driven Animations & View Transitions** | Heavy scroll-jacking JS libraries that hurt INP | CSS `animation-timeline` / `view-timeline` and View Transitions API | **Not yet universal Baseline across all browsers**—gate behind `@supports` and `@media (prefers-reduced-motion: no-preference)` with clean static fallbacks |
| **Responsive Media & Performance** | Uncompressed PNG/JPG hero assets without dimensions | `AVIF` / `WebP` via `<picture>` or `srcset`, explicit `width`/`height` (zero CLS), `fetchpriority="high"` on LCP hero image, `loading="lazy"` below the fold | Baseline Widely Available |

---

## 3. Framework Adaptation Without Dropping Modern Features

The patterns above work across vanilla HTML/CSS, React, Next.js, Vue, Svelte, and Tailwind CSS:

- **SSR & Hydration Safety:** Guard browser-only APIs (`window`, `matchMedia`, `showModal()`) inside client effects or event handlers.
- **Unique IDs:** Use framework ID helpers (such as React `useId()`) for `aria-describedby`, `popovertarget`, and form `<label htmlFor>` links so repeated components never collide.
- **Unscoped Root Tokens:** Keep `:root`, `[data-theme]`, `@starting-style`, and `@media (prefers-reduced-motion: reduce)` in global top-level CSS rather than scoped component styles.
- **Core Web Vitals Discipline:** Protect **LCP** (preloaded/prioritized hero media, minimal web-font blocking with `font-display: swap`), **CLS** (reserved image/skeleton dimensions), and **INP** (avoid main-thread blocking handlers and heavy filter blurs during scroll/input).
