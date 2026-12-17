# 🐧 Linux File System – Complete Guide

## 1. What is a Linux File System?

A Linux File System is a structure used by the Linux operating system to organize, store, manage, and retrieve data.

It defines how files and directories are arranged on a storage device such as HDD, SSD, or a virtual disk.

In Linux, everything is organized under a single root directory (`/`).

### Example

```bash
/
├── bin
├── boot
├── dev
├── etc
├── home
├── lib
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin
├── srv
├── sys
├── tmp
├── usr
└── var
```

## 2. Why Do We Use a Linux File System?

- To organize files and directories.
- To store operating system files.
- To store user data.
- To manage application files.
- To control file permissions and ownership.
- To manage disk storage.
- To support file searching and retrieval.
- To maintain system logs and temporary files.

## 3. Linux File System Hierarchy

Linux follows the Filesystem Hierarchy Standard (FHS).

The root directory (`/`) is the starting point of the entire Linux directory structure.

### 3.1 `/` – Root Directory

**Purpose:** The top-level directory of the Linux filesystem.

All files, directories, mounted filesystems, and user data are organized under `/`.

```bash
ls /
```

Example output:

```text
bin  boot  dev  etc  home  lib  media
mnt  opt   proc root run  sbin srv
sys  tmp   usr  var
```

### 3.2 `/bin` – Essential User Commands

**Purpose:** Contains essential commands required for basic system operations.

Examples:

```bash
ls
cp
mv
rm
cat
mkdir
pwd
```

Check:

```bash
ls /bin
```

### 3.3 `/boot` – Boot Files

**Purpose:** Contains files required to boot the Linux operating system.

Common files:

- Linux Kernel
- Initramfs / initrd
- GRUB bootloader files

Check:

```bash
ls /boot
```

### 3.4 `/dev` – Device Files

**Purpose:** Contains device files representing hardware and virtual devices.

Linux represents many devices as files.

Examples:

| Device | Purpose |
|---|---|
| `/dev/sda` | Disk device |
| `/dev/sda1` | First partition |
| `/dev/null` | Discards data |
| `/dev/zero` | Produces zero bytes |
| `/dev/random` | Random data source |
| `/dev/tty` | Terminal device |

Check:

```bash
ls /dev
lsblk
```

### 3.5 `/etc` – Configuration Files

**Purpose:** Stores system-wide configuration files.

