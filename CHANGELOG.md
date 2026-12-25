# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.1] - 2026-12-24

### Fixed

- **A statement could run twice** when its answer was lost and the server had restarted before the
  driver sent it again. That matters for a panel whose SQL writes (`INSERT`, `CALL`): it now shows an
  error that says the statement may have run. The fix is the Hardcharger ADBC driver's:
  `hardcharger-adbc/go/v2` 2.7.3 (from 2.7.0) on chargewire-adbc 2.5.3 (from 2.5.0).

### Changed

- The build tools' `cross-spawn`, `parse5` and `websocket-driver` are at versions without the advisories
  published since 1.1.0. None of them is part of the plugin.

## [1.1.0] - 2026-11-20

### Changed

- **On the Hardcharger ADBC driver 2.7.0** (`hardcharger-adbc/go/v2`, from 2.5.1; chargewire-adbc 2.5.0
  from 2.3.1), and with its option names, which follow the
  [ADBC driver style guide](https://adbc-drivers.org/building-drivers/style-guide.html):
  `hardcharger.auth.type`, `hardcharger.auth.access_token`, `hardcharger.tls.*`,
  `hardcharger.query.result_partitions`, `hardcharger.query.timeout_seconds` and `hardcharger.query.tag`
  (were `adbc.hardcharger.auth_type` and `adbc.chargewire.*`). The driver still reads the old names but
  prints a deprecation line for each to stderr, which is the Grafana server log; with the new names it
  prints none. Settings saved in Grafana don't change.

### Tests

- The live tests find their statements in the server's statement list by a string literal, not a
  SQL comment: Hardcharger 2.13 records comments masked (`/* *** */`), so six live tests could not
  find their statements against it. CI and the release gate now test against Hardcharger 2.13.3
  (from 2.12.0).

## [1.0.0] - 2026-11-13

The first release: a Grafana data source for [Hardcharger](https://gizmodata.com/hardcharger),
GizmoData's DuckDB 2.0 server, over the Chargewire protocol.

### Added

- **Backend** in Go on the Hardcharger ADBC driver (`hardcharger-adbc/go/v2` 2.5.1), for dashboards,
  Explore, alert rules, annotations and query variables.
- **Connection**: host and port or a `hardcharger://` URI; TLS on by default, with a CA certificate,
  a server name override and a client certificate (mutual TLS); sign-in with a username and
  password, an access token, or the client certificate alone. Every secret is stored encrypted by
  Grafana, and every setting can be changed after the data source is created.
- **One connection handle per data source**, shared by its queries and closed when the settings
  change or the data source is deleted. Each query runs in a session of its own, which starts in
  the data source's default catalog and schema.
- **Cancellation**: when Grafana cancels a request, or a query passes the data source's query
  timeout (300 s unless set), the statement is cancelled on the server.
- **Row cap**: at most "Max rows" rows (100,000 unless set) are read from a query; a longer result
  is cut off with a notice on the panel, and the server stops producing it.
- **Type mapping**: every DuckDB type has a Grafana type chosen for it, a NULL stays a NULL, and a
  type without a mapping is an error that names it. Nested values (LIST, STRUCT, MAP, UNION,
  VARIANT) arrive as JSON text, GEOMETRY as well-known text.
- **Query editor**: SQL with completions for macros and dashboard variables, Table and Time series
  formats (long rows are pivoted to one series per label value), and a cheat sheet in Explore. The
  query runs when the editor loses focus or on Ctrl/Cmd+S.
- **Macros**, expanded on SQL tokens (never inside strings, quoted identifiers or comments):
  `$__timeFilter`, `$__timeFrom`, `$__timeTo`, `$__timeGroup` and `$__timeGroupAlias` with gap
  filling, `$__unixEpochFilter`, `$__unixEpochFrom`, `$__unixEpochTo`, `$__unixEpochGroup`,
  `$__unixEpochGroupAlias`, `$__interval`, `$__interval_ms`, `$__from` and `$__to`.
- **Dashboard variables** are written into the SQL as literals: one value as one literal, several
  as a comma-separated list. Query variables take their options from a SQL query (`__text` and
  `__value` columns for labels that differ from values).
- **Health check** that signs in, runs a query and reports the server's version, catalog and
  schema.
- **Query tags**: each statement carries the Grafana dashboard, panel, alert rule, user and data
  source it came from in the server's query tag (can be turned off).
- **Errors** with the server's own message, reported as the query's (HTTP 400-class, source
  `downstream`) unless the plugin itself failed. Secrets and credentials in URIs never appear in an
  error or a log line.
- A development stack (`docker compose up`): a Hardcharger server with sample data, Grafana with a
  provisioned data source and a sample dashboard.
