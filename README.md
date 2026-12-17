# sqrDAO Design Guidelines

Central design guideline for the sqrDAO ecosystem. Use this repo as the single source of truth for colors, typography, components, and brand assets across all sqrDAO projects.

**Official brand assets:** [sqrdao.com/brand-kit](https://www.sqrdao.com/brand-kit)

---

## Quick Reference

sqrDAO v2.0: monochrome, following the current website and sqrDeck. Dark is the default; light is a warm variant.

| Token | Dark | Light | Usage |
|-------|------|-------|-------|
| Background | `#080808` | `#FAF9F6` | Page background |
| Primary Text | `#D3D3D3` | `#181818` | Headlines, body |
| Secondary Text | `#B3B3B3` | `#4D4D4D` | Captions, metadata |
| Surface | `#222222` | `#EEEAE3` | Panels |
| Line | `#383838` | `#D5D0C6` | Rules, dividers |
| Button fill / ink | `#EEEEEC` / `#111111` | `#181818` / `#FFFFFF` | Primary controls, radius 4px |
| Focus ring | `#FFFFFF` | `#181818` | `:focus-visible` |

**BUIDL Stack accents** (only where that sub-brand is the story, `#111111` ink): sqrNODE `#DA94FF`, sqrBUIDL `#FFD800`, sqrAI `#A4FB0E`.

**Typography:** Inter (everything), JetBrains Mono (code)

Moving from v1.3 (gold accent, Instrument Sans)? See [Retired in v2.0.0](DESIGN.md#retired-in-v200).

---

## Documentation

| Document | Description |
|----------|-------------|
| [BRAND-KIT.md](BRAND-KIT.md) | Brand assets, logo usage, sub-brands, Do/Don't guidelines |
| [DESIGN.md](DESIGN.md) | sqrDAO full design reference: colors, typography, layout, components, imagery, decks, social, motion |
| [youai/DESIGN.md](youai/DESIGN.md) | YouAI on sqrDAO v2: no palette or tokens of its own, only how its product UI applies the sqrDAO system (copied from YouAI's `frontend/DESIGN.md`, which is the source of truth) |
| [danang-hub/DESIGN.md](danang-hub/DESIGN.md) | Da Nang Blockchain Hub design system |
| [empower-residency/DESIGN.md](empower-residency/DESIGN.md) | EMpower Residency design system: fully funded founder residency in Da Nang with mentorship, investor demo day, and content production |
| [summit/DESIGN.md](summit/DESIGN.md) | Web3 Builders' Summit (LFBUIDL) design system |

---

## Design tokens

Do not transcribe hexes out of these docs. Every system's palette, type, spacing, breakpoints
and component values are generated into [`tokens/`](tokens/) as JSON and CSS custom properties,
straight from each `DESIGN.md`'s frontmatter.

```css
@import "tokens/sqrdao.css";
.cta { background: var(--component-button-background); color: var(--component-button-color); }
.sqrai-cta { background: var(--color-accent-sqrai); color: var(--color-on-accent); }
```

See [tokens/README.md](tokens/README.md) for naming conventions and the full file list.

---

## Build

The docs are the source of truth; `tokens/` and the Claude skill bundle are both generated
from them.

| Command | What it does |
|---------|--------------|
| `python3 tools/build_tokens.py` | Regenerate `tokens/` from the DESIGN.md frontmatter |
| `python3 tools/build_tokens.py --check` | Fail if `tokens/` is stale |
| `tools/build_skill.sh` | Build `dist/sqrdao-design.skill` from the docs, assets and tokens |
| `tools/build_skill.sh --check` | Fail if the built bundle no longer matches the repo |

There is no CI in this repo: run both `--check` commands before you open a pull request. They
are what stop the skill bundle and the tokens from drifting away from the docs, which has
happened before.

**After editing any `DESIGN.md`, regenerate both** and commit the results:

```bash
python3 tools/build_tokens.py && tools/build_skill.sh
```

Requires Python 3 with `pyyaml`, and `zip`. `xmllint` is optional (SVG validation is skipped
without it).

---

## Claude skill

[`skill/SKILL.md`](skill/SKILL.md) is the source for the `sqrdao-design` Claude skill. The
built bundle at `dist/sqrdao-design.skill` packages it with all the reference docs, the
in-repo brand assets (sqrDAO brand-kit logos, sqrDeck slides, sub-brand marks), and the
generated tokens. `dist/` is gitignored; build it when you need
to install or share the skill.

---

## Sub-brands

sqrDAO, sqrFUND, sqrAI, sqrVOICE, sqrNODE, sqrBUIDL, Web3 Builders' Summit: logos in [`assets/sqrdao/logos/`](assets/sqrdao/logos/), mirrored from [sqrdao.com/brand-kit](https://www.sqrdao.com/brand-kit). See [BRAND-KIT.md](BRAND-KIT.md).

---

## License

MIT, see [LICENSE](./LICENSE). The MIT license covers the code and documentation; the sqrDAO name and logos are trademarks and are not licensed for reuse.
