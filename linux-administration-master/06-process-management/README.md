# Process Management

> GitHub-ready command and real-time practice reference.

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
