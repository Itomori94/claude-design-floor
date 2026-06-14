<div align="center">
  <h1>🏛️ Claude Design Floor</h1>
  <p>
    <img src="https://img.shields.io/badge/version-2.2.0-blue.svg" alt="Version 2.2.0" />
    <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="MIT License" />
    <img src="https://img.shields.io/badge/Claude_Code-Skill-8b5cf6.svg" alt="Claude Code Skill" />
  </p>
</div>

> A **quality floor** for front-end design artifacts, packaged as a standalone
> Claude Code skill. It is *not* a style — it layers on top of whatever design
> system or direction is chosen and guarantees the output is intentional and
> premium, never generic AI slop.

Use it when generating **or critiquing** landing pages, portfolios, dashboards,
app prototypes, design systems, slide decks, or developer handoff bundles. Every
run ends with a `handoff/` bundle — the spec that lives alongside the prototype
and guides the next person (or agent) who opens the codebase.

---

## 📖 Contents

- [Why this exists](#why-this-exists)
- [How a run flows](#how-a-run-flows)
- [The two hard gates](#the-two-hard-gates)
- [The 8 Floor requirements](#the-8-floor-requirements)
- [Anti-slop and layout bans](#anti-slop-and-layout-bans)
- [Direction library (11 styles)](#direction-library-11-styles)
- [Blueprint library (file structures)](#blueprint-library-file-structures)
- [The handoff bundle](#the-handoff-bundle-gate-2-output)
- [Worked example — B2B sales cockpit](#worked-example--salespilot)
- [Install](#install-claude-code)
- [Skill layout](#layout-of-this-skill)
- [Verification](#verification-honest)
- [Versioning and license](#versioning-and-license)

---

## 🎯 Why this exists

Most AI-generated UIs share the same fingerprint: Inter everywhere, a purple-to-blue hero gradient, pill-shaped status chips, a left nav rail, three KPI cards, a table, a CTA box. The pattern is immediately recognizable and immediately forgettable.

Claude Design Floor is a set of rules that prevent that. It doesn't prescribe a specific look — it bans the generic one. Think of it as a **minimum bar for ambition**: every artifact that passes the Floor is intentional, compositionally considered, and free of the most common AI-template tells.

The Floor works at two levels:

1. **Structural** — two hard gates that enforce the right process (ask first, ship a handoff always).
2. **Visual** — 8 requirements + a self-check catalog (14 P0 · 17 P1 · 2 P2 items) that run before any file is saved.

---

## 🔄 How a run flows

```mermaid
flowchart TD
    A[New design brief] --> G1{GATE 1 — ask before building}
    G1 -->|clarifying questions, no code yet| B[Echo answers · lock visual thesis · pick direction]
    B --> C[Pick a blueprint / file structure]
    C --> D[Build to the 8 Floor requirements]
    D --> E[Avoid anti-slop tells + layout bans]
    E --> F[Self-check · 14 P0 · 17 P1 · 2 P2]
    F -->|P0 remaining| D
    F -->|clean| G2{GATE 2 — always ship a handoff}
    G2 --> H[handoff/ bundle · spec + README + intent]
    H --> Z([Done])
```

The two diamonds are non-negotiable. Models tend to jump straight from brief to
HTML and call it done — the gates exist precisely to stop that.

---

## ⛩️ The two hard gates

| Gate | Rule | Failure it prevents |
|------|------|---------------------|
| **GATE 1 — ask first** | First reply to a brief is clarifying questions (output type, platform, tone, brand/direction, variants). No HTML/CSS on turn 1. Zero questions = violation. | Building the wrong thing; skipping design-method choices. |
| **GATE 2 — always handoff** | The deliverable is the prototype **plus** a self-contained `handoff/` directory. HTML alone is not "done". | Shipping files with no intent/spec for the next agent. |

### What GATE 1 asks

Typical clarifying questions the agent must resolve before writing a line of code:

- **Output type** — single screen, multi-screen app, long-scroll landing, design system, slide deck?
- **Platform** — desktop-first, mobile-first, responsive?
- **Tone** — editorial, utilitarian, playful, premium?
- **Brand / direction** — existing design system or pick from the 11 built-in directions?
- **Variants** — one canonical build or 2–3 genuinely different systems on one canvas?
- **Locale** — language, diacritics, reading direction?

Only after these are answered does the agent lock a visual thesis, pick a direction, choose a blueprint, and build.

---

## 📐 The 8 Floor requirements

The Floor layers ambition + composition on top of any direction.
**P0** = must-fix before saving · **P1** = should-fix · **P2** = advisory.

| # | Requirement | Severity | Quick fix |
|---|-------------|----------|-----------|
| 1 | Load every custom font you declare | P0 | Add the Google Fonts `<link>` / `@font-face` for any `--font-*` you set. Declaring without loading is silent slop — the browser falls back to Georgia. |
| 2 | Ambitious hero display (non-dashboard h1 ≥ ~96px) | P1 | `clamp(2.5rem, 8vw, 9.75rem)` with tight tracking (−0.02em to −0.045em). Dashboards are exempt — density is their language. |
| 3 | At least one editorial gesture | P1 | Pick **one**: asymmetric grid, ruled hairline divider, SVG ornament at 8% opacity, bento named-area layout, or a breathing section with `padding-block: 120px+`. One bold move, not five competing flourishes. |
| 4 | No template UI atoms | P0 | No pill chips (`border-radius: 9999px` tinted fill). No single-side accent stripes. No hero→3-up→3-up→CTA skeleton. Use bracket notation `[SAFE]`, leading marks `● Safe`, or inline mono meta instead. |
| 5 | No two-stop "trust" gradients | P0 | Banned: pink→purple, blue→cyan, any two-stop tinted-accent fade. Use flat surfaces + type hierarchy. |
| 6 | At least one asymmetric grid | P1 | `grid-template-columns: 1fr 1.5fr` or a named-area bento with mixed spans. All-uniform `repeat(N, 1fr)` everywhere is the AI tile-pattern. |
| 7 | No broken external images | P1 | Use `.ph-img` placeholder divs with diagonal-stripe CSS pattern + mono label. Never hotlink retail, book-cover, or stock photo URLs — they 404. |
| 8 | Real, locale-correct content | P0 | Real names, real project descriptions, correct diacritics (ś ł ą ż ć ń ó ę ź for Polish). No "Project One", no Lorem ipsum, no generic AI corp-speak. |

### The self-check (before saving any file)

```
[ ] 1. <link rel="stylesheet" href="…fonts.googleapis.com…"> present in <head>?
[ ] 2. h1 font-size clamps to ≥ 96px on desktop (non-dashboard)?
[ ] 3. ≥ 1 editorial gesture present — which one?
[ ] 4. Zero pill chips? Zero single-side accent stripes? Not a topnav+hero+grid+grid+CTA skeleton?
[ ] 5. Zero two-stop tinted-accent gradients?
[ ] 6. ≥ 1 asymmetric grid present?
[ ] 7. Zero <img src="https://amazon|goodreads|…"> hotlinks?
[ ] 8. Real locale-correct content, no Lorem / "Project One" / generic AI prose?
```

The full 33-item catalog lives in `references/self-check.md`.

---

## 🚫 Anti-slop and layout bans

These hold even if no reference file is opened:

- **No persistent left sidebar / nav rail** as the default dashboard shell.
- **No active nav item** with a left/right/inset accent rail.
- **No first viewport** that reads as *sidebar + KPI cards + queue/list/table*.
- **No single-side colored accent border** as decoration (any side).
- **No pill-shaped tinted status chips** — use `[SAFE]`, `● Safe`, or inline mono meta.
- **No emoji as UI icons** — inline monoline SVG only.
- **No default-indigo** (`#6366f1` and variants) accents.
- **No two-stop tinted gradients** of any kind.
- **No `Inter` / `Roboto` / `Arial` / `system-ui`** as the PRIMARY `--font-display` — pair a serif display with a sans body. Tech-utility direction is the only exception.

### Dashboard / tool compositions (instead of the admin shell)

When building any operator tool, data dashboard, or app cockpit, choose one of:

| Composition | Best for |
|-------------|----------|
| **Mission-control** | Multi-domain monitoring — 2–3 equal-weight panes side by side |
| **Focused-entity** | Deep-dive on one record — entity header, tabbed detail below |
| **Compact-HUD** | Live call / realtime tool — thin top strip, dominant canvas, bottom input |
| **Command-palette-first** | Power-user tools — search-first, results inline |
| **Split-canvas** | Side-by-side compare — asymmetric 2fr/1fr with a visible seam |

---

## 🎨 Direction library (11 styles)

Each direction is a complete palette + type + posture system bound to `:root`. The agent picks one after GATE 1, or the user specifies it explicitly.

| Direction | Palette mood | Display font | Best for |
|-----------|-------------|--------------|----------|
| `editorial-monocle` | Paper, restrained red | Iowan Old Style / Charter | Publishing, FT-style editorial |
| `modern-minimal` | Near-white, cobalt | System (SF Pro / system-ui) | Software-native UI, quiet precision |
| `human-approachable` | Neutral bg, teal | Söhne / Avenir Next | Consumer tools, AI assistants, wellness |
| `tech-utility` | Off-white, signal green | System sans + JetBrains Mono | Operator dashboards, dev tools, infra |
| `brutalist-experimental` | Paper + hot red | Times New Roman at 80–200px | Art, indie, agency, manifesto pages |
| `editorial-warm` | Warm parchment, terracotta | Iowan Old Style / Charter | AI assistants, premium consumer apps, culture |
| `playful-bento` | Near-black, electric green | Geist / Inter | Feature pages, startup landing, portfolio |
| `glassmorphic-product` | Deep dark, electric indigo-blue | SF Pro Display | Premium dark-mode SaaS, productivity, AI apps |
| `swiss-international` | Pure white, Swiss red | Helvetica Neue / Arial | Annual reports, corporate identity, documentation |
| `dashboard-dense` | Deep navy / black, neon HUD accents | Mono-friendly sans | Trading terminals, security ops, financial dashboards |
| `portfolio-editorial-dark` ✦ | Bottle green, burnished gold | Fraunces + Inter + JetBrains Mono | Personal portfolios, creative CVs, yearly retrospectives |

✦ `portfolio-editorial-dark` is the only direction whose posture already encodes all 8 Floor requirements by default.

### Specifying a direction

Name it explicitly in your prompt, or let GATE 1 surface the picker:

```
"Use the claude-design-floor skill. Direction: glassmorphic-product. Build a B2B sales cockpit."
```

---

## 🏗️ Blueprint library (file structures)

| Blueprint | For | Typical output |
|-----------|-----|----------------|
| **A** | Single-file mockup / one screen or landing | One `index.html` with embedded CSS + JS |
| **B** | Flat multi-screen app prototype (views + state) | One HTML file, screen switching via JS state |
| **B-alt** | `src/` portfolio / editorial long-scroll | `src/` directory with separate CSS and asset files |
| **C** | Editorial handoff spec — companion to every project | `handoff/` directory (see below) |
| **D** | Multi-variant canvas (2–3 genuinely different systems) | Single file with side-by-side variant sections |
| **E** | Design-system / token package | CSS custom properties file + component inventory |

Blueprint C is always generated alongside A, B, B-alt, or D — it is GATE 2's mandatory output.

---

## 📦 The handoff bundle (GATE 2 output)

Every project ships a `handoff/` directory alongside the prototype:

```
handoff/
├── index.html      # long-scroll editorial design spec, sections 00–09
├── handoff.css     # document styles for the spec
├── README.md       # coding-agent-facing intro (base: templates/handoff-readme.md)
└── chats/
    └── chat1.md    # the conversation / intent transcript, if available
```

### Spec sections

| Section | Content |
|---------|---------|
| `00 Cover` | Project name, date, version, one-line thesis |
| `01 Diagnoza` | What problem this solves, who uses it, key constraints |
| `02 Kierunek` | Chosen direction, rationale, palette + type tokens |
| `03 System wizualny` | Full design token table (colors, spacing, typography) |
| `04 Dekoracje` | Editorial gestures used, SVG ornaments, grid logic |
| `05 Komponenty` | Key UI component inventory with usage rules |
| `06 Ekrany` | Per-screen description + intent |
| `07 Mapa assetów` | Fonts, icons, images, placeholder strategy |
| `08 Zalecenia dev` | Implementation notes for the developer / next agent |
| `09 Czego nie robić` | Explicit anti-patterns for this project |

Titles localize to the user's language.

---

## 💡 Worked example — B2B sales cockpit

Brief: *"a B2B sales-call cockpit for salespeople."*

**GATE 1 resolved:**
- Multi-screen app (Blueprint B) · Desktop-first · Dark mode
- Direction: `tech-utility` · Composition: Compact-HUD
- Polish locale, real B2B copy

**Floor-compliant build:**

- **Compact-HUD layout** — 60px top strip (client name, call timer, deal value, phase tracker) / dominant response canvas / thin bottom input bar. No left sidebar, no KPI-card admin shell.
- **Response text dominates** — 28px Inter Light, large readable answer ready to read aloud or copy in one click. Occupies ~70% of the screen — exactly what a salesperson needs during a live call.
- **Status as inline text, not pills** — call phase shown as plain text (`Otwarcie › Obiekcja › Negocjacja › Zamknięcie`), no `border-radius: 9999px` chips.
- **Hairline borders, not accent stripes** — `1px solid var(--border)` around cards, no colored left-border decoration.
- **Asymmetric main grid** — `grid-template-columns: 1fr 320px` separates the response canvas from the Whisper feed + client facts panel.
- **Real Polish content** — Jan Kowalski · TechBuild S.A. · actual objection text · actual tactical advice.
- **GATE 2** — complete `handoff/` bundle shipped alongside the prototype.

---

## ✨ Slop → fix (side-by-side)

The rules above are easier to internalize as concrete before/after pairs.

---

### 1. Font declared, not loaded

```html
<!-- ✗ SLOP — declared in CSS, never loaded; browser falls back to Georgia -->
<style>
  :root { --font-display: 'Fraunces', Georgia, serif; }
</style>

<!-- ✓ FIX — preconnect + stylesheet in <head> before any CSS -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,300..700;1,9..144,300..700&display=swap" rel="stylesheet">
```

---

### 2. Pill-shaped status chip

```html
<!-- ✗ SLOP — the universal SaaS status badge -->
<span style="background:#dcfce7; color:#166534; border-radius:9999px; padding:2px 10px; font-size:12px;">Active</span>

<!-- ✓ FIX — inline mono meta, no chrome -->
<span style="font-family:monospace; color:#16a34a; font-size:12px;">● active</span>

<!-- ✓ FIX — bracket notation -->
<span style="font-family:monospace; font-size:11px; letter-spacing:0.08em;">[ACTIVE]</span>
```

---

### 3. Two-stop trust gradient

```css
/* ✗ SLOP — the SaaS hero cliché, any two tinted accent stops */
.hero { background: linear-gradient(135deg, #3b82f6, #8b5cf6); }
.cta  { background: linear-gradient(90deg, #ec4899, #8b5cf6); }

/* ✓ FIX — flat surface + type hierarchy carries the weight */
.hero { background: #0f0f14; }
.cta  { background: #1a1a24; border: 1px solid rgba(255,255,255,0.08); }
```

---

### 4. Uniform grid (AI tile pattern)

```css
/* ✗ SLOP — every section is repeat(3, 1fr); looks machine-generated */
.features { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
.pricing  { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
.team     { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }

/* ✓ FIX — at least one asymmetric grid; different rhythm per section */
.features { display: grid; grid-template-columns: 2fr 1fr; gap: 32px; }
.about    { display: grid; grid-template-columns: 1fr 1.5fr; gap: 48px; }
```

---

### 5. Single-side accent border

```css
/* ✗ SLOP — the "active card" tell; looks like a component kit default */
.card-active {
  border-left: 3px solid #6366f1;
  border-radius: 8px;
}

/* ✓ FIX — full hairline border, or no border; differentiate with bg instead */
.card-active {
  border: 1px solid rgba(255,255,255,0.14);
  background: rgba(255,255,255,0.06);
}
```

---

### 6. Hero → 3-up → 3-up → CTA skeleton

```
✗ SLOP layout (every AI landing page):
  [Full-width hero with h1 + subtitle + two buttons]
  [Icon · Heading · Text]  [Icon · Heading · Text]  [Icon · Heading · Text]
  [Icon · Heading · Text]  [Icon · Heading · Text]  [Icon · Heading · Text]
  [Centered CTA box with gradient background]

✓ FIX — break it with one editorial gesture:
  [Full-bleed statement section, padding-block 120px, large serif quote]
  [Asymmetric 2fr/1fr grid: long-form copy left, stacked facts right]
  [Ruled hairline divider between sections, not card borders]
```

---

## 🚀 Install (Claude Code)

A skill is a folder with `SKILL.md` at its root, placed in a skills directory.
You don't pass the folder to the agent in chat — it is loaded automatically at session start.

### Which ZIP to choose?

We provide two packages depending on your AI environment:

1. **`claude-design-floor.zip` (Standard)** — Optimized for Claude Code. The rules are split into modular files (`references/*.md`) so the agent only reads them when needed, saving tokens and context window space.
2. **`claude-design-floor-universal.zip` (Universal)** — For ChatGPT, Cursor, Gemini, Perplexity, or OpenCode. The entire set of rules is flattened into a single massive `SKILL.md` file (over 50KB). This guarantees external models read ALL the anti-slop rules upfront without needing to traverse a file system.

### Install Standard (Claude Code)

```bash
unzip claude-design-floor.zip -d ~/.claude/skills/
```

### Install Universal (Cursor, Aider, OpenCode)

Extract the universal zip into your project's agent rules directory (or wherever your tool looks for context files):

```bash
unzip claude-design-floor-universal.zip -d .cursor/rules/
```

### Start a session (Claude Code)

Begin a **fresh** session after install. Then either let the agent pick it up from a design brief automatically, or force it:

```
"use the claude-design-floor skill and design …"
```

## 🤖 Using with ChatGPT, Gemini, Perplexity

Unlike Claude Code, most chat interfaces do not automatically read hidden folders or multiple files. If you just upload the standard ZIP file, they will ignore the core rules and generate generic "AI slop".

### For ChatGPT / Gemini
1. Open the `claude-design-floor-universal` folder and open the `SKILL.md` file.
2. Copy its entire contents.
3. Paste it as a **System Prompt**, **Custom Instruction**, or simply as the first message in your chat along with your brief.

### For Perplexity (Spaces / Collections)
Perplexity searches the web by default and uses RAG for files, which can cause it to "forget" strict design bans. To fix this:
1. Create a new **Collection (Space)** in Perplexity.
2. Upload the universal `SKILL.md` file to the collection.
3. Set the AI Prompt for the collection to:
   > *"You are an expert UI developer. DO NOT search the web. I have attached a 'SKILL.md' file which contains the strict 'Claude Design Floor' rules. Before writing any code, you MUST retrieve and read all layout bans, anti-slop rules, and the 8 Floor requirements from that file. Your only task is to output the final design as a single, complete HTML code block with embedded CSS/JS. Obey the P0/P1 rules strictly."*

This forces the model to read all the anti-slop rules and quality checks upfront, guaranteeing the same premium output.

```
"use the claude-design-floor skill and design …"
```

Set a strictness mode if needed:

| Mode | Behaviour |
|------|-----------|
| `strict` (default) | All 8 requirements enforced, GATE 1 always fires |
| `balanced` | GATE 1 fires, P1 items are advisory |
| `advisory` | Floor items are suggestions only — useful for critiquing existing work |

---

## 📂 Layout of this skill

```
claude-design-floor/
  SKILL.md                  # entry: the two gates, how-to, the 8 requirements
  README.md                 # this file
  CHANGELOG.md              # version history
  references/
    quality-floor.md        # the 8 requirements in full (the heart)
    anti-slop.md            # cardinal AI-template tells to avoid
    layout-bans.md          # no generic admin-shell / sidebar dashboards
    discovery.md            # GATE 1 — clarify-before-build flow
    blueprints.md           # file-structure patterns A / B / B-alt / C / D / E
    directions.md           # 11-direction style library
    self-check.md           # 33-item self-check catalog (14 P0 · 17 P1 · 2 P2)
    decision-tree.md        # brief → direction → blueprint → composition
    handoff.md              # GATE 2 — handoff bundle spec
  templates/
    handoff-readme.md       # coding-agent handoff README template
  scripts/
    floor-check.mjs         # optional best-effort heuristic checker
```

---

## ⚖️ Verification (honest)

There is no build server enforcing these rules. "Enforcement" means self-review
against `references/self-check.md`, plus an optional mechanical pass:

```bash
node scripts/floor-check.mjs path/to/your.html
```

`floor-check.mjs` catches literal patterns — indigo hex values, two-stop gradients,
pill `border-radius`, emoji in tags, declared-but-unloaded fonts, single-side accent borders.
It is a **hint generator**, not a linter: a clean run is necessary but not sufficient.
Manual review of composition and content quality is always required.

---

## 📜 Versioning and license

**Current version: 2.2.0** — see `CHANGELOG.md` for full history.

**License: MIT.** Created with AI assistance. The design rules are distilled
from common premium and editorial web-design patterns, not copied from any single source.
