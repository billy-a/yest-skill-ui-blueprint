# Typography Standards & Free Production Systems

- **Last Verified:** `2026-11-30`
- **Evidence Baseline:** Muzli October 2026 headless-Chrome audit of 2,190 gallery-featured websites (cross-referenced with Web Almanac 2025) and Typewolf featured counts.

## Core Principles

1. **Default to one cohesive font family:** 60% of designer-led sites use a single family rather than multi-font pairings. Establish hierarchy through **scale, weight, and tracking** before adding a second typeface.
2. **Maintain strong display-to-body contrast:** On marketing and editorial heroes, aim for roughly a **4:1 ratio** (for example, `64px` desktop hero over `16px` body). On dense dashboards, use a disciplined step scale (`28px–36px` page title over `14px–16px` body) with `tabular-nums` for metrics.
3. **Avoid overly heavy, loosely tracked headlines:** Most modern human-crafted sites set display headlines at weight **`400`–`500`** (or `600` for Inter Display) with **tight negative tracking (`-1.4%` to `-2.5%`)** and compact line-height (`1.0`–`1.08`).
4. **Use monospace as an editorial metadata layer:** Roughly a quarter (23%) of curated sites use a monospace font not just for code blocks, but for dates (`Est. 2026`), navigation labels, status tags, keyboard shortcuts, and prices.
5. **Respect font licensing:** Many gallery-featured sites use paid foundries. Never silently load unlicensed fonts—ask whether the project owns licenses, or default to high-craft free OFL / Google Fonts / system equivalents below.

---

## Free Production Typography Archetypes

| Archetype | Display / Heading | Body | Optional Mono Accent | Best Fit |
| --- | --- | --- | --- | --- |
| **Swiss Neutral** | `Inter` (Display optical size, weight `600`, `-2.5%` tracking, `1.05` line-height) or `Switzer` | `Inter` (`16px`, weight `400`, `1.45–1.5` line-height) | `IBM Plex Mono` | SaaS, product sites, general modern web |
| **Developer / SaaS Precision** | `Geist` (weight `500`, `-2.5%` tracking, `1.0`–`1.05` line-height) | `Geist` (`15–16px`, weight `400`, `1.45–1.5`) | `Geist Mono` | Developer tools, dashboards, technical startups |
| **Editorial Contrast** | `Instrument Serif` (weight `400`, `-2.0%` tracking, `1.0` line-height) | `DM Sans` or `Inter` (`16px`, `1.5` line-height) | `DM Mono` | Creative studios, hospitality, portfolios, lifestyle |
| **Zero-Latency Native** | System UI (`SF Pro`, `Segoe UI`, OS sans) | System UI (`15–16px`, `1.45`) | `ui-monospace` | Speed-critical utilities, internal dashboards, mobile-first tools |

---

## Paid-to-Free Equivalent Mapping

If a user references a site using a commercial typeface and does not hold a license, propose the matching free alternative explicitly:

| Commercial Typeface | Typical Role | Free Production Equivalent |
| --- | --- | --- |
| **PP Neue Montreal** | Creative studios, brand launches, product sites | `Switzer` or `Inter` |
| **ABC Diatype** | Tech branding, agencies, modern UI | `Geist` (+ `Geist Mono`) |
| **Neue Haas Grotesk / Helvetica Now** | Swiss branding, luxury, modernist grids | `Inter` (Display cut) |
| **Suisse Int'l** | Swiss-modernist brand systems, editorial | `Inter` or `Switzer` |
| **PP Editorial New** | High-craft editorial display serif | `Instrument Serif` |

---

## Intentional Pairing Rules (When Using Two Fonts)

When pairing two families, rely on structural contrast rather than recycled blog recipes:

- **Pattern A — Loud Grotesk + Quiet Grotesk** *(~36% of paired curated sites)*: Geometric or expressive display grotesk over a neutral body sans.
- **Pattern B — Display Serif + Neutral Grotesk** *(~35% of paired curated sites)*: High-character serif headlines (`Instrument Serif`) over crisp neutral body (`Inter` or `DM Sans`).

### Defaults to Avoid (Unless Brand-Mandated or Multi-Script Required)
- Unstyled default `Roboto`, `Poppins`, `Montserrat`, or `Open Sans`
- Recycled blog pairings such as `Montserrat + Lora`, `Playfair Display + Source Sans`, `Raleway + Open Sans`, or `Oswald + Roboto`
- Default unstyled `Inter` with loose letter-spacing and generic bold `700` headings
