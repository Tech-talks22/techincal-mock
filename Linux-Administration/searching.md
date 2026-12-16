# Linux File Searching – Complete Guide

## 1. Introduction to Linux Searching

Linux Searching is the process of finding files, directories, text, users, groups, processes, ports, logs, packages, and system information using Linux commands.

Searching is one of the most important skills for Linux System Administrators and DevOps Engineers.

In real-time environments, searching is useful when:
- Finding configuration files.
- Identifying large files consuming disk space.
- Searching application errors in logs.
- Finding processes running in the background.
- Identifying applications using specific ports.
- Finding users and groups.
- Troubleshooting application failures.
- Searching installed software packages.

### Why Do We Use Linux Searching?

1. To find files and directories quickly.
2. To identify application errors.
3. To troubleshoot production issues.
4. To identify resource-consuming files.
5. To locate running processes.
6. To investigate network and port issues.
7. To find user and group information.
8. To investigate system and application logs.

---

# 2. File Searching

File searching is used to locate files based on their names, extensions, size, ownership, permissions, and modification time.

### Important File Searching Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -type f` | Find all files |
| 2 | `find / -type f` | Search files from root |
| 3 | `find . -name "test.txt"` | Search exact filename |
| 4 | `find . -iname "TEST.txt"` | Case-insensitive filename search |
| 5 | `find . -name "*.txt"` | Find all TXT files |
| 6 | `find . -name "app*"` | Find files starting with app |
| 7 | `find . -name "*log"` | Find names ending with log |
| 8 | `find . -name "*config*"` | Find names containing config |
| 9 | `find . -type f -empty` | Find empty files |
| 10 | `find . -type f -size +100M` | Find files larger than 100 MiB |
| 11 | `find . -type f -perm 644` | Find files with exact 644 permissions |
| 12 | `find . -type f -user root` | Find files owned by root |
| 13 | `find . -type f -group developers` | Find files belonging to developers group |
| 14 | `find . -type f -name "*.log" -delete` | Delete matching log files |

### Practical Examples

**Example 1: Find a file by name**

```bash
find /home -name "test.txt"
```

**Example 2: Search without considering uppercase or lowercase**

```bash
find /home -iname "TEST.TXT"
```

**Example 3: Find all log files**

```bash
find /var/log -type f -name "*.log"
```

**Example 4: Find files larger than 500 MiB**

```bash
find / -type f -size +500M 2>/dev/null
```

**Example 5: Find empty files**

```bash
find . -type f -empty
```

**Example 6: Find files owned by root**

```bash
find /tmp -type f -user root
```

**Important:** Be careful with `-delete`. First run the same `find` command without `-delete` to verify which files will be removed.

---

# 3. Directory Searching

Directory searching is used to find directories based on their names, ownership, and other attributes.

### Important Directory Searching Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -type d` | Find all directories |
| 2 | `find . -type d -name "dev"` | Find directory by name |
| 3 | `find . -type d -iname "DEV"` | Case-insensitive directory search |
| 4 | `find . -type d -name "*log*"` | Find directories containing log |
| 5 | `find . -type d -empty` | Find empty directories |
| 6 | `find . -type d -user root` | Find root-owned directories |
| 7 | `find . -maxdepth 2 -type d` | Search directories up to depth 2 |
| 8 | `find /tmp -type d -group developers` | Find directories belonging to a group |
| 9 | `find . -type d -perm 755` | Find directories with exact 755 permissions |
| 10 | `find . -type d -newer reference.txt` | Find directories newer than a reference file |

### Practical Examples

**Find all directories**

```bash
find /home -type d
```

**Find a directory named backup**

```bash
find . -type d -name "backup"
```

**Find directories containing log in their names**

```bash
find /var -type d -name "*log*"
```

**Find empty directories**

```bash
find /home -type d -empty
```

**Find directories owned by root under /tmp**

```bash
find /tmp -type d -user root
```

**Important:** `-maxdepth 2` includes the starting directory at depth 0. It searches its immediate children at depth 1 and the next level at depth 2.

---

# 4. Content Searching

Content searching is used to search specific words, patterns, or text inside files.

The most commonly used command is `grep`.

### Important grep Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `grep "error" app.log` | Search a word |
| 2 | `grep -i "error" app.log` | Ignore uppercase/lowercase |
| 3 | `grep -n "error" app.log` | Display line numbers |
| 4 | `grep -v "error" app.log` | Exclude matching lines |
| 5 | `grep -c "error" app.log` | Count matching lines |
| 6 | `grep -w "failed" app.log` | Match whole word |
| 7 | `grep -r "error" /var/log/` | Recursive search |
| 8 | `grep -rn "error" /var/log/` | Recursive search with line numbers |
| 9 | `grep -l "error" *.log` | Display filenames containing matches |
| 10 | `grep -o "error" app.log` | Print only matching text |
| 11 | `grep -E "error\|failed" app.log` | Search multiple patterns using extended regex |
| 12 | `grep -A 3 "error" app.log` | Show 3 lines after match |
| 13 | `grep -B 3 "error" app.log` | Show 3 lines before match |
| 14 | `grep -C 3 "error" app.log` | Show 3 lines before and after match |

### Practical Examples

**Search for an error**

```bash
grep "error" app.log
```

**Search ignoring case**

```bash
grep -i "error" app.log
```

**Display line numbers**

```bash
grep -n "error" app.log
```

**Search recursively inside directories**

```bash
grep -rn "error" /var/log/
```

**Search multiple patterns**

```bash
grep -E "error|failed|timeout" app.log
```

**Display matching lines with context**

```bash
grep -C 3 "error" app.log
```

**Count matching lines**

```bash
grep -c "error" app.log
```

**Important:** `grep -c` counts matching lines, not the total number of occurrences of a word.

To count total occurrences of a pattern:

```bash
grep -o "error" app.log | wc -l
```

---

# 5. Search Files Using Different Commands

Linux provides different commands to locate files, directories, executables, and command information.

| No. | Command | Purpose |
|---|---|---|
| 1 | `find` | Search files and directories |
| 2 | `locate` | Search using an indexed database |
| 3 | `whereis` | Find binary, source, and manual locations |
| 4 | `which` | Find executable path through PATH |
| 5 | `type` | Identify command type |
| 6 | `command -v` | Identify how a command is resolved |
| 7 | `fd` | User-friendly alternative to find (if installed) |
| 8 | `tree` | Explore directory hierarchy |

### Examples

**find**

```bash
find /home -name "test.txt"
```

Searches the actual filesystem.

**locate**

```bash
locate test.txt
```

Searches an indexed database. Results may be outdated until the database is updated.

Update the database:

```bash
sudo updatedb
```

On Ubuntu, `plocate` is commonly used to provide the `locate` command.

**whereis**

```bash
whereis nginx
```

Displays available binary, source, and manual locations.

**which**

```bash
which python3
```

Displays the executable selected through PATH.

**type**

```bash
type cd
```

