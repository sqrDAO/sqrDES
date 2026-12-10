# Brand Assets

## sqrDAO brand kit (`assets/sqrdao/`)

Every logo on [sqrdao.com/brand-kit](https://www.sqrdao.com/brand-kit) is mirrored in `assets/sqrdao/logos/`, as SVG and PNG: sqrDAO, sqrFUND, sqrAI, sqrVOICE, sqrNODE, sqrBUIDL and Web3 Builders' Summit. Names follow `<brand>-<layout>-<ink>`; **the colour in the name is the ink**, so `*-black` goes on light backgrounds and `*-white` on dark. The full list and usage rules are in [BRAND-KIT.md](../BRAND-KIT.md).

The same folder also holds `sqrhq-*` and `sqrmedia-*` (horizontal and vertical, black and white ink, SVG and PNG). These two were drawn in sqrDES (approved 2026-12-10) for internal products and are not on the public brand-kit page; see [BRAND-KIT.md](../BRAND-KIT.md#logo-files).

`assets/sqrdao/` also holds `sqrdao-wordmark-white.svg` (the website's wide pixel wordmark) and `bg-dither.png` (the dither background for social posts).

## sqrDeck (`assets/sqrdeck/`)

Snapshots of all 18 sqrDeck slides in both themes (`dark-01.webp` to `dark-18.webp`, `light-01.webp` to `light-18.webp`), 16:9. They are composition references for decks and static graphics, not templates to copy text from. The live deck is at [sqrdao.com/sqrdeck](https://www.sqrdao.com/sqrdeck/).

## Fonts

No font files are committed. The core system uses Inter (SIL Open Font License; load it from `@fontsource-variable/inter` or Google Fonts). Neue Haas Grotesk and SF Pro appear in older sqrDAO material but are licensed fonts that must not be redistributed.

## Sub-brand systems

Two sub-brand systems ship canonical files in-repo. Use these directly rather than redrawing:

| Sub-brand | Location | Files |
|-----------|----------|-------|
| Da Nang Blockchain Hub | `assets/danang-hub/logos/` | `Main_Dark.svg`, `Main_Light.svg`, `Mono_Dark.svg`, `Mono_Light.svg`. **The name is the ink, not the canvas:** `*_Dark.svg` is near-black `#231F20` ink for cream/white backgrounds, `*_Light.svg` is cream `#FFF2DD` ink for dark backgrounds. The sqrDAO brand kit names its files by ink too (`*-black`, `*-white`), so the two conventions agree. |
| EMpower Founders Residency | `empower-residency/public/brand/` | `logo-a.svg` (full lockup), `topo-lines.svg` (decorative, `stroke="currentColor"`). Other variants are still pending — see [empower-residency/TODO-assets.md](../empower-residency/TODO-assets.md) |

Raw Figma exports are kept out of git and out of any served directory; see `empower-residency/design-source/README.md`.

Logo usage rules (clear space, no modification, no conflicting backgrounds) are in [BRAND-KIT.md](../BRAND-KIT.md).
