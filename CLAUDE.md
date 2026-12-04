# Working on this repository

## Wiki

The GitHub wiki is published from `docs/wiki/` (one Markdown file per wiki page, named as the page, plus `_Sidebar.md` and any images) by the *Publish wiki* workflow on every merge to `main`, which replaces the wiki's contents. So:

- When a change affects user-visible behaviour, settings, setup or limits, update the relevant page in `docs/wiki/` in the same pull request.
- Add new pages to `Home.md` (and `_Sidebar.md` if there is one).
- Never edit the wiki on GitHub directly: the next publish overwrites it.
