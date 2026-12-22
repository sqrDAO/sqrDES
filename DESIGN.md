---
design-system: "sqrDAO"
version: "2.2.0"
colors:
  # Dark is the default theme of sqrdao.com and sqrDeck. Values are the ones the
  # live website resolves to after its latest overrides (December 2026).
  background: "#080808"
  section-alt: "#0A0A0A"
  surface: "#222222"
  shape: "#1B1B1B"
  line: "#383838"
  text-primary: "#D3D3D3"
  text-strong: "#FFFFFF"
  text-secondary: "#B3B3B3"
  # Controls are monochrome: a light fill with dark ink on the dark page.
  control-fill: "#EEEEEC"
  control-ink: "#111111"
  control-hover: "#D3D3D1"
  # Hover and selected fill for transparent controls in product UI (see Product UI).
  control-hover-bg: "#303030"
  control-border: "#737373"
  focus-ring: "#FFFFFF"
  # BUIDL Stack accents. Sub-brand colours, not UI chrome: see Accents.
  accent-sqrnode: "#DA94FF"
  accent-sqrbuidl: "#FFD800"
  accent-sqrai: "#A4FB0E"
  # Ink that sits ON any bright accent fill. Same in both themes.
  on-accent: "#111111"
  # The brand-kit gold. Kept for the marks and sub-brands that carry it; it is
  # not the core UI accent any more (see Retired in v2.0.0).
  brand-gold: "#FFC700"
  # Colour of the official sqrFUND and W3BS colour marks. Recorded so material
  # placed next to a mark can match it; neither is a UI accent.
  mark-sqrfund: "#4400FF"
  mark-w3bs-gold: "#FFC800"
  black: "#000000"
  white: "#FFFFFF"
  # DEPRECATED v1.3 names, kept as aliases so sites importing this file keep
  # rendering while they migrate. Removed in v3.0.0. Do not use in new work.
  notes: "accent, accent-hover, gold-ink, border and surface-alt are deprecated v1.3 aliases, removed in v3.0.0. See Retired in v2.0.0."
  accent: "#FFC700"
  accent-hover: "#e6b800"
  gold-ink: "#FFC700"
  border: "var(--color-line)"
  surface-alt: "var(--color-section-alt)"
  # Semantic fills are the 700 shades; semantic text uses another shade per theme.
  semantic-info: "#0066CC"
  semantic-success: "#009900"
  semantic-warning: "#999900"
  semantic-error: "#990000"
  semantic-info-text-dark: "#66B7FF"
  semantic-success-text-dark: "#66FF66"
  semantic-warning-text-dark: "#FFFF66"
  semantic-error-text-dark: "#FF6666"
  semantic-info-text-light: "#0066CC"
  semantic-success-text-light: "#006600"
  semantic-warning-text-light: "#666600"
  semantic-error-text-light: "#990000"
colors-light:
  # Warm light theme, from the website's light switch and the light sqrDeck.
  background: "#FAF9F6"
  section-alt: "#E4E0D6"
  surface: "#EEEAE3"
  shape: "#E8E5DF"
  line: "#D5D0C6"
  text-primary: "#181818"
  text-strong: "#111111"
  text-secondary: "#4D4D4D"
  # Controls invert: dark fill, white ink.
  control-fill: "#181818"
  control-ink: "#FFFFFF"
  control-hover: "#393939"
  control-hover-bg: "#E4E0D6"
  control-border: "#777777"
  focus-ring: "#181818"
  # DEPRECATED v1.3 light values for the aliases above.
  accent-hover: "#E0B400"
  gold-ink: "#7A5E00"
  accent-tint: "#FFEDAD"
# DEPRECATED: the v1.3 teal secondary accent, kept as an alias until v3.0.0.
secondary-accent:
  notes: "Deprecated in v2.0.0, removed in v3.0.0. Use a BUIDL accent where a story owns one, otherwise stay neutral."
  main: "#3F7A6E"
  dark: "#2F665B"
  tint: "#E9CF6A"
typography:
  display:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif"
    fontWeight: 700
    fontSize: "clamp(56px, 7.5vw, 118px)"
    lineHeight: 0.93
    letterSpacing: "-0.075em"
  heading:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif"
    fontWeight: 600
    fontSize: "clamp(38px, 4.5vw, 68px)"
    lineHeight: 1.05
    letterSpacing: "-0.04em"
  subheading:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif"
    fontWeight: 600
    fontSize: "clamp(23px, 2.4vw, 35px)"
    lineHeight: 1.1
    letterSpacing: "-0.04em"
  body:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif"
    fontWeight: 400
    fontSize: "16px"
    lineHeight: 1.5
    letterSpacing: "-0.015em"
  lead:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif"
    fontWeight: 400
    fontSize: "18px"
    lineHeight: 1.5
    letterSpacing: "-0.015em"
    maxWidth: "72ch"
  label:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif"
    fontWeight: 400
    fontSize: "14px"
    lineHeight: 1.5
    letterSpacing: "0.05em"
    textTransform: "uppercase"
  nav:
    fontFamily: "Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Arial, sans-serif"
    fontWeight: 400
    fontSize: "14px"
    lineHeight: 1.5
    letterSpacing: "-0.025em"
  mono:
    fontFamily: "'JetBrains Mono', 'SF Mono', Menlo, Monaco, Consolas, monospace"
    fontWeight: 400
    fontSize: "0.875rem"
