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
