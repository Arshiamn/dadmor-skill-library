---
name: vibe-ui-suite
description: "Contract-driven design system for AI-built frontends: 8 visual archetypes, OKLCH color tokens, WCAG 2.2 AA gates, component recipes, spring-physics motion rules, and a 5-pillar UI verifier. Use when building or redesigning a dadmor template, site page, or component — and when auditing a UI for AI slop, contrast, overflow, or motion problems. Adapted for Muse from omid-io/vibe-ui-suite (MIT); dadmor brand and owner rules override the suite defaults (see 'Dadmor overrides')."
---

# Vibe UI Suite (adapted for Muse + dadmor)

Source repo (read-only reference, cloned): `~/workspace/tools/vibe-ui-suite/`
CLI: `~/workspace/tools/vibe-ui-suite/vibe_cli.py` — `search`, `inspect`, `verify`, `plan`, `generate`, `inspire`
Data: `~/workspace/tools/vibe-ui-suite/data/` (design genome, archetypes, palettes, typography, Unsplash vault)
Upstream skills: `~/workspace/tools/vibe-ui-suite/skills/` (intent-expander, visual-chemistry-engine, ui-kit, vibe-physics-engine, conversion-copy-engine, ui-verifier)

## Dadmor overrides — these win over everything below

The suite's defaults were written for generic English LTR sites. Dadmor work follows the owner's rules instead:

1. **Brand is dark-first NEON FIELD, not light-first.** Dadmor's canonical identity is dark `#0B0A14`, panel `#14121F`, ink `#F0EFF7`, violet `#8C80FF`, violet-bright `#B7A6FF`, live green `#00E676`, lion eyes Matrix green `#00FF41`. The suite's "Light-First canonical" rule and its "anti-suffocating dark" rule do NOT apply to the dadmor site or its dark templates. Use the suite's light-first guidance only for a light-mode design or when the owner asks for one.
2. **Dadmor templates are FULL Persian RTL.** Root `dir="rtl"`, full spaces, **no ZWNJ anywhere**, prices in تومان, Persian dates (۱۴۰۵), Iranian demo data. The suite's "Fixed-Structure Semantic RTL" (root stays `dir="ltr"`, layout never mirrored, ZWNJ permitted) is REJECTED for dadmor templates — do not apply it. Keep only the portable parts: `<bdi>` isolation for Latin tokens inside Persian text, code/metrics/URLs strictly `dir="ltr"`, font-fallback ordering (English font first, Vazirmatn for Persian glyphs only), and no `letter-spacing` / italic on Persian headings.
3. **No ZWNJ in dadmor work, ever** (owner rule, 2026-11-06). The suite permits ZWNJ; dadmor forbids it.
4. **No gold-highlighted word.** Highlighting one word/sentence in gold is Ghazal's site signature; copying it is forbidden (owner correction 2026-12-08). The suite's "Luxury Glassmorphism" chemistry mentions "subtle gold accents" — never use gold as a text highlighter in dadmor work.
5. **No invented clients, testimonials, stats, or prices.** This matches the suite's own anti-dark-pattern rules (see §6) — keep both.
6. **Em dashes:** the suite bans them in copy (R-02). Dadmor's owner approved em dashes in the Ghazal alt text and approved EN slogan only — use them nowhere else.
7. **The wave stays** on the dadmor site theme change unless the owner explicitly orders otherwise. Suite motion rules never override an owner order.
8. **Template uniqueness is the build gate.** Each dadmor template must differ from the others in UI, button placement, menu, and font (owner rule). Roxana's 4 original templates (diba, liana, mahoor, shokoufeh) are the diversity model. The suite's anti-repetition protocol (§4) is the mechanism — apply it strictly.

## 1. Workflow — design contract first, code second

Never jump from a one-line brief straight into code. Run this pipeline:

