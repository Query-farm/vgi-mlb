<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">vgi-mlb</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-mlb/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-mlb/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-mlb/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-mlb?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/mlb/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-mlb</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

`vgi-mlb` brings Major League Baseball standings and player statistics into SQL
as ordinary tables. It fetches data on demand from MLB's public Stats API and
reformats the responses as typed Arrow data. It requires no credentials and
does not rehost or persist an MLB dataset.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/mlb/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'mlb' AS mlb (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-mlb@v0.5.1 vgi-mlb'
);

-- MLB regular-season standings contain team rows.
SELECT count(*) > 0 AS populated FROM mlb.main.current_standings;

-- The complete current batting pool has stable player identifiers.
SELECT count(*) > 0 AND count(player_id) = count(*) AS populated
FROM mlb.main.current_batting;

-- Every displayed pitching inning count agrees with the exact outs count.
SELECT bool_and(outs >= 0) AS valid_outs
FROM mlb.main.current_pitching
WHERE innings_pitched IS NOT NULL;
```

## Documentation

- **[Orchard: vgi-mlb](https://query.farm/products/orchard/connectors/mlb/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/mlb/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
