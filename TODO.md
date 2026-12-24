# TODO

Small open items: bugs and requests that aren't in a phase of `docs/ROADMAP.md` yet, most important first. `aihub workflow --auto` does the first unchecked one, so each is a task an agent can finish alone: a short line, with where in the code and "Done when:" indented below it. What waits on the owner goes in `docs/chats/NEXT.md` instead.

- [ ] Accept "www." in the blocked websites list
  Where: facebook-toolkit.user.js:79. "www." is only dropped after "https://", so an entry typed as `www.example.com` never matches a link to example.com. Reproduced in Node.
  Done when: `test.js` shows that the entries `example.com`, `www.example.com` and `https://www.example.com/` all hide a post linking to `https://www.example.com/a`.
- [ ] Ignore words in comments when matching the owner's phrases
  Where: facebook-toolkit.user.js:237 (`facts`, `text: post.textContent`), used at line 86. Labels and links skip comments, but the phrase text doesn't, so a visible comment with a listed word hides the whole post. Read in the code, not reproduced.
  Done when: `dom-check.mjs` has a post whose comment holds a listed phrase and it stays, a post with the phrase in its own text is still hidden, and all checks pass.
- [ ] Support quotes after in: and - in Marketplace search rules
  Where: facebook-toolkit.user.js:118 (`mpRules`). `in:"san jose"` is read as the place `"san`, quote mark included, so every listing is hidden; `-"needs work"` hides nothing. Reproduced in Node. Only with search rules switched on.
  Done when: `test.js` shows `in:"san jose"` keeps a listing in San Jose and hides one in Dallas, `-"needs work"` hides a title with those words, and the README's search rules mention both.
