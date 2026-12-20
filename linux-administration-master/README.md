# Linux Administration – Complete Concepts, Commands & Real-Time Practice

> GitHub-ready reference. Same format throughout: **Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice**.

## How to use
- Practise in a disposable Ubuntu or Rocky Linux VM.
- Check `man <command>` and `<command> --help` for options and distribution differences.
- Some commands require extra packages and some paths differ between distributions.
- Do not run destructive disk, filesystem, recursive permission, account deletion, firewall or bootloader operations on production systems.
- Record task, commands, output, verification and troubleshooting notes in your lab journal.

## Repository structure
```text
linux-administration-master/
├── README.md
├── 01-files-and-directories/
│   └── README.md
├── 02-file-viewing-and-searching/
│   └── README.md
├── 03-system-information/
│   └── README.md
├── 04-users-and-groups/
│   └── README.md
├── 05-permissions-and-ownership/
│   └── README.md
├── 06-process-management/
│   └── README.md
├── 07-networking/
│   └── README.md
├── 08-disk-and-storage-management/
│   └── README.md
├── 09-archive-and-compression/
│   └── README.md
├── 10-package-management/
│   └── README.md
├── 11-service-management/
│   └── README.md
├── 12-log-management/
│   └── README.md
├── 13-scheduling-and-automation/
│   └── README.md
├── 14-shell-and-environment/
│   └── README.md
├── 15-boot-and-kernel/
│   └── README.md
├── 16-linux-security/
│   └── README.md
├── 17-backup-and-recovery/
│   └── README.md
├── 18-hardware-and-devices/
│   └── README.md
├── 19-performance-and-troubleshooting/
│   └── README.md
├── 20-virtualization-and-containers/
│   └── README.md
├── 21-filesystem-internals/
│   └── README.md
├── 22-shared-storage/
│   └── README.md
└── templates/
    └── concept-task-template.md
```

## Domain index
| # | Domain | Rows |
|---:|---|---:|
| 1 | [Files & Directories](01-files-and-directories/README.md) | 12 |
| 2 | [File Viewing & Searching](02-file-viewing-and-searching/README.md) | 13 |
| 3 | [System Information](03-system-information/README.md) | 11 |
| 4 | [Users & Groups](04-users-and-groups/README.md) | 14 |
| 5 | [Permissions & Ownership](05-permissions-and-ownership/README.md) | 10 |
| 6 | [Process Management](06-process-management/README.md) | 10 |
| 7 | [Networking](07-networking/README.md) | 13 |
| 8 | [Disk & Storage Management](08-disk-and-storage-management/README.md) | 20 |
| 9 | [Archive & Compression](09-archive-and-compression/README.md) | 8 |
| 10 | [Package Management](10-package-management/README.md) | 10 |
| 11 | [Service Management](11-service-management/README.md) | 9 |
| 12 | [Log Management](12-log-management/README.md) | 9 |
| 13 | [Scheduling & Automation](13-scheduling-and-automation/README.md) | 6 |
| 14 | [Shell & Environment](14-shell-and-environment/README.md) | 10 |
| 15 | [Boot & Kernel](15-boot-and-kernel/README.md) | 9 |
| 16 | [Linux Security](16-linux-security/README.md) | 9 |
| 17 | [Backup & Recovery](17-backup-and-recovery/README.md) | 8 |
| 18 | [Hardware & Devices](18-hardware-and-devices/README.md) | 7 |
| 19 | [Performance & Troubleshooting](19-performance-and-troubleshooting/README.md) | 8 |
| 20 | [Virtualization & Containers](20-virtualization-and-containers/README.md) | 9 |
| 21 | [Filesystem Internals](21-filesystem-internals/README.md) | 8 |
| 22 | [Shared Storage](22-shared-storage/README.md) | 6 |

# 01. Files & Directories

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Directory navigation | Current directory | `pwd` | Confirm location before running a deployment script. |
| Directory navigation | Change directory | `cd, cd .., cd ~, cd -` | Navigate between application, configuration and log folders. |
| File listing | List files and hidden files | `ls, ls -l, ls -la, ls -lh` | Check config file existence, ownership and size. |
| File creation | Create files | `touch` | Create a placeholder config or test file. |
| Directory creation | Create directories | `mkdir, mkdir -p` | Create nested release directories under /opt/app. |
| File copy | Copy files and directories | `cp, cp -r, cp -a` | Back up a config before a change or stage deployment artifacts. |
| Move and rename | Move or rename files | `mv` | Move a release artifact or preserve the previous config. |
| File removal | Remove files and directories | `rm, rmdir` | Remove approved temporary files after verifying the exact path. |
| File type | Identify file type | `file` | Identify whether an uploaded artifact is a script, archive or binary. |
| Metadata | Inspect metadata | `stat` | Check ownership, permissions, size and modification time. |
| Links | Create symbolic and hard links | `ln, ln -s, readlink` | Point /opt/app/current to the active release for controlled rollback. |
| Directory size | Check directory size | `du, du -sh` | Find which application directory consumes storage. |

