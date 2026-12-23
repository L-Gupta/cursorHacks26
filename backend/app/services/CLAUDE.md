# backend/app/services/

## Purpose
The work behind the routes.

## Contents
- `__init__.py`: package description.
- `claude_analyzer.py`: `ClaudeAnalyzer.analyze_segment`: prompt, tool schema and parsing for
  deception signals.
- `ai_summary.py`: two investor summaries: of a transcript segment, or of a company in general.
- `market_data.py`: Yahoo Finance quotes, trending list and analyst insights, cached for 2 to 5
  minutes.
- `company_search.py`: company search through Yahoo. Profiles try Financial Modeling Prep first,
  then Yahoo.
- `earnings_stream.py`: finds an earnings call video by reading YouTube's search page.
- `chroma_store.py`: `ChromaStore.query_similar`, search in one collection per ticker. Has no way
  to add documents yet.
- `embeddings.py`: MiniLM vectors through ONNX, at most 8 texts at a time to save memory.
- `session_store.py`: in-memory session history, and credibility scores from 0 to 100, starting at
  100.
- `chunking.py`: placeholder, only a docstring.
- `sec_edgar.py`: placeholder, only a docstring.

## How it fits in
Called by `backend/app/api/`. Shared instances are created in `backend/app/dependencies.py`.

## Gotchas
- Yahoo and YouTube are read without an official API, so they can break without notice.
- The model name is `claude_model` in `backend/app/config.py`.
