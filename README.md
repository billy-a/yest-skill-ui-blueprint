# Yest UI Blueprint

Keep your coding agent up to date with practical UI/UX craft and modern web standards. This skill creates a tailored `DESIGN.md` and `tokens.css` for each app before writing UI code, with research-first direction and anti-slop guardrails.

## What It Does

- Stops generic AI defaults before coding starts. Instead of guessing from vague words like "clean" or "modern", the agent asks 5 plain-language questions, sets simple layout/motion/density targets, and follows an explicit Anti-Slop Blacklist.
- Researches first when no built-in template fits. Includes 6 starter archetypes (SaaS dashboard, marketing landing page, e-commerce store, editorial/portfolio, mobile utility, and local service/place). For unlisted niches or open requests, the agent researches real product benchmarks first and suggests 2–3 clear options with trade-offs.
- Creates a reusable design blueprint per app. Outputs `DESIGN.md` (with a `Last Verified` date and browser support policy) plus `tokens.css` (60-30-10 color tokens, type scale, and `prefers-reduced-motion`).
- Respects existing apps. Automatically switches to `adopt` (reviews an existing app without `DESIGN.md` and lets you pick *Codify As-Is*, *Codify & Polish*, or *Redesign*), `extend`, `polish`, or `audit` so targeted edits never break existing branding.
- Uses modern Baseline web features. Prefers native `<dialog>`, Popover API, `<details>`, Container Queries, `:has()`, `AVIF`/`WebP`, and fast transitions over heavy JS workarounds.
- Pairs well with companion skills. Works cleanly alongside [`GoogleChrome/modern-web-guidance`](https://github.com/GoogleChrome/modern-web-guidance) for deep browser APIs and [`billy-a/yest-skill-humanizer`](https://github.com/billy-a/yest-skill-humanizer) for natural UI copy in English or Bahasa Indonesia.
- Works across coding agents with zero runtime dependencies (Antigravity, Claude Code, Cursor, Codex, Windsurf, OpenCode, and any tool supporting `SKILL.md`).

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

Use plain prompts when starting, redesigning, extending, or auditing a web UI:

- New app with suggestions:
  > "Build a design blueprint for my new [app type]. Suggest 2–3 directions first."
- Existing app without `DESIGN.md`:
  > "Review this app's UI and help me set up a design blueprint."
- Existing app with `DESIGN.md`:
  > "Add a settings modal while keeping our existing design tokens."
- Read-only UI audit:
  > "Audit this page for generic AI clichés, missing states, and outdated CSS."

## How the Workflow Runs

1. Inspect and route. Checks for an existing `DESIGN.md` or tokens and picks `new-app`, `adopt`, `redesign`, `extend`, `polish`, or `audit`.
2. Match or research. Loads the matching file in `references/archetypes/`, or researches real benchmarks when the app falls outside built-in templates.
3. Ask in plain words, preview one screen, and calibrate Taste Dials. Runs 5 short discovery questions, writes initial `DESIGN.md` and `tokens.css`, shows one primary screen preview, and lets you fine-tune 6 detailed 1–10 Taste Dials (layout asymmetry, density, motion, border crispness, corner geometry, and typographic personality) before rolling out across the whole app.
4. Build, lint, and verify. Applies 60-30-10 color balance, clean typography, all 6 UI states, Baseline web standards, Anti-Slop Blacklist checks, multi-viewport checks (`1440px`, `1024px`, `768px`, `390px`), and an honest handoff summary.

See [`examples.md`](./examples.md) for three complete walkthroughs.

## Files

```text
yest-skill-ui-blueprint/
├── SKILL.md                           # Core workflow, mode routing, and reference pointers
├── README.md                          # Overview, install guide, and usage
├── examples.md                        # Walkthroughs (new app, researched niche, existing repo)
├── LICENSE                            # MIT License
├── references/                        # Loaded on demand to keep context small
│   ├── archetypes/
│   │   ├── saas-dashboard.md
│   │   ├── marketing-landing.md
│   │   ├── ecommerce-store.md
│   │   ├── editorial-portfolio.md
│   │   ├── mobile-utility.md
│   │   └── local-service-place.md
│   ├── typography.md                  # Data-backed type scales, tracking, and free alternatives
│   ├── color-directions.md            # 60-30-10 color structure and 7 named palettes
│   ├── taste-dials.md                 # 6 detailed 1–10 post-preview calibration dials and CSS mappings
│   ├── component-specs.md             # Layouts, 11 hero types, 6 UI states, motion, and media rules
│   ├── anti-slop-blacklist.md         # Banned AI clichés, plain copy rules, and lint checklist
│   └── modern-web-standards.md        # Baseline HTML/CSS/JS guardrails and fallback policy
└── templates/                         # Starter files generated per app
    ├── DESIGN.md.template
    └── tokens.css.template
```

## More Yest Skills

- [yest-skill-adapter](https://github.com/billy-a/yest-skill-adapter): Audits third-party Agent Skills for security and license compliance, then distills and compiles them into lean, cross-harness project skills.
- [yest-skill-humanizer](https://github.com/billy-a/yest-skill-humanizer): 7-rule bilingual (Bahasa Indonesia + English) prose and social-copy humanizer that preserves every fact verbatim.

## License

MIT © [Billy](https://github.com/billy-a)
