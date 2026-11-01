A complete backup has two parts:

| Part | Where | How |
|---|---|---|
| The database | Archives in `backups/` inside the data folder | StarBooru makes them by itself |
| Your media | The data folder, or the `media` volume in Docker | You copy it |

The archives live in the same `media` volume as your files, so backing up that one volume off the server covers both.

## Database backups

By default the server makes one archive a day and keeps the newest 7. Under *Administration › Backups*, admins can change the schedule, make a backup by hand, and download or delete archives. Backups made by hand stay until an admin deletes them.

Archives hold every account's password hash, so keep your copies somewhere private. While a library import is running or waiting, they also hold the key to the other site.

Keep `pg_dump` at least as new as the database. The Docker image ships the PostgreSQL 17 client.

## Restoring

1. Stop the `starbooru` service and leave `db` running.
2. Copy the archive into the `db` container and load it over the current database:
   ```sh
   docker cp starbooru-20261027-031500.dump <db-container>:/tmp/restore.dump
   docker exec <db-container> pg_restore --clean --if-exists --no-owner \
       -U starbooru -d starbooru /tmp/restore.dump
   ```
3. If the media files were lost, put them back into the `media` volume as they were.
4. Start `starbooru` again. Migrations newer than the backup run at startup.

## Good to know

- Media files never change after upload and are named by their hash, so copying the folder is all they need.
- Backing up the database volume (`pgdata`) does no harm, but a copy of a running database's files may not restore cleanly. The archives always do.
- Models for [local AI](AI-features) are in `ai/models` inside the data folder. They can be downloaded again, so you can leave that folder out to save space.
- Recycle-bin posts are still on disk, and emptying the bin removes them for good.
