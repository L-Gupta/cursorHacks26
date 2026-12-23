# TODO: EarningsLens (cursorHacks26)

The whole plan: scope, long-term goal, and every feature in build order. Written for the Claude
agents building the project. `PROGRESS.md` is the user's short view of where we are now.

> Drafted on 2026-12-23 from the README and the code. Features marked `paused` are suggestions the user
> has not agreed to. Change one to `todo` to approve it.

## Goal

An investor follows an earnings call and sees, as it happens, which statements are evasive and which contradict what
the company said before. Done means a real call can be analysed from start to finish in the browser.

## Scope

**In scope:** company search and quotes, transcript scoring with 11 signal types, contradiction search against SEC filings,
credibility per speaker, and a report to download.

**Out of scope:** not recorded. To be decided by the user.

## How agents use this file

1. Pick the first feature, top to bottom, that is `todo` and whose dependencies are all `done`.
   If one is already `in-progress`, continue that one instead.
2. Set it to `in-progress` and make it the current task in `PROGRESS.md`, with its sub-tasks.
3. When every sub-task is ticked, set it to `done`, then update Completed and Next in `PROGRESS.md`.
4. If nothing can be picked, stop and tell the user why.

| Status | Meaning |
|---|---|
| `todo` | Ready once its dependencies are done |
| `in-progress` | Being built |
| `paused` | Waiting on the user. Say what for |
| `human-only` | Agents must not touch it. Say why |
| `done` | Every sub-task finished |

Agents may change statuses and add features the user agreed to. Changing the goal, the scope or the
order is the user's call: suggest it, don't do it.

## Roadmap

Milestones in order, each one a usable step toward the goal. Features inside are in build order.

```
### Milestone 1: <what works at the end of it>
- **<Feature>** · slug: `<slug>` · status: todo · depends on: none
  - <what it does and why it's needed>
```

### Milestone 1: Company dashboard
- **Search, quotes, trending and analyst outlook** · slug: `market-dashboard` · status: done · depends on: none
- **AI company insight** · slug: `company-insight` · status: done · depends on: `market-dashboard`
- **Transcript scoring API** · slug: `analyze-api` · status: done · depends on: none
  - `POST /analyze/`. No screen calls it yet.
- **Render and Vercel deployment** · slug: `deployment` · status: done · depends on: none

### Milestone 2: Analyse a pasted transcript
- **Transcript screen** · slug: `transcript-ui` · status: paused · depends on: `analyze-api`
  - Paste a segment, see its signals and the speaker's credibility.
- **SEC filing ingestion** · slug: `sec-ingest` · status: paused · depends on: none
  - Fetch, split and index filings, so contradiction search has something to search.
- **Backend tests** · slug: `backend-tests` · status: paused · depends on: none
  - Replace the placeholder test, with Claude and Yahoo Finance faked.

### Milestone 3: Live calls
- **Live audio through Deepgram** · slug: `live-audio` · status: paused · depends on: `transcript-ui`
- **PDF report** · slug: `report-export` · status: paused · depends on: `transcript-ui`

## Later

Ideas that aren't part of the plan yet. Agents don't pick from here.
