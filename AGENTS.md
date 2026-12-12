# AGENTS.md

## Project
Workbench: my engineering toolbox. The Python 3.12 + FastAPI
template lives in `template-python/`.

## Commands (run from `template-python/`)
- Install: `make install`
- Test: `make test`
- Lint: `make lint`
- Format: `make format`
- Type check: `make typecheck`
- Everything: `make check` (run before every commit)
- Run locally: `make run`
- Docker: `make docker-build`, `make docker-run`

## Rules
1. Always add or update a test for every code change.
2. Run `make check` and make sure it passes before saying work is done.
3. Never commit secrets (passwords, API keys, .env files).
4. Use `uv` for Python packages. Never use `pip install`.
5. Add type hints to every function (mypy strict is on).
6. Docker images must be small, run as non-root, and have a HEALTHCHECK.
7. Commit messages use Conventional Commits: feat:, fix:, docs:, ci:, chore:
8. One idea per commit. Do not edit unrelated files.
9. Explain changes in plain, simple language. I am still learning.

## Layout
- `template-python/app/`: application code
- `template-python/tests/`: tests
- `.github/workflows/ci.yml`: CI checks
- `docs/`: specs, decisions (ADRs), playbooks

## When unsure
Ask me a question before making large changes.