Identifies whether a command is a shell builtin, alias, function, or executable.

**command -v**

```bash
command -v nginx
```

Displays how the shell resolves the command.

**fd**

```bash
fd "*.log" /var/log
```

A convenient alternative to find, if installed. Its syntax and default behavior differ from find.

**tree**

```bash
tree /etc
```

Displays directory hierarchy in a tree format.

### find vs locate

| find | locate |
|---|---|
| Searches filesystem directly | Searches indexed database |
| Can search by name, type, size, permissions, ownership, and time | Primarily searches indexed paths |
| Can be slower for large searches | Usually faster |
| Reflects current filesystem state | Database may be outdated |
| Does not require an index | Requires an index |

---

# 6. Search by Date and Time

Linux `find` can search files based on modification time, access time, and metadata change time.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -mtime -1` | Modified less than 24 hours ago |
| 2 | `find . -mtime +7` | Modified more than 7 complete 24-hour periods ago |
| 3 | `find . -mmin -30` | Modified within the last 30 minutes |
| 4 | `find . -atime -1` | Accessed within the last 24 hours |
| 5 | `find . -ctime -1` | Metadata changed within the last 24 hours |
| 6 | `find . -newer reference.txt` | Newer than reference file |
| 7 | `find . -type f -daystart -mtime 0` | Modified since today's midnight |

### Practical Examples

**Find files modified within the last 24 hours**

```bash
find /var/log -type f -mtime -1
```

**Find files modified within 30 minutes**

```bash
find . -type f -mmin -30
```

**Find files modified more than 7 days ago**

```bash
find . -type f -mtime +7
```

**Find files accessed within the last 24 hours**

```bash
find . -type f -atime -1
```

**Find files modified today**

```bash
find . -type f -daystart -mtime 0
```

### Difference Between mtime, atime, and ctime

| Option | Meaning |
|---|---|
| `-mtime` | File content modification time |
| `-atime` | Last access time |
| `-ctime` | Last metadata/status change time |

**Important:** `ctime` does not mean file creation time. Linux does not provide a universally available creation-time search through standard `find` timestamps.

---

# 7. Search by File Size

File-size searching is useful when a Linux server runs out of disk space.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -size +10M` | Find entries larger than 10 MiB |
| 2 | `find . -size -1M` | Find entries smaller than 1 MiB |
| 3 | `find . -size 100k` | Find entries whose size rounds to 100 KiB units |
| 4 | `find . -type f -size +500M` | Find files larger than 500 MiB |
| 5 | `du -ah . \| sort -rh \| head -10` | Find 10 largest files/directories |
| 6 | `du -ah /var/log` | Display sizes of files and directories |
| 7 | `du -sh /var/log` | Display total directory size |

### Practical Examples

**Find files larger than 100 MiB**

```bash
find / -type f -size +100M 2>/dev/null
```

**Find files smaller than 1 MiB**

```bash
find . -type f -size -1M
```

**Find the 10 largest entries**

```bash
du -ah /var/log | sort -rh | head -10
```

**Find the 10 largest files only**

```bash
find /var/log -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -10
```

**Important:** `find -size` checks an individual entry's size. `du` calculates disk usage. A directory's own inode size is not the total size of everything stored inside it.

---

# 8. User and Group Searching

Linux provides commands to search user and group information.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `grep "root" /etc/passwd` | Search user database text |
| 2 | `grep "root" /etc/group` | Search group database text |
| 3 | `getent passwd username` | Find user account details |
| 4 | `getent group groupname` | Find group details |
| 5 | `id username` | Display user and group IDs |
| 6 | `who` | Display logged-in users |
| 7 | `w` | Display logged-in users and activity |
| 8 | `last` | Display login history |

### Practical Examples

**Find a user**

```bash
getent passwd ravi
```

**Find a group**

```bash
getent group developers
```

**Display user IDs and group IDs**

```bash
id ravi
```

**Find logged-in users**

```bash
who
```

**Display user activity**

```bash
w
```

**Check login history**

```bash
last
```

**Important:** `getent` is generally preferred when you want to query the system's configured account databases, including directory-backed accounts where supported.

---

# 9. Process Searching

Process searching is used to find running applications and services.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `ps aux` | List running processes |
| 2 | `ps aux \| grep nginx` | Search nginx process |
| 3 | `pgrep nginx` | Find process IDs by name |
| 4 | `pgrep -a nginx` | Display PID and command |
| 5 | `pidof nginx` | Find process IDs by program name |
| 6 | `top` | Monitor processes |
| 7 | `htop` | Interactive process monitoring |
| 8 | `pstree` | Display process hierarchy |

### Practical Examples

**List all processes**

```bash
ps aux
```

**Search nginx**

```bash
ps aux | grep nginx
```

**Find nginx PID**

```bash
pgrep nginx
```

**Display PID and complete command**

```bash
pgrep -a nginx
```

**Find process ID using pidof**

```bash
pidof nginx
```

**Display process hierarchy**

```bash
pstree
```

**Important:** `pgrep` is generally cleaner than `ps aux | grep process_name`, because the grep command itself can appear in the results.

---

# 10. Network and Port Searching

Network searching is used to identify IP addresses, listening ports, active connections, and processes using ports.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `ss -tulnp` | Find listening TCP/UDP sockets |
| 2 | `ss -tulnp \| grep 8080` | Search port 8080 |
| 3 | `sudo lsof -i :8080` | Find processes using port 8080 |
| 4 | `netstat -tulnp` | Display listening ports (if installed) |
| 5 | `ip addr` | View IP addresses |
| 6 | `ip route` | View routing table |
| 7 | `getent hosts google.com` | Resolve hostname |
| 8 | `nslookup google.com` | DNS lookup |
| 9 | `dig google.com` | Detailed DNS query |

### Practical Examples

**Check all listening ports**

```bash
sudo ss -tulnp
```

**Check port 8080**

```bash
sudo ss -tulnp | grep ':8080'
```

**Identify the process using port 8080**

```bash
sudo lsof -i :8080
```

**Check IP addresses**

```bash
ip addr
```

**Check routing table**

```bash
ip route
```

**Check DNS resolution**

```bash
dig google.com
```

### Important Option Explanation

| Option | Meaning |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and port numbers |
| `-p` | Process information |

**Important:** Use `sudo` when process details are hidden due to permissions. `ss -tulnp` focuses on listening sockets; use `ss -tunap` when you also want non-listening TCP/UDP sockets.

---

# 11. Log Searching – DevOps Real-Time

Log searching is one of the most important troubleshooting skills for DevOps Engineers.

