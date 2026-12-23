# backend/app/models/

## Purpose
Pydantic models shared by routes and services.

## Contents
- `__init__.py`: package description.
- `schemas.py`: analysis request and response, tool result, contradiction, session snapshot, stock
  quote.
- `enums.py`: speaker roles and the 11 deception signal types.

## How it fits in
`frontend/src/types/analyze.ts` and `stock.ts` copy these by hand.

## Gotchas
- Company route models are in `api/routes_company.py`, not here.
