# How work is done in this repo

Build, preview and image tools are described in `README.md` and in the usage
header of each script in `bin/`; they are not repeated here.

## Where to work

- Edit and commit in the main checkout, `~/Writing/hambone`, on `main`.
  Never create or use other branches.
- `git pull` first: the author (and an editor, see "KM edits" in the log)
  edit `main` directly.
- Sessions often start in a Paradev worktree
  (`~/.paradev/worktrees/hambone/...`), which may be on an old branch such as
  `github-pages-site`. Don't edit there; use the main checkout. Its Run
  preview (`.superset/run.sh`) serves *that worktree's* files, so it won't
  show edits made in the main checkout.
- Run `bin/session-start` at the start of a session: it reports all of this.

## Commits

- Small steps, one commit each (see agents.md).
- Messages name the chapter and the change, e.g.
  `Chapter 5: put the dream sequence consistently in present tense`.
- A push to `main` that touches `chaps/`, `site/` or the site scripts
  rebuilds the GitHub Pages site (`.github/workflows/pages.yml`).
- Before pushing a site change: `python3 -m unittest discover bin/tests` and
  `make html`.

## Links to the author's other novels

See `docs/links.md` before adding or changing a link to PUCK or Model Wars.

## Recording how work is done

The author wants every pattern and process Claude uses here written down, in
markdown under `docs/` or as a shell script in `bin/`, so a new session can
start from it. When a new process emerges, add or update the file in the
same piece of work.

## Claude session history

On 2026-12-08 this project's session history was found empty: Paradev had
moved worktrees from `~/.superset` to `~/.paradev`, leaving
`~/.claude/projects` links pointing at deleted folders, and the default
30-day cleanup had removed the old sessions. The links were repaired and
`cleanupPeriodDays` set to 365 in `~/.claude/settings.json`.
`bin/session-start` checks both.