Logs help identify application errors, failed requests, service failures, timeouts, and production issues.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `grep -i error app.log` | Find errors |
| 2 | `grep -i warning app.log` | Find warnings |
| 3 | `grep -i failed app.log` | Find failures |
| 4 | `grep -i timeout app.log` | Find timeout errors |
| 5 | `grep -n "500" access.log` | Find HTTP 500 entries |
| 6 | `grep -n "404" access.log` | Find HTTP 404 entries |
| 7 | `tail -f app.log` | Monitor live logs |
| 8 | `journalctl -p err` | Find system errors |
| 9 | `journalctl -u nginx` | Search Nginx service logs |
| 10 | `journalctl --since today` | Search today's system logs |
| 11 | `journalctl -u nginx -p err` | Search Nginx error-priority logs |
| 12 | `journalctl -u nginx --since "1 hour ago"` | Search recent Nginx logs |

### Practical Examples

**Search errors**

```bash
grep -i "error" app.log
```

**Search warnings**

```bash
grep -i "warning" app.log
```

**Search HTTP 500 responses**

```bash
grep -n " 500 " access.log
```

**Search timeout errors recursively**

```bash
grep -rin "timeout" /var/log 2>/dev/null
```

**Monitor logs in real time**

```bash
tail -f app.log
```

**Monitor logs with rotation handling**

```bash
tail -F app.log
```

**Search Nginx service logs**

```bash
journalctl -u nginx
```

**Find today's Nginx errors**

```bash
journalctl -u nginx --since today -p err
```

**Important:** HTTP status codes should be searched according to the actual access-log format. A pattern such as `" 500 "` can reduce accidental matches against unrelated numbers.

---

# 12. Package and Software Searching

Package searching is used to find installed software and available packages.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `apt list --installed` | List installed packages |
| 2 | `apt search nginx` | Search available packages |
| 3 | `dpkg -l` | List installed Debian packages |
| 4 | `dpkg -l \| grep nginx` | Search installed Nginx package |
| 5 | `rpm -qa` | List installed RPM packages |
| 6 | `rpm -qa \| grep nginx` | Search installed RPM package |
| 7 | `apt show nginx` | Display package information |
| 8 | `dpkg -S /usr/sbin/nginx` | Find which Debian package owns a file |
| 9 | `rpm -qf /usr/sbin/nginx` | Find which RPM package owns a file |

### Practical Examples

**Search an installed package in Ubuntu/Debian**

```bash
dpkg -l | grep nginx
```

**Search available packages**

```bash
apt search nginx
```

**Check package information**

```bash
apt show nginx
```

**Search installed RPM packages**

```bash
rpm -qa | grep nginx
```

**Find which package owns a file**

```bash
dpkg -S /usr/sbin/nginx
```

On RPM-based systems:

```bash
rpm -qf /usr/sbin/nginx
```

**Note:** Ubuntu and Debian commonly use APT/dpkg. RHEL-based distributions commonly use RPM and DNF.

---

# 13. Additional Text Searching and Processing Commands

These commands are useful when searching and processing large files or application logs.

| Command | Purpose |
|---|---|
| `awk` | Search and process structured text |
| `sed` | Search and manipulate text |
| `cut` | Extract selected fields or columns |
| `sort` | Sort search results |
| `uniq` | Remove adjacent duplicate lines |
| `wc` | Count lines, words, and bytes |
| `xargs` | Pass search results as command arguments |
| `tr` | Translate or delete characters |

### Examples

**Search a pattern using awk**

```bash
awk '/error/ {print}' app.log
```

**Extract the first field**

```bash
awk '{print $1}' access.log
```

**Search using sed**

```bash
sed -n '/error/p' app.log
```

**Count lines containing error**

```bash
grep -i "error" app.log | wc -l
```

**Sort results**

```bash
grep -i "error" app.log | sort
```

**Remove adjacent duplicate lines**

```bash
sort app.log | uniq
```

**Important:** `uniq` only removes adjacent duplicate lines. Use `sort file | uniq` to remove duplicates across the whole file.

---

# 14. Linux Searching – Quick Revision

| Category | Important Commands |
|---|---|
| File and Directory Search | `find`, `locate`, `fd` |
| Content Search | `grep`, `awk`, `sed` |
| Command Search | `which`, `whereis`, `type`, `command -v` |
| System Account Search | `getent`, `id`, `who`, `last` |
| Process Search | `ps`, `pgrep`, `pidof`, `top` |
| Network Search | `ss`, `lsof`, `netstat`, `ip` |
| DNS Search | `dig`, `nslookup`, `getent hosts` |
| Log Search | `grep`, `journalctl`, `tail` |
| Package Search | `apt`, `dpkg`, `rpm` |
| Text Processing | `awk`, `sed`, `cut`, `sort`, `uniq` |

### Five Major Categories to Remember

1. File and Directory Search – `find`, `locate`
2. Content Search – `grep`, `awk`, `sed`
3. System and Process Search – `ps`, `pgrep`, `top`
4. Network Search – `ss`, `lsof`, `netstat`
5. Log Search – `grep`, `journalctl`, `tail`

---

# 15. Linux Search Practice Challenge – 15 Tasks

Try these tasks without looking at the answers.

## File Searching

- [ ] 1. Find all `.log` files inside `/var/log`.
- [ ] 2. Find all directories named `backup` inside the current directory.
- [ ] 3. Find files larger than 100 MiB.
- [ ] 4. Find all empty files in the current directory.
- [ ] 5. Find files modified within the last 24 hours.

## Content Searching

- [ ] 6. Search the word `error` inside `app.log`.
- [ ] 7. Search `ERROR` without considering uppercase/lowercase.
- [ ] 8. Find all lines containing HTTP 500 in `access.log`.
- [ ] 9. Search all occurrences of `timeout` recursively inside `/var/log`.

## User and Process Searching

- [ ] 10. Search for username `ravi` in `/etc/passwd`.
- [ ] 11. Find all directories owned by root under `/tmp`.
- [ ] 12. Search for the Nginx process and display its PID.

## Network and Log Searching

- [ ] 13. Find which process is using port 8080.
- [ ] 14. Find the 10 largest files under a directory.
- [ ] 15. Search today's errors in Nginx systemd logs.

---

# 16. Practice Challenge – Answers

<details>
<summary>Click to view answers</summary>

**1. Find all log files**

```bash
find /var/log -type f -name "*.log"
```

**2. Find directories named backup**

```bash
find . -type d -name "backup"
```

**3. Find files larger than 100 MiB**

```bash
find . -type f -size +100M
```

**4. Find empty files**

```bash
find . -type f -empty
```

**5. Find files modified within the last 24 hours**

```bash
find . -type f -mmin -1440
```

**6. Search error inside app.log**

```bash
grep "error" app.log
```

**7. Search ERROR ignoring case**

```bash
grep -i "ERROR" app.log
```

**8. Find HTTP 500 entries**

```bash
grep -n " 500 " access.log
```

**9. Search timeout recursively**

```bash
grep -rin "timeout" /var/log 2>/dev/null
```

**10. Search username ravi**

```bash
grep '^ravi:' /etc/passwd
```

**11. Find root-owned directories under /tmp**

```bash
find /tmp -type d -user root
```

**12. Find Nginx PID**

```bash
pgrep -a nginx
```