# 02. File Viewing & Searching

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| File viewing | Display file contents | `cat, tac` | Read a small application configuration file. |
| File viewing | Read large files page by page | `less, more` | Inspect a large log without opening a full editor. |
| File viewing | Read first and last lines | `head, tail` | Check config headers or latest log entries. |
| Live log viewing | Follow a growing log | `tail -f, tail -F` | Watch logs while reproducing an application issue. |
| Text search | Search patterns | `grep, grep -i, grep -n, grep -r, grep -E` | Find ERROR messages, request IDs or failed logins. |
| File search | Search by name, type, size and age | `find` | Locate old logs or large files under an application directory. |
| Command lookup | Find executable path | `which, command -v, whereis` | Confirm which binary a script will execute. |
| File lookup database | Locate known files | `locate, updatedb` | Quickly find a known file where locate is configured. |
| Count data | Count lines, words and bytes | `wc` | Count errors or records in a generated report. |
| Sort and deduplicate | Sort and count repeated values | `sort, uniq` | Identify most frequent IPs or repeated errors. |
| Compare files | Compare file versions | `diff, cmp` | Compare current config with a known-good backup. |
| Text processing | Extract or transform text | `cut, awk, sed, tr` | Extract fields from logs or transform a copied config. |
| Pipelines | Combine commands | `grep, sort, uniq, wc, xargs` | Build a summary of frequent errors from a log. |

# 03. System Information

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| OS details | Identify distribution and release | `cat /etc/os-release, hostnamectl` | Confirm OS version before installing an agent. |
| Kernel details | Check kernel version and architecture | `uname -a, uname -r, arch` | Check compatibility during kernel or driver investigation. |
| Hostname | View or change hostname | `hostname, hostnamectl` | Verify server identity before a change. |
| Uptime and load | Check uptime and load average | `uptime` | Investigate overload or recent reboot. |
| CPU information | Inspect CPU topology and count | `lscpu, nproc` | Confirm CPU count when sizing an application VM. |
| Memory information | Inspect memory and swap | `free -h, vmstat` | Investigate memory pressure or swapping. |
| Logged-in users | Inspect active sessions | `who, w, users` | Identify active sessions before maintenance. |
| Identity | Check current account identity | `whoami, id` | Confirm which account executes an administrative command. |
| Date and time | Inspect clock and timezone | `date, timedatectl` | Investigate mismatched timestamps across logs. |
| Environment | Inspect environment variables | `env, printenv` | Check required application environment variables. |
| Hardware summary | Inspect hardware details | `lshw, dmidecode` | Collect VM or physical host inventory where installed. |

# 04. Users & Groups

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| User account management | User creation | `useradd, adduser, passwd` | Create a named account for a newly joined engineer. |
| User account management | Create home directory | `useradd -m, ls -ld` | Ensure a new account has a home directory for SSH keys. |
| User account management | User deletion | `userdel, userdel -r` | Deprovision an account after access and data-retention checks. |
| User account management | User modification | `usermod, chfn, chsh` | Change login shell or account attributes. |
| User account management | User locking and unlocking | `usermod -L, usermod -U, passwd -l, passwd -u` | Temporarily lock or restore password access after security review. |
| User account management | Password and expiry | `passwd, chage -l, chage -M, chage -E` | Reset a password or configure expiry for a temporary account. |
| Group management | Create, delete and rename groups | `groupadd, groupdel, groupmod` | Create a devops group or rename a project group. |
| Group management | Add and remove group members | `usermod -aG, gpasswd -a, gpasswd -d` | Grant or revoke approved project group membership. |
| Group management | List groups and membership | `groups, getent group` | Verify team group membership. |
| User identification | UID and GID | `id -u, id -g, getent passwd` | Identify numeric ownership during file access troubleshooting. |
| User identification | Primary and secondary groups | `id -gn, id -nG, id -G` | Verify default and supplementary group membership. |
| User identification | Login history | `last, lastlog` | Review recent account activity during an audit. |
| Access management | Sudo privileges | `sudo -l, visudo` | Audit administrative commands an engineer may run. |
| Service accounts | Create system account | `useradd -r, usermod -s` | Create a dedicated non-interactive account for an application. |

