## 2026-02-01 - [Mobile Navigation Keyboard Accessibility]
**Learning:** Non-semantic interactive elements (like `div` or `span` used as buttons) must be made accessible by adding `role="button"`, `tabindex="0"`, and `aria-label`. They also require a JavaScript listener for `Enter` and `Space` keys because native `click` events on these elements do not trigger on key presses.
**Action:** Consistently apply `role="button"`, `tabindex="0"`, and `aria-label` to custom togglers, and ensure the global JS handles keyboard triggers for them.
