
# 🐧 Linux Administration – 50 Commands Mock Interview Questions & Answers

![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![DevOps](https://img.shields.io/badge/DevOps-Interview-blue?style=for-the-badge)
![Questions](https://img.shields.io/badge/Questions-50-success?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Beginner--Advanced-orange?style=for-the-badge)

## 📌 Table of Contents

1. Linux Basic Commands
2. Files & Directories
3. File Management
4. File Permissions
5. Process Management
6. Disk Management
7. Users & Groups
8. Networking
9. Log Management
10. Service Management
11. Search & Text Processing
12. Archive & Compression
13. SSH Management
14. Scheduling
15. Linux Troubleshooting

---

# 🟢 Section 1: Linux Basic Commands

### Q1. How do you check your current working directory?

**Answer:**
```bash
pwd
```
**Explanation:** Displays the absolute path of the current directory.

### Q2. How do you create multiple nested directories in one command?

**Answer:**
```bash
mkdir -p /project/devops/terraform/modules
```
**Explanation:** `-p` automatically creates all missing parent directories.

### Q3. How do you display the last 20 lines of a log file?

**Answer:**
```bash
tail -n 20 /var/log/application.log
```
**Explanation:** Displays the last 20 lines of the specified file.

### Q4. How do you add execute permission to the owner of a script without changing existing permissions?

**Answer:**
```bash
chmod u+x deploy.sh
```
**Explanation:** Adds execute permission to the file owner.

---

# 🟢 Section 2: Process Management

### Q5. How do you monitor running processes with CPU and memory usage in real time?

**Answer:**
```bash
top
```
**Explanation:** Displays live process information, CPU usage and memory usage.

### Q6. How do you display all running processes?

**Answer:**
```bash
ps aux
```
**Explanation:** Displays a snapshot of processes running on the system.

### Q7. How do you find a process using its name?

**Answer:**
```bash
pgrep -a nginx
```
**Explanation:** Displays the PID and command line of matching processes.

### Q8. How do you terminate a process using its PID?

**Answer:**
```bash
kill PID
```
**Explanation:** Sends SIGTERM to request graceful process termination.

Force termination if necessary:
```bash
kill -9 PID
```
**Explanation:** Sends SIGKILL. Use only when graceful termination fails.

---

# 🟢 Section 3: Disk Management

### Q9. How do you check disk space usage of all mounted filesystems in human-readable format?

**Answer:**
```bash
df -h
```
**Explanation:** Displays total, used and available filesystem space.

### Q10. How do you check the size of a particular directory?

**Answer:**
```bash
du -sh /var/log
```
**Explanation:** Displays the total size of the directory in human-readable format.

### Q11. How do you check available disk partitions and block devices?

**Answer:**
```bash
lsblk
```
**Explanation:** Displays disks, partitions and their relationships.

### Q12. How do you check filesystem UUIDs and types?

**Answer:**
```bash
blkid
```
**Explanation:** Displays block device UUIDs, filesystem types and labels.

### Q13. How do you check inode usage?

**Answer:**
```bash
df -i
```
**Explanation:** Displays inode utilization for mounted filesystems.

---

# 🟢 Section 4: Users & Groups Management

### Q14. How do you create a user with a home directory and Bash shell?

**Answer:**
```bash
useradd -m -s /bin/bash developer1
```
**Explanation:** Creates a user, home directory and specifies the login shell.

### Q15. How do you set a password for a user?

**Answer:**
```bash
passwd developer1
```
**Explanation:** Sets or changes the user's password.

### Q16. How do you check user ID and group information?

**Answer:**
```bash
id developer1
```
**Explanation:** Displays UID, primary GID and supplementary groups.

### Q17. How do you create a new Linux group?

**Answer:**
```bash
groupadd devops
```
**Explanation:** Creates a new group named devops.

### Q18. How do you add an existing user to a supplementary group?

**Answer:**
```bash
usermod -aG devops developer1
```
**Explanation:** Adds developer1 to the devops group.

**Important:** `-aG` appends the group without removing existing supplementary groups.

---

# 🟢 Section 5: File Permissions & Ownership

### Q19. How do you change file ownership?

**Answer:**
```bash
chown developer1 application.log
```
**Explanation:** Changes the owner of the file.

### Q20. How do you change both owner and group?

**Answer:**
```bash
chown developer1:devops application.log
```
**Explanation:** Changes file owner and group together.

### Q21. How do you assign read, write and execute permissions to the owner, and read and execute permissions to group and others?

**Answer:**
```bash
chmod 755 deploy.sh
```
**Explanation:**

- Owner: 7 = rwx
- Group: 5 = r-x
- Others: 5 = r-x

### Q22. How do you check file permissions?

**Answer:**
```bash
ls -l
```
**Explanation:** Displays permissions, ownership, file size and modification time.

---

# 🟢 Section 6: Networking

### Q23. How do you check the IP addresses of a Linux server?

**Answer:**
```bash
ip addr
```
**Explanation:** Displays network interfaces and assigned IP addresses.

### Q24. How do you check network interfaces?

**Answer:**
```bash
ip link
```
**Explanation:** Displays available network interfaces and their states.

### Q25. How do you check whether a remote server is reachable?

**Answer:**
```bash
ping -c 4 8.8.8.8
```
**Explanation:** Sends four ICMP echo requests to test connectivity.

### Q26. How do you check listening TCP and UDP ports?

**Answer:**
```bash
ss -tulnp
```
**Explanation:**
- t = TCP
- u = UDP
- l = Listening
- n = Numeric addresses and ports
- p = Process information

### Q27. How do you check DNS resolution?

**Answer:**
```bash
nslookup google.com
```
**Alternative:**
```bash
dig google.com
```
**Explanation:** Checks DNS records and name resolution.

### Q28. How do you test whether a remote port is accessible?

**Answer:**
```bash
nc -zv 192.168.1.10 443
```
**Explanation:** Tests TCP connectivity to port 443.

---

# 🟡 Section 7: Log Management

### Q29. How do you display the last 50 lines of a log file?

**Answer:**
```bash
tail -n 50 /var/log/application.log
```
**Explanation:** Displays the last 50 lines.

### Q30. How do you monitor logs continuously in real time?

**Answer:**
```bash
tail -f /var/log/application.log
```
**Explanation:** Continuously displays newly appended log entries.

### Q31. How do you search for ERROR inside a log file?

**Answer:**
```bash
grep "ERROR" /var/log/application.log
```
**Explanation:** Displays only matching lines.

### Q32. How do you display matching lines with line numbers?

**Answer:**
```bash
grep -n "ERROR" /var/log/application.log
```
**Explanation:** Displays matching lines with their line numbers.

### Q33. How do you check system logs using journalctl?

**Answer:**
```bash
journalctl -xe
```
**Explanation:** Displays journal entries with additional explanatory context.

### Q34. How do you check logs for a specific systemd service?

**Answer:**
```bash
journalctl -u nginx
```
**Explanation:** Displays logs belonging to the Nginx service.

---

# 🟡 Section 8: Service Management

### Q35. How do you check the status of the Nginx service?

**Answer:**
```bash
systemctl status nginx
```
**Explanation:** Displays whether the service is active, inactive or failed.

### Q36. How do you start a service?

**Answer:**
```bash
systemctl start nginx
```
**Explanation:** Starts the Nginx service.

### Q37. How do you stop a service?

**Answer:**
```bash
systemctl stop nginx
```
**Explanation:** Stops the Nginx service.

### Q38. How do you restart a service?

**Answer:**
```bash
systemctl restart nginx
```
**Explanation:** Stops and starts the service again.

### Q39. How do you enable a service at system boot?

**Answer:**
```bash
systemctl enable nginx
```
**Explanation:** Configures Nginx to start automatically at boot.

---

# 🟡 Section 9: Search & Text Processing

### Q40. How do you find a file by name?

**Answer:**
```bash
find / -name "application.log" 2>/dev/null
```
**Explanation:** Searches the filesystem for the specified filename and suppresses permission errors.

### Q41. How do you count the number of lines in a file?

**Answer:**
```bash
wc -l application.log
```
**Explanation:** Counts the number of newline characters (normally the number of lines).

### Q42. How do you display the first 10 lines of a file?

**Answer:**
```bash
head -n 10 application.log
```
**Explanation:** Displays the first 10 lines.

### Q43. How do you extract the first column from a colon-separated file?

**Answer:**
```bash
cut -d: -f1 /etc/passwd
```
**Explanation:**
- `-d:` specifies colon as the delimiter.
- `-f1` extracts the first field.

---

# 🟠 Section 10: Archive & Compression

### Q44. How do you create a compressed tar archive?

**Answer:**
```bash
tar -czvf backup.tar.gz /project
```
**Explanation:**
- c = Create archive
- z = gzip compression
- v = Verbose
- f = Archive filename

### Q45. How do you extract a tar.gz archive?

**Answer:**
```bash
tar -xzvf backup.tar.gz
```
**Explanation:** Extracts files from a gzip-compressed tar archive.

---

# 🔴 Section 11: SSH & Scheduling

### Q46. How do you connect to a remote Linux server using SSH?

**Answer:**
```bash
ssh username@192.168.1.10
```
**Explanation:** Establishes an SSH connection to the remote server.

### Q47. How do you copy a file to a remote server using SCP?

**Answer:**
```bash
scp application.log username@192.168.1.10:/tmp/
```
**Explanation:** Securely copies the local file to the remote server.

### Q48. How do you list the current user's cron jobs?

**Answer:**
```bash
crontab -l
```
**Explanation:** Displays scheduled cron jobs for the current user.

### Q49. How do you edit the current user's cron jobs?

**Answer:**
```bash
crontab -e
```
**Explanation:** Opens the current user's crontab for editing.

### Q50. How do you schedule a script to run every day at 2 AM?

**Answer:**
```bash
0 2 * * * /bin/bash /opt/scripts/backup.sh
```
**Explanation:**

- 0 = Minute
- 2 = Hour
- * = Every day of month
- * = Every month
- * = Every day of week

**Note:** Add this entry using `crontab -e`.

---

# 🎯 Important Linux Commands Memory Tricks

| Requirement | Command | Memory Trick |
|---|---|---|
| Current directory | `pwd` | Print Working Directory |
| Create directory | `mkdir` | Make Directory |
| List files | `ls` | List |
| Create file | `touch` | Create file |
| Copy file | `cp` | Copy |
| Move file | `mv` | Move |
| Remove file | `rm` | Remove |
| View file | `cat` | Concatenate |
| Last lines | `tail` | Tail = End |
| First lines | `head` | Head = Beginning |
| Search text | `grep` | Search |
| Find files | `find` | Find |
| Disk space | `df` | Disk Free |
| Directory size | `du` | Disk Usage |
| Processes | `ps` | Process Status |
| Network IP | `ip addr` | IP Address |
| Permissions | `chmod` | Change Mode |
| Ownership | `chown` | Change Owner |
| Service | `systemctl` | System Control |
| Logs | `journalctl` | Journal Logs |

---

# 🚀 Senior DevOps Engineer Practice Tips

1. Practice every command in an Ubuntu Linux terminal.
2. Understand what each option does.
3. Practice with real files and directories.
4. Never execute destructive commands on production without verification.
5. Learn to combine commands using pipes and redirection.
6. Practice troubleshooting scenarios instead of memorizing commands.

## Practice Checklist

- [ ] Linux Basics
- [ ] Files & Directories
- [ ] File Management
- [ ] Permissions
- [ ] Process Management
- [ ] Disk Management
- [ ] Users & Groups
- [ ] Networking
- [ ] Logs
- [ ] Systemd
- [ ] Search & Text Processing
- [ ] Archive & Compression
- [ ] SSH
- [ ] Cron Jobs

**Goal: Become confident executing Linux commands in real-time production troubleshooting scenarios.**



# 🐧 Linux Administration – 100 Important Interview Questions & Answers
## Questions 51–150 | DevOps Engineer | 5 Years Experience

![Linux](https://img.shields.io/badge/Linux-Advanced-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![DevOps](https://img.shields.io/badge/DevOps-Production-blue?style=for-the-badge)
![Questions](https://img.shields.io/badge/Questions-100-success?style=for-the-badge)

---

# 1. Process Management & Troubleshooting

### Q51. How do you find the PID of a running application?

```bash
pgrep -a nginx
```
**Explanation:** Displays matching process IDs and command lines.

### Q52. How do you find which process is consuming the most CPU?

```bash
ps aux --sort=-%cpu | head -10
```
**Explanation:** Displays the top 10 CPU-consuming processes.

### Q53. How do you find which process is consuming the most memory?

```bash
ps aux --sort=-%mem | head -10
```
**Explanation:** Sorts processes by memory utilization.

### Q54. How do you kill a process using its name?

```bash
pkill nginx
```
**Explanation:** Sends SIGTERM to matching processes.

### Q55. How do you check how long a server has been running?

```bash
uptime
```
**Explanation:** Displays uptime, logged-in users and load averages.

### Q56. How do you check system load average?

```bash
uptime
```
**Explanation:** Displays 1-minute, 5-minute and 15-minute load averages.

### Q57. How do you check all processes belonging to a particular user?

```bash
ps -u developer1
```
**Explanation:** Displays processes owned by developer1.

### Q58. How do you run a command in the background?

```bash
./backup.sh &
```
**Explanation:** Runs the script in the background.

### Q59. How do you check background jobs in the current shell?

```bash
jobs -l
```
**Explanation:** Lists background and stopped jobs started from the current shell.

### Q60. How do you change the priority of a running process?

```bash
renice 10 -p 1234
```
**Explanation:** Changes the scheduling priority of PID 1234. Higher nice values mean lower scheduling priority.

---

# 2. Memory & System Performance

### Q61. How do you check RAM and swap memory usage?

```bash
free -h
```
**Explanation:** Displays total, used and available memory and swap.

### Q62. How do you check detailed memory information?

```bash
cat /proc/meminfo
```
**Explanation:** Displays detailed kernel memory statistics.

### Q63. How do you check CPU information?

```bash
lscpu
```
**Explanation:** Displays CPU architecture, cores, threads and other information.

### Q64. How do you check the number of CPU cores?

```bash
nproc
```
**Explanation:** Displays the number of processing units available to the current process.

### Q65. How do you monitor disk I/O performance?

```bash
iostat -xz 1
```
**Explanation:** Displays extended disk I/O statistics every second. Requires the sysstat package.

### Q66. How do you check system resource usage interactively?

```bash
htop
```
**Explanation:** Provides an interactive process and resource monitoring interface. Install htop if unavailable.

### Q67. How do you check system boot time?

```bash
uptime -s
```
**Explanation:** Displays the system boot time.

### Q68. How do you check kernel messages related to hardware or drivers?

```bash
dmesg -T
```
**Explanation:** Displays kernel ring buffer messages with readable timestamps.

### Q69. How do you check whether the system has OOM killer events?

```bash
journalctl -k | grep -i "out of memory"
```
**Explanation:** Searches kernel journal messages for out-of-memory events.

### Q70. How do you check disk I/O and CPU statistics over time?

```bash
vmstat 1
```
**Explanation:** Displays memory, CPU, processes and I/O statistics every second.

---

# 3. Advanced Disk & Storage Management

### Q71. How do you identify large directories consuming disk space?

```bash
du -ah /var | sort -rh | head -20
```
**Explanation:** Finds the largest files and directories under /var.

### Q72. How do you find files larger than 1 GB?

```bash
find / -type f -size +1G 2>/dev/null
```
**Explanation:** Searches for files larger than 1 GB.

### Q73. How do you find files modified within the last 24 hours?

```bash
find /var/log -type f -mtime -1
```
**Explanation:** Finds files modified within approximately the last 24 hours.

### Q74. How do you check mounted filesystems?

```bash
findmnt
```
**Explanation:** Displays mounted filesystems and their mount relationships.

### Q75. How do you mount a filesystem manually?

```bash
mount /dev/sdb1 /mnt/data
```
**Explanation:** Mounts the partition at /mnt/data. The directory must exist and the filesystem must be supported.

### Q76. How do you unmount a filesystem?

```bash
umount /mnt/data
```
**Explanation:** Unmounts the filesystem.

### Q77. How do you check LVM physical volumes?

```bash
pvs
```
**Explanation:** Displays available LVM physical volumes.

### Q78. How do you check LVM volume groups?

```bash
vgs
```
**Explanation:** Displays volume groups and available space.

### Q79. How do you check LVM logical volumes?

```bash
lvs
```
**Explanation:** Displays logical volumes and their sizes.

### Q80. How do you check whether a disk has filesystem errors?

```bash
dmesg -T | grep -iE "I/O error|filesystem error|ext4-fs error"
```
**Explanation:** Searches kernel messages for common storage and filesystem errors.

**Note:** Filesystem repair tools such as fsck generally require the filesystem to be unmounted. Follow the correct recovery procedure.

---

# 4. Advanced Users & Groups Management

### Q81. How do you lock a Linux user account?

```bash
usermod -L developer1
```
**Explanation:** Locks the user's password authentication.

### Q82. How do you unlock a Linux user account?

```bash
usermod -U developer1
```
**Explanation:** Unlocks the user's password authentication.

### Q83. How do you check password expiration information?

```bash
chage -l developer1
```
**Explanation:** Displays password aging and expiration information.

### Q84. How do you set password expiration to 90 days?

```bash
chage -M 90 developer1
```
**Explanation:** Sets the maximum password age to 90 days.

### Q85. How do you check failed login attempts?

```bash
lastb
```
**Explanation:** Displays failed login attempts from the btmp database. Requires suitable permissions and logging configuration.

### Q86. How do you check the last login of users?

```bash
lastlog
```
**Explanation:** Displays the most recent login information for users.

### Q87. How do you check currently logged-in users?

```bash
who
```
**Explanation:** Displays users currently logged into the system.

### Q88. How do you check all groups on a Linux server?

```bash
getent group
```
**Explanation:** Displays group information from configured NSS sources.

### Q89. How do you remove a user from a supplementary group?

```bash
gpasswd -d developer1 devops
```
**Explanation:** Removes developer1 from the devops group.

### Q90. How do you delete a user and their home directory?

```bash
userdel -r developer1
```
**Explanation:** Deletes the user account and its home directory and mail spool. Verify ownership and backups first.

---

# 5. Advanced File Permissions & ACL

### Q91. How do you give a user read and write access using ACL?

```bash
setfacl -m u:developer1:rw file.txt
```
**Explanation:** Adds read and write permissions for developer1.

### Q92. How do you check ACL permissions?

```bash
getfacl file.txt
```
**Explanation:** Displays access control list entries.

### Q93. How do you remove ACL permissions for a user?

```bash
setfacl -x u:developer1 file.txt
```
**Explanation:** Removes the specified user's ACL entry.

### Q94. How do you set default ACL permissions for a directory?

```bash
setfacl -m d:u:developer1:rwx /project
```
**Explanation:** Sets a default ACL entry for new items created under the directory.

### Q95. How do you set the SGID permission on a shared directory?

```bash
chmod 2775 /shared
```
**Explanation:** New files and directories normally inherit the parent directory's group.

### Q96. How do you set the sticky bit on a shared directory?

```bash
chmod 1777 /shared
```
**Explanation:** Users generally cannot delete or rename other users' files in that directory unless they own the file or have appropriate privileges.

### Q97. How do you check special file permissions?

```bash
ls -l
```
**Explanation:** Displays SUID, SGID and sticky-bit indicators in the permission string.

### Q98. How do you recursively change directory ownership?

```bash
chown -R developer1:devops /project
```
**Explanation:** Changes ownership recursively. Verify the target path before executing.

### Q99. How do you find files with SUID permission?

```bash
find / -type f -perm -4000 2>/dev/null
```
**Explanation:** Finds files with the SUID permission bit set.

### Q100. How do you find files with SGID permission?

```bash
find / -type f -perm -2000 2>/dev/null
```
**Explanation:** Finds files with the SGID permission bit set.

---

# 6. Networking & DNS Troubleshooting

### Q101. How do you check the routing table?

```bash
ip route
```
**Explanation:** Displays configured network routes.

### Q102. How do you check DNS server configuration?

```bash
cat /etc/resolv.conf
```
**Explanation:** Displays resolver configuration. Some systems manage this file dynamically.

### Q103. How do you trace the network path to a remote server?

```bash
traceroute google.com
```
**Explanation:** Displays the network hops toward the destination. Install traceroute if necessary.

### Q104. How do you check connectivity to a specific TCP port?

```bash
nc -zv google.com 443
```
**Explanation:** Tests TCP connectivity to port 443.

### Q105. How do you check HTTP response headers?

```bash
curl -I https://example.com
```
**Explanation:** Displays HTTP response headers.

### Q106. How do you check whether an API endpoint is responding?

```bash
curl -i https://example.com/api/health
```
**Explanation:** Displays response headers and body.

### Q107. How do you check the HTTP response status code only?

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://example.com
```
**Explanation:** Displays the HTTP status code.

### Q108. How do you check which process is listening on port 8080?

```bash
sudo ss -ltnp 'sport = :8080'
```
**Explanation:** Displays the TCP listener and associated process information when permissions allow.

### Q109. How do you check network statistics?

```bash
ip -s link
```
**Explanation:** Displays interface packet and error statistics.

### Q110. How do you check the hostname of a Linux server?

```bash
hostnamectl
```
**Explanation:** Displays hostname and system identification information.

---

# 7. Systemd & Service Troubleshooting

### Q111. How do you list all active services?

```bash
systemctl list-units --type=service --state=running
```
**Explanation:** Lists currently running service units.

### Q112. How do you list failed services?

```bash
systemctl --failed
```
**Explanation:** Displays failed systemd units.

### Q113. How do you restart a failed service?

```bash
systemctl restart nginx
```
**Explanation:** Attempts to restart Nginx.

### Q114. How do you reload systemd configuration after editing a unit file?

```bash
systemctl daemon-reload
```
**Explanation:** Reloads systemd unit definitions.

### Q115. How do you check whether a service is enabled at boot?

```bash
systemctl is-enabled nginx
```
**Explanation:** Checks the service's enablement state.

### Q116. How do you check service logs from the last 30 minutes?

```bash
journalctl -u nginx --since "30 minutes ago"
```
**Explanation:** Displays recent Nginx service logs.

### Q117. How do you follow service logs continuously?

```bash
journalctl -u nginx -f
```
**Explanation:** Continuously follows new service log entries.

### Q118. How do you check the system boot journal?

```bash
journalctl -b
```
**Explanation:** Displays logs from the current boot.

### Q119. How do you check the previous boot logs?

```bash
journalctl -b -1
```
**Explanation:** Displays logs from the previous boot, if retained.

### Q120. How do you prevent a service from being started manually or automatically?

```bash
systemctl mask nginx
```
**Explanation:** Masks the service by linking its unit to /dev/null. Use carefully.

---

# 8. Log Management & Troubleshooting

### Q121. How do you search for multiple error keywords in a log?

```bash
grep -Ei "error|failed|critical" application.log
```
**Explanation:** Searches case-insensitively for any matching keyword.

### Q122. How do you display the last 100 lines containing ERROR?

```bash
grep "ERROR" application.log | tail -100
```
**Explanation:** Displays the latest 100 matching lines.

### Q123. How do you search for a keyword across multiple log files?

```bash
grep -rni "ERROR" /var/log/
```
**Explanation:** Recursively searches log files and displays line numbers.

### Q124. How do you count how many times ERROR appears?

```bash
grep -c "ERROR" application.log
```
**Explanation:** Counts matching lines, not necessarily individual occurrences.

### Q125. How do you display logs between two timestamps?

```bash
journalctl --since "2026-12-29 10:00:00" --until "2026-12-29 11:00:00"
```
**Explanation:** Filters journal entries by time.

### Q126. How do you check whether a log file is growing continuously?

```bash
watch -n 5 'ls -lh /var/log/application.log'
```
**Explanation:** Refreshes the file-size information every five seconds.

### Q127. How do you check the disk usage of the log directory?

```bash
du -sh /var/log
```
**Explanation:** Displays the total size of /var/log.

### Q128. How do you identify deleted files still consuming disk space?

```bash
sudo lsof +L1
```
**Explanation:** Finds open files with link count less than one. Their space may remain allocated until the process closes them.

### Q129. How do you check kernel errors?

```bash
journalctl -k -p err
```
**Explanation:** Displays kernel messages at error priority or higher.

### Q130. How do you check authentication logs on Ubuntu?

```bash
sudo tail -f /var/log/auth.log
```
**Explanation:** Follows authentication-related log entries. Availability depends on logging configuration.

---

# 9. Archive, Backup & File Transfer

### Q131. How do you create a backup of a directory?

```bash
tar -czvf project-backup.tar.gz /project
```
**Explanation:** Creates a gzip-compressed tar archive.

### Q132. How do you extract an archive into a specific directory?

```bash
tar -xzvf backup.tar.gz -C /backup
```
**Explanation:** Extracts the archive into /backup.

### Q133. How do you list the contents of a tar archive without extracting it?

```bash
tar -tzvf backup.tar.gz
```
**Explanation:** Displays archive contents.

### Q134. How do you synchronize files between two directories?

```bash
rsync -av /project/ /backup/project/
```
**Explanation:** Synchronizes directory contents while preserving common file attributes.

### Q135. How do you copy files to a remote Linux server using rsync?

```bash
rsync -avz /project/ user@192.168.1.10:/backup/project/
```
**Explanation:** Transfers files over SSH with compression.

### Q136. How do you copy files from a remote server?

```bash
scp user@192.168.1.10:/backup/file.tar.gz /tmp/
```
**Explanation:** Copies a remote file to the local system.

### Q137. How do you create a compressed ZIP archive?

```bash
zip -r backup.zip /project
```
**Explanation:** Recursively compresses the project directory.

### Q138. How do you extract a ZIP archive?

```bash
unzip backup.zip -d /backup
```
**Explanation:** Extracts the archive into /backup.

---

# 10. Cron & Automation

### Q139. How do you schedule a script to run every five minutes?

```bash
*/5 * * * * /bin/bash /opt/scripts/backup.sh
```
**Explanation:** Executes the script every five minutes.

### Q140. How do you schedule a script to run every Sunday at midnight?

```bash
0 0 * * 0 /bin/bash /opt/scripts/backup.sh
```
**Explanation:** Executes the script every Sunday at midnight.

### Q141. How do you check system-wide cron jobs?

```bash
ls -l /etc/cron.d/
```
**Explanation:** Lists cron configuration files in /etc/cron.d/.

### Q142. How do you check whether the cron service is running?

```bash
systemctl status cron
```
**Explanation:** Checks the cron daemon on Ubuntu/Debian. On RHEL-based systems, the service is usually named crond.

### Q143. How do you redirect cron job output to a log file?

```bash
0 2 * * * /bin/bash /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
```
**Explanation:** Appends standard output and standard error to the backup log.

---

# 11. Shell Scripting & Production Scenarios

### Q144. How do you check whether a file exists in a shell script?

```bash
if [ -f /opt/app/config.yaml ]; then
    echo "File exists"
else
    echo "File does not exist"
fi
```
**Explanation:** Checks whether the path exists as a regular file.

### Q145. How do you check whether a directory exists?

```bash
if [ -d /opt/app ]; then
    echo "Directory exists"
fi
```
**Explanation:** Checks whether the path is a directory.

### Q146. How do you check the exit status of the last command?

```bash
echo $?
```
**Explanation:** Displays the exit status. Zero generally indicates success.

### Q147. How do you stop a shell script when a command fails?

```bash
set -e
```
**Explanation:** Exits the shell script when a simple command fails, subject to Bash's conditional and pipeline rules.

### Q148. How do you display environment variables?

```bash
printenv
```
**Explanation:** Displays exported environment variables.

### Q149. How do you check whether a command exists on the server?

```bash
command -v docker
```
**Explanation:** Checks whether the docker command is available in the current shell environment.

### Q150. How do you monitor a server's disk, memory and CPU usage quickly?

```bash
df -h
free -h
top
```
**Explanation:**
- df -h = Disk usage
- free -h = Memory usage
- top = CPU and process monitoring

---

# 🎯 Important Production Troubleshooting Command Combinations

| Production Issue | Commands |
|---|---|
| High CPU | `top`, `ps aux --sort=-%cpu` |
| High Memory | `free -h`, `ps aux --sort=-%mem` |
| Disk Full | `df -h`, `du -sh` |
| Inode Full | `df -i` |
| Service Down | `systemctl status` |
| Application Errors | `grep`, `tail -f` |
| Port Not Listening | `ss -tulnp` |
| API Not Responding | `curl -i` |
| DNS Failure | `dig`, `nslookup` |
| SSH Connection Failure | `systemctl status ssh` |
| Failed Login | `lastb`, authentication logs |
| Disk I/O Issues | `iostat`, `dmesg` |
| Deleted Files Using Space | `lsof +L1` |
| OOM Issues | `journalctl -k` |
| Failed System Services | `systemctl --failed` |

---

# 🧠 Linux Commands Memory Tricks

| Command | Remember As |
|---|---|
| `pgrep` | Process grep |
| `pkill` | Process kill |
| `renice` | Change priority |
| `free` | Free memory |
| `lscpu` | List CPU |
| `vmstat` | Virtual memory statistics |
| `iostat` | I/O statistics |
| `pvs` | Physical volumes |
| `vgs` | Volume groups |
| `lvs` | Logical volumes |
| `setfacl` | Set ACL |
| `getfacl` | Get ACL |
| `chage` | Change aging |
| `journalctl` | Journal control |
| `findmnt` | Find mounts |
| `rsync` | Remote synchronization |
| `lsof` | List open files |
| `curl` | Transfer data using URLs |
| `nc` | Netcat |
| `crontab` | Cron table |

---

# 🚀 Final Practice Checklist

- [ ] Process Management
- [ ] Memory & CPU Troubleshooting
- [ ] Disk & LVM Management
- [ ] Users & Groups
- [ ] ACL & Permissions
- [ ] Networking & DNS
- [ ] Systemd & Services
- [ ] Log Management
- [ ] Backup & Archiving
- [ ] Cron & Automation
- [ ] Shell Scripting
- [ ] Production Troubleshooting

**Total: 100 Questions (51–150)**

**Preparation Goal:** Become confident in Linux Administration, production troubleshooting and real-time DevOps interviews.

