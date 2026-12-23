# backend/app/api/

## Purpose
Route handlers, one file per area.

## Contents
- `__init__.py`: package description.
- `routes_analyze.py`: `POST /analyze/`. Scores a segment, looks for a contradiction, updates the
  speaker's credibility, records the event.
- `routes_company.py`: `/company`: search, profile, earnings video, and two AI summaries.
- `routes_market.py`: `/market`: quote, trending and analyst insights.
- `routes_report.py`: `GET /report/{session_id}`, everything recorded for a session.
- `routes_ingest.py`: `POST /ingest/{ticker}`. A placeholder that returns `not_implemented`.
- `routes_health.py`: `/health` and `/health/live`.

## How it fits in
Handlers call `backend/app/services/`. The dashboard uses only the company and market routes.

## Gotchas
- AI routes return 503 when `ANTHROPIC_API_KEY` is missing.
- Nothing fills the vector store, so `/analyze/` never finds a contradiction.
