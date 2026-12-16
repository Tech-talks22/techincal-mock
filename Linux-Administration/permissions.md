# Linux File & Directory Permissions – Complete Guide

## 1. Introduction to Linux Permissions

Linux permissions define who can read, write, and execute files and directories.

Permissions are an important part of Linux security because they control access to system files, application files, configuration files, and directories.

In Linux, permissions are assigned to three categories:

1. Owner (User)
2. Group
3. Others

### Why Do We Use Linux Permissions?

- To protect sensitive files.
- To prevent unauthorized modifications.
- To control user access.
- To secure application configuration files.
- To manage shared directories.
- To implement production server security.
- To control access between different users and groups.

---

## 2. Basic Linux Permission Concepts

Linux has three basic permissions.

| Permission | Symbol | Numeric | Meaning |
|---|---|---:|---|
| Read | `r` | 4 | Read file content / list directory entries |
| Write | `w` | 2 | Modify file content / create or delete directory entries |
| Execute | `x` | 1 | Execute a file / access a directory |

### Three Types of Users

| User | Symbol | Meaning |
|---|---|---|
| Owner | `u` | File owner |
| Group | `g` | Members of the file's group |
| Others | `o` | Everyone else |
| All | `a` | Owner + Group + Others |

### Understanding File Permissions

Example:

```bash
-rwxr-xr-- 1 root root 100 Dec 16 file.txt
```

Permission breakdown:

```text
-   rwx   r-x   r--
|    |     |     |
|    |     |     └── Others
|    |     └──────── Group
|    └────────────── Owner
└─────────────────── File type
```

| Part | Meaning |
|---|---|
| `-` | Regular file |
| `rwx` | Owner permissions |
| `r-x` | Group permissions |
| `r--` | Others permissions |

### Common File Type Symbols

| Symbol | File Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe |
| `s` | Socket |

---

## 3. Permission Viewing Commands

These commands help administrators inspect file and directory permissions.

### Important Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `ls -l` | View file permissions |
| 2 | `ls -la` | View hidden files and permissions |
| 3 | `ls -ld directory` | View directory's own permissions |
| 4 | `stat file.txt` | Display detailed permission information |
| 5 | `stat -c "%a %n" file.txt` | Display numeric permissions |
| 6 | `namei -l /path/to/file` | View permissions of every path component |
| 7 | `getfacl file.txt` | View ACL permissions |
| 8 | `getfacl directory` | View directory ACL |

### Practical Examples

**1. View file permissions**

```bash
ls -l file.txt
```

**2. View hidden file permissions**

```bash
ls -la
```

**3. View directory permissions**

```bash
ls -ld company/
```

**4. View detailed permission information**

```bash
stat file.txt
```

**5. View numeric permissions**

```bash
stat -c "%a %n" file.txt
```

Example output:

```text
644 file.txt
```

**6. View permissions of every directory in a path**

```bash
namei -l /home/ravi/project/app.txt
```

**7. View ACL permissions**

```bash
getfacl file.txt
```

### Important Difference: ls -l vs ls -ld

| Command | Purpose |
|---|---|
| `ls -l directory/` | Lists directory contents |
| `ls -ld directory/` | Displays permissions of the directory itself |

---

## 4. chmod – Permission Modification

`chmod` means Change Mode.

It is used to add, remove, or modify file and directory permissions.

There are two main methods:

1. Numeric method
2. Symbolic method

### A. Numeric Method

Numeric permissions use these values:

| Permission | Value |
|---|---:|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

Calculate permissions by adding the required values.

Example:

```text
rwx = 4 + 2 + 1 = 7
r-x = 4 + 0 + 1 = 5
r-- = 4 + 0 + 0 = 4
rw- = 4 + 2 + 0 = 6
```

### Important chmod Numeric Commands

