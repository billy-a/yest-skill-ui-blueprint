# Component, Layout, State & Motion Specifications

- **Last Verified:** `2026-11-30`
- **Evidence Baseline:** Synthesized from real-product UI audit playbooks, multi-viewport browser QA standards, and 2026–2027 cross-device UX practices.

## 1. Navigation & Responsive Reach
- **Desktop:** Use a clean single-row top header (marketing/commerce) or structured collapsible sidebar (SaaS/app workspaces) with clear hierarchy and no competing CTA buttons.
- **Mobile (`<= 768px`):** Place frequent utility actions inside a sticky top bar or **thumb-friendly bottom navigation bar** within one-handed reach.
- **Accessibility:** Verify logical keyboard `Tab` order, skip-to-content link where helpful, and unmistakably visible `:focus-visible` outlines.

## 2. Hero & First-Screen Architecture
Pick **one intentional hero structure** suited to the product instead of an unguided generic stack:
`split` · `centered` · `product-frame` · `editorial-photo` · `place` · `collage` · `editorial-type` · `statement-word` · `film-loop` · `triptych` · `workspace-overview`

- On marketing pages, keep the hero uncluttered on the initial desktop screen (`1440x900`) so the headline, value proposition, and primary CTA fit above the fold with no second section heading awkwardly peeking in.
- Guarantee zero horizontal scroll across `1440px`, `1024px`, `768px`, and `390px`.

## 3. Buttons & Action Hierarchy
- Reserve the `10%` accent fill for the single primary action per view or section.
- Use crisp tactile micro-feedback (`<200ms` subtle hover shift and active press state) and clear `disabled` / `loading` feedback (avoid collapsing button width when switching to a spinner).
- **Isolate destructive actions:** Visually and spatially separate routine edits (e.g., *Update billing method*) from destructive actions (e.g., *Cancel subscription* or *Delete workspace*), and confirm irreversible actions with a clear native `<dialog>`.
- Enforce comfortable touch targets (`>= 44x44px` on mobile).

## 4. Forms, Labels & Validation
- Simplify fields progressively using known context instead of multi-column form walls.
- Keep labels explicit, persistent, and scannable (never use placeholders as the sole label).
- Verify contrast on every input border, value text, placeholder, helper text, and error message.
- Clearly distinguish inline validation/network errors from empty states, and offer direct inline recovery without wiping valid user input.

## 5. Cards, Bento Grids & Visual Proof
- Replace identical three-column icon-title-paragraph rows with purposeful asymmetric Bento grids, live HTML UI fragments, clean hub-and-branch diagrams, or real editorial photography.
- Enforce equal left and right outer page margins and predictable responsive collapse at `768px` and `390px`.
- For linked cards, subtle `2px` lift on hover and `1.02–1.03` contained image zoom inside `overflow: hidden` frames feel crisp without causing layout shift.

## 6. Data Tables & Complete 6 UI States
Every interactive view, list, table, or form must implement and verify all **6 UI states**:
1. **`default`** — Clear data hierarchy, aligned numbers (`tabular-nums`), and primary controls visible.
2. **`loading`** — Dimension-matched skeletons or clean inline progress indicators that prevent layout shift (CLS).
3. **`empty`** — Explains why the area is empty and gives a single clear call to action to populate it.
4. **`error`** — Explains what failed in plain language with a working retry or recovery control.
5. **`success`** — Confirms completion cleanly without blocking subsequent work.
6. **`disabled / recovery`** — Clearly signals unavailable actions and guides recovery (e.g., permissions, offline, undo).

On narrow `390px` viewports, confirm that long labels, dates, invoice IDs, and currency amounts wrap or reflow cleanly without clipping critical controls.

## 7. Motion & Micro-Interactions (INP-Safe)
- Treat slow or janky animation as a UX and Core Web Vitals (INP) bug.
- Match easing to brand tone: calm, smooth ease-out for luxury/finance/clinical apps; crisp subtle springs for playful consumer utilities.
- Trigger hero entrance once on load (`data-enter` or CSS `@starting-style`), avoid heavy fullscreen backdrop blurs on mobile, and **always honor `prefers-reduced-motion: reduce`**.
- Focus micro-interactions on meaningful moments: state confirmation, empty-to-populated transitions, focus feedback, and task completion.

## 8. 3D, WebGL, Photography & Footers
- **Sector media boundary:** Permit WebGL/3D **only** for software, tech, or gaming—capped at `<= 4` contexts with static mobile/reduced-motion fallbacks. Enforce **zero WebGL** for physical places and local services (cafes, clinics, hotels, studios); lead with crisp real photography in `AVIF`/`WebP` with responsive sizing and lazy-loading below the fold.
- **Image cleanliness:** Keep photographs uncaptioned inside visual sections; if archive/photographer credits are required, consolidate them into one clean expandable footer row (`<details>`).
- **Realistic safe sample data:** Never invent fake street house numbers, tax/VAT IDs, or real-format phone numbers. Use district/city names only and RFC-reserved `.example` domains (`hello@studio.example`).
