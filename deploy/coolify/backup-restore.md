# Veridex Arena: backup and restore

This guide shows an operator how to back up and restore saved deployment data. It also gives a
repeatable restore test. Run this test before the demo. See section 10 of `runbook.md`. These commands
do not change production DNS, VPS settings, or credentials.

## Saved data

| Store | Data | Volume | Result if lost |
|---|---|---|---|
| Postgres | runs, competitions, event log, execution records, deployment attempts, **`runtime_events`** (Veridex runtime-event/OPS spool) | `postgres-data` | the proof record + Agent-Ops history |
| WAL spool | I-4 crash-safe Agent-Ops WAL (`WAL_DIR=/data/wal`) | `wal-spool` | in-flight ops events not yet committed (AC-13) |
| ReplayPack capture | live-captured packs (R-0b/R-2) | `replay-capture` | captured replay artifacts |

All three are **named volumes** in `compose.coolify.yml` and survive container replacement. Never
mount them `tmpfs`; never bind them to ephemeral paths.

## Backup (daily, operator-scheduled in Coolify)

1. Schedule a daily `pg_dump` of `postgres-data` with **7-day retention** (Coolify scheduled task):

   ```sh
   pg_dump -Fc -f /backups/veridex-$(date +%F).dump "$DATABASE_URL"
   ```

   Custom format (`-Fc`) is compressed and works with selective `pg_restore`.

2. The code uses named volumes for `wal-spool` and `replay-capture`. Snapshot them with your
   VPS or Coolify volume-backup method if you need point-in-time capture history;
   Postgres is the authoritative proof record, so the DB dump is the primary backup.

## Restore

Restore a snapshot into a fresh database, then repoint `DATABASE_URL`:

```sh
createdb -h "$PGHOST" -U "$PGUSER" veridex_restored
pg_restore -h "$PGHOST" -U "$PGUSER" -d veridex_restored /backups/veridex-YYYY-MM-DD.dump
# verify a sample row, then update DATABASE_URL in Coolify to point at veridex_restored
```

## Restore drill (run once before the demo)

`scripts/restore_drill.sh` runs the complete restore test. It adds a known row, creates a backup,
checks the backup table of contents without changing data, restores a new database, reads the row,
and drops the temporary database. It reads standard libpq environment variables
(`PGHOST/PGPORT/PGUSER/PGPASSWORD/PGDATABASE`) and falls back to
`POSTGRES_*`).

Run it inside the pinned Postgres container (which carries `pg_dump`/`pg_restore`/`psql`):

```sh
docker compose -f compose.coolify.yml exec -T \
  -e PGUSER="$POSTGRES_USER" -e PGPASSWORD="$POSTGRES_PASSWORD" -e PGDATABASE="$POSTGRES_DB" \
  postgres sh -s < scripts/restore_drill.sh
```

Success prints `RESTORE_DRILL_OK: sample row read back from fresh restore: <note>` and exits 0.
`tests/test_d1_compose_deploy.py::TestRestoreDrill` runs exactly this against the local stack.

## Readiness after restore

After a restore, use the deployment readiness check. `/readyz` checks Postgres, the runtime-event
spool, and the ReplayPack catalog. The in-memory AgentOS store does not control readiness.

```sh
curl -fsS http://<host>:8000/readyz    # 200 {"ready": true, ...}; 503 fail-closed if any is down
./scripts/smoke_public.sh              # BASE_URL=… liveness + readiness + durable path + authz
```
