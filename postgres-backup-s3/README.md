# postgres-backup-s3

Backup PostgresSQL to S3 (supports periodic backups)

## Usage

Docker:

```sh
$ docker run -e S3_ACCESS_KEY_ID=key -e S3_SECRET_ACCESS_KEY=secret -e S3_BUCKET=my-bucket -e S3_PREFIX=backup -e POSTGRES_DATABASE=dbname -e POSTGRES_USER=user -e POSTGRES_PASSWORD=password -e POSTGRES_HOST=localhost shenlw/postgres-backup-s3
```

## Restore a backup

### 1. Prepare the target

Use a target PostgreSQL server with the same or a newer major version and matching
extension packages/preload configuration. Start with empty target databases; a
restore does not automatically replace existing data. Keep `DROP_PUBLIC=no`.
Provide enough temporary disk space in the restore container for the downloaded
backup and uncompressed SQL (the entire bundle for all-database backups).

Choose the connection database according to the backup format:

| Backup                                       | Restore settings                                                                                                                                           |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Single database (`dbname_TIMESTAMP.sql.gz`)  | Create an empty target database first and set `POSTGRES_DATABASE` to its name.                                                                             |
| All-database bundle (`all_TIMESTAMP.tar.gz`) | Connect to an existing maintenance database with `POSTGRES_DATABASE=postgres`, using a superuser. Missing databases are created with their original names. |

The examples below restore an all-database bundle. Replace the connection details
and paths with your own. `POSTGRES_HOST` must be reachable from the restore
container: for a database in Docker, add `--network=your-network` to `docker run`
and use its service/container name. `localhost` refers to the restore container
itself; on Docker Desktop, use `host.docker.internal` for a database on the host.

Build the restore image you need from the repository root:

```sh
docker build -f postgres-restore-s3/Dockerfile -t postgres-restore-s3:local .
docker build -f postgres-restore-file/Dockerfile -t postgres-restore-file:local .
```

### 2. Restore from S3 or a local file

**From S3:** the image selects the newest supported backup under `S3_PREFIX` by
object modification time (with the key as a tie-breaker). It does not filter by
`POSTGRES_DATABASE`. Use a prefix containing only the backups you intend to
restore. To choose a specific backup, download that object and use the local-file
method below.

```sh
docker run --rm \
  -e S3_ACCESS_KEY_ID=key \
  -e S3_SECRET_ACCESS_KEY=secret \
  -e S3_BUCKET=my-bucket \
  -e S3_PREFIX=backup \
  -e S3_REGION=us-west-1 \
  -e POSTGRES_HOST=host.docker.internal \
  -e POSTGRES_PORT=5432 \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DATABASE=postgres \
  -e DROP_PUBLIC=no \
  postgres-restore-s3:local
```

For S3-compatible storage, also pass `-e S3_ENDPOINT=https://your-s3-endpoint`
and the appropriate `S3_REGION`.

**From a local file:** place the chosen backup in a local directory and mount it
read-only. `BACKUP_FILE` is the path inside the container.

```sh
docker run --rm \
  -v /absolute/path/to/backups:/backup:ro \
  -e BACKUP_FILE=/backup/all_TIMESTAMP.tar.gz \
  -e POSTGRES_HOST=host.docker.internal \
  -e POSTGRES_PORT=5432 \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DATABASE=postgres \
  -e DROP_PUBLIC=no \
  postgres-restore-file:local
```

Add any of these options before the image name when needed:

- To restore only `app` from an all-database bundle, add `-e RESTORE_DATABASE=app`.
  Keep `POSTGRES_DATABASE=postgres`; the database restores to its original name.
- To restore a single-database `.sql.gz`, set `POSTGRES_DATABASE` to the empty
  target database and, for local files, change `BACKUP_FILE` to the SQL backup.
  Do not set `RESTORE_DATABASE` for this format.
- For encrypted backups, keep the `.enc` filename and pass
  `-e ENCRYPTION_PASSWORD=your-backup-password`; decryption is automatic.
- To restore roles and memberships from a bundle, add `-e RESTORE_ROLES=true`.
  Existing role definitions/passwords are preserved by default. Otherwise,
  provision any roles referenced by policies or other SQL before restoring.
  See [Restoring bundles](#restoring-bundles) for role and tablespace options.

### 3. Verify the result

Run the container in the foreground as shown above. Confirm that it exits with
status `0` (`echo $?` immediately after `docker run`) and prints `Restore complete`.
Connect to each restored database and check expected schemas, tables, row counts
and application queries before using it.

Validation runs before restore SQL, but SQL errors can leave earlier changes
committed. If a restore fails, fix the reported issue and retry on a clean target.
For more options, see the [S3 restore README](../postgres-restore-s3/README.md)
and [local-file restore README](../postgres-restore-file/README.md).

## Environment variables

| Variable                      | Default   | Required | Description                                                                                                                |
| ----------------------------- | --------- | -------- | -------------------------------------------------------------------------------------------------------------------------- |
| POSTGRES_DATABASE             |           | Y        | Database to back up, or 'all' for all connectable, valid databases (including templates)                                   |
| POSTGRES_HOST                 |           | Y        | The PostgreSQL host                                                                                                        |
| POSTGRES_PORT                 | 5432      |          | The PostgreSQL port                                                                                                        |
| POSTGRES_USER                 |           | Y        | The PostgreSQL user                                                                                                        |
| POSTGRES_PASSWORD             |           | Y        | The PostgreSQL password                                                                                                    |
| POSTGRES_EXTRA_OPTS           | `auto`    |          | `auto` means `--no-owner --no-acl --no-tablespaces` for single and `all` backups. Explicit options replace these defaults. |
| POSTGRES_MAINTENANCE_DATABASE | postgres  |          | Existing database used to enumerate databases and export global definitions for `all`.                                     |
| POSTGRES_DUMP_ROLE_PASSWORDS  | false     |          | Include role password hashes in `all` backups. Set to `true` only when restoring source passwords is intended.             |
| POSTGRES_SOURCE_IMAGE         |           |          | Optional source server image tag or digest to record in the backup metadata.                                               |
| S3_ACCESS_KEY_ID              |           | Y        | Your AWS access key                                                                                                        |
| S3_SECRET_ACCESS_KEY          |           | Y        | Your AWS secret key                                                                                                        |
| S3_BUCKET                     |           | Y        | Your AWS S3 bucket path                                                                                                    |
| S3_PREFIX                     | backup    |          | Path prefix in your bucket                                                                                                 |
| S3_REGION                     | us-west-1 |          | The AWS S3 bucket region                                                                                                   |
| S3_ENDPOINT                   |           |          | The AWS Endpoint URL, for S3 Compliant APIs such as [minio](https://minio.io)                                              |
| S3_S3V4                       | no        |          | Set to `yes` to enable AWS Signature Version 4, required for [minio](https://minio.io) servers                             |
| SCHEDULE                      |           |          | Backup schedule time, see explainatons below                                                                               |
| ENCRYPTION_PASSWORD           |           |          | Password to encrypt the backup. Can be decrypted using `openssl aes-256-cbc -d -in backup.sql.gz.enc -out backup.sql.gz`   |
| DELETE_OLDER_THAN             |           |          | Delete old backups, see explanation and warning below                                                                      |

### Backup Validation and Environment Metadata

Dumping, compression, encryption and uploading are checked separately. A failure
before upload leaves no new S3 object. Each invocation uses its own temporary
directory; temporary files are removed on success or failure. Credentials are not
printed by shell tracing.

For single-database SQL backups, provide enough temporary disk space for the uncompressed SQL and its compressed
(and, when enabled, encrypted) copies. A full temporary disk fails the backup
before upload.

New `.sql.gz` backups contain a leading SQL comment with a SHA-256 checksum of the
SQL payload, source PostgreSQL versions, per-database extension versions and
schemas, the preload configuration, and the dump client version. Set
`POSTGRES_SOURCE_IMAGE` from your deployment configuration to record the source
server image tag/digest too; it cannot be discovered from PostgreSQL automatically.
Do not change extension versions during a backup. This metadata is not a copy of
the extension binaries or the server's configuration files.

The restore images verify this metadata and extension prerequisites before any
restore SQL or `DROP_PUBLIC` operation. Old backups without the metadata remain
supported, with a warning that source extension versions and payload checksums
cannot be verified. The gzip integrity check still applies to old gzip backups.

Build from the repository root so all three images use the same validation code:

```sh
docker build -f postgres-backup-s3/Dockerfile -t postgres-backup-s3:local .
```

### All-database SQL bundles

Keep `POSTGRES_DATABASE=all`. Each connectable, valid database (including `template1` and user templates) is exported
separately as plain SQL using `pg_dump --create`, then packaged as one `.tar.gz` S3 object:

- `databases/<database>.sql`: one readable SQL file per database, named after it. It creates the database, connects to it and loads schema and data.
- `roles.sql`: cluster role definitions/memberships; password hashes are excluded unless `POSTGRES_DUMP_ROLE_PASSWORDS=true`.
- `tablespaces.sql`: custom tablespace definitions, for optional disaster recovery.
- `manifest.json`: exact database names mapped to their SQL files, per-file SHA-256 checksums and source environment metadata.
- `COMPLETE`: checksum of the finalized manifest.

Letters (including non-ASCII), digits, `_`, `-` and `.` are kept in file names;
other characters are percent-encoded (`my/db` becomes `my%2Fdb.sql`). Names
differing only in case get a suffix (`App~2.sql`) so they can be extracted on
case-insensitive filesystems. `manifest.json` is the authoritative mapping.

The bundle is uploaded only after every export succeeds. S3 exposes the completed
object atomically; restore rejects incomplete bundles and validates every file's
checksum before connecting to the target. Each SQL file is compressed into the
bundle right after its export, so temporary disk space must accommodate the
largest uncompressed database, the compressed bundle and an additional encrypted
copy when enabled. Extension binaries, configuration files and replication setup
are not included. Database snapshots are independent; this is not a synchronized
snapshot across databases. Avoid database/extension/role DDL changes during the backup.

With `POSTGRES_EXTRA_OPTS=auto`, ownership, grants and tablespace assignments are
omitted, so restored objects belong to the restoring user. Extra `pg_dump` options
are forwarded to each database export. Repeated `--exclude-database=PATTERN` (or
`--exclude-database PATTERN`) options filter the database list; `*` and `?` match
names, and double quotes preserve literal case. Output file, format and
compression options remain managed by the tool.

### Restoring bundles

Use either restore image with `POSTGRES_DATABASE=postgres` (an existing maintenance
database, never `all`). For local files, mount the bundle and set
`BACKUP_FILE=/backup/all_TIMESTAMP.tar.gz`; the S3 image selects the latest supported
backup in its prefix. New databases use their original names and creation settings.
Existing databases should be empty; the restore does not drop them and keeps their
own database-level settings. Bundles from the previous `.tar` format are rejected.

| Variable               | Default  | Bundle behavior                                                                                                            |
| ---------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------- |
| RESTORE_DATABASE       | unset    | Restore all databases; set an exact source database name to restore only that database.                                    |
| RESTORE_ROLES          | false    | Skip the global role script. Enable to restore new roles and memberships.                                                  |
| RESTORE_EXISTING_ROLES | preserve | When roles are enabled, preserve existing role definitions/passwords. `apply` permits source alterations.                  |
| RESTORE_TABLESPACES    | false    | Skip tablespace definitions. Enable only after preparing source paths on the target; existing definitions are not skipped. |

Existing roles can also be provisioned separately. Named roles referenced by row
security policies or other SQL must exist. New roles have no password unless
password hashes were explicitly included in the backup. Global scripts apply
cluster-wide even when `RESTORE_DATABASE` selects one database. `DROP_PUBLIC=yes`
is rejected for bundles.

To inspect a bundle or restore one database by hand with a recent `psql`
(PostgreSQL 18, or a 17.6/16.10-era patch release that understands `\restrict`):

```sh
tar -xzf all_TIMESTAMP.tar.gz
cat manifest.json
psql -d postgres -f databases/app.sql
```

If the database already exists, `psql` reports that `CREATE DATABASE` failed and
continues loading into the existing database.

### Single-database and legacy SQL backups

A specific `POSTGRES_DATABASE=dbname` keeps the existing `.sql.gz` format. With
`POSTGRES_EXTRA_OPTS=auto`, it retains the previous
`--no-owner --no-acl --no-tablespaces` defaults. Explicit options replace that list.
`RESTORE_DATABASE` is rejected for single-database and legacy SQL. Legacy `.sql`, `.sql.gz`, `.zip` and `.sql.gz.enc`
files remain supported by the file restore image; S3 supports the gzip formats.
Legacy all-database SQL restores still create missing roles and preserve existing
roles by default, unlike bundles where role restoration is opt-in.

### Automatic Periodic Backups

The container runs one backup immediately on every start, including restarts.
Without `SCHEDULE`, it exits after that backup. If the initial backup fails, the
container exits with an error before starting the scheduler.

Set the `SCHEDULE` environment variable, for example `-e SCHEDULE="@daily"`, to
continue with periodic backups after the initial backup succeeds.

More information about the scheduling can be found [here](https://pkg.go.dev/github.com/robfig/cron?utm_source=godoc#hdr-Predefined_schedules).

### Delete Old Backups

You can additionally set the `DELETE_OLDER_THAN` environment variable like `-e DELETE_OLDER_THAN="30 days ago"` to delete old backups.

WARNING: this will delete all files in the S3_PREFIX path, not just those created by this script.

### Encryption

You can additionally set the `ENCRYPTION_PASSWORD` environment variable like `-e ENCRYPTION_PASSWORD="superstrongpassword"` to encrypt the backup. Decrypt with `openssl aes-256-cbc -d -in backup.tar.gz.enc -out backup.tar.gz` for bundles, or use the corresponding `.sql.gz` filenames for single-database backups.

### Retention safety and encoding

`DELETE_OLDER_THAN` requires a non-empty `S3_PREFIX` (neither empty nor `/`).
Cleanup only matches this database's generated `PREFIX/YYYYMMDD/DATABASE_TIMESTAMP`
backup filenames, including legacy timestamps and encrypted files. Other objects
and backups for other databases are retained. Use a dedicated backup prefix;
filenames alone cannot prove who uploaded an object.

Exports use the database's native encoding unless explicitly overridden in
`POSTGRES_EXTRA_OPTS`. Legacy SQL restores preserve original bytes, including
LATIN1, WIN1252 and SQL_ASCII. Missing permission to read preload configuration
produces a warning and records unknown metadata rather than failing the backup.

Restores allow the same or a newer PostgreSQL major version; restoring to an older
major is rejected. Extension versions still must match by default. Set
`RESTORE_ALLOW_EXTENSION_VERSION_MISMATCH=true` only after reviewing extension
migration compatibility; availability and dependency checks remain enabled.
