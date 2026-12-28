# Looking for open aihub branches (2026-12-27)

## What we did

- **No branch to merge or delete:** GitHub and the local copy had only `main`, with no open pull request. aihub's one branch with changes was merged earlier the same day (#4).
- **Why aihub had run again:** `aihub fix` takes its tasks from `.aihub/audit.md`, not from `TODO.md`. Two tasks merged in #6 were still open there: keeping the scrolled-past list, and "5 more minutes". It planned the first one again and changed no code.
- With the owner's OK, both are ticked in `.aihub/audit.md`. Git ignores that file, so no pull request shows it.

## How it was checked

- The branches on GitHub, the pull requests and the local git history were read. Both fixes were found in the code on `main`.
- **Not checked:** which task `aihub fix` picks next. It wasn't run.

## What went wrong

Nothing broke. A task merged without aihub has to be ticked in both `TODO.md` and `.aihub/audit.md`, or `aihub fix` picks it again.

## What's next

Unchanged: `NEXT.md` has the list. The first open task is the same in `TODO.md` and in the audit: ignore words in comments when matching the owner's phrases.
