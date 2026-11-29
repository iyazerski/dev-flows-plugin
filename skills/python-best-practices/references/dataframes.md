# DataFrames and tabular data

## Which library

- **New code:** Polars lazy API (`scan_parquet`, `scan_csv`, `scan_ndjson`). Push column
  selection and filters into the scan, then `collect()` once or `sink_parquet()`.
- **I/O and interchange:** PyArrow (Parquet datasets, Arrow IPC, zero-copy handoff).
- **SQL over files:** DuckDB when the job reads like a query.
- **Existing pandas:** don't rewrite unasked; use `engine="pyarrow"`,
  `dtype_backend="pyarrow"`, and `usecols` / `columns`. Suggest Polars when slow.

## Pitfalls

- **Row loops:** avoid `iterrows`, `itertuples`, `apply(axis=1)`, `map_elements`, and
  `for row in df.rows()`. Use column expressions (`pl.when`, `str`/`dt`/`list`
  namespaces) and joins.
- **Growing in a loop:** never `concat` per iteration; collect parts in a list and concat
  once.
- **Intermediate CSV/JSON:** write Parquet between steps to preserve types and column
  pruning.
- **DB rows via ORM:** don't convert ORM objects to dicts to frames; use
  `pl.read_database_uri` (ConnectorX/ADBC) or `pl.read_database`, and aggregate in SQL
  first.
- **Mid-pipeline conversion:** don't bounce `to_pandas()` and back; convert only at the
  edge.
- **Untyped object columns:** parse dates and money at read time (`schema_overrides`,
  `try_parse_dates=True`, Polars `Decimal`), not as strings or Python objects.
- **Fragmented plans:** batch independent columns in one `with_columns([...])` call
  (expressions in one call can't reference each other), and don't `collect().lazy()`
  mid-pipeline.
- **Row order:** Polars streaming doesn't preserve order across `group_by`, joins, or
  `unpivot`; sort explicitly or pass `maintain_order`.
- **Pandas CoW:** `df[mask]["col"] = v` is a no-op under copy-on-write; use
  `df.loc[mask, "col"] = v`.
