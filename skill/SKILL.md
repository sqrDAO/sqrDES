---
name: sqrdao-design
description: >-
  The single source of truth for designing anything in the sqrDAO ecosystem: colors, typography,
  components, layout, imagery, decks, social graphics, animations, and brand assets. Use this skill
  whenever building, styling, or auditing any sqrDAO surface, even if the user does not say the word
  "design": websites, landing pages, React/MUI components, HTML email, slide decks, pitch decks,
  event collateral, social graphics, brand kits, or design audits. Triggers on any of these names:
  sqrDAO, sqrFUND, sqrVOICE, sqrNODE, sqrBUIDL, sqrAI, sqrDeck, sqrDES, YouAI, Da Nang Blockchain
  Hub, EMpower (Founders) Residency, Web3 Builders' Summit, W3BS, or LFBUIDL. Also use it when the
  user asks to make something "on-brand", "match our style", apply the design system, run a design
  audit, or check that colors/typography/components conform to sqrDAO standards.
---

# sqrDAO Design System

This skill encodes the canonical sqrDAO design guidelines (the `sqrDES` repo). The core sqrDAO system (v2.1.0) follows the current website, sqrdao.com, and the 18-slide sqrDeck. Use it as the single source of truth so every surface is on-brand and consistent.

Full specs live in `references/`. This file gives you how to pick the right system, the core tokens inline, and how to apply them. Read the matching reference file whenever you need detail or a sub-brand.

## Step 1: Pick the right design system

One core system plus three sub-brand systems, each with its own palette and type. **Do not mix them.** Choose one and commit to it for the whole artifact.

| If the work is for... | Use system | Reference file | Identity in one line |
|---|---|---|---|
| sqrDAO, sqrFUND, sqrVOICE, sqrNODE, sqrBUIDL, sqrAI, or anything ecosystem-level (default) | **sqrDAO** | `references/sqrdao.md` | Monochrome and editorial: `#080808`, Inter, light monochrome buttons; colour only from sub-brand accents and real photos |
| YouAI product | **sqrDAO** | `references/sqrdao.md`, then `references/youai.md` | sqrDAO v2 with no tokens of its own, including its Product UI section (button sizes, hover fills, chips, tabs, dialogs, focus); `youai.md` adds YouAI's own notes (sqrAI `#A4FB0E` as a rare fill); where the two differ, Product UI wins |
| Da Nang Blockchain Hub | **Da Nang Hub** | `references/danang-hub.md` | Warm, builders-first; amber/gold (`#FFA406`), glassmorphism, dark + light peach themes |
| EMpower Founders Residency | **EMpower** | `references/empower-residency.md` | Light-first; near-white canvas, single mint accent (`#aeffc8`), four-point sparkle motif |
| Web3 Builders' Summit / W3BS / LFBUIDL | **Summit** | `references/summit.md` | Pure-black event brand; gold (`#FFB800`) CTAs, dog-ear clipped corners, Anton display |
| Logos, sub-brand list, logo files, do/don't | **Brand Kit** | `references/brand-kit.md` | Logo files and usage rules |

When in doubt, default to **sqrDAO**. If the user names a sub-brand with its own system, use that system. For work spanning several brands (a partnership deck), use sqrDAO as the host and bring in another brand only through its mark where it is represented.

Always read the matching reference before detailed work. The inline tokens below cover core sqrDAO only.

## Reference order (core sqrDAO)

1. The user's current instructions and supplied assets.
2. Web UI: the live website, sqrdao.com. `references/sqrdao.md` records the values its stylesheet resolves to now; the stylesheet itself carries historical overrides, so do not copy declarations out of it.
3. Decks and static compositions: sqrDeck. The 18 slides in both themes are in `assets/sqrdeck/` (`dark-01.webp` to `light-18.webp`, 16:9). Look at the theme that suits the deliverable.
4. Logos: `assets/sqrdao/logos/` (see Logos below).

If the website and the deck disagree, use the website for web UI and sqrDeck for presentation composition, then apply the user's latest direction.

## Core sqrDAO tokens (fast path)

Philosophy: **monochrome, editorial, specific.** Black, white and grey carry the identity. Large, tightly spaced headlines, smaller supporting text, ample empty space. Colour comes only from content that owns it.

### Colours

| Role | Dark (default) | Light (warm) |
|---|---|---|
| Background | `#080808` | `#FAF9F6` |
| Alternate section | `#0A0A0A` | `#E4E0D6` |
| Surface | `#222222` | `#EEEAE3` |
| Line (decorative) | `#383838` | `#D5D0C6` |
| Primary text (headlines, body) | `#D3D3D3` | `#181818` |
| Strong text (current item, key figure) | `#FFFFFF` | `#111111` |
| Secondary text | `#B3B3B3` | `#4D4D4D` |
| Button fill / ink / hover | `#EEEEEC` / `#111111` / `#D3D3D1` | `#181818` / `#FFFFFF` / `#393939` |
| Control border (outline button, link underline) | `#737373` | `#777777` |
| Focus ring | `#FFFFFF` | `#181818` |
| Hover and selected fill (product UI, transparent controls) | `#303030` | `#E4E0D6` |

