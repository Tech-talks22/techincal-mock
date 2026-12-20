# Shell & Environment

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Shell identification | Identify current shell | `echo $SHELL, ps -p $$` | Confirm which shell an automation account uses. |
| Variables | Create and export variables | `VAR=value, export, unset` | Pass application configuration into a deployment process. |
| Environment | Inspect environment variables | `env, printenv` | Troubleshoot missing environment variables. |
| History | Review shell history | `history` | Review commands used in a lab; avoid storing secrets in history. |
| Aliases | Create and remove aliases | `alias, unalias` | Create safe shortcuts for repeated operational commands. |
| Redirection | Redirect output and errors | `>, >>, <, 2>, 2>&1` | Save diagnostic output and errors to an incident evidence file. |
| Pipelines | Pipe command output | `\|, tee` | Filter diagnostic output and save a copy for a ticket. |
| Exit status | Check command success | `$?, exit` | Make a script report failure when a critical command fails. |
| Quoting | Handle spaces and expansion | `single quotes, double quotes, $(command)` | Prevent filenames or variables from breaking scripts. |
| Startup files | Configure shell startup | `.bashrc, .bash_profile, /etc/profile` | Configure PATH and environment for login sessions. |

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
