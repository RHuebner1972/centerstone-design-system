# Building with AI agents

How AI engineers at Centerstone use this system with Claude Code, Cursor, Copilot or any coding agent, and with the Impeccable skill.

## Set up a new app (5 minutes)

1. Install Impeccable in the repo: `npx impeccable skills install` (see impeccable.style).
2. Copy `PRODUCT.md` and `DESIGN.md` from this system to the repo root. Fill in the *per app* lines in `PRODUCT.md`.
3. Copy `tokens.css` and `components/bundle.css` into the app (for example `src/styles/`) and load them in that order, before your own CSS. Tailwind v4 projects also import `exports/tailwind-theme.css`.
4. Copy the logos from `assets/Logos/` into `public/`.
5. Add the agent instructions below to the repo's agent file (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules`, or `.github/copilot-instructions.md`).

## Agent instructions (paste into your agent file)

```md
## UI rules: Centerstone design system
- Read DESIGN.md and PRODUCT.md before any UI work. Use the Impeccable skill for design tasks.
- Style only with CSS variables from tokens.css (var(--primary), var(--space-4) …) and cs-* classes from bundle.css. Never hard-code hex, px font sizes or shadows.
- Fonts: --font-display (Lexend) for headings, --font-body (Atkinson Hyperlegible Next) for everything else. Never Inter, Roboto or Arial.
- Gold (--accent) at most once per screen, only for help or giving, with --on-accent text.
- Any chat, AI assistant, intake or screening screen must render the CrisisSupport block (cs-crisis, tel:988 and sms:988) and keep it visible.
- Label all AI output with cs-ai-label and show sources as cs-chip links. Never present model text as a clinician's.
- WCAG 2.2 AA: visible labels, 44px targets, 2px --focus-ring outlines, aria-live for streamed output, prefers-reduced-motion respected.
- Copy: sentence case, verb-first buttons, plain language (grade 6–8), person-first non-stigmatizing terms, no emoji.
- Never put client data (PHI) in URLs, logs, analytics or test fixtures.
```

## Impeccable commands, the Centerstone way

| Command | Use it to | Centerstone expectation |
|---|---|---|
| `/impeccable shape` | Plan a screen before code | Start from the person's state of mind; name the one primary action and where crisis help lives. |
| `/impeccable critique` | Review hierarchy and clarity | Flag anything that adds stress: walls of text, competing CTAs, jargon. |
| `/impeccable audit` | Accessibility, performance, responsive checks | Must pass with zero AA contrast or keyboard issues before review. |
| `/impeccable clarify` | Rewrite UX copy | Apply Content fundamentals in the README: warm, plain, person-first. |
| `/impeccable harden` | Errors, empty states, i18n, overflow | Every error reassures and explains the fix; test Spanish string lengths. |
| `/impeccable onboard` | First-run flows, empty states | Ask for the minimum; explain why each question is asked. |
| `/impeccable quieter` | Tone down a loud design | The default direction for client-facing screens. |
| `/impeccable colorize` | Add strategic color | Teal and tints only; gold stays rare. |
| `/impeccable animate` | Add motion | 120–200ms ease-out, nothing decorative, reduced-motion safe. |
| `/impeccable polish` | Final pass before shipping | Check every value maps to a token. |
| `/impeccable document` / `extract` | Capture new patterns | Propose additions back to this design system instead of forking it. |

Avoid `bolder`, `delight` and `overdrive` on client-facing health screens unless the design owner asks.

## Prompt starters

- "Using DESIGN.md and the cs-* components, build a mobile-first appointment check-in form with three fields, inline validation and a success alert."
- "Build a chat page for the Centerstone Assistant: CrisisSupport pinned above the transcript, ChatMessage turns with sources and feedback, PromptComposer at the bottom, dark mode via data-theme."
- "/impeccable audit the intake flow, then fix every issue using only tokens from tokens.css."

## Extending the system

New components follow the same pattern: plain HTML, `cs-` classes, token values only, a README with what the consumer provides, and an AA check in both themes. Propose additions to the system owner so every app inherits them.