**13. Find process using port 8080**

```bash
sudo lsof -i :8080
```

**14. Find 10 largest files**

```bash
find /path/to/directory -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -10
```

**15. Search today's Nginx errors**

```bash
journalctl -u nginx --since today -p err
```

</details>

---

# 17. Real-Time DevOps Troubleshooting Scenarios

## Scenario 1: Application is showing errors

**Problem:** Application users are reporting errors.

Investigation:

```bash
grep -in "error" /var/log/app/app.log
```

Check recent errors:

```bash
tail -100 /var/log/app/app.log
```

Follow live logs:

```bash
tail -F /var/log/app/app.log
```

## Scenario 2: Linux server disk space is full

**Problem:** Server disk utilization is high.

Check filesystem usage:

```bash
df -h
```

Find large directories:

```bash
du -sh /var/* 2>/dev/null | sort -rh | head -10
```

Find large files:

```bash
find /var -type f -size +500M 2>/dev/null
```

## Scenario 3: Nginx service is not responding

**Problem:** Nginx is not responding to requests.

Check service status:

```bash
systemctl status nginx
```

Find Nginx processes:

```bash
pgrep -a nginx
```

Check Nginx logs:

```bash
journalctl -u nginx -n 100
```

Check listening ports:

```bash
sudo ss -tulnp | grep nginx
```

## Scenario 4: Application is unable to start because port 8080 is occupied

**Problem:** Application reports that port 8080 is already in use.

Identify the process:

```bash
sudo lsof -i :8080
```

Alternative:

```bash
sudo ss -tulnp | grep ':8080'
```

Investigate the identified process before stopping or restarting anything.

## Scenario 5: HTTP 500 errors are increasing

**Problem:** Users are receiving HTTP 500 responses.

Search access logs:

```bash
grep -n " 500 " /var/log/nginx/access.log
```

Search application logs:

```bash
grep -in "exception\|error\|failed" /var/log/app/app.log
```

Check Nginx error logs:

```bash
tail -100 /var/log/nginx/error.log
```

## Scenario 6: Find old log files

**Problem:** Old logs are consuming disk space.

Find log files older than 7 days:

```bash
find /var/log -type f -name "*.log" -mtime +7
```

Review the files before deleting or archiving them. In production, follow the organization's log-retention policy.

---

# 18. Important Interview Questions

### Basic Questions

1. What is the difference between `find` and `locate`?
2. What is the purpose of the `grep` command?
3. How do you search for a file in Linux?
4. How do you search for a directory?
5. What is the difference between `grep -i` and `grep -v`?
6. What is the purpose of `which`?
7. What is the difference between `which` and `whereis`?
8. How do you search for empty files?
9. How do you find files larger than 100 MB?
10. How do you search for a word recursively?

### Intermediate Questions

11. How do you find files modified within the last 24 hours?
12. What is the difference between `mtime`, `atime`, and `ctime`?
13. How do you identify a process using a particular port?
14. What is the difference between `pgrep` and `pidof`?
15. How do you search errors in systemd logs?
16. How do you find the 10 largest files on a server?
17. What is the difference between `grep -r` and `grep -R`?
18. How do you search for multiple patterns using grep?
19. How do you find which package owns a particular executable?
20. Why can `locate` return outdated results?

### Advanced DevOps Questions

21. How would you investigate HTTP 500 errors in production?
22. How would you identify which process is consuming port 8080?
23. How would you investigate disk utilization caused by log files?
24. How would you find old files without deleting active application logs?
25. How would you investigate an application that is running but not responding?
26. How would you search for a particular error across multiple application servers?
27. How would you identify recent service failures using journalctl?
28. How would you investigate a sudden increase in application timeouts?
29. How would you identify large files in a production server safely?
30. How would you troubleshoot a command that works for root but not for a normal user?

---

# 19. Important Differences – Interview Revision

| Comparison | Difference |
|---|---|
| `find` vs `locate` | Live filesystem search vs indexed database search |
| `grep` vs `find` | Search file contents vs search filesystem entries |
| `which` vs `whereis` | Executable resolution through PATH vs binary/source/manual locations |
| `mtime` vs `ctime` | Content modification time vs metadata/status change time |
| `ps` vs `pgrep` | Process listing vs process search by name/pattern |
| `ss` vs `lsof` | Socket information vs open files and network usage |
| `tail -f` vs `tail -F` | Follow opened file descriptor vs follow filename and retry |
| `grep -c` vs `grep -o` | Count matching lines vs print matching portions |

---

# 20. Linux Searching – Practice Checklist

## File and Directory Search

- [ ] Practice `find` with file names.
- [ ] Practice `find` with directory names.
- [ ] Search by file extension.
- [ ] Search empty files and directories.
- [ ] Search by file size.
- [ ] Search by modification time.
- [ ] Practice `locate` and `updatedb`.

## Content Search

- [ ] Practice `grep`.
- [ ] Practice `grep -i`.
- [ ] Practice `grep -n`.
- [ ] Practice `grep -v`.
- [ ] Practice `grep -r`.
- [ ] Practice multiple pattern searches.
- [ ] Practice `awk` and `sed`.

## System Search

- [ ] Search users and groups.
- [ ] Search running processes.
- [ ] Identify process IDs.
- [ ] Identify listening ports.
- [ ] Search installed packages.
- [ ] Search systemd logs.

## DevOps Troubleshooting

- [ ] Find application errors.
- [ ] Find HTTP 500 responses.
- [ ] Find large log files.
- [ ] Find old log files.
- [ ] Identify a process using a port.
- [ ] Investigate Nginx service failures.

---

# 21. Key Takeaways

Linux searching is an essential skill for Linux Administration and DevOps Engineers.

Remember these important commands:

| Requirement | Command |
|---|---|
| Find files | `find` |
| Find directories | `find -type d` |
| Search file contents | `grep` |
| Search indexed paths | `locate` |
| Find executable | `which` |
| Find binary and manual locations | `whereis` |
| Search processes | `pgrep` |
| Find process using a port | `lsof -i` |
| Check listening ports | `ss -tulnp` |
| Search system logs | `journalctl` |
| Monitor live logs | `tail -f` |
| Find large files | `find -size` |
| Find largest directories | `du` |

**Interview Tip:** Don't just memorize commands. Understand when to use each command, what its output means, and how to use it to investigate a real production issue.

---

# 22. Next Linux Administration Topics

After completing Linux Searching, continue with:

1. Linux Permissions
2. Linux Ownership
3. Linux ACL
4. Linux User Management
5. Linux Group Management
6. Linux Process Management
7. Linux System Information
8. Linux Disk Management
9. Linux Networking
10. Linux Service Management

---

