# frontend/src/types/

## Purpose
TypeScript types for API data.

## Contents
- `analyze.ts`: analysis, contradiction and session types.
- `company.ts`: profile, search result, video, AI summary and chart point.
- `stock.ts`: `StockQuote`.
- `__init__.ts`: re-exports the analysis and quote types.

## How it fits in
Must match `backend/app/models/schemas.py` and the models in `backend/app/api/routes_company.py`.
