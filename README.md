> [!IMPORTANT]
> **Frozen / unmaintained repository.**
> This project is no longer maintained and is kept online only for its existing Streamlit deployment.

# Sun-Glare-Aware Router

`Sun-Glare-Aware Router` is a Streamlit app that compares driving route alternatives and estimates which one is less likely to put low sun directly in front of the driver.

In plain words: you choose an origin, a destination, a date, and a departure time, and the app tries to answer:

> "If I leave at this time, which route is less likely to be uncomfortable or risky because of sun glare?"

The repository documents local use and optional Streamlit Community Cloud deployment; this README does not confirm that a live deployment is currently available.

## Why This Repo Exists

Most route planners optimize for time or distance. This project explores a different question: whether two similar routes may expose the driver to very different sun-glare conditions.

This can be useful for trips such as:

- commuting early in the morning or late in the afternoon,
- comparing alternative road corridors before leaving,
- experimenting with route scoring models that include environmental conditions,
- building a routing prototype for research, demos, or decision support.

The app is not trying to replace a navigation product. It is a lightweight decision aid focused on one specific factor: direct solar glare.

## What The App Does

The app:

1. geocodes an approximate origin and destination,
2. lets the user refine both points by clicking the exact place on two separate maps,
3. requests one or more candidate routes from an OSRM-compatible backend,
4. computes the sun position for the selected departure date, time, and timezone,
5. evaluates glare risk along each route as the trip progresses,
6. recommends the route with the lowest estimated glare impact,
7. explains the result with summary metrics and a highlighted high-risk segment.

The interface also includes:

- an ES/EN language toggle,
- a route comparison table,
- a debug panel with provider and scoring details,
- a pre-filled demo trip from Madrid to Burgos so the app is easy to try.

## How The Scoring Works

The current model is intentionally simple enough to understand and modify:

1. Each route geometry is split into segments.
2. Trip duration is distributed across those segments according to segment length.
3. The app recomputes the sun position near the midpoint of every segment at the estimated time the driver would reach it.
4. It compares segment direction with the sun azimuth.
5. It increases the penalty when the sun is low and reduces it to zero when the sun is below the horizon.
6. It aggregates those segment penalties into a normalized glare score between `0` and `100`.

Besides the final score, the app also reports:

- high-risk time,
- high-risk distance,
- peak-risk moment,
- approximate kilometer where peak risk occurs,
- the highest-risk segment on the map.

## What This Repo Is Good For

This repository is a good fit if you want:

- a small, readable Streamlit app,
- a public-demo-friendly routing prototype,
- a starting point for route scoring experiments,
- provider swapping through configuration instead of UI rewrites,
- a project that works locally and can be deployed easily.

## What This Repo Is Not

This repository is not:

- a production navigation system,
- a traffic-aware route optimizer,
- a safety guarantee,
- a full physical visibility model.

It does not model traffic, weather, buildings, trees, hills, windshield properties, vehicle orientation details beyond route bearing, or turn-by-turn timing precision.

## Typical User Flow

1. Open the app.
2. Keep the demo trip or search for a new origin and destination.
3. Click the exact origin point on the first map.
4. Click the exact destination point on the second map.
5. Choose the departure date, time, and timezone.
6. Generate routes.
7. Compare the suggested route, the alternatives, and the highlighted risk zone.

This makes the app more precise than a pure text-input workflow because the final analysis uses the coordinates confirmed on the maps.

## Repository Structure

- `app.py`: Streamlit UI and orchestration.
- `src/config.py`: environment-driven settings and timezone helpers.
- `src/geocoding.py`: pluggable geocoder interface and default Nominatim client.
- `src/routing.py`: pluggable router interface and default OSRM-compatible client.
- `src/solar.py`: timezone-aware sun-position lookup.
- `src/scoring.py`: glare scoring and route ranking.
- `src/pickers.py`: origin/destination picker state transitions.
- `src/mapview.py`: Folium map rendering for pickers and results.
- `src/cache.py`: small TTL cache and polite rate limiting.
- `src/utils.py`: shared helpers for geometry, formatting, and logging.
- `tests/`: unit tests for scoring, providers, map rendering, UI behavior, and state handling.

