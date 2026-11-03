# OnlineDevops

Django 4.2 site for www.thedevopscourse.com (app in `devops/`, settings in
`mysite/`). Work usually happens in parallel Superset workspaces, each a git
worktree with its own `.venv` and dev-server port (see `.superset/`).

## Running and testing

- Use the workspace virtualenv; the makefile calls bare `python3`, `coverage`
  and `flake8`: `PATH=.venv/bin:$PATH make tests`
- `make tests` runs HTML checks, Django tests and flake8. Lint failures block
  the deploy, so run it before landing anything.
- `make tests` regenerates and commits `devops/templates/gloss.html` if it is
  stale. After a rebase, regenerate it rather than hand-merging conflicts.
- Dev server: `.superset/run.sh` (serves on this workspace's port in
  `.superset/port`).

## Database: never commit db.sqlite3

`db.sqlite3` is tracked and is prod's live database (PythonAnywhere serves it
directly). Never stage or commit it, even if running the server dirtied it;
restore it with `git checkout -- db.sqlite3`. Quiz questions travel as
`quizzes/<module>.txt` and are loaded with
`python manage.py import_questions <module> quizzes/<module>.txt`.

## Landing changes

No PRs or feature branches. Pushing to `master` deploys to prod, so never push
without the user's approval; `git push`, `make db` and `make prod` are denied
in `.claude/settings.json`, so the user runs the push. To land a workspace
branch:

1. In the workspace: `git rebase master`, then `PATH=.venv/bin:$PATH make tests`.
2. In `/Users/gcallah/Classes/OnlineDevops` (on `master`):
   `git merge --ff-only <branch>`.
3. The user runs `git push origin master`.
