# Development

## Set up

You need Python 3.12 or newer with [`uv`](https://docs.astral.sh/uv/) and Node.js 20 or newer.

```bash
uv sync --group dev
cd frontend && npm install
```

Run the backend and the frontend in two terminals. The frontend's dev server proxies `/api` and `/stream` to port 8766:

```bash
uv run uvicorn app.main:app --reload --port 8766
cd frontend && npm run dev
```

The backend needs the services of [Configuration](Configuration), or a `.env` that points at stand-ins.

## Checks

| Command | What |
|---|---|
| `uv run pytest` | backend tests |
| `uv run ruff check` | backend lint, including complexity limits and naming |
| `npm test` | frontend tests (Vitest, jsdom) |
| `npm run lint` | ESLint, with no warnings allowed |
| `npm run typecheck`, `npm run typecheck:tests` | TypeScript, for the code and for the tests |
| `npm run build` | the production build into `static/` |
| `npm run parity` | the pixel comparison below |
| `npm run parity:targets` | checks that every button and link on the phone screens can be hit within 44 px of its center |

The lint limits are depth 2, one level of nested callbacks and 30 lines per function in the frontend, and a complexity of 23, 66 statements and 22 branches in the backend. They only go down. Pre-commit runs ruff, mypy, Prettier, the typecheck and ESLint.

## How code is written

Test first: a commit with a failing test, then the commit that makes it pass. Dependencies are injected, so a test passes in a fake instead of patching a global: `install_services` in `app/bootstrap/services.py` builds the database, the cache and the other services once from the settings that `create_app` (in `app/bootstrap/app_factory.py`) made and keeps them on the app, and a test builds its own `Database` and gives it a fake cache. An architecture test checks that no route imports the database module. Tests never read the env file of the developer: the settings of a test are built in code, so a test never reaches a real Home Assistant or InfluxDB, and a test checks this. The tests of the spools context are in `tests/spools/`, and the architecture test checks that the domain of the context imports no framework, that other code reaches it only through `contracts.py` and `composition.py`, and that its interface and infrastructure layers do not import each other. The tests of the power context are in `tests/power/`, and the architecture test applies the same rules to it: a pure domain, an application without a framework or an adapter, contracts and composition as the only way in, and interface and infrastructure apart. The tests of the projects context are in `tests/projects/`, and the architecture test applies the same rules to it. The tests of the control context are in `tests/control/`, with the same rules, and those of the health and printing contexts are in `tests/health/` and `tests/printing/`, with the same rules again. The tests of the Moonraker client are in `tests/platform/`. The architecture test also checks that `app/platform/` imports no context, that `app/shared/` does no I/O, and that outside `app/bootstrap/` only the entry module and a few type names import from it. Names are whole words. Functions are short and flat, and return what their name says.

## The pixel comparison

`npm run parity` starts a mock backend with sample data and the dev server, screenshots every screen at the design's size (1360x860 for desktop, 390x844 for phone) under fixed conditions (clock, locale, time zone, fonts, no animation), and compares each with a reference image rendered from the design. A pixel differs when a colour channel is more than 24 apart, and a screen passes only when no pixel differs. The outputs, with the differing pixels in red, are in `frontend/parity/output/`.

The phone dashboard continues below the fold, so `frontend/parity/scrolled_screens.py` also compares it at fixed scroll positions. The tap target check covers those positions too.

The sample data is in `frontend/parity/fixture_data.py`. The same data makes the screenshots of the README: `python3 -m frontend.parity.take_screenshots`. The screens of failure detection use their own sample data, a detector that found a failed print, in `frontend/parity/detection_fixture.py`.

It needs Python 3 with Playwright (and its Chromium) and Pillow. `frontend/parity/README.md` has the details.

## Releases

Commits to `main` follow [Conventional Commits](https://www.conventionalcommits.org/): `feat` makes a minor version, `fix`, `perf`, `refactor` and `revert` a patch, and a breaking change a major one; `docs`, `style`, `test` and `chore` make none. The Release workflow checks the code, semantic-release writes the version and the changelog, and Build & Deploy builds the image and restarts the deployment.
