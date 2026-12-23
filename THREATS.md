# Threats

Anything that harms production or could: security holes, bugs, rough edges. How to handle each
level is in `.claude/rules/threats.md`.

IDs count up (T-01, T-02, ...) and are never reused. Once fixed, an entry shrinks to its ID and
title and moves to the bottom. Never write a secret's value or exploit steps here.

```
### T-01: <short title>
- **Found:** YYYY-MM-DD, on <branch>
- **Location:** <files or service>
- **Problem:** <what's wrong and what it could cause>
- **Fix:** <what needs to change>
```

## High

## Medium

### T-01: Outside HTML is shown without cleaning
- **Found:** 2026-12-23, on chore/project-template (already on main)
- **Location:** `frontend/src/App.tsx`, `backend/app/services/market_data.py`
- **Problem:** Analyst report titles from Yahoo are inserted as raw HTML, so unexpected markup would run in the user's browser
- **Fix:** Show them as text, or sanitise them first

### T-02: AI endpoints have no limit
- **Found:** 2026-12-23, on chore/project-template (already on main)
- **Location:** `backend/app/api/routes_company.py`, `backend/app/api/routes_analyze.py`
- **Problem:** Anyone who can reach the API can trigger paid Claude requests without limit
- **Fix:** Rate limit them, and cache company insights

### T-03: The price chart is invented
- **Found:** 2026-12-23, on chore/project-template (already on main)
- **Location:** `frontend/src/lib/mockChart.ts`, `frontend/src/App.tsx`
- **Problem:** The 24-hour chart is random data around the current price, and could be taken for real history
- **Fix:** Load real history, or label it as sample data

## Low

### T-04: The README describes features that don't exist
- **Found:** 2026-12-23, on chore/project-template (already on main)
- **Location:** `README.md`
- **Problem:** SEC ingestion, contradiction search and speaker screens are described as working, and Finnhub as the data source
- **Fix:** Separate what works from what is planned

## Fixed

One line each: `- T-01: <short title>`
