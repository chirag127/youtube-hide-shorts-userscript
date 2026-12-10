# youtube-hide-shorts

A single userscript that hides YouTube Shorts and redirects `/shorts/<id>` to
`/watch?v=<id>`. It runs in Tampermonkey, Violentmonkey or Userscripts (Safari).
It is a child repository of the `userscripts` collection, which builds the
install catalog.

## Layout

- `youtube-hide-shorts.user.js`: the whole userscript (metadata block plus code).
- `okf/`: knowledge bundle. Start at [okf/index.md](okf/index.md).
- `README.md`: user-facing install and usage notes.
- `LICENSE`: MIT.

## Commands

There is no `package.json`, no build step, no CI and no automated tests.

Syntax check (the only automated check):

```sh
node --check youtube-hide-shorts.user.js && echo OK
```

Healthy output:

```text
OK
```

Manual test: install the script in a userscript manager, then open
`https://www.youtube.com/shorts/<id>`. Healthy result: the page becomes
`/watch?v=<id>`, and Shorts shelves are hidden on Home.

## Constraints

- Keep it one dependency-free file. Do not add a build step without a reason.
- Bump `@version` in the metadata block for every user-visible change.
  `@updateURL` and `@downloadURL` point at `main` on GitHub.
- Keep the GM API feature checks, so missing grants never throw.
- Hide with CSS (`GM_addStyle`); do not add on-page launchers or panels.
  Settings live in the userscript manager menu.
- Keep the redirect optional (stored key `yt-hide-shorts-redirect`, default on).
- Commit and push here first. Then the parent collection updates its gitlink
  and regenerates the catalog with its own build.
- Public repo: never commit secrets, work emails or local user paths.

## Knowledge

Architecture, commands and decisions are in [okf/index.md](okf/index.md)
(OKF v0.3). Update those notes in place; do not create `log.md`.