# 05. Permissions & Ownership

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Basic permissions | Read, write and execute | `chmod, ls -l` | Give an application account minimum access to a config or script. |
| Numeric permissions | Set octal permissions | `chmod 644, chmod 755` | Apply approved file and directory permission patterns. |
| Symbolic permissions | Change individual permissions | `chmod u+x, chmod g-w, chmod o-r` | Give execute permission to a deployment script only where needed. |
| Ownership | Change file owner | `chown` | Assign application files to the service account. |
| Group ownership | Change group owner | `chgrp` | Set a shared project directory to the approved team group. |
| Recursive ownership | Change ownership recursively | `chown -R, chmod -R` | Correct a lab release tree after checking the exact target. |
| Default permissions | Configure umask | `umask` | Ensure new files follow the team's default access policy. |
| Special permissions | setuid, setgid and sticky bit | `chmod, ls -l` | Enable group inheritance or protect a shared temporary directory. |
| ACL | View and set access control lists | `getfacl, setfacl` | Give one named engineer access without changing whole-group permissions. |
| SELinux | Inspect and restore contexts | `getenforce, sestatus, ls -Z, restorecon, semanage` | Investigate access denial despite apparently correct Unix permissions. |

# 06. Process Management

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Process listing | List processes | `ps, ps aux, ps -ef` | Identify the process running an application. |
| Live monitoring | Monitor CPU and memory | `top, htop` | Find a process consuming unusually high CPU or memory. |
| Process search | Find process by name | `pgrep, pidof` | Find the PID of an application before investigation. |
| Process termination | Send process signals | `kill, pkill, killall` | Gracefully stop a stuck lab process after checking impact. |
| Signals | Send TERM, KILL or HUP | `kill -TERM, kill -KILL, kill -HUP` | Request graceful shutdown or reload; force-kill only as last resort. |
| Priority | Adjust scheduling priority | `nice, renice` | Lower priority of a non-critical batch task in a lab. |
| Background jobs | Manage shell jobs | `jobs, bg, fg, nohup` | Run a long maintenance task without keeping terminal attached. |
| Process tree | Inspect parent-child relationships | `pstree, ps --forest` | Trace worker processes spawned by an application. |
| Open files | Inspect files held by processes | `lsof` | Find which process has a file or socket open. |
| Process statistics | Inspect per-process resources | `pidstat, pmap` | Investigate memory or CPU use of a specific process. |

# 07. Networking

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| IP addressing | Inspect IP addresses | `ip addr, hostname -I` | Confirm server private IP during connectivity checks. |
| Network interfaces | Inspect interface state | `ip link` | Check whether a network interface is up or down. |
| Routing | Inspect routes | `ip route` | Investigate why a server cannot reach another subnet. |
| DNS | Resolve hostnames | `dig, nslookup, getent hosts, resolvectl` | Check whether an application hostname resolves correctly. |
| Connectivity | Test reachability | `ping, tracepath, traceroute` | Test network reachability and investigate path issues where permitted. |
| Port connectivity | Test TCP port | `nc -vz, telnet` | Verify whether an application or database port is reachable. |
| HTTP testing | Send HTTP requests | `curl, wget` | Test a health endpoint and inspect response headers. |
| Listening ports | Inspect listening sockets | `ss -tulnp, lsof -i` | Identify which process listens on port 8080. |
| Firewall | Inspect host firewall | `ufw, firewall-cmd, nft` | Check whether host firewall allows an approved application port. |
| SSH | Secure remote login | `ssh, ssh-keygen, ssh-copy-id` | Connect to a Linux server using approved key authentication. |
| File transfer | Copy files securely | `scp, sftp, rsync` | Transfer deployment artifacts to a remote server. |
| Packet capture | Capture network traffic | `tcpdump` | Capture traffic in a lab to investigate connection failures. |
| Network statistics | Inspect interface and socket stats | `ip -s link, ss -s, sar -n` | Investigate interface errors, socket counts or utilization. |

# 08. Disk & Storage Management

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