## Local Setup

This project targets Python `3.11+`.

Windows PowerShell:

```powershell
git clone https://github.com/DOKOS-TAYOS/Sun-Glare-Aware-Router.git
Set-Location Sun-Glare-Aware-Router
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

Linux:

```bash
git clone https://github.com/DOKOS-TAYOS/Sun-Glare-Aware-Router.git
cd Sun-Glare-Aware-Router
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e '.[dev]'
```

### Run locally

From the repository root, start Streamlit:

```text
python -m streamlit run app.py
```

Stop the local server with `Ctrl+C` in that terminal.

### First demonstration

For a non-personal example, search for **Rotterdam Centraal** as the origin and
**Delft Station** as the destination, confirm the map points, choose a date,
time, and `Europe/Amsterdam`, then select **Generate routes**. The comparison
shows the provider's candidate routes, the suggested route, estimated glare
score, high-risk time and distance, and the peak-risk segment. The score is a
relative output of this project's heuristic, not a probability or a validated
measure of collision risk; a lower score only means a lower estimated glare
penalty under this model.

The default geocoder and router make network requests to public Nominatim and
OSRM-compatible services. Their availability, coverage, response, rate limits,
and terms are outside this repository's control; the public OSRM endpoint is a
demo service and may return only one route. Map tiles also depend on an external
provider and its usage policy. For local checks that must not contact those
services, run the provider tests, which use simulated responses:

```powershell
python -m pytest tests/test_providers.py tests/test_scoring.py
```

```bash
python -m pytest tests/test_providers.py tests/test_scoring.py
```

These tests verify parsing and scoring behavior with fixtures; they do not
verify the live providers' current availability.

## Configuration

The app is configured through environment variables.

| Variable | Purpose | Default |
| --- | --- | --- |
| `SUNROUTER_GEOCODER_PROVIDER` | Active geocoder implementation | `nominatim` |
| `SUNROUTER_GEOCODER_BASE_URL` | Geocoder endpoint | `https://nominatim.openstreetmap.org/search` |
| `SUNROUTER_REVERSE_GEOCODER_BASE_URL` | Reverse geocoder endpoint | `https://nominatim.openstreetmap.org/reverse` |
| `SUNROUTER_GEOCODER_MIN_INTERVAL_S` | Minimum delay between geocoding calls | `1.0` |
| `SUNROUTER_ROUTER_PROVIDER` | Active router implementation | `osrm` |
| `SUNROUTER_ROUTER_BASE_URL` | OSRM-compatible route endpoint root | `https://router.project-osrm.org/route/v1` |
| `SUNROUTER_ROUTER_MIN_INTERVAL_S` | Minimum delay between routing calls | `1.0` |
| `SUNROUTER_ROUTING_PROFILE` | Routing profile name | `driving` |
| `SUNROUTER_MAX_ALTERNATIVES` | Maximum number of candidate routes kept | `3` |
| `SUNROUTER_USER_AGENT` | Request header for public providers (include a contact URL or email) | `sun-glare-router/0.1.0 (+https://github.com/DOKOS-TAYOS/Sun-Glare-Aware-Router)` |
| `SUNROUTER_HTTP_TIMEOUT_S` | HTTP timeout in seconds | `10` |
| `SUNROUTER_CACHE_TTL_S` | In-memory cache duration in seconds | `900` |
| `SUNROUTER_DEFAULT_TIMEZONE` | Default IANA timezone in the UI | `Europe/Madrid` |
| `SUNROUTER_LOG_LEVEL` | Application and provider log verbosity | `INFO` |

## Provider Notes

The default configuration uses public OpenStreetMap ecosystem services:

- Nominatim for geocoding and reverse geocoding ([usage policy](https://operations.osmfoundation.org/policies/nominatim/)),
- an OSRM-compatible endpoint for routing (public demo only; prefer self-hosting for real traffic),
- OpenStreetMap-based tiles for map display ([tile usage policy](https://operations.osmfoundation.org/policies/tiles/)).

OSM map data is under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/) — © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Set `SUNROUTER_USER_AGENT` to a descriptive string that includes a contact URL or email before hitting public providers.

That is convenient for local demos and light experimentation, but it is not suitable for heavy production traffic. For more demanding use cases, point the app to your own infrastructure or to supported third-party services with appropriate usage terms. See `THIRD_PARTY_NOTICES.md` for a fuller summary.

## Swapping Providers

The project separates UI logic from provider implementations, so changing infrastructure does not require rewriting the app flow.

Examples:

- point `SUNROUTER_ROUTER_BASE_URL` to a self-hosted OSRM instance while keeping `SUNROUTER_ROUTER_PROVIDER=osrm`,
- replace the geocoder by implementing the `Geocoder` protocol and updating `build_geocoder`,
- replace the router by implementing the `Router` protocol and updating `build_router`.

## Streamlit Community Cloud Deployment

The steps below describe a possible deployment path; they do not assert that a hosted app is live or available.

The repository includes the files Streamlit Community Cloud usually expects:

- `app.py` at the repository root,
- `requirements.txt` at the repository root,
- `.streamlit/config.toml`,
- `.streamlit/secrets.toml.example`.

To deploy:

1. Push the repository to GitHub.
2. Create a new app in Streamlit Community Cloud.
3. Select the repository, branch, and `app.py` as the main file.
4. If needed, copy values from `.streamlit/secrets.toml.example` into the Streamlit Secrets manager.
5. Deploy.

Local `.env` files and project-level `.streamlit/secrets.toml` files should stay out of git. Only templates such as `.env.example` and `.streamlit/secrets.toml.example` should be committed.

## Security Notes

This repo is prepared to work with GitHub security features:

- Dependabot checks Python dependencies and GitHub Actions every week.
- CI runs Ruff, Pyright, and the test suite on Windows and Linux pull requests.
- CodeQL should use GitHub's default setup, configured from the GitHub security settings page.

Do not add a `.github/workflows/codeql.yml` workflow while CodeQL default setup is enabled. GitHub treats that as an advanced CodeQL configuration and rejects the uploaded scan results when both modes are active.

For Streamlit Community Cloud:

- keep real secrets only in the Streamlit Secrets manager,
- keep `.env` and `.streamlit/secrets.toml` local and uncommitted,
- prefer `https` provider URLs for deployed apps,
- use plain `http` only for local development endpoints such as `localhost`.

The app validates provider URLs, routing profile names, request timeouts, cache duration, and route-alternative limits when it starts. If a deployment setting is unsafe or unusable, Streamlit shows a configuration error instead of making a risky request.

## Testing

Run the test suite with:

```bash
python -m pytest
```

Useful quality checks for development:

```bash
ruff check . --fix
ruff format .
pyright
```

The automated tests avoid live network calls and focus on the parts that matter most in this project: geometry, scoring, provider parsing, state handling, and UI rendering behavior.

## Limitations

- Public routing providers may return only one route for some trips.
- Segment timing is estimated from total duration rather than turn-by-turn timings.
- The model focuses on direct solar alignment, not full visual obstruction.
- Results are advisory and should not be treated as a driving safety guarantee.

## License And Attribution

- The repository code is released under the [MIT License](LICENSE).
- Runtime libraries and OSM/Nominatim/OSRM/tile notices are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- OpenStreetMap data is © OpenStreetMap contributors and licensed under [ODbL](https://opendatacommons.org/licenses/odbl/); public Nominatim, OSRM demo, and tile policies still apply separately.
- Map attribution must remain visible when OpenStreetMap-derived tiles are used (do not hide the Leaflet credit control). The app also shows a short data-source caption in the UI.
