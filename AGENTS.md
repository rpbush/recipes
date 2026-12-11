# AGENTS.md

## What this repo is

A personal fork of [Tandoor Recipes](https://github.com/TandoorRecipes/recipes), the self-hosted recipe manager (Django backend plus a Vue 3 frontend). Upstream is `TandoorRecipes/recipes` and its default branch is `develop`. This fork's `develop` has no local commits; it holds only upstream history and is not kept in sync automatically.

## Rules

- Do not restructure, reformat or rename upstream files. Keep any local change minimal and self-contained, so it rebases cleanly onto `upstream/develop`.
- Feature work that belongs upstream goes to TandoorRecipes as a PR from a topic branch, and only when the owner asks; never open PRs or issues against upstream on your own.
- Translation commits ("Translated using Weblate") come from upstream. Never edit `cookbook/locale/` or `vue3/src/locales/` by hand.
- Use a topic branch and open a PR. Do not push straight to `develop`.
- Never commit secrets or real configuration. `.env.template` is the only env file that belongs in git.

## Layout

- `cookbook/`: the Django app (models, API, `cookbook/tests/`)
- `recipes/`: the Django project settings (`recipes/test_settings.py` is used by the tests)
- `vue3/`: the Vue 3 and Vite frontend (yarn)
- `docs/`: the MkDocs documentation (`mkdocs.yml`)

## Verify

- Backend tests: `pytest` (config is in `pytest.ini`; it runs with xdist and coverage).
- Frontend: `cd vue3 && yarn install && yarn build`
- CI lives in `.github/workflows/ci.yml`; follow it for the exact versions.

## Offloading work to a local-model CLI agent (maintainer's workstation only)

On the maintainer's main workstation, `opencode` is set up with two
self-hosted models (a Qwen4 model on a home server and a smaller local Qwen
model), so a session there can hand small jobs to a separate CLI agent instead
of spending its own context and vendor usage on them. Both models are
self-hosted, so work given to them stays on the maintainer's own
infrastructure. This applies on that workstation only; anywhere else, check
what is installed first.

- **What to offload:** light admin work, simple coding tasks, online lookups
  and other small, self-contained jobs. Give the agent one clear task and the
  paths it needs. You stay responsible for the result: read it and check it
  before you rely on it. Commits and pushes stay with you.
- **How to start one:** `o4 "<task>"` runs one job on the server model,
  `o9 "<task>"` runs one job on the local model, and `oc` is the same wrapper
  for anything else. Always go through these wrappers: they supply the
  credentials. The agent works in the directory it is started in. Put
  `OPENCODE_ENABLE_EXA=1` in front of the command when the task needs web
  search; the search queries are the one part that goes to an external
  service, so keep private data out of a task that has it turned on.
- **Exit watcher, required.** Whoever starts a CLI agent (opencode or any
  other) must hold a watcher that notifies that same session, inside its own
  terminal interface, when the agent exits. Use your harness's own mechanism:
  in Claude Code, start the agent with Bash `run_in_background` (the session
  is notified when it exits) or watch it with Monitor; in other CLIs, their
  equivalent tracked background task. If yours has none, run the agent in the
  foreground within the tool's time limit, so that the call returning is the
  notice. A log file, a marker file, mail or any other place nobody is
  watching is not a watcher, and neither is a detached process (`nohup`, `&`,
  `setsid`, a detached tmux) that reports nothing back to your session. The
  agent's output may go to a file; the exit notice may not. If the agent has
  exited and no notification appeared in your session, the wrong watcher is
  configured: fix it before you start another agent. Start agents
  non-interactively (`o4`, `o9`, `oc run`), not in the interactive `oc`
  screen.
