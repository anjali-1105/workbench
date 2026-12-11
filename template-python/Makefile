.RECIPEPREFIX = >
.PHONY: install test lint format typecheck check run docker-build docker-run

install:
> uv sync

test:
> uv run pytest

lint:
> uv run ruff check .

format:
> uv run ruff format .

typecheck:
> uv run mypy app

check: lint typecheck test

run:
> uv run uvicorn app.main:app --reload

docker-build:
> docker build -t template-python .

docker-run:
> docker run --rm -p 8000:8000 template-python