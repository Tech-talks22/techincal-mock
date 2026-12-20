# Performance & Troubleshooting

> GitHub-ready command and real-time practice reference.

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

## Lab record
- Date:
- Linux distribution/version:
- Lab environment:
- Commands practised:
- Expected result:
- Actual result:
- Troubleshooting notes:
- Evidence/screenshot:

## Safety
Practise destructive operations only on disposable VM disks and test accounts. Review command manuals and verify target paths/devices before changes.
