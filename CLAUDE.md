# EarningsLens (cursorHacks26)

A company research dashboard with live quotes and AI insight, built toward spotting evasive language in earnings calls.

Built for investors at a Cursor hackathon in 2026. Today a user searches for a company and sees its price, analyst outlook, a video of
its earnings call and a short AI summary. Scoring a transcript for deception works as an API, but no screen uses it.

## Commands

```bash
cp .env.example .env     # ANTHROPIC_API_KEY is needed for anything AI

# Backend (http://localhost:8000). Run from the repo root, imports are `backend.app.*`
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --reload --host 127.0.0.1 --port 8000

# Frontend (http://localhost:5173)
cd frontend && npm install && npm run dev

# Both in Docker
docker compose up --build     # or start.bat on Windows

# From the project root: every check. This is the definition of "done".
bash scripts/verify.sh
```

## Layout

Every folder has its own `CLAUDE.md`, and each one builds on those below it. This file is the top.
Start here and go deeper only when you need detail. Rules: `.claude/rules/context-sync.md`.

| Path | What it is |
|---|---|
| `backend/` | FastAPI API: market data, company lookup, Claude analysis |
| `frontend/` | React and TypeScript dashboard, built with Vite |
| `Dockerfile` | Backend image for Render. Downloads the embedding model at build time |
| `docker-compose.yml`, `start.bat` | Local development stack |
| `render.yaml`, `vercel.json` | Deployment: backend on Render, frontend on Vercel |
| `docs/specs/` | One spec per feature, from `_TEMPLATE.md` |
| `scripts/verify.sh` | Compiles the backend, runs its tests, then typechecks and builds the frontend. CI runs the same script |
| `TODO.md` | The whole plan for agents: goal, scope, every feature in build order |
| `PROGRESS.md` | Where we are now, for the user: current task, next task, completed |
| `DECISIONS.md` | Why things are the way they are. Check before proposing a design change |
| `THREATS.md` | Open threats by level, fixed ones at the bottom |
| `.claude/rules/` | Working rules, loaded automatically |

## Keep the project files current

After every finished sub-task, feature or other change to the codebase, update these before moving
on, without being asked. Commit them together with the change.

| File | What to do |
|---|---|
| `PROGRESS.md` | Tick the sub-task and update the status bar. Move a task to Completed only when every sub-task is ticked, then set Next from `TODO.md` |
| `TODO.md` | Change a feature's status when it starts, pauses or finishes. Add features the user agreed to |
| `DECISIONS.md` | Add an entry for each important technical choice: what we chose and why |
| `THREATS.md` | Log new threats, close fixed ones |
| Nested `CLAUDE.md` files | Update the changed folder's file, then its parents if their summary changed |

Read `PROGRESS.md` first in every session, then `TODO.md` to pick or plan work. If a file needs no change, leave it alone. Write only
what happened. If you're unsure a decision was final, mark it `Proposed`.

## Git workflow

- Never commit directly to `main`. Start each piece of work on a branch: `feat/<short-desc>`,
  `fix/<short-desc>`, `exp/<short-desc>` or `chore/<short-desc>`. HIGH threats get their own branch.
- One logical change per commit, made as each unit of work is finished.
- Conventional messages: `feat:`, `fix:`, `refactor:`, `test:`, `exp:`, `docs:`, `chore:`. Subject
  under 72 characters, no period at the end.
- Merge through a pull request. Merging is the user's call.
- Never force-push or hard-reset without explicit confirmation.

## Building a feature

1. Agree on the design first. Write a spec in `docs/specs/` for anything bigger than a small change.
   Mark it `in-progress` in `TODO.md` and make it the current task in `PROGRESS.md`, split into
   sub-tasks.
2. Write tests for the acceptance criteria, then implement.
3. Run `bash scripts/verify.sh` before committing. Fix the code, not the check: never skip, delete
   or loosen a test to get a pass.
4. Fix every open HIGH and MEDIUM threat, then push and open the PR.
5. Report what actually ran. Never claim a pass you didn't see.

## Threats

- Secrets live only in `.env`, which is gitignored. List every variable in `.env.example` with a
  dummy value.
- Log anything that harms production or could in `THREATS.md` as you notice it, and tell the user.
- HIGH: stop and fix it now on its own branch. MEDIUM: fix it on the feature branch before the PR.
  LOW: fix it when convenient. Name the IDs fixed in the PR description. Full steps:
  `.claude/rules/threats.md`.

## Project-specific rules

- Check whether a feature is real before building on it. The README describes the full vision, and much of it is
  scaffolding: SEC ingestion, live audio, demo mode, and the transcript and credibility screens.
- Stay within 512 MB of memory, Render's free limit: one worker, and no PyTorch.
- Secrets stay on the backend. Every `VITE_` variable is visible in the browser.
- Request and response types exist twice: `backend/app/models/schemas.py` and `frontend/src/types/`. Change both.
