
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
