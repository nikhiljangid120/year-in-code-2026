# 2026 Archive: Year in Code

An interactive 2026 developer archive built for the **DEV New Year Challenge** (`#newyearchallenge`, *Build Your 2026 Archive* + *Best use of Google AI*).

## Features

- Real verified 2026 GitHub milestones (`3,411+` contributions, `33` merged external OSS PRs, `13/20` unique external contributors on `nj-studio`, `14` forks)
- Filterable timeline (`All`, `Open Source`, `Products`, `Milestones`) and instant search
- **Google Gemini API (`gemini-2.0-flash`) recap generator**: enter a question and optional Gemini API key to synthesize the archive directly in the browser (with an instant offline fallback when no key is supplied)
- Zero runtime dependencies, MIT license

## Run Locally

Serve the folder with any static server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