Important files:

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hash information |
| `/etc/group` | Group information |
| `/etc/hostname` | System hostname |
| `/etc/hosts` | Local hostname resolution |
| `/etc/fstab` | Persistent filesystem mount configuration |
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/resolv.conf` | DNS resolver configuration |
| `/etc/os-release` | OS identification information |

Check:

```bash
ls /etc
```

### 3.6 `/home` – User Home Directories

**Purpose:** Stores personal directories and files belonging to normal users.

Example:

```text
/home
├── john
├── david
└── student
```

Each user generally has their own home directory.

Check:

```bash
ls /home
cd /home
pwd
```

### 3.7 `/lib` – Essential Shared Libraries

**Purpose:** Contains essential shared libraries and kernel modules needed by system programs.

Examples:

- Shared libraries
- Kernel modules (commonly under `/lib/modules`)

Check:

```bash
ls /lib
ls /lib/modules
```

### 3.8 `/media` – Removable Media

**Purpose:** Common mount location for removable storage devices.

Examples:

- USB drives
- External storage devices
- Memory cards

Check:

```bash
ls /media
```

### 3.9 `/mnt` – Temporary Mount Point

**Purpose:** Used by administrators to temporarily mount filesystems.

Example:

```bash
sudo mount /dev/sdb1 /mnt
```

Verify:

```bash
df -h
findmnt
```

Unmount:

```bash
sudo umount /mnt
```

### 3.10 `/opt` – Optional Application Software

**Purpose:** Stores optional or third-party application software.

Examples:

- Custom applications
- Manually installed software
- Vendor-provided application packages

Example:

```text
/opt
├── google
├── custom-app
└── monitoring-tool
```

Check:

```bash
ls /opt
```

### 3.11 `/proc` – Process and Kernel Information

**Purpose:** A virtual filesystem that exposes process and kernel information.

It does not store ordinary files on disk.

Important entries:

| File | Purpose |
|---|---|
| `/proc/cpuinfo` | CPU information |
| `/proc/meminfo` | Memory information |
| `/proc/mounts` | Mounted filesystems |
| `/proc/uptime` | System uptime |
| `/proc/version` | Kernel version |
| `/proc/PID/` | Information about a process |

Check:

```bash
cat /proc/cpuinfo
cat /proc/meminfo
cat /proc/uptime
```

### 3.12 `/root` – Root User Home Directory

**Purpose:** Home directory of the root (administrator) user.

Important difference:

- `/` = Root of the entire filesystem.
- `/root` = Home directory of the root user.

Check:

```bash
cd /root
pwd
ls -la /root
```

### 3.13 `/run` – Runtime Data

**Purpose:** Stores temporary runtime information created after system boot.

Examples:

- Process IDs
- Service information
- Runtime socket files
- Lock and state information

Check:

```bash
ls /run
```

### 3.14 `/sbin` – System Administration Commands

**Purpose:** Contains system administration utilities.

Examples:

```bash
fsck
reboot
shutdown
mkfs
```

Check:

```bash
ls /sbin
```

Note: On modern Linux distributions, `/bin` and `/sbin` may be symbolic links to directories under `/usr`.

### 3.15 `/srv` – Service Data

**Purpose:** Stores data served by system services.

Examples:

- Website data
- FTP service data
- Application service data

Check:

```bash
ls /srv
```

### 3.16 `/sys` – System and Hardware Information

**Purpose:** A virtual filesystem that provides information about devices, drivers, and the kernel.

Examples:

- Hardware devices
- Device drivers
- Kernel parameters
- Device information

Check:

```bash
ls /sys
ls /sys/class
```

### 3.17 `/tmp` – Temporary Files

**Purpose:** Stores temporary files created by applications and users.

Examples:

- Temporary application data
- Temporary scripts
- Temporary processing files

Check:

```bash
ls /tmp
```

Note: Temporary files may be deleted automatically during reboot or by system cleanup policies.

### 3.18 `/usr` – User Applications and Read-Only Data

**Purpose:** Contains most user-space applications, utilities, libraries, and shared data.

Important subdirectories:

| Directory | Purpose |
|---|---|
| `/usr/bin` | User commands |
| `/usr/sbin` | Administration commands |
| `/usr/lib` | Libraries |
| `/usr/local` | Locally installed software |
| `/usr/share` | Architecture-independent shared data |
| `/usr/include` | Header files |

Check:

```bash
ls /usr
ls /usr/bin
```

### 3.19 `/var` – Variable Data

**Purpose:** Stores data that changes frequently while the system is running.

Important subdirectories:

| Directory | Purpose |
|---|---|
| `/var/log` | System and application logs |
| `/var/cache` | Cached application data |
| `/var/tmp` | Temporary files retained longer than `/tmp` in typical configurations |
| `/var/spool` | Queued data such as mail and print jobs |
| `/var/lib` | Application state data |
| `/var/www` | Common web server document directory |

Check:

```bash
ls /var
ls /var/log
```

View logs:

```bash
sudo tail -f /var/log/syslog
```

Note: Log file names differ between Linux distributions. For example, Ubuntu commonly uses `/var/log/syslog`, while some distributions use `/var/log/messages`.

---

## 4. Important Differences Between Linux Directories

| Directory | Main Purpose |
|---|---|
| `/` | Entire filesystem starts here |
| `/root` | Root user's home directory |
| `/home` | Normal users' home directories |
| `/bin` | Essential user commands |
| `/sbin` | System administration commands |
| `/usr/bin` | Most user commands |
| `/usr/sbin` | Additional administration commands |
| `/etc` | Configuration files |
| `/var` | Frequently changing data |
| `/tmp` | Temporary files |
| `/boot` | Boot-related files |
| `/dev` | Device files |
| `/proc` | Process and kernel information |
| `/sys` | Hardware and kernel information |

## 5. Types of Linux Files

Linux supports different file types.

| Symbol | File Type | Description |
|---|---|---|
| `-` | Regular file | Text files, scripts, images |
| `d` | Directory | Contains files and directories |
| `l` | Symbolic link | Points to another file or directory |
| `c` | Character device | Character-based device |
| `b` | Block device | Block storage device |
| `p` | Named pipe | Communication between processes |
| `s` | Socket | Inter-process communication endpoint |

Check file types:

```bash
ls -l
```

Example:

```text
-rw-r--r--  1 root root  100 file.txt
drwxr-xr-x  2 root root 4096 documents
lrwxrwxrwx  1 root root   10 link -> file.txt
```

Check a particular file:

```bash
file file.txt
```

## 6. Linux Filesystem Types

A filesystem defines how data is stored and retrieved on a storage device.

| Filesystem | Description |
|---|---|
| ext2 | Older Linux filesystem |
| ext3 | Journaling filesystem |
| ext4 | Widely used Linux filesystem |
| XFS | High-performance journaling filesystem |
| Btrfs | Modern filesystem with snapshots and advanced features |
| FAT32 | Commonly used for removable storage |
| exFAT | Commonly used for flash drives |
| NTFS | Common Windows filesystem |
| NFS | Network File System |
| tmpfs | Temporary filesystem generally backed by RAM and swap |

Check filesystem types:

```bash
lsblk -f
blkid
df -Th
```

## 7. Linux Path Types

### Absolute Path

An absolute path starts from the root directory (`/`).

Example:

```bash
cd /home/student/documents
```

### Relative Path

A relative path starts from the current working directory.

Example:

```bash
cd documents
```

### Special Path Symbols

| Symbol | Meaning |
|---|---|
| `/` | Root directory |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Current user's home directory |
| `-` | Previous working directory in `cd -` |

Examples:

```bash
pwd
cd .
cd ..
cd ~
cd -
```

## 8. Important Linux Filesystem Commands

### Navigation

```bash
pwd
ls
ls -l
ls -a
ls -la
cd /
cd /home
cd ..
cd ~
```

### Create Files and Directories

```bash
touch file.txt
mkdir documents
mkdir -p company/devops/linux
```

### Copy, Move, and Delete

```bash
cp file.txt backup.txt
cp -r documents backup
mv file.txt documents/
rm file.txt
rm -r documents
rmdir empty-directory
```

### Search Files and Directories

```bash
find /home -name "file.txt"
find /var/log -type f
locate file.txt
```

### View Files

```bash
cat file.txt
less file.txt
more file.txt
head file.txt
tail file.txt
tail -f /var/log/syslog
```

### Disk Space

```bash
df -h
df -Th
du -sh /home
du -sh /var/log
du -ah /var | sort -h
```

### Mount and Unmount

```bash
lsblk
findmnt
mount
sudo mount /dev/sdb1 /mnt
sudo umount /mnt
```

### Permissions

```bash
ls -l
chmod 755 file.txt
chown user:user file.txt
chgrp developers file.txt
```

---

## 9. Linux Filesystem Disk Structure

A physical or virtual disk can be divided into partitions.

Example:

```text
/dev/sda
├── /dev/sda1  → EFI or boot partition
├── /dev/sda2  → Root filesystem
└── /dev/sda3  → Swap partition
```

Note: This is only an example. Actual partition layouts differ between systems.

### Important Disk Terms

| Term | Meaning |
|---|---|
| Disk | Physical or virtual storage device |
| Partition | A logical division of a disk |
| Filesystem | Format used to organize stored data |
| Mount point | Directory where a filesystem is attached |
| UUID | Unique identifier for a filesystem or partition |
| Inode | Metadata record describing a filesystem object |
| Block | Unit of storage allocation |
| Superblock | Filesystem metadata describing the filesystem |

Useful commands:

```bash
lsblk
fdisk -l
blkid
df -h
df -i
du -sh /
findmnt
```

## 10. What Happens When Linux Boots?

A simplified Linux boot process:

1. BIOS/UEFI initializes the hardware.
2. Bootloader (commonly GRUB) loads the Linux kernel.
3. Kernel initializes hardware and memory.
4. Initial RAM filesystem (initramfs) helps prepare the real root filesystem.
5. The root filesystem is mounted.
6. The init system (commonly systemd) starts services.
7. Login prompt or graphical interface becomes available.

Useful commands:

```bash
systemctl status
systemctl list-units
journalctl -b
dmesg
```

## 11. Real-Time Linux Administrator Scenarios

### Scenario 1: Check Which Directory You Are In

```bash
pwd
```

### Scenario 2: Find Large Directories

```bash
sudo du -sh /* 2>/dev/null
```

### Scenario 3: Check Disk Usage

```bash
df -h
```

### Scenario 4: Check Inode Usage

```bash
df -i
```

### Scenario 5: Check Mounted Filesystems

```bash
findmnt
```

### Scenario 6: Check Filesystem UUID

```bash
sudo blkid
```

### Scenario 7: Check System Logs

```bash
sudo ls -lh /var/log
sudo tail -f /var/log/syslog
```

### Scenario 8: Find a Configuration File

```bash
find /etc -name "*.conf"
```

### Scenario 9: Check Root User's Home Directory Size

```bash
sudo du -sh /root
```

### Scenario 10: Check Which Filesystem Contains `/home`

```bash
df -h /home
```

---

## 12. Linux Filesystem Interview Questions

**Q1. What is a Linux filesystem?**

A Linux filesystem is a structure used to organize, store, and manage files and directories on storage devices.

**Q2. What is the root directory?**

The root directory (`/`) is the top-level directory from which the entire Linux filesystem hierarchy starts.

**Q3. What is the difference between `/` and `/root`?**

`/` is the root of the entire filesystem, whereas `/root` is the home directory of the root user.

**Q4. What is the purpose of `/etc`?**

It stores system-wide configuration files.

**Q5. What is the purpose of `/var`?**

It stores frequently changing data such as logs, caches, queues, and application state.

**Q6. What is the purpose of `/proc`?**

It provides virtual files containing process and kernel information.

**Q7. What is the purpose of `/dev`?**

It contains device files representing hardware and virtual devices.

**Q8. What is a mount point?**

A mount point is a directory where a filesystem is attached so users can access its contents.

**Q9. What is an inode?**

An inode is a filesystem data structure containing metadata about a file or directory, such as permissions, ownership, timestamps, and data block references. The filename is stored in its directory entry, not in the inode itself.

**Q10. What is the difference between `df` and `du`?**

`df` reports filesystem-level disk space usage, while `du` estimates the space used by files and directories.

**Q11. What is the difference between `/tmp` and `/var/tmp`?**

`/tmp` is intended for temporary data that may be removed more frequently. `/var/tmp` is intended for temporary data that generally persists longer, including across reboots.

**Q12. What is `/etc/fstab`?**

It is a configuration file that defines filesystems and how they should be mounted, including at boot.

---

## 13. Quick Memory Tricks

| Directory | Memory Trick |
|---|---|
| `/` | Everything starts here |
| `/bin` | Basic commands |
| `/boot` | Boot the system |
| `/dev` | Devices |
| `/etc` | Edit configurations |
| `/home` | Home for users |
| `/lib` | Libraries |
| `/media` | Removable media |
| `/mnt` | Mount manually |
| `/opt` | Optional applications |
| `/proc` | Process information |
| `/root` | Root user's home |
| `/run` | Runtime data |
| `/sbin` | System administration |
| `/srv` | Service data |
| `/sys` | System and hardware |
| `/tmp` | Temporary files |
| `/usr` | User applications |
| `/var` | Variable data and logs |

## 14. Practical Lab Tasks

Practice these commands in an Ubuntu virtual machine or a safe lab environment.

1. Display the root directory contents.
2. Navigate to `/etc`.
3. List all hidden files in `/root`.
4. Display CPU information from `/proc/cpuinfo`.
5. Display memory information from `/proc/meminfo`.
6. Find all `.conf` files inside `/etc`.
7. Check disk space using `df -h`.
8. Check inode usage using `df -i`.
9. Check the size of `/var/log`.
10. Display filesystem UUIDs using `blkid`.
11. Check mounted filesystems using `findmnt`.
12. Create a directory structure under your home directory.
13. Create a file and change its permissions.
14. Find files larger than 100 MB under `/home`.
15. Identify the filesystem type of the root partition.

## 15. Important Safety Notes

- Do not delete files from `/etc`, `/boot`, `/usr`, or `/var` without understanding their purpose.
- Do not format a disk or partition unless you have verified the correct device and backed up required data.
- Do not edit `/etc/fstab` without keeping a backup.
- Do not manually delete files from `/proc` or `/sys`.
- Be careful with `rm -rf`, especially when running as root.
- Practice disk and filesystem operations on virtual disks or test machines.

---

## Final Summary

The Linux filesystem provides a hierarchical structure for storing and managing operating system files, application data, user files, configuration files, logs, and hardware information.

**Remember these important directories:**

- `/etc` → Configuration
- `/var` → Logs and changing data
- `/home` → Normal user files
- `/root` → Root user's home
- `/boot` → Boot files
- `/dev` → Device files
- `/proc` → Process and kernel information
- `/sys` → Hardware and kernel information
- `/tmp` → Temporary files
- `/usr` → User applications and utilities

**For Linux Administrator and DevOps Engineers, understanding the Linux filesystem is essential for server management, troubleshooting, storage management, and application deployment.**
