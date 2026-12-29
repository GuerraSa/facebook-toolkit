# Roadmap

Phases in order. Build only what the current phase needs. Tick an item when it's merged, with a sub-bullet saying when and where (pull request, DECISIONS numbers).

## Before the template (done)
- [x] First version: hiding, filters, Marketplace, videos, links, break screen, colors, settings panel (v1.0.0)
  - 2026-11-20
- [x] `test.js`, the hidden-browser check `dom-check.mjs`, and releases from version tags
  - 2026-11-20
- [x] Ads found by their "sponsored content" menu button (v1.1.0)
  - 2026-11-20
- [x] Marketplace "Ad" tiles and the right column's "Sponsored" heading hidden (v1.1.1)
  - 2026-11-20
- [x] The script no longer runs on `business.facebook.com` (v1.1.2)
  - 2026-11-21

## Phase 0 — Set up (2026-12-24)
- [x] `scripts/checks.sh` runs the project's checks (`node test.js`)
- [x] The branch `adopt-template` is merged into `main`
- [x] The ruleset is on (`scripts/setup-github.sh`, DECISIONS #2): `main` takes pull requests only
- [x] CI passes on a pull request (`docs/CI.md`)
  - 2026-12-25, #3: GitHub and GitLab

**Done when:** a pull request goes through both reviews and CI and is merged.

## Phase 1 — The browser check covers every feature
`dom-check.mjs` had no check for these:
- [x] Hold for 2x
  - 2026-12-28
- [x] Double-click to skip, and the one-frame steps with `.` and `,`
  - 2026-12-28
- [x] True-black mode
  - 2026-12-28
- [x] The start page's other choices (newest posts, Groups, Friends)
  - 2026-12-28

**Done when:** `node dom-check.mjs` has a passing check for each, and each check fails when its feature is broken on purpose.
