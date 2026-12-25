---
"@siteimprove/alfa-dom": patch
---

**Fixed:** Include fallback content of unassigned slots in the flat tree

A `<slot>` with no assigned nodes now exposes its fallback children when the tree is flattened, so accessibility tree construction can see that content. Fixes #2200.
