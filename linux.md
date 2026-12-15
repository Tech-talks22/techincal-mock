# 🐧 Linux Administration – Technical Interview Questions

![Linux](https://img.shields.io/badge/Linux-Administration-FCC624?logo=linux&logoColor=black)
![Level](https://img.shields.io/badge/Level-Basic_to_Expert-blue)
![Experience](https://img.shields.io/badge/Experience-5_Years-green)
![Role](https://img.shields.io/badge/Role-Senior_DevOps_Engineer-orange)
![Questions](https://img.shields.io/badge/Questions-300-purple)

## 📌 About This Repository

A comprehensive collection of Linux Administration technical interview questions designed for professionals with **5 years of experience**, preparing for Senior Linux Administrator, DevOps Engineer, and Senior DevOps Engineer roles.

This question bank covers Linux fundamentals, administration, troubleshooting, security, networking, storage, automation, performance optimization, and real-time production scenarios.

**Difficulty Levels:** Basic | Intermediate | Advanced | Expert

**Question Format:** Questions Only – No Answers.

---

## 📚 Table of Contents

1. [Navigation](#1-navigation)
2. [Files & Directories](#2-files--directories)
3. [Viewing Files](#3-viewing-files)
4. [Search & File Finding](#4-search--file-finding)
5. [Permissions & Ownership](#5-permissions--ownership)
6. [System Information](#6-system-information)
7. [Process Management](#7-process-management)
8. [Networking & Connectivity](#8-networking--connectivity)
9. [Archiving & Compression](#9-archiving--compression)
10. [Users & Groups Management](#10-users--groups-management)
11. [Package Management](#11-package-management)
12. [Disk & Storage Management](#12-disk--storage-management)
13. [Filesystem Management](#13-filesystem-management)
14. [Service Management](#14-service-management)
15. [Logs & Log Management](#15-logs--log-management)
16. [Text Processing & Filtering](#16-text-processing--filtering)
17. [Scheduling & Task Automation](#17-scheduling--task-automation)
18. [SSH & Remote Administration](#18-ssh--remote-administration)
19. [Environment Variables](#19-environment-variables)
20. [Shell Scripting](#20-shell-scripting)
21. [Linux Boot Process](#21-linux-boot-process--system-initialization)
22. [Memory & CPU Management](#22-memory--cpu-management)
23. [Kernel Management](#23-kernel--kernel-management)
24. [Linux Security & Firewall](#24-linux-security--firewall-management)
25. [Performance Monitoring](#25-performance-monitoring--troubleshooting)
26. [Production Incident Management](#26-production-incident-management--root-cause-analysis)
27. [Advanced Linux Administration](#27-advanced-linux-administration--team-lead-level-questions)

---

## 1. Navigation

1. What is the difference between an absolute path and a relative path in Linux?
2. How do you identify your current working directory?
3. How do you navigate to the root directory from any location?
4. What is the difference between `/` and `/root`?
5. How do you navigate to the previous working directory?
6. How do you navigate to the user's home directory?
7. What is the difference between `cd ..`, `cd ../..`, and `cd ~`?
8. How do you identify hidden directories in your current location?

## 2. Files & Directories

9. How do you create an empty file using Linux commands?
10. How do you create multiple directories in a single command?
11. What is the difference between `touch`, `mkdir`, and `install`?
12. How do you copy files and directories recursively?
13. What is the difference between `cp`, `mv`, and `rsync`?
14. How do you rename multiple files using a single command?
15. How do you delete a directory containing files and subdirectories?
16. How do you create symbolic links and hard links?
17. What is the difference between symbolic links and hard links?
18. How do you identify broken symbolic links?
19. How do you find files based on their size and modification time?
20. How do you safely delete old application backup files?

## 3. Viewing Files

21. What is the difference between `cat`, `less`, and `more`?
22. How do you display the first 20 lines of a file?
23. How do you display the last 50 lines of a file?
24. How do you continuously monitor a log file using `tail`?
25. How do you display a file with line numbers?
26. How do you compare two configuration files?
27. How do you view a file without modifying its contents?
28. How do you display only the last 100 lines of a large log file?

## 4. Search & File Finding

29. What is the difference between `find`, `locate`, and `which`?
30. How do you search for a particular file across the entire Linux server?
31. How do you find files larger than 1 GB?
32. How do you find files modified within the last 24 hours?
33. How do you search for a specific word inside multiple files?
34. What is the difference between `grep`, `egrep`, and `fgrep`?
35. How do you search for a string recursively inside directories?
36. How do you find files owned by a particular user?
37. How do you identify files that have not been accessed for 90 days?
38. How do you search for a process-related configuration file?

## 5. Permissions & Ownership

39. Explain Linux file permissions: read, write, and execute.
40. What is the difference between user, group, and others permissions?
41. How do you assign permissions using numeric and symbolic methods?
42. What is the difference between `chmod 755`, `chmod 644`, and `chmod 700`?
43. How do you provide execute-only permission to a particular user?
44. How do you provide read and execute permissions without write permission?
45. What is the difference between `chown` and `chgrp`?
46. How do you change ownership of a directory and all its contents?
47. What is the purpose of SUID, SGID, and sticky bit?
48. What is the difference between default permissions and umask?
49. How do you configure default permissions for newly created files?
50. What are Access Control Lists (ACLs) in Linux?
51. How do you assign ACL permissions to a specific user?
52. How do you view and remove ACL permissions?
53. What happens when a user has access through both group permissions and ACLs?
54. How do you troubleshoot permission denied errors in nested directories?

## 6. System Information

55. How do you check the Linux distribution and version?
56. What is the difference between `uname -a` and `hostnamectl`?
57. How do you check the server hostname and change it?
58. How do you identify the server architecture?
59. How do you check system uptime and load average?
60. How do you identify the number of CPUs and CPU cores?
61. How do you check BIOS and hardware information?
62. How do you identify attached PCI devices using Linux commands?

## 7. Process Management

63. What is a process in Linux, and how is it different from a thread?
64. What is the difference between PID and PPID?
65. How do you list all running processes?
66. What is the difference between `ps aux`, `ps -ef`, and `top`?
67. How do you identify processes consuming the highest CPU and memory?
68. What is the difference between foreground and background processes?
69. How do you move a running process into the background?
70. What are `jobs`, `bg`, and `fg` used for?
71. What is the difference between `kill`, `kill -9`, and `pkill`?
72. What are Linux process signals, and how do you list them?
73. What is a zombie process, and how do you troubleshoot it?
74. What is an orphan process?
75. What is the difference between process priority and nice value?
76. How do you change the priority of an already running process?
77. How do you identify which process is consuming a particular port?
78. How do you troubleshoot a process that is continuously restarting?

## 8. Networking & Connectivity

79. How do you check the IP address assigned to a Linux server?
80. What is the difference between `ip addr`, `ip route`, and `ifconfig`?
81. How do you check the default gateway?
82. How do you check DNS configuration on a Linux server?
83. What is the difference between TCP and UDP?
84. How do you test connectivity between two Linux servers?
85. What is the difference between `ping`, `traceroute`, and `mtr`?
86. How do you check whether a particular port is listening?
87. What is the difference between `ss`, `netstat`, and `lsof`?
88. How do you test whether an application port is accessible remotely?
89. How do you troubleshoot DNS resolution failures?
90. How do you identify packet drops and network interface errors?
91. How do you check active TCP connections on a Linux server?
92. How do you troubleshoot a server that can access IP addresses but cannot resolve domain names?
93. How do you identify which application is listening on port 8080?

## 9. Archiving & Compression

94. What is the difference between `tar`, `gzip`, `bzip2`, and `xz`?
95. How do you create a compressed archive of a directory?
96. How do you extract a `.tar.gz` file?
97. How do you list archive contents without extracting them?
98. How do you compress multiple log files?
99. How do you exclude specific files and directories while creating an archive?
100. How do you create a backup archive while preserving file permissions and ownership?

## 10. Users & Groups Management

101. How do you create a new Linux user?
102. What is the difference between `useradd` and `adduser`?
103. How do you modify an existing user's properties?
104. How do you delete a user while retaining their home directory?
105. Where are Linux user and group details stored?
106. What is the difference between `/etc/passwd`, `/etc/shadow`, and `/etc/group`?
107. How do you create a new group and assign users to it?
108. How do you add an existing user to multiple groups?
109. How do you identify a user's UID and GID?
110. What is the difference between primary and secondary groups?
111. How do you lock and unlock a Linux user account?
112. How do you configure password expiration policies?
113. How do you check the last login information of users?
114. How do you identify users currently logged into the server?
115. How do you configure sudo access for a specific user?
116. What is the difference between `sudo` and `su`?

## 11. Package Management

117. What is the difference between APT, YUM, and DNF?
118. How do you install, update, and remove packages in Linux?
119. How do you identify whether a package is installed?
120. How do you find which package provides a particular command?
121. How do you list all installed packages?
122. How do you configure an additional package repository?
123. How do you troubleshoot package dependency conflicts?
124. How do you downgrade a package to a previous version?
125. How do you identify which files were installed by a package?

## 12. Disk & Storage Management

126. How do you check total disk space, used space, and available space?
127. What is the difference between `df -h` and `du -sh`?
128. How do you identify which directory is consuming the most disk space?
129. How do you identify large files consuming disk space?
130. What is disk partitioning, and why is it required?
131. What is the difference between MBR and GPT partition tables?
132. How do you create, modify, and delete partitions using `fdisk` and `parted`?
133. What is Logical Volume Management (LVM), and why do we use it?
134. Explain Physical Volume (PV), Volume Group (VG), and Logical Volume (LV).
135. How do you create a new LVM partition and mount it?
136. How do you extend an existing logical volume without losing data?
137. How do you reduce an LVM logical volume safely?
138. How do you identify unused disk space in a Volume Group?
139. What is swap space, and why is it required?
140. How do you check, create, and configure swap space?
141. How do you troubleshoot a server when the root partition reaches 100% utilization?

## 13. Filesystem Management

142. What is a filesystem, and what are the commonly used Linux filesystems?
143. What is the difference between ext4, XFS, Btrfs, and ZFS?
144. What is the difference between a partition and a filesystem?
145. How do you create a filesystem using `mkfs`?
146. How do you mount and unmount a filesystem?
147. What is the purpose of `/etc/fstab`?
148. How do you configure permanent mounts using UUIDs?
149. How do you identify a disk's UUID using `blkid`?
150. What happens if an incorrect entry is added to `/etc/fstab`?
151. How do you troubleshoot a filesystem that fails to mount after reboot?
152. What is the difference between `fsck` and `xfs_repair`?
153. How do you identify filesystem errors and corrupted filesystems?

## 14. Service Management

154. What is systemd, and what is its role in Linux?
155. What is the difference between `systemctl start`, `stop`, `restart`, and `reload`?
156. How do you enable and disable a service at system startup?
157. How do you check the current status of a service?
158. What is the difference between a service and a systemd target?
159. How do you create a custom systemd service file?
160. What is the difference between `systemctl daemon-reload` and `systemctl daemon-reexec`?
161. How do you configure automatic service restart after failure?
162. How do you troubleshoot a service that fails to start?
163. How do you identify service dependencies and startup order?

## 15. Logs & Log Management

164. What is the purpose of `/var/log` in Linux?
165. What are the differences between system logs, application logs, and audit logs?
166. How do you view system logs using `journalctl`?
167. What is the difference between `journalctl -u` and `journalctl -f`?
168. How do you check logs for a particular service?
169. What is log rotation, and why is it required?
170. How do you configure log rotation using `logrotate`?
171. How do you troubleshoot a server when logs are not getting generated?
172. How do you investigate an application failure using system and application logs?

## 16. Text Processing & Filtering

173. How do you extract specific columns from a file using `awk`?
174. What is the difference between `sed`, `awk`, and `cut`?
175. How do you replace a particular string in multiple files using `sed`?
176. How do you count lines, words, and characters using `wc`?
177. How do you sort file contents and remove duplicate entries?
178. What is the purpose of `sort`, `uniq`, and `tr`?
179. How do you combine multiple commands using pipes and redirection?
180. What is the difference between `>`, `>>`, `2>`, and `2>&1`?

## 17. Scheduling & Task Automation

181. What is cron, and how does it work?
182. What is the difference between cron and `at`?
183. How do you schedule a job to run every five minutes?
184. How do you configure a cron job to execute a script daily at midnight?
185. Where are user-specific and system-wide cron jobs configured?
186. How do you troubleshoot a cron job that is not executing?
187. What is the difference between `crontab -e`, `crontab -l`, and `crontab -r`?
188. What are systemd timers, and how do they differ from cron jobs?

## 18. SSH & Remote Administration

189. What is SSH, and how does SSH authentication work?
190. What is the difference between password-based and key-based authentication?
191. How do you generate an SSH key pair?
192. What is the purpose of `authorized_keys` and `known_hosts`?
193. How do you configure SSH passwordless authentication between two Linux servers?
194. How do you change the default SSH port?
195. How do you disable root login through SSH?
196. How do you troubleshoot SSH connection failures?
197. How do you securely transfer files between Linux servers using SCP and SFTP?

## 19. Environment Variables

198. What are environment variables in Linux?
199. What is the difference between local shell variables and environment variables?
200. How do you set, export, view, and unset environment variables?

## 20. Shell Scripting

201. What is Bash scripting, and how is it used in Linux administration?
202. What is the difference between Bash and SH?
203. How do you declare and use variables in a shell script?
204. How do you accept command-line arguments in a shell script?
205. What are `$0`, `$1`, `$@`, `$#`, and `$?`?
206. How do you implement conditional statements using `if`, `elif`, and `else`?
207. How do you implement `for`, `while`, and `until` loops?
208. How do you create functions and reuse them in shell scripts?
209. How do you implement error handling and exit codes in a shell script?
210. How do you schedule a shell script to execute automatically and capture its output?
211. How would you write a script to monitor CPU, memory, and disk utilization?
212. How would you write a script to identify and alert on stopped services?
213. How would you automate the cleanup of application logs older than 30 days?
214. How do you debug a shell script that is failing in production?

## 21. Linux Boot Process & System Initialization

215. Explain the complete Linux boot process from BIOS/UEFI to login prompt.
216. What is the role of GRUB in the Linux boot process?
217. What is the difference between BIOS and UEFI?
218. What is an initramfs, and why is it required?
219. What is the difference between SysVinit and systemd?
220. What are systemd targets, and how do they relate to traditional runlevels?
221. How do you troubleshoot a Linux server that gets stuck during boot?
222. How do you recover a Linux server that fails to boot because of an incorrect filesystem configuration?
223. How do you troubleshoot a server that enters emergency mode?
224. How do you recover access to a Linux server when the root password is lost?

## 22. Memory & CPU Management

225. How do you check RAM utilization using Linux commands?
226. What is the difference between free memory, available memory, and cached memory?
227. What is the difference between `free -h`, `vmstat`, and `sar`?
228. What is swap memory, and how does Linux use it under memory pressure?
229. What is the OOM Killer, and under what conditions does it terminate processes?
230. How do you identify which process is consuming the most memory?
231. How do you investigate high CPU utilization on a production server?
232. What is the difference between CPU load average and CPU utilization?
233. How do you identify CPU-intensive processes using `top`, `htop`, and `pidstat`?
234. What are Linux memory pages, page cache, and buffer cache?
235. How do you troubleshoot a server experiencing continuous swapping?
236. How do you identify memory leaks in a long-running Linux process?

## 23. Kernel & Kernel Management

237. What is the Linux kernel, and what are its major responsibilities?
238. What is the difference between user space and kernel space?
239. How do you check the currently running kernel version?
240. How do you list loaded kernel modules?
241. What is the difference between `modprobe`, `insmod`, and `rmmod`?
242. How do you load and unload a kernel module?
243. What is the purpose of `/proc` and `/sys` filesystems?
244. How do you configure kernel parameters using `sysctl`?
245. What is the difference between temporary and persistent kernel parameter changes?
246. How do you investigate kernel panic and kernel-related errors?
247. How do you upgrade the Linux kernel while minimizing production downtime?

## 24. Linux Security & Firewall Management

248. What is SELinux, and what are its enforcement modes?
249. What is the difference between SELinux enforcing, permissive, and disabled modes?
250. How do you check and modify SELinux status?
251. How do you troubleshoot an application blocked by SELinux?
252. What is AppArmor, and how does it differ from SELinux?
253. What is the difference between `iptables`, `nftables`, and `firewalld`?
254. How do you allow or block a specific port using `firewalld`?
255. How do you configure firewall rules using `iptables`?
256. How do you troubleshoot a service that is listening locally but inaccessible remotely?
257. How do you implement Linux server hardening?
258. How do you configure password policies and account lockout policies?
259. How do you identify unauthorized login attempts?
260. How do you audit privileged user activities using Linux auditing tools?

## 25. Performance Monitoring & Troubleshooting

261. What tools do you use to monitor overall Linux server performance?
262. How do you identify disk I/O bottlenecks using `iostat`?
263. How do you identify processes generating excessive disk I/O?
264. What is the purpose of `iotop`, `iostat`, and `dstat`?
265. How do you identify disk latency and I/O wait time?
266. How do you troubleshoot a Linux server experiencing slow application response times?
267. How do you identify file descriptor exhaustion?
268. What is the purpose of `ulimit`, and how do you configure resource limits?
269. How do you identify open files using `lsof`?
270. How do you troubleshoot a server experiencing high disk I/O but low CPU utilization?
271. How do you use `strace` to troubleshoot a failing Linux application?
272. How do you identify hardware errors and kernel messages using `dmesg`?
273. How do you configure historical system performance monitoring using `sar`?
274. How do you identify whether a performance issue is caused by CPU, memory, disk, or network resources?

## 26. Production Incident Management & Root Cause Analysis

275. A production Linux server is completely unreachable. How would you investigate the issue?
276. A Linux server suddenly becomes very slow during peak traffic. How would you identify the root cause?
277. An application is running, but users cannot access it. What troubleshooting steps would you perform?
278. A production server's root filesystem reaches 100% utilization. How would you handle the incident?
279. A critical application service keeps crashing and restarting. How would you investigate it?
280. A server is experiencing unexpected reboots. How would you identify the reason?
281. A Linux server is running out of memory and processes are getting killed. How would you investigate the incident?
282. SSH access suddenly stops working across multiple production servers. How would you troubleshoot it?
283. An application cannot write files into its configured directory even though the directory exists. How would you investigate?
284. A production server can communicate with internal servers but cannot access external services. How would you troubleshoot it?
285. After a Linux patching activity, multiple services fail to start. How would you investigate and recover the environment?

## 27. Advanced Linux Administration & Team Lead-Level Questions

286. How do Linux namespaces and control groups (cgroups) work?
287. What are Linux capabilities, and how do they differ from traditional root privileges?
288. What is the difference between hard links, symbolic links, and bind mounts in advanced administration?
289. How do you configure resource limits for applications using systemd?
290. What is the purpose of Linux containers, and how does the Linux kernel support container isolation?
291. How do you implement centralized Linux server monitoring and log collection across hundreds of servers?
292. How would you automate Linux user creation, SSH configuration, package installation, and service deployment across multiple servers?
293. How would you design a secure and highly available Linux server infrastructure?
294. How would you plan and execute security patching across production Linux servers with minimal downtime?
295. How would you implement configuration management and prevent configuration drift across Linux environments?
296. How would you investigate a suspected security breach on a production Linux server?
297. How would you design a Linux server backup and disaster recovery strategy?
298. How would you validate backup integrity and perform a complete server recovery?
299. How would you standardize Linux server configurations across development, staging, and production environments?
300. As a Senior DevOps Engineer or Team Lead, how would you prioritize multiple critical Linux production incidents occurring simultaneously?

---

## 📊 Question Bank Summary

| Category | Questions |
|---|---:|
| Navigation | 8 |
| Files & Directories | 12 |
| Viewing Files | 8 |
| Search & File Finding | 10 |
| Permissions & Ownership | 16 |
| System Information | 8 |
| Process Management | 14 |
| Networking & Connectivity | 15 |
| Archiving & Compression | 7 |
| Users & Groups | 16 |
| Package Management | 9 |
| Disk & Storage | 16 |
| Filesystem Management | 12 |
| Service Management | 10 |
| Logs & Log Management | 9 |
| Text Processing | 8 |
| Scheduling & Automation | 8 |
| SSH & Remote Administration | 9 |
| Environment Variables | 3 |
| Shell Scripting | 14 |
| Boot Process | 10 |
| Memory & CPU | 12 |
| Kernel Management | 11 |
| Security & Firewall | 13 |
| Performance Troubleshooting | 14 |
| Production Incidents | 11 |
| Advanced Administration | 15 |
| **Total** | **300** |

## 🎯 Learning Objective

By completing these questions, candidates should be able to prepare for:

- Linux System Administrator interviews.
- Linux Production Support interviews.
- DevOps Engineer interviews.
- Senior DevOps Engineer interviews.
- Cloud and Infrastructure Engineer interviews.
- Linux troubleshooting and administration assessments.
- Technical Lead and scenario-based interviews.

---

**Repository:** DevOps Technical Interview Preparation

**Technology:** Linux Administration

**Experience:** 5 Years

**Level:** Basic to Expert

**Maintained for:** Technical Interview Preparation
