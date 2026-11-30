# Anti-Slop Blacklist & Pre-Flight Lint

- **Last Verified:** `2026-11-30`
- **Purpose:** Naming statistical AI clichés explicitly prevents coding agents from falling back to generic defaults. Every item below should trigger an automatic rewrite before handoff.

## Banned Patterns & Mandatory Replacements

| AI Slop Pattern | Why It Fails | Mandatory Human-Grade Replacement |
| --- | --- | --- |
| **Purple-pink or neon-blue AI glow gradients** | Overused statistical shorthand for "modern AI SaaS" | Lock a domain-matched 60-30-10 palette from `references/color-directions.md` (or real brand hexes) |
| **Three identical icon-title-paragraph feature cards** | Lazy symmetric filler when product proof is missing | Use an asymmetric Bento grid, live HTML UI fragments, structured diagrams, or real editorial photography |
| **Decorative eyebrows & fake numbering (`001 · Capabilities`)** | Artificial hierarchy padding on non-sequential copy | Remove fake `01 / 02 / 03` markers and all-caps eyebrows; let type scale and whitespace establish hierarchy |
| **Single accented word in headlines** | Synthetic emphasis trick that breaks typographic cohesion | Use cohesive headlines (`400–500` weight, tight tracking `-1.4%` to `-2.5%`) or clean display-serif contrast |
| **Fake dashboard hero illustrations & generic blob art** | Placeholder art that hides what the product actually does | Render real HTML UI fragments for software/SaaS, crisp SVGs for diagrams, and real photos for physical products/places |
| **Unstyled default Inter + generic gray neutrals** | Signals zero typographic or surface craft | Configure exact optical sizing/tracking/line-height, or pick a curated system (`Geist`, `Switzer`, `Instrument Serif`, or tuned native system UI) |
| **Captions under every photograph** | Clutters layouts like a generic template gallery | Keep photos clean and uncaptioned; place required credits in a single expandable `<details>` footer row |
| **Gratuitous 3D tilt, auto-carousels & timed tabs** | Hurts readability, accessibility, and INP responsiveness | Use restrained micro-interactions (`2px` card lift, `1.02` image zoom, explicit user-controlled tabs) and honor `prefers-reduced-motion` |
| **WebGL shaders on local/physical businesses** | Tech-demo distraction that slows mobile and hurts trust | Restrict WebGL/3D strictly to software, tech, and gaming (`<= 4` contexts); use real photography and flat surfaces for local services |
| **Happy-path-only screens & marketing fluff** | Breaks on real data and reads like synthetic copy (*"Unlock the power of..."*, *"Elevate your workflow..."*, lorem ipsum) | Implement all 6 UI states (`default`, `loading`, `empty`, `error`, `success`, `disabled/recovery`), use concrete domain copy, and use `.example` domains instead of fake addresses/VAT IDs |

---

## Pre-Flight Anti-Slop Lint Checklist

Run this pass on all generated HTML, CSS, JSX/TSX, and copy before finishing:

- [ ] No banned purple-pink glow gradients or unrequested glassmorphism overlays.
- [ ] No repetitive 3-column identical feature card rows.
- [ ] No decorative eyebrows or non-sequential `01 / 02 / 03` section numbers.
- [ ] No random single-word accent color splits inside headlines.
- [ ] No lorem ipsum, buzzword filler (*"Unlock..."*, *"Elevate..."*, *"Seamless..."*), or fake street numbers/phone numbers/VAT IDs.
- [ ] No captions directly beneath photographs (credits consolidated in one footer row if needed).
- [ ] Zero WebGL on local business / hospitality / clinical / service sites.
- [ ] All 6 UI states exist on every interactive flow, with explicit form labels and visible `:focus-visible` states.
- [ ] Contrast verified in light and dark modes, plus `prefers-reduced-motion` handled cleanly.
