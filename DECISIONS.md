# Decisions

Important choices about how this project is built, and why. Append-only: never rewrite an old entry: add a new one
that supersedes it.

```
## ADR-001: <the decision in a few words>
Date: YYYY-MM-DD
Status: Proposed | Accepted | Superseded by ADR-NNN
Context: what forced a choice
Decision: what we chose
Alternatives considered: what lost, and why
Consequences: what this makes easier and harder
```

---

The entries below were reconstructed on 2026-12-23 from the code, comments and git history. "Not recorded"
means the reason was never written down.

## ADR-001: Claude must answer through a tool call
Date: 2026-04-11
Status: Accepted
Context: Scores and signals have to be machine-readable
Decision: Force one tool call with a JSON schema for each request
Alternatives considered: Not recorded
Consequences: Reliable structure. The schema, prompt and types must change together

## ADR-002: Embeddings run on ONNX instead of PyTorch
Date: 2026-10-19
Status: Accepted
Context: Render's free plan has 512 MB of memory
Decision: Use the same MiniLM model through Chroma's ONNX runtime, built into the image
Alternatives considered: sentence-transformers with PyTorch, used before
Consequences: Fits in memory. The README still names sentence-transformers

## ADR-003: Yahoo Finance is the main market data source
Date: 2026-04-11
Status: Accepted
Context: Quotes and search should work without an API key
Decision: Call Yahoo's public endpoints, with Financial Modeling Prep as fallback for profiles
Alternatives considered: Finnhub, which the README still describes
Consequences: No key needed, but the endpoints are unofficial and can change or block us

## ADR-004: Session data lives in memory
Date: 2026-04-11
Status: Accepted
Context: Not recorded
Decision: Keep analysis history in a process-wide store
Alternatives considered: Not recorded
Consequences: No database to run. History is lost on restart, and only one worker is possible