| No. | Command | Permission |
|---|---|---|
| 1 | `chmod 777 file.txt` | Everyone gets rwx |
| 2 | `chmod 755 file.txt` | Owner rwx, group r-x, others r-x |
| 3 | `chmod 644 file.txt` | Owner rw-, group r--, others r-- |
| 4 | `chmod 700 file.txt` | Owner only gets rwx |
| 5 | `chmod 600 file.txt` | Owner only gets rw- |
| 6 | `chmod 750 file.txt` | Owner rwx, group r-x, others none |
| 7 | `chmod 400 file.txt` | Owner read only |
| 8 | `chmod 444 file.txt` | Everyone read only |
| 9 | `chmod 000 file.txt` | No permissions for anyone |

### Practical Examples

**Give full permissions to everyone**

```bash
chmod 777 file.txt
```

**Give 755 permissions**

```bash
chmod 755 script.sh
```

**Give 644 permissions**

```bash
chmod 644 config.txt
```

**Give only owner read and write permissions**

```bash
chmod 600 secret.txt
```

**Give owner full access and group read/execute**

```bash
chmod 750 application/
```

### Understanding 755

```text
755 = 7 5 5

Owner  = 7 = rwx
Group  = 5 = r-x
Others = 5 = r-x
```

### Understanding 644

```text
644 = 6 4 4

Owner  = 6 = rw-
Group  = 4 = r--
Others = 4 = r--
```

### B. Symbolic Method

Symbolic permissions use:

| Symbol | Meaning |
|---|---|
| `u` | User / Owner |
| `g` | Group |
| `o` | Others |
| `a` | All |
| `+` | Add permission |
| `-` | Remove permission |
| `=` | Set exact permission |

### Important Symbolic Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `chmod u+x file.txt` | Add owner execute |
| 2 | `chmod g+w file.txt` | Add group write |
| 3 | `chmod o+r file.txt` | Add others read |
| 4 | `chmod a+x file.txt` | Add execute to everyone |
| 5 | `chmod u-w file.txt` | Remove owner write |
| 6 | `chmod g-r file.txt` | Remove group read |
| 7 | `chmod o-x file.txt` | Remove others execute |
| 8 | `chmod u=rwx file.txt` | Set owner permissions |
| 9 | `chmod g=rx file.txt` | Set group permissions |
| 10 | `chmod a=r file.txt` | Set everyone read-only |

### Practical Examples

Add execute permission to owner:

```bash
chmod u+x script.sh
```

Remove write permission from group:

```bash
chmod g-w file.txt
```

Give read permission to everyone:

```bash
chmod a+r file.txt
```

Remove execute permission from others:

```bash
chmod o-x script.sh
```

Set owner permissions exactly:

```bash
chmod u=rw file.txt
```

Set group permissions exactly:

```bash
chmod g=rx file.txt
```

Modify multiple permissions together:

```bash
chmod u+x,g+r,o-r file.txt
```

### C. Recursive Permissions

Recursive permissions apply changes to directories and their contents.

| No. | Command | Purpose |
|---|---|---|
| 1 | `chmod -R 755 company/` | Apply 755 recursively |
| 2 | `chmod -R 644 files/` | Apply 644 recursively |
| 3 | `chmod -R u+rwX company/` | Add owner read/write and conditional execute |
| 4 | `chmod -R g+rX company/` | Add group read and conditional execute |

Examples:

```bash
chmod -R 755 company/
```

```bash
chmod -R u+rwX company/
```

**Important:** `-R` means recursive.

Be careful with recursive permissions. Applying `755` to every file can make configuration files and scripts executable unnecessarily.

For mixed directory and file permissions, use:

```bash
find company/ -type d -exec chmod 755 {} \;
find company/ -type f -exec chmod 644 {} \;
```

---

## 5. chown – Ownership Modification

`chown` means Change Owner.

It is used to change the owner and optionally the group of a file or directory.

### Important chown Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `chown ravi file.txt` | Change owner |
| 2 | `chown ravi:devops file.txt` | Change owner and group |
| 3 | `chown :devops file.txt` | Change group |
| 4 | `chown -R ravi:devops company/` | Change ownership recursively |
| 5 | `chown root file.txt` | Assign root as owner |
| 6 | `chown --reference=source.txt target.txt` | Copy ownership from another file |