**BUIDL Stack accents**, the only accent colours in the core system: sqrNODE `#DA94FF` (nodes, staking, infrastructure), sqrBUIDL `#FFD800` (accelerator, BUIDL-athons, builder programs), sqrAI `#A4FB0E` (agents, AI tools, automation). Ink on them is `#111111` (`on-accent`); white text fails on all three. Use one only when that sub-brand is the story, with its official mark, in one or two purposeful areas (a CTA, key phrase, data point or background plane), on the unchanged monochrome base. For a comparison of all three, give each its own labelled area; never blend them into a gradient.

**Brand gold** `#FFC700` stays in the tokens as a record of the original website's accent. It is **not** a UI accent: no gold buttons, links, labels or focus rings in core sqrDAO. Two marks carry their own colour: sqrFUND `#4400FF` and the W3BS colour logo `#FFC800` (`mark-*` tokens); match them next to the mark, never use them as accents.

Semantic colours: 700 shades are fills (info `#0066CC`, success `#009900`, warning `#999900`, error `#990000`), not text. Semantic text on dark is the 300 shade (`#66B7FF`, `#66FF66`, `#FFFF66`, `#FF6666`); on light it is 700 for info and error, 900 for success (`#006600`) and warning (`#666600`).

### Typography

- **Inter for everything**, loaded as the variable font (400 to 700). JetBrains Mono for code only.
- Display (hero): `clamp(56px, 7.5vw, 118px)`, 700, line-height 0.93, tracking -0.075em.
- Section heading: `clamp(38px, 4.5vw, 68px)`, 600, line-height 1.05, tracking -0.04em.
- Body 16px / 1.5, tracking -0.015em; lead 18px, max 72ch; nav 14px.
- **Regular weight and sentence case by default.** Bold and all caps are deliberate choices for a specific piece of content or an existing mark, never automatic for headlines, social labels or buttons. The one standing exception is the website's short uppercase section eyebrow (Inter 14px, regular, 0.05em tracking, neutral colour).
- Never ship Neue Haas Grotesk or SF Pro files (licensed fonts that appear in older material). Never replace the pixel-form sqrDAO mark with typed text.

### Components

- **Primary button:** monochrome fill (see table), radius **4px**, min height 48px, padding 12px 20px, Inter 16px **regular**, no text-transform, flat. Transition `background-color 160ms ease, color 160ms ease`.
- **Outline button:** transparent, 1px `control-border`, inherits text colour, radius 4px.
- **Text link:** inherits colour, 17px, 1px `control-border` underline; trailing `↗` moves `translate(3px, -3px)` on hover.
- **Card:** square corners, flat, padding 22px; `#191919` on `#4A4A4A` border with `#E8E8E8` text in dark, `#F6F5F2` on `#AAAAAA` with `#161616` in light.
- **Select:** square, 1px `control-border` on `background` with `text-primary` text, hover border `text-secondary`. Native arrow off (`appearance: none`), replaced by a 12×6px `currentColor` chevron of 1.5px strokes drawn with two gradients, 14px from the right border, `padding-right: 36px`. Set the fill with `background-color`, never the `background` shorthand (it drops the chevron).
- **Nav:** 14px, 0.65 opacity at rest; current item full opacity, strong text, a 6px `currentColor` square before it, and `aria-current`.
- **Focus:** `2px solid` focus ring, 4px offset, on `:focus-visible`; 2px inside (`-2px` offset) where a parent clips it.
- **Product UI (signed-in apps: YouAI, sqrHQ, sqrMEDIA):** controls come in three heights, compact 32px / 13px, default 40px / 14px, large 48px / 16px (the website button), for buttons, inputs, selects and tabs; chips are 24px. Inputs, selects, chips, tabs, menus and dialogs are square (buttons keep 4px), flat, no shadow, glow or blur. 12px is the smallest text. `control-hover-bg` is the hover and selected fill for transparent controls (not the primary button): text and border go `text-strong` on it, and selected also needs `aria-*` plus a visible cue hover never shows (a checkmark, or a 2px strong-colour bar), since hover has the same fill and strong text. Tabs: strong text and a 2px indicator when selected. Dialogs: square, card border, 24px padding, `rgba(0,0,0,0.6)` scrim.
- **Layout:** full-bleed editorial grid, gutter `clamp(20px, 5vw, 80px)`, sections 48px top padding. Pattern: small eyebrow near the top rule, large heading, readable intro, then imagery, lists or cards. Desktop first, stepping down at 1100, 900, 760 (main mobile switch) and 420px.

