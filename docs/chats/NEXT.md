# Start here

Last updated: 2026-12-24. **Where we are:** v1.1.2 is the latest version, with every feature in the README. The project template was added on branch `adopt-template`; it is not merged yet.

**Next:**

1. The owner reviews and merges the `adopt-template` branch, then runs `scripts/setup-github.sh`.
2. The first item in `TODO.md`: "www." in the blocked websites list.
3. Phase 1 in `docs/ROADMAP.md`.

How we got here, newest first: `docs/chats/history.md`, and each chat's report in `docs/chats/`.

## Waiting on the owner

- After each release: scroll your own feed and Marketplace, and note anything that should be hidden and isn't, or the other way round. No check can visit real Facebook.

## Due

Nothing.

## Known problems

- `scripts/checks.sh` runs only `test.js`. The browser check, `node dom-check.mjs`, needs Node 22+ and Chrome, Brave or Edge, and is run by hand.
- Known limits, marked `shortcut:` in the code: a label that changes without changing a post's text is missed; "click to play" counts a click only near the video and within 1.5 seconds.
