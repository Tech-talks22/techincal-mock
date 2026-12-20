# System Information

> GitHub-ready command and real-time practice reference.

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
