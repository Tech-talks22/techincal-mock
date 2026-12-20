# Permissions & Ownership

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Basic permissions | Read, write and execute | `chmod, ls -l` | Give an application account minimum access to a config or script. |
| Numeric permissions | Set octal permissions | `chmod 644, chmod 755` | Apply approved file and directory permission patterns. |
| Symbolic permissions | Change individual permissions | `chmod u+x, chmod g-w, chmod o-r` | Give execute permission to a deployment script only where needed. |
| Ownership | Change file owner | `chown` | Assign application files to the service account. |
| Group ownership | Change group owner | `chgrp` | Set a shared project directory to the approved team group. |
| Recursive ownership | Change ownership recursively | `chown -R, chmod -R` | Correct a lab release tree after checking the exact target. |
| Default permissions | Configure umask | `umask` | Ensure new files follow the team's default access policy. |
| Special permissions | setuid, setgid and sticky bit | `chmod, ls -l` | Enable group inheritance or protect a shared temporary directory. |
| ACL | View and set access control lists | `getfacl, setfacl` | Give one named engineer access without changing whole-group permissions. |
| SELinux | Inspect and restore contexts | `getenforce, sestatus, ls -Z, restorecon, semanage` | Investigate access denial despite apparently correct Unix permissions. |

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
