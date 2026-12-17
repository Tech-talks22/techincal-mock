# 💽 LINUX DISK MANAGEMENT COMMANDS
### 🚀 Complete Linux Administration & DevOps Practical Guide

![Linux](https://img.shields.io/badge/Linux-Disk%20Management-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Level](https://img.shields.io/badge/Level-Basic%20to%20Advanced-blue?style=for-the-badge)
![DevOps](https://img.shields.io/badge/Focus-DevOps-success?style=for-the-badge)

---

## 📌 Introduction

**Linux Disk Management** is the process of managing disks, partitions, filesystems, mount points, storage capacity, swap space, and disk performance.

Linux System Administrators and DevOps Engineers use disk management commands to:

- Identify attached disks and storage devices.
- Monitor disk space and inode utilization.
- Create and manage disk partitions.
- Create and resize filesystems.
- Mount and unmount storage devices.
- Configure persistent mounts using `/etc/fstab`.
- Manage Logical Volume Management (LVM).
- Monitor disk performance and I/O.
- Troubleshoot disk-related issues.
- Monitor disk health and storage availability.

---

# 🟢 1. DISK INFORMATION & IDENTIFICATION

**Purpose:** Identify available disks, partitions, block devices, UUIDs, and filesystem information.

| Command | Description |
|---|---|
| `lsblk` | List all block devices |
| `lsblk -f` | Display filesystem information |
| `lsblk -o NAME,SIZE,TYPE,MOUNTPOINT` | Display selected disk details |
| `blkid` | Display UUID and filesystem type |
| `fdisk -l` | List disk partitions |
| `parted -l` | List partition information |
| `lsscsi` | List SCSI devices |
| `lshw -class disk` | Display disk hardware details |
| `udevadm info` | Display device information |

💡 **Real-Time Tip:** Use `lsblk -f` to identify disks, partitions, filesystem types, UUIDs, and mount points.

---

# 🟢 2. DISK SPACE & USAGE MONITORING

**Purpose:** Monitor disk utilization, directory sizes, free space, and inode usage.

| Command | Description |
|---|---|
| `df -h` | Check filesystem disk usage |
| `df -Th` | Check disk usage and filesystem type |
| `df -i` | Check inode usage |
| `du -sh /directory` | Check directory size |
| `du -ah` | Display file and directory sizes |
| `du -sh *` | Display sizes of items in current directory |
| `du -h --max-depth=1` | Display directory sizes one level deep |
| `ncdu` | Interactive disk usage analyzer |
| `find / -type f -size +1G` | Find files larger than 1 GB |

💡 **Real-Time Tip:**

- `df -h` → Check overall filesystem capacity.
- `du -sh` → Check directory-level storage usage.
- `df -i` → Identify inode exhaustion.

---

# 🟡 3. DISK PARTITION MANAGEMENT

**Purpose:** Create, modify, delete, and manage disk partitions.

| Command | Description |
|---|---|
| `fdisk -l` | List disk partitions |
| `fdisk /dev/sdb` | Manage disk partitions |
| `parted -l` | Display partition information |
| `parted /dev/sdb` | Manage partitions using parted |
| `gdisk /dev/sdb` | Manage GPT partitions |
| `cfdisk /dev/sdb` | Interactive partition management |
| `partprobe` | Inform kernel about partition changes |
| `lsblk` | Verify partition layout |

💡 **Real-Time Tip:** `fdisk` is commonly used for partition management on Linux systems. GPT partitioning is also supported through tools such as `gdisk` and `parted`.

---

# 🟡 4. FILESYSTEM MANAGEMENT

**Purpose:** Create, check, repair, and resize Linux filesystems.

| Command | Description |
|---|---|
| `mkfs.ext4 /dev/sdb1` | Create ext4 filesystem |
| `mkfs.xfs /dev/sdb1` | Create XFS filesystem |
| `mkfs.vfat /dev/sdb1` | Create FAT filesystem |
| `blkid` | Check filesystem type |
| `tune2fs -l /dev/sdb1` | Display ext filesystem details |
| `resize2fs /dev/sdb1` | Resize ext filesystem |
| `xfs_info /mountpoint` | Display XFS information |
| `xfs_growfs /mountpoint` | Grow XFS filesystem |
| `fsck /dev/sdb1` | Check filesystem consistency |
| `e2fsck /dev/sdb1` | Check ext filesystem |

⚠️ **Important:**
- Formatting a partition can destroy existing data.
- Do not run filesystem repair commands on a mounted filesystem.
- XFS supports growing but does not support shrinking.
- Always verify the target device before formatting or resizing.

---

# 🟡 5. MOUNT & UNMOUNT MANAGEMENT

**Purpose:** Attach filesystems to directories and safely detach them.

| Command | Description |
|---|---|
| `mount` | Display mounted filesystems |
| `mount /dev/sdb1 /mnt/data` | Mount a partition |
| `umount /mnt/data` | Unmount a filesystem |
| `findmnt` | Display mount information |
| `findmnt -t ext4` | Find ext4 mounts |
| `mount -a` | Mount filesystems from fstab |
| `umount -l /mnt/data` | Lazy unmount |
| `mount -o remount,rw /mnt/data` | Remount as read-write |

💡 **Real-Time Tip:** When `umount` reports that the target is busy, check which processes are using the mount.

Useful commands:

```bash
fuser -vm /mnt/data
lsof /mnt/data
```

---

# 🟡 6. PERSISTENT MOUNT MANAGEMENT

**Purpose:** Configure filesystems to mount automatically during system boot.

| Command | Description |
|---|---|
| `cat /etc/fstab` | View persistent mount configuration |
| `blkid` | Find partition UUID |
| `vi /etc/fstab` | Edit mount configuration |
| `mount -a` | Test and mount fstab entries |
| `findmnt --verify` | Verify fstab configuration |
| `systemctl daemon-reload` | Reload systemd configuration |

📌 **Important File:** `/etc/fstab`

Example:

```bash
UUID=xxxx-xxxx /mnt/data ext4 defaults 0 2
```

💡 **Real-Time Tip:** Always validate `/etc/fstab` using `mount -a` before rebooting. A wrong entry can cause boot-related problems.

---

# 🔵 7. LVM (LOGICAL VOLUME MANAGEMENT)

**Purpose:** Manage flexible storage allocation using Physical Volumes, Volume Groups, and Logical Volumes.

### LVM Architecture

```text
       Physical Disks
        /          \
     /dev/sdb    /dev/sdc
        |           |
        +-----+-----+
              |
       Physical Volumes
              |
        Volume Group
           vg_data
              |
       Logical Volumes
         /          \
      lv_data     lv_backup
         |            |
      Filesystem   Filesystem
```

### Physical Volume Commands (PV)

| Command | Description |
|---|---|
| `pvs` | Display physical volumes |
| `pvdisplay` | Detailed physical volume information |
| `pvcreate /dev/sdb` | Create physical volume |
| `pvremove /dev/sdb` | Remove physical volume |

### Volume Group Commands (VG)

| Command | Description |
|---|---|
| `vgs` | Display volume groups |
| `vgdisplay` | Detailed volume group information |
| `vgcreate vg_data /dev/sdb` | Create volume group |
| `vgextend vg_data /dev/sdc` | Extend volume group |
| `vgreduce vg_data /dev/sdc` | Reduce volume group |

### Logical Volume Commands (LV)

| Command | Description |
|---|---|
| `lvs` | Display logical volumes |
| `lvdisplay` | Detailed logical volume information |
| `lvcreate` | Create logical volume |
| `lvextend` | Extend logical volume |
| `lvreduce` | Reduce logical volume |
| `lvremove` | Remove logical volume |
| `lvresize` | Resize logical volume |

💡 **Real-Time Tip:** LVM helps increase storage capacity without requiring traditional partition restructuring. Filesystem resizing must also be handled appropriately.

---

# 🔵 8. SWAP SPACE MANAGEMENT

**Purpose:** Manage swap space, which provides additional virtual memory when physical RAM is under pressure.

| Command | Description |
|---|---|
| `free -h` | Display memory and swap usage |
| `swapon --show` | Display active swap |
| `swapoff -a` | Disable all swap |
| `swapon -a` | Enable swap from fstab |
| `mkswap /dev/sdb2` | Create swap area |
| `swapon /dev/sdb2` | Enable swap partition |
| `swapoff /dev/sdb2` | Disable specific swap |
| `cat /proc/swaps` | Display swap information |

💡 **Real-Time Tip:** Use `free -h` and `swapon --show` to troubleshoot memory and swap utilization.

---

# 🔵 9. DISK PERFORMANCE & I/O MONITORING

**Purpose:** Monitor disk read/write performance, I/O utilization, latency, and process-level disk activity.

| Command | Description |
|---|---|
| `iostat` | Monitor CPU and disk I/O |
| `iostat -x 1` | Detailed disk performance every second |
| `iotop` | Monitor process-level disk I/O |
| `vmstat 1` | Monitor system performance |
| `dstat` | Monitor system resource usage |
| `sar -d 1 5` | Monitor disk activity |
| `ioping /` | Measure disk I/O latency |
| `pidstat -d 1` | Monitor process disk I/O |

💡 **Real-Time Tip:** Use `iostat -x 1` to investigate high disk utilization and I/O wait.

---

# 🔴 10. DISK HEALTH & SMART MONITORING

**Purpose:** Monitor physical disk health, detect potential disk failures, and inspect NVMe device health.

| Command | Description |
|---|---|
| `smartctl -a /dev/sda` | Display disk health information |
| `smartctl -H /dev/sda` | Check SMART health status |
| `smartctl -t short /dev/sda` | Start short SMART test |
| `smartctl -t long /dev/sda` | Start extended SMART test |
| `nvme list` | List NVMe devices |
| `nvme smart-log /dev/nvme0` | Display NVMe health information |

💡 **Real-Time Tip:** SMART information can help identify potential disk failures before they cause major outages.

---

# 🔴 11. DISK TROUBLESHOOTING & RECOVERY

**Purpose:** Troubleshoot disk capacity issues, inode exhaustion, filesystem problems, and processes holding storage resources.

| Command | Description |
|---|---|
| `dmesg \| grep -i disk` | Check disk-related kernel messages |
| `dmesg \| grep -i error` | Check kernel errors |
| `journalctl -k` | View kernel logs |
| `lsblk` | Verify disk and partition status |
| `df -h` | Check disk capacity |
| `df -i` | Check inode exhaustion |
| `lsof +L1` | Find deleted but still open files |
| `fuser -vm /mountpoint` | Find processes using a mount |
| `find / -xdev -type f -size +1G` | Find large files on a filesystem |

### Common Disk Troubleshooting Scenarios

| Problem | Useful Commands |
|---|---|
| Disk space is full | `df -h`, `du -sh` |
| Inodes are exhausted | `df -i` |
| Deleted files still consume space | `lsof +L1` |
| Disk is not detected | `lsblk`, `dmesg` |
| Mount is busy | `fuser`, `lsof` |
| High disk I/O | `iostat`, `iotop` |
| Filesystem errors | `dmesg`, `journalctl -k` |
| Disk health concerns | `smartctl`, `nvme smart-log` |

---

# 🔴 12. ADVANCED STORAGE MANAGEMENT

**Purpose:** Manage RAID, encrypted storage, device mapper, block-level operations, and storage optimization.

| Command | Description |
|---|---|
| `mdadm` | Manage software RAID |
| `mdadm --detail /dev/md0` | Display RAID details |
| `cryptsetup` | Manage encrypted disks |
| `cryptsetup luksFormat` | Format encrypted partition |
| `dmsetup` | Manage device mapper devices |
| `wipefs` | Display or remove filesystem signatures |
| `dd` | Copy data at block level |
| `fstrim -av` | Run TRIM on supported filesystems |
| `losetup` | Manage loop devices |
| `udevadm` | Manage device events |

⚠️ **Warning:** Commands such as `wipefs`, `dd`, `cryptsetup luksFormat`, and RAID modification operations can destroy data or make storage inaccessible. Practice only with disposable test disks.

---

# 🎯 COMPLETE DISK MANAGEMENT REVISION CHECKLIST

Track your Linux learning progress topic by topic.

## 📚 Learning Progress

- [ ] 🟢 1. Disk Information & Identification
- [ ] 🟢 2. Disk Space & Usage Monitoring
- [ ] 🟡 3. Disk Partition Management
- [ ] 🟡 4. Filesystem Management
- [ ] 🟡 5. Mount & Unmount Management
- [ ] 🟡 6. Persistent Mount Management
- [ ] 🔵 7. LVM Management
- [ ] 🔵 8. Swap Space Management
- [ ] 🔵 9. Disk Performance & I/O Monitoring
- [ ] 🔴 10. Disk Health & SMART Monitoring
- [ ] 🔴 11. Disk Troubleshooting & Recovery
- [ ] 🔴 12. Advanced Storage Management

---

## 🛣️ RECOMMENDED LEARNING ORDER

```text
1. Disk Identification
        |
2. Disk Usage Monitoring
        |
3. Disk Partitioning
        |
4. Filesystem Management
        |
5. Mount & Unmount
        |
6. /etc/fstab Configuration
        |
7. LVM Management
        |
8. Swap Management
        |
9. Disk Performance
        |
10. Disk Health Monitoring
        |
11. Disk Troubleshooting
        |
12. RAID & Advanced Storage
```

---

## 💼 REAL-TIME DEVOPS INTERVIEW SCENARIOS

| Scenario | Commands to Know |
|---|---|
| Production server disk reaches 100% | `df -h`, `du -sh` |
| Application cannot write logs | `df -h`, `df -i`, `lsof +L1` |
| Disk is not visible | `lsblk`, `fdisk -l`, `dmesg` |
| Need to increase disk capacity | `lsblk`, `pvs`, `vgs`, `lvextend` |
| Filesystem is not mounting | `findmnt`, `mount`, `journalctl -k` |
| Need automatic mounting after reboot | `blkid`, `/etc/fstab`, `mount -a` |
| Disk I/O is very high | `iostat`, `iotop`, `pidstat` |
| Need to identify unhealthy disk | `smartctl`, `nvme` |
| Deleted logs still consume space | `lsof +L1` |
| Need to investigate inode exhaustion | `df -i`, `find` |

---

## ⚠️ IMPORTANT SAFETY NOTES

1. Always verify disk names using `lsblk` before performing disk operations.
2. Never format or partition a production disk without proper approval and backups.
3. Always take backups before resizing filesystems or modifying LVM.
4. Do not run filesystem repair commands on mounted filesystems.
5. Validate `/etc/fstab` before rebooting.
6. Understand the difference between disk space utilization and inode utilization.
7. Practice destructive operations only inside a virtual machine with a separate test disk.

---

## 🏆 FINAL REVISION

**Important Commands Every Linux / DevOps Engineer Should Know**

```bash
lsblk
lsblk -f
blkid
fdisk -l
df -h
df -Th
df -i
du -sh
find
mount
umount
findmnt
pvs
vgs
lvs
lvextend
free -h
swapon --show
iostat -x 1
iotop
smartctl -a
dmesg
journalctl -k
lsof +L1
fuser -vm
mdadm
```

---

### 🌟 LEARN • PRACTICE • TROUBLESHOOT • MASTER LINUX

**Goal:** Become confident in Linux Storage Administration and real-time DevOps troubleshooting.

⭐ Practice every command in a Linux VM.

⭐ Understand the output, not just the syntax.

⭐ Connect every command to a real production troubleshooting scenario.

⭐ Prepare interview explanations for every category.

---

**Repository:** Linux Administration & DevOps Notes  
**Topic:** Disk Management  
**Level:** Basic to Advanced  
**Status:** Learning & Practice