### Practical Examples

Change owner to ravi:

```bash
sudo chown ravi file.txt
```

Change owner and group:

```bash
sudo chown ravi:devops file.txt
```

Change only group:

```bash
sudo chown :devops file.txt
```

Change directory ownership recursively:

```bash
sudo chown -R ravi:devops company/
```

Change ownership based on another file:

```bash
sudo chown --reference=source.txt target.txt
```

Verify ownership:

```bash
ls -l file.txt
```

**Important:** Changing ownership generally requires root privileges or the appropriate capabilities.

---

## 6. chgrp – Group Modification

`chgrp` means Change Group.

It is used to change the group ownership of files and directories.

### Important chgrp Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `chgrp devops file.txt` | Change file group |
| 2 | `chgrp -R devops company/` | Change group recursively |
| 3 | `chgrp --reference=source.txt target.txt` | Copy group from another file |

### Practical Examples

Change file group:

```bash
sudo chgrp devops file.txt
```

Change group recursively:

```bash
sudo chgrp -R devops company/
```

Copy group from another file:

```bash
sudo chgrp --reference=source.txt target.txt
```

Verify group:

```bash
ls -l file.txt
```

### Difference Between chmod, chown and chgrp

| Command | Purpose |
|---|---|
| `chmod` | Change permissions |
| `chown` | Change owner and optionally group |
| `chgrp` | Change group ownership |

---

## 7. Special Linux Permissions

Linux provides three special permissions:

1. SUID
2. SGID
3. Sticky Bit

### A. SUID – Set User ID

Numeric value: `4000`

SUID allows an executable program to run with the effective user ID of the file owner.

Example:

```bash
chmod 4755 file.txt
```

Check:

```bash
ls -l file.txt
```

Example permission representation:

```text
-rwsr-xr-x
```

The `s` in the owner's execute position indicates SUID is enabled.

Real-time example:

```bash
ls -l /usr/bin/passwd
```

The `passwd` utility commonly uses SUID so ordinary users can request password changes through controlled privileged operations.

**Important:** SUID on scripts is generally ignored on Linux. SUID executables should be treated carefully because they can create security risks.

### B. SGID – Set Group ID

Numeric value: `2000`

For executable files, SGID makes the program run with the effective group ID of the file's group.

For directories, SGID causes new files and subdirectories to inherit the directory's group ownership.

Example:

```bash
chmod 2755 shared/
```

Check:

```bash
ls -ld shared/
```

Example:

```text
drwxr-sr-x
```

The `s` in the group execute position represents SGID.

Real-time example:

```bash
sudo mkdir /shared
sudo chown root:devops /shared
sudo chmod 2775 /shared
```

New entries created inside the directory normally inherit the `devops` group.

### C. Sticky Bit

Numeric value: `1000`

Sticky Bit is commonly used on shared directories.

It restricts users from deleting or renaming files belonging to other users in a sticky directory, subject to normal ownership and privilege rules.

Example:

```bash
chmod 1777 shared/
```

Check:

```bash
ls -ld shared/
```

Example:

```text
drwxrwxrwt
```

The final `t` represents the sticky bit.

Real-time example:

```bash
ls -ld /tmp
```

Typical output:

```text
drwxrwxrwt
```

### Special Permissions Summary

| Permission | Numeric | File Behavior | Directory Behavior |
|---|---:|---|---|
| SUID | 4000 | Run with file owner's effective UID | No commonly used directory behavior |
| SGID | 2000 | Run with file group's effective GID | New entries inherit directory group |
| Sticky Bit | 1000 | No usual regular-file behavior | Restricts deletion/renaming of other users' entries |

### Special Permission Commands

```bash
chmod 4755 executable
chmod 2755 shared/
chmod 1777 shared/
```

---