# 09. Archive & Compression

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Tar archive | Create archive | `tar -cvf, tar -czvf` | Bundle application logs and config for a support ticket. |
| Tar extraction | Extract archive | `tar -xvf, tar -xzvf` | Extract a release package into a staging directory. |
| Tar inspection | List archive contents | `tar -tf` | Inspect package contents before extracting. |
| Gzip | Compress and decompress gzip | `gzip, gunzip, zcat` | Compress older logs to reduce storage. |
| Bzip2 | Compress and decompress bzip2 | `bzip2, bunzip2, bzcat` | Handle a compressed backup supplied by another team. |
| Xz | Compress and decompress xz | `xz, unxz, xzcat` | Archive large files with xz compression. |
| Zip | Create and extract ZIP | `zip, unzip` | Exchange compressed bundles with teams using ZIP format. |
| Integrity | Verify checksums | `sha256sum, sha512sum` | Verify a transferred backup or release artifact. |

# 10. Package Management

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| APT metadata | Refresh package index | `apt update` | Refresh metadata before installing an approved Ubuntu package. |
| APT install | Install packages | `apt install` | Install curl, git or a monitoring agent on Ubuntu. |
| APT remove | Remove packages | `apt remove, apt purge` | Remove an obsolete package after checking dependencies. |
| APT upgrade | Upgrade packages | `apt upgrade, apt full-upgrade` | Apply approved updates during a maintenance window. |
| APT search | Search package names | `apt search, apt show` | Find the package that provides a required utility. |
| DPKG inventory | List installed packages | `dpkg -l, dpkg -S` | Audit installed software or identify package ownership of a binary. |
| DNF install | Install RHEL-family packages | `dnf install` | Install an approved package on Rocky, AlmaLinux or RHEL. |
| DNF update | Update packages | `dnf check-update, dnf upgrade` | Apply approved updates on a RHEL-family server. |
| RPM inventory | Inspect RPM packages | `rpm -qa, rpm -qi, rpm -qf` | Check installed package versions and file ownership. |
| Repository management | Inspect repositories | `apt-cache policy, dnf repolist` | Troubleshoot package failures caused by repository configuration. |

# 11. Service Management

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Service status | Check service status | `systemctl status` | Check whether Nginx or an application service is running. |
| Start and stop | Start or stop service | `systemctl start, systemctl stop` | Start after validation or stop during approved maintenance. |
| Restart and reload | Restart or reload service | `systemctl restart, systemctl reload` | Apply configuration using the least disruptive supported operation. |
| Boot enablement | Enable or disable service at boot | `systemctl enable, systemctl disable` | Ensure an approved application starts after reboot. |
| Service inventory | List services | `systemctl list-units --type=service, systemctl list-unit-files` | Review active and enabled services during inventory. |
| Failed services | Identify failed units | `systemctl --failed` | Find services that failed during startup. |
| Unit inspection | Inspect unit definition | `systemctl cat, systemctl show` | Review how a service is configured and which executable it starts. |
| Unit changes | Edit unit override | `systemctl edit, systemctl daemon-reload` | Add an approved override and reload systemd configuration. |
| Service state | Check active and enabled state | `systemctl is-enabled, systemctl is-active` | Verify service state after deployment or reboot. |

# 12. Log Management

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| System journal | Read system logs | `journalctl` | Investigate system and service events around an incident. |
| Service logs | Filter logs by service | `journalctl -u nginx` | Review one service's logs instead of all system logs. |
| Time filtering | Filter by time window | `journalctl --since, journalctl --until` | Narrow investigation to the incident period. |
| Live journal | Follow new events | `journalctl -f` | Watch service events while testing a fix. |
| Priority filtering | Show errors and warnings | `journalctl -p err, journalctl -p warning` | Find high-priority system messages. |
| Traditional log files | Read /var/log files | `less, tail, grep` | Search authentication, boot or application logs. |
| Authentication logs | Review login and sudo events | `journalctl, /var/log/auth.log, /var/log/secure` | Investigate failed SSH logins; paths vary by distribution. |
| Log rotation | Inspect and test logrotate | `logrotate -d, logrotate -f` | Prevent logs filling disk; force rotation only in a lab or approved window. |
| Audit logs | Search audit events | `ausearch, aureport` | Investigate security events where auditd is configured. |