Full component, motion, contrast and migration detail is in `references/sqrdao.md`.

## Step 2: Apply the system

**Never transcribe a hex by hand.** `tokens/` holds the exact values for every system, generated from the canonical docs: `tokens/sqrdao.json`, `summit.json`, `danang-hub.json`, `empower-residency.json` (each with a matching `.css` of custom properties), plus `tokens/index.json` with each system's doc version. Copy values from these files. If a token you need is missing, it is not canonical yet: ask rather than invent.

**Web UI:** express tokens as CSS custom properties and reference them. `tokens/sqrdao.css` in this skill is the generated stylesheet, with `:root` and a `[data-theme="light"]` block; copy or import it rather than rebuilding it from the JSON. It still carries deprecated v1.3 names (`--color-accent`, `--color-gold-ink`, `--secondary-accent-*`, and others) for sites mid-migration; never use them in new work. The current website is plain HTML/CSS. Older sqrDAO properties (for example the Next.js + MUI landing repo) still run v1.3: gold accent, Instrument Sans, 8px/16px radii. When working in one, ask whether to migrate it to v2 or keep it consistent with itself; do not mix the two on one page. Sub-brand stacks differ; check their reference.

**HTML email:** same tokens, inlined (clients are inconsistent with custom properties).

**Decks:** 16:9, dark `#080808` or light `#FAF9F6`, Inter. Match the amount of text, imagery and data to each slide's purpose; the deck sometimes splits headline and support copy across the canvas, so vary the composition. The small bottom-left credit and large bottom-right section cue appear in sqrDeck but are not mandatory. Compare against the `assets/sqrdeck/` slides at the intended size. When generating a `.pptx`, also consult the `pptx` skill for file mechanics.

**Social graphics:**
- Treat each graphic as the strongest hero section of a landing page: one clear message, one deliberate focal point, room to breathe. Every visible element must carry the message or identify its source; remove repeated labels, filler metadata, automatic footers and ornaments.
- With a person: align the portrait to the text grid; make the headline heavier when it is the focal point; keep name and role legible; anchor a plain black content card to the bottom edge with the portrait sharing its bottom baseline (name, role, body, CTA). A small solid white square before body copy is allowed when useful.
- CTA: the website's plain light button with dark text. When a URL is the action, put it in a large light button with a clear arrow; use a plain underlined link only when that suits the composition better.
- Dither: for static posts use `assets/sqrdao/bg-dither.png`, pixel edges intact, cropped to fit, at about 20% opacity behind a solid black content card, without a soft dark overlay. For motion, a short intentional sequence (headline, image, CTA or dither), plus a readable still frame.

**Imagery and copy, everywhere:**
- Start from the real message, audience and assets. Use approved names, facts and copy. If something is missing, leave room for it or make a reusable template; never invent specifics.
- Verified figures can be prominent, labelled with what they mean and when. Do not add counts, sequence numbers, folios or labels to fill space.
- Real community, event and team photos at their source ratio. No stock or generated imagery, fake UI fragments, arbitrary gradients, glow, glass effects or decorative badges unless the source or the user asks.
- Rules only where they separate distinct content or aid navigation.
- Avoid repeated template structures across different pieces.
- **Never use em-dashes** in copy. Use commas, colons, parentheses, semicolons, or split sentences.

**Motion:** only when it explains or navigates a real interaction. Animate `transform` and `opacity`; easing `cubic-bezier(0.16, 1, 0.3, 1)`. Honour `prefers-reduced-motion`.

### Logos and brand assets

Do not invent, redraw or recolour logos. The full sqrDAO brand kit ships inside this skill as SVG in `assets/sqrdao/logos/`: sqrDAO, sqrFUND, sqrAI, sqrVOICE, sqrNODE, sqrBUIDL, sqrHQ, sqrMEDIA and W3BS, named `<brand>-<layout>-<ink>.svg` (for example `sqrdao-hor-white.svg`, `w3bs-ver-color-black.svg`). **The colour in the name is the ink:** `*-black` goes on light backgrounds, `*-white` on dark backgrounds or photos. In the sqrAI, sqrNODE and sqrBUIDL `*-black` files the accent letters keep their colour; the sqrBUIDL yellow and sqrAI green are faint on light backgrounds, so prefer the `*-white` file on a dark panel where the accent must read. sqrHQ and sqrMEDIA are monochrome (drawn in sqrDES, approved 2026-12-10) and internal: use them inside those products, never on public brand pages. `assets/sqrdao/sqrdao-wordmark-white.svg` is the website's wide pixel wordmark. PNG versions are in the sqrDES repo and, except sqrHQ and sqrMEDIA, on sqrdao.com/brand-kit. The file list is in `references/brand-kit.md`.

