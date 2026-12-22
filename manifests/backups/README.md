# backups

Three nightly jobs on gingmachine (Mountain time):

| Job | When | What |
|---|---|---|
| `db-backup` | 2:30 AM | Dumps nine app databases and OpenBao to `/mnt/ssd2/backups/<date>/`, keeps 3 days |
| `immich-uploads-backup` | 3:00 AM | Copies photos uploaded to Immich to `/mnt/ssd2/backups/immich-uploads/`, never deletes. Runs in the `immich` namespace |
| `ssd-mirror` | 3:30 AM | Copies new and changed files from `/mnt/ssd1` to `/mnt/ssd2`, never deletes |

Not backed up: `nfl-api` (can be rebuilt). `ideabrd` can go once it no longer
uses Postgres.

Both copies are inside gingmachine: they cover a dead disk or a bad change, not
losing the whole machine.

## Run one now

    kubectl -n backups create job --from=cronjob/db-backup db-backup-manual

## Restore a database

This replaces the tables in the live database. Scale the app down first.

    gunzip -c /mnt/ssd2/backups/<date>/rts.sql.gz |
      kubectl -n rts exec -i -c postgres <primary-pod> -- psql -v ON_ERROR_STOP=1 rts-db

## Restore OpenBao

Unpack `openbao.tar.gz` into `/openbao`. It is useless without the unseal key
(secret `openbao/openbao-unseal-key`), which is deliberately not in the backup.
Keep a copy of that key somewhere off the cluster.

## Restore Immich uploads

Restore the Immich database first, then copy `library`, `upload` and `profile`
from `/mnt/ssd2/backups/immich-uploads/` back into the `immich-library` volume
(`/data` in the immich-server pod). Then run Immich's thumbnail and video
transcoding jobs, because those files are not backed up.

## Mirror

A file deleted from ssd1 stays on ssd2. When a file changes, the old version
moves to `/mnt/ssd2/.replaced/<date>/`; clear that out by hand if it gets big.
