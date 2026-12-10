# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

Course materials for a cloud computing class, written mostly in Korean: lecture decks (`.ppt`/`.pptx`) at the root and hands-on labs in `10th-Practice_Material/` (the older `10주차_실습자료/` folder still holds the app, GitOps repos and student files). There is no root-level build. `testing/` is an empty scratch folder.

`10주차_실습자료/` contains untracked student and grading files (`attendance.xls`, `git_id.txt`, `*.xlsx`, `Final_Exercise*`). Do not stage them, so avoid `git add -A` and `git add .`.

## Layout that is not obvious

- `10주차_실습자료/todo-app-claude-agent/` is the app the labs work on. It is its own git repository (remote `getting-started-todo-app-gemini-agent-workflow`), recorded here as a gitlink with no `.gitmodules`. Commit app changes inside it.
- `todo-app-claude-agent-config_helm/` and `todo-app-claude-agent-config_kustomize/` are GitOps config repos (manifests only, pulled by Argo CD). Read the kustomize README's warning section before applying either; the two must not be applied to the same cluster together.
- `lab*/overlay/` holds only the files to be laid over a student's clone of the app. `apply-lab.sh` copies **every** file under `overlay/`, backing up differing files as `<file>.bak`:

  ```bash
  # Git Bash, from 10th-Practice_Material/
  ./apply-lab.sh lab01_issue-to-draft-pr <path-to-app-clone>
  ```

- The `CLAUDE.md`, `AGENTS.md` and `.claude/` files under `lab*/overlay/` are teaching content for the student's repo, not instructions for this one.
- Lab READMEs follow a sequence (Lab 1 → 2 → 3–4 → 5) tied to lecture slide numbers, and quote file names, commands and expected test counts. When changing an overlay or the app, update the matching README.

## Todo app commands

Run from `10주차_실습자료/todo-app-claude-agent/`.

Backend (Python 3.14, uv). Install from `requirements.txt` and always pass `--no-sync`: pytest and ruff are not in `pyproject.toml`, so a sync removes them.

```bash
cd backend
uv venv && uv pip install -r requirements.txt
uv run --no-sync pytest -q
uv run --no-sync pytest -q spec/routes/test_getItems.py            # one file
uv run --no-sync pytest -q spec/routes/test_getItems.py -k <name>  # one test
uv run --no-sync ruff check <changed files>
uv run --no-sync uvicorn src.main:app --reload --port 3000
```

SQLite's default location is under `/etc/todos`; set `SQLITE_DB_LOCATION` where that is not writable.

Client (React, Vite, TypeScript):

```bash
cd client
npm ci
npm run dev                  # proxies /api to 127.0.0.1:3000
npm run lint
npm run typecheck
npm run format-check
npm run build                # also copies dist/ into ../backend/src/static
```

Containers:

```bash
docker compose watch         # Traefik on localhost, Adminer on db.localhost, PostgreSQL
docker build --target test .
```

`compose.yaml` bind-mounts a gcloud ADC file and refuses to start without it (override the path with `GCLOUD_ADC_FILE`).

## Todo app architecture

- One FastAPI process serves the API and, when `backend/src/static/` exists, the built React app. That directory is build output; do not edit it.
- `src/persistence/__init__.py` picks PostgreSQL when `POSTGRES_HOST` or `POSTGRES_HOST_FILE` is set, otherwise SQLite, and re-exports its functions. A change to a storage function goes into `sqlite.py`, `postgres.py` and that export list.
- Request validation lives in `src/models.py` (`Category` and `Priority` are `Literal` types). In `ItemUpdate`, a `due_date`/`due_time` of `None` keeps the value and `""` clears it.
- Several item routes are also registered without the `/api` prefix.
- `src/ai/` uses Google ADK 2.x graph workflows: `agent.py` chooses the model and runs a workflow, `classifier.py` categorises new items, `planner.py` builds the daily briefing with read-only DB tools.
  - `AI_MODEL` selects Gemini or Claude (through LiteLLM); without it, Google credentials take precedence. With no credentials, AI is off.
  - AI failures return `None` and must never break item CRUD.
  - Tests in `spec/ai/` run the real ADK runtime and replace only the LLM (`FakeLlm` in `conftest.py`). Do not make real model calls in tests.
- Todo text is untrusted input to prompts. Keep it treated as data, keep agent tools read-only, and keep verifying model output against the DB.
