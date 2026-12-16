One turn in a conversation between a person and an AI assistant, with sources and feedback for assistant turns.

**Markup:** a `.cs-chat` container with `role="log"`; each turn is `.cs-msg.cs-msg--user` or `.cs-msg.cs-msg--assistant` with `.cs-msg__bubble` and `.cs-msg__meta`. Assistant turns add `.cs-ai-label`, optional `.cs-sources` of `.cs-chip` links, and `.cs-feedback` icon buttons (each with `aria-label`). Show `.cs-typing` (`role="status"`) while streaming starts.

**The consumer provides:** message text (render markdown to plain HTML, no raw HTML from the model), timestamps, source titles and URLs, feedback handlers.

**Rules:** user bubbles `primary-subtle`, assistant bubbles `ai-subtle`, both `text`; max width `measure`. Stream text into the bubble but announce only the finished message to screen readers. Keep `CrisisSupport` visible in the same view.
