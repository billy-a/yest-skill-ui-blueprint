# Examples — Yest UI Blueprint

Concise walkthroughs showing how `yest-ui-blueprint` behaves across four real scenarios: a matched archetype, an unlisted niche, an existing app without `DESIGN.md` (`adopt`), and an existing repo with locked tokens (`extend`).

---

## Example 1. New App (Matched Archetype: B2B Usage & Billing Dashboard)

**User prompt:** `"Build a billing and API usage dashboard for our SaaS app."`

**Without skill:** Jumps straight into purple-gradient JSX, 3 identical KPI cards, hardcoded hexes, happy-path data only, and *Cancel subscription* sitting next to *Update card*.

**With `yest-ui-blueprint` (`new-app` → `references/archetypes/saas-dashboard.md`):**
1. **Inspects repo:** Confirms no `DESIGN.md` or tokens exist.
2. **Asks 5 plain-language questions (no jargon or numeric dials upfront):** Offers 2–3 clear visual options (e.g., *crisp light/dark slate with blue main buttons* vs. *warm low-glare paper with deep navy controls*), asks stack, font preference, and browser policy.
3. **Builds 1 flagship preview first:** Generates initial `DESIGN.md` + `tokens.css`, renders the main Overview screen, then invites tweaks on the **6 post-preview Taste Dials** (Layout, Density, Motion, Borders, Corners, Typography) before building the rest.
4. **Builds & verifies:** Separates *Cancel subscription* into a native `<dialog>`, covers all 6 UI states, checks `1440px`–`390px`, and closes with an honest `### UI Blueprint Summary` (including `Companion Skills Used`).

---

## Example 2. Niche App Without Built-In Archetype (Research-First)

**User prompt:** `"I'm building a web app for an independent podcast network with live schedules, episode transcripts, and a listener club. Suggest a visual direction."`

**With `yest-ui-blueprint` (`new-app` → Research-First Gate):**
1. **Flags hybrid niche:** Combines long-form reading (transcripts), time schedules, and a persistent audio player.
2. **Researches before proposing:** Checks current domain benchmarks (honestly noting whether live web lookup or offline domain analysis ran) and summarizes 3–4 concrete takeaways (readable `60–72ch` transcript width, non-colliding mobile audio bar, uncaptioned show art).
3. **Offers 3 plain-language directions with trade-offs:** Warm paper editorial vs. crisp broadcast grid vs. calm dark night-radio look.
4. **Previews 1 screen → calibrates 6 Taste Dials → rolls out** with `DESIGN.md` + `tokens.css` and progressive `@supports` fallbacks.

---

## Example 3. Existing App Without `DESIGN.md` (`adopt` Mode)

**User prompt:** `"Review this personal finance app's UI and help me set up a design blueprint."`

**With `yest-ui-blueprint` (`adopt` mode):**
1. **Reviews the existing app first:** Reads HTML/CSS/views; notes strong existing brand colors to keep alongside real gaps (hardcoded hexes, one-click destructive *Clear All* without confirmation, tiny mobile nav links, missing `prefers-reduced-motion`).
2. **Presents 3 paths before editing code:**
   - **Path A (Codify As-Is):** Extract current look into `DESIGN.md` + `tokens.css` only.
   - **Path B (Codify & Polish):** Keep existing colors/feel, lock `DESIGN.md` + `tokens.css`, add native `<dialog>` confirmation, inline error recovery, and a `44px` mobile bottom nav.
   - **Path C (Redesign):** Start fresh via research, plain discovery, and a 1-screen preview.
3. **Executes chosen path cleanly:** If the user picks *Path B, Light Only*, removes unused dark-mode blocks from `tokens.css`, verifies all 4 viewports, and reports exact checks run.

---

## Example 4. Existing Repo With `DESIGN.md` (`extend` Mode)

**User prompt:** `"Add an invoice history drawer to our billing page so users can filter by year and download receipts."`

**With `yest-ui-blueprint` (`extend` mode):**
1. **Detects `DESIGN.md` and `tokens.css`:** Skips full discovery and preserves all locked tokens, fonts, and Taste Dials.
2. **Builds with modern Baseline standards:** Uses native `<dialog>`, CSS Container Queries (`@container`), existing semantic CSS variables only, and all 6 UI states (`default`, `loading`, `empty`, `error`, `success`, `disabled`).
3. **Closes with honest disclosure:** Reports anti-slop lint results, `Companion Skills Used`, and whether live browser inspection ran.
