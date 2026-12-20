# Log Management

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| System journal | Read system logs | `journalctl` | Investigate system and service events around an incident. |
| Service logs | Filter logs by service | `journalctl -u nginx` | Review one service's logs instead of all system logs. |
| Time filtering | Filter by time window | `journalctl --since, journalctl --until` | Narrow investigation to the incident period. |
| Live journal | Follow new events | `journalctl -f` | Watch service events while testing a fix. |
| Priority filtering | Show errors and warnings | `journalctl -p err, journalctl -p warning` | Find high-priority system messages. |
| Traditional log files | Read /var/log files | `less, tail, grep` | Search authentication, boot or application logs. |
| Authentication logs | Review login and sudo events | `journalctl, /var/log/auth.log, /var/log/secure` | Investigate failed SSH logins; paths vary by distribution. |
| Log rotation | Inspect and test logrotate | `logrotate -d, logrotate -f` | Prevent logs filling disk; force rotation only in a lab or approved window. |
| Audit logs | Search audit events | `ausearch, aureport` | Investigate security events where auditd is configured. |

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
