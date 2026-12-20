# Files & Directories

> GitHub-ready command and real-time practice reference.

| Concept | Sub-Concept | Related Commands | Real-Time Use Case / Practice |
|---|---|---|---|
| Directory navigation | Current directory | `pwd` | Confirm location before running a deployment script. |
| Directory navigation | Change directory | `cd, cd .., cd ~, cd -` | Navigate between application, configuration and log folders. |
| File listing | List files and hidden files | `ls, ls -l, ls -la, ls -lh` | Check config file existence, ownership and size. |
| File creation | Create files | `touch` | Create a placeholder config or test file. |
| Directory creation | Create directories | `mkdir, mkdir -p` | Create nested release directories under /opt/app. |
| File copy | Copy files and directories | `cp, cp -r, cp -a` | Back up a config before a change or stage deployment artifacts. |
| Move and rename | Move or rename files | `mv` | Move a release artifact or preserve the previous config. |
| File removal | Remove files and directories | `rm, rmdir` | Remove approved temporary files after verifying the exact path. |
| File type | Identify file type | `file` | Identify whether an uploaded artifact is a script, archive or binary. |
| Metadata | Inspect metadata | `stat` | Check ownership, permissions, size and modification time. |
| Links | Create symbolic and hard links | `ln, ln -s, readlink` | Point /opt/app/current to the active release for controlled rollback. |
| Directory size | Check directory size | `du, du -sh` | Find which application directory consumes storage. |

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
