# Filesystem Internals

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Filesystem type | Identify filesystem type | `df -T, lsblk -f` | Confirm whether a data volume uses XFS, ext4 or another filesystem. |
| Inodes | Inspect inode usage and metadata | `df -i, stat` | Diagnose inability to create files despite free disk capacity. |
| Mount table | Inspect mounted filesystems | `findmnt, mount` | Trace which filesystem backs an application directory. |
| UUID and labels | Inspect filesystem identifiers | `blkid, lsblk -f` | Use stable identifiers in persistent mount configuration. |
| Filesystem check | Check filesystem consistency | `fsck` | Understand filesystem checks in recovery lab; never repair a mounted filesystem. |
| XFS tools | Inspect and repair XFS | `xfs_info, xfs_repair` | Learn XFS recovery workflows on an unmounted lab filesystem. |
| Deleted open files | Find unlinked files held open | `lsof +L1` | Find space retained by a process after a log file was deleted. |
| Mount options | Inspect mount options | `findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS` | Investigate read-only or noexec mount options affecting an application. |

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
