# Centerstone design system

Brand tokens, components and agent-ready guidance for apps and AI tools built at Centerstone, based on centerstone.org's brand and the [Impeccable](https://impeccable.style) design framework.

## What's here

| Path | What |
|---|---|
| `BRAND.md` | The brand book: principles, voice, color, type, spacing, motion, accessibility, logo and icon rules |
| `PRODUCT.md`, `DESIGN.md` | Impeccable context files. Copy both to the root of a new app repo |
| `agent-guide.md` | Setup steps, agent rules to paste into `CLAUDE.md` / `AGENTS.md` / Cursor rules, and Impeccable commands mapped to Centerstone rules |
| `tokens.json` | Source of truth for every token (light and dark themes) |
| `tokens.css` | The tokens as CSS custom properties; set `data-theme="dark"` on `<html>` for dark mode |
| `components/bundle.css` | Framework-agnostic `cs-*` component classes (loads Google Fonts) |
| `components/<Name>/` | Each component's guidelines (`README.md`) and a live example (`preview.html`) |
| `exports/tailwind-theme.css` | Tailwind CSS v4 theme mapped to the tokens |
| `assets/Logos/` | Official logo SVGs and usage notes |
| `contrast-report.txt` | WCAG contrast check of every text and control pair in both themes |

## Quick start

```html
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components/bundle.css">
<button class="cs-btn cs-btn--primary">Book appointment</button>
```

Use only `var(--token)` values and `cs-*` classes; never hard-code colors or sizes. Every AI, chat or intake experience must include the `CrisisSupport` (988) block.

Live reference: the Centerstone design system artifact on Claude.