Two sub-brands ship their own canonical SVGs here; use these files directly:

- **Da Nang Blockchain Hub** (`assets/danang-hub/`): `Main_Dark.svg`, `Main_Light.svg`, `Mono_Dark.svg`, `Mono_Light.svg`. The suffix names the ink too: `*_Dark.svg` is near-black `#231F20` ink for cream or white backgrounds; `*_Light.svg` is cream `#FFF2DD` ink for near-black or dark photography. Use `Main_*` unless single-tone reproduction is required, and never recolour a variant.
- **EMpower Founders Residency** (`assets/empower-residency/`): `logo-a.svg` (full lockup, white fills + `#87FABB` sparkle, **dark surfaces only**: EMpower is light-first, but no black-wordmark export exists yet, so on the default `#f8f8f8` canvas either place the lockup on a `#1a1a1a` surface or leave the space) and `topo-lines.svg` (decorative, `stroke="currentColor"`, set the colour via CSS). These are the only EMpower assets that exist. The square/horizontal Logo A and B variants, the solo `sparkle.svg` and the stacked "logo C" lockup are specified but **not exported**; never emit those paths. If one is needed, say it is pending.

> **EMpower has two mints.** The logo carries `#87FABB` (`--logo-mint`); the UI accent is `#aeffc8` (`--accent`). Use `#87FABB` only inside the lockup and never recolour `logo-a.svg` to match the UI accent.

Logo usage rules (clear space, no modification, contrasting backgrounds) are in `references/brand-kit.md`.

## Before delivery

Compare the result against the relevant website page or sqrDeck slides at the intended size. Check logo integrity, typography, contrast, image ratios, text overlap, and mobile layout or slide legibility. Remove any element whose only purpose is to make an empty area look decorated.

## Step 3 (optional): Design audit mode

When the user asks you to **audit, review, or check conformance** of an existing artifact (rather than build something new):

1. Identify which system applies (Step 1) and read its reference file in full. For core sqrDAO, note whether the artifact is a v1.3 property (gold accent, Instrument Sans) and say so rather than flagging every v1 value as a defect, unless the user wants it migrated.
2. Compare the artifact against the canonical tokens: colours (exact hex), typography (family, weights, case), components (radii, button and card styles, hover and focus states), spacing, accent discipline, imagery rules, and accessibility (focus ring, contrast, reduced motion, semantic HTML).
3. Report findings with **stable IDs** so they can be tracked across iterations and consumed by other agents. Default to a JSON report, each finding shaped like:

```json
{
  "id": "SQRD-COLOR-001",
  "severity": "high",
  "category": "color",
  "location": "hero CTA button",
  "found": "background #FFC700, text #181818",
  "expected": "background #EEEEEC, text #111111 (dark theme)",
  "rule": "Core sqrDAO v2 controls are monochrome; gold is not a UI accent.",
  "fix": "Use --component-button-background and --component-button-color."
}
```

Keep IDs stable across runs (same issue, same ID); add new ones for new findings. Use severities `high` / `medium` / `low` and categories like `color`, `typography`, `component`, `spacing`, `accent-discipline`, `imagery`, `accessibility`. If the user prefers prose or a checklist, follow their lead, but keep the stable IDs.

## Do's and don'ts (core sqrDAO)

| Do | Don't |
|---|---|
| Keep surfaces monochrome; let content bring colour | Use gold, teal or any accent as decoration |
| Set headlines and body in `#D3D3D3` on dark | Set everything in pure white |
| Use monochrome buttons with a 4px radius and regular weight | Bring back gold buttons, 8px/16px rounding or bold button labels |
| Use a BUIDL accent only where that sub-brand is the story, with `#111111` ink | Put white text on `#DA94FF`, `#FFD800` or `#A4FB0E`, or blend the three |
| Use the official logo file from `assets/sqrdao/logos/` | Draw pixel clusters, faux marks or square patterns as a stand-in |
| Default to regular weight and sentence case | Make headlines, labels or buttons bold or all caps by habit |
| Use real photos at their source ratio | Use stock or generated imagery, glow, glass or arbitrary gradients |
| Read values from `tokens/` | Hand-copy hexes, or copy declarations from the website's stylesheet |
| Move surfaces, lines, cards and controls together when going light | Swap only the text colour |
| Keep a visible focus ring and respect `prefers-reduced-motion` | Strip focus outlines or run loops unconditionally |
| Commit to one system per artifact | Mix sqrDAO v2 with a sub-brand's palette, or with v1.3 gold |

The full do/don't tables (per system) are in each reference file.