## Suggested GitHub Repository Structure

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
└── README.md
```

**File name:** `Linux-File-Searching.md`

**GitHub commit message:**

```text
Added Linux File Searching commands, examples, practice tasks and DevOps troubleshooting scenarios
```# Linux File Searching – Complete Guide

## 1. Introduction to Linux Searching

Linux Searching is the process of finding files, directories, text, users, groups, processes, ports, logs, packages, and system information using Linux commands.

Searching is one of the most important skills for Linux System Administrators and DevOps Engineers.

In real-time environments, searching is useful when:
- Finding configuration files.
- Identifying large files consuming disk space.
- Searching application errors in logs.
- Finding processes running in the background.
- Identifying applications using specific ports.
- Finding users and groups.
- Troubleshooting application failures.
- Searching installed software packages.

### Why Do We Use Linux Searching?

1. To find files and directories quickly.
2. To identify application errors.
3. To troubleshoot production issues.
4. To identify resource-consuming files.
5. To locate running processes.
6. To investigate network and port issues.
7. To find user and group information.
8. To investigate system and application logs.

---

# 2. File Searching

File searching is used to locate files based on their names, extensions, size, ownership, permissions, and modification time.

### Important File Searching Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -type f` | Find all files |
| 2 | `find / -type f` | Search files from root |
| 3 | `find . -name "test.txt"` | Search exact filename |
| 4 | `find . -iname "TEST.txt"` | Case-insensitive filename search |
| 5 | `find . -name "*.txt"` | Find all TXT files |
| 6 | `find . -name "app*"` | Find files starting with app |
| 7 | `find . -name "*log"` | Find names ending with log |
| 8 | `find . -name "*config*"` | Find names containing config |
| 9 | `find . -type f -empty` | Find empty files |
| 10 | `find . -type f -size +100M` | Find files larger than 100 MiB |
| 11 | `find . -type f -perm 644` | Find files with exact 644 permissions |
| 12 | `find . -type f -user root` | Find files owned by root |
| 13 | `find . -type f -group developers` | Find files belonging to developers group |
| 14 | `find . -type f -name "*.log" -delete` | Delete matching log files |

### Practical Examples

**Example 1: Find a file by name**

```bash
find /home -name "test.txt"
```

**Example 2: Search without considering uppercase or lowercase**

```bash
find /home -iname "TEST.TXT"
```

**Example 3: Find all log files**

```bash
find /var/log -type f -name "*.log"
```

**Example 4: Find files larger than 500 MiB**

```bash
find / -type f -size +500M 2>/dev/null
```

**Example 5: Find empty files**

```bash
find . -type f -empty
```

**Example 6: Find files owned by root**

```bash
find /tmp -type f -user root
```

**Important:** Be careful with `-delete`. First run the same `find` command without `-delete` to verify which files will be removed.

---

# 3. Directory Searching

Directory searching is used to find directories based on their names, ownership, and other attributes.

### Important Directory Searching Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -type d` | Find all directories |
| 2 | `find . -type d -name "dev"` | Find directory by name |
| 3 | `find . -type d -iname "DEV"` | Case-insensitive directory search |
| 4 | `find . -type d -name "*log*"` | Find directories containing log |
| 5 | `find . -type d -empty` | Find empty directories |
| 6 | `find . -type d -user root` | Find root-owned directories |
| 7 | `find . -maxdepth 2 -type d` | Search directories up to depth 2 |
| 8 | `find /tmp -type d -group developers` | Find directories belonging to a group |
| 9 | `find . -type d -perm 755` | Find directories with exact 755 permissions |
| 10 | `find . -type d -newer reference.txt` | Find directories newer than a reference file |

### Practical Examples

**Find all directories**

```bash
find /home -type d
```

**Find a directory named backup**

```bash
find . -type d -name "backup"
```

**Find directories containing log in their names**

```bash
find /var -type d -name "*log*"
```

**Find empty directories**

```bash
find /home -type d -empty
```

**Find directories owned by root under /tmp**

```bash
find /tmp -type d -user root
```

**Important:** `-maxdepth 2` includes the starting directory at depth 0. It searches its immediate children at depth 1 and the next level at depth 2.

---

# 4. Content Searching

Content searching is used to search specific words, patterns, or text inside files.

The most commonly used command is `grep`.

### Important grep Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `grep "error" app.log` | Search a word |
| 2 | `grep -i "error" app.log` | Ignore uppercase/lowercase |
| 3 | `grep -n "error" app.log` | Display line numbers |
| 4 | `grep -v "error" app.log` | Exclude matching lines |
| 5 | `grep -c "error" app.log` | Count matching lines |
| 6 | `grep -w "failed" app.log` | Match whole word |
| 7 | `grep -r "error" /var/log/` | Recursive search |
| 8 | `grep -rn "error" /var/log/` | Recursive search with line numbers |
| 9 | `grep -l "error" *.log` | Display filenames containing matches |
| 10 | `grep -o "error" app.log` | Print only matching text |
| 11 | `grep -E "error\|failed" app.log` | Search multiple patterns using extended regex |
| 12 | `grep -A 3 "error" app.log` | Show 3 lines after match |
| 13 | `grep -B 3 "error" app.log` | Show 3 lines before match |
| 14 | `grep -C 3 "error" app.log` | Show 3 lines before and after match |

### Practical Examples

**Search for an error**

```bash
grep "error" app.log
```

**Search ignoring case**

```bash
grep -i "error" app.log
```

**Display line numbers**

```bash
grep -n "error" app.log
```

**Search recursively inside directories**

```bash
grep -rn "error" /var/log/
```

**Search multiple patterns**

```bash
grep -E "error|failed|timeout" app.log
```

**Display matching lines with context**

```bash
grep -C 3 "error" app.log
```

**Count matching lines**

```bash
grep -c "error" app.log
```

**Important:** `grep -c` counts matching lines, not the total number of occurrences of a word.

To count total occurrences of a pattern:

```bash
grep -o "error" app.log | wc -l
```

---

# 5. Search Files Using Different Commands

Linux provides different commands to locate files, directories, executables, and command information.

| No. | Command | Purpose |
|---|---|---|
| 1 | `find` | Search files and directories |
| 2 | `locate` | Search using an indexed database |
| 3 | `whereis` | Find binary, source, and manual locations |
| 4 | `which` | Find executable path through PATH |
| 5 | `type` | Identify command type |
| 6 | `command -v` | Identify how a command is resolved |
| 7 | `fd` | User-friendly alternative to find (if installed) |
| 8 | `tree` | Explore directory hierarchy |

### Examples

**find**

```bash
find /home -name "test.txt"
```

Searches the actual filesystem.

**locate**

```bash
locate test.txt
```

Searches an indexed database. Results may be outdated until the database is updated.

Update the database:

```bash
sudo updatedb
```

On Ubuntu, `plocate` is commonly used to provide the `locate` command.

**whereis**

```bash
whereis nginx
```

Displays available binary, source, and manual locations.

**which**

```bash
which python3
```

Displays the executable selected through PATH.

**type**

```bash
type cd
```

Identifies whether a command is a shell builtin, alias, function, or executable.

**command -v**

```bash
command -v nginx
```