## 8. ACL Permissions – Advanced Linux Permissions

ACL means Access Control List.

ACL allows administrators to assign permissions to specific users and groups beyond the standard owner/group/others permission model.

### Why Do We Use ACL?

Suppose a file belongs to user `ravi`, but another user `suresh` also needs access.

Instead of changing the file owner or main group, we can use ACL to provide specific access.

### Important ACL Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `getfacl file.txt` | View ACL |
| 2 | `setfacl -m u:ravi:rwx file.txt` | Give Ravi permissions |
| 3 | `setfacl -m g:devops:rx file.txt` | Give group permissions |
| 4 | `setfacl -x u:ravi file.txt` | Remove user's ACL entry |
| 5 | `setfacl -b file.txt` | Remove extended ACL entries |
| 6 | `setfacl -R -m u:ravi:rwx company/` | Apply ACL recursively |
| 7 | `setfacl -d -m u:ravi:rwx shared/` | Set default ACL on directory |

### Practical Examples

**View ACL**

```bash
getfacl file.txt
```

**Give Ravi read and write permissions**

```bash
setfacl -m u:ravi:rw file.txt
```

**Give Ravi full permissions**

```bash
setfacl -m u:ravi:rwx file.txt
```

**Give DevOps group read and execute**

```bash
setfacl -m g:devops:rx file.txt
```

**Remove Ravi's ACL entry**

```bash
setfacl -x u:ravi file.txt
```

**Remove extended ACL entries**

```bash
setfacl -b file.txt
```

**Apply ACL recursively**

```bash
setfacl -R -m u:ravi:rwx company/
```

**Set default ACL on a directory**

```bash
setfacl -d -m u:ravi:rwx shared/
```

### Default ACL

Default ACL entries are inherited by newly created files and directories inside a directory.

Example:

```bash
sudo setfacl -d -m u:ravi:rwx shared/
```

Verify:

```bash
getfacl shared/
```

### Important ACL Concept – ACL Mask

The ACL mask limits the effective permissions of named users, named groups, and the owning group.

Example:

```bash
setfacl -m u:ravi:rwx file.txt
setfacl -m m::r-x file.txt
getfacl file.txt
```

Although Ravi's ACL entry requests `rwx`, the mask limits the effective permissions to `r-x`.

**Important:** When ACLs are present, the group-class permission bits shown by `ls -l` may represent the ACL mask rather than only the owning group's raw permissions.

### ACL vs Normal Permissions

| Normal Permissions | ACL |
|---|---|
| Owner, group, others | Can define additional named users and groups |
| Limited access categories | More flexible access control |
| Managed using chmod | Managed using setfacl/getfacl |
| Suitable for basic permissions | Suitable for complex shared access |

---

## 9. umask – Default Permissions

`umask` controls which permission bits are removed from the default permissions when new files and directories are created.

### Important umask Commands

| Command | Purpose |
|---|---|
| `umask` | View current umask |
| `umask -S` | View symbolic umask |
| `umask 022` | Set umask |
| `umask 027` | Set more restrictive umask |
| `umask 077` | Restrict access to owner |

### Default Base Permissions

| Object | Base Permissions |
|---|---:|
| Files | 666 |
| Directories | 777 |

### Example: umask 022

```bash
umask 022
```

Result:

| Object | Calculation | Final Permission |
|---|---|---|
| File | 666 with 022 masked | 644 |
| Directory | 777 with 022 masked | 755 |

### Example: umask 027

```bash
umask 027
```

Typical result:

| Object | Final Permission |
|---|---|
| File | 640 |
| Directory | 750 |

### Example: umask 077

```bash
umask 077
```

Typical result:

| Object | Final Permission |
|---|---|
| File | 600 |
| Directory | 700 |

### Practical Example

```bash
umask 027
touch secret.txt
mkdir private
```

Verify:

```bash
ls -ld private
ls -l secret.txt
```

Expected permissions under a normal creation mode:

```text
-rw-r----- secret.txt
drwxr-x--- private
```

