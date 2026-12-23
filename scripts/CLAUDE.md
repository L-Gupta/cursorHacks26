# scripts/

## Purpose
Developer scripts, run from the project root.

## Contents
- `verify.sh`: Compiles the backend, runs its tests, then typechecks and builds the frontend.
  Stops at the first failure.

## How it fits in
CI (`.github/workflows/ci.yml`) runs `verify.sh`, so a local pass and a CI pass mean the same
thing.

## Gotchas
- The only backend test is a placeholder, so a pass says little about the backend.
