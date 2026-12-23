# frontend/src/

## Purpose
Application source.

## Contents
- `App.tsx`: the whole working interface: search, trending, quote, chart, analyst outlook, video
  and AI insight.
- `main.tsx`: starts React.
- `index.css`: Tailwind and global styles.
- `vite-env.d.ts`: types for `VITE_` variables.
- `__init__.ts`: documentation only, exports nothing. The same goes for every `__init__.ts` below.
- `lib/`: API client and the sample chart.
- `types/`: API types.
- `components/`: planned screens, all placeholders.
- `hooks/`: planned Deepgram hook, a placeholder.
- `styles/`: colour constants.
- `assets/`: empty apart from documentation.

## How it fits in
`App.tsx` uses `lib/` and `types/`, and none of `components/` or `hooks/`.

## Gotchas
- The 24-hour price chart is random data from `lib/mockChart.ts`, not real history.
