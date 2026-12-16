The message input for AI chat: a growing textarea, a send button and a standing disclosure line.

**Markup:** `<form class="cs-composer">` with a visually hidden `<label>`, a `<textarea>`, and `.cs-composer__bar` holding `.cs-composer__hint` and a `cs-btn--primary cs-btn--sm` send button with `aria-label`.

**The consumer provides:** submit handling (Enter sends, Shift+Enter adds a line), disabled/`aria-busy` state while a response streams, a Stop button in place of Send during streaming, and the hint copy (keep the 988 line).

**Rules:** the whole composer shows the `focus-ring` via `:focus-within`. Placeholder suggests what to ask; it is never the label.
