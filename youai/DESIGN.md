---
design-system: "YouAI"
version: "3.0.0"
extends: "sqrDAO 2.1.0 (sqrDES, tokens/sqrdao.css)"
note: "v3 moves YouAI onto sqrDAO v2. YouAI no longer has its own palette or typefaces: colours, type and component values are the sqrDAO tokens, vendored in src/styles/sqrdao-tokens.css. This file records only how a product UI applies them."
---

# YouAI Design System v3 — YouAI on sqrDAO v2

YouAI is a personal assistant that lives in the cloud, powered by OpenClaw and always on.

v3 retires "Precision Gold" (gold `#FFC700`, Instrument Sans, uppercase IBM Plex Mono
chrome). YouAI now follows **sqrDAO v2**, the monochrome system of sqrdao.com, sqrHQ and
sqrMEDIA: a `#080808` canvas, Inter, monochrome controls, square flat surfaces. The source
of truth is [sqrDES](https://github.com/sqrDAO/sqrDES) (`DESIGN.md`); read that document for
the rules. This one covers what a dense product interface adds or decides.

| Concern | File |
|---------|------|
| sqrDAO tokens (vendored, do not edit) | `src/styles/sqrdao-tokens.css` |
| YouAI roles (`--youai-*`) pointing at the tokens | `src/styles/shared-variables.css` |
| MUI theme: palette, type scale, component overrides | `src/theme/theme.ts` |
| Guard that the theme matches the tokens | `src/theme/theme.test.ts` |
| Canvas, scrollbar, motion | `src/index.css` |
| Block wordmark lockup | `src/components/brand/BlockWordmark.tsx` |

**Never write a hex in a component.** In CSS read a `--youai-*` role or a token; in MUI
`sx` use a palette key (`text.secondary`, `divider`, `background.elevation2`) or a
`var(--youai-*)`. `theme.ts` is the only place that holds literal colours, because MUI
builds its palette from them; `theme.test.ts` fails if its `TOKENS`, accent or semantic
colours drift from the token file.

To update the tokens, copy `tokens/sqrdao.css` from sqrDES over `sqrdao-tokens.css`
(keep the header comment), update `TOKENS` in `theme.ts`, and run the tests.

---

## What changed from v2.0.0 "Precision Gold"

| Concern | v2.0.0 | v3.0.0 |
|---------|--------|--------|
| Accent | Gold `#FFC700` on buttons, links, focus, stripes | Monochrome controls. One accent, sqrAI `#A4FB0E`, as a rare fill |
| Second accent | Teal `#3F7A6E` | None. `secondary` in the MUI palette is neutral grey |
| Canvas / surface | `#0A0A0A` / `#1A1A1A` on `#222222` | `#080808` / cards `#191919` on `#4A4A4A`, lines `#383838` |
| Text | `#FFFFFF` | `#D3D3D3`; white is "strong" text only |
| Type | Instrument Sans + IBM Plex Mono chrome | Inter for everything; JetBrains Mono for code |
| Buttons | Mono, uppercase, weight 600, gold | Inter 400, sentence case, `#EEEEEC` fill, `#111111` ink |
| Radius | 4 / 6 / 8px | Buttons 4px; cards, inputs, dialogs, chips, menus 0 |
| Cards | 2px gold left stripe, gold hover border and glow | Flat, 1px border, no stripe, no hover effect |
| Texture | Gold dot-grid canvas, dialog glow, blurred overlay | None |
| Focus | 2px gold, 2px offset | 2px focus-ring token, 4px offset |

---

## Colors

All values are in `src/styles/sqrdao-tokens.css`. Roles used most:

| Role | Token | Dark | Use in YouAI |
|------|-------|------|--------------|
| Canvas | `--color-background` | `#080808` | Page, app bar, drawer, inputs |
| Card | `--component-card-background` | `#191919` | Cards, dialogs, menus, toasts (`background.paper`) |
| Inset | `--color-shape`, `--color-surface` | `#1B1B1B`, `#222222` | `background.elevation1`, `elevation2`; inset panels, default chips |
| Hover / selected | `--color-control-hover-bg` | `#303030` | Hover and selected fill on transparent controls (`action.hover`, `--youai-bg-hover`) |
| Line | `--color-line` | `#383838` | Dividers, table rows (decorative, 1.7:1) |
| Control border | `--color-control-border` | `#737373` | Inputs, outline buttons, chips, anything clickable (4.2:1) |
| Text | `--color-text-primary` | `#D3D3D3` | Headings and body |
| Strong text | `--color-text-strong` | `#FFFFFF` | Current tab, selected item, hover |
| Secondary text | `--color-text-secondary` | `#B3B3B3` | Captions, labels, metadata |
| Control | `--color-control-fill` / `-ink` | `#EEEEEC` / `#111111` | Primary buttons (`primary.main` / `contrastText`) |
| Accent | `--color-accent-sqrai` / `--color-on-accent` | `#A4FB0E` / `#111111` | See below |

There is no "muted" third text step: v2 has two text colours, and the old `#666666`
metadata colour failed AA. Metadata is secondary text.

### The sqrAI accent

YouAI is a sqrAI product, so `#A4FB0E` is its one colour. It is **a fill with `#111111`
ink**, never text on the page (it is 1.2:1 on the light ground) and never chrome: not
buttons, links, focus rings, borders or icons. At most one or two uses per screen, each
with a content reason. Today it appears once: behind the key phrase of the landing hero.
In CSS use `--youai-accent` with `--youai-on-accent`; in TS, `ACCENT` and `ON_ACCENT`.

### Agent status

Status uses the semantic colours, unchanged from sqrDAO: 700 shades are fills, the 300
shades are text on dark (`STATUS_TEXT` in `theme.ts`), the 900/700 shades text on light.
A status is always a dot **and** a text label (`TwinStatusLabel`), never colour alone.

---

## Typography

Inter (variable, 400 to 700) for everything, loaded from Google Fonts in `index.html`.
JetBrains Mono only for code, IDs, tokens and raw agent output.

| MUI variant | Size | Weight | Tracking |
|-------------|------|--------|----------|
| `h1` | `clamp(2.375rem, 5.5vw, 4.75rem)` | 600 | -0.04em |
| `h2` | `clamp(1.625rem, 3vw, 2.375rem)` | 600 | -0.04em |
| `h3` | 1.625rem | 600 | -0.03em |
| `h4`–`h6` | 1.1875 / 1.0625 / 1rem | 600 | -0.02em |
| `body1` / `body2` | 1rem / 0.875rem | 400 | -0.015em |
| `overline` (eyebrow) | 0.75rem, uppercase | 400 | 0.05em |
| `caption` | 0.75rem | 400 | 0 |
| `button` | 0.875rem | 400 | -0.015em |

- Regular weight and sentence case are the default. 600 for headings; 700 only for the
  landing hero line.
- Uppercase is for the short label role only: an eyebrow, a table head, a status label.
  Buttons, tabs, chips, tooltips and placeholders are sentence case.
- Headings are `#D3D3D3`, not white.

---

## Components

| Component | Rule |
|-----------|------|
| Button, primary | `variant="contained"`: control fill and ink, 4px radius, no shadow. Hover `#D3D3D1`, active `#BDBDBB` |
| Button, outline | `variant="outlined"` or `variant="quiet"`: transparent, control border; hover fills with `control-hover-bg` and moves border and text to strong |
| Button, inline | `variant="text"`: secondary text, `control-hover-bg` fill on hover |
| Button sizes | `large` 48px / 16px (the sqrDAO website button), default 40px / 14px, `small` 32px / 13px |
| Card, Paper | Square, flat, 1px border. No accent stripe, no hover border, no glow |
| Selectable card | `selectableCardSx`: strong border and `control-hover-bg` fill when selected; the card also shows a checkmark or checked control |
| Input, Select | Square, canvas fill, control border, 40px / 14px (`size="small"` 32px / 13px); hover border is secondary text; focus is a 2px focus-ring border. The floating label shrinks to exactly 12px. On iOS the typed text is 16px, or Safari zooms the page on focus |
| Chip | Square, 24px, 12px text. Default: surface fill. Outlined: control border, secondary text. Semantic colours keep their fills. Toggle chip, selected: `control-hover-bg`, strong text, a checkmark, `aria-pressed` |
| Toggle button | 40px (`small` 32px); hover and selected are `control-hover-bg`; selected adds a 2px strong bar at the bottom |
| Menu item, row | Hover and selected are `control-hover-bg` with strong text; a selected menu item adds a 2px strong bar on the left |
| Tabs | 40px, sentence case, 14px; hover is `control-hover-bg`; selected tab is strong text with a 2px strong indicator. Twin configuration tabs are 52px: they reserve a second line for "Edited" / "Needs input" |
| Dialog | Square, card border, plain `rgba(0, 0, 0, 0.6)` scrim in both themes (drawers too). No glow, no blur |
| Link | Inherits the text colour, underlined in the control border; strong on hover |
| Focus | `2px solid` focus-ring token on every interactive element, 4px outside; drawn 2px inside for tabs, menu rows and card action areas, whose parents clip. Never removed |

---

## Product decisions (where the website has no rule)

sqrDAO v2 is written from a marketing site. A dense product UI needs a few things it does
not specify; each is a deliberate choice, built only from existing tokens:

- **Button density.** The site has one 48px button. YouAI keeps it as `size="large"`
  (landing CTAs, auth forms) and uses 40px and 32px steps in toolbars and tables.
- **Breakpoints.** MUI's minimum-width breakpoints (600 / 900 / 1200 / 1536) stay; the
  site's max-width steps describe its own layouts.
- **Hover and selected fills, dialogs, chips, tabs.** Not decided here: sqrDES defines them
  under [*Product UI*](https://github.com/sqrDAO/sqrDES/blob/main/DESIGN.md#product-ui).
  Follow sqrDES; `frontend/src/styles/sqrdao-tokens.css`
  is its vendored copy.
- **Tooltips, menus.** Not in the sqrDAO document; they follow the card and select rules
  (square, flat, control border).
- **Text sizes below 14px.** 12px is the floor, for labels and captions.

---

## Motion

Colour changes on controls: 160ms ease. Nothing lifts, glows or pulses. The landing page
keeps one entrance animation on the example card and a scroll reveal, both `opacity` and
`translate` only, and both off under `prefers-reduced-motion: reduce`.

---

## Light mode

Users pick Light, Dark (the default) or System. `sqrdao-tokens.css` re-points every colour,
card, control and focus value under `[data-theme="light"]`, and `createAppTheme('light')`
builds the matching MUI theme. `ThemeModeProvider` (`src/contexts/ThemeModeContext.tsx`)
drives both from one piece of state; read or change it only through `useThemeMode()`. Do not
key either half off `prefers-color-scheme` alone: the two would disagree.

In light mode `warning.main` is the text shade `#666600`, because the 700 fill is only 2.8:1
on the light card.

---

## Do's and Don'ts

| Do | Don't |
|----|-------|
| Read colours from tokens, roles or palette keys | Write a hex, or `rgba(255, 199, 0, …)`, in a component |
| Keep controls monochrome | Bring back gold, teal or any accent on buttons, links or focus |
| Use the sqrAI accent as a fill with `#111111` ink, rarely | Use it as text, a border, an icon colour or decoration |
| Keep cards, inputs, dialogs and chips square | Round anything except buttons (4px) |
| Separate planes with a 1px border | Add stripes, shadows, glows, gradients, blur or a dot-grid |
| Use sentence case and regular weight | Uppercase or bold buttons, tabs and chips by habit |
| Pair every status colour with a text label | Signal state by colour alone |
| Use `#D3D3D3` for headings and body | Set everything in pure white |