# 13. Scheduling & Automation

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| User cron | Create and list user cron jobs | `crontab -e, crontab -l` | Schedule a daily report or cleanup script for a dedicated account. |
| System cron | Configure system cron | `/etc/crontab, /etc/cron.d` | Manage centrally configured scheduled maintenance jobs. |
| Cron troubleshooting | Inspect scheduler logs | `journalctl, grep cron /var/log/syslog` | Investigate why a scheduled backup or report did not run. |
| One-time scheduling | Schedule one-time job | `at, atq, atrm` | Schedule a one-off task during an approved maintenance window. |
| Systemd timers | Inspect timers | `systemctl list-timers, systemctl status` | Schedule a service-based task using systemd timers. |
| Script execution | Run shell scripts | `bash, sh, chmod` | Automate recurring checks such as disk usage and service status. |

# 14. Shell & Environment

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Shell identification | Identify current shell | `echo $SHELL, ps -p $$` | Confirm which shell an automation account uses. |
| Variables | Create and export variables | `VAR=value, export, unset` | Pass application configuration into a deployment process. |
| Environment | Inspect environment variables | `env, printenv` | Troubleshoot missing environment variables. |
| History | Review shell history | `history` | Review commands used in a lab; avoid storing secrets in history. |
| Aliases | Create and remove aliases | `alias, unalias` | Create safe shortcuts for repeated operational commands. |
| Redirection | Redirect output and errors | `>, >>, <, 2>, 2>&1` | Save diagnostic output and errors to an incident evidence file. |
| Pipelines | Pipe command output | `\|, tee` | Filter diagnostic output and save a copy for a ticket. |
| Exit status | Check command success | `$?, exit` | Make a script report failure when a critical command fails. |
| Quoting | Handle spaces and expansion | `single quotes, double quotes, $(command)` | Prevent filenames or variables from breaking scripts. |
| Startup files | Configure shell startup | `.bashrc, .bash_profile, /etc/profile` | Configure PATH and environment for login sessions. |

# 15. Boot & Kernel

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Boot target | Inspect default systemd target | `systemctl get-default, systemctl list-units` | Confirm whether server boots into multi-user or graphical mode. |
| Boot logs | Inspect current and previous boot | `journalctl -b, journalctl -b -1` | Investigate errors during latest or previous boot. |
| Kernel version | Inspect running kernel | `uname -r` | Verify active kernel after a planned update. |
| Kernel messages | Inspect kernel messages | `dmesg, dmesg -T` | Investigate hardware, driver and kernel warnings. |
| Kernel modules | List and inspect modules | `lsmod, modinfo` | Check whether a required kernel module is loaded. |
| Module management | Load or remove module | `modprobe` | Load a required module in a controlled lab. |
| Sysctl | Inspect kernel parameters | `sysctl -a, sysctl -n` | Review approved kernel network or memory tuning settings. |
| Initramfs | Inspect or rebuild initramfs | `lsinitramfs, dracut` | Learn recovery procedures for missing drivers or initramfs issues. |
| Bootloader | Inspect boot entries | `grubby, grubby --info=ALL` | Review kernel boot entries in a lab; avoid casual production changes. |

# 16. Linux Security

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Sudo policy | Inspect sudo policy | `sudo -l, visudo` | Audit which administrative commands a user can execute. |
| SSH security | Inspect SSH configuration | `sshd -T, ssh-keygen` | Review SSH settings and use key-based access. |
| Firewall | Inspect firewall rules | `ufw status, firewall-cmd --list-all, nft list ruleset` | Confirm only approved inbound ports are allowed. |
| SELinux | Inspect SELinux state and denials | `getenforce, sestatus, ausearch, restorecon` | Diagnose policy denials affecting a web application. |
| File integrity | Calculate and monitor file hashes | `sha256sum, aide` | Detect unexpected changes to important files. |
| Account audit | Review accounts and logins | `getent passwd, last, lastlog` | Review local accounts and recent login activity. |
| Listening services | Audit listening ports | `ss -tulpen` | Identify unnecessary network services exposed by a server. |
| Security updates | Apply approved patches | `apt, dnf` | Install security updates through change management. |
| Login controls | Inspect PAM and lockout policy | `faillock, PAM configuration files` | Investigate account lockout or authentication policy behaviour. |

# 17. Backup & Recovery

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

# 18. Hardware & Devices

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| PCI devices | List PCI hardware | `lspci` | Identify virtual or physical network and storage controllers. |
| USB devices | List USB hardware | `lsusb` | Inspect attached USB devices on a physical lab machine. |
| CPU details | Inspect processor topology | `lscpu` | Confirm processor topology and virtualization capabilities. |
| Memory details | Inspect memory hardware | `free -h, dmidecode` | Collect memory capacity and hardware information where supported. |
| Block devices | Inspect disks | `lsblk, blkid` | Identify attached disks and filesystem signatures. |
| Device events | Inspect kernel and udev events | `dmesg, udevadm` | Investigate a device that is not detected correctly. |
| Sensors | Inspect temperature and fans | `sensors` | Review temperature and fan readings on supported hardware. |

