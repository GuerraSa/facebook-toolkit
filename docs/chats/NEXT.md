# Start here

Last updated: 2026-12-27. **Where we are:** v1.1.3 is the latest version, with every feature in the README. Merged since, not released: words in comments no longer hide a post (#10).

**Next:**

1. The items in `TODO.md`, in order. The first open one keeps settings saved in another tab while the panel is open.
2. Phase 1 in `docs/ROADMAP.md`.

How we got here, newest first: `docs/chats/history.md`, and each chat's report in `docs/chats/`.

## Waiting on the owner

- Which exact Meta AI labels do you see on Facebook (the wording only, no names)? The rule hides any short text that starts with "Meta AI", so it could also hide something a friend wrote (facebook-toolkit.user.js:319).
- When you open a group post from a notification or a shared link, does the address contain `/permalink/`? If so, that post could be hidden: `SINGLE` (facebook-toolkit.user.js:281) doesn't know that address.
- When a friend shares a post that has one of your listed words only in the shared part, is it still hidden? Look after the next release. If not, Facebook marks shared posts the way it marks comments, and `facts` (facebook-toolkit.user.js:227) must tell them apart.
- After each release: scroll your own feed and Marketplace, and note anything that should be hidden and isn't, or the other way round. No check can visit real Facebook.

## Due

Nothing.

## Known problems

- `scripts/checks.sh` runs only `test.js`. The browser check, `node dom-check.mjs`, needs Node 22+ and Chrome, Brave or Edge, and is run by hand.
- Known limits, marked `shortcut:` in the code: a label that changes without changing a post's text is missed; "click to play" counts a click only near the video and within 1.5 seconds.
