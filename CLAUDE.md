# Rocket Book Games

Static PWA (plain HTML/JS, no build step) for Mr. Silva's 2nd grade class.

## Where it is live

Students and Mr. Silva use **https://www.schoolflo.org/rocket_book_games/**.
That address is served by the `creativesilva/schoolflo` repo, which includes
this repo as a **git submodule pinned to one commit**. Merging here does NOT
update schoolflo.org by itself. (creativesilva.github.io/rocket_book_games also
publishes, but nobody uses it.)

## Release checklist (every change)

1. In this repo, bump all three version markers together:
   - `service-worker.js`: `CACHE_NAME` (`rocket-book-games-YYYY-MM-DD-vN`, N + 1)
   - `version.json`: `"version"` (same `YYYY-MM-DD-vN`)
   - `app-shell.js`: `APP_VERSION` (same value)
   If you change `app-shell.js`, also bump its `?v=` query on every page that loads it.
2. Merge to `main` here (only when Mr. Silva says to merge).
3. In `creativesilva/schoolflo`, point the `rocket_book_games` submodule at the new
   `main` commit and merge that too:
   `git update-index --cacheinfo 160000,<sha>,rocket_book_games`
4. Confirm schoolflo's GitHub Pages deployment for that commit reports `success`.
   Only then say it is live, and give the schoolflo.org address.
5. Remind him to fully close and reopen the home-screen app; the menu shows
   "Version N" at the bottom so he can confirm which update a device runs.
