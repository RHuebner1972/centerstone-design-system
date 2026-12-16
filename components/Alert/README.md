An inline message that explains system status: info, success, warning or danger.

**Markup:** `<div class="cs-alert cs-alert--info" role="status">` + 20px icon + `.cs-alert__title` + `.cs-alert__body`. Use `role="alert"` only for danger that needs immediate attention.

**The consumer provides:** a title that states the outcome, one sentence of body that says what to do next, the matching icon.

**Rules:** status is never color alone: every alert carries an icon and a word. Danger copy reassures first ("Your answers are still here"). Never use alerts for crisis resources: use `CrisisSupport`.
