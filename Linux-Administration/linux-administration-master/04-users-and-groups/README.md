# Users & Groups

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| User account management | User creation | `useradd, adduser, passwd` | Create a named account for a newly joined engineer. |
| User account management | Create home directory | `useradd -m, ls -ld` | Ensure a new account has a home directory for SSH keys. |
| User account management | User deletion | `userdel, userdel -r` | Deprovision an account after access and data-retention checks. |
| User account management | User modification | `usermod, chfn, chsh` | Change login shell or account attributes. |
| User account management | User locking and unlocking | `usermod -L, usermod -U, passwd -l, passwd -u` | Temporarily lock or restore password access after security review. |
| User account management | Password and expiry | `passwd, chage -l, chage -M, chage -E` | Reset a password or configure expiry for a temporary account. |
| Group management | Create, delete and rename groups | `groupadd, groupdel, groupmod` | Create a devops group or rename a project group. |
| Group management | Add and remove group members | `usermod -aG, gpasswd -a, gpasswd -d` | Grant or revoke approved project group membership. |
| Group management | List groups and membership | `groups, getent group` | Verify team group membership. |
| User identification | UID and GID | `id -u, id -g, getent passwd` | Identify numeric ownership during file access troubleshooting. |
| User identification | Primary and secondary groups | `id -gn, id -nG, id -G` | Verify default and supplementary group membership. |
| User identification | Login history | `last, lastlog` | Review recent account activity during an audit. |
| Access management | Sudo privileges | `sudo -l, visudo` | Audit administrative commands an engineer may run. |
| Service accounts | Create system account | `useradd -r, usermod -s` | Create a dedicated non-interactive account for an application. |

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
