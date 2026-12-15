# 🐧 Linux Administration – Advanced Technical Interview Questions

![Linux](https://img.shields.io/badge/Linux-Advanced_Administration-FCC624?logo=linux&logoColor=black)
![Level](https://img.shields.io/badge/Level-Advanced_to_Expert-red)
![Experience](https://img.shields.io/badge/Experience-5%2B_Years-green)
![Role](https://img.shields.io/badge/Role-Senior_DevOps_Engineer-orange)
![Questions](https://img.shields.io/badge/Questions-250-purple)

## 📌 About This Repository

An advanced-level Linux Administration technical interview question bank designed for professionals with 5+ years of experience preparing for Senior DevOps Engineer, Linux Administrator, Infrastructure Engineer, and Technical Lead positions.

This question bank focuses on:

- Advanced Linux internals and kernel architecture.
- Production server administration.
- Advanced networking and connectivity troubleshooting.
- LVM, storage, filesystem and disk recovery.
- CPU, memory and performance optimization.
- Linux security, hardening and auditing.
- Advanced systemd and service management.
- Shell scripting and automation.
- Container-level Linux internals.
- Real-time production incidents.
- Root Cause Analysis (RCA).
- Infrastructure design and Team Lead decisions.

**Difficulty:** Advanced | Expert | Production-Level

**Format:** Technical Questions Only – No Answers.

---

## 📚 Table of Contents

1. [Advanced Linux Internals](#1-advanced-linux-internals)
2. [Kernel Architecture & Troubleshooting](#2-kernel-architecture--troubleshooting)
3. [Advanced Process Management](#3-advanced-process-management)
4. [Advanced Memory Management](#4-advanced-memory-management)
5. [Advanced CPU & Performance Analysis](#5-advanced-cpu--performance-analysis)
6. [Advanced Disk & Storage Troubleshooting](#6-advanced-disk--storage-troubleshooting)
7. [Advanced LVM Administration](#7-advanced-lvm-administration)
8. [Advanced Filesystem Troubleshooting](#8-advanced-filesystem-troubleshooting)
9. [Advanced Linux Networking](#9-advanced-linux-networking)
10. [TCP/IP Troubleshooting](#10-tcpip-troubleshooting)
11. [Advanced DNS Troubleshooting](#11-advanced-dns-troubleshooting)
12. [Advanced SSH & Remote Access Security](#12-advanced-ssh--remote-access-security)
13. [Advanced systemd Administration](#13-advanced-systemd-administration)
14. [Advanced Logging & Auditing](#14-advanced-logging--auditing)
15. [Advanced Linux Security](#15-advanced-linux-security)
16. [SELinux & AppArmor Troubleshooting](#16-selinux--apparmor-troubleshooting)
17. [Advanced Firewall Management](#17-advanced-firewall-management)
18. [Advanced Shell Scripting](#18-advanced-shell-scripting)
19. [Linux Automation & Configuration Management](#19-linux-automation--configuration-management)
20. [Advanced File Descriptors & I/O](#20-advanced-file-descriptors--io)
21. [Linux Boot & Recovery](#21-linux-boot--recovery)
22. [Advanced Resource Management](#22-advanced-resource-management)
23. [Container & Linux Namespace Internals](#23-container--linux-namespace-internals)
24. [Production Monitoring & Observability](#24-production-monitoring--observability)
25. [Production Troubleshooting Scenarios](#25-production-troubleshooting-scenarios)
26. [Advanced Incident Management & RCA](#26-advanced-incident-management--rca)
27. [Senior DevOps Engineer & Team Lead Scenarios](#27-senior-devops-engineer--team-lead-scenarios)

---

## 1. Advanced Linux Internals

1. Explain the complete Linux architecture from user space to kernel space.
2. What happens internally when a user executes a Linux command?
3. Explain the complete lifecycle of a Linux process.
4. What happens internally when a process executes the `fork()` system call?
5. What is Copy-on-Write (COW), and how does Linux implement it?
6. What is the difference between `fork()`, `exec()`, and `clone()`?
7. What happens internally when a process executes a system call?
8. What is the difference between a system call, library call, and shell command?
9. Explain the Linux Virtual File System (VFS) architecture.
10. How does Linux manage file metadata using inodes?
11. What happens internally when a file is deleted but a process still has it open?
12. What is the difference between a file descriptor and an inode?
13. Explain hard links, symbolic links, and bind mounts from a kernel perspective.
14. What is the purpose of the `/proc` and `/sys` virtual filesystems?
15. How does Linux handle context switching between processes?
16. What are kernel threads, and how are they different from user processes?
17. Explain the difference between monolithic and microkernel architectures.
18. What are Linux kernel modules, and how are they loaded dynamically?
19. What happens internally when Linux executes the `mount` system call?
20. How does Linux handle signals between processes?

## 2. Kernel Architecture & Troubleshooting

21. How do you investigate a Linux kernel panic in a production environment?
22. How do you identify whether a kernel panic is caused by hardware, drivers, or kernel bugs?
23. How do you analyze kernel crash dumps using `kdump` and `crash`?
24. What is the difference between a soft lockup and a hard lockup?
25. What is a kernel oops, and how does it differ from a kernel panic?
26. How do you investigate kernel messages related to memory allocation failures?
27. How do you identify kernel module dependency issues?
28. How do you troubleshoot a kernel module that fails to load?
29. What is the purpose of Dynamic Kernel Module Support (DKMS)?
30. How do you upgrade a production kernel and maintain a rollback strategy?
31. What is the difference between kernel runtime parameters and boot-time kernel parameters?
32. How do you identify kernel parameters affecting network and memory performance?
33. How do you investigate hardware-related kernel errors using `dmesg`?
34. How do you troubleshoot a server that boots with an older kernel after a kernel upgrade?

## 3. Advanced Process Management

35. Explain Linux process states, including running, sleeping, uninterruptible sleep, stopped, and zombie.
36. What does process state `D` indicate, and why can such processes be difficult to terminate?
37. How do you investigate a process stuck in uninterruptible sleep?
38. How do you identify parent-child process relationships?
39. How do you investigate a process continuously creating child processes?
40. What is a fork bomb, and how do you protect a production server against it?
41. How do you investigate process resource exhaustion?
42. What is the difference between a daemon, service, and background process?
43. How do you identify processes holding deleted files?
44. How do you troubleshoot a process that cannot be terminated even with SIGKILL?
45. How do you identify thread-level CPU consumption within a process?
46. How do you investigate a process that consumes CPU but produces no application output?
47. How do you trace system calls made by a process using `strace`?
48. How do you analyze process scheduling behavior using `pidstat`?

## 4. Advanced Memory Management

49. Explain how Linux virtual memory management works.
50. What is the difference between virtual memory, physical memory, and swap?
51. Explain page tables, page faults, and memory mapping.
52. What is the difference between minor and major page faults?
53. What is memory overcommitment in Linux?
54. What is the purpose of `/proc/sys/vm/overcommit_memory`?
55. How does the Linux OOM Killer select processes?
56. How do you analyze OOM Killer events from kernel logs?
57. What is the difference between anonymous memory and file-backed memory?
58. How does Linux page cache affect memory utilization?
59. What is memory fragmentation, and how does it affect system performance?
60. What are huge pages, and when would you use them?
61. What is Transparent Huge Pages (THP), and how does it affect workloads?
62. How do you investigate continuously increasing memory usage in a production process?
63. How do you distinguish a memory leak from normal page-cache growth?
64. What is NUMA architecture, and how does it affect memory allocation?
65. How do you investigate NUMA-related performance problems?
66. What is memory pressure, and how can you monitor it using PSI?

## 5. Advanced CPU & Performance Analysis

67. Explain Linux CPU scheduling and the Completely Fair Scheduler (CFS).
68. What is the difference between CPU utilization, load average, and CPU pressure?
69. How do you identify CPU saturation in a multi-core Linux server?
70. What is CPU steal time, and how does it affect virtual machines?
71. What is CPU affinity, and how do you configure it?
72. What are `taskset`, `chrt`, and `nice` used for?
73. What is the difference between normal, real-time, and deadline scheduling policies?
74. How do you investigate high system CPU usage compared to user CPU usage?
75. How do you identify excessive context switching?
76. What is CPU throttling, and how can you detect it?
77. How do you investigate performance issues caused by NUMA imbalance?
78. What is CPU isolation, and when would you use it?
79. How do you profile CPU-intensive applications using `perf`?
80. How do you identify CPU pressure using Linux PSI metrics?

## 6. Advanced Disk & Storage Troubleshooting

81. How do you investigate a disk showing 100% utilization while throughput remains low?
82. What is the difference between disk utilization, IOPS, throughput, and latency?
83. How do you identify storage bottlenecks using `iostat -x`?
84. What is the difference between synchronous and asynchronous disk I/O?
85. Explain buffered I/O and direct I/O.
86. What is write caching, and how can it affect data durability?
87. What happens when a disk becomes read-only unexpectedly?
88. How do you investigate disk errors reported by the kernel?
89. How do you identify disk health using SMART tools?
90. How do you troubleshoot a disk that is visible in `lsblk` but cannot be mounted?
91. What is multipath storage, and why is it used in enterprise Linux environments?
92. How do you investigate multipath device failures?
93. How do you troubleshoot storage latency affecting application response times?
94. How do you recover a server when a critical data disk becomes unavailable?

## 7. Advanced LVM Administration

95. Explain the complete LVM architecture and the relationship between PV, VG, and LV.
96. How do you extend an LVM volume when the underlying disk is expanded?
97. How do you add a new physical disk to an existing Volume Group?
98. How do you migrate data between physical volumes using `pvmove`?
99. How do you remove a failed physical volume from a Volume Group?
100. What is an LVM snapshot, and how is it used for backups?
101. What are the limitations of LVM snapshots?
102. How do you monitor LVM snapshot utilization?
103. What happens when an LVM snapshot becomes full?
104. How do you recover an LVM configuration after metadata corruption?
105. How do you use LVM metadata backups during storage recovery?
106. How do you extend a logical volume and filesystem online?
107. What precautions should you take before reducing an LVM volume?
108. How do you troubleshoot an LVM volume that is active but unavailable to applications?

## 8. Advanced Filesystem Troubleshooting

109. Explain the internal structure of an ext4 filesystem.
110. What is the difference between ext4 journaling modes?
111. How does XFS handle metadata journaling?
112. What is the difference between metadata journaling and data journaling?
113. How do you troubleshoot inode exhaustion when disk space is still available?
114. What happens when a filesystem runs out of inodes?
115. How do you investigate filesystem corruption?
116. What is the difference between online and offline filesystem repair?
117. Why should XFS filesystem repair be performed with `xfs_repair` instead of `fsck`?
118. What is filesystem fragmentation, and how does it affect performance?
119. What are mount namespaces, and how do they affect filesystem visibility?
120. How do you investigate stale NFS mounts?
121. How do you troubleshoot an NFS mount that becomes unresponsive?
122. What is the difference between NFS hard and soft mount options?
123. How do you investigate filesystem latency caused by remote storage?

## 9. Advanced Linux Networking

124. Explain the Linux networking stack from the application layer to the network interface.
125. What happens internally when an application sends a TCP packet?
126. What is the purpose of the Linux routing table?
127. How does Linux select a route when multiple routes are available?
128. What is policy-based routing, and how do you configure it?
129. What are network namespaces, and how do they isolate network resources?
130. What is a Linux bridge, and how does it forward packets?
131. Explain VLAN tagging and VLAN configuration in Linux.
132. What is NIC bonding, and what are its different modes?
133. What is the difference between NIC bonding and network teaming?
134. What is the purpose of `ethtool`?
135. How do you troubleshoot network interface flapping?
136. What is MTU, and how can an MTU mismatch affect communication?
137. What is Jumbo Frame configuration, and when is it useful?
138. How do you investigate packet drops using `ip -s link`?
139. What is TCP connection tracking, and how does Linux implement it?
140. How do you investigate network packet loss using `tcpdump`?
141. How do you troubleshoot asymmetric routing in Linux?
142. What is Reverse Path Filtering, and how does it affect network connectivity?

## 10. TCP/IP Troubleshooting

143. Explain the TCP three-way handshake.
144. What happens during TCP connection termination?
145. What is the difference between TIME_WAIT, CLOSE_WAIT, and FIN_WAIT states?
146. How do you investigate a large number of CLOSE_WAIT connections?
147. How do you troubleshoot TCP connection timeouts?
148. What causes TCP retransmissions?
149. How do you investigate duplicate ACKs and packet retransmissions?
150. What is the TCP backlog queue?
151. What is the difference between SYN backlog and accept queue?
152. How do you troubleshoot SYN flood conditions?
153. What is TCP window scaling?
154. What is the purpose of TCP keepalive?
155. How do you investigate connection resets between application servers?
156. What happens when a Linux server runs out of ephemeral ports?
157. How do you investigate TCP performance degradation under heavy traffic?

## 11. Advanced DNS Troubleshooting

158. Explain the complete DNS resolution process in Linux.
159. What is the difference between recursive and iterative DNS queries?
160. What is the difference between authoritative and caching DNS servers?
161. How do you troubleshoot intermittent DNS resolution failures?
162. What is DNS caching, and how does Linux manage resolver caching?
163. What is the difference between `/etc/resolv.conf`, `/etc/hosts`, and `/etc/nsswitch.conf`?
164. How do you investigate DNS resolution delays using `dig`?
165. What is the purpose of DNS search domains?
166. How do you troubleshoot DNS resolution differences between two Linux servers?
167. What is reverse DNS lookup, and why is it important?
168. How do you investigate DNS SERVFAIL and NXDOMAIN responses?

## 12. Advanced SSH & Remote Access Security

169. Explain SSH key-based authentication internally.
170. What happens during SSH host key verification?
171. How do you investigate SSH authentication failures using verbose debugging?
172. How do you configure SSH access restrictions for specific users and groups?
173. What is SSH agent forwarding, and what are its security risks?
174. What is SSH tunneling, and how do you configure local and remote port forwarding?
175. What is the difference between local, remote, and dynamic SSH forwarding?
176. How do you troubleshoot SSH connections that hang after successful authentication?
177. How do you investigate SSH brute-force attempts?
178. How do you implement secure SSH access across hundreds of production servers?

## 13. Advanced systemd Administration

179. Explain the systemd boot and service dependency model.
180. What is the difference between `Requires`, `Wants`, `After`, and `Before`?
181. How do you configure service dependencies using systemd?
182. How do you configure resource limits using systemd service properties?
183. What is the difference between `Type=simple`, `Type=forking`, and `Type=notify`?
184. How do you configure restart policies using `RestartSec` and `StartLimitIntervalSec`?
185. How do you troubleshoot a service that repeatedly enters a failed state?
186. How do you configure service sandboxing using systemd security directives?
187. What is the difference between system-level and user-level systemd services?
188. How do you investigate systemd startup delays using `systemd-analyze`?
189. How do you create and manage systemd timers for production automation?

## 14. Advanced Logging & Auditing

190. Explain the Linux logging architecture.
191. What is the difference between journald and rsyslog?
192. How do you forward Linux system logs to a centralized logging server?
193. How do you troubleshoot missing or delayed logs in journald?
194. How do you configure persistent journald storage?
195. What is the purpose of log rotation compression and retention policies?
196. How do you investigate logs when a process is terminated unexpectedly?
197. What is Linux Audit Framework, and how does `auditd` work?
198. How do you audit file access and modification activities?
199. How do you investigate unauthorized changes to critical configuration files?
200. How do you implement centralized log retention and auditing across multiple servers?

## 15. Advanced Linux Security

201. Explain Linux privilege escalation and common attack vectors.
202. What are Linux capabilities, and how do you inspect them?
203. What is the difference between SUID binaries and Linux capabilities?
204. How do you identify potentially dangerous SUID and SGID files?
205. How do you investigate unauthorized modifications to `/etc/passwd` and `/etc/shadow`?
206. How do you implement least-privilege access on production Linux servers?
207. What is file integrity monitoring, and how would you implement it?
208. How do you investigate suspicious processes running with root privileges?
209. How do you secure Linux servers against brute-force attacks?
210. How do you implement secure password and account policies?
211. How do you investigate suspicious outbound network connections?
212. How do you perform a security audit of a Linux production server?
213. How do you investigate a suspected rootkit infection?
214. What is the Linux Security Modules (LSM) framework?

## 16. SELinux & AppArmor Troubleshooting

215. Explain SELinux labels, contexts, and policy enforcement.
216. What is the difference between SELinux DAC and MAC?
217. How do you troubleshoot SELinux denials using audit logs?
218. What are SELinux booleans, and how do you manage them?
219. What is the purpose of `restorecon`, `semanage`, and `chcon`?
220. How do you configure persistent SELinux file contexts?
221. What happens when SELinux contexts are incorrect after application deployment?
222. How do you troubleshoot an application that works in permissive mode but fails in enforcing mode?
223. Explain AppArmor profiles and enforcement modes.
224. How do you investigate AppArmor profile violations?

## 17. Advanced Firewall Management

225. Explain the architecture of nftables and its relationship with netfilter.
226. What is the difference between INPUT, OUTPUT, and FORWARD chains?
227. What is connection tracking in netfilter?
228. How do you implement NAT and port forwarding in Linux?
229. What is the difference between SNAT and DNAT?
230. How do you troubleshoot firewall rules that unexpectedly block application traffic?
231. How do you identify which firewall rule is dropping packets?
232. How do you configure persistent firewall rules?
233. How do you implement firewall rules for multiple application environments?
234. How do you investigate asymmetric traffic caused by firewall configuration?

## 18. Advanced Shell Scripting

235. How do you implement robust error handling using `set -euo pipefail`?
236. What are shell traps, and how do you use `trap` for cleanup operations?
237. How do you implement logging and debugging in production shell scripts?
238. How do you prevent multiple instances of the same script from running simultaneously?
239. How do you implement file locking using `flock`?
240. How do you handle signals such as SIGTERM and SIGINT in shell scripts?
241. How do you validate command-line arguments in a production script?
242. How do you process large files efficiently without loading them entirely into memory?
243. How do you implement parallel execution in Bash?
244. How do you manage background processes and collect their exit codes?
245. How do you implement retry logic with exponential backoff?
246. How do you safely handle filenames containing spaces and special characters?
247. How do you create an automated disk cleanup script with logging and validation?
248. How do you write a script that monitors service health and sends alerts?
249. How do you test and validate shell scripts before production deployment?

## 19. Linux Automation & Configuration Management

250. How would you automate Linux server provisioning across multiple environments?
251. How do you implement configuration management using Ansible?
252. What is configuration drift, and how do you detect it?
253. How do you implement idempotent Linux administration tasks?
254. How do you automate package patching across hundreds of Linux servers?
255. How do you implement automated user and group management?
256. How do you securely distribute SSH keys across Linux servers?
257. How do you automate service deployment and configuration validation?
258. How do you implement automated pre-patching and post-patching health checks?
259. How do you design automated rollback for failed Linux configuration changes?

## 20. Advanced File Descriptors & I/O

260. What are file descriptors 0, 1, and 2?
261. What is the maximum number of file descriptors a process can open?
262. How do you troubleshoot `Too many open files` errors?
263. What is the difference between soft and hard file descriptor limits?
264. How do you identify processes holding deleted files open?
265. What happens when a file descriptor limit is exhausted?
266. How do you investigate file descriptor leaks?
267. What is the difference between blocking and non-blocking I/O?
268. How do `select`, `poll`, and `epoll` differ?
269. How do you investigate I/O wait caused by application workloads?

## 21. Linux Boot & Recovery

270. How do you recover a Linux server after GRUB configuration corruption?
271. How do you troubleshoot an initramfs-related boot failure?
272. How do you recover a server that cannot mount its root filesystem?
273. How do you recover a system after an incorrect kernel parameter is applied?
274. How do you troubleshoot a server that repeatedly enters emergency mode?
275. How do you recover a Linux server using rescue mode?
276. How do you recover an LVM-based system when the root logical volume is not activated?
277. How do you investigate boot failures after filesystem changes?
278. How do you recover a server after an unsuccessful kernel upgrade?

## 22. Advanced Resource Management

279. Explain Linux cgroups v1 and cgroups v2.
280. How do you configure CPU and memory limits using cgroups?
281. What is CPU throttling in cgroups?
282. How do you investigate memory pressure caused by cgroup limits?
283. What is the purpose of systemd slices and scopes?
284. How do you isolate application workloads using systemd resource controls?
285. What is Pressure Stall Information (PSI), and how do you use it?
286. How do you configure process limits using PAM and `/etc/security/limits.conf`?

## 23. Container & Linux Namespace Internals

287. Explain how Linux namespaces provide process isolation.
288. What is the difference between PID, mount, network, IPC, UTS, and user namespaces?
289. How do containers use Linux cgroups for resource management?
290. What is the purpose of `chroot`, and how is it different from containers?
291. What are overlay filesystems, and how are they used by container runtimes?
292. What is the difference between privileged and unprivileged containers?
293. How do Linux capabilities improve container security?
294. How do you troubleshoot network connectivity between Linux containers?
295. How do you investigate container resource exhaustion at the host level?

## 24. Production Monitoring & Observability

296. How would you design centralized monitoring for 500 Linux servers?
297. How do you monitor CPU, memory, disk, and network metrics using Prometheus Node Exporter?
298. How do you identify Linux server performance anomalies using Grafana dashboards?
299. How do you correlate application logs, system logs, and infrastructure metrics during an incident?
300. How do you configure alerts for disk utilization, inode exhaustion, CPU saturation, and memory pressure?
301. How do you identify whether an application issue is caused by infrastructure or application-level problems?
302. How do you monitor Linux service availability across multiple data centers?
303. How do you implement log-based alerting for critical Linux system events?
304. How do you identify intermittent infrastructure issues using historical performance metrics?

## 25. Production Troubleshooting Scenarios

305. A production server shows 100% CPU utilization, but no single process appears to consume significant CPU. How would you investigate?
306. A Linux server has 80% memory utilization, but application processes are not consuming the expected amount of memory. How would you investigate?
307. The root filesystem shows 100% utilization, but `du -sh /*` does not account for the full disk usage. What would you investigate?
308. A disk has available capacity, but applications cannot create new files. How would you troubleshoot it?
309. A production application is stuck, and its process state shows `D`. How would you investigate?
310. A service is listening on port 443 locally, but external clients cannot connect. How would you troubleshoot the complete network path?
311. Two Linux servers can communicate with each other intermittently, but packet loss occurs during peak traffic. How would you investigate?
312. A production server experiences high load average even though CPU utilization is low. What would you investigate?
313. An application becomes slow after a storage expansion operation. How would you identify the cause?
314. A server experiences frequent OOM Killer events even after increasing swap space. How would you investigate?
315. An application reports `Too many open files`, but the server has sufficient CPU and memory. How would you troubleshoot it?
316. A Linux server reboots automatically every night without any planned maintenance. How would you identify the root cause?
317. After a firewall configuration change, application-to-database connectivity stops working. How would you investigate?
318. A Linux server cannot resolve internal DNS records, but external DNS resolution works. How would you troubleshoot it?
319. After a kernel upgrade, network interfaces are missing. How would you investigate and recover?
320. An NFS-mounted directory becomes unresponsive, causing multiple application processes to enter `D` state. How would you handle the incident?
321. A production server reports high disk I/O wait, but storage utilization appears normal. How would you investigate?
322. An application works correctly after manual startup but fails when started through systemd. What would you investigate?
323. After a Linux patching activity, SSH access is unavailable across multiple servers. How would you recover access?
324. A server has enough free memory, but a process cannot allocate additional memory. What kernel and resource limits would you investigate?

## 26. Advanced Incident Management & RCA

325. How do you perform a technical Root Cause Analysis for a production Linux outage?
326. What is the difference between an immediate cause, contributing factor, and root cause?
327. How do you collect volatile evidence during a suspected Linux security incident?
328. How do you investigate recurring server crashes when no obvious errors appear in application logs?
329. How do you identify whether an incident was caused by a recent configuration change?
330. How do you correlate kernel logs, systemd logs, application logs, and monitoring metrics?
331. How do you establish a timeline of events during a production incident?
332. How do you implement corrective and preventive actions after a Linux infrastructure incident?
333. How do you prioritize service restoration versus detailed root-cause investigation?
334. How do you prepare a production incident report for technical and management teams?

## 27. Senior DevOps Engineer & Team Lead Scenarios

335. How would you design a standardized Linux operating system baseline for hundreds of production servers?
336. How would you plan zero-downtime Linux kernel and security patching across critical infrastructure?
337. How would you design high availability for Linux-based application servers?
338. How would you build a disaster recovery strategy for critical Linux infrastructure?
339. How would you design backup policies for application data, system configurations, and databases?
340. How would you implement centralized identity and access management for Linux servers?
341. How would you enforce security compliance across development, staging, and production Linux environments?
342. How would you design a Linux infrastructure monitoring and alerting strategy that reduces false positives?
343. How would you decide between vertical scaling and horizontal scaling for Linux workloads?
344. How would you plan a Linux server migration from on-premises infrastructure to cloud infrastructure?
345. How would you standardize Linux troubleshooting procedures across an infrastructure support team?
346. How would you manage multiple critical production incidents affecting different application teams?
347. How would you review a junior engineer's proposed Linux production fix before approving implementation?
348. How would you implement change management and rollback procedures for critical Linux configuration changes?
349. How would you reduce recurring Linux production incidents through automation and preventive maintenance?
350. How would you measure Linux infrastructure reliability using availability, MTTR, MTBF, and incident trends?

---

## 📊 Advanced Question Bank Summary

| Category | Questions |
|---|---:|
| Advanced Linux Internals | 20 |
| Kernel Architecture | 14 |
| Process Management | 14 |
| Memory Management | 18 |
| CPU & Performance | 14 |
| Disk & Storage | 14 |
| LVM Administration | 14 |
| Filesystem Troubleshooting | 15 |
| Advanced Networking | 19 |
| TCP/IP Troubleshooting | 15 |
| DNS Troubleshooting | 11 |
| SSH Security | 10 |
| systemd Administration | 11 |
| Logging & Auditing | 11 |
| Linux Security | 14 |
| SELinux & AppArmor | 10 |
| Firewall Management | 10 |
| Shell Scripting | 15 |
| Automation | 10 |
| File Descriptors & I/O | 10 |
| Boot & Recovery | 9 |
| Resource Management | 8 |
| Container Internals | 9 |
| Monitoring & Observability | 9 |
| Production Troubleshooting | 20 |
| Incident Management & RCA | 10 |
| Team Lead Scenarios | 16 |
| **Total** | **350** |

---

## 🎯 Interview Preparation Goals

By completing this advanced question bank, candidates should be prepared for:

- Senior Linux Administrator interviews.
- Senior DevOps Engineer interviews.
- Production Infrastructure Engineer interviews.
- Cloud Infrastructure Engineer interviews.
- Linux Performance Engineer interviews.
- Site Reliability Engineer (SRE) interviews.
- Technical Lead interviews.
- Advanced Linux production troubleshooting rounds.

## 📌 Repository Structure

```text
DevOps-Technical-Interview-Preparation/
│
├── Linux-Administration/
│   ├── Linux-Basic-Interview-Questions.md
│   ├── Linux-Advanced-Interview-Questions.md
│   ├── Linux-Production-Troubleshooting.md
│   ├── Linux-Scenario-Based-Questions.md
│   ├── Linux-Command-Based-Questions.md
│   ├── Linux-Shell-Scripting-Questions.md
│   └── Linux-Security-Interview-Questions.md
│
└── README.md
```

---

**Technology:** Linux Administration

**Experience:** 5+ Years

**Difficulty:** Advanced to Expert

**Role:** Senior DevOps Engineer / Team Lead

**Question Bank:** Advanced Technical Mock Interview

**Format:** GitHub Markdown – Questions Only
