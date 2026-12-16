A button triggers one action; its label says exactly what happens ("Save check-in", not "Submit").

**Markup:** `<button class="cs-btn cs-btn--primary">Label</button>`. Use `<a class="cs-btn …">` only when it navigates.

| Variant | Class | Use |
|---|---|---|
| Primary | `cs-btn--primary` | The one main action in a view (`primary` / `on-primary`). |
| Accent | `cs-btn--accent` | Gold, at most once per screen: Give, Call, Get help now (`accent` / `on-accent`). |
| Secondary | `cs-btn--secondary` | Alternatives next to a primary. |
| Ghost | `cs-btn--ghost` | Low-emphasis: Cancel, Back, toolbar actions. |
| Danger | `cs-btn--danger` | Destructive actions, always behind a confirmation. |
| Small | `cs-btn--sm` | Dense desktop UI only; keep a 44px hit area. |

**The consumer provides:** the label (verb first, sentence case, 1–3 words), an optional leading 20px icon, `type` on form buttons.

**States:** loading = `aria-busy="true"` + `.cs-spinner` + a progressive label ("Summarizing…"); disabled = `disabled` (prefer explaining why nearby).

**Do** use one primary per region. **Don't** use radius other than `radius-sm`, all-caps labels, or icon-only buttons without `aria-label`.
