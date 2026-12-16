A labeled single-line input with optional hint and inline error.

**Markup:** wrap in `.cs-field`; `<label class="cs-field__label">`, `<input class="cs-input">`, then `.cs-field__hint` or `.cs-field__error`, linked with `aria-describedby`.

**The consumer provides:** a visible label (never placeholder-only), the `id`/`for` pair, the hint text, and on error `aria-invalid="true"` plus an error message that says how to fix it.

**Rules:** inputs are `control-height` (44px) tall, 16px text (prevents iOS zoom), `border-strong` boundary. Ask only for what the service needs; mark optional fields "(optional)" rather than marking required ones with asterisks. Error copy: what happened + how to fix it, no blame ("Enter all 10 digits"), never "Invalid input".
