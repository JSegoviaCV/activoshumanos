## 2026-02-03 - [Mobile Navigation Keyboard Accessibility]
**Learning:** In templates using non-semantic elements for interactive components (like a div for a mobile menu toggler), simply adding role="button" and tabindex="0" is insufficient without JS listeners for Enter/Space. Furthermore, if the header is cloned for a "sticky" effect, locators in tests may resolve to multiple elements, requiring specific scoping or nth-element selection.
**Action:** Always add keyboard event listeners to non-semantic buttons and be aware of cloned header elements when writing verification scripts.
