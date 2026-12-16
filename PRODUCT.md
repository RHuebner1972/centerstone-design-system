# Product context (Impeccable PRODUCT.md)

Copy this file to the root of a new Centerstone app repo as `PRODUCT.md`, then edit the sections marked *per app*. Impeccable's `/impeccable init` reads and refines it.

## Organization

Centerstone is a nonprofit health system providing mental health and substance use disorder treatment across several U.S. states, online at centerstone.org. Mission line: "Delivering care that changes people's lives." Brand promise: "Mental health and addiction treatment for every kind of person."

## Audience

- **Clients and families:** adults, teens and caregivers seeking or receiving behavioral health care. Assume stress, low attention, possible crisis, older phones, limited data, a wide range of literacy and disability.
- **Clinicians and care staff:** counselors, case managers, peer specialists using internal tools between sessions. Assume time pressure and many interruptions.
- **AI builders:** engineers and analysts at Centerstone building assistants, summarizers and internal tools with AI coding agents.
- *Per app:* name the primary user and the single job they hire this app for.

## Goals

- Help people reach the right care faster and stay connected to it.
- Reduce staff administrative load without removing human judgment.
- *Per app:* one measurable outcome.

## Platform

web

## Constraints

- **Accessibility:** WCAG 2.2 AA minimum, keyboard and screen-reader complete, 44px touch targets, 200% zoom.
- **Safety:** any app that converses with clients, screens symptoms or collects free text shows 988 crisis resources (`CrisisSupport`) at all times and routes risk to people.
- **Privacy:** treat all client data as PHI (HIPAA, and 42 CFR Part 2 for substance use records). No PHI in URLs, logs, analytics, prompts to non-approved models, or screenshots in tickets.
- **AI transparency:** label AI output, show sources, keep a human reviewer on anything clinical.
- **Language:** plain language (grade 6–8), person-first and non-stigmatizing; Spanish support where the audience needs it.

## Terminology

- "Client" (not "patient") in client-facing copy unless a program says otherwise; "care team", "counselor".
- "Substance use disorder", not "substance abuse"; "person in recovery", not "former addict".
- "988 Suicide & Crisis Lifeline" in full on first mention.

## Brand commitments (confirmed from centerstone.org)

- Centerstone Teal `#367689` (logo `#377789`), Gold `#f4b753`, Charcoal `#414142`; supporting sage `#55a49c`, sky `#88c0d0`, mist `#e0eeef`, rust `#c45627`.
- Headline voice: warm and neighborly ("Hey, Neighbor. We're here for you.").
- Gold is the help and giving color (In Crisis, Call, Give).

## Anti-references

- Clinical, cold hospital portals; dense enterprise dashboards for client-facing work.
- Generic AI-startup look: purple gradients, glowing dark UI, sparkle confetti, chat bubbles everywhere.
- Wellness-app pastel overload that hides the path to real help.
