# Backup & Recovery

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| File backup | Copy files preserving metadata | `cp -a, tar` | Back up application configuration before a release. |
| Remote synchronization | Synchronize files | `rsync` | Synchronize application data to an approved backup location. |
| Remote transfer | Transfer backup files | `scp, sftp` | Transfer a backup to a secured backup host. |
| Backup integrity | Verify checksum | `sha256sum` | Confirm a backup was not corrupted during transfer. |
| File restore | Restore archived files | `tar -xvf, rsync` | Restore a deleted configuration file in a lab. |
| Backup scheduling | Schedule recurring backups | `cron, systemd timers` | Run recurring backups and monitor failures. |
| Restore validation | Compare restored data | `diff, sha256sum` | Confirm restored files are complete and usable. |
| Filesystem recovery | Inspect recovery tools | `fsck, xfs_repair` | Practise recovery only on an unmounted disposable lab filesystem. |

## Lab record
- Date:
- Linux distribution/version:
- Lab environment:
- Commands practised:
- Expected result:
- Actual result:
- Troubleshooting notes:
- Evidence/screenshot:

## Safety
Practise destructive operations only on disposable VM disks and test accounts. Review command manuals and verify target paths/devices before changes.
