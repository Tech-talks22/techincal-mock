# Linux Security

> GitHub-ready command and real-time practice reference.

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
