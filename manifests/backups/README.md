# backups

Five nightly jobs (Mountain time):

| Job | When | What |
|---|---|---|
| `db-backup` | 2:30 AM | Dumps ten app databases, OpenBao and public-pool's own OpenBao to `/mnt/ssd2/backups/<date>/`, keeps 3 days |
| `app-files-backup` | 2:45 AM | Settings and files that live only in Ceph (Home Assistant, Matter, Audiobookshelf, Jellyfin, mvderby, ntfy, NickKnows, RateTheSlopes packs). Archives go in the dated folder, bigger folders in `/mnt/ssd2/backups/app-files/` |
| `immich-uploads-backup` | 3:00 AM | Copies photos uploaded to Immich to `/mnt/ssd2/backups/immich-uploads/`, never deletes. Runs in the `immich` namespace |
| `ssd-mirror` | 3:30 AM | Copies new and changed files from `/mnt/ssd1` to `/mnt/ssd2`, never deletes |
| `gingworker-copy` | 5:00 AM | Copies `/mnt/ssd2` to `~gin-g/gingmachine-backup/` on gingworker. Deleted and replaced files are kept 30 days |

Not backed up: `nfl-api` (can be rebuilt). `ideabrd` can go once it no longer
uses Postgres.

Also not backed up: caches, Redis, Jellyfin's downloaded artwork, and
`/mnt/ssd2/db-archive` and `backups/k3s-recovery`, which only root can read.

## The copy on gingworker

`current/` matches ssd2. When a file is deleted from ssd2 or replaced, the old
one moves to `deleted/<date>/` and is removed after 30 days. `ssd-mirror` never
deletes, so to really remove a file, delete it from ssd1 and ssd2.

To restore, copy the file back from either folder. They are plain files, so this
works even if gingmachine or the cluster is gone.

The job stops without deleting if ssd2 is not mounted or gingworker has under
300 GB free. If over 1,000 files would be deleted, it copies new files, deletes
nothing and fails, so it gets noticed. If the deletions were intended, run it
once with a higher `MAX_DELETE`.

gingworker's SSH key is in `~gin-g/.config/gingmachine-backup/`. gingmachine's
`authorized_keys` limits it to reading `/mnt/ssd2`.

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

`public-pool-openbao.tar.gz` goes into `/openbao/data` in public-pool's OpenBao.
Its unseal key is the secret `public-pool/public-pool-openbao-unseal`, also not
in the backup.

## Restore Immich uploads

Restore the Immich database first, then copy everything in
`/mnt/ssd2/backups/immich-uploads/` back into the `immich-library` volume
(`/data` in the immich-server pod). Then run Immich's thumbnail job, because
thumbnails are not backed up.

## Mirror

A file deleted from ssd1 stays on ssd2. When a file changes, the old version
moves to `/mnt/ssd2/.replaced/<date>/`; clear that out by hand if it gets big.
