# Service Management

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Service status | Check service status | `systemctl status` | Check whether Nginx or an application service is running. |
| Start and stop | Start or stop service | `systemctl start, systemctl stop` | Start after validation or stop during approved maintenance. |
| Restart and reload | Restart or reload service | `systemctl restart, systemctl reload` | Apply configuration using the least disruptive supported operation. |
| Boot enablement | Enable or disable service at boot | `systemctl enable, systemctl disable` | Ensure an approved application starts after reboot. |
| Service inventory | List services | `systemctl list-units --type=service, systemctl list-unit-files` | Review active and enabled services during inventory. |
| Failed services | Identify failed units | `systemctl --failed` | Find services that failed during startup. |
| Unit inspection | Inspect unit definition | `systemctl cat, systemctl show` | Review how a service is configured and which executable it starts. |
| Unit changes | Edit unit override | `systemctl edit, systemctl daemon-reload` | Add an approved override and reload systemd configuration. |
| Service state | Check active and enabled state | `systemctl is-enabled, systemctl is-active` | Verify service state after deployment or reboot. |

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