Displays how the shell resolves the command.

**fd**

```bash
fd "*.log" /var/log
```

A convenient alternative to find, if installed. Its syntax and default behavior differ from find.

**tree**

```bash
tree /etc
```

Displays directory hierarchy in a tree format.

### find vs locate

| find | locate |
|---|---|
| Searches filesystem directly | Searches indexed database |
| Can search by name, type, size, permissions, ownership, and time | Primarily searches indexed paths |
| Can be slower for large searches | Usually faster |
| Reflects current filesystem state | Database may be outdated |
| Does not require an index | Requires an index |

---

# 6. Search by Date and Time

Linux `find` can search files based on modification time, access time, and metadata change time.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -mtime -1` | Modified less than 24 hours ago |
| 2 | `find . -mtime +7` | Modified more than 7 complete 24-hour periods ago |
| 3 | `find . -mmin -30` | Modified within the last 30 minutes |
| 4 | `find . -atime -1` | Accessed within the last 24 hours |
| 5 | `find . -ctime -1` | Metadata changed within the last 24 hours |
| 6 | `find . -newer reference.txt` | Newer than reference file |
| 7 | `find . -type f -daystart -mtime 0` | Modified since today's midnight |

### Practical Examples

**Find files modified within the last 24 hours**

```bash
find /var/log -type f -mtime -1
```

**Find files modified within 30 minutes**

```bash
find . -type f -mmin -30
```

**Find files modified more than 7 days ago**

```bash
find . -type f -mtime +7
```

**Find files accessed within the last 24 hours**

```bash
find . -type f -atime -1
```

**Find files modified today**

```bash
find . -type f -daystart -mtime 0
```

### Difference Between mtime, atime, and ctime

| Option | Meaning |
|---|---|
| `-mtime` | File content modification time |
| `-atime` | Last access time |
| `-ctime` | Last metadata/status change time |

**Important:** `ctime` does not mean file creation time. Linux does not provide a universally available creation-time search through standard `find` timestamps.

---

# 7. Search by File Size

File-size searching is useful when a Linux server runs out of disk space.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -size +10M` | Find entries larger than 10 MiB |
| 2 | `find . -size -1M` | Find entries smaller than 1 MiB |
| 3 | `find . -size 100k` | Find entries whose size rounds to 100 KiB units |
| 4 | `find . -type f -size +500M` | Find files larger than 500 MiB |
| 5 | `du -ah . \| sort -rh \| head -10` | Find 10 largest files/directories |
| 6 | `du -ah /var/log` | Display sizes of files and directories |
| 7 | `du -sh /var/log` | Display total directory size |

### Practical Examples

**Find files larger than 100 MiB**

```bash
find / -type f -size +100M 2>/dev/null
```

**Find files smaller than 1 MiB**

```bash
find . -type f -size -1M
```

**Find the 10 largest entries**

```bash
du -ah /var/log | sort -rh | head -10
```

**Find the 10 largest files only**

```bash
find /var/log -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -10
```

**Important:** `find -size` checks an individual entry's size. `du` calculates disk usage. A directory's own inode size is not the total size of everything stored inside it.

---

# 8. User and Group Searching

Linux provides commands to search user and group information.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `grep "root" /etc/passwd` | Search user database text |
| 2 | `grep "root" /etc/group` | Search group database text |
| 3 | `getent passwd username` | Find user account details |
| 4 | `getent group groupname` | Find group details |
| 5 | `id username` | Display user and group IDs |
| 6 | `who` | Display logged-in users |
| 7 | `w` | Display logged-in users and activity |
| 8 | `last` | Display login history |

### Practical Examples

**Find a user**

```bash
getent passwd ravi
```

**Find a group**

```bash
getent group developers
```

**Display user IDs and group IDs**

```bash
id ravi
```

**Find logged-in users**

```bash
who
```

**Display user activity**

```bash
w
```

**Check login history**

```bash
last
```

**Important:** `getent` is generally preferred when you want to query the system's configured account databases, including directory-backed accounts where supported.

---

# 9. Process Searching

Process searching is used to find running applications and services.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `ps aux` | List running processes |
| 2 | `ps aux \| grep nginx` | Search nginx process |
| 3 | `pgrep nginx` | Find process IDs by name |
| 4 | `pgrep -a nginx` | Display PID and command |
| 5 | `pidof nginx` | Find process IDs by program name |
| 6 | `top` | Monitor processes |
| 7 | `htop` | Interactive process monitoring |
| 8 | `pstree` | Display process hierarchy |

### Practical Examples

**List all processes**

```bash
ps aux
```

**Search nginx**

```bash
ps aux | grep nginx
```

**Find nginx PID**

```bash
pgrep nginx
```

**Display PID and complete command**

```bash
pgrep -a nginx
```

**Find process ID using pidof**

```bash
pidof nginx
```

**Display process hierarchy**

```bash
pstree
```

**Important:** `pgrep` is generally cleaner than `ps aux | grep process_name`, because the grep command itself can appear in the results.

---

# 10. Network and Port Searching

Network searching is used to identify IP addresses, listening ports, active connections, and processes using ports.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `ss -tulnp` | Find listening TCP/UDP sockets |
| 2 | `ss -tulnp \| grep 8080` | Search port 8080 |
| 3 | `sudo lsof -i :8080` | Find processes using port 8080 |
| 4 | `netstat -tulnp` | Display listening ports (if installed) |
| 5 | `ip addr` | View IP addresses |
| 6 | `ip route` | View routing table |
| 7 | `getent hosts google.com` | Resolve hostname |
| 8 | `nslookup google.com` | DNS lookup |
| 9 | `dig google.com` | Detailed DNS query |

### Practical Examples

**Check all listening ports**

```bash
sudo ss -tulnp
```

**Check port 8080**

```bash
sudo ss -tulnp | grep ':8080'
```

**Identify the process using port 8080**

```bash
sudo lsof -i :8080
```

**Check IP addresses**

```bash
ip addr
```

**Check routing table**

```bash
ip route
```

**Check DNS resolution**

```bash
dig google.com
```

### Important Option Explanation

| Option | Meaning |
|---|---|
| `-t` | TCP |
| `-u` | UDP |
| `-l` | Listening sockets |
| `-n` | Numeric addresses and port numbers |
| `-p` | Process information |

**Important:** Use `sudo` when process details are hidden due to permissions. `ss -tulnp` focuses on listening sockets; use `ss -tunap` when you also want non-listening TCP/UDP sockets.

---

# 11. Log Searching – DevOps Real-Time

Log searching is one of the most important troubleshooting skills for DevOps Engineers.

