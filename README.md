---
title: OGZ / OGeez Brand Handoff Repo
project: ogeez
type: handoff
status: locked
created: 2026-05-10
updated: 2026-05-10
tags: [brand, visual, design-handoff, archive]
links: [manifesto-2026-05-10, voice, visual-brief-2026-05-10, icon-system-2026-05-10]
---

# OGZ Brand Handoff — for a fresh design Claude session

This repo packages the **2023 OGZ Studios Corporate Identity Manual** into a form a new Claude session can read fast: full page renders, extracted raster assets, and a clean tokens layer.

## Read this first — the brand status is dual

The 2023 manual is the **archived** identity. The studio reset on 2026-05-10. Anything you build from this repo must respect both layers below.

| Layer | Source | What it means for you |
|---|---|---|
| **Constants** that survive the reset | `agency/ogeez/visual-brief-2026-05-10.md` | Wordmark unchanged · mouth library survives (redrawn restrained, never as headline / mascot) · Modern Era + Neue Frutiger Arabic typography spine held at equal weight. Use these. |
| **Variables** rebuilt fresh | same brief | Palette, layout density, photography, motion are being **re-derived restraint-aligned**. The 2023 Electric-Green / Ultramarine / Epink palette is **archived — legal reference only, never deployed**. |
| **Single most important rule** | visual brief, end | The new system's job is not to look more designed than the previous one. It's to look *less designed*. *Would this read at the bar?* If a design choice is doing decorative work, cut it. |

If your task is to produce new visual work, your reference is `manifesto-2026-05-10.md` + `visual-brief-2026-05-10.md`, not this repo. This repo is here so you can recognize what you're moving away from, recreate the constants, and avoid accidentally re-introducing the killed elements.

What gets killed (from the visual brief): neon-lime-on-magenta deployment · 12-mood mouths as headline or identifier · punk-zine register · 282-page manual structure · mouth-as-airplane illustrations · "loud, vibrant, expressive" as positioning copy.

## What's in this repo

```
brand-handoff/
├── README.md                   ← you are here
├── pages/                      ← page-NN.png, all 46 pages rendered at 96 DPI (≈2560×1440)
├── images/                     ← raster assets extracted from the PDF (≈100 files; mostly stills & photo blocks)
└── tokens/
    ├── tokens.md               ← human-readable tokens (colors, type, logo rules, section index)
    ├── tokens.json             ← machine-readable, same content
    └── tokens.css              ← CSS custom properties for direct use
```

The original PDF lives at `agency/templates/OGZ Brand Manual copy.pdf` (46 pages, 134 MB). This repo extracts what a design Claude needs without duplicating the source.

### `pages/` — the visual ground truth

The PDF is mostly vector graphics from Illustrator. Page renders are the fastest way to see the layout, density, and photography style of the original system. The text-extraction layer is unreliable (CMYK / RGB / HEX labels in the PDF disagree with the actual swatches), so **trust the renders, not the text**.

### `images/` — extracted rasters

Most of these are stills, lifestyle photos, mockups, and photographic blocks. Vector elements (logo, mouths, wordmark, layout grids) are **not** in this folder — they live in the source `.ai` files distributed separately by Chubby Studio. If you need the wordmark or mouth library, ask Ahmed; they're not in this PDF.

### `tokens/` — the structured layer

The hex values were sampled from rendered pixels (page 16). **Do not use the text-layer hex codes from the PDF** — they're inconsistent with the actual swatches.

## Quick orientation: what the 2023 system was doing

- **Voice:** loud, vibrant, expressive. Punk-zine register.
- **Mascot:** the OGZ mouth — open, teeth, green tongue. 12 mood variations. Headline-sized.
- **Palette:** neon-lime + electric ultramarine + magenta + black.
- **Density:** high. Personality on every page. Stickers, illustrations, type-as-image.
- **Studio name in marks:** OGZ Studios.

## What the new (v5) system is doing

- **Positioning:** *Attention, not volume.*
- **Manifesto bookends:** *في مستوى. / عند المستوى، أو مرفوض.*
- **Voice:** loud frame, quiet copy. Restraint as the signal.
- **Density:** low. White-space load-bearing. One image per page, one headline per slide, one refusal per page.
- **Photography:** real places, real light, sun-washed, low-saturation, anti-designed. Subjects often back-to-camera or face-withheld.
- **Motion:** slow, held, observational. No swooshes, no whip-pans, no kinetic typography.
- **Studio name in marks:** OGeez Studios (legal mark stays *OGZ Studios*). Arabic: أوچييز ستوديوز.

## Cross-references in the vault

- `agency/OGeeZ Design System/ogeez-brand-system/` — **the active production handoff repo**. Tokens, components, deck layouts, Claude Design handoff materials. If you're doing new work, that's the repo, not this one.
- `agency/ogeez/manifesto-2026-05-10.md` — the spine. Read first for any OGeez-strategic question.
- `agency/templates/voice.md` — operational pointer to the manifesto.
- `agency/ogeez/visual-brief-2026-05-10.md` — the visual reset brief. Constants vs variables.
- `agency/ogeez/icon-system-2026-05-10.md` — the v5 icon system (24×24, 1.75px stroke, currentColor).
- `agency/templates/register-matrix.md` — brief-archetype → craft-move lookup.
- `archive/2026-05-10-ogeez-pre-reset/` — the v4 canon (DNA synthesis, state-of-the-studio 2026-04-22, competitive landscape) lives here as historical reference.

## How this repo relates to `ogeez-brand-system/`

| | This repo (`brand-handoff/`) | `OGeeZ Design System/ogeez-brand-system/` |
|---|---|---|
| Scope | The 2023 Chubby Studio manual, extracted to renders + tokens | The full v5 production design system |
| Purpose | Archive / legal reference / "what we're moving away from" | Active handoff to Claude Design |
| Read it when | You need to recognize the historical baseline or pull a 2023 page render | You're producing new visual work |

## How to use this repo in a design Claude session

1. Read this README.
2. Read `tokens/tokens.md` for the structured token layer.
3. Open `pages/page-16.png` to see the 2023 color system as it actually was (ignore the PDF text labels).
4. Open `pages/page-08.png` and `pages/page-39.png` to feel the punk-zine density the new system is moving away from.
5. Pull `manifesto-2026-05-10.md` and `visual-brief-2026-05-10.md` from the vault for the active direction.
6. Build under the v5 rules. Use this repo only to recognize the historical baseline.

## Single most important fix

Do not let this repo brief your aesthetic. Use it to **recognize the old system** so you can avoid it. The active brief is the manifesto + the visual reset. Treat this folder as the legal reference layer, not the design reference layer.

---

*Packaged 2026-05-10 from `agency/templates/OGZ Brand Manual copy.pdf`. The PDF wa