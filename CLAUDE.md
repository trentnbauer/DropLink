# Working on this repository

## Wiki

The GitHub wiki is published from `docs/wiki/` (one Markdown file per wiki page, named as the page, plus `_Sidebar.md` and any images) by the *Publish wiki* workflow on every merge to `main`, which replaces the wiki's contents. So:

- When a change affects user-visible behaviour, settings, setup or limits, update the relevant page in `docs/wiki/` in the same pull request.
- Add new pages to `Home.md` (and `_Sidebar.md` if there is one).
- Never edit the wiki on GitHub directly: the next publish overwrites it.

## Pull requests

- Open them ready for review, not as drafts.
- Turn on auto-merge (squash) for every pull request as soon as it is open: `gh pr merge <number> --auto --squash`, or the "Enable auto-merge" button. It then merges itself once the required checks pass. Never merge by hand over a failing check or bypass the branch rules.
- If you cannot turn it on (no permission, or a tool that is not allowed to), say so in your report and in the pull request so the owner can.
