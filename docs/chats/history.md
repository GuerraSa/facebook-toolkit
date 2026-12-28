# History

What was merged or built, one paragraph each, newest first: pull request, DECISIONS numbers, and how it was checked. `NEXT.md` stays short by moving its finished items here.

**Settings saved in another tab survive an open panel (2026-12-29):** Save wrote every field back, so what another tab had saved since the panel opened was lost. Now Save reads the stored settings again and changes only what was edited in this panel. If both tabs edited the same list, the last Save wins. Done by aihub. `dom-check.mjs` has a new check that fails on the old code. Not released yet.

**Quotes work after `in:` and `-` in Marketplace search rules (2026-12-29):** `in:"san jose"` hid every listing and `-"needs work"` hid nothing. Now both take a phrase, and the README says that the rules search all the text shown on a listing. Done by aihub. Checked in `test.js`, which fails on the old code. Not released yet.

**"www." works in the blocked websites list (2026-12-29):** an entry typed as `www.example.com` never matched a link to example.com. Now an entry works with or without "www." and "https://". A Page's Facebook address in the list is ignored: it hid every post that links to Facebook. Done by aihub, the last point found by code-review. Checked in `test.js`, which fails on the old code. Not released yet.

**A 2x hold gives the video its own speed back, and Phase 1's checks (2026-12-29):** started by aihub. With the speed keys off, letting go always set 1x. Now the video returns to the speed it had, also after a second finger, and a quick two-finger tap no longer leaves it at 2x. `dom-check.mjs` now covers the hold, double-click, frame steps, true-black and every start page, which finishes Phase 1; each check fails when its feature is broken on purpose. Not released yet, not tried on real Facebook.

**Words in comments no longer hide a post (2026-12-27, #10):** written by aihub. A listed word or phrase was searched for in the whole post, comments included; now only in the post's own text, with the rule that labels and links already used. `dom-check.mjs` has four new checks, three of which fail on the old code. Known limits, the same as for labels: a comment without Facebook's "Comment by" or "Reply by" label, in a post that isn't marked as an article, still counts; a shared post marked as an article inside the outer one doesn't. Not released yet.

**Three fixes before v1.1.3 (2026-12-27, #6):** switching off "Hide posts I already scrolled past" no longer erases the saved list; "5 more minutes" always removes the break screen, however far the count is past the limit; "Show my N hidden listings again" asks first (the owner's choice). Each has a check in `dom-check.mjs` that fails on the old code. That check also waits for Chrome to close before it deletes its temporary folder: on Windows it crashed there after passing. Released in v1.1.3.

**The audit's tasks in `TODO.md` (2026-12-27, #5):** what aihub's audit found, each bug reproduced first, and its questions in `NEXT.md`. No code changes.

**Only web links are unwrapped from Facebook's redirect (2026-12-27, #4):** written by aihub. `cleanUrl` replaced a redirect with whatever address it held, so one holding a `javascript:` address became a script link on the page. Now only a full `http:` or `https:` address is unwrapped; any other redirect stays as it was. `test.js` and `dom-check.mjs` have new checks that fail on the old code. Released in v1.1.3.

**Project template added (2026-12-24, #1):** added to an existing project: AGENTS.md, the agents, the docs, TODO.md, `scripts/checks.sh` (it runs `node test.js`) and `checks.yml` (DECISIONS #1 to #9). The GitLab and own-runner files were left out. No change to the userscript.

**Before the template (2026-11-20 to 2026-11-21):** pushed straight to `main`. v1.0.0: the whole script, with `test.js`, `dom-check.mjs` and the release workflow. v1.1.0: ads found by their "sponsored content" menu. v1.1.1: Marketplace "Ad" tiles and the right column's "Sponsored" heading. v1.1.2: no longer runs on `business.facebook.com`.
