# Aesthetic Generator

A zero-dependency, single-file web app for generating harmonious color palettes and type pairings. Built for designers, developers, and anyone who needs a polished visual starting point fast.

---

## Overview

Aesthetic Generator produces a complete design theme — five-slot color palette, heading/body font pair, and a live UI mockup — in a single click. Every output is driven by color theory and typography rules, not random chance, so results are consistently usable rather than occasionally lucky.

The entire app ships as one self-contained HTML file with no build step, no dependencies, and no server required.

---

## Features

### Color Engine
- **5 color harmony strategies** — Complementary, Analogous, Triadic, Split-Complementary, Monochromatic
- **5-slot palettes** — Background, Surface, Primary, Accent, Foreground
- **WCAG contrast validation** — automatic contrast ratio checking with pass/warn/fail badges; force-corrects foreground/background pairs that fall below 4.5:1
- **Light & dark mode** — palette is re-derived for both modes from the base hue; Primary and Accent are preserved exactly across modes
- **Per-swatch color picker** — click any swatch to open a floating editor with a native color input, hex field, copy, and reset
- **Global saturation slider** — non-destructive ±50 offset applied as a display layer over the base palette
- **Anchor color** — pin a specific primary hex and the generator builds the whole palette around your color's hue, respecting the active vibe's harmony strategy

### Typography Engine
- **35 curated fonts** across 7 categories: serif, sans-serif, geometric, display, slab, humanist, mono
- **Rule-based pairing** — forbidden same-category pairs; only complementary contrasts are ever generated
- **Hue-aware font scoring** — when an anchor color is set, heading font category is scored against color warmth and saturation (warm hues bias toward serif/display, cool hues toward geometric/mono)

### Vibe System
Eight vibe presets constrain hue ranges, saturation, harmony strategies, dark bias, and font pair pools simultaneously:

| Vibe | Character |
|---|---|
| Any | Unconstrained — full palette |
| Corporate | Muted blues and neutrals, low saturation |
| Playful | High-energy triadic and split-comp |
| Minimal | Monochromatic and analogous, near-neutral |
| Editorial | Literary hues, serif-leaning typography |
| Neon | High saturation, dark bias, vivid complements |
| Earthy | Warm organic hues, analogous harmonies |
| Luxury | Deep jewel tones, low saturation, elegant pairs |

### Section-Level Generation
Generate the whole theme at once, or independently regenerate:
- **Color Palette only** — fonts untouched
- **Type Pairing only** — colors untouched

### Favorites
- Save any theme with a single click
- Each snapshot stores the full state including pre-computed dark *and* light mode color arrays
- Restored favorites highlight in the list so active state is always clear
- Duplicate saves are prevented — the button shows "Saved!" and disables until something changes
- Paginated list (5 per page, newest first) so the panel stays compact regardless of how many are saved
- Persisted to `localStorage` — survives page refreshes and browser restarts

### Export & Sharing
- **CSS Custom Properties**, **Tailwind config**, and **SCSS variables** export formats
- **Shareable URL** — full state encoded into query params; paste the link to restore a theme exactly
- URL updates automatically as you generate and edit, so the browser back button works

### UI/UX Details
- Anchor color widget activates on color picker `change` (commit), not `input` (drag) — no mid-drag generation
- Preview mockup updates live as colors and fonts change
- Keyboard shortcut: `Space` generates a new full theme from anywhere on the page
- Responsive layout — single column on mobile, two-column (palette + preview side-by-side) on wider viewports

---

## Technical Notes

**Single-file architecture** — all HTML, CSS, and JavaScript live in `index.html`. No bundler, no framework, no npm install. Open it in a browser and it works.

**Color math** — all generation operates in HSL space. Harmony strategies are implemented as hue offset functions. Mode switching re-derives background, surface, and foreground from the base hue at appropriate lightness values while preserving primary and accent exactly. The saturation offset composites non-destructively on top of both.

**Font loading** — Google Fonts are loaded on demand per font name via a dynamic `<link>` injection with `font-display: swap`. Only fonts actually in use are ever requested.

**State encoding** — the URL encodes palette colors as compact hex strings, font indexes into the catalog array, harmony key, vibe key, mode, saturation offset, and anchor color. `decodeState()` validates and clamps all values before applying them, so malformed URLs fail gracefully.

**Contrast enforcement** — after palette generation, foreground/background contrast is checked and force-corrected if it falls below 4.5:1 by pushing foreground lightness toward the opposite end of the lightness scale from the background.

---

## Usage

```
# No installation required
open index.html
```

Or serve it statically from any host:

```bash
npx serve .
# or
python3 -m http.server
```

---

## File Structure

```
index.html   # Entire application — ~103 KB, zero dependencies
README.md    # This file
```

---

## Browser Support

Any modern browser with support for CSS custom properties, `fetch`, `navigator.clipboard`, and `localStorage`. Tested in Chrome, Firefox, and Safari.