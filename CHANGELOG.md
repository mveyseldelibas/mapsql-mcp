# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [SemVer](https://semver.org/).

## [0.2.2] - 2026-12-19

Hardening, follow-up to 0.2.1. No row values could be read through these, but they revealed statistics and metadata
(row counts, sizes, a view's SQL, the extent and histogram of a geometry column) of tables outside the allowlist.

### Security
- PostgreSQL guard: while a `--schemas` / `--layers` allowlist is active, functions that take a table or index by name or
  OID and report on it are refused: `pgstattuple*`, `pgstatindex`, `pgstatginindex`, `pgstathashindex`, `pgrowlocks`,
  the amcheck checks (`bt_index_check`, `verify_heapam` ...), `ST_EstimatedExtent`, `Find_SRID`, `pg_get_viewdef`,
  `pg_get_indexdef`, `pg_get_constraintdef`, `pg_get_expr` and the `pg_*_size` helpers. Through them a query could learn
  row counts, sizes, a view's SQL or the extent of a geometry column outside the allowlist (checked against
  PostgreSQL 18 / PostGIS 3.6). Without an allowlist nothing changes.
- PostGIS internal `_postgis_*` functions are refused always: `_postgis_stats` returns the planner histogram of any column.
- Oracle guard: the `SDO_TUNE` and `SDO_SAM` packages are refused. Their functions (`SDO_TUNE.EXTENT_OF`,
  `SDO_SAM.TILED_AGGREGATES` ...) take a table name as text and query it themselves. Found by reading the Oracle Spatial
  documentation; not reproduced against a live database.

## [0.2.1] - 2026-12-19

Security fix. Upgrade if you use `--schemas` / `--layers`.

### Security
- PostgreSQL guard: `ts_stat` and `ts_rewrite` (query form) take a query as a string and run it inside the database, so a
  `run_sql` call could read tables outside the `--schemas` / `--layers` allowlist (for example
  `SELECT word FROM ts_stat('SELECT to_tsvector(''simple'', api_key) FROM hr.secrets')`). Both are now refused. Reported
  privately by Zack Loevseth.
- The same review added other functions that run SQL or read a table named in a string: `crosstab*` and `connectby`
  (tablefunc), every pgRouting `pgr_*` / `_pgr_*` function, the `ST_MapAlgebra` / `ST_MapAlgebraExpr` expression forms
  (postgis_raster), and `get_raw_page` / `bt_page_items` (pageinspect). Each was reproduced against PostgreSQL 18 /
  PostGIS 3.6 before it was added.
- SECURITY.md, README and `scripts/readonly_role.sql` now say plainly that the allowlist must be backed by a database role
  that can read only the allowed schemas: a function deny-list cannot keep up with PostgreSQL and its extensions.

## [0.2.0] - 2026-11-05

Oracle Spatial support.

### Added
- **Oracle Spatial backend** (`pip install mapsql-mcp[oracle]`, `python-oracledb` thin mode - no Oracle Client): all 14 tools
  (`list_layers` ... `render_map`) on `SDO_GEOMETRY` data. Metre-correct distances/areas on geodetic (EPSG:4326 / 8307) and projected
  layers (verified with TUREF TM30, EPSG:5254) through `unit=M` / `SQ_KM`; `SDO_WITHIN_DISTANCE`, `SDO_NN`, `SDO_RELATE`
  masks, `SDO_GEOM.SDO_BUFFER`, `SDO_AGGR_MBR`, `SDO_AGGR_UNION`, `SDO_CS.TRANSFORM`, `SDO_UTIL.TO_GEOJSON`; index-free
  `SDO_GEOM.*` fallback for layers without a spatial index (flagged in responses).
- Layer discovery from `ALL_SDO_GEOM_METADATA` plus unregistered `SDO_GEOMETRY` columns, SRID, `SDO_GTYPE` sampling, spatial
  index validity, CRS kind/unit from `MDSYS`; `--schemas` / `--layers` allowlists work with Oracle owners.