1. **Expand the intent** (6 dimensions): domain + persona, living visual direction, real imagery spec, typography + 8pt spatial rhythm, living micro-states + components, RTL/language protocol.
2. **Pick an archetype** (§2) matched to the business — never default to the same one twice in a row across templates.
3. **Write the design contract** as JSON before building: domain, archetype/chemistry, OKLCH palette, typography pair, hero composition, grid density, asset strategy, accessibility contract (WCAG AA, min touch 24px / CTA 44px, focus-visible required, reduced-motion strategy). Schema: `~/workspace/tools/vibe-ui-suite/schemas/design-spec.v1.schema.json`. Ambiguity budget: visual/aesthetic choices are 100% autonomous; product architecture is inferred with stated assumptions; money/auth/legal are never guessed.
4. **Build structurally, not cosmetically.** A redesign must change layout, hierarchy, and spatial rhythm — never just colors or an emoji swap. Never default dogmatically to a bento grid; form follows function (asymmetric flow, single focal hero, timeline, dense table).
5. **Verify with the 5-pillar scorecard** (§5) and screenshot review at 390px / 768px / 1440px before reporting done. Never fabricate a PASS — if a gate wasn't measured, it is NOT_EVALUATED.

## 2. The 8 visual archetypes (pick one per template, vary across templates)

