# SQLAlchemy

## 2.x style

- Use the 2.x API: `DeclarativeBase` / `Mapped[...]` / `mapped_column()`, `select()` with
  `session.scalars()` / `execute()` / `get()`, and bulk `update()` / `delete()` /
  `insert().values([...])` instead of `session.query()` or object loops.
- For single-row lookups, use `scalar_one()` or `scalar_one_or_none()`; `first()`
  without `order_by` returns an arbitrary row and hides duplicates.

## Queries

- Filter, sort, paginate, count (`select(func.count())`), and aggregate in SQL, never by
  loading rows into Python.
- Eager-load iterated relationships with `selectinload` or `joinedload`, and set
  `lazy="raise"` so missed loads fail in tests instead of causing N+1 queries (or
  `MissingGreenlet` under asyncio).
- Avoid select-then-insert races: enforce uniqueness with a constraint + `IntegrityError`
  or dialect `on_conflict_do_update()`.
- Change state atomically with a conditional `update(...).where(id == ..., status == ...)`
  checking row count, or lock with `with_for_update()`, instead of read-check-write.
- Stream large results with `yield_per()` or read directly into a dataframe (see
  `dataframes.md`), and verify new filters/sorts on large tables can use an index.

## Sessions and transactions

- One session per request/job/unit of work; never share across tasks or store in globals.
- Commit once at the end of the service function, never inside repositories or loops.
  Call `session.begin()` only where you open the session (if a dependency already
  queried it, a transaction is already open and `begin()` raises).
- Set `expire_on_commit=False` on `AsyncSession` so reading attributes after commit
  doesn't trigger a failing lazy reload.

## Migrations

- Generate migrations with `alembic revision --autogenerate`, then edit as needed.
