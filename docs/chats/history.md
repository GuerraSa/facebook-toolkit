# History

What was merged or built, one paragraph each, newest first: pull request, DECISIONS numbers, and how it was checked. `NEXT.md` stays short by moving its finished items here.

**Three fixes before v1.1.3 (2026-12-27, #6):** switching off "Hide posts I already scrolled past" no longer erases the saved list; "5 more minutes" always removes the break screen, however far the count is past the limit; "Show my N hidden listings again" asks first (the owner's choice). Each has a check in `dom-check.mjs` that fails on the old code. That check also waits for Chrome to close before it deletes its temporary folder: on Windows it crashed there after passing. Released in v1.1.3.

**The audit's tasks in `TODO.md` (2026-12-27, #5):** what aihub's audit found, each bug reproduced first, and its questions in `NEXT.md`. No code changes.

**Only web links are unwrapped from Facebook's redirect (2026-12-27, #4):** written by aihub. `cleanUrl` replaced a redirect with whatever address it held, so one holding a `javascript:` address became a script link on the page. Now only a full `http:` or `https:` address is unwrapped; any other redirect stays as it was. `test.js` and `dom-check.mjs` have new checks that fail on the old code. Released in v1.1.3.

**Project template added (2026-12-24, #1):** added to an existing project: AGENTS.md, the agents, the docs, TODO.md, `scripts/checks.sh` (it runs `node test.js`) and `checks.yml` (DECISIONS #1 to #9). The GitLab and own-runner files were left out. No change to the userscript.

**Before the template (2026-11-20 to 2026-11-21):** pushed straight to `main`. v1.0.0: the whole script, with `test.js`, `dom-check.mjs` and the release workflow. v1.1.0: ads found by their "sponsored content" menu. v1.1.1: Marketplace "Ad" tiles and the right column's "Sponsored" heading. v1.1.2: no longer runs on `business.facebook.com`.