**Important:** The actual creation mode requested by the application can affect the final permissions. umask is not a command that automatically changes permissions on existing files.

Also, umask generally affects the current shell and its child processes. To make a default persistent, configure the appropriate user or system shell/session settings.

---

## 10. Understanding File and Directory Permissions

The meaning of read, write, and execute differs between files and directories.

### File Permissions

| Permission | Meaning |
|---|---|
| Read (`r`) | View file contents |
| Write (`w`) | Modify file contents |
| Execute (`x`) | Execute the file as a program or script, subject to other requirements |

### Directory Permissions

| Permission | Meaning |
|---|---|
| Read (`r`) | List directory entries |
| Write (`w`) | Create, delete, and rename directory entries, subject to other restrictions |
| Execute (`x`) | Traverse/access the directory and access entries when permitted |

### Important Examples

**Directory with read only**

A user can list directory entries but cannot normally traverse them without execute permission.

**Directory with execute only**

A user who knows an entry's name may be able to access it if the user has the necessary permissions on that entry, but cannot list the directory contents.

**Directory with read and execute**

A user can list directory contents and traverse the directory, but cannot create or delete entries without write permission.

**Important:** Deleting a file depends mainly on permissions on its parent directory, not simply the file's write permission. Sticky Bit and ACLs can add further restrictions.

---

## 11. Linux Permissions – 30 Practical Tasks

Practice these tasks in your Ubuntu terminal.

### Permission Viewing

- [ ] Task 1: Check file permissions using `ls -l`.
- [ ] Task 2: Check hidden file permissions using `ls -la`.
- [ ] Task 3: Check directory permissions using `ls -ld`.
- [ ] Task 4: Display detailed permission information using `stat`.
- [ ] Task 5: Display numeric permissions using `stat -c`.

### chmod Practice

- [ ] Task 6: Give 755 permissions to a file.
- [ ] Task 7: Give 644 permissions to a file.
- [ ] Task 8: Give 700 permissions to a directory.
- [ ] Task 9: Give 600 permissions to a file.
- [ ] Task 10: Give 777 permissions to a test directory.
- [ ] Task 11: Add execute permission to owner using symbolic mode.
- [ ] Task 12: Remove write permission from group.
- [ ] Task 13: Give read permission to everyone.
- [ ] Task 14: Remove execute permission from others.

### Ownership Practice

- [ ] Task 15: Change file owner to Ravi.
- [ ] Task 16: Change file group to DevOps.
- [ ] Task 17: Change owner and group together.
- [ ] Task 18: Change directory ownership recursively.
- [ ] Task 19: Apply recursive permissions to a directory.

### Advanced Permission Practice

- [ ] Task 20: Check permissions of all parent directories using `namei`.
- [ ] Task 21: Set SUID permission on a test executable.
- [ ] Task 22: Set SGID permission on a shared directory.
- [ ] Task 23: Set Sticky Bit on a shared directory.
- [ ] Task 24: View ACL permissions using `getfacl`.
- [ ] Task 25: Give a specific user read and write ACL permissions.
- [ ] Task 26: Remove a specific user's ACL.

### umask and Troubleshooting

- [ ] Task 27: Check current umask.
- [ ] Task 28: Set umask to 027.
- [ ] Task 29: Create a shared directory with SGID.
- [ ] Task 30: Troubleshoot a Permission denied error.

---

## 12. Practical Task Examples – Commands

Use a test environment. Replace sample usernames and groups with accounts that actually exist on your system.

### Tasks 1–5: View Permissions

```bash
ls -l file.txt
ls -la
ls -ld company/
stat file.txt
stat -c "%a %n" file.txt
```

### Tasks 6–10: Numeric Permissions

```bash
chmod 755 file.txt
chmod 644 file.txt
chmod 700 company/
chmod 600 secret.txt
chmod 777 testdir/
```

**Security note:** `777` is useful for controlled demonstrations, but avoid it for production directories and sensitive files.

