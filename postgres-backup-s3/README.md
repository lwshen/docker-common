# postgres-backup-s3

Back up PostgreSQL to S3 or S3-compatible storage, once or on a schedule.

## Back up

```sh
docker run --rm \
  -e S3_ACCESS_KEY_ID=key \
  -e S3_SECRET_ACCESS_KEY=secret \
  -e S3_BUCKET=my-bucket \
  -e S3_PREFIX=backup \
  -e POSTGRES_HOST=host.docker.internal \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DATABASE=all \
  shenlw/postgres-backup-s3
```

Replace the example credentials and host. On Docker Desktop,
`host.docker.internal` reaches the host; for PostgreSQL in Docker, add
`--network=your-network` and use its service/container name. `localhost` refers to
the backup or restore container itself.

| `POSTGRES_DATABASE` | Backup format | Contents                                                                                              |
| ------------------- | ------------- | ----------------------------------------------------------------------------------------------------- |
| A database name     | `.sql.gz`     | Compressed SQL for that database                                                                      |
| `all`               | `.tar.gz`     | SQL per connectable, valid database (including templates), roles, tablespaces, checksums and metadata |

Objects are stored as `S3_PREFIX/YYYYMMDD/DATABASE_TIMESTAMP.<format>`.
Bundles contain `databases/<database>.sql`, `roles.sql`, `tablespaces.sql`,
`manifest.json` and `COMPLETE`. Use the manifest to find exact filenames for
unusual or case-conflicting database names.

## Restore

### 1. Prepare

Use empty target databases, the same or a newer PostgreSQL major version, and
matching extension packages/preload configuration. Backups do not include
extension binaries, server configuration or replication setup.

Build the restore image you need from the repository root:

```sh
docker build -f postgres-restore-s3/Dockerfile -t postgres-restore-s3:local .
docker build -f postgres-restore-file/Dockerfile -t postgres-restore-file:local .
```

The examples below restore an **all-database bundle** using a superuser connected
to the existing `postgres` maintenance database. Missing databases are created
with their original names; existing databases are not dropped.

### 2. Run either restore command

**From S3:** selects the newest supported object by modification time under
`S3_PREFIX`, regardless of `POSTGRES_DATABASE`. Use a dedicated prefix. To restore
a specific backup, download it and use the local-file command.

```sh
docker run --rm \
  -e S3_ACCESS_KEY_ID=key \
  -e S3_SECRET_ACCESS_KEY=secret \
  -e S3_BUCKET=my-bucket \
  -e S3_PREFIX=backup \
  -e POSTGRES_HOST=host.docker.internal \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DATABASE=postgres \
  postgres-restore-s3:local
```

**From a local file:** mount the backup directory read-only; `BACKUP_FILE` is the
path inside the container.

```sh
docker run --rm \
  -v /absolute/path/to/backups:/backup:ro \
  -e BACKUP_FILE=/backup/all_TIMESTAMP.tar.gz \
  -e POSTGRES_HOST=host.docker.internal \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DATABASE=postgres \
  postgres-restore-file:local
```

Adjust options before the image name as needed:

| Scenario                   | Change                                                                                                                                   |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Single-database `.sql.gz`  | Create an empty target database, set `POSTGRES_DATABASE` to its name, and change `BACKUP_FILE` for local restores.                       |
| One database from a bundle | Add `-e RESTORE_DATABASE=app`; keep `POSTGRES_DATABASE=postgres`. Only bundles support this option.                                      |
| Encrypted backup           | Keep the `.enc` filename and add `-e ENCRYPTION_PASSWORD=your-backup-password`.                                                          |
| Restore bundle roles       | Add `-e RESTORE_ROLES=true`; existing role definitions/passwords are preserved. Otherwise, provision roles referenced by SQL beforehand. |
| S3-compatible storage      | Add `-e S3_ENDPOINT=https://your-s3-endpoint` and the appropriate `S3_REGION`.                                                           |

Keep `DROP_PUBLIC=no` (the default); bundles reject `yes`. Role and tablespace
scripts apply cluster-wide even when selecting one database. New bundle roles
have no password unless the backup explicitly included password hashes.

### 3. Verify

Confirm exit status `0` (`echo $?` immediately after `docker run`) and the message
`Restore complete`, then check restored tables, row counts and application queries.
SQL errors can leave earlier changes committed; retry on a clean target.

See the [S3 restore](../postgres-restore-s3/README.md) and
[local-file restore](../postgres-restore-file/README.md) READMEs for advanced
role/tablespace options, validation and legacy formats. Old `.tar` bundles are
not supported.

## Backup configuration

Required: `POSTGRES_HOST`, `POSTGRES_DATABASE`, `POSTGRES_USER`,
`POSTGRES_PASSWORD`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET`.

| Optional variable               | Default     | Purpose                                                                         |
| ------------------------------- | ----------- | ------------------------------------------------------------------------------- |
| `POSTGRES_PORT`                 | `5432`      | PostgreSQL port                                                                 |
| `POSTGRES_EXTRA_OPTS`           | `auto`      | `--no-owner --no-acl --no-tablespaces`; explicit options replace these defaults |
| `POSTGRES_MAINTENANCE_DATABASE` | `postgres`  | Existing database used to enumerate databases and export globals for `all`      |
| `POSTGRES_DUMP_ROLE_PASSWORDS`  | `false`     | Include role password hashes in `all` backups                                   |
| `POSTGRES_SOURCE_IMAGE`         | unset       | Record the source server image tag/digest in metadata                           |
| `S3_PREFIX`                     | `backup`    | Object key prefix                                                               |
| `S3_REGION`                     | `us-west-1` | Bucket region                                                                   |
| `S3_ENDPOINT`                   | unset       | Endpoint for S3-compatible storage                                              |
| `SCHEDULE`                      | unset       | Periodic schedule, e.g. `@daily`                                                |
| `ENCRYPTION_PASSWORD`           | unset       | Encrypt the backup; the restore image uses the same password                    |
| `DELETE_OLDER_THAN`             | unset       | Retention cutoff, e.g. `30 days ago`                                            |

The container backs up immediately on every start. Without `SCHEDULE`, it exits;
otherwise, periodic backups begin after the first successful backup. See
[schedule syntax](https://pkg.go.dev/github.com/robfig/cron#hdr-Predefined_schedules).

Retention requires a non-empty `S3_PREFIX` and deletes only matching generated
backup filenames for the configured database older than the cutoff. Use a
dedicated prefix; filenames alone cannot prove who uploaded an object.

Extra `pg_dump` options apply to each database. For `all`, repeated
`--exclude-database=PATTERN` options filter names (`*` and `?` are wildcards).
Output file, format and compression options are managed by the tool. With the
default options, ownership, grants and tablespace assignments are omitted;
restored objects belong to the restoring user. Exports retain native encoding
unless overridden.

## Operational notes

- Backups upload only after all exports succeed. New backups carry checksums and
  source PostgreSQL/extension metadata, validated before restore SQL runs.
  Legacy backups cannot provide the same source-version/checksum checks.
- Each database has an independent snapshot. Avoid database, extension and role
  DDL changes during backup; bundles are not synchronized across databases.
- Allow temporary space for uncompressed SQL plus compressed/encrypted copies.
  Bundle backup needs the largest uncompressed database plus the archive copies;
  bundle restore needs space for the entire extracted bundle.

To build the backup image locally, run from the repository root:

```sh
docker build -f postgres-backup-s3/Dockerfile -t postgres-backup-s3:local .
```

See [shared validation](../postgres-common/README.md) for implementation details
and tests.
