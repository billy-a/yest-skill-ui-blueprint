# Examples — Yest UI Blueprint

Realistic walkthroughs showing how `yest-ui-blueprint` prevents generic AI slop across three common scenarios: a matched archetype, a niche app requiring live research first, and an existing codebase with locked design tokens.

---

## Example 1 — New App (Matched Archetype: B2B Usage & Billing Dashboard)

**User prompt:**
> "Build a modern, clean billing and API usage dashboard for our SaaS app."

**Without `yest-ui-blueprint` (typical default output):**
- Jumps straight into JSX with a purple-pink gradient header, three identical KPI cards, unstyled default `Inter`, hardcoded hex colors, happy-path data only, and a *Cancel subscription* button placed right beside *Update card*.

**With `yest-ui-blueprint` (`new-app` mode → `references/archetypes/saas-dashboard.md`):**
1. **Inspects repo:** Confirms no `DESIGN.md` or `:root` token file exists yet.
2. **Asks the 5 discovery questions + proposes 2–3 named directions:**
   - *Option A — Developer Precision (Adaptive Dual-Mode):* `Geist` + `Geist Mono` (`tabular-nums`), stepped neutral slate surfaces, cobalt `10%` accent, Taste Dials `Variance 3 / Motion 2 / Density 7`.
   - *Option B — Neurodiverse Soft-UI:* `Inter` (Display + Text), warm low-glare off-white ground, deep navy primary controls, Taste Dials `Variance 2 / Motion 1 / Density 6`.
3. **Locks `DESIGN.md` + `tokens.css`** once the user picks Option A (Adaptive Light + Dark, Baseline Widely Available browser policy).
4. **Implements & verifies:**
   - Uses semantic CSS tokens (`--bg-canvas`, `--bg-surface`, `--accent-primary`), native `<dialog>` for destructive cancellation confirmation separated from routine card updates, and all 6 UI states (`default`, `loading`, `empty`, `error`, `success`, `disabled/recovery`).
   - Checks `1440px`, `1024px`, `768px`, and `390px` viewports so long invoice IDs and currency totals never clip, then closes with an honest `### UI Blueprint Summary`.

---

## Example 2 — Niche App Without a Direct Archetype (Research-First Fallback)

**User prompt:**
> "I want to build a web app for an independent podcast network with live show schedules, episode transcripts, and a listener membership club. I'm not sure what design direction fits best."

**Without `yest-ui-blueprint` (typical default output):**
- Guesses a generic dark Spotify clone with neon glow cards, random placeholder copy, and no consistent reading typography for long transcripts.

**With `yest-ui-blueprint` (`new-app` mode → Research-First Gate):**
1. **Detects multi-category niche:** Combines editorial reading (transcripts), time-based scheduling, and persistent audio utility—no single bundled archetype covers all three alone.
2. **Researches first & summarizes findings (before proposing layouts):**
   - Long-form transcripts require comfortable `60–72ch` reading measure and low-glare contrast.
   - Persistent audio playback needs a fixed bottom bar on mobile (`390px`) that does not collide with main navigation or cover primary CTAs.
   - Editorial show art should carry visual personality without adding captions underneath every cover image.
3. **Proposes 3 named directions with trade-offs:**
   - *Option A — Warm Editorial Studio (`Anti-Digital Warmth`):* Aged cream canvas, `Instrument Serif` + `Inter` + `DM Mono` timestamps, strong reading focus.
   - *Option B — Broadcast Newsroom (`Swiss Neutral`, Adaptive Dual-Mode):* Crisp hairline schedule grid, `Switzer` + `IBM Plex Mono`, fast scannability across live slots.
   - *Option C — Night Radio (`Quiet Luxury` Dark):* Charcoal canvas, muted gold live indicator, calm late-night listening atmosphere.
4. **Generates tailored `DESIGN.md` + `tokens.css`** after user selection, documenting the research date, audio-player spacing tokens, and Baseline progressive fallbacks (`@supports` around view transitions).

---

## Example 3 — Existing Codebase (`extend` Mode: Preserving Locked Tokens)

**User prompt:**
> "Add an invoice history drawer to our existing billing page so users can filter by year and download receipts."

**Without `yest-ui-blueprint` (typical default output):**
- Introduces a new font weight, invents ad-hoc Tailwind/hex colors that clash with the existing theme, builds a custom JS modal overlay without focus management, and skips the empty/error states when no invoices exist for a selected year.

**With `yest-ui-blueprint` (`extend` mode):**
1. **Inspects repo first:** Finds existing `DESIGN.md` and `tokens.css`.
2. **Skips full onboarding:** Preserves the project's locked palette, typography, and Taste Dials without asking redundant branding questions.
3. **Applies craft & modern web standards:**
   - Implements the drawer using native `<dialog>` (with keyboard `Escape` + focus management) and CSS Container Queries so invoice rows adapt cleanly inside narrow widths.
   - Reuses existing `--bg-surface`, `--border-subtle`, `--ink-muted`, and `--accent-primary` tokens exclusively.
   - Builds all 6 states: default list with `tabular-nums`, loading skeletons, empty state (*"No invoices for [Year]"* + reset filter button), network error state with inline retry, download success feedback, and disabled export button while fetching.
4. **Discloses verification honestly:** Lists anti-slop lint results, token compliance, and whether live multi-viewport browser inspection ran in the current session.
