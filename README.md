# Hackathon Champ

Full-stack workspace for student hackathon teams, built with FastAPI, React, TypeScript, SQLite, and MapLibre GL JS.

## Features

| View | Requires API Key | Description |
| :--- | :--- | :--- |
| **Brief** | Yes | Parses a hackathon URL or pasted rules into a structured summary, sponsor stack list, and judging rubric. |
| **Ideas** | Yes | Generates and scores 3 project ideas against the parsed rubric and tracks the selected concept. |
| **Champ** | Yes | Streaming SSE assistant with tool execution logs (`fetch_url`, `github_repo`, `search_free_apis`, `find_place`, `create_file`, and opt-in `run_python`). |
| **Map** | No | Tracks in-person hackathons on OpenFreeMap vector tiles with cached Nominatim geocoding, online events list, and GeoJSON overlays. |
| **Sprint** | No | Generates a time-boxed sprint schedule (`10%` setup, `50%` build, `15%` testing, `15%` polish, `10%` buffer) with a `75%` feature-freeze countdown and task checklist. |
| **Submission** | Yes | Drafts Devpost submission sections plus downloadable `README.md`, `pitch-2min.md`, and `demo-checklist.md` files (individual or `.zip`). |
| **Scaffold** | No | Generates a starter FastAPI + React project under `workspace_out/<project-slug>/`. |

## Tool Safety Controls

- `fetch_url`: HTTP/HTTPS only, blocks loopback and private IP ranges on all redirects, 10s timeout, 2 MB response limit.
- `github_repo`: Uses the GitHub REST API with optional `GITHUB_TOKEN` and a 200 KB file cap.
- `search_free_apis`: Searches the bundled `backend/data/public_apis.md` index locally.
- `find_place`: Rate-limited Nominatim lookup (`<= 1 req/s`) backed by SQLite caching.
- `create_file`: Restricted to `workspace_out/`, rejects path traversal (`../`) and payloads over 200 KB.
- `run_python`: Disabled unless toggled on in the UI; executes in an isolated temp directory (`python -I`) with a stripped environment, 10s timeout, and 1 MB output cap.

## Running Locally

```bash
cp .env.example .env
# Optional: add GEMINI_API_KEY in .env (Map, Sprint, and Scaffold work without a key)
python run.py
```

`run.py` creates `backend/.venv`, installs backend and frontend dependencies if needed, and starts both servers:

- Web UI: `http://localhost:5173`
- API: `http://localhost:8000`
- OpenAPI docs: `http://localhost:8000/docs`

## Testing & Build

```bash
cd backend && .venv/Scripts/python -m pytest -v
cd frontend && npm run build
```

## Credits

- Basemap tiles: [OpenFreeMap](https://openfreemap.org/) and [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL), rendered with [MapLibre GL JS](https://maplibre.org/).
- Geocoding: OpenStreetMap Nominatim.
- Public APIs index: derived from [public-apis/public-apis](https://github.com/public-apis/public-apis) (MIT).
