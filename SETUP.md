# Python repo template: setup instructions

**This file is instructions only. Do NOT copy it into the new project.** Read it, then follow it.
(Also do not copy the `optional/` folder as is; step 3 explains how it is used.)

For an agent (or a human) creating a new Python project from this folder.
Follow the steps in order. Anything marked **ASK** needs the user's answer before you continue.

The template gives: uv, pre-commit (ruff, mypy, commitlint, file hygiene), strict ruff and mypy, pytest with
unit/integration markers, coverage gates in CI, a PR template, a `CLAUDE.md` with the TDD and quality rules,
tokensave hooks, and optional Docker files. The Python version is not pinned in the template: `uv init` chooses it.

## 0. Ask first
- **ASK** project name (kebab-case, e.g. `my-project`) -> `{{PROJECT_NAME}}`
- **ASK** package name (snake_case, e.g. `my_project`) -> `{{PACKAGE_NAME}}`
- **ASK** one-line description -> `{{DESCRIPTION}}`
- **ASK** target folder, and public or private repo
- **ASK** whether the project needs Docker. If unsure, skip it: it can be added later.

## 1. Prerequisites
`git`, `uv`, `gh` and `tokensave` must be on PATH. Check `gh auth status` (logged in) and `uv --version`.
Docker is needed only for a local `docker build` check.

## 2. Create the project with uv
In a new, empty target folder:
```
uv init --name {{PROJECT_NAME}} --description "{{DESCRIPTION}}" --vcs none --no-workspace
```
(use the real values). It writes `.python-version`, `pyproject.toml`, `README.md` and `main.py`.
- **Keep `.python-version`** as generated. Never hard-code a Python version anywhere else.
- **Delete `main.py`** from the root. The code lives in `src/<package>/`.
- Read the `requires-python` value from the generated `pyproject.toml` (e.g. `>=3.13`). Step 3 needs it.
- `--vcs none` because git is initialised in step 4 with the right branch name.

## 3. Copy the template over and fill the placeholders
1. Copy everything from this template folder into the target, **including dotfiles** (`.github/`, `.gitignore`, ...),
   **except `SETUP.md`, `optional/` and any `.git` folder**. This overwrites
   the `README.md` and `pyproject.toml` that uv made (the template's versions win: they hold the project's tool
   config). The `.python-version` from step 2 stays.
2. Rename `src/{{PACKAGE_NAME}}` to the real package name.
3. Replace the placeholders in every text file. List the files with
   `grep -rlE "\{\{(PROJECT_NAME|PACKAGE_NAME|DESCRIPTION|REQUIRES_PYTHON)\}\}" . --exclude-dir=.git`. Values:
   `{{PROJECT_NAME}}`, `{{PACKAGE_NAME}}`, `{{DESCRIPTION}}` from step 0; `{{REQUIRES_PYTHON}}` is the
   `requires-python` value you read in step 2 (e.g. `>=3.13`).
4. Docker wanted: first copy the **contents** of `optional/docker/` into the repo root (its `.github/` merges with
   the existing one), then run the replacement from 3.3 again. Set the default `PYTHON_VERSION` and the port in the
   `Dockerfile` if they differ from `3.13` / `8000`. Docker not wanted: skip this.
   Until the `CMD` points to a real entrypoint (the placeholder `python -m <package>` needs a `__main__.py`), a
   container started from the image exits immediately.
5. Check nothing is left: search for `{{PROJECT_NAME}}`, `{{PACKAGE_NAME}}`, `{{DESCRIPTION}}`,
   and `{{REQUIRES_PYTHON}}` in all files. The result must be empty. Do not search for a bare `{{`: the workflows
   legitimately contain `${{ ... }}` expressions.
6. Make sure `main.py`, `SETUP.md` and `optional/` are not in the project.

## 4. Git and the noreply email (before the first commit)
Commits are public history. Never use the real email.
```
git init -b master
gh api user --jq .id        # numeric id
gh api user --jq .login     # login
git config --local user.email "<id>+<login>@users.noreply.github.com"
git config --local user.name "<login>"
git config --local --get user.email    # verify
```
Optional, in the GitHub account: Settings -> Emails -> keep my email private, and block command line pushes that
expose it. Do not hard-code the login or id anywhere in the template.

## 5. Dependencies and hooks
```
uv add --dev pytest pytest-cov ruff mypy pre-commit
uv run pre-commit install --hook-type pre-commit --hook-type commit-msg
```
Add runtime dependencies (`uv add <pkg>`) only when code needs them. Do not pre-install unused ones.

tokensave (local dev tooling; `.claude/settings.local.json`, `.mcp.json` and `.tokensave/` are gitignored):
```
tokensave init
tokensave install --local --agent claude
uv run pre-commit install -c .tokensave-hooks.yaml --hook-type post-commit --hook-type post-merge --hook-type post-rewrite --hook-type post-checkout
```
`tokensave install --local` writes into `.claude/` and creates `.mcp.json` (which holds an absolute path, so it stays
out of git). The template tracks `.claude/agents/`; local settings and the headroom marker are gitignored.
The MCP server is read at session start, so restart Claude Code from the new repo folder to use it.

