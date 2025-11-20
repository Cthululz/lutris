# Repository Guidelines

## Project Structure & Module Organization
- `lutris/` holds core Python sources: GTK UI in `lutris/gui`, installer interpreter in `lutris/installer`, migrations, runner definitions, external services, and shared utilities.
- `bin/lutris` is the executable entry script; `share/` contains bundled resources (icons, UI files, scripts); `docs/` has user-facing docs; `po/` stores translations.
- Tests live in `tests/`, generally mirroring package paths; packaging assets sit in `debian/` and `lutris.spec`.

## Build, Test, and Development Commands
- `make dev` sets up local developer tools (ruff, mypy, nose2 stubs). Ensure PyGObject and GTK3 dependencies are installed from your distro first.
- Run the client from source with `./bin/lutris -d` once dependencies are available.
- `make sc` runs style and static checks (ruff lint/format in check mode plus mypy with the baseline); `make format` auto-fixes imports and formatting.
- `make test` executes the nose2 suite; `make cover` adds coverage HTML under `tests/coverage/`.

## Coding Style & Naming Conventions
- Python 3 with PyGObject; prefer 4-space indents and 120-character line limits enforced by `.editorconfig`.
- Follow PEP 8: snake_case for modules/functions, CapWords for classes, SCREAMING_SNAKE_CASE for constants. Keep UI code lean and reuse runners/services abstractions instead of adding options.
- Run `make sc` before opening a PR; do not introduce new mypy baseline entries unless coordinated.

## Testing Guidelines
- Add unit tests in `tests/` using `test_*.py` naming, matching package structure. Mock external services/runners and avoid mutating user/system state in fast tests.
- If tests generate `tests/fixtures/pga.db`, clean it as the test targets do; review coverage output from `make cover` via `tests/coverage/index.html`.

## Commit & Pull Request Guidelines
- Branch from `master` and keep changes focused. Coordinate large features or roadmap-impacting work with maintainers before coding.
- Use concise, present-tense commit messages (e.g., `Handle missing itch.io token`). Reference issues in PR titles or descriptions with `(Fixes #NNNN)` when applicable.
- PRs should explain intent, implementation notes, manual test results, and include screenshots for UI-visible changes. Link related tickets and call out new dependencies or settings.
