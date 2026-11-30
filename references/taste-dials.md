# Detailed Taste Dials Calibration Guide (1–10)

- **Last Verified:** `2026-11-30`
- **When to Load:** Load after showing the first visual preview (Step 4) when the user wants to fine-tune the look and feel before rolling the blueprint out across the full app.

## Why Calibrate After Preview

Asking for six numeric sliders before anything is visible feels abstract to most users. Showing one real preview screen first—built with sensible archetype defaults—lets the user react to what they actually see (*"a bit too tight"*, *"corners feel too round"*, *"make the borders crisper"*) and dial each axis with precision.

---

## The 6 Detailed Taste Dials

Present plain-language summaries to the user and translate their chosen `1–10` scores into exact layout and CSS token decisions in `DESIGN.md` and `tokens.css`:

### 1. Layout Symmetry vs. Asymmetry
| Range | Plain-Language Feel | Concrete Layout & CSS Mapping |
| --- | --- | --- |
| **1–3** | Calm, predictable, centered or balanced grid | Uniform column spans, aligned section axes, centered or standard 2-column split, zero overlapping elements |
| **4–6** | Structured with clear focal rhythm | Asymmetric `1.4fr / 1fr` or structured Bento panels, one featured hero/KPI card, disciplined outer margins |
| **7–10** | Bold editorial composition | Offset columns, oversized display headers paired with compact utility rails, varied card proportions (still balanced margins and zero horizontal scroll) |

### 2. Spacing & Data Density
| Range | Plain-Language Feel | Concrete Layout & CSS Mapping |
| --- | --- | --- |
| **1–3** | Airy editorial breathing room | Generous section padding (`48px–80px`), card padding (`24px–32px`), comfortable `60–72ch` reading width, fewer items per viewport |
| **4–6** | Balanced everyday web app | Section gaps (`24px–40px`), card padding (`16px–22px`), `14px–16px` body copy, clear breathing room between controls |
| **7–10** | Compact high-data workspace | Tight grid gaps (`10px–14px`), card padding (`10px–14px`), `13px–15px` dense tables with `tabular-nums`, maximum scannable signal per desktop screen (`>= 44px` mobile tap targets still preserved) |

### 3. Motion & Tactile Feel
| Range | Plain-Language Feel | Concrete Layout & CSS Mapping |
| --- | --- | --- |
| **1–3** | Quiet and instant | Crisp `<150ms` hover/focus color and border feedback only; zero entrance or scroll animations |
| **4–6** | Responsive and tactile | Subtle `150ms–200ms` transitions, `2px` card hover lift, `1.02` contained photo zoom, progressive `@starting-style` `<dialog>`/`popover` reveals |
| **7–10** | Expressive choreography | One-shot hero entrance (`data-enter`), View Transitions, or `@supports`-gated scroll-driven animations with static fallbacks and strict `prefers-reduced-motion: reduce` disable |

### 4. Border & Contrast Crispness
| Range | Plain-Language Feel | Concrete Layout & CSS Mapping |
| --- | --- | --- |
| **1–3** | Soft tonal separation | Subtle canvas-to-surface lightness steps, low-contrast hairlines (`8%–12%` ink mix), gentle diffused shadow, calm paper feel |
| **4–6** | Crisp structural framing | Clear `1px` borders on cards and inputs, clean table dividers, light functional elevation on overlays only |
| **7–10** | Sharp high-contrast editorial / Swiss grid | Distinct `1px–1.5px` structural rules, strong figure-ground contrast, minimal or zero drop shadows, flat ink-on-paper clarity |

### 5. Corner & Surface Geometry
| Range | Plain-Language Feel | Concrete Layout & CSS Mapping |
| --- | --- | --- |
| **1–3** | Sharp architectural precision | `--radius-sm: 2px–4px`, `--radius-md: 4px–6px`, rectangular buttons and tags |
| **4–6** | Refined modern utility | `--radius-sm: 6px–8px`, `--radius-md: 10px–12px`, balanced rounded buttons and status pills |
| **7–10** | Friendly tactile softness | `--radius-sm: 10px–12px`, `--radius-md: 16px–20px`, generous pill controls and soft card frames |

### 6. Typographic Personality
| Range | Plain-Language Feel | Concrete Layout & CSS Mapping |
| --- | --- | --- |
| **1–3** | Quiet utilitarian clarity | Single neutral sans or OS native UI font, restrained `1.5:1–2:1` heading scale, clean `tabular-nums` |
| **4–6** | Technical precision with editorial accents | Single grotesk (`Geist`, `Inter Display/Text`, `Switzer`) with tight `-2%` headline tracking plus monospace metadata layer (`dates`, `prices`, `tags`) |
| **7–10** | Expressive editorial voice | High-contrast display serif (`Instrument Serif`) or bold display grotesk at `~4:1` hero-to-body ratio (`64px / 16px`) with weight `400–500` and tight negative tracking |

---

## Optional Live Preview Calibrator Pattern

When presenting a standalone HTML or local dev preview before full rollout, you may optionally include a small, removable **Taste Dials preview drawer** that binds directly to CSS custom properties on `:root` (`--space-scale`, `--radius-md`, `--border-alpha`, `--duration-base`, `--font-display`) and displays a plain-language interpretation of the active numbers.

Once the user approves their calibrated values:
1. Write the locked `1–10` values and resulting tokens into `DESIGN.md` and `tokens.css`.
2. Remove the temporary preview calibrator UI before rolling out across all remaining screens.
