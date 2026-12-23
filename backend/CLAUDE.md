# backend/

## Purpose
Python backend of EarningsLens.

## Contents
- `__init__.py`: makes `backend` importable, so everything runs from the repo root.
- `app/`: the FastAPI application.
- `scripts/`: maintenance scripts, currently one placeholder.
- `tests/`: pytest package, currently one placeholder.
- `requirements.txt`: dependencies, with minimum versions rather than pins.
- `.env.example`: backend variables. The root `.env.example` is the main one.

## How it fits in
Used by the dashboard through `/api` in development, and directly by its address in production.
