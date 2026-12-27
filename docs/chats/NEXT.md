# Start here

Last updated: 2026-12-27. **Where we are:** v1.1.2 is the latest version, with every feature in the README. Merged but not released: the redirect fix (#4).

**Next:**

1. The items in `TODO.md`, in order. The first keeps the scrolled-past list from being erased when the feature is switched off.
2. Phase 1 in `docs/ROADMAP.md`.

How we got here, newest first: `docs/chats/history.md`, and each chat's report in `docs/chats/`.

## Waiting on the owner

- An OK to release v1.1.3 with the redirect fix (#4). Until then your browser keeps v1.1.2.
- Which exact Meta AI labels do you see on Facebook (the wording only, no names)? The rule hides any short text that starts with "Meta AI", so it could also hide something a friend wrote (facebook-toolkit.user.js:315).
- When you open a group post from a notification or a shared link, does the address contain `/permalink/`? If so, that post could be hidden: `SINGLE` (facebook-toolkit.user.js:277) doesn't know that address.
- Should "Show my N hidden listings again" ask first? One click erases the saved list, and Cancel doesn't bring it back. Recommended: yes.
- After each release: scroll your own feed and Marketplace, and note anything that should be hidden and isn't, or the other way round. No check can visit real Facebook.

## Due

Nothing.

## Known problems

- `scripts/checks.sh` runs only `test.js`. The browser check, `node dom-check.mjs`, needs Node 22+ and Chrome, Brave or Edge, and is run by hand.
- Known limits, marked `shortcut:` in the code: a label that changes without changing a post's text is missed; "click to play" counts a click only near the video and within 1.5 seconds.