- **Oracle SQL guard** (`sqlglot` Oracle dialect + independent token pass): single `SELECT`/`WITH` only; blocks DML/DDL/`MERGE`,
  PL/SQL, `EXECUTE IMMEDIATE`, `FOR UPDATE`, database links, `DBMS_*`/`UTL_*`/`CTX_*`, dictionary secrets, sequences, URL/XML
  functions; allowlist enforcement incl. unqualified names and synonyms; 150+ test cases.
- Oracle execution safety: `SET TRANSACTION READ ONLY` on every transaction, `call_timeout`, row caps, bind variables everywhere,
  redaction of Oracle DSNs, TNS descriptors and passwords.
- Connection: `DATABASE_URL=oracle://USER:PASS@host:port/service?protocol=tcps` or `MAPSQL_ORACLE_DSN` (+ `_USER`, `_PASSWORD`,
  optional wallet); `MAPSQL_BACKEND` / `--backend`.
- Backend layer (`mapsql_mcp.backends`): `BackendSpec`/`SpatialService` contract, `postgis` and `oracle` implementations; server
  instructions and tool descriptions adapt to the dialect.
- `scripts/oracle_demo_db.py` (re-runnable demo schema `MAPSQL_DEMO` + read-only `MAPSQL_RO`, TM30 copies),
  `scripts/oracle_readonly_user.sql`, `scripts/make_oracle_demo_maps.py`, `docs/images/oracle_*.png`.
- Tests: Oracle guard (148 cases, no database), config/redaction, database-backed tool tests and an MCP stdio end-to-end test
  (skipped without credentials).

### Changed
- `Settings` keeps secrets out of `repr`; `server_info` reports the `backend`; the `Database`/`GeoService` PostGIS code is unchanged.

- `--open-maps` / `MAPSQL_OPEN_MAPS=1`: open every rendered map in the desktop's default viewer, for MCP clients that do not
  display tool images to the user.

### Fixed
- Unknown tool arguments are now rejected with the list of allowed parameters instead of being silently dropped. A model
  that invented `where=` on `nearest` used to get an unfiltered (plausible-looking but wrong) answer.

### Known limits (Oracle)
- Read-only only (`--allow-write` is refused); `crosses` is not offered; GeoJSON conversion cannot handle circular arcs;
  extents are skipped for layers over 500 000 rows; see the README section *Differences from PostGIS*.

## [0.1.0] - 2026-11-02 (unreleased)

First public version.

### Added
- MCP server (stdio and streamable HTTP) built on the official `mcp` Python SDK.
- Safety layers: `pglast`-based SQL guard (single `SELECT` only, function/relation deny-lists), `READ ONLY` transactions
  with `statement_timeout`, server-side cursors with row caps, schema/layer allowlists, secret redaction, opt-in write
  mode (`--allow-write`).
- Spatial tools: `list_layers`, `describe_layer`, `sample_features`, `find_features`, `within_distance`, `nearest`,
  `buffer`, `spatial_filter`, `aggregate`, `spatial_join`, `bbox_of`, `run_sql`, `server_info`, `render_map`.
- Metric-correct distances/areas for geographic, metre-projected and non-metre-projected CRSs and `geography` columns.
- `render_map`: PNG (matplotlib + OpenStreetMap basemap with attribution and tile cache), labels, choropleth, and
  standalone Leaflet HTML export.
- "Ask, don't guess": server instructions, prompts (`gis_assistant`, `spatial_question`, `explore_database`) and tool-level
  refusals with candidate lists for missing or ambiguous inputs.
- Demo database builder (Natural Earth + OpenStreetMap central Ankara, pinned offline snapshot).
- `mapsql-bench`: 60 questions with SQL-derived gold answers, an oracle replay and an OpenAI-compatible agent runner.
- Test-suite (guard: 540+ cases; tools against a PostGIS fixture; rendering; MCP stdio end-to-end).
