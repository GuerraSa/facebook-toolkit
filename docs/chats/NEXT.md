# Start here

Last updated: 2026-12-27. **Where we are:** v1.1.2 is the latest version, with every feature in the README. Merged but not released: the redirect fix (#4).

**Next:**

1. The first item in `TODO.md`: "www." in the blocked websites list.
2. Phase 1 in `docs/ROADMAP.md`.

How we got here, newest first: `docs/chats/history.md`, and each chat's report in `docs/chats/`.

## Waiting on the owner

- An OK to release v1.1.3 with the redirect fix (#4). Until then your browser keeps v1.1.2.
- After each release: scroll your own feed and Marketplace, and note anything that should be hidden and isn't, or the other way round. No check can visit real Facebook.

## Due

Nothing.

## Known problems

- `scripts/checks.sh` runs only `test.js`. The browser check, `node dom-check.mjs`, needs Node 22+ and Chrome, Brave or Edge, and is run by hand.
- Known limits, marked `shortcut:` in the code: a label that changes without changing a post's text is missed; "click to play" counts a click only near the video and within 1.5 seconds.
