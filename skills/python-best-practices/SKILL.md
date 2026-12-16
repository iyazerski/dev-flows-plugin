---
name: python-best-practices
description: Python rules that ruff and ty can't enforce, including FastAPI, SQLAlchemy, and dataframe code. Use when writing, reviewing, refactoring, or debugging Python code.
metadata:
  when-files: pyproject.toml, setup.py, setup.cfg, requirements*.txt, uv.lock, *.py
---

# Python best practices

This file assumes uv and repo hooks that run `ruff check`,
`ruff format`, `ty check`, and `pytest`. It lists only what those tools don't catch. If
the repo has no Python hooks, suggest that the user adopt `assets/pre-commit-config.yaml`
and the settings in `assets/pyproject.toml`.

Read the matching reference before you change code that uses:

- FastAPI: `references/fastapi.md`
- SQLAlchemy: `references/sqlalchemy.md`
- pandas, Polars, PyArrow, or large files and query results: `references/dataframes.md`

## Tools

- Run Python and its tools with `uv run`, and add dependencies with `uv add`.
- Write code that passes the asset config even when the repo's config is weaker.
- Fix a lint instead of silencing it. If a rule is wrong for one line, use
  `# noqa: CODE` or `# ty: ignore[rule]` with a reason. Never silence a type error with
  `cast`, `Any`, or `# type: ignore`; fix the model or signature, or wrap an untyped
  library once in a typed function.

## Readability

- Keep or add concise docstrings for public classes, functions, and methods, even
  one-liners, and for private functions and methods with 10 or more lines of code.
  Describe the contract, not the signature. Short private helpers usually need none.
- For Pydantic models and dataclasses, even public ones, keep or add a class
  docstring only when it explains semantics, constraints, or usage that the
  fields and types don't convey.
- Keep or add a one-line comment above a loop, branch, or query to explain the
  block's purpose, e.g., `# Hash static files once at startup for cache busting.`
  Avoid narrating individual statements.
- Add a blank line between logical steps, for example after a loop before processing
  its results. Keep each block's comment directly above the code.

## Trust the types

- Don't re-check what types or models already guarantee: no redundant `isinstance`
  (narrowing a union is fine), no `hasattr` or `getattr(obj, "field", default)` on known
  classes, no `is not None` on non-optional values, and no `.get(key, default)` on
  validated data. If the type is wrong, fix the type.
- Make a parameter optional only when a real caller passes `None` or omits it.
- Parse untrusted data once at the boundary (requests, files, env, queues, third-party
  responses) and pass typed models inward, never `dict[str, Any]` or raw JSON.
- Use `Literal` or `StrEnum` for fixed string sets, and an enum instead of mutually
  exclusive bool flags.
- Don't add an ABC or `Protocol` for a single implementation. Add one when a second
  implementation or test fake needs it, in the consuming module.

## Pydantic

- Use Pydantic v2 (`model_validate`, `model_dump`, `field_validator`, `ConfigDict`).
- Let the model parse and convert (dates, `UUID`, `Decimal`, enums, `Field`/`Annotated`
  constraints) instead of pre-converting strings or validating after construction.
- Use `Model.model_validate_json(raw)` instead of `json.loads` + validation, and
  `TypeAdapter(list[Item])` instead of a wrapper model (validate item by item when bad
  items must be skipped or reported).
- Use `model_validate(obj, from_attributes=True)` instead of hand-written `to_dict` /
  `from_row` mappers for matching fields.
- Load settings once with `pydantic-settings` and pass them in; avoid scattered `os.getenv`.
- Use plain dataclasses for internal values never parsed from outside.

## Errors

- Catch only what you can handle around the smallest failing block; let the rest reach
  the boundary to be logged once.
- Never turn unexpected failures into values (`except ...: return None`, `{}`, `[]`, or
  `False`). Returning `None` for an expected "not found" is fine.
- Don't pre-check what the callee checks (like `path.exists()` before `open()`).
- Raise a small set of domain exceptions from business logic and map them to HTTP or
  exit codes at the boundary.
- Broad `except Exception` belongs only in a background loop that must survive one bad
  item (log with `logger.exception` and continue).

## Structure

- Prefer module-level functions over static-only classes or stateless single-method
  classes. Put code in its owning module, not `utils.py` or `helpers.py`, and delete
  pass-through wrappers.
- Keep no state in module globals, and build clients/connections at startup rather than
  import time.

## Async

- Never block the event loop in `async def`. Ruff catches `requests`, `open`, and
  `time.sleep`, but not sync DB sessions, sync SDK clients, or CPU work; use async
  clients, `asyncio.to_thread`, or plain `def` FastAPI routes/dependencies (a sync
  helper called from `async def` still blocks).
- Start tasks in `asyncio.TaskGroup`, use `asyncio.timeout()` for deadlines, and bound
  fan-out with a `Semaphore` or worker pool instead of unbounded `gather`.

## Tests

- Don't use docstrings in tests, fixtures, or test classes. Use descriptive names
  and short comments for non-obvious setup or expectations.
- Test through public entry points (`TestClient` / `ASGITransport`, CLI, service
  functions) against a real test database (in-memory SQLite or test Postgres), mocking
  only external services (e.g., `MockTransport`).
- Avoid bare `MagicMock()` (it hides renames); use a fake or `create_autospec`.
- Don't test the framework (e.g., Pydantic rejecting a missing field).
