# Archetype — Mobile-First Utility & Personal Web App

- **Last Verified:** `2026-11-30`
- **Trade / Surface:** Software / Consumer Utility · Mobile-First Web App / PWA
- **Typical Products:** Expense trackers, habit/fitness logs, trip planners, calculators, quick note/bookmark utilities, personal toolboxes.

## Default 6 Taste Dials (Calibrate After Preview)
`Layout 2–5` (ergonomic consistency) · `Density 5–7` (scannable, `>= 44px` tap targets) · `Motion 2–4` (`<160ms` tactile feedback) · `Borders 3–6` (clean card framing) · `Corners 5–8` (friendly modern `8–14px`) · `Typography 2–5` (fast native sans or clean grotesk + `tabular-nums`)

## Named Starting Directions (Offer 2–3 During Discovery)
1. **Zero-Latency Native Utility (Adaptive Dual-Mode):** System UI fonts (`SF Pro` / `Segoe UI` / OS sans) + `ui-monospace` numbers (`tabular-nums`), OLED-friendly dark mode + low-glare light mode.
2. **Neurodiverse Soft-UI:** `Inter`, soft warm off-white canvas, calm structural cards, high-contrast deep navy primary actions for distraction-free daily use.
3. **Eco-Futurism Calm Tracker:** Ivory or deep forest ground, botanical muted surfaces, crisp cobalt or lime completion accent.

## Layout, Navigation & Media
- **Navigation:** **Thumb-friendly bottom navigation bar** (`3–5` top-level destinations max) on mobile (`390px`), adapting cleanly to a compact top bar or rail on tablet/desktop (`768px`–`1440px`).
- **Touch Ergonomics:** Minimum `44x44px` tap targets, comfortable spacing between destructive and routine actions, and safe-area bottom inset padding for notched devices.
- **Primary Action First:** Surface the core daily action immediately (e.g., *Add entry*, *Start timer*) rather than burying it behind nested menus.

## High-Priority Verification & Traps to Avoid
- **All 6 UI states including offline/sync:** Explicitly design `loading`, `empty` (friendly first-run prompt), `error` (retry without losing typed input), `success`, and `disabled/offline` states.
- **Performance on older phones:** Avoid heavy `backdrop-filter: blur()` over scrolling lists, zero WebGL, and minimal font payloads.
- **Viewport test priority:** Treat `390px` as the primary viewport first, then verify clean expansion at `768px`, `1024px`, and `1440px`.