Logs help identify application errors, failed requests, service failures, timeouts, and production issues.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `grep -i error app.log` | Find errors |
| 2 | `grep -i warning app.log` | Find warnings |
| 3 | `grep -i failed app.log` | Find failures |
| 4 | `grep -i timeout app.log` | Find timeout errors |
| 5 | `grep -n "500" access.log` | Find HTTP 500 entries |
| 6 | `grep -n "404" access.log` | Find HTTP 404 entries |
| 7 | `tail -f app.log` | Monitor live logs |
| 8 | `journalctl -p err` | Find system errors |
| 9 | `journalctl -u nginx` | Search Nginx service logs |
| 10 | `journalctl --since today` | Search today's system logs |
| 11 | `journalctl -u nginx -p err` | Search Nginx error-priority logs |
| 12 | `journalctl -u nginx --since "1 hour ago"` | Search recent Nginx logs |

### Practical Examples

**Search errors**

```bash
grep -i "error" app.log
```

**Search warnings**

```bash
grep -i "warning" app.log
```

**Search HTTP 500 responses**

```bash
grep -n " 500 " access.log
```

**Search timeout errors recursively**

```bash
grep -rin "timeout" /var/log 2>/dev/null
```

**Monitor logs in real time**

```bash
tail -f app.log
```

**Monitor logs with rotation handling**

```bash
tail -F app.log
```

**Search Nginx service logs**

```bash
journalctl -u nginx
```

**Find today's Nginx errors**

```bash
journalctl -u nginx --since today -p err
```

**Important:** HTTP status codes should be searched according to the actual access-log format. A pattern such as `" 500 "` can reduce accidental matches against unrelated numbers.

---

# 12. Package and Software Searching

Package searching is used to find installed software and available packages.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `apt list --installed` | List installed packages |
| 2 | `apt search nginx` | Search available packages |
| 3 | `dpkg -l` | List installed Debian packages |
| 4 | `dpkg -l \| grep nginx` | Search installed Nginx package |
| 5 | `rpm -qa` | List installed RPM packages |
| 6 | `rpm -qa \| grep nginx` | Search installed RPM package |
| 7 | `apt show nginx` | Display package information |
| 8 | `dpkg -S /usr/sbin/nginx` | Find which Debian package owns a file |
| 9 | `rpm -qf /usr/sbin/nginx` | Find which RPM package owns a file |

### Practical Examples

**Search an installed package in Ubuntu/Debian**

```bash
dpkg -l | grep nginx
```

**Search available packages**

```bash
apt search nginx
```

**Check package information**

```bash
apt show nginx
```

**Search installed RPM packages**

```bash
rpm -qa | grep nginx
```

**Find which package owns a file**

```bash
dpkg -S /usr/sbin/nginx
```

On RPM-based systems:

```bash
rpm -qf /usr/sbin/nginx
```

**Note:** Ubuntu and Debian commonly use APT/dpkg. RHEL-based distributions commonly use RPM and DNF.

---

# 13. Additional Text Searching and Processing Commands

These commands are useful when searching and processing large files or application logs.

| Command | Purpose |
|---|---|
| `awk` | Search and process structured text |
| `sed` | Search and manipulate text |
| `cut` | Extract selected fields or columns |
| `sort` | Sort search results |
| `uniq` | Remove adjacent duplicate lines |
| `wc` | Count lines, words, and bytes |
| `xargs` | Pass search results as command arguments |
| `tr` | Translate or delete characters |

### Examples

**Search a pattern using awk**

```bash
awk '/error/ {print}' app.log
```

**Extract the first field**

```bash
awk '{print $1}' access.log
```

**Search using sed**

```bash
sed -n '/error/p' app.log
```

**Count lines containing error**

```bash
grep -i "error" app.log | wc -l
```

**Sort results**

```bash
grep -i "error" app.log | sort
```

**Remove adjacent duplicate lines**

```bash
sort app.log | uniq
```

**Important:** `uniq` only removes adjacent duplicate lines. Use `sort file | uniq` to remove duplicates across the whole file.

---

# 14. Linux Searching – Quick Revision

| Category | Important Commands |
|---|---|
| File and Directory Search | `find`, `locate`, `fd` |
| Content Search | `grep`, `awk`, `sed` |
| Command Search | `which`, `whereis`, `type`, `command -v` |
| System Account Search | `getent`, `id`, `who`, `last` |
| Process Search | `ps`, `pgrep`, `pidof`, `top` |
| Network Search | `ss`, `lsof`, `netstat`, `ip` |
| DNS Search | `dig`, `nslookup`, `getent hosts` |
| Log Search | `grep`, `journalctl`, `tail` |
| Package Search | `apt`, `dpkg`, `rpm` |
| Text Processing | `awk`, `sed`, `cut`, `sort`, `uniq` |

### Five Major Categories to Remember

1. File and Directory Search – `find`, `locate`
2. Content Search – `grep`, `awk`, `sed`
3. System and Process Search – `ps`, `pgrep`, `top`
4. Network Search – `ss`, `lsof`, `netstat`
5. Log Search – `grep`, `journalctl`, `tail`

---

# 15. Linux Search Practice Challenge – 15 Tasks

Try these tasks without looking at the answers.

## File Searching

- [ ] 1. Find all `.log` files inside `/var/log`.
- [ ] 2. Find all directories named `backup` inside the current directory.
- [ ] 3. Find files larger than 100 MiB.
- [ ] 4. Find all empty files in the current directory.
- [ ] 5. Find files modified within the last 24 hours.

## Content Searching

- [ ] 6. Search the word `error` inside `app.log`.
- [ ] 7. Search `ERROR` without considering uppercase/lowercase.
- [ ] 8. Find all lines containing HTTP 500 in `access.log`.
- [ ] 9. Search all occurrences of `timeout` recursively inside `/var/log`.

## User and Process Searching

- [ ] 10. Search for username `ravi` in `/etc/passwd`.
- [ ] 11. Find all directories owned by root under `/tmp`.
- [ ] 12. Search for the Nginx process and display its PID.

## Network and Log Searching

- [ ] 13. Find which process is using port 8080.
- [ ] 14. Find the 10 largest files under a directory.
- [ ] 15. Search today's errors in Nginx systemd logs.

---

# 16. Practice Challenge – Answers

<details>
<summary>Click to view answers</summary>

**1. Find all log files**

```bash
find /var/log -type f -name "*.log"
```

**2. Find directories named backup**

```bash
find . -type d -name "backup"
```

**3. Find files larger than 100 MiB**

```bash
find . -type f -size +100M
```

**4. Find empty files**

```bash
find . -type f -empty
```

**5. Find files modified within the last 24 hours**

```bash
find . -type f -mmin -1440
```

**6. Search error inside app.log**

```bash
grep "error" app.log
```

**7. Search ERROR ignoring case**

```bash
grep -i "ERROR" app.log
```

**8. Find HTTP 500 entries**

```bash
grep -n " 500 " access.log
```

**9. Search timeout recursively**

```bash
grep -rin "timeout" /var/log 2>/dev/null
```

**10. Search username ravi**

```bash
grep '^ravi:' /etc/passwd
```

**11. Find root-owned directories under /tmp**

```bash
find /tmp -type d -user root
```

**12. Find Nginx PID**

