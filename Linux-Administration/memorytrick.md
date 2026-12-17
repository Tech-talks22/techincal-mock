# 🐧 LINUX ADMINISTRATION – SUPER MEMORY TRICKS
## Basic to Advanced | Linux Commands Memory Guide

**Goal:** Linux concepts and commands ని బట్టీ పట్టకుండా, situation విన్న వెంటనే command గుర్తుకు తెచ్చుకోవడం.

---

# 1. FILES & DIRECTORIES MANAGEMENT

### 🧠 Memory Trick: C C M M D

**Create → Copy → Move → Make Directory → Delete**

| Concept | Command | Purpose |
|---|---|---|
| Create file | `touch` | Create empty file |
| Copy file | `cp` | Copy files |
| Move file | `mv` | Move files |
| Rename file | `mv` | Rename files |
| Create directory | `mkdir` | Create directories |
| Delete file | `rm` | Remove files |
| Delete empty directory | `rmdir` | Remove empty directories |
| Recursive delete | `rm -r` | Remove directories and contents |
| Create nested directories | `mkdir -p` | Create parent directories |

### Extra Memory Trick: C C M R F

Create → Copy → Move → Remove → Find

---

# 2. FILE VIEWING & READING

### 🧠 Memory Trick: C H T L M

**Complete → Head → Tail → Less → More**

| Concept | Command | Purpose |
|---|---|---|
| View complete file | `cat` | Display entire file |
| First lines | `head` | Display beginning |
| Last lines | `tail` | Display ending |
| Page-wise viewing | `less` | Scroll file |
| Page-wise viewing | `more` | Display page by page |
| Number lines | `nl` | Display numbered lines |
| Count lines/words | `wc` | Count file contents |
| Reverse lines | `tac` | Display in reverse order |
| Sort lines | `sort` | Sort file contents |
| Remove adjacent duplicates | `uniq` | Display unique adjacent lines |

---

# 3. FILE & DIRECTORY SEARCH

### 🧠 Memory Trick: G F W L

**Grep → Find → Which → Locate**

| Command | Purpose |
|---|---|
| `grep` | Search text inside files |
| `find` | Search files and directories |
| `which` | Find command executable path |
| `whereis` | Find binary, source and manual |
| `locate` | Quickly locate files |
| `awk` | Process and extract text fields |
| `sed` | Stream editing and replacement |
| `cut` | Extract selected fields |

---

# 4. DISK MANAGEMENT

### 🧠 Memory Trick: L P F U I M

**List → Partition → Format → UUID → Inode → Mount**

| Command | Purpose |
|---|---|
| `lsblk` | List block devices |
| `fdisk -l` | Display disk partitions |
| `fdisk` | Manage MBR/GPT partitions |
| `parted` | Manage disk partitions |
| `gdisk` | Manage GPT partitions |
| `mkfs` | Create filesystem |
| `blkid` | Display UUID and filesystem type |
| `df -h` | Check disk space |
| `df -hT` | Check disk space and filesystem type |
| `du -sh` | Check directory size |
| `df -i` | Check inode usage |
| `mount` | Mount filesystem |
| `umount` | Unmount filesystem |
| `findmnt` | Display mount information |
| `fsck` | Check filesystem |
| `partprobe` | Inform kernel about partition changes |
| `swapon` | Enable swap |
| `swapoff` | Disable swap |

### Disk Memory Formula

- `lsblk` = List disks
- `fdisk` = Partition disks
- `mkfs` = Format disks
- `blkid` = Identify filesystem
- `df` = Disk free space
- `du` = Directory usage
- `mount` = Attach filesystem
- `df -i` = Inode usage

---

# 5. UUID, GUID, GPT & FILESYSTEM

| Concept | Meaning |
|---|---|
| UUID | Universally Unique Identifier |
| GUID | Globally Unique Identifier |
| GPT | GUID Partition Table |
| MBR | Master Boot Record |
| ext4 | Linux filesystem |
| XFS | Linux filesystem |
| Btrfs | Advanced Linux filesystem |

### 🧠 Memory Trick

- UUID = Who am I? (Filesystem identity)
- GUID = Unique identity
- GPT = Partition table format
- Filesystem = How data is organized
- Mount = Where filesystem is attached

Commands:

```bash
blkid
lsblk -f
fdisk -l
parted -l
```

---

# 6. FILE PERMISSIONS

### 🧠 Memory Trick: R W X

**Read → Write → Execute**

| Permission | Symbol | Number |
|---|---|---|
| Read | r | 4 |
| Write | w | 2 |
| Execute | x | 1 |

### Permission Commands

| Command | Purpose |
|---|---|
| `ls -l` | View permissions |
| `chmod` | Change permissions |
| `chown` | Change ownership |
| `chgrp` | Change group |
| `umask` | Set default permission mask |
| `getfacl` | Get ACL |
| `setfacl` | Set ACL |

### Example

```bash
chmod 755 test.sh
```

- Owner = 7 = RWX
- Group = 5 = R-X
- Others = 5 = R-X

### Memory Trick

**755 = Owner full permission, Others read and execute.**

---

# 7. USERS & GROUPS MANAGEMENT

### 🧠 Memory Trick: C M D L S

**Create → Modify → Delete → List → Switch**

| Command | Purpose |
|---|---|
| `useradd` | Create user |
| `usermod` | Modify user |
| `userdel` | Delete user |
| `groupadd` | Create group |
| `groupmod` | Modify group |
| `groupdel` | Delete group |
| `passwd` | Change password |
| `id` | Display UID and GID |
| `whoami` | Current username |
| `who` | Logged-in users |
| `groups` | Display group membership |
| `su` | Switch user |
| `sudo` | Execute with elevated privileges |
| `cat /etc/passwd` | User information |
| `cat /etc/group` | Group information |

---

# 8. PROCESS MANAGEMENT

### 🧠 Memory Trick: V P T K N

**View → Process → Top → Kill → Nice**

| Command | Purpose |
|---|---|
| `ps` | Display processes |
| `ps aux` | Display all processes |
| `top` | Live process monitoring |
| `htop` | Interactive process monitoring |
| `pgrep` | Search process by name |
| `pidof` | Find process ID |
| `kill` | Send signal to process |
| `pkill` | Send signal by process name |
| `nice` | Start process with priority |
| `renice` | Change process priority |
| `jobs` | Display background jobs |
| `bg` | Resume job in background |
| `fg` | Bring job to foreground |
| `nohup` | Keep command running after logout |

---

# 9. NETWORKING

### 🧠 Memory Trick: I P D R S C

**IP → Ping → DNS → Route → Socket → Connect**

| Command | Purpose |
|---|---|
| `ip addr` | Display IP address |
| `ip link` | Display network interfaces |
| `ping` | Test connectivity |
| `dig` | DNS lookup |
| `nslookup` | DNS lookup |
| `ip route` | Display routing table |
| `ss -tulnp` | Display listening ports and sockets |
| `curl` | Make HTTP/API requests |
| `wget` | Download files |
| `traceroute` | Trace network path |
| `mtr` | Network path and packet-loss monitoring |
| `lsof -i` | Display network-related open files |
| `ethtool` | Network interface information |

---

# 10. SYSTEM INFORMATION & HARDWARE

### 🧠 Memory Trick: C M D U H S

**CPU → Memory → Disk → Uptime → Hardware → System**

| Command | Purpose |
|---|---|
| `lscpu` | CPU information |
| `free -h` | RAM usage |
| `lsblk` | Block devices |
| `uptime` | System uptime |
| `lspci` | PCI devices |
| `lsusb` | USB devices |
| `lsscsi` | SCSI devices |
| `uname -a` | Kernel/system information |
| `hostnamectl` | Hostname and system details |
| `dmidecode` | BIOS and hardware information |
| `dmesg` | Kernel messages |
| `lsmem` | Memory block information |

---

# 11. SERVICES & SYSTEMD

### 🧠 Memory Trick: S S R E L

**Status → Start → Restart → Enable → Logs**

| Command | Purpose |
|---|---|
| `systemctl status` | Check service status |
| `systemctl start` | Start service |
| `systemctl stop` | Stop service |
| `systemctl restart` | Restart service |
| `systemctl enable` | Enable service at boot |
| `systemctl disable` | Disable service at boot |
| `systemctl reload` | Reload service configuration |
| `systemctl list-units` | List systemd units |
| `journalctl` | View system logs |

---

