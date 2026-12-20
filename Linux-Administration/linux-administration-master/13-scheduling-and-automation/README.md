# Scheduling & Automation

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| User cron | Create and list user cron jobs | `crontab -e, crontab -l` | Schedule a daily report or cleanup script for a dedicated account. |
| System cron | Configure system cron | `/etc/crontab, /etc/cron.d` | Manage centrally configured scheduled maintenance jobs. |
| Cron troubleshooting | Inspect scheduler logs | `journalctl, grep cron /var/log/syslog` | Investigate why a scheduled backup or report did not run. |
| One-time scheduling | Schedule one-time job | `at, atq, atrm` | Schedule a one-off task during an approved maintenance window. |
| Systemd timers | Inspect timers | `systemctl list-timers, systemctl status` | Schedule a service-based task using systemd timers. |
| Script execution | Run shell scripts | `bash, sh, chmod` | Automate recurring checks such as disk usage and service status. |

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
