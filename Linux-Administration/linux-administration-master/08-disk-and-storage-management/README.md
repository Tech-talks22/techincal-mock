# Disk & Storage Management

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Disk identification | List block devices | `lsblk, lsblk -f` | Identify a newly attached cloud volume before preparing it. |
| Disk metadata | Inspect UUID and filesystem | `blkid, lsblk -f` | Record stable identifiers before persistent mounting. |
| Disk capacity | Check filesystem usage | `df -h, df -hT` | Investigate an alert reporting filesystem usage at 95%. |
| Inode usage | Check inode consumption | `df -i` | Troubleshoot 'No space left on device' when disk space remains. |
| Directory usage | Find large directories | `du -sh, du -xhd1` | Identify which application or log directory consumes storage. |
| Large file search | Find oversized files | `find -type f -size +500M` | Locate large logs or dumps for review. |
| Partition inspection | Inspect partition table | `fdisk -l, parted -l` | Inspect a lab disk before planning partition layout. |
| Partition creation | Create a partition | `fdisk, parted` | Create a partition on an additional disposable VM disk. |
| Filesystem creation | Create ext4 or XFS filesystem | `mkfs.ext4, mkfs.xfs` | Format a new lab partition before mounting it; destructive operation. |
| Mount management | Mount and unmount filesystems | `mount, umount, findmnt` | Mount a new data volume at /data and unmount it safely. |
| Persistent mounts | Configure boot-time mounts | `/etc/fstab, mount -a, findmnt` | Ensure data volume mounts after reboot; validate fstab before reboot. |
| Swap | Inspect and manage swap | `swapon, swapoff, free -h, mkswap` | Investigate memory pressure and practise swap in a VM. |
| LVM physical volume | Create and inspect PV | `pvcreate, pvs, pvdisplay` | Initialize a new lab disk as an LVM physical volume. |
| LVM volume group | Create and inspect VG | `vgcreate, vgs, vgdisplay, vgextend` | Add storage capacity to an application volume group. |
| LVM logical volume | Create and inspect LV | `lvcreate, lvs, lvdisplay` | Create a logical volume for application data. |
| LVM expansion | Extend logical volume | `lvextend, lvresize` | Increase a logical volume when application storage is low. |
| Filesystem expansion | Grow filesystem | `resize2fs, xfs_growfs` | Grow ext4 or XFS after expanding the underlying volume. |
| RAID | Inspect and manage software RAID | `mdadm` | Practise RAID 1 using two disposable lab disks. |
| Disk I/O | Inspect disk performance | `iostat, iotop` | Investigate high disk I/O and slow application response. |
| Deleted open files | Find deleted files still open | `lsof +L1` | Find disk space retained by a process holding a deleted log file. |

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
