## 2025-02-04 - [Accessibility & Navigation Improvements]
**Learning:** In multi-page templates where some pages are updated to use CDNs while others keep broken local references, it's crucial to check consistency across all files. Also, when a skip-to-content link is added, its target element must have `tabindex="-1"` to ensure it is programmatically focusable across all browsers.
**Action:** Always verify the `lang` attribute on all HTML pages and ensure skip link targets are correctly configured for focus.

**Learning:** This template duplicates header elements for sticky navigation, which means locators for header buttons (like "Contactar") may resolve to multiple elements in the live DOM.
**Action:** In verification scripts, use `.nth()` or check all instances when targeting elements that might be duplicated by sticky header scripts.