```bash
pgrep -a nginx
```

**13. Find process using port 8080**

```bash
sudo lsof -i :8080
```

**14. Find 10 largest files**

```bash
find /path/to/directory -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -10
```

**15. Search today's Nginx errors**

```bash
journalctl -u nginx --since today -p err
```

</details>

---

# 17. Real-Time DevOps Troubleshooting Scenarios

## Scenario 1: Application is showing errors

**Problem:** Application users are reporting errors.

Investigation:

```bash
grep -in "error" /var/log/app/app.log
```

Check recent errors:

```bash
tail -100 /var/log/app/app.log
```

Follow live logs:

```bash
tail -F /var/log/app/app.log
```

## Scenario 2: Linux server disk space is full

**Problem:** Server disk utilization is high.

Check filesystem usage:

```bash
df -h
```

Find large directories:

```bash
du -sh /var/* 2>/dev/null | sort -rh | head -10
```

Find large files:

```bash
find /var -type f -size +500M 2>/dev/null
```

## Scenario 3: Nginx service is not responding

**Problem:** Nginx is not responding to requests.

Check service status:

```bash
systemctl status nginx
```

Find Nginx processes:

```bash
pgrep -a nginx
```

Check Nginx logs:

```bash
journalctl -u nginx -n 100
```

Check listening ports:

```bash
sudo ss -tulnp | grep nginx
```

## Scenario 4: Application is unable to start because port 8080 is occupied

**Problem:** Application reports that port 8080 is already in use.

Identify the process:

```bash
sudo lsof -i :8080
```

Alternative:

```bash
sudo ss -tulnp | grep ':8080'
```

Investigate the identified process before stopping or restarting anything.

## Scenario 5: HTTP 500 errors are increasing

**Problem:** Users are receiving HTTP 500 responses.

Search access logs:

```bash
grep -n " 500 " /var/log/nginx/access.log
```

Search application logs:

```bash
grep -in "exception\|error\|failed" /var/log/app/app.log
```

Check Nginx error logs:

```bash
tail -100 /var/log/nginx/error.log
```

## Scenario 6: Find old log files

**Problem:** Old logs are consuming disk space.

Find log files older than 7 days:

```bash
find /var/log -type f -name "*.log" -mtime +7
```

Review the files before deleting or archiving them. In production, follow the organization's log-retention policy.

---

# 18. Important Interview Questions

### Basic Questions

1. What is the difference between `find` and `locate`?
2. What is the purpose of the `grep` command?
3. How do you search for a file in Linux?
4. How do you search for a directory?
5. What is the difference between `grep -i` and `grep -v`?
6. What is the purpose of `which`?
7. What is the difference between `which` and `whereis`?
8. How do you search for empty files?
9. How do you find files larger than 100 MB?
10. How do you search for a word recursively?

### Intermediate Questions

11. How do you find files modified within the last 24 hours?
12. What is the difference between `mtime`, `atime`, and `ctime`?
13. How do you identify a process using a particular port?
14. What is the difference between `pgrep` and `pidof`?
15. How do you search errors in systemd logs?
16. How do you find the 10 largest files on a server?
17. What is the difference between `grep -r` and `grep -R`?
18. How do you search for multiple patterns using grep?
19. How do you find which package owns a particular executable?
20. Why can `locate` return outdated results?

### Advanced DevOps Questions

21. How would you investigate HTTP 500 errors in production?
22. How would you identify which process is consuming port 8080?
23. How would you investigate disk utilization caused by log files?
24. How would you find old files without deleting active application logs?
25. How would you investigate an application that is running but not responding?
26. How would you search for a particular error across multiple application servers?
27. How would you identify recent service failures using journalctl?
28. How would you investigate a sudden increase in application timeouts?
29. How would you identify large files in a production server safely?
30. How would you troubleshoot a command that works for root but not for a normal user?

---

# 19. Important Differences – Interview Revision

| Comparison | Difference |
|---|---|
| `find` vs `locate` | Live filesystem search vs indexed database search |
| `grep` vs `find` | Search file contents vs search filesystem entries |
| `which` vs `whereis` | Executable resolution through PATH vs binary/source/manual locations |
| `mtime` vs `ctime` | Content modification time vs metadata/status change time |
| `ps` vs `pgrep` | Process listing vs process search by name/pattern |
| `ss` vs `lsof` | Socket information vs open files and network usage |
| `tail -f` vs `tail -F` | Follow opened file descriptor vs follow filename and retry |
| `grep -c` vs `grep -o` | Count matching lines vs print matching portions |

---

# 20. Linux Searching – Practice Checklist

## File and Directory Search

- [ ] Practice `find` with file names.
- [ ] Practice `find` with directory names.
- [ ] Search by file extension.
- [ ] Search empty files and directories.
- [ ] Search by file size.
- [ ] Search by modification time.
- [ ] Practice `locate` and `updatedb`.

## Content Search

- [ ] Practice `grep`.
- [ ] Practice `grep -i`.
- [ ] Practice `grep -n`.
- [ ] Practice `grep -v`.
- [ ] Practice `grep -r`.
- [ ] Practice multiple pattern searches.
- [ ] Practice `awk` and `sed`.

## System Search

- [ ] Search users and groups.
- [ ] Search running processes.
- [ ] Identify process IDs.
- [ ] Identify listening ports.
- [ ] Search installed packages.
- [ ] Search systemd logs.

## DevOps Troubleshooting

- [ ] Find application errors.
- [ ] Find HTTP 500 responses.
- [ ] Find large log files.
- [ ] Find old log files.
- [ ] Identify a process using a port.
- [ ] Investigate Nginx service failures.

---

# 21. Key Takeaways

Linux searching is an essential skill for Linux Administration and DevOps Engineers.

Remember these important commands:

| Requirement | Command |
|---|---|
| Find files | `find` |
| Find directories | `find -type d` |
| Search file contents | `grep` |
| Search indexed paths | `locate` |
| Find executable | `which` |
| Find binary and manual locations | `whereis` |
| Search processes | `pgrep` |
| Find process using a port | `lsof -i` |
| Check listening ports | `ss -tulnp` |
| Search system logs | `journalctl` |
| Monitor live logs | `tail -f` |
| Find large files | `find -size` |
| Find largest directories | `du` |

**Interview Tip:** Don't just memorize commands. Understand when to use each command, what its output means, and how to use it to investigate a real production issue.

---

# 22. Next Linux Administration Topics

After completing Linux Searching, continue with:

1. Linux Permissions
2. Linux Ownership
3. Linux ACL
4. Linux User Management
5. Linux Group Management
6. Linux Process Management
7. Linux System Information
8. Linux Disk Management
9. Linux Networking
10. Linux Service Management

---

## Suggested GitHub Repository Structure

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
└── README.md
```

**File name:** `Linux-File-Searching.md`

**GitHub commit message:**

```text
Added Linux File Searching commands, examples, practice tasks and DevOps troubleshooting scenarios
```
