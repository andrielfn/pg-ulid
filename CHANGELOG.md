# Changelog

## v0.0.6 (2026-12-11)

No SQL changes: install it and restart PostgreSQL. See [Upgrading](README.md#upgrading).

### Fixed

- **Timestamp casts**: Timestamps a ULID can't hold (before 1970-01-01, after 10889-08-02 05:31:50.655 UTC, `infinity` or `-infinity`) now raise `timestamp out of range for ULID` instead of wrapping around to an unrelated time. A 1969 timestamp used to become a ULID from the year 10889 that sorted after every real one. A backfill like `INSERT ... SELECT created_at::ulid` now fails on such a row instead of storing a wrong ID.

- **Timestamp casts**: Timestamps before 2000-01-01 with digits below the millisecond now round down, like later ones. `1999-06-15 12:00:00.1234` used to become `.124`.

- **Text input**: ULID strings above `7ZZZZZZZZZZZZZZZZZZZZZZZZZ` are now rejected with `Invalid ULID: out of range`. They used to lose their top bits and quietly become a different ULID.

## v0.0.5 (2026-08-07)

Comes with SQL version 0.0.2: after installing, run `ALTER EXTENSION ulid UPDATE;` in each database. See [Upgrading](README.md#upgrading).

### Fixed

- Queries that compare `ulid` values, like any join on a `ulid` column, can now run in parallel. 14 of the 19 functions weren't marked `PARALLEL SAFE`, which kept those plans to a single process. A 33.6M-row join went from 24.5s to 8.2s.

## v0.0.4 (2026-06-06)

This release changed the extension's SQL without a new version number, so everything below except the `gen_ulid()` change only reaches databases where the extension was created with v0.0.4 or later. `ALTER EXTENSION ulid UPDATE` doesn't add it to older ones.

### Added

- Casts between `ulid` and `timestamptz`. They keep the exact instant in any session time zone and make `now()::ulid` work.

- Casts between `ulid` and `uuid`. They copy no data, so changing a column between the two types doesn't rewrite the table.

- Explicit casts between `ulid` and `bytea`, for the raw 16 bytes.

### Changed

- **`gen_ulid()`**: IDs generated in the same millisecond on one connection are now strictly increasing, so they sort in the order they were made.

- `ulid` values now use char alignment, like `uuid`, which saves up to 3 bytes of padding per row.

### Fixed

- A constant timestamp cast to `ulid` no longer gives every row of a query the same ULID.

## v0.0.3 (2026-01-20)

### Added

- Debian packages for ARM64.

## v0.0.2 (2026-01-10)

### Added

- ULID strings are accepted in lowercase and mixed case.

### Fixed

- Fixed a buffer overflow when printing a ULID as text. Parsing is faster too.

## v0.0.1 (2026-01-09)

First release: the `ulid` type with binary I/O, `gen_ulid()`, casts to and from `text` and `timestamp`, comparison operators, B-tree and hash indexes, and Debian packages for PostgreSQL 15 to 18.