## 6. Check, then the initial commit
```
git add -A                           # first: hooks only check tracked files, untracked files give a false green
uv run pre-commit run --all-files    # must be green, and must actually run (not "no files to check")
uv run git commit -F <msg-file>      # see the notes below
```
- Use `uv run git commit`. A plain `git commit` fails with "Executable `ruff` not found", because the hooks find
  ruff and mypy only inside the venv.
- Write the message to a file outside the repo (or a heredoc) and pass it with `-F`: a plain `git commit` opens an
  editor, which an agent cannot use. Hooks run twice (pre-commit, then commit-msg), so expect long output.
- The first commit goes straight to `master`. The branch must exist before protection can be set.
- Commitlint rules (see `commitlint.config.js`):
  - format: `type(scope): subject`
  - type is one of `ci`, `docs`, `feature`, `fix`, `refactor`, `revert`, `test`
  - scope is required, at least 3 characters
  - subject is 10-100 characters, with no trailing dot
  - a blank line, then a body of at least 30 characters, every line at most 120 (a trailer line counts too)
  - header is at most 120 characters
  - Example: `ci(setup): add project tooling and CI workflows`
- End the commit message with the attribution line the harness gives you, if it gave one.

## 7. Create the GitHub repo and push
```
gh repo create <login>/{{PROJECT_NAME}} --public --source . --remote origin --push
```
Use `--private` if the user asked for private.

## 8. Branch protection on `master`
Do this after the first push. Write `prot.json` outside the repo (or delete it afterwards):
```json
{
  "required_status_checks": {
    "strict": false,
    "contexts": [
      "commit-msg-checks",
      "pre-commit-checks",
      "unit-tests",
      "integration-tests",
      "coverage-check / tests-coverage"
    ]
  },
  "enforce_admins": false,
  "required_pull_request_reviews": null,
  "restrictions": null,
  "allow_force_pushes": false,
  "allow_deletions": false
}
```
```
gh api -X PUT repos/<login>/{{PROJECT_NAME}}/branches/master/protection --input prot.json
```
- With Docker, add `"docker-build"` to `contexts`.
- The names must match the workflow job names exactly (`coverage-check / tests-coverage` is the reusable workflow's
  `<job> / <inner job>`). A required check that never runs blocks every PR forever.
- Private repos on a free GitHub plan cannot use branch protection. Tell the user and skip this step.
- `enforce_admins: false` lets the owner still push directly to `master` (used for repo-setup commits).

## 9. Verify
- `gh repo view` shows the repo, with the right visibility and default branch `master`.
- `gh api repos/<login>/{{PROJECT_NAME}}/branches/master/protection --jq .required_status_checks.contexts` lists the checks.
- `git log --format=%ae` shows only the noreply address.
- `git status` is clean, and `.claude/settings.local.json`, `.mcp.json`, `.env` and `.tokensave/` are not tracked.
- Search the repo for the placeholder names (step 3.5). The result is empty.
- Update the user's own notes (CONTEXT/README of the surrounding project) with the repo link, if they keep any.

## Gotchas
- **Template repo CI:** the check jobs skip themselves in a repo marked as a template (`is_template`), so the
  placeholders do not fail them here. Projects made from it are not templates, so the checks run there.
- **No tests yet:** `pytest -m unit` exits with code 5, so CI on the first PR fails until it adds tests. That fits TDD:
  the first feature PR brings its tests.
- **Python version:** it comes from `uv init` (`.python-version`, `requires-python`). Ruff and mypy infer their target
  from those. The Dockerfile has its own `ARG PYTHON_VERSION` default; CI passes `.python-version` to it, so keep the default in sync.
- **Coverage gates** live in `.github/workflows/tests-coverage-check.yaml` (unit 100, integration 95, combined 100).
  Change them there if a project needs different numbers.
- **After protection is on,** every change goes through a branch and a PR built from `.github/pull_request_template.md`,
  with all checks green (`gh pr checks <n> --watch`). Direct pushes to `master` are for repo setup only.
- **Strict ruff:** the full rule set is in `pyproject.toml`. `PD901` (`df` name) is ignored on purpose, the complexity
  limit is 5, and `tests/*` has extra ignores. If code needs `exec` or `eval`, mark that one line with a `# noqa`.
- **Never commit** `.env`, API keys, `.claude/settings.local.json`, `.mcp.json` or `.tokensave/`. Settings go in `.env.example`
  (kept in sync, see `CLAUDE.md`); keys are entered by the user at runtime.
- **uv only.** `CLAUDE.md` forbids pip, poetry and conda.
- **Plans and specs** go in `plans/<feature>/PLAN.md` and `specs/<feature>/SPEC.md` (`CLAUDE.md`).
- **Docker:** the `docker-build` check runs `docker build` in CI. Run it locally too if Docker is installed. The first
  local build is slow (it pulls the base images and installs all dependencies); later builds use the cache.
  If it hangs on the first `RUN` step, check that Docker can start any container at all
  (`docker run --rm python:3-slim echo hi`); restart Docker Desktop if that hangs too.
  The Dockerfile runs as a non-root user (uid 1000). The `docker-build` check also starts the container and fails if it exits, so set a real `CMD`; set `HEALTH_PATH` in
  the workflow to check an HTTP endpoint too.
- **Template maintenance:** when this setup improves in a real project, copy the generic parts back into this folder
  and keep this file in sync. Keep everything here free of project and personal names.
