# Package Management

> GitHub-ready command and real-time practice reference.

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