# 19. Performance & Troubleshooting

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| CPU performance | Find CPU-heavy processes | `top, htop, mpstat, ps` | Investigate high CPU alerts and identify the responsible process. |
| Memory performance | Inspect memory pressure | `free, vmstat, sar` | Investigate memory exhaustion and swapping. |
| Disk capacity | Find disk and inode pressure | `df, du, find` | Investigate disk-full or inode-full alerts. |
| Disk I/O | Inspect storage performance | `iostat, iotop` | Investigate slow application response caused by storage activity. |
| Network performance | Inspect sockets and throughput | `ss, sar -n, iperf3` | Investigate latency or throughput problems in an approved lab. |
| Process diagnostics | Inspect resources and open files | `ps, pidstat, lsof` | Identify resource-heavy processes and files held open. |
| System events | Correlate kernel and service events | `dmesg, journalctl` | Correlate kernel warnings with application failures. |
| Root-cause sequence | Collect baseline diagnostics | `date, hostname, uptime, free, df, ss, journalctl` | Follow a repeatable investigation sequence instead of random commands. |

# 20. Virtualization & Containers

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Virtualization detection | Identify VM or container environment | `systemd-detect-virt, lscpu` | Confirm whether a Linux host runs in a VM or container. |
| KVM/libvirt | Inspect and manage VMs | `virsh, virt-install` | Manage disposable lab virtual machines where libvirt is installed. |
| Docker inventory | List containers and images | `docker ps, docker ps -a, docker images` | Inspect application containers after deployment. |
| Docker logs | Read container logs | `docker logs` | Investigate errors emitted by a containerized application. |
| Docker execution | Run commands inside container | `docker exec` | Inspect configuration or processes inside a running lab container. |
| Docker inspection | Inspect container configuration | `docker inspect` | Check environment, mounts, networking and restart policy. |
| Docker storage | Inspect volumes | `docker volume ls, docker volume inspect` | Verify persistent data volumes used by containers. |
| Docker networking | Inspect container networks | `docker network ls, docker network inspect` | Troubleshoot communication between application containers. |
| Kubernetes node runtime | Inspect runtime and workloads | `crictl, kubectl` | Inspect container runtime state and Kubernetes workloads where configured. |

# 21. Filesystem Internals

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

# 22. Shared Storage

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| NFS client | Inspect and mount NFS shares | `showmount -e, mount -t nfs, findmnt` | Mount a shared application directory from an NFS server. |
| NFS server exports | Inspect and export shared paths | `/etc/exports, exportfs -v, exportfs -ra` | Configure and review NFS exports in a lab. |
| NFS troubleshooting | Inspect RPC and NFS service | `rpcinfo, showmount, journalctl` | Investigate why a client cannot mount a shared NFS path. |
| SMB/CIFS client | Access SMB shares | `mount -t cifs, smbclient` | Access a shared directory hosted by a Windows-compatible file server. |
| Persistent shared mounts | Configure remote mounts | `/etc/fstab, systemctl status remote-fs.target` | Ensure a shared directory mounts reliably after boot. |
| Shared permissions | Investigate UID, GID and ACL | `id, getfacl, chmod, chown` | Diagnose access issues caused by UID/GID or ACL mismatches. |

## Reusable row template

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Example concept | Example sub-concept | `command1`, `command2` | Describe a realistic company task, what to investigate, what to change, and how to verify it. |

## Lab completion checklist
- [ ] Understand the concept and sub-concept.
- [ ] Practise each listed command and relevant options.
- [ ] Complete the real-time task in a VM.
- [ ] Verify the expected result.
- [ ] Troubleshoot one safe failure.
- [ ] Record Linux distribution, commands, output and lessons learned.

## Safety reminders
- `rm -rf`, `userdel -r`, recursive `chmod`/`chown`, `mkfs`, partitioning, `dd`, RAID/LVM changes and filesystem repair can cause data loss.
- Verify paths, device names, mount points and backups before changes.
- Never commit passwords, private keys, tokens, `/etc/shadow`, or unredacted production logs to GitHub.
- Prefer least privilege; do not use `chmod 777` as a troubleshooting shortcut.