spacing:
  # Same names and values as v1.3, so nothing that imports them shifts. The
  # website's two in-between steps get their own names.
  base: "8px"
  xs: "4px"
  sm: "8px"
  gap: "12px"
  md: "16px"
  control-x: "20px"
  lg: "24px"
  xl: "32px"
  xxl: "48px"
  gutter: "clamp(20px, 5vw, 80px)"
  section-y: "48px"
breakpoints:
  # The website styles desktop first and steps down with max-width queries at
  # these widths. They are upper bounds, not MUI-style minimums.
  small: "420px"
  mobile: "760px"
  tablet: "900px"
  desktop: "1100px"
components:
  button:
    radius: "4px"
    height: "48px"
    paddingX: "20px"
    paddingY: "12px"
    fontWeight: 400
    fontSize: "16px"
    background: "#EEEEEC"
    color: "#111111"
    hoverBackground: "#D3D3D1"
    activeBackground: "#BDBDBB"
    transition: "background-color 160ms ease, color 160ms ease"
  button-outline:
    radius: "4px"
    border: "1px solid #737373"
  text-link:
    fontSize: "17px"
    border: "1px solid #737373"
    arrowHover: "translate(3px, -3px)"
    transition: "color 160ms ease, border-color 160ms ease"
  card:
    radius: "0px"
    padding: "22px"
    background: "#191919"
    color: "#E8E8E8"
    border: "1px solid #4A4A4A"
  select:
    radius: "0px"
    background: "#080808"
    color: "#D3D3D3"
    border: "1px solid #737373"
    hoverBorderColor: "#B3B3B3"
    paddingRight: "36px"
    chevronSize: "12px 6px"
    chevronStroke: "1.5px"
    chevronInset: "14px"
  # Product UI (signed-in apps). The website's own button stays under `button`.
  control:
    heightCompact: "32px"
    height: "40px"
    heightLarge: "48px"
    fontSizeCompact: "13px"
    fontSize: "14px"
    fontSizeLarge: "16px"
    minFontSize: "12px"
    hoverBackground: "var(--color-control-hover-bg)"
  chip:
    height: "24px"
    fontSize: "12px"
    radius: "0px"
  dialog:
    radius: "0px"
    padding: "24px"
    scrim: "rgba(0, 0, 0, 0.6)"
  focus:
    outline: "2px solid #FFFFFF"
    outlineOffset: "4px"
    insetOffset: "-2px"
  nav:
    restOpacity: 0.65
    currentMarkerSize: "6px"
  motion:
    ease: "cubic-bezier(0.16, 1, 0.3, 1)"
    easeLink: "cubic-bezier(0.2, 0.8, 0.2, 1)"
    easeSlide: "cubic-bezier(0.76, 0, 0.24, 1)"
# Component values that hard-code a palette colour must be re-pointed here too,
# or the alias stays frozen at its dark value while the page turns light. The
# build warns for every component hex that light mode re-points and this misses.
components-light:
  button:
    background: "#181818"
    color: "#FFFFFF"
    hoverBackground: "#393939"
    activeBackground: "#000000"
  button-outline:
    border: "1px solid #777777"
  text-link:
    border: "1px solid #777777"
  card:
    background: "#F6F5F2"
    color: "#161616"
    border: "1px solid #AAAAAA"
  select:
    background: "#FAF9F6"
    color: "#181818"
    border: "1px solid #777777"
    hoverBorderColor: "#4D4D4D"
  # Repeated so a light container inside a dark page resolves it to the light value.
  control:
    hoverBackground: "var(--color-control-hover-bg)"
  focus:
    outline: "2px solid #181818"
---

# sqrDAO Design Reference

Central design guideline for the sqrDAO ecosystem: the current website (sqrdao.com) and the 18-slide sqrDeck, written down so every surface can be built from one source. For logos and their usage rules, see [BRAND-KIT.md](BRAND-KIT.md). YouAI follows this system; its product-UI notes are in [youai/DESIGN.md](youai/DESIGN.md). The other sub-brands (Da Nang Blockchain Hub, EMpower Founders Residency, Web3 Builders' Summit) have their own systems; see the [README](README.md).

---

## Overview

**Design philosophy**: monochrome, editorial, specific. Black, white and grey carry the sqrDAO identity. Large, tightly spaced headlines sit on a wide grid with plenty of empty space. Colour is reserved for content that owns it (a sub-brand's accent, a real photo), never for decoration. Every element on a surface either carries the message or identifies its source.

**Sources, in order**:
1. The user's current instructions and supplied assets.
2. For digital interfaces: the live website, [sqrdao.com](https://www.sqrdao.com). Its stylesheet layers several historical passes; the values in this document are the ones it resolves to now.
3. For decks and static compositions: [sqrDeck](https://www.sqrdao.com/sqrdeck/), 18 slides in dark and light, 16:9. Snapshots are in [`assets/sqrdeck/`](assets/sqrdeck/).
4. For logos: the in-repo brand kit in [`assets/sqrdao/logos/`](assets/sqrdao/logos/), mirrored from [sqrdao.com/brand-kit](https://www.sqrdao.com/brand-kit).

If the website and the deck disagree, use the website for web UI and sqrDeck for presentation composition, then apply the user's latest direction.

**Themes**: dark is the default for the website and the deck. Light is a warm off-white theme (`#FAF9F6`), the same one the website's theme switch and the light sqrDeck use. Both themes are monochrome; only the sub-brand accents add colour, and they do not change between themes.

### What changed in v2.0.0

v1.x described the previous website: Instrument Sans, IBM Plex Mono labels, and a gold (`#FFC700`) accent on every button, link and focus ring. The website and sqrDeck have since moved to a monochrome system set in Inter, with gold kept only for the brand-kit marks. v2.0.0 follows them. The old tokens and their replacements are listed in [Retired in v2.0.0](#retired-in-v200).

---

## Colors

Read every value from [`tokens/sqrdao.css`](tokens/sqrdao.css) or `tokens/sqrdao.json`, not from this page. The tables explain roles. (The token files also carry deprecated v1.3 names; see [Retired in v2.0.0](#retired-in-v200).)

### Dark (default)

| Role | Token | Value | Usage |
|------|-------|-------|-------|
| Background | `background` | `#080808` | Page background, header, footer |
| Alternate section | `section-alt` | `#0A0A0A` | Bands that need a quiet change of plane (Network, Events) |
| Surface | `surface` | `#222222` | Panels, filled areas |
| Shape | `shape` | `#1B1B1B` | Large background shapes, the hero's ghost wordmark |
| Line | `line` | `#383838` | Rules, dividers, section borders (decorative) |
| Primary text | `text-primary` | `#D3D3D3` | Headlines and body copy |
| Strong text | `text-strong` | `#FFFFFF` | Current nav item, the few words that must stand out |
| Secondary text | `text-secondary` | `#B3B3B3` | Captions, metadata, muted copy |
| Control fill | `control-fill` | `#EEEEEC` | Primary button fill |
| Control ink | `control-ink` | `#111111` | Text on a control fill |
| Control hover | `control-hover` | `#D3D3D1` | Primary button hover |
| Control hover fill | `control-hover-bg` | `#303030` | Hover and selected fill on transparent controls in product UI ([Product UI](#product-ui)) |
| Control border | `control-border` | `#737373` | Outline buttons, text-link underline, input borders |
| Focus ring | `focus-ring` | `#FFFFFF` | `:focus-visible` outline |

> **Headlines are not pure white.** The website sets body and headings in `#D3D3D3` (13.4:1 on `#080808`), which keeps large type from glaring. Use `#FFFFFF` only where something has to read as "this one": the current nav item, a key figure.

### Light

| Role | Token | Value |
|------|-------|-------|
| Background | `background` | `#FAF9F6` |
| Alternate section | `section-alt` | `#E4E0D6` |
| Surface | `surface` | `#EEEAE3` |
| Shape | `shape` | `#E8E5DF` |
| Line | `line` | `#D5D0C6` |
| Primary text | `text-primary` | `#181818` |
| Strong text | `text-strong` | `#111111` |
| Secondary text | `text-secondary` | `#4D4D4D` |
| Control fill / ink / hover | `control-*` | `#181818` / `#FFFFFF` / `#393939` |
| Control hover fill | `control-hover-bg` | `#E4E0D6` |
| Control border | `control-border` | `#777777` |
| Focus ring | `focus-ring` | `#181818` |

Light mode is warm, not a cool inversion: off-white and taupe-grey planes, near-black ink. Controls invert (dark fill, white ink). Switching a page to light means moving surfaces, lines, cards and controls too, not only the text colour; `tokens/sqrdao.css` re-points all of them under `[data-theme="light"]`.

### Accents: the BUIDL Stack

The website's Build section gives each product line its own colour, in content order. These are the only accent colours in the core system.

| Sub-brand | Token | Value | Stories |
|-----------|-------|-------|---------|
| sqrNODE | `accent-sqrnode` | `#DA94FF` | Nodes, validation, staking, infrastructure |
| sqrBUIDL | `accent-sqrbuidl` | `#FFD800` | Accelerator, BUIDL-athons, builder programs |
| sqrAI | `accent-sqrai` | `#A4FB0E` | Agents, AI tools, automation |

Rules:
- Ink on an accent fill is `on-accent` `#111111` (8.7:1 or better on all three). White text on these colours fails (1.3:1 to 2.2:1); never use it.
- When a piece calls out one of these sub-brands, use its official mark from the brand kit and carry its accent into one or two purposeful areas: a CTA, a key phrase, a data point, or a background plane. Keep the monochrome base, type and grid.
- For a comparison of all three, give each its own clearly labelled area. Do not blend them into a gradient or a new colour.
- For general sqrDAO content, stay neutral unless an accent has a clear content role.

### Brand gold

`brand-gold` `#FFC700` was the original website's accent; the token keeps it as a record, and the brand-kit page no longer lists it. It is **not** a UI accent in v2: buttons, links, focus rings and labels are monochrome.

Two marks carry their own colour, recorded so that material placed next to them can match:

| Mark | Token | Value |
|------|-------|-------|
| sqrFUND logos | `mark-sqrfund` | `#4400FF` |
| W3BS colour logos | `mark-w3bs-gold` | `#FFC800` |

The W3BS mark's gold (`#FFC800`) is not the Summit system's UI gold (`#FFB800`, [summit/DESIGN.md](summit/DESIGN.md)) or `brand-gold`. Next to the mark, use `mark-w3bs-gold`; inside Summit material, follow the Summit system. Neither mark colour is an accent for general sqrDAO material.

### Semantic colours

Unchanged from v1.3 except that ratios are re-measured on the new background.

| Semantic | 50 | 300 | 500 | 700 (fill) | 900 |
|----------|----|-----|-----|------------|-----|
| Info | `#E6F3FF` | `#66B7FF` | `#0087FF` | `#0066CC` | `#004499` |
| Success | `#E6FFE6` | `#66FF66` | `#00CC00` | `#009900` | `#006600` |
| Warning | `#FFFFE6` | `#FFFF66` | `#CCCC00` | `#999900` | `#666600` |
| Error | `#FFE6E6` | `#FF6666` | `#CC0000` | `#990000` | `#660000` |

The 700 shade is the canonical **fill** (badges, status dots, alert borders, chart series). It is not a text colour on the dark canvas: Error 700 is 2.2:1 and Info 700 is 3.6:1 on `#080808`. For semantic **text**:

| Semantic | Text on `#080808` (dark) | Text on `#FAF9F6` (light) |
|----------|--------------------------|---------------------------|
| Info | 300 `#66B7FF` 9.3:1 | 700 `#0066CC` 5.3:1 |
| Success | 300 `#66FF66` 15.3:1 | 900 `#006600` 6.9:1 |
| Warning | 300 `#FFFF66` 18.8:1 | 900 `#666600` 5.8:1 |
| Error | 300 `#FF6666` 7.0:1 | 700 `#990000` 8.5:1 |

The text shades are tokens: `semantic-*-text-dark` and `semantic-*-text-light`.

### Contrast (computed)

| Pair | Ratio | Grade |
|------|-------|-------|
| `#D3D3D3` on `#080808` | 13.4:1 | AAA |
| `#FFFFFF` on `#080808` | 20.0:1 | AAA |
| `#B3B3B3` on `#080808` | 9.6:1 | AAA |
| `#B3B3B3` on `#222222` | 7.6:1 | AAA |
| `#111111` on `#EEEEEC` (button) | 16.3:1 | AAA |
| `#737373` on `#080808` (control border) | 4.2:1 | Meets 3:1 for UI components |
| `#383838` on `#080808` (line) | 1.7:1 | Decorative only |
| `#181818` on `#FAF9F6` | 16.9:1 | AAA |
| `#4D4D4D` on `#FAF9F6` / `#E4E0D6` | 8.0:1 / 6.4:1 | AAA / AA |
| `#FFFFFF` on `#181818` (light button) | 17.8:1 | AAA |
| `#777777` on `#FAF9F6` (control border) | 4.3:1 | Meets 3:1 for UI components |
| `#D3D3D3` / `#FFFFFF` / `#B3B3B3` on `#303030` (hover fill) | 8.8 / 13.2 / 6.3:1 | AAA / AAA / AA |
| `#181818` / `#4D4D4D` on `#E4E0D6` (light hover fill) | 13.5 / 6.4:1 | AAA / AA |
| `#737373` on `#303030` (control border on the hover fill) | 2.8:1 | Below 3:1: the border turns `text-strong` on hover |
| `#303030` on `#080808` / `#222222` (fill against its ground) | 1.5 / 1.2:1 | A hint, not a signal: pair it with strong text |
| `#111111` on `#DA94FF` / `#FFD800` / `#A4FB0E` | 8.7 / 13.6 / 14.7:1 | AAA |

Re-check any change to these values before shipping it.

---

## Typography

### Typeface

**Inter** for everything: headlines, body, labels, navigation and controls. Load the variable font (weights 400 to 700) so 600 renders as a real weight; the website ships only static 400 and 700 files, so its 600 headings fall back to bold. Inter is free under the SIL Open Font License; use `@fontsource-variable/inter`, Google Fonts, or self-host. **JetBrains Mono** is for code only.

Two other faces appear in the sources and are not part of the system:
- **Neue Haas Grotesk** (Commercial Type) was used for an earlier website pass and for one social example. It is a paid, licensed font that sqrDAO does not license: do not use it, and do not commit, bundle or redistribute its files. Inter replaces it (decided 2026-12-03).
- **SF Pro** was the original website's typeface. It is Apple's, licensed for Apple platforms only; do not ship it on the web.

Never replace the pixel-form sqrDAO mark with typed text in any face.

### Scale

| Role | Token | Size | Weight | Line height | Tracking |
|------|-------|------|--------|-------------|----------|
| Display (hero) | `typography.display` | `clamp(56px, 7.5vw, 118px)` | 700 | 0.93 | -0.075em |
| Heading (section) | `typography.heading` | `clamp(38px, 4.5vw, 68px)` | 600 | 1.05 | -0.04em |
| Subheading / card title | `typography.subheading` | `clamp(23px, 2.4vw, 35px)` | 600 | 1.1 | -0.04em |
| Lead | `typography.lead` | 18px (hero copy up to 27px) | 400 | 1.5 | -0.015em |
| Body | `typography.body` | 16px | 400 | 1.5 | -0.015em |
| Label (section eyebrow) | `typography.label` | 14px (12px on small screens) | 400 | 1.5 | 0.05em |
| Nav | `typography.nav` | 14px | 400 | 1.5 | -0.025em |

Rules:
- **Regular weight and sentence case are the default.** Headlines are large and tight, not heavy: 600 for section headings, 700 only for the hero display line.
- **Bold and all caps are deliberate**, used for a specific piece of content or an existing mark, never as an automatic treatment for headlines, labels on social posts, or buttons. The one standing exception is the short section eyebrow on the website (`COMMUNITY`, `NETWORK`), a single uppercase word above a heading.
- Keep intros readable: `lead` text is capped at 72 characters a line.

---

## Layout

| Property | Value |
|----------|-------|
| Page gutter | `clamp(20px, 5vw, 80px)` (`spacing.gutter`) |
| Section padding | 48px to 52px top (`spacing.section-y`) |
| Container | Full-bleed grid; no fixed max width. Copy blocks are capped by measure (`72ch`) instead |
| Header | 64px tall at rest on decks; website header sticky, `scroll-padding-top: 92px` |

**Breakpoints** (`breakpoints.*`): the website is built desktop first and steps down with `max-width` queries at **1100px** (`desktop`), **900px** (`tablet`), **760px** (`mobile`, the main switch) and **420px** (`small`).

**Section pattern**: a small eyebrow near the top rule, a large heading, a readable intro, then imagery, lists or cards. At narrow widths, stack split compositions in reading order and keep headings and copy clear of moving imagery.

**Spacing scale** (`spacing.*`): `xs` 4, `sm` 8, `md` 16, `lg` 24, `xl` 32, `xxl` 48px, unchanged from v1.3. The website adds two steps with their own names: `gap` 12px (the standard gap between controls) and `control-x` 20px (horizontal button padding).

---

## Components

### Buttons

| Property | Primary (dark) | Primary (light) | Outline |
|----------|----------------|-----------------|---------|
| Background | `#EEEEEC` | `#181818` | transparent |
| Text | `#111111` | `#FFFFFF` | inherits |
| Border | none | none | 1px solid `#737373` dark / `#777777` light |
| Hover | `#D3D3D1` | `#393939` | text to `text-strong` |
| Active | `#BDBDBB` | `#000000` | |
| Radius | 4px | 4px | 4px |
| Height / padding | 48px min / 12px 20px | same | same |
| Type | 16px, weight 400, no text-transform | same | same |

Flat, no shadow. The website's plain light button with dark text is the only button style a social post needs: when a URL is the action, put it in a large light button with a clear arrow. A button must point to a real action, never be an ornament. Inside a signed-in app the 48px button is the `large` step of three: see [Product UI](#product-ui).

### Text link

Inherits the text colour, 17px, underlined by a 1px `control-border` bottom border. The trailing arrow (`↗`) moves `translate(3px, -3px)` on hover over 0.4s `cubic-bezier(0.2, 0.8, 0.2, 1)`.

### Cards

| Property | Dark | Light |
|----------|------|-------|
| Background | `#191919` | `#F6F5F2` |
| Text | `#E8E8E8` | `#161616` |
| Border | 1px solid `#4A4A4A` | 1px solid `#AAAAAA` |
| Radius | 0 | 0 |
| Padding | 22px | 22px |

Square corners, no resting shadow. News cards scroll horizontally with scroll snap; event cards carry a real event image.

### Navigation

14px Inter, regular weight, at 0.65 opacity at rest and full opacity on hover. The current item is `text-strong` at full opacity with a 6px square in `currentColor` before the label, and `aria-current` set. On mobile the nav collapses behind a "Menu" outline button.

### Select

| Property | Dark | Light |
|----------|------|-------|
| Background | `#080808` (`background`) | `#FAF9F6` |
| Text | `#D3D3D3` (`text-primary`) | `#181818` |
| Border | 1px solid `#737373` (`control-border`) | 1px solid `#777777` |
| Hover | border to `#B3B3B3` (`text-secondary`) | border to `#4D4D4D` |
| Radius | 0 | 0 |
| Arrow | 12×6px chevron, 1.5px strokes, `currentColor`, 14px from the right border | same |

Square, like cards and the inputs in sqrHQ and sqrMEDIA (sqrdao.com has no form controls to follow). The native OS arrow is heavy and sits against the border, so turn it off and draw the chevron from two gradients in `currentColor`; it follows the theme and works in every engine. Focus as in [Focus](#focus).

```css
select {
  appearance: none;
  padding-right: 36px;
  cursor: pointer;
  background-color: var(--component-select-background);
  background-image:
    linear-gradient(45deg, transparent calc(50% - .75px), currentColor calc(50% - .75px) calc(50% + .75px), transparent calc(50% + .75px)),
    linear-gradient(-45deg, transparent calc(50% - .75px), currentColor calc(50% - .75px) calc(50% + .75px), transparent calc(50% + .75px));
  background-size: 6px 6px;
  background-position: right 20px center, right 14px center;
  background-repeat: no-repeat;
}
select option { background-color: var(--color-background); color: var(--color-text-primary); }
```

Set the fill with `background-color`: the `background` shorthand resets `background-image` and drops the chevron. `appearance: base-select` (Chrome 135+, Safari 27, not Firefox) can later style the open list too, but it is optional; the rule above is the baseline.

### Focus

`outline: 2px solid var(--color-focus-ring)` with a 4px offset on `:focus-visible`: white on dark, `#181818` on light. Never remove it.

### Hero (homepage only)

The homepage hero pairs the "BUIDL Web3 from Vietnam" headline and body with a looping spiral of real event photos to the right: unframed, uncropped, slowing on hover, with an unframed "Our Events" switch. Preserve this only when working on that hero; it is not a default for other surfaces.

---

## Product UI

sqrdao.com is a marketing site, so everything above is written for one large button and a few controls. A signed-in app (YouAI, sqrHQ, sqrMEDIA) is dense: toolbars, tables, filters, drawers. This section is the shared rulebook for those apps; where it differs from [Components](#components), the app follows this section and the website follows Components. It also wins over an app's own notes, such as [youai/DESIGN.md](youai/DESIGN.md), until those are updated (YouAI: sqrDAO/YouAI#490).

### Control sizes

| Step | Height | Text | Use |
|------|--------|------|-----|
| Compact | 32px | 13px | Toolbars, table rows, filters (`control.heightCompact`) |
| Default | 40px | 14px | Forms, dialogs, most buttons (`control.height`) |
| Large | 48px | 16px | Landing and sign-in calls to action; the website button (`control.heightLarge`) |

The three heights apply to buttons, inputs, selects and tabs, so controls in one row line up. Set them as `min-height` so wrapped text can grow the control. Chips are 24px.

- **Square and flat.** Inputs, selects, chips, tabs, menus, dialogs and drawers have no radius. Buttons keep the 4px radius from Components. No shadow, glow, blur or gradient on any of them; planes are separated by a 1px border.
- **12px is the floor.** No text in a product UI is smaller, including chips, captions and table heads (`control.minFontSize`).
- **Sentence case** for buttons, tabs and chips. Uppercase stays the short label role from [Typography](#typography).

### Hover and selected fills

`control-hover-bg` is `#303030` in dark and `#E4E0D6` in light. It is the one fill for **hover and selected** on **transparent** controls: outline and inline buttons, tabs, menu items, list and table rows, toggle chips. The primary button does not use it; it keeps `control-hover`.

- **Text and border move too.** On the fill, text goes to `text-strong`, and a `control-border` goes to `text-strong`: `#737373` on `#303030` is 2.8:1, under the 3:1 a UI component needs.
- **Selected is more than a fill.** A selected row you are also hovering looks the same as a hover, so selected needs a visible cue that hover never shows, plus `aria-pressed`, `aria-selected` or `aria-current`: tabs a 2px indicator, menu items and rows a 2px strong-colour bar on the leading edge or a checkmark, toggle chips a checkmark, selectable cards a checked control or label. Strong text alone is not enough, since hover has it too.
- **Put it on `background` or a card.** `#303030` is 1.2:1 against `surface`, and in light `#E4E0D6` is the `section-alt` colour and 1.1:1 against `surface`. On those planes the fill disappears, so rely on strong text and the border change there.

### Chips, tabs, dialogs, focus

| Component | Rule |
|-----------|------|
| Chip | Square, 24px, 12px text. Default: `surface` fill. Outlined: 1px `control-border`, secondary text. Toggle chip, selected: `control-hover-bg`, strong text, a checkmark, `aria-pressed`. Semantic chips keep their 700 fill with a text label |
| Tabs | 40px, 14px, sentence case. Hover: `control-hover-bg`. Selected: strong text and a 2px strong-colour indicator; `role="tab"` with `aria-selected` |
| Dialog, drawer | Square, `card` background, 1px card border, 24px padding, no shadow, glow or blur. Scrim `rgba(0, 0, 0, 0.6)` (`dialog.scrim`). Footer buttons are the 40px default. Escape closes it and focus moves inside |
| Focus | As in [Focus](#focus): 2px ring, 4px outside. Where a parent clips the ring (tabs, menu rows, list rows, card action areas) draw it 2px inside with `outline-offset: -2px` (`focus.insetOffset`). Never removed |

---

## Imagery and composition

- Treat each standalone graphic as the strongest hero section of a landing page: one clear message, one deliberate focal point, and room for both to breathe.
- Start from the real message, audience and assets. Use approved names, facts and copy. If a name or detail is missing, leave room for it or make a reusable template; do not invent specifics.
- When the content has verified figures, make them prominent and label what they mean and when they were measured. Do not add counts, sequence numbers, folios or labels to fill space.
- Use authentic community, event and team photography when imagery serves the message. Keep source ratios. No stock or generated imagery, fake interface fragments, arbitrary gradients, glow, glass effects or decorative badges unless the source or the request calls for them.
- Use rules only to separate distinct content or support navigation; leave them out where spacing already shows the structure.
- Avoid repeated template structures: a welcome post, an event announcement, a team profile and a deck slide can share assets without sharing the same headline arrangement, footer or motif.

### Social graphics

- With a person: align the portrait to the same grid as the text. Make the headline heavier when it is the focal point; keep name and role clearly legible. Anchor a plain black content card to the bottom edge, with the portrait sharing its bottom baseline. The card can hold name, role, body and CTA. A small solid white square before body copy is allowed when useful.
- Dither: for static posts, use [`assets/sqrdao/bg-dither.png`](assets/sqrdao/bg-dither.png). Keep its proportions and pixel edges, crop to fit, and render it at about 20% opacity behind a solid black content card, without a soft dark overlay. For motion posts, the website footer's Bayer-dither wave is available. Always deliver a readable still frame too.

### Decks (sqrDeck)

- 16:9 canvas, dark (`#080808`) or light (`#FAF9F6`), Inter throughout.
- Match the amount of text, imagery and data to each slide's purpose. The deck sometimes splits headline and supporting copy across the canvas; vary composition to suit the content.
- The small bottom-left credit and the large bottom-right section cue appear in the current deck but are not mandatory on every slide.
- Reference slides: [`assets/sqrdeck/`](assets/sqrdeck/) holds all 18 in both themes (`dark-01.webp` to `light-18.webp`).

---

## Motion

| Use | Value |
|-----|-------|
| General transform easing | `cubic-bezier(0.16, 1, 0.3, 1)`, 0.6s to 0.7s |
| Link arrow | 0.4s `cubic-bezier(0.2, 0.8, 0.2, 1)` |
| Deck slide change | 0.7s `cubic-bezier(0.76, 0, 0.24, 1)` |
| Colour changes on controls | 160ms ease |

Add motion only when it helps explain or navigate a real interaction. Animate `transform` and `opacity`, not layout properties. Honour `prefers-reduced-motion: reduce` everywhere: stop loops (hero spiral, marquee, dither wave) and drop transitions.

---

## Accessibility

- Visible `:focus-visible` ring on every interactive element (see Focus).
- Skip link as the first focusable element.
- Semantic landmarks (`header`, `nav`, `main`, `section`, `footer`); `aria-current` on the current nav item; `aria-label` on icon-only buttons.
- Never use colour as the only signal; the BUIDL accents always travel with the sub-brand's name or mark.
- All contrast pairs above are computed; anything new must clear 4.5:1 for text and 3:1 for UI components.

---

## Tokens

`tokens/sqrdao.css` carries every value on this page as custom properties, with a `[data-theme="light"]` block that re-points everything theme-dependent (colours, button, outline, link, card, select, control, chip, dialog and focus). Import it rather than transcribing hexes. See [`tokens/README.md`](tokens/README.md).

```css
@import "tokens/sqrdao.css";
body { background: var(--color-background); color: var(--color-text-primary); font-family: var(--font-body-font-family); }
.button { background: var(--component-button-background); color: var(--component-button-color); border-radius: var(--component-button-radius); }
.button:hover { background: var(--component-button-hover-background); }
:focus-visible { outline: var(--component-focus-outline); outline-offset: var(--component-focus-outline-offset); }
.sqrai-cta { background: var(--color-accent-sqrai); color: var(--color-on-accent); }
```

### Retired in v2.0.0

**Deprecated aliases.** So that sites importing `tokens/sqrdao.css` keep rendering while they migrate, these v1.3 names are still emitted, with their v1.3 values, and are removed in v3.0.0: `--color-accent`, `--color-accent-hover`, `--color-gold-ink`, `--color-accent-tint` (light), `--secondary-accent-*`, and `--color-border` / `--color-surface-alt` (now aliases of `--color-line` / `--color-section-alt`). The spacing scale keeps its v1.3 names and values. Do not use any of these in new work.

Two kept names **change value** in v2, by design: `--color-background` (`#0A0A0A` to `#080808`) and `--color-text-primary` (`#FFFFFF` to `#D3D3D3`), plus `--color-surface` and `--color-on-accent` below. A v1.3 page that imports the tokens will pick these up. For a page that must not change at all, pin to the `v1.3.0` tag.

| v1.3 token or rule | v2.0 replacement |
|--------------------|------------------|
| `--color-background` `#0A0A0A` | `#080808` (`#0A0A0A` survives as `--color-section-alt`) |
| `--color-surface` `#1A1A1A`, `--color-surface-alt` `#181818` | `--color-surface` `#222222`, `--color-shape` `#1B1B1B`, cards `#191919` |
| `--color-border` `#222222` | `--color-line` `#383838` (decorative) and `--color-control-border` `#737373` (UI) |
| `--color-text-primary` `#FFFFFF` | `#D3D3D3`; white is `--color-text-strong` |
| `--color-accent` `#FFC700` (buttons, links, highlights) | Monochrome controls: `--color-control-fill` / `--color-control-ink`; gold kept as `--color-brand-gold` for marks only |
| `--color-accent-hover`, `--color-gold-ink`, `--color-accent-tint` | Deprecated aliases until v3.0.0. Use `--component-button-hover-background` and the text colours |
| `--color-on-accent` `#181818` (ink on gold) | `#111111`, ink on any BUIDL accent fill |
| `--secondary-accent-*` (teal) | Deprecated alias until v3.0.0. Use a BUIDL accent when a story owns one, otherwise stay neutral |
| Instrument Sans | Inter |
| IBM Plex Mono uppercase gold labels | Inter 14px regular eyebrow, `0.05em` tracking, neutral colour |
| Card radius 16px, gold hover lift and accent stripe | Square cards, flat, no hover lift |
| Button radius 8px, weight 700, gold fill | Radius 4px, weight 400, monochrome fill |
| `focus` `2px solid #FFC700` | `2px solid #FFFFFF` dark / `#181818` light, offset 4px |
| MUI breakpoints (600/900/1200/1536 minimums) | Website max-width steps 420/760/900/1100 (`--breakpoint-xs` to `-xl` are gone) |

Sites still on v1.3 keep working with their own copies; migrate them surface by surface. The v1.3 document and tokens are tagged `v1.3.0`.

---

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Keep surfaces monochrome; let content bring colour | Use gold, teal or any accent as decoration |
| Use `#D3D3D3` for headlines and body on dark | Set everything in pure white |
| Use monochrome controls with the 4px radius | Bring back gold buttons or 8px/16px rounding |
| Use a BUIDL accent only where that sub-brand is the story, with `#111111` ink | Put white text on `#DA94FF`, `#FFD800` or `#A4FB0E` |
| Use the official mark from the brand kit | Draw pixel clusters, faux marks or square patterns as a stand-in |
| Default to regular weight and sentence case | Make headlines, labels or buttons bold or all caps by habit |
| Use real photos at their source ratio | Use stock, generated imagery, glow, glass or arbitrary gradients |
| Read values from `tokens/sqrdao.css` | Hand-copy hexes from this page or from the website's stylesheet |
| Move surfaces, lines, cards and controls together when going light | Swap only the text colour |
| Respect `prefers-reduced-motion` | Run loops and transitions unconditionally |
| Load Inter as a variable font | Ship Neue Haas or SF Pro files |