From `data/design_vault/archetypes.json` (note: the data file lists 7; the README's 8th, Monochrome Laser Mint, is a chemistry, not an archetype entry):

| Archetype | Philosophy | Best for |
|---|---|---|
| `dense_telemetry_hud` (Linear Dev HUD) | Obsidian dark, micro-terminal telemetry, monospace metrics, cyan/emerald radiance | Dev tools, infra, observability |
| `swiss_editorial` | Asymmetric typographic hierarchy, calm negative space, serif/sans harmony | Media, architecture, luxury studios |
| `cupertino_glass` | Multi-layer frosted glass, squircle curves, spring physics | Consumer SaaS, health, mobile-first |
| `full_bleed_bento` | Asymmetric 4-tile bento, variable weights, sparklines | AI platforms, creative tools |
| `quiet_luxury` | Warm champagne/stone, tactile serif, clinical precision | Aesthetic healthcare, dental clinics, bespoke commerce |
| `cyber_terminal` | Phosphor green/amber, scanlines, high density | Web3, security, hardware |
| `centered_stage` | Single focal product, large bold type, floating 3D stage | High-conversion landing pages |
| `monochrome_laser_mint` | Ultra-dark graphite, laser mint `#00f5a0` / cyan telemetry, editorial serif | Trading, Web3, dev security |

The 6 visual chemistries (finer-grained than archetypes): Minimalist SaaS, Luxury Glassmorphism 2.0, Neobrutalism, Swiss Editorial, Stripe Crisp Light, Apple Cupertino Fluid — plus Cinematic Motion & Depth and Monochrome Graphite & Laser Mint. Each chemistry has a canonical OKLCH canvas token; see `~/workspace/tools/vibe-ui-suite/data/palettes.json` and `data/styles.json`.

## 3. OKLCH color tokens + typography

- Work in OKLCH, not hex, for perceptual uniformity: `oklch(L C H)`. Canonical light canvas `oklch(0.99 0.002 260)`, surface `oklch(0.97 0.005 260)`, dark slate text `#0f172a`.
- Contrast math: relative luminance `L = 0.2126R' + 0.7152G' + 0.0722B'`; WCAG AA requires ≥ 4.5:1 for body text, ≥ 3:1 for headings/large text. AAA is ≥ 7:1.
- Typography: display + body + mono triple. Never put a Latin display/serif font (Playfair, Cormorant, Instrument Serif) on a Persian heading — it has no Persian glyphs and the browser falls back to an ugly system font. Persian headings: Vazirmatn (or the template's own Persian display face), weight 800, `letter-spacing: 0`, `font-style: normal`, `line-height: 1.35`.
- Font fallback ordering (unified CSS): English font FIRST in the stack, Vazirmatn after it — the browser uses the English font for Latin glyphs and falls back to Vazirmatn only for Persian glyphs.

## 4. Anti-repetition protocol (the anti-slop mechanism)

To stop every template collapsing into the same dark-glass clone, vary **at least 3 structural dimensions** per template:

1. Archetype (see §2 — never repeat the previous template's).
2. Hero composition: split-screen, centered minimal, asymmetric editorial, HUD/dashboard-driven.
3. Card/grid density: high-density telemetry HUD, generous Swiss whitespace, modular bento.
4. Lighting/surface: matte flat with crisp 1px borders, neobrutalist hard shadows, frosted glass.
5. Typography pairing and CTA style.

Also: the Lightswind kinetic standard — real photography (never grey placeholder boxes), scroll stagger reveals, marquee rails, spotlight dot-matrix, lazy blur-up images. Every template gets one signature interaction tied to its business.

## 5. Component recipes (ui-kit)

Full recipes live in `~/workspace/tools/vibe-ui-suite/skills/ui-kit/references/`:

- **Living micro-interactions:** `living_micro_interactions.md` — shimmer-button, cyber-loader, holographic-card, tactile-switch, glow-input.
- **AI primitives:** `ai_native_full_catalog.md` — thinking state, streaming text, approval card, tool chips, task rows, prompt bar, sparklines (20).
- **Shadcn:** `shadcn_full_catalog.md` — 50+ primitives (forms, dialogs, command palette, toast, table).
- **Bento/cards:** `bento_grids_and_cards.md` — asymmetric bento, glassmorphism inset-specular cards, metric HUD tiles.
- **Modern vibe:** `modern_vibe_components.md` — aurora background, spotlight hero, neon border-beam cards, 3D tilt, infinite marquee, floating dock.
- **Data/flow:** `data_and_flow.md` — workflow nodes, conditional splitters, sparkline meters.
- **Physics/transitions:** `physics_transitions_catalog.md` — zero-dependency CSS motion (grid `0fr→1fr` accordions, spring beziers, number flips).
- **Tokens/themes:** `tokens_and_theme_engine.md` — theme variables, logical CSS (`ms-*`, `me-*`, `start-*`) for LTR/RTL.
- **Photography:** `curated_unsplash_vault.md` — 24 canonical domains, verified Unsplash CDN URLs (`w=1200` heroes, `w=600&h=400` cards).

Rules: semantic HTML only (`<button>`, never `<div onclick>`); zero raw emojis — inline SVG with `currentColor`; keyboard operable with visible `:focus-visible` rings; `aria-expanded`/`aria-controls` on disclosures; `min-height: 100dvh` (not `100vh`); form controls ≥ 16px on mobile (iOS zoom guard); `-webkit-tap-highlight-color: transparent`; hover rules gated in `@media (hover: hover) and (pointer: fine)`.

## 6. Motion & physics rules

- Springs, not linear/ease-in curves. Default UI element: critically damped, `damping: 1.0`, response `0.3–0.4s`. Flick/drawer: slightly under-damped `0.82`, `0.35s`. On interrupt/reverse: keep velocity, retarget — never restart from zero.
- Enter: `200–300ms`, `cubic-bezier(0.16, 1, 0.3, 1)`, start from `scale(0.95)` + `opacity: 0`. **Never start from `scale(0)`.**
- Exit: `120–180ms` (30–50% faster than enter). Press: deliberate; release: instant `100–150ms`. Keyboard shortcuts (⌘K, Escape): zero delay, ≤ 80ms.
- Stagger: `30–60ms` between items, total cycle capped at `300ms`. Never block clicks during stagger.
- GPU only: animate `transform`/`opacity` via WAAPI or compositor-friendly transitions. Never `transition: all`. Never animate `width`/`height` on the main thread. Backdrop blur layers: ≤ 5 active (≤ 2 on mobile). `requestAnimationFrame` for continuous elements.
- `prefers-reduced-motion: reduce` → decorative loops/parallax off; functional transitions become instant or ≤ 150ms opacity fades. `prefers-reduced-transparency: reduce` → glass becomes opaque.

## 7. Conversion copy rules (anti-dark-pattern — hard gates)

- Zero fake testimonials, avatars, company names, or reviews. If no verified case study exists, omit the section or use an honest `[CUSTOMER_QUOTE]` placeholder.
- Zero fake scarcity/urgency (no resetting countdowns, no false stock counters).
- Zero unsubstantiated ROI/metrics ("300% guaranteed", "10K+ users") without evidence — omit or label `[REAL METRICS]`.
- Every FAQ must answer a real product-specific concern; generic template FAQs are prohibited.
- Hero headline formula: dream outcome + without main fear/friction + unique mechanism/timeframe. Objection-inversion microcopy goes directly under the primary CTA.

## 8. The 5-pillar verifier (audit before calling anything done)

Run `python3 ~/workspace/tools/vibe-ui-suite/vibe_cli.py inspect <file>` (static) and `verify <file>` (gates) for a scorecard. Pillars:

1. **Living visual + screenshots** — 390/768/1440px screenshots actually viewed; whitespace, hierarchy, real photography (0 grey boxes); novelty budget: ≥ 2 of 6 structural dimensions differ from the previous output.
2. **Responsive** — 0px horizontal overflow at 375/390px; touch targets ≥ 24px (CTA 44px); bento collapses to 1–2 columns; desktop max-width container.
3. **Accessibility (WCAG 2.2 AA)** — 0 `<div onclick>`; all clickables functional (0 dead buttons); navbar links point to real DOM IDs; focus-visible rings; contrast ≥ 4.5:1; reduced-motion handled; modals close on Escape.
4. **Performance** — explicit width/height or aspect-ratio on all media (0 CLS); hero image is a native `<img>`, never lazy, `fetchpriority="high"`; zero render-blocking scripts in `<head>`; ≤ 5 blur layers; 0 raw emojis; rAF-driven continuous elements.
5. **RTL/BiDi (dadmor: full Persian RTL)** — root `dir="rtl"`; no ZWNJ; `<bdi>` around Latin tokens in Persian text; code/metrics/URLs strictly LTR; Persian headings per §3.

Status: PASS only if every critical check passed. FAIL blocks delivery until fixed. Anything unmeasured is NOT_EVALUATED, never PASS.

## 9. CLI reference (safe commands only)

```bash
python3 ~/workspace/tools/vibe-ui-suite/vibe_cli.py search "<prompt>"   # offline <10ms domain/style/token lookup
python3 ~/workspace/tools/vibe-ui-suite/vibe_cli.py inspect <file>      # static scorecard (read-only)
python3 ~/workspace/tools/vibe-ui-suite/vibe_cli.py verify <file>       # gate checks incl. em-dash scan
python3 ~/workspace/tools/vibe-ui-suite/vibe_cli.py plan "<prompt>"     # design contract JSON
python3 ~/workspace/tools/vibe-ui-suite/vibe_cli.py inspire "<query>"   # Galaxy micro-interactions — CLONES the uiverse galaxy repo on first use; needs approval first
python3 ~/workspace/tools/vibe-ui-suite/vibe_cli.py generate "<prompt>" -o out.html  # full pipeline; writes files; only with explicit approval
```

## 10. What was deliberately left out (harness-specific, not installed)

- The 5-phase multi-agent swarm orchestration (`vibe-ui-agent` + concept-architect, trend-hunter, art-director, master-builder, visual-auditor, tech-auditor) — Muse runs its own subagents; the swarm's substance (the 5 gates, the contract, the verifier) is in §§1–8 above.
- Claude Code / Cursor / Windsurf / Copilot / Antigravity adapters, the VS Code extension, the npm package (`packages/vibe-ui-suite`), and the MCP server — harness-specific, not used by Muse.
- `scripts/stealth_crawler.py` — Patchright-based "bot-undetected" web inspection that can pip-install a browser; excluded on purpose, do not use.
- `scripts/cache_assets.py` — downloads Unsplash images; use only the already-verified vault URLs, not bulk downloads.

## 11. Security notes (reviewed 2026-12-08)

- No credential reads anywhere (`KEY`/`TOKEN`/`SECRET`/`PASSWORD` env vars: zero hits). No telemetry.
- `vibe_cli.py` makes no network calls. Trend hunter uses cached local metadata only — verified in `vibe_core/trend_hunter.py` (no live GitHub/Dribbble/Mobbin/Figma/Awwwards scraping, despite an older AGENTS.md line suggesting otherwise).
- `vibe_core/galaxy_engine.py` git-clones `uiverse-io/galaxy` on first `inspire` use if the dataset is absent — that is the only network action in the core, and it needs approval first.
- `vibe_core/runtime_compiler.py` uses `shell=True` around a fixed `npx esbuild` command with TSX passed via stdin (not interpolated) — low severity; do not run it on untrusted input.
- `scripts/stealth_crawler.py` excluded (see §10).
- Honest gaps: the suite's own `showcase.html` FAILS its own `inspect` scorecard (21 blur layers, 3 `<div onclick>`, no `:focus-visible`) — treat the suite's demo as aspirational, not as a passing example. The data file lists 7 archetypes while the README claims 8.

## References

- Persian docs (copied): `references/README.fa.md`, `references/PROMPTS.fa.md`
- Upstream: `~/workspace/tools/vibe-ui-suite/README.md`, `ARCHITECTURE.md`, `RTL.md`, `skills/`, `data/design_vault/archetypes.json`
