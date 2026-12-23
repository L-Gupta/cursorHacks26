# backend/app/

## Purpose
The FastAPI application.

## Contents
- `__init__.py`: package description.
- `main.py`: creates the app, sets CORS and mounts the routers. Extra origins come from
  `CORS_ORIGINS`.
- `config.py`: `Settings`, read from the root `.env`, then `.env.local`, then `backend/.env`.
  Later files win.
- `dependencies.py`: shared instances for route handlers: settings, Chroma, embeddings, Claude,
  sessions.
- `api/`: route handlers.
- `models/`: request, response and enum types.
- `services/`: the actual work.

## How it fits in
Request flow: `api/` validates with `models/`, gets instances from `dependencies.py`, calls
`services/`.

## Gotchas
- `finnhub_api_key` and `deepgram_api_key` are loaded, but no backend code uses them.
