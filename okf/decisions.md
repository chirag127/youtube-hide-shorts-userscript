---
type: Reference
description: Design decisions evident in the userscript code.
tags: [decisions]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Run at `document-start` so the redirect fires before the Shorts player mounts.
- Hide with CSS instead of removing nodes. This survives YouTube re-rendering without a MutationObserver.
- Use `location.replace` so the Shorts URL is not left in history.
- Redirect is optional through a stored setting; hiding is always on.
- Listen to `yt-navigate-finish` because YouTube is a single-page app.