# 12. LOGS & TROUBLESHOOTING

### 🧠 Memory Trick: J D T G L

**Journal → Dmesg → Tail → Grep → Less**

| Command | Purpose |
|---|---|
| `journalctl` | Systemd logs |
| `dmesg` | Kernel logs |
| `tail -f` | Live log monitoring |
| `grep` | Search errors |
| `less` | Read logs |
| `logger` | Write system log message |
| `last` | Login history |
| `lastb` | Failed login history |
| `lastlog` | Last login information |

---

# 13. PACKAGE MANAGEMENT

### 🧠 Memory Trick: U I R S

**Update → Install → Remove → Search**

### Ubuntu / Debian

| Command | Purpose |
|---|---|
| `apt update` | Update package index |
| `apt upgrade` | Upgrade packages |
| `apt install` | Install package |
| `apt remove` | Remove package |
| `apt search` | Search packages |
| `apt show` | Package information |
| `dpkg -l` | List installed packages |

### RHEL / CentOS / Fedora

| Command | Purpose |
|---|---|
| `dnf check-update` | Check available updates |
| `dnf upgrade` | Upgrade packages |
| `dnf install` | Install package |
| `dnf remove` | Remove package |
| `dnf search` | Search packages |
| `rpm -qa` | List installed RPM packages |

---

# 14. ARCHIVE & COMPRESSION

### 🧠 Memory Trick: T Z G X

**Tar → Zip → Gzip → XZ**

| Command | Purpose |
|---|---|
| `tar` | Create/extract archives |
| `gzip` | Compress files |
| `gunzip` | Decompress gzip |
| `zip` | Create ZIP archive |
| `unzip` | Extract ZIP archive |
| `xz` | XZ compression |
| `zcat` | View compressed files |

---

# 15. SCHEDULING & AUTOMATION

### 🧠 Memory Trick: C A S

**Cron → At → Sleep**

| Command | Purpose |
|---|---|
| `crontab -e` | Edit recurring jobs |
| `crontab -l` | List cron jobs |
| `at` | Schedule one-time job |
| `sleep` | Pause execution |
| `watch` | Repeat command periodically |
| `systemctl list-timers` | Display systemd timers |

---

# 16. ULTIMATE LINUX MEMORY MAP

| Category | Memory Words | Important Commands |
|---|---|---|
| Files | C C M R F | touch, cp, mv, rm, find |
| Viewing | C H T L M | cat, head, tail, less, more |
| Search | G F W L | grep, find, which, locate |
| Disk | L P F U I M | lsblk, fdisk, mkfs, blkid, df, mount |
| Permissions | R W X | chmod, chown, chgrp |
| Users | C M D L S | useradd, usermod, userdel |
| Processes | V P T K N | ps, top, kill, nice |
| Networking | I P D R S C | ip, ping, dig, route, ss, curl |
| Hardware | C M D U H S | lscpu, free, lsblk, uptime |
| Services | S S R E L | systemctl, journalctl |
| Logs | J D T G L | journalctl, dmesg, tail, grep |
| Packages | U I R S | apt, dpkg, dnf |
| Archive | T Z G X | tar, zip, gzip, xz |
| Scheduling | C A S | cron, at, sleep |

---

# 17. DAILY LINUX MEMORY PRACTICE

| Time | Activity |
|---|---|
| 5 Minutes | Recall commands without notes |
| 5 Minutes | Execute commands in terminal |
| 5 Minutes | Solve real-time scenarios |
| 5 Minutes | Explain commands in interview style |

## GOLDEN RULE 🏆

**Don't memorize commands alphabetically. Remember the task first, then recall the command.**

Example:

- Need disk space? → `df -h`
- Need directory size? → `du -sh`
- Need inode usage? → `df -i`
- Need UUID? → `blkid`
- Need SCSI devices? → `lsscsi`
- Need listening ports? → `ss -tulnp`
- Need live logs? → `tail -f`
- Need service status? → `systemctl status`

**My Linux Learning Goal:**

I should be able to understand a Linux administration task, identify the correct command, execute it in the terminal, understand its output, and troubleshoot errors independently.

---

*Linux Administration | Basic to Advanced | Command Memory Notes*  
*Practice every day. Understand the concept. Remember the command. Master Linux.*
