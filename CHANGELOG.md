# Changelog

## OpenProject 18.0 - 2026-12-02

### Changes

- The default values now use OpenProject version 18.0.
- change min and max rails threads defaults to 5:5 rather than 4:16
- Postgres 18 upgrade (see below)

#### PostgreSQL 18

New databases uses `openproject/postgres:18`. The database volume is now mounted at `/var/lib/postgresql` instead of `/var/lib/postgresql/data`.

Existing databases require an explicit upgrade. To stay on PostgreSQL 17, use the [mount override](README.md#postgresql-18-upgrade). Setting `POSTGRES_VERSION=17` alone is insufficient.

Follow the [migration guide](https://www.openproject.org/docs/installation-and-operations/misc/migration-to-postgresql18/) before upgrading.
