---
"@siteimprove/alfa-aria": patch
---

**Fixed:** Resolve `aria-owns` references inside shadow roots

`aria-owns` now finds elements in the same shadow tree, without crossing shadow boundaries. Fixes #2199.
