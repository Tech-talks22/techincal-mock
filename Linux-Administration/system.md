# 🐧 Linux System Information – Complete Guide

![Linux](https://img.shields.io/badge/Linux-System%20Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-Practice-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-Learning-blue?style=for-the-badge&logo=devops&logoColor=white)
![Level](https://img.shields.io/badge/Level-Basic%20to%20Advanced-success?style=for-the-badge)

> 🎯 **Objective:** Learn how to collect Linux server information, inspect hardware and software resources, monitor system health, and troubleshoot production servers.

---

## 📚 Table of Contents

1. [OS & Linux Distribution Information](#1-os--linux-distribution-information)
2. [Hostname & System Identity](#2-hostname--system-identity)
3. [CPU Information](#3-cpu-information)
4. [Memory & RAM Information](#4-memory--ram-information)
5. [Disk & Filesystem Information](#5-disk--filesystem-information)
6. [System Uptime & Load Average](#6-system-uptime--load-average)
7. [Hardware Information](#7-hardware-information)
8. [Network System Information](#8-network-system-information)
9. [User & Login Information](#9-user--login-information)
10. [Process & System Resource Information](#10-process--system-resource-information)
11. [BIOS, Kernel & Boot Information](#11-bios-kernel--boot-information)
12. [Date & Time Information](#12-date--time-information)
13. [Environment & System Configuration](#13-environment--system-configuration)
14. [Real-time DevOps Server Troubleshooting](#14-real-time-devops-server-troubleshooting)
15. [30 Practical Tasks](#15-linux-system-information--30-practical-tasks)
16. [Top 10 Commands for Interviews](#16-top-10-commands-to-remember-for-interviews)

---

## 1. 🖥️ OS & Linux Distribution Information

These commands help identify the Linux distribution, OS version, kernel name, kernel release, and system architecture.

| No. | Command | Purpose |
|---|---|---|
| 1 | `cat /etc/os-release` | Display OS distribution details |
| 2 | `lsb_release -a` | Display Linux distribution information |
| 3 | `hostnamectl` | Display hostname and OS information |
| 4 | `uname -a` | Display complete kernel and system information |
| 5 | `uname -s` | Display kernel name |
| 6 | `uname -r` | Display kernel release |
| 7 | `uname -v` | Display kernel version |
| 8 | `uname -m` | Display machine architecture |
| 9 | `uname -n` | Display network hostname |
| 10 | `arch` | Display system architecture |

### 💡 Practical Examples

```bash
cat /etc/os-release
lsb_release -a
hostnamectl
uname -a
uname -r
uname -m
arch
```

**Interview Tip:** 
- `uname -r` → Kernel release.
- `cat /etc/os-release` → Linux distribution and version.
- `uname -m` → CPU architecture.

---

## 2. 🏷️ Hostname & System Identity

These commands help identify the server name, IP addresses, current user, and system identity.

| No. | Command | Purpose |
|---|---|---|
| 1 | `hostname` | Display hostname |
| 2 | `hostname -f` | Display fully qualified hostname |
| 3 | `hostname -I` | Display assigned IP addresses |
| 4 | `hostnamectl status` | Display hostname status |
| 5 | `cat /etc/hostname` | Read configured hostname |
| 6 | `uptime` | Display system running time |
| 7 | `whoami` | Display current username |
| 8 | `id` | Display user and group IDs |

### 💡 Practical Examples

```bash
hostname
hostname -f
hostname -I
hostnamectl status
cat /etc/hostname
whoami
id
```

**Real-time Use Case:** When connecting to multiple production servers, verify the hostname before executing administrative commands.

---

## 3. ⚙️ CPU Information

CPU commands help identify processor architecture, CPU model, available processing units, and CPU configuration.

| No. | Command | Purpose |
|---|---|---|
| 1 | `lscpu` | Display CPU architecture and details |
| 2 | `cat /proc/cpuinfo` | Display detailed CPU information |
| 3 | `nproc` | Display available processing units |
| 4 | `nproc --all` | Display total processing units |
| 5 | `lscpu \| grep "Model name"` | Display CPU model |
| 6 | `lscpu \| grep "^CPU(s):"` | Display logical CPU count |
| 7 | `getconf _NPROCESSORS_ONLN` | Display online CPU count |

### 💡 Practical Examples

```bash
lscpu
cat /proc/cpuinfo
nproc
nproc --all
lscpu | grep "Model name"
lscpu | grep "^CPU(s):"
getconf _NPROCESSORS_ONLN
```

**Important:**
- `nproc` → Processing units available to the current process, subject to system limits.
- `nproc --all` → Processing units installed/recognized by the system.
- `lscpu` → Detailed CPU topology and configuration.

---

## 4. 🧠 Memory & RAM Information

These commands help check total RAM, used memory, available memory, swap usage, and memory statistics.

| No. | Command | Purpose |
|---|---|---|
| 1 | `free -h` | Display RAM and swap usage |
| 2 | `free -m` | Display memory in MB |
| 3 | `free -g` | Display memory in GB |
| 4 | `cat /proc/meminfo` | Display detailed memory information |
| 5 | `vmstat` | Display memory and system statistics |
| 6 | `vmstat 1 5` | Display statistics every second, 5 reports |
| 7 | `top` | Monitor live CPU and memory usage |
| 8 | `sar -r` | Display memory utilization history (if sysstat is installed and collecting data) |

### 💡 Practical Examples

```bash
free -h
free -m
free -g
cat /proc/meminfo
vmstat
vmstat 1 5
top
sar -r
```

### 🔍 Important Memory Fields

| Field | Meaning |
|---|---|
| total | Total installed memory |
| used | Memory currently used |
| free | Completely unused memory |
| shared | Shared memory |
| buff/cache | Buffers and cache |
| available | Estimated memory available for new applications |
| Swap | Disk-backed virtual memory |

> ⚠️ **Interview Tip:** In Linux, low `free` memory does not automatically indicate a memory problem. Linux uses available RAM for cache. Check `available` memory and swap activity.

---

## 5. 💾 Disk & Filesystem Information

These commands help inspect disk utilization, partitions, filesystem types, UUIDs, block devices, and mount points.

| No. | Command | Purpose |
|---|---|---|
| 1 | `df -h` | Display filesystem disk usage |
| 2 | `df -Th` | Display disk usage with filesystem type |
| 3 | `du -sh /var` | Display directory size |
| 4 | `lsblk` | Display block device information |
| 5 | `lsblk -f` | Display filesystem and UUID details |
| 6 | `blkid` | Display block device UUID and filesystem details |
| 7 | `fdisk -l` | Display disk partition information |
| 8 | `parted -l` | Display partition layout |
| 9 | `findmnt` | Display mounted filesystems |
| 10 | `mount` | Display mounted filesystems |
| 11 | `cat /proc/mounts` | Display mounted filesystem details |
| 12 | `ls -lh /dev/` | View device entries |

### 💡 Practical Examples

```bash
df -h
df -Th
du -sh /var
lsblk
lsblk -f
sudo blkid
sudo fdisk -l
sudo parted -l
findmnt
mount
cat /proc/mounts
ls -lh /dev/
```

### 🔍 Important Difference

| Command | What it checks |
|---|---|
| `df -h` | Filesystem-level disk usage |
| `du -sh /var` | Space used by a directory's contents |
| `lsblk` | Disk and block-device hierarchy |
| `blkid` | Filesystem UUID and type |
| `fdisk -l` | Partition information |
| `findmnt` | Mount point information |

> ⚠️ **Production Tip:** If a server reports 100% disk usage, check both `df -h` and `du -sh`. Also check inode usage using `df -i`.

---

## 6. ⏱️ System Uptime & Load Average

These commands help identify how long the server has been running, when it booted, and its current load average.

| No. | Command | Purpose |
|---|---|---|
| 1 | `uptime` | Display uptime and load average |
| 2 | `uptime -p` | Display human-readable uptime |
| 3 | `uptime -s` | Display system boot time |
| 4 | `who -b` | Display last boot time |
| 5 | `w` | Display users and system load |
| 6 | `cat /proc/loadavg` | Display load average values |
| 7 | `top` | Display live load and process information |

### 💡 Practical Examples

```bash
uptime
uptime -p
uptime -s
who -b
w
cat /proc/loadavg
top
```

### 🔍 Understanding Load Average

Example:

```text
load average: 0.50, 0.75, 1.20
```

| Value | Meaning |
|---|---|
| 0.50 | Average load over 1 minute |
| 0.75 | Average load over 5 minutes |
| 1.20 | Average load over 15 minutes |

> 💡 **Important:** Load average represents runnable and uninterruptible tasks, not simply CPU percentage. Compare it with the number of CPU cores and investigate CPU and I/O activity.

---

## 7. 🔧 Hardware Information

These commands help identify physical or virtual hardware components, PCI devices, USB devices, BIOS information, and kernel hardware messages.

| No. | Command | Purpose |
|---|---|---|
| 1 | `lshw` | Display complete hardware details |
| 2 | `lshw -short` | Display hardware summary |
| 3 | `lspci` | Display PCI devices |
| 4 | `lsusb` | Display USB devices |
| 5 | `sudo dmidecode` | Display BIOS and hardware information |
| 6 | `sudo dmidecode -t system` | Display system manufacturer and model |
| 7 | `sudo dmidecode -t bios` | Display BIOS details |
| 8 | `dmesg` | Display kernel hardware and boot messages |
| 9 | `dmesg \| grep -i memory` | Search hardware memory messages |

### 💡 Practical Examples

```bash
sudo lshw
sudo lshw -short
lspci
lsusb
sudo dmidecode
sudo dmidecode -t system
sudo dmidecode -t bios
dmesg
dmesg | grep -i memory
```

**Useful Commands:**

```bash
lspci | grep -i ethernet
lspci | grep -i vga
lsusb
sudo dmesg -T | tail -50
```

> ⚠️ Some hardware details may not be available inside virtual machines or cloud instances. Some commands also require root privileges or package installation.

---

## 8. 🌐 Network System Information

These commands help inspect IP addresses, interfaces, routing tables, ports, network statistics, DNS configuration, and neighbor information.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ip addr` | Display network interface IP addresses |
| 2 | `ip link` | Display network interfaces |
| 3 | `ip route` | Display routing table |
| 4 | `ip -s link` | Display interface statistics |
| 5 | `ss -tulnp` | Display listening TCP/UDP sockets and process details |
| 6 | `ss -s` | Display socket statistics |
| 7 | `ip neigh` | Display neighbor/ARP information |
| 8 | `cat /etc/resolv.conf` | Display DNS resolver configuration |
| 9 | `cat /etc/hosts` | Display local hostname mappings |
| 10 | `sudo ethtool eth0` | Display network card details (if installed) |

### 💡 Practical Examples

```bash
ip addr
ip link
ip route
ip -s link
sudo ss -tulnp
ss -s
ip neigh
cat /etc/resolv.conf
cat /etc/hosts
sudo ethtool eth0
```

**Real-time DevOps Use Case:**

- Verify server IP address.
- Check whether a network interface is UP or DOWN.
- Verify the default gateway.
- Check listening ports.
- Inspect network packet errors and drops.
- Verify DNS resolver configuration.

---

## 9. 👤 User & Login Information

These commands help identify currently logged-in users, login history, user accounts, and group information.

| No. | Command | Purpose |
|---|---|---|
| 1 | `who` | Display logged-in users |
| 2 | `w` | Display logged-in users and activity |
| 3 | `whoami` | Display current user |
| 4 | `id` | Display user and group information |
| 5 | `users` | Display logged-in usernames |
| 6 | `last` | Display login history |
| 7 | `lastlog` | Display last login details |
| 8 | `groups` | Display current user's groups |
| 9 | `getent passwd` | Display user account database |
| 10 | `getent group` | Display group database |

### 💡 Practical Examples

```bash
who
w
whoami
id
users
last
lastlog
groups
getent passwd
getent group
```

**Interview Tip:** 
- `who` → Who is currently logged in?
- `last` → Who logged in previously?
- `id` → What are the current user's UID and GIDs?
- `getent passwd` → Query user account records.

---

## 10. 📊 Process & System Resource Information

These commands help inspect running processes, CPU utilization, memory usage, disk I/O, and system performance.

| No. | Command | Purpose |
|---|---|---|
| 1 | `ps aux` | Display running processes |
| 2 | `ps -ef` | Display process details |
| 3 | `top` | Live process monitoring |
| 4 | `htop` | Interactive process monitoring |
| 5 | `pstree` | Display process hierarchy |
| 6 | `pidstat` | Display process statistics |
| 7 | `vmstat` | Display system performance statistics |
| 8 | `iostat` | Display CPU and disk I/O statistics |
| 9 | `sar` | Display system activity reports |
| 10 | `free -h` | Display memory usage |

### 💡 Practical Examples

```bash
ps aux
ps -ef
top
htop
pstree
pidstat
vmstat 1 5
iostat
sar
free -h
```

**Additional Useful Commands:**

```bash
ps -eo pid,ppid,cmd,%cpu,%mem --sort=-%cpu
ps -eo pid,ppid,cmd,%cpu,%mem --sort=-%mem
```

These commands help identify processes consuming the most CPU or memory.

> 📌 `htop`, `pidstat`, `iostat`, and `sar` may require additional packages such as `htop` and `sysstat`.

---

## 11. 🔐 BIOS, Kernel & Boot Information

These commands help inspect the Linux kernel, boot logs, loaded modules, previous boot logs, and system startup performance.

| No. | Command | Purpose |
|---|---|---|
| 1 | `uname -r` | Display kernel release |
| 2 | `uname -a` | Display kernel details |
| 3 | `dmesg` | Display kernel messages |
| 4 | `journalctl -b` | Display current boot logs |
| 5 | `journalctl -b -1` | Display previous boot logs |
| 6 | `systemd-analyze` | Display boot performance |
| 7 | `systemd-analyze blame` | Display service startup times |
| 8 | `lsmod` | Display loaded kernel modules |
| 9 | `modinfo module_name` | Display kernel module information |
| 10 | `cat /proc/cmdline` | Display kernel boot parameters |

### 💡 Practical Examples

```bash
uname -r
uname -a
dmesg
journalctl -b
journalctl -b -1
systemd-analyze
systemd-analyze blame
lsmod
modinfo ext4
cat /proc/cmdline
```

### 🔍 Useful Log Commands

```bash
journalctl -p err
journalctl -b -p err
journalctl -b -1 -p err
journalctl -xe
```

**Real-time Use Case:** When a production server unexpectedly reboots, inspect previous boot logs and kernel messages to investigate possible causes.

---

## 12. 🕒 Date & Time Information

These commands help inspect the current date, system clock, timezone, hardware clock, and time synchronization status.

| No. | Command | Purpose |
|---|---|---|
| 1 | `date` | Display current date and time |
| 2 | `timedatectl` | Display time and timezone information |
| 3 | `cal` | Display calendar |
| 4 | `sudo hwclock` | Display hardware clock |
| 5 | `timedatectl status` | Display time synchronization status |
| 6 | `cat /etc/timezone` | Display configured timezone (if available) |

### 💡 Practical Examples

```bash
date
timedatectl
cal
sudo hwclock
timedatectl status
cat /etc/timezone
```

**Real-time DevOps Use Case:** Incorrect server time can affect application logs, authentication, scheduled jobs, certificates, and monitoring alerts.

---

## 13. 🌱 Environment & System Configuration

These commands help inspect environment variables, resource limits, kernel parameters, and system configuration.

| No. | Command | Purpose |
|---|---|---|
| 1 | `env` | Display environment variables |
| 2 | `printenv` | Print environment variables |
| 3 | `echo $PATH` | Display PATH variable |
| 4 | `echo $HOME` | Display home directory |
| 5 | `ulimit -a` | Display resource limits |
| 6 | `sysctl -a` | Display kernel parameters |
| 7 | `sysctl kernel.hostname` | Display kernel hostname parameter |
| 8 | `cat /proc/version` | Display kernel build information |
| 9 | `cat /proc/uptime` | Display uptime in seconds |
| 10 | `getconf PAGE_SIZE` | Display memory page size |

### 💡 Practical Examples

```bash
env
printenv
echo $PATH
echo $HOME
ulimit -a
sysctl -a
sysctl kernel.hostname
cat /proc/version
cat /proc/uptime
getconf PAGE_SIZE
```

> ⚠️ `sysctl -a` can produce a very large output. Use filters when checking a particular kernel parameter.

Example:

```bash
sysctl -a | grep vm
sysctl net.ipv4.ip_forward
```

---

## 14. 🚨 Real-time DevOps Server Troubleshooting

These commands are especially useful when investigating production Linux server tickets.

| Scenario | Command |
|---|---|
| Check OS version | `cat /etc/os-release` |
| Check kernel version | `uname -r` |
| Check CPU model | `lscpu` |
| Check CPU cores | `nproc` |
| Check RAM utilization | `free -h` |
| Check disk utilization | `df -h` |
| Check large directory size | `du -sh /var/log` |
| Check mounted disks | `lsblk` |
| Check server uptime | `uptime` |
| Check load average | `cat /proc/loadavg` |
| Check network interfaces | `ip addr` |
| Check listening ports | `sudo ss -tulnp` |
| Check logged-in users | `who` |
| Check running processes | `ps aux` |
| Check previous boot errors | `journalctl -b -1 -p err` |
| Check boot time | `systemd-analyze` |
| Check hardware information | `sudo lshw -short` |
| Check system logs | `journalctl -xe` |

### 🔥 Production Troubleshooting Examples

**Scenario 1: Server CPU utilization is high**

```bash
uptime
nproc
top
ps -eo pid,cmd,%cpu --sort=-%cpu | head
```

**Scenario 2: Server RAM utilization is high**

```bash
free -h
top
ps -eo pid,cmd,%mem --sort=-%mem | head
vmstat 1 5
```

**Scenario 3: Disk utilization is 100%**

```bash
df -h
df -i
du -sh /var/log
find /var/log -type f -size +100M -ls
```

**Scenario 4: Application port is not listening**

```bash
ss -tulnp
sudo ss -tulnp | grep ':8080'
```

**Scenario 5: Server network issue**

```bash
ip addr
ip link
ip route
ip neigh
cat /etc/resolv.conf
```

**Scenario 6: Server unexpectedly rebooted**

```bash
uptime
who -b
last -x
journalctl -b -1 -p err
dmesg -T | tail -100
```

**Scenario 7: Server boot is slow**

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
```

> 🎯 **Production Tip:** Never depend on a single command. Correlate CPU, memory, disk, process, network, and logs to identify the actual root cause.

---

## 15. 🧪 Linux System Information – 30 Practical Tasks

![Practice](https://img.shields.io/badge/Practice-30%20Hands--On%20Tasks-success?style=for-the-badge)

Practice these tasks in your Ubuntu terminal.

### ✅ Practice Checklist

- [ ] **Task 1:** Display complete Linux OS information.
- [ ] **Task 2:** Find Linux distribution name and version.
- [ ] **Task 3:** Display kernel version.
- [ ] **Task 4:** Display complete kernel information.
- [ ] **Task 5:** Find system architecture.
- [ ] **Task 6:** Display hostname.
- [ ] **Task 7:** Display fully qualified hostname.
- [ ] **Task 8:** Check server uptime.
- [ ] **Task 9:** Find system boot time.
- [ ] **Task 10:** Display CPU information.
- [ ] **Task 11:** Find total CPU cores.
- [ ] **Task 12:** Display CPU model name.
- [ ] **Task 13:** Check total RAM and available RAM.
- [ ] **Task 14:** Display detailed memory information.
- [ ] **Task 15:** Check swap memory usage.
- [ ] **Task 16:** Display disk utilization.
- [ ] **Task 17:** Find filesystem types.
- [ ] **Task 18:** List all block devices.
- [ ] **Task 19:** Find UUID of disk partitions.
- [ ] **Task 20:** Display partition information.
- [ ] **Task 21:** Check hardware information.
- [ ] **Task 22:** Find PCI devices.
- [ ] **Task 23:** Find USB devices.
- [ ] **Task 24:** Display network interface information.
- [ ] **Task 25:** Find server IP address.
- [ ] **Task 26:** Display routing table.
- [ ] **Task 27:** Find currently logged-in users.
- [ ] **Task 28:** Display running processes.
- [ ] **Task 29:** Check current system load average.
- [ ] **Task 30:** Check current timezone and time synchronization.

### 🏆 Challenge

Complete all 30 tasks without copying commands from this document. Try to explain what each command does before executing it.

---

## 16. ⭐ Top 10 Commands to Remember for Interviews

| No. | Command | Remember |
|---|---|---|
| 1 | `uname -a` | Kernel and architecture |
| 2 | `cat /etc/os-release` | Operating system |
| 3 | `lscpu` | CPU details |
| 4 | `free -h` | Memory utilization |
| 5 | `df -h` | Disk utilization |
| 6 | `lsblk` | Block devices |
| 7 | `uptime` | Uptime and load average |
| 8 | `lspci` | PCI hardware |
| 9 | `ip addr` | Network information |
| 10 | `hostnamectl` | System identity |

### 🧠 Quick Memory Trick

| Resource | Command |
|---|---|
| OS | `cat /etc/os-release` |
| Kernel | `uname -r` |
| CPU | `lscpu` |
| RAM | `free -h` |
| Disk | `df -h` |
| Block Devices | `lsblk` |
| Uptime | `uptime` |
| Hardware | `lshw -short` |
| Network | `ip addr` |
| Processes | `top` |

---

## 📌 Important Notes & Package Installation

Some commands may not be installed by default on Ubuntu.

Install commonly used tools:

```bash
sudo apt update
sudo apt install -y lshw lsb-release dmidecode \
  sysstat htop ethtool pciutils usbutils \
  parted util-linux
```

| Package | Useful Commands |
|---|---|
| `lshw` | `lshw` |
| `lsb-release` | `lsb_release` |
| `dmidecode` | `dmidecode` |
| `sysstat` | `sar`, `iostat`, `pidstat` |
| `htop` | `htop` |
| `ethtool` | `ethtool` |
| `pciutils` | `lspci` |
| `usbutils` | `lsusb` |
| `parted` | `parted` |

> ⚠️ Some commands require `sudo`. On cloud servers and containers, hardware and BIOS information may be restricted or unavailable.

---

## 🎤 Interview Preparation Questions

1. How do you check the Linux OS version?
2. What is the difference between kernel version and OS version?
3. How do you check CPU architecture?
4. What is the difference between `nproc` and `nproc --all`?
5. How do you check total RAM and available RAM?
6. What is the difference between `free -h` and `vmstat`?
7. What is the difference between `df -h` and `du -sh`?
8. How do you check disk UUID?
9. What is the difference between `lsblk` and `fdisk -l`?
10. How do you check Linux server uptime?
11. What is load average in Linux?
12. How do you identify the CPU-consuming process?
13. How do you identify the memory-consuming process?
14. How do you check listening ports?
15. How do you find the server's IP address?
16. What is the purpose of `/proc`?
17. How do you check currently logged-in users?
18. How do you inspect previous boot logs?
19. How do you check Linux kernel modules?
20. How do you investigate a slow Linux server?

---

## 🎯 Final Learning Roadmap

To become confident in Linux System Administration and DevOps troubleshooting, follow this order:

1. OS and Kernel Information
2. Hostname and System Identity
3. CPU Information
4. Memory and RAM
5. Disk and Filesystems
6. Uptime and Load Average
7. Hardware Information
8. Network Information
9. User and Login Information
10. Process and Resource Monitoring
11. BIOS and Boot Information
12. Date and Time
13. Environment and System Configuration
14. Production Troubleshooting

---

## 🚀 Key Takeaways

- Learn how to identify the Linux OS and kernel.
- Understand CPU, RAM, disk, and filesystem information.
- Practice hardware and network inspection commands.
- Monitor processes and system resource utilization.
- Investigate boot issues and system logs.
- Practice production troubleshooting scenarios.

**My recommendation:** First become strong in `uname`, `hostnamectl`, `lscpu`, `free`, `df`, `lsblk`, `uptime`, `lspci`, `ip`, and `top`.

> 💪 Strong Linux system-information knowledge is the foundation for Linux Administration, Cloud Engineering, and DevOps troubleshooting.

**Happy Learning! 🐧🔥**

---

### 📁 Suggested GitHub Repository Structure

```text
Linux-Administration/
│
├── 01-Directory-Management/
│   └── Linux-Directory-Creation.md
│
├── 02-File-Management/
│   └── Linux-File-Creation.md
│
├── 03-File-Viewing/
│   └── Linux-File-Viewing.md
│
├── 04-Directory-Viewing-Searching/
│   └── Linux-Directory-Viewing-and-Searching.md
│
├── 05-File-Searching/
│   └── Linux-File-Searching.md
│
├── 06-File-and-Directory-Permissions/
│   └── Linux-File-and-Directory-Permissions.md
│
├── 07-System-Information/
│   └── Linux-System-Information.md
│
└── README.md
```

### 📤 Suggested Git Commit

```bash
git add .
git commit -m "Add Linux System Information commands and practical tasks"
git push origin main
```
