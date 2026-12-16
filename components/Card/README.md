A bordered surface that groups one piece of content and at most one action.

**Markup:** `<article class="cs-card">` with `.cs-card__title` (an `h2`/`h3` at the right level), body, optional `.cs-card__meta` and one action. Add `cs-card--interactive` only when the whole card is a link.

**The consumer provides:** a heading, the content, and the container width (cards fill their grid cell).

**Rules (from Impeccable):** don't wrap everything in cards and never nest cards in cards; use spacing and headings to group instead. No colored left-border accents. `surface` + `border` + `shadow-1`, `radius-md`, `space-5` padding.
