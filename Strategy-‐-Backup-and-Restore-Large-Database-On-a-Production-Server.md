## For Restore: restore into a new database

Put your main application in maintenance mode or read only mode.
assume that your application is using `mydb1`, the connection string will look something like this:
```
server=localhost;user=myuser;pwd=1234;database=mydb1;
```
Restore the backup to new database `mydb_new2`, then update your main application's connection to the new db:
```
server=localhost;user=myuser;pwd=1234;database=mydb_new2;
```
Resume the application for production.

Restoring to a new database is always faster than restoring to existing production database. Reasons:

- **Efficient disk space usage** - A fresh database writes data sequentially on disk, whereas an existing production database accumulates fragmentation over time from updates, deletes, and row movements. So restoring to a new database effectively gives you a defragmented, compacted copy of your data.
- **No existing data to deal with** — no need to drop/truncate tables, no foreign key checks to resolve, no index rebuilds on existing rows
- **No contention** — no other connections reading/writing to the database during restore
- **Cleaner INSERT path** — inserting into empty tables is faster than inserting into tables that already have data and indexes
- **No triggers firing on existing data** — if the production database has triggers, they could slow things down during restore

## For Backup: use a replica

Implement a master-replica strategy. Before you want to perform a backup. Stop the replication process:
```
STOP REPLICA;    -- pause replication (MySQL 8.0.22+)
-- perform backup --
START REPLICA;   -- resume replication
```
Stop MySQL server of the replica.

(a) Run the backup process targeting the replica. With this you can perform the backup process without the need to take down the main application.

(b) Copy the raw physical files: Copy InnoDB data files (ibdata*, .ibd files) directly. And since you're copying the raw files, restoring it means just copy/paste it to a new location. The fatest method of them all.

## Other Alternative Solutions

- Close Navicat (or any other GUI client) during backup/restore
- Disable Navicat's auto-refresh feature while the operation runs
- Use a dedicated MySQL connection/user for backup that isn't shared with Navicat
- Enable table locking during export/import to prevent interference:
  `mb.ExportInfo.EnableLockTablesWrite = true;`
- Use the `LOAD DATA INFILE` statement in MySQL: Faster than SQL row by row INSERTs.