### Tasks 11–14: Symbolic Permissions

```bash
chmod u+x script.sh
chmod g-w file.txt
chmod a+r file.txt
chmod o-x script.sh
```

### Tasks 15–19: Ownership and Recursive Permissions

```bash
sudo chown ravi file.txt
sudo chgrp devops file.txt
sudo chown ravi:devops file.txt
sudo chown -R ravi:devops company/
chmod -R u+rwX company/
```

### Task 20: Check Parent Directory Permissions

```bash
namei -l /home/ravi/project/app.txt
```

### Task 21: Set SUID

Create a test executable:

```bash
touch test.sh
chmod 755 test.sh
chmod u+s test.sh
ls -l test.sh
```

**Note:** This demonstrates the permission bit. Linux generally ignores SUID on scripts, so do not expect this script to run with elevated privileges.

### Task 22: Set SGID

```bash
mkdir shared
chmod 2755 shared/
ls -ld shared/
```

### Task 23: Set Sticky Bit

```bash
mkdir sticky
chmod 1777 sticky/
ls -ld sticky/
```

### Task 24: View ACL

```bash
getfacl file.txt
```

### Task 25: Give a User ACL Permissions

```bash
setfacl -m u:ravi:rw file.txt
getfacl file.txt
```

### Task 26: Remove User ACL

```bash
setfacl -x u:ravi file.txt
```

### Tasks 27–28: umask

```bash
umask
umask -S
umask 027
```

### Task 29: Create Shared Directory with SGID

```bash
sudo mkdir -p /shared/devops
sudo chown root:devops /shared/devops
sudo chmod 2775 /shared/devops
ls -ld /shared/devops
```

New files and directories normally inherit the `devops` group.

### Task 30: Troubleshoot Permission Denied

Check:

```bash
ls -l file.txt
id
namei -l /path/to/file.txt
getfacl file.txt
```

Investigate:
1. Does the user have the correct owner/group/other permissions?
2. Does the user have execute permission on every parent directory?
3. Is an ACL restricting effective access?
4. Is the filesystem mounted read-only?
5. Is SELinux or AppArmor enforcing additional access controls?
6. Is the application running as a different user?

---

## 13. Real-Time DevOps Troubleshooting Scenarios

### Scenario 1: Application Cannot Read Configuration File

**Problem:** Application is failing because it cannot read a configuration file.

Check:

```bash
ls -l /etc/myapp/config.yml
```

Check application user:

```bash
ps aux | grep myapp
```

Check permissions on the entire path:

```bash
namei -l /etc/myapp/config.yml
```

Possible resolution:

```bash
sudo chown root:myapp /etc/myapp/config.yml
sudo chmod 640 /etc/myapp/config.yml
```

**Expected result:** Root and the `myapp` group can read the configuration file.

Only use this ownership and permission change if it matches the application's intended security model.

### Scenario 2: Permission Denied While Executing a Script

**Problem:** A script exists, but execution returns Permission denied.

Check:

```bash
ls -l deploy.sh
```

Add execute permission for the owner:

```bash
chmod u+x deploy.sh
```

Execute:

```bash
./deploy.sh
```

Also verify the parent directory permissions and filesystem mount options if the issue continues.

### Scenario 3: Multiple DevOps Engineers Need Access to a Shared Directory

**Problem:** Different team members need to create files in one shared directory.

Create directory:

```bash
sudo mkdir -p /shared/devops
```

Assign group:

```bash
sudo chown root:devops /shared/devops
```

Set SGID and group write permissions:

```bash
sudo chmod 2775 /shared/devops
```

Check:

```bash
ls -ld /shared/devops
```

New entries normally inherit the `devops` group.

### Scenario 4: One User Needs Access Without Changing File Ownership

**Problem:** Ravi needs read and write access to a file, but the owner must remain unchanged.

Use ACL:

```bash
sudo setfacl -m u:ravi:rw file.txt
```

Verify:

```bash
getfacl file.txt
```

### Scenario 5: Sensitive Configuration File Is Accessible to Everyone

**Problem:** A configuration file contains sensitive application details.

Check:

```bash
ls -l config.yml
```

Set restrictive permissions:

```bash
sudo chmod 640 config.yml
```

Set the intended owner and group if required:

```bash
sudo chown root:myapp config.yml
```

Verify:

```bash
stat config.yml
```

### Scenario 6: User Cannot Access a File Even Though File Permissions Look Correct

**Problem:** The file permissions appear correct, but the user receives Permission denied.

Check the complete path:

```bash
namei -l /home/ravi/project/app.txt
```

Check ACL:

```bash
getfacl /home/ravi/project/app.txt
```

Check identity and groups:

```bash
id ravi
```

Investigate parent directory traversal permissions, ACL masks, filesystem restrictions, and security policies.

### Scenario 7: New Files in a Shared Directory Have the Wrong Group

**Problem:** New files are being created with an unexpected group.

Check:

```bash
ls -ld /shared/devops
```

Set the intended group:

```bash
sudo chown root:devops /shared/devops
```

Set SGID:

```bash
sudo chmod 2775 /shared/devops
```

Test with a new file and verify:

```bash
touch /shared/devops/test.txt
ls -l /shared/devops/test.txt
```

---

## 14. Important Interview Questions

### Basic Questions

1. What are Linux file permissions?
2. What are the three basic permissions in Linux?
3. What are the three user categories?
4. What is the purpose of chmod?
5. What is the difference between chmod and chown?
6. What is the difference between chown and chgrp?
7. What is the meaning of 755 permissions?
8. What is the meaning of 644 permissions?
9. How do you view file permissions?
10. How do you change directory permissions?

### Intermediate Questions

11. What is the difference between numeric and symbolic chmod?
12. What is recursive permission modification?
13. What is the difference between file and directory permissions?
14. Why does a user need execute permission on a directory?
15. What is SUID?
16. What is SGID?
17. What is Sticky Bit?
18. What is the difference between SUID and SGID?
19. What is ACL?
20. What is the difference between ACL and normal permissions?

### Advanced DevOps Questions

21. What is umask?
22. What is the default umask commonly used on Linux?
23. How do you troubleshoot Permission denied?
24. How do you give one user access without changing file ownership?
25. How do you configure a shared directory for a DevOps team?
26. How do you find files with 777 permissions?
27. How do ACL masks affect effective permissions?
28. Why might a user fail to access a file even if that file has read permission?
29. What is the purpose of `namei -l`?
30. How do you secure application configuration files in production?

---

## 15. Important Differences – Interview Revision

| Comparison | Difference |
|---|---|
| `chmod` vs `chown` | Change permissions vs change ownership |
| `chown` vs `chgrp` | Change owner and optionally group vs change group |
| `755` vs `644` | Executable/access permissions vs typical readable configuration-file permissions |
| Numeric vs Symbolic | Octal permission values vs user-friendly permission operators |
| SUID vs SGID | Effective file-owner identity vs effective file-group identity |
| SGID on files vs directories | Effective group for executable programs vs inherited group for new directory entries |
| ACL vs Standard Permissions | Extended per-user/group access vs owner/group/others |
| `chmod` vs `umask` | Change existing permissions vs restrict default creation permissions |
| Read vs Execute on directory | List entries vs traverse/access entries |
| `ls -l` vs `stat` | Quick permission listing vs detailed file metadata |

---

## 16. Find Files with Specific Permissions

These commands are useful for Linux security audits.

**Find files with exactly 777 permissions**

```bash
find / -type f -perm 0777 2>/dev/null
```

**Find directories with exactly 777 permissions**

```bash
find / -type d -perm 0777 2>/dev/null
```

**Find files with any world-writable permission**

```bash
find / -type f -perm -0002 2>/dev/null
```

**Find files with SUID**

```bash
find / -type f -perm -4000 2>/dev/null
```

**Find files with SGID**

```bash
find / -type f -perm -2000 2>/dev/null
```

**Find directories with Sticky Bit**

```bash
find / -type d -perm -1000 2>/dev/null
```

**Important permission matching:**

| Expression | Meaning |
|---|---|
| `-perm 755` | Exact permission match |
| `-perm -755` | All specified permission bits must be set |
| `-perm /755` | At least one specified permission bit must be set |
| `-perm -4000` | SUID bit must be set |

---

## 17. Linux Permissions – Practice Checklist

### Permission Basics

- [ ] Understand read, write, and execute.
- [ ] Understand owner, group, and others.
- [ ] Understand numeric permission calculations.
- [ ] Understand symbolic permissions.
- [ ] Understand file vs directory permissions.

### Permission Management

- [ ] Practice chmod numeric method.
- [ ] Practice chmod symbolic method.
- [ ] Practice recursive chmod.
- [ ] Practice chown.
- [ ] Practice chgrp.
- [ ] Practice ownership verification.

### Advanced Permissions

- [ ] Practice SUID.
- [ ] Practice SGID.
- [ ] Practice Sticky Bit.
- [ ] Practice getfacl.
- [ ] Practice setfacl.
- [ ] Understand ACL mask.
- [ ] Practice umask.

### DevOps Troubleshooting

- [ ] Troubleshoot Permission denied.
- [ ] Configure shared directories.
- [ ] Secure application configuration files.
- [ ] Find files with 777 permissions.
- [ ] Find SUID and SGID files.
- [ ] Investigate ACL-related access problems.

---

## 18. Key Takeaways

Linux permissions are essential for system security and application access management.

Remember these important commands:

| Requirement | Command |
|---|---|
| View permissions | `ls -l` |
| View directory permissions | `ls -ld` |
| Detailed permission information | `stat` |
| Change permissions | `chmod` |
| Change owner | `chown` |
| Change group | `chgrp` |
| View ACL | `getfacl` |
| Modify ACL | `setfacl` |
| Check default permissions | `umask` |
| View path permissions | `namei -l` |
| Find SUID files | `find / -perm -4000` |
| Find SGID files | `find / -perm -2000` |
| Find world-writable files | `find / -perm -0002` |

### Important Memory Trick

**4 + 2 + 1 = 7**

- Read = 4
- Write = 2
- Execute = 1

Example: `755`

- Owner = 7 = rwx
- Group = 5 = r-x
- Others = 5 = r-x

Example: `644`

- Owner = 6 = rw-
- Group = 4 = r--
- Others = 4 = r--

**Interview Tip:** Don't just memorize permission numbers. Understand how Linux checks access, how parent directory permissions affect file access, and how ACL, SGID, and umask are used in production environments.

---

## 19. Next Linux Administration Topics

After completing File & Directory Permissions, continue with:

1. Linux Ownership
2. Linux ACL – Advanced
3. Linux User Management
4. Linux Group Management
5. Linux Process Management
6. Linux System Information
7. Linux Disk Management
8. Linux Networking
9. Linux Service Management
10. Linux Security and Hardening

---

## Suggested GitHub Repository Structure

```text
Linux-Administration/
│
├── 01-Directory-Management/
│   └── Linux-Directory-Creation.md
│
├── 02-File-Management/
│   └── Linux-File-Creation.md
│
├── 03-File-Viewing/
│   └── Linux-File-Viewing.md
│
├── 04-Directory-Viewing-Searching/
│   └── Linux-Directory-Viewing-and-Searching.md
│
├── 05-File-Searching/
│   └── Linux-File-Searching.md
│
├── 06-File-and-Directory-Permissions/
│   └── Linux-File-and-Directory-Permissions.md
│
└── README.md
```

### GitHub Commit Message

```text
Added Linux file and directory permissions with chmod, chown, chgrp, ACL, SUID, SGID, Sticky Bit, umask, practical tasks and DevOps troubleshooting scenarios
```
