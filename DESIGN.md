---
name: Centerstone
description: Design system for Centerstone apps and AI tools (behavioral health). Source of truth is tokens.json in the Centerstone design system.
colors:
  brand-teal: "#367689"
  brand-teal-deep: "#2c6272"
  brand-sage: "#55a49c"
  brand-sky: "#88c0d0"
  brand-mist: "#e0eeef"
  brand-gold: "#f4b753"
  brand-charcoal: "#414142"
  brand-rust: "#c45627"
  bg: "#f6f9f9"
  surface: "#ffffff"
  surface-raised: "#ffffff"
  surface-sunken: "#eaf2f3"
  border: "#d3e0e2"
  border-strong: "#6f878d"
  text: "#23343a"
  text-muted: "#5b6b70"
  link: "#2c6272"
  primary: "#367689"
  primary-hover: "#2c6272"
  on-primary: "#ffffff"
  primary-subtle: "#e0eeef"
  on-primary-subtle: "#1f4f5c"
  accent: "#f4b753"
  accent-hover: "#e9a537"
  on-accent: "#414142"
  focus-ring: "#2c6272"
  success: "#2b7155"
  success-subtle: "#e3f2ea"
  warning: "#8a5a00"
  warning-subtle: "#fdf3e1"
  danger: "#b04a1f"
  danger-subtle: "#fbe9e1"
  on-danger: "#ffffff"
  ai: "#2a6f69"
  ai-subtle: "#e6f3f1"
colors-dark:
  bg: "#121a1d"
  surface: "#182327"
  surface-raised: "#1d2a2f"
  surface-sunken: "#0e1517"
  border: "#2c3d43"
  border-strong: "#56747b"
  text: "#e8f0f1"
  text-muted: "#a9babe"
  link: "#9bcfdc"
  primary: "#74b8c9"
  primary-hover: "#9bcfdc"
  on-primary: "#0f2a31"
  primary-subtle: "#1b3138"
  on-primary-subtle: "#cfe8ee"
  accent-hover: "#f7c877"
  focus-ring: "#f4b753"
  success: "#6cc59b"
  success-subtle: "#15302a"
  warning: "#f4b753"
  warning-subtle: "#33290f"
  danger: "#f08a5d"
  danger-subtle: "#3a1f15"
  on-danger: "#2a1209"
  ai: "#7cc2b9"
  ai-subtle: "#15302d"
typography:
  display-xl:
    fontFamily: Lexend
    fontSize: 56px
    lineHeight: 60px
    fontWeight: 600
    letterSpacing: -0.02em
  display:
    fontFamily: Lexend
    fontSize: 44px
    lineHeight: 50px
    fontWeight: 600
    letterSpacing: -0.015em
  heading-1:
    fontFamily: Lexend
    fontSize: 32px
    lineHeight: 40px
    fontWeight: 600
    letterSpacing: -0.01em
  heading-2:
    fontFamily: Lexend
    fontSize: 24px
    lineHeight: 32px
    fontWeight: 500
  heading-3:
    fontFamily: Lexend
    fontSize: 20px
    lineHeight: 28px
    fontWeight: 500
  body-lg:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 18px
    lineHeight: 28px
    fontWeight: 400
  body:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 16px
    lineHeight: 24px
    fontWeight: 400
  body-sm:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 14px
    lineHeight: 20px
    fontWeight: 400
  label:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 14px
    lineHeight: 20px
    fontWeight: 600
  caption:
    fontFamily: Atkinson Hyperlegible Next
    fontSize: 12px
    lineHeight: 16px
    fontWeight: 600
    letterSpacing: 0.02em
  code:
    fontFamily: Atkinson Hyperlegible Mono
    fontSize: 14px
    lineHeight: 20px
    fontWeight: 400
rounded:
  sm: 4px
  md: 8px
  lg: 16px
  full: 999px
spacing:
  1: 4px
  2: 8px
  3: 12px
  4: 16px
  5: 24px
  6: 32px
  7: 48px
  8: 64px
  9: 96px
---

# Design (Impeccable DESIGN.md)

Copy this file to the root of a Centerstone app repo as `DESIGN.md`. The frontmatter above holds the tokens (light theme, then `colors-dark` overrides); the CSS source is `tokens.css` plus `components/bundle.css` from the Centerstone design system. Run `/impeccable document` after you extend it so the two stay in sync.

## Visual direction

Warm, grounded, quietly confident: a neighbor, not a hospital. Teal carries the interface; gold appears only where someone needs help or can give it; lots of calm, teal-tinted neutral space; generous type built for legibility (Lexend headings, Atkinson Hyperlegible Next body).

## Colors

- Interface: `primary` teal on `bg`/`surface`; `text` and `text-muted` for copy; `border` hairlines, `border-strong` for control edges.
- One gold `accent` element per screen, always with charcoal `on-accent` text.
- AI content: `ai` / `ai-subtle`. Status: `success`, `warning`, `danger` + `*-subtle`, each with icon and word.
- All text pairs meet WCAG AA (4.5:1) in light and dark themes; controls and focus rings meet 3:1.

## Typography

Display and headings in Lexend (`display-xl` 56/60 … `heading-3` 20/28). Body 16/24 Atkinson Hyperlegible Next; `body-sm` 14/20 for metadata; `label` 14/20 semibold; `caption` 12/16 for badges; `code` in Atkinson Hyperlegible Mono. Sentence case everywhere. Max line length 68ch.

## Components

`cs-btn` (primary, accent, secondary, ghost, danger; 44px, 4px radius), `cs-field`/`cs-input`, `cs-alert`, `cs-badge`, `cs-card`, `cs-crisis` (988, required in AI/intake), `cs-ai-label`, `cs-chat`/`cs-msg`, `cs-composer`. See each component's README in the design system.

## Rules

- Do: one primary action per region; group with space before borders; label every AI output; keep crisis help visible; 2px `focus-ring` on every focusable element; respect `prefers-reduced-motion`.
- Don't: Inter/Roboto/Arial as the UI face; pure black/white/gray; purple-blue gradients or gradient text; cards in cards; colored left-border cards; bounce/elastic easing; emoji in UI; gray text on colored grounds; icon tiles above headings.
