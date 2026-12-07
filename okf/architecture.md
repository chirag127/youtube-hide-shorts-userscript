---
type: Architecture
description: Structure and runtime behavior of youtube-hide-shorts.user.js.
tags: [userscript, youtube, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

The project is one file: `youtube-hide-shorts.user.js`. There is no build, no dependencies, and no tests.

- Metadata block matches `www.youtube.com` and `m.youtube.com`, runs at `document-start`, grants `GM_addStyle`, `GM_registerMenuCommand`, `GM_getValue`, `GM_setValue`.
- `maybeRedirect()` turns `/shorts/<id>` into `/watch?v=<id>` with `location.replace`, keeping the query string. It runs once at start and on `yt-navigate-finish` and `popstate`.
- The redirect is skipped when the stored key `yt-hide-shorts-redirect` is `false`. Default is on.
- `GM_addStyle` injects CSS with `display: none !important` for Shorts shelves, reel items, guide entries, the channel tab, and the search chip. Some selectors use `:has()`.
- A menu command toggles the redirect key and shows an alert. A reload applies the change.
- Each GM API is feature-checked, so missing grants do not throw.
