# fastapi_layered

Layered FastAPI example from the Habr article [«Слоистая архитектура на FastAPI»](https://habr.com/ru/articles/761712/).

The template separates HTTP, business logic, and persistence so the domain does not import the framework or the ORM session directly.

```text
HTTP request
    -> presentation/rest          Pydantic schemas, route handlers
    -> application                 use cases and dependency wiring
    -> domain                      models and repository interfaces
    -> infrastructure/database     SQLAlchemy, Alembic, transactions
    -> SQLite
```

## Layout

```text
src/
├── presentation/rest/     # orders, products
├── application/           # authentication wiring, orders
├── domain/                # users, orders, products, authentication
├── infrastructure/
│   ├── application/       # app factory
│   ├── database/          # session, tables, repositories, Alembic
│   ├── errors/
│   └── models/
└── main.py
```

Transactions live in `src/infrastructure/database/transaction.py`. Schema changes go through Alembic (`alembic.ini`, `src/infrastructure/database/migrations`).

## Run

Python 3.11. Dependencies are in the Pipfile.

```bash
pipenv install
pipenv run alembic upgrade head
pipenv run uvicorn src.main:app --reload
```

The default database is a local SQLite file, `db.sqlite3`, from `src/config`. Apply migrations before the first start.

## What this repository is

A readable example of the layer split, with Ruff, Black, isort, and mypy configured in `pyproject.toml`.

It does not include Redis, Docker Compose, GitHub Actions, or a test suite. Those belong in a service that is actually deployed, not in this example.
