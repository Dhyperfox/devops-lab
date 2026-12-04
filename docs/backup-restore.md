# PostgreSQL Backup and Restore

## Overview

The TaskManager production environment uses automated PostgreSQL logical backups to protect application data.

Backups are created using `pg_dump` and compressed with `gzip`. The backup process runs independently of the application deployment lifecycle.

## Backup Configuration

**Backup directory:** `/opt/backups/taskmanager`

**Backup script:** `/usr/local/sbin/backup-taskmanager`

**Backup format:** Compressed SQL (`.sql.gz`)

**Backup schedule:** Daily at 02:00

**Retention period:** 14 days

The backup script runs `pg_dump` inside the PostgreSQL Docker container and stores the compressed dump on the host.

## Automated Scheduling

The backup is scheduled using a systemd service and timer.

Service file:

`/etc/systemd/system/taskmanager-backup.service`

Timer file:

`/etc/systemd/system/taskmanager-backup.timer`

The timer uses `Persistent=true`, which allows systemd to trigger a missed backup after the server starts again.

To check the timer:

```bash
systemctl list-timers taskmanager-backup.timer
```

To run a backup manually:

```bash
sudo systemctl start taskmanager-backup.service
```

To check the service status:

```bash
sudo systemctl status taskmanager-backup.service
```

## Backup Retention

The backup script automatically deletes backup files older than 14 days.

Only files matching `taskmanager_*.sql.gz` are considered for deletion.

## Restore Procedure

Backups can be restored using `gzip` and `psql`.

The following example restores a backup into a separate test database:

```bash
sudo bash -c '
BACKUP=$(ls -t /opt/backups/taskmanager/taskmanager_*.sql.gz | head -n 1)

gzip -dc "$BACKUP" | docker exec -i taskmanager-db \
    psql -U taskmanager_user -d taskmanager_restore_test
'
```

The target database must exist before running the restore command.

**Important:** Never perform a restore directly against the production database without a verified backup and a planned maintenance procedure.

## Restore Verification

A successful restore should be verified by checking the restored tables and comparing application data.

List database tables:

```bash
sudo docker exec -it taskmanager-db \
    psql -U taskmanager_user -d taskmanager_restore_test -c '\dt'
```

Compare task counts:

```sql
SELECT COUNT(*) FROM public."Tasks";
```

The restored database should contain the expected tables and records.

## Backup Security

The backup directory is owned by `root` and has restrictive permissions (`700`).

Backup files are also restricted to the root user (`600`).

Backups are currently stored locally on the production server. They should additionally be copied to a separate storage location to protect against server or disk failure.