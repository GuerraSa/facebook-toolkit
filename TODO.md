# TODO

Small open items: bugs and requests that aren't in a phase of `docs/ROADMAP.md` yet, most important first. `aihub workflow --auto` does the first unchecked one, so each is a task an agent can finish alone: a short line, with where in the code and "Done when:" indented below it. What waits on the owner goes in `docs/chats/NEXT.md` instead.

- [x] Keep the scrolled-past list when the feature is switched off
  Where: facebook-toolkit.user.js:259-274 (`saveSeenSoon`, `seenWatch`). With `seenDays` at 0, `pruneSeen` drops every entry and the next save stores the empty list. A save already waiting, or a post scrolled past after switching off, sets it off. Fix: record and save nothing while `seenDays` is 0, checked inside the delayed save too. Both ways reproduced in Chrome.
  Done when: `dom-check.mjs` starts with a saved entry, scrolls so a save is waiting, switches the option off in the panel, scrolls on and waits 4 seconds: the entry is still stored, and switching the option back on hides that post again.
- [x] Make "5 more minutes" always remove the break screen
  Where: facebook-toolkit.user.js:559-564 (`more.onclick`). It takes 5 minutes off the counted time, but time counts on every Facebook page and the screen shows only on feeds, so the count can be far over the limit. With a 15-minute limit and 40 minutes counted, one click leaves 35 and the screen stays. Fix: cap the count at the limit before subtracting. Reproduced in Chrome.
  Done when: `dom-check.mjs` shows that with a 15-minute limit, one click removes the screen and leaves 10 minutes counted, starting from both 15 and 40 minutes.
- [x] Ignore words in comments when matching the owner's phrases
  Where: facebook-toolkit.user.js:227-243 (`facts`, `text: post.textContent`), used at lines 92-93. Labels and links skip comments, but the phrase text doesn't, so a visible comment with a listed word hides the whole post. Reproduced in Chrome with a labelled comment, a reply and an unlabelled nested comment.
  Done when: `dom-check.mjs` keeps posts whose labelled comment, reply or nested comment holds a listed phrase, still hides posts with the phrase in their own text (also without a `data-ad-preview` attribute), and all checks pass.
- [ ] Keep settings saved in another tab while the panel is open
  Where: facebook-toolkit.user.js:676-716 (`openSettings`, `save.onclick`). The panel reads the settings when it opens, and Save writes every field back, so what another tab saved in between is lost. Fix: on Save, read the stored settings again and apply only the fields changed in this panel. Reproduced in Chrome.
  Done when: `dom-check.mjs` opens the panel, stores new phrases and websites as another tab would, changes one other option and clicks Save: all the changes are stored, and editing a list in the panel still saves.
- [x] Accept "www." in the blocked websites list
  Where: facebook-toolkit.user.js:85 (`classify`). "www." is only dropped after "https://", so an entry typed as `www.example.com` never matches a link to example.com. Reproduced in Node.
  Done when: `test.js` shows that the entries `example.com`, `www.example.com` and `https://www.example.com/` each hide posts linking to `https://www.example.com/a` and `https://news.example.com/a`, and that a post linking to `https://notexample.com/` stays.
- [ ] Support quotes after in: and - in Marketplace search rules
  Where: facebook-toolkit.user.js:122-130 (`mpRules`) and the README's search rules. `in:"san jose"` is read as the place `"san`, quote mark included, so every listing is hidden; `-"needs work"` hides nothing. Reproduced in Node. Only with search rules switched on.
  Done when: `test.js` shows `in:"san jose"` keeps a listing in San Jose and hides one in Dallas, `-"needs work"` hides a listing with those words, and the existing rules still pass. The README mentions both and says the rules search the listing's whole text, not only its title.
- [x] Go back to the video's own speed after a 2x hold
  Where: facebook-toolkit.user.js:491-499 (`endHold`). With the speed keys off it always goes back to 1x, even when the video was playing at 1.5x; the README says letting go goes back. Fix: remember the speed when the hold starts. Reproduced in Chrome.
  Done when: `dom-check.mjs` holds on a video playing at 1.5x with the speed keys off: 2x while held, 1.5x after. That check also covers "Hold for 2x" in Phase 1 of `docs/ROADMAP.md`: tick it there.
- [ ] Don't stop on Facebook's "leaving Facebook" page
  Where: facebook-toolkit.user.js:173 (`cleanAddress`, defined at line 169). On `l.facebook.com/l.php?u=<web link>` it passes another site's address to `history.replaceState`, which the browser refuses with a SecurityError, so the rest of the script doesn't run on that page. Reproduced in Chrome on a local page under that address.
  Done when: a check that fails on the old code shows the script starting on that address without an error and leaving the address as it was, and tracking tags are still removed from other Facebook addresses.
- [x] Close the hidden browser properly at the end of the browser check
  Where: dom-check.mjs:224 (the `finally` block). On Windows, killing the program it started can leave Chrome running, and deleting the temporary folder then crashes with EPERM: exit code 1 although every check passed. Seen once, in a scratch copy with other checks. Fix: ask Chrome to close with `Browser.close` and wait for it, and don't fail on a folder that can't be deleted.
  Done when: `node dom-check.mjs` run 5 times in a row on Windows exits 0 each time, with no Chrome process and no `fbt-` folder of its own left in the temporary folder, and a failing check still exits 1.
- [ ] Correct what the docs say about the checks and the runner
  Where: AGENTS.md:34 (says `scripts/checks.sh` runs every check, but line 27 says it skips the browser check) and AGENTS.md:65 (calls the owner's machine a default place for checks, which line 30 forbids here); docs/CI.md, "A runner on your own machine" (explains a runner this public repo must not have, from a `deploy/ci-runner/` folder that doesn't exist); docs/chats/history.md, "Project template added" (says the GitLab files were left out, but `.gitlab-ci.yml` came in the same pull request).
  Done when: each of these says what is true here, that section of `docs/CI.md` is gone, and nothing left in the repo points to it or to `deploy/` (`.github/workflows/checks.yml` has a comment that does). DECISIONS entries stay as they are.
- [x] Don't switch to 2x after a quick two-finger tap on a video
  Where: facebook-toolkit.user.js:482-496 (the `pointerdown` handler and `holdTimer`). A second `pointerdown` within 400 ms replaces `holdTimer` without clearing the first timer, so lifting both fingers cancels only the second and the first still sets 2x. Fix: clear `holdTimer` before setting it. Found by reading the code, not reproduced.
  Done when: `dom-check.mjs` sends two `pointerdown`s and lifts before 400 ms on a playing video, and its speed is unchanged afterwards.
