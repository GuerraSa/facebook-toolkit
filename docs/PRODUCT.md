# Facebook Toolkit

## What it is

A Tampermonkey userscript (one JavaScript file that runs inside the browser on `facebook.com`) that hides ads, suggestions, reels, Meta AI and anything the owner filters out, and cleans up links. It also adds video controls, a hide button for Marketplace listings, a break screen and custom colors.

## Who uses it

- The owner, on `facebook.com` in a browser with Tampermonkey.

## In scope

- Hiding whole posts by category, by the owner's words, or by person, Page or website; and posts already scrolled past.
- Hiding pieces of the page: prompts, Follow links, the Stories row, the "What's on your mind?" box, Meta AI, counts, profile pictures.
- Marketplace: a remembered hide button, no sponsored listings, search rules.
- Videos: click to play, speed keys, hold for 2x, double-click to skip.
- Clean links and address bar, start page, break screen, accent color, true-black mode.
- A settings panel where each feature can be switched on or off.

## Out of scope (for now)

Things an agent must not build without asking, even if they seem useful.

- Deleting, reporting or posting anything on Facebook: the script only hides.
- Facebook in languages other than English.
- Meta Business Suite (`business.facebook.com`).
- Skipping ads inside the Reels player.
- Syncing settings between computers.
