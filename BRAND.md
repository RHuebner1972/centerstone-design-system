The Centerstone design system is for apps and AI tools built at Centerstone, a nonprofit behavioral health provider. It turns centerstone.org's brand (Centerstone Teal, Gold, Charcoal, the warm "Hey, Neighbor" voice) into tokens, components and rules that people and AI coding agents can build from directly. It follows the Impeccable design framework: `PRODUCT.md` and `DESIGN.md` in this system are drop-in Impeccable context files.

**Agents: start here.** Load `tokens.css` then `components/bundle.css`, use only `var(--token)` values and `cs-` classes, and read the component's `README.md` before using it. For Tailwind projects, import `exports/tailwind-theme.css`. Copy `PRODUCT.md` and `DESIGN.md` to the root of any new app repo so Impeccable commands stay on brand.

## Principles

1. **Calm before clever.** People arrive stressed, sometimes in crisis. Every screen should lower cognitive load: one primary action, plain words, generous space.
2. **Help is always one tap away.** Any AI, intake or screening experience shows `CrisisSupport` (988) and keeps it visible.
3. **Honest AI.** Label every AI output with `AIDisclosure`, show sources, and never present model text as a clinician's words.
4. **Accessible by default.** WCAG 2.2 AA is the floor, not a goal: every text pair in `tokens.json` is checked at 4.5:1 in both themes.
5. **For every kind of person.** Inclusive language, readable type, works on old phones and slow connections.

## Content fundamentals

- **Voice:** warm, direct, neighborly. Speak to the person as "you"; Centerstone is "we". Brand lines to echo: "Your Mind is What Matters", "Hey, Neighbor. We're here for you.", "Mental health matters for everyone."
- **Reading level:** aim for grade 6–8. Short sentences. Explain clinical terms the first time.
- **Casing:** sentence case for everything: titles, buttons, labels ("Save check-in", not "Save Check-In"). All caps only in `caption` badges.
- **Person-first, non-stigmatizing language:** "person with a substance use disorder", never "addict"; "died by suicide", never "committed suicide"; avoid "crazy", "insane", "psycho" even casually.
- **Buttons** start with a verb and say the outcome: "Book appointment", "Call 988". Never "Submit", "OK", "Click here".
- **Errors** say what happened and how to fix it, reassure first, never blame: "We couldn't save your answers. They're still here; try again."
- **Empty states** invite the next step: "No check-ins yet. Your first one takes about a minute."
- **No emoji** in product UI. No exclamation marks in anything about health or risk.
- **AI copy:** the assistant introduces itself as AI, says what it can't do, and hands off to people ("I can't give medical advice, but I can help you reach your care team").

## Color

- Ground every screen in `bg`; put content on `surface`. Text is `text`; secondary text is `text-muted`. Neutrals are tinted toward teal: never use pure `#000`, `#fff` grounds in dark mode, or flat grays.
- `primary` (Centerstone Teal) is the interactive color: primary buttons, links (`link`), selection, active navigation. Put `on-primary` on it.
- `accent` (Centerstone Gold) is rare and urgent: at most one gold element per screen, reserved for help and giving (Call, Get help now, Give) and the `CrisisSupport` block. Always `on-accent` (charcoal) text on gold, never white.
- `ai` / `ai-subtle` (sage family) mark AI-generated content and nothing else.
- Status uses `success`, `warning`, `danger` on their `*-subtle` grounds, always with an icon and a word: color is never the only signal.
- `brand-sage`, `brand-sky` and `brand-mist` are for illustration, charts and section bands, not text.
- `brand-rust` is the site's exact danger value; it is 4.46:1 on white, just under AA, so text uses `danger` (derived darker rust) instead.
- Dark theme: set `data-theme="dark"` on `<html>`. Teal lightens to `#74b8c9` with dark `on-primary` text, and `focus-ring` turns gold. Honor `prefers-color-scheme` unless the person chose.
- Avoid: purple or blue-purple gradients, gradient text, glowing dark-mode effects, gray text on colored grounds.

## Typography

- Headings use `--font-display` (Lexend): `display-xl`, `display`, `heading-1`–`heading-3`. Body, UI and forms use `--font-body` (Atkinson Hyperlegible Next, designed by the Braille Institute for low-vision readers). Code and literal prompts use `--font-mono`.
- Centerstone.org sets headings in Kobern, a licensed display face. Where a team holds a Kobern license, it may replace Lexend in `--font-display` for marketing surfaces; apps keep Lexend.
- Body text is never under 16px (`body`); `body-sm` (14px) is for metadata and help text only. Line length stops at `measure` (68ch).
- One `h1` per page; never skip heading levels. Weights: 400 body, 600 labels and emphasis, 500–600 headings.

## Spacing, layout and shape

- Use the 4px scale `space-1` … `space-9`; most gaps are `space-4` (16px) and `space-5` (24px). Separate page sections with `space-7`+.
- Group with whitespace and headings before borders. Don't wrap everything in cards; never nest a card in a card.
- Radii: `radius-sm` (4px) for controls, matching centerstone.org; `radius-md` for cards and alerts; `radius-lg` for chat bubbles and dialogs.
- Elevation is quiet: `shadow-1` for resting cards, `shadow-2` only for things that float (menus, dialogs).
- Touch targets are at least `control-height` (44px). Layouts are mobile-first; design at 360px wide before desktop.

## Motion

- Motion explains change; it never decorates. 120–200ms, `cubic-bezier(0.22, 1, 0.36, 1)` (ease-out). No bounce, elastic, parallax or auto-playing animation.
- Under `prefers-reduced-motion: reduce`, stop all non-essential motion (the bundle already does this for its spinner and typing dots).
- Never animate `CrisisSupport` or error messages.

## Interaction and accessibility

- Every focusable element shows a 2px solid `focus-ring` outline with a 2px offset (`focus-width`). Never remove focus outlines.
- Every input has a visible `label`; placeholders are hints, not labels. Errors use `aria-invalid` and `aria-describedby`.
- Icon-only buttons carry `aria-label`. Live AI output uses `role="log"`; status changes use `role="status"`.
- Support 200% zoom and text resizing without loss of content; test with a screen reader and keyboard only.
- Never put health information in URLs, page titles or analytics events.

## Iconography

- Use Lucide icons (ISC license, lucide.dev): 24px grid, 2px stroke, round caps, `currentColor`. Sizes: 20px in buttons and alerts, 16px inline, 12–14px in badges and chips.
- The sparkle icon means AI and only AI. The phone and message icons mean crisis or care contact.
- Icons always sit next to a text label except in well-known toolbars (copy, thumbs up/down), which need `aria-label`.
- No emoji, no illustrated icon tiles above headings.

## Logo

- Use the files in `assets/Logos/` as supplied: `centerstone-logo-color.svg` on `bg`, `surface` or white; `centerstone-logo-reversed.svg` on `brand-teal`, `brand-teal-deep` or dark-theme grounds.
- Minimum width 120px; clear space on every side at least the height of the circular mark.
- Don't recolor, stretch, outline, add effects or place the color logo on photos or on `brand-gold`.
- In AI products, the logo identifies Centerstone; the assistant itself gets its own name and the sparkle mark, never the Centerstone logo as an avatar.

## Components

`Button`, `TextField`, `Alert`, `Badge`, `Card` cover core UI. `CrisisSupport`, `AIDisclosure`, `ChatMessage` and `PromptComposer` are the AI and safety patterns every assistant at Centerstone ships with. All are plain HTML + CSS classes (`cs-*`) in `components/bundle.css`, so they work in React, Vue, Svelte, server templates or Streamlit-style HTML.
