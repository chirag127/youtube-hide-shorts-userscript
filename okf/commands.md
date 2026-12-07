---
type: Reference
description: Local checks for the userscript and their healthy output.
tags: [commands, checks]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

There is no package.json, so there are no npm scripts or tests.

## Syntax check

```sh
node --check youtube-hide-shorts.user.js && echo OK
```

Healthy output (verified 2026-12-07):

```text
OK
```

## Manual test

Install the script in Tampermonkey or Violentmonkey. Open `https://www.youtube.com/shorts/<id>`. Healthy result: the page becomes `/watch?v=<id>` and Shorts shelves are hidden on Home.
