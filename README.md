# Yest UI Blueprint

Keep your coding agent up to date with human-grade UI/UX craft and modern web standards — research-first, per-app design blueprints (`DESIGN.md` + `tokens.css`) with anti-slop guardrails.

## What It Does

- **Stops AI slop at the root:** Replaces vague prompts ("clean", "modern") with structured 5-question discovery, measurable 1–10 Taste Dials (*Design Variance*, *Motion Intensity*, *Visual Density*), and an explicit Anti-Slop Blacklist.
- **Research-first when no template fits:** Ships with 6 curated app archetypes (SaaS dashboard, marketing landing, e-commerce, editorial/portfolio, mobile utility, local service/place). If an app falls outside those archetypes—or you want recommendations—the agent researches real-world benchmarks first and proposes 2–3 named directions with trade-offs.
- **Generates a durable per-app blueprint:** Outputs a tailored `DESIGN.md` (with `last_verified` date and Browser Support Policy) and `tokens.css` (60-30-10 semantic colors, 4:1 typography scale, adaptive light/dark, `prefers-reduced-motion`).
- **Preserves or adopts existing design systems:** Automatically routes to `adopt` (reviews existing UI without `DESIGN.md` and offers *Codify As-Is*, *Codify & Polish*, or *Redesign*), `extend`, `polish`, or `audit`—never overwrites established branding on targeted edits.
- **Modern Baseline web guardrails:** Steers agents toward native `<dialog>`, Popover API, `<details>`, Container Queries, `:has()`, `AVIF`/`WebP`, and INP-safe motion instead of outdated JS workarounds. Works cleanly alongside [`GoogleChrome/modern-web-guidance`](https://github.com/GoogleChrome/modern-web-guidance).
- **Portable across AI coding agents:** Zero runtime dependencies; follows the open `SKILL.md` Agent Skills standard for Antigravity, Claude Code, Cursor, Codex, Windsurf, OpenCode, and more.

## Install

### Universal CLI (recommended)

```bash
npx skills add billy-a/yest-skill-ui-blueprint
```

### Manual Install by Agent

Clone or download this repository into your agent's skills directory:

| Agent | Workspace Path | Global Path |
| --- | --- | --- |
| **Antigravity (`agy`) / Universal** | `.agents/skills/yest-ui-blueprint/` | `~/.agents/skills/yest-ui-blueprint/` |
| **Claude Code** | `.claude/skills/yest-ui-blueprint/` | `~/.claude/skills/yest-ui-blueprint/` |
| **Cursor** | `.cursor/skills/yest-ui-blueprint/` | `~/.cursor/skills/yest-ui-blueprint/` |
| **Other Agents** | Point your agent to `SKILL.md` | Paste or reference `SKILL.md` |

## Usage

Ask your agent to apply the skill when starting, redesigning, extending, or auditing a web UI:

- **New app (with recommendations):**
  > "Use `yest-ui-blueprint` to design a blueprint and tokens for my new [app type]. Research options first and propose 2–3 directions."
- **Existing app (preserve tokens):**
  > "Use `yest-ui-blueprint` in `extend` mode to add a settings modal while keeping our existing `DESIGN.md` tokens."
- **Frontend audit:**
  > "Use `yest-ui-blueprint` to audit this page for AI-slop clichés, missing UI states, and outdated CSS patterns."

## How the Workflow Runs

1. **Inspect & Route:** Detects existing `DESIGN.md` / tokens and selects `new-app`, `adopt`, `redesign`, `extend`, `polish`, or `audit`.
2. **Match or Research:** Loads the matching file in `references/archetypes/`, or researches live benchmarks when the domain is unlisted.
3. **Ask & Lock:** Runs 5 concise discovery questions (with named recommendations), then generates `DESIGN.md` + `tokens.css`.
4. **Build, Lint & Verify:** Applies 60-30-10 colors, typographic discipline, all 6 UI states, Baseline web standards, Anti-Slop Blacklist checks, multi-viewport checks (`1440px`, `1024px`, `768px`, `390px`), and honest handoff disclosure.

See [`examples.md`](./examples.md) for three complete walkthroughs.

## Files

```text
yest-skill-ui-blueprint/
├── SKILL.md                           # Core workflow, mode routing, and progressive-disclosure pointers
├── README.md                          # Overview, multi-agent install guide, and usage
├── examples.md                        # End-to-end walkthroughs (new app, researched niche, existing repo)
├── LICENSE                            # MIT License
├── references/                        # Loaded on demand to keep context lean
│   ├── archetypes/
│   │   ├── saas-dashboard.md
│   │   ├── marketing-landing.md
│   │   ├── ecommerce-store.md
│   │   ├── editorial-portfolio.md
│   │   ├── mobile-utility.md
│   │   └── local-service-place.md
│   ├── typography.md                  # Data-backed type scales, tracking, and free OFL alternatives
│   ├── color-directions.md            # 60-30-10 architecture and 7 named palette directions
│   ├── component-specs.md             # Layouts, 11 hero types, 6 UI states, motion, and media caps
│   ├── anti-slop-blacklist.md         # Explicit banned AI clichés + pre-flight lint checklist
│   └── modern-web-standards.md        # Baseline HTML/CSS/JS guardrails and fallback policy
└── templates/                         # Reusable starters generated per app
    ├── DESIGN.md.template
    └── tokens.css.template
```

## License

MIT © [Billy](https://github.com/billy-a)
