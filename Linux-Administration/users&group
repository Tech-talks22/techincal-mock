# 👥 LINUX USERS & GROUPS MANAGEMENT
### 🚀 Complete Linux Administration & DevOps Practical Guide

![Linux](https://img.shields.io/badge/Linux-User%20%26%20Group%20Management-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Level](https://img.shields.io/badge/Level-Basic%20to%20Advanced-blue?style=for-the-badge)
![DevOps](https://img.shields.io/badge/Focus-DevOps-success?style=for-the-badge)

---

## 📌 Introduction

**Linux User & Group Management** is the process of creating users, modifying accounts, managing groups, assigning permissions, controlling access, and maintaining system security.

Linux System Administrators and DevOps Engineers use user and group management commands to:

- Create and delete user accounts.
- Modify user account information.
- Manage user passwords and expiration.
- Create and manage groups.
- Assign users to groups.
- Manage user login sessions.
- Configure sudo privileges.
- Control access to system resources.
- Maintain Linux authentication and security.

---

# 🟢 1. USER INFORMATION & IDENTIFICATION

**Purpose:** Identify the current user, logged-in users, UID, GID, and account information.

| Command | Description |
|---|---|
| `whoami` | Display current username |
| `who` | Display logged-in users |
| `w` | Display logged-in users and their activities |
| `id` | Display user UID and GID |
| `id username` | Display specific user's ID details |
| `users` | List currently logged-in usernames |
| `logname` | Display login username |
| `getent passwd` | List user account entries |
| `getent passwd username` | Get specific user information |
| `finger username` | Display user information (if installed) |

💡 **Real-Time Tip:** Use `id username` to check a user's UID, primary GID, and supplementary group memberships.

---

# 🟢 2. USER CREATION MANAGEMENT

**Purpose:** Create new Linux user accounts with specific UID, home directory, shell, and descriptions.

| Command | Description |
|---|---|
| `useradd username` | Create a user |
| `useradd -m username` | Create user with home directory |
| `useradd -s /bin/bash username` | Create user with Bash shell |
| `useradd -u 2001 username` | Create user with specific UID |
| `useradd -d /home/devops username` | Specify home directory |
| `useradd -c "DevOps User" username` | Add user description |
| `adduser username` | Create user interactively (Debian/Ubuntu) |
| `newusers file` | Create multiple users from a file |

💡 **Real-Time Tip:** `useradd -m` is useful when creating human user accounts that need their own home directories.

---

# 🟡 3. USER MODIFICATION MANAGEMENT

**Purpose:** Modify existing user accounts, usernames, UID, home directory, login shell, and account status.

| Command | Description |
|---|---|
| `usermod -l new old` | Change username |
| `usermod -d /newhome username` | Change home directory path |
| `usermod -d /newhome -m username` | Change and move home directory |
| `usermod -s /bin/bash username` | Change login shell |
| `usermod -u 2002 username` | Change UID |
| `usermod -c "Admin" username` | Modify user description |
| `usermod -L username` | Lock user account |
| `usermod -U username` | Unlock user account |
| `usermod -e 2027-12-31 username` | Set account expiry date |

💡 **Real-Time Tip:** Use `usermod -L username` when you need to lock an account without deleting it.

---

# 🟡 4. USER DELETION MANAGEMENT

**Purpose:** Remove existing Linux user accounts.

| Command | Description |
|---|---|
| `userdel username` | Delete user |
| `userdel -r username` | Delete user and home directory |
| `deluser username` | Delete user (Debian/Ubuntu) |
| `deluser --remove-home username` | Delete user and home directory |
| `userdel -f username` | Force delete user (use carefully) |

⚠️ **Warning:** `userdel -r` removes the user's home directory and mail spool. Verify important data and backups before deletion.

---

# 🟡 5. PASSWORD MANAGEMENT

**Purpose:** Set, change, lock, unlock, and manage user passwords and password expiration policies.

| Command | Description |
|---|---|
| `passwd` | Change current user's password |
| `passwd username` | Set another user's password (root) |
| `passwd -l username` | Lock password |
| `passwd -u username` | Unlock password |
| `passwd -d username` | Delete password |
| `passwd -e username` | Expire password |
| `chage -l username` | Display password aging details |
| `chage -M 90 username` | Set maximum password age |
| `chage -m 7 username` | Set minimum password age |
| `chage -E 2027-12-31 username` | Set account expiry |
| `chpasswd` | Set passwords from standard input |

💡 **Real-Time Tip:** Use `chage -l username` to investigate password expiration and account aging issues.

---

# 🟢 6. GROUP INFORMATION & IDENTIFICATION

**Purpose:** Identify groups, group memberships, GIDs, and group database information.

| Command | Description |
|---|---|
| `groups` | Display current user's groups |
| `groups username` | Display specific user's groups |
| `id username` | Display UID and group IDs |
| `getent group` | List all groups |
| `getent group groupname` | Display specific group details |
| `cat /etc/group` | View group database |
| `cat /etc/gshadow` | View secure group information |

💡 **Real-Time Tip:** Use `groups username` to verify whether a user belongs to the required application or project group.

---

# 🟢 7. GROUP CREATION MANAGEMENT

**Purpose:** Create new groups and assign specific Group IDs.

| Command | Description |
|---|---|
| `groupadd groupname` | Create group |
| `groupadd -g 3001 groupname` | Create group with specific GID |
| `groupadd -r groupname` | Create system group |
| `addgroup groupname` | Create group (Debian/Ubuntu) |

Example:

```bash
groupadd developers
groupadd testers
groupadd -g 3001 devops
```

---

# 🟡 8. GROUP MODIFICATION MANAGEMENT

**Purpose:** Rename groups, change GIDs, and manage group administrators and members.

| Command | Description |
|---|---|
| `groupmod -n new old` | Rename group |
| `groupmod -g 3002 groupname` | Change group ID |
| `gpasswd groupname` | Manage group password |
| `gpasswd -A username groupname` | Assign group administrator |
| `gpasswd -M user1,user2 groupname` | Set group members |
| `gpasswd -a username groupname` | Add user to group |
| `gpasswd -d username groupname` | Remove user from group |

---

# 🟡 9. GROUP DELETION MANAGEMENT

**Purpose:** Delete existing Linux groups.

| Command | Description |
|---|---|
| `groupdel groupname` | Delete group |
| `delgroup groupname` | Delete group (Debian/Ubuntu) |

⚠️ **Warning:** A user's primary group should not be deleted while it is still assigned as that user's primary group.

---

# 🔵 10. USER & GROUP MEMBERSHIP MANAGEMENT

**Purpose:** Add users to groups, remove memberships, switch users, and execute commands with another user's privileges.

| Command | Description |
|---|---|
| `usermod -aG groupname username` | Add user to supplementary group |
| `usermod -G groupname username` | Replace supplementary groups |
| `newgrp groupname` | Switch current shell's effective group |
| `gpasswd -a username groupname` | Add user to group |
| `gpasswd -d username groupname` | Remove user from group |
| `su - username` | Switch to another user |
| `su -` | Switch to root user |
| `sudo -u username command` | Run command as another user |
| `sudo -i` | Open root login shell |

💡 **VERY IMPORTANT INTERVIEW POINT**

```bash
usermod -aG developers john
```

- `-a` → Append the group.
- `-G` → Specify supplementary groups.
- `developers` → Group name.
- `john` → Username.

⚠️ Never use `usermod -G` without understanding its effect. It replaces the existing supplementary group list instead of appending to it.

---

# 🔵 11. USER SESSION MANAGEMENT

**Purpose:** Monitor login sessions, view login history, and terminate user sessions.

| Command | Description |
|---|---|
| `who` | List logged-in users |
| `w` | Display active sessions |
| `last` | Show login history |
| `lastlog` | Show last login information |
| `last username` | Show specific user's login history |
| `loginctl list-sessions` | List active login sessions |
| `loginctl terminate-user username` | Terminate user's sessions |
| `pkill -KILL -u username` | Kill processes belonging to a user |

💡 **Real-Time Tip:** Use `loginctl` to investigate active login sessions and manage systemd user sessions.

---

# 🔵 12. USER & GROUP CONFIGURATION FILES

**Purpose:** Understand Linux user databases, authentication files, default configurations, and sudo settings.

| File | Description |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hashes and aging information |
| `/etc/group` | Group account information |
| `/etc/gshadow` | Secure group information |
| `/etc/skel/` | Default files for new home directories |
| `/etc/login.defs` | Login and account defaults |
| `/etc/default/useradd` | Default user creation settings |
| `/etc/sudoers` | Sudo permissions configuration |
| `/etc/sudoers.d/` | Additional sudo configuration files |

### Important File Inspection Commands

```bash
cat /etc/passwd
cat /etc/group
cat /etc/login.defs
cat /etc/default/useradd
ls -la /etc/skel/
```

⚠️ **Security Note:** Do not expose `/etc/shadow`, password hashes, or sensitive authentication information in public GitHub repositories.

---

# 🔵 13. SUDO & PRIVILEGE MANAGEMENT

**Purpose:** Manage administrative privileges and control which users can execute privileged commands.

| Command | Description |
|---|---|
| `sudo command` | Execute command with elevated privileges |
| `sudo -l` | List current user's sudo permissions |
| `visudo` | Safely edit sudoers configuration |
| `usermod -aG sudo username` | Add user to sudo group (Ubuntu) |
| `usermod -aG wheel username` | Add user to wheel group (common on RHEL) |
| `sudo -u username command` | Execute command as another user |
| `sudo su -` | Switch to root through sudo |

💡 **Real-Time Tip:** Use `visudo` to modify sudo configuration safely because it validates the syntax before saving.

---

# 🔴 14. ADVANCED USER & GROUP SECURITY

**Purpose:** Maintain Linux account security, authentication integrity, password policies, and failed login monitoring.

| Command | Description |
|---|---|
| `faillock --user username` | View failed login records (if configured) |
| `faillock --user username --reset` | Reset failed login records |
| `chage -l username` | Check account aging |
| `passwd -S username` | Check password status |
| `pwck` | Check password file integrity |
| `grpck` | Check group file integrity |
| `pam_tally2` | Manage login failure counters (older systems) |
| `getent passwd` | Query system user database |
| `getent group` | Query system group database |

💡 **Real-Time Tip:** `faillock` and PAM configurations are useful when troubleshooting account lockouts and repeated authentication failures.

---

# 📚 15. TYPES OF USERS IN LINUX

**Purpose:** Understand different types of user accounts available in Linux.

| User Type | Description |
|---|---|
| Root User | Superuser with UID 0 |
| Regular User | Normal human login account |
| System User | Used by system services and applications |
| Service User | Runs specific applications/services |
| Sudo User | User permitted to execute authorized commands with elevated privileges |
| Guest User | Restricted temporary account |

### Important UID Concept

| UID | Meaning |
|---|---|
| `0` | Root user |
| `1–999` | Common system/service UID range on many distributions |
| `1000+` | Common regular user range on many distributions |

**Note:** UID allocation ranges depend on Linux distribution and system configuration.

---

# 📚 16. TYPES OF GROUPS IN LINUX

**Purpose:** Understand how Linux groups organize users and control resource access.

| Group Type | Description |
|---|---|
| Primary Group | Default group associated with a user |
| Supplementary Group | Additional groups assigned to a user |
| System Group | Group used by system services |
| User Group | Group created for managing users |
| Administrative Group | Group providing administrative privileges, depending on system configuration |

### Primary Group vs Supplementary Group

| Primary Group | Supplementary Group |
|---|---|
| Default group for a user | Additional group membership |
| Associated with user's primary GID | Can contain multiple memberships |
| Usually assigned during user creation | Assigned using `usermod -aG` |
| Displayed by `id` | Also displayed by `id` |

---

# 📖 17. IMPORTANT USER & GROUP CONCEPTS

Learn these concepts alongside commands for Linux Administration and DevOps interviews.

1. UID – User ID.
2. GID – Group ID.
3. Primary Group vs Supplementary Group.
4. Root User vs Regular User.
5. System User vs Service User.
6. User Account Expiration.
7. Password Aging.
8. Password Locking and Unlocking.
9. Sudoers Configuration.
10. User Login Shell.
11. Home Directory Management.
12. User Environment Variables.
13. User and Group Ownership.
14. Linux Authentication (PAM).
15. Centralized Authentication (LDAP/AD).

---

# 💼 REAL-TIME DEVOPS INTERVIEW SCENARIOS

| Scenario | Useful Commands |
|---|---|
| Create a new DevOps user | `useradd`, `passwd` |
| User cannot log in | `passwd -S`, `chage -l`, `faillock` |
| User needs additional access | `usermod -aG` |
| Check user permissions and groups | `id`, `groups` |
| Remove a user from a group | `gpasswd -d` |
| Find currently logged-in users | `who`, `w` |
| Check login history | `last`, `lastlog` |
| User needs sudo access | `visudo`, `usermod -aG` |
| Change user shell | `usermod -s` |
| Lock an employee account | `usermod -L` |
| Investigate authentication failures | `journalctl`, `faillock` |
| Validate account database files | `pwck`, `grpck` |

---

# 🎯 COMPLETE USER & GROUP MANAGEMENT REVISION CHECKLIST

Track your learning progress topic by topic.

## 📚 Learning Progress

- [ ] 🟢 1. User Information & Identification
- [ ] 🟢 2. User Creation Management
- [ ] 🟡 3. User Modification Management
- [ ] 🟡 4. User Deletion Management
- [ ] 🟡 5. Password Management
- [ ] 🟢 6. Group Information & Identification
- [ ] 🟢 7. Group Creation Management
- [ ] 🟡 8. Group Modification Management
- [ ] 🟡 9. Group Deletion Management
- [ ] 🔵 10. User & Group Membership Management
- [ ] 🔵 11. User Session Management
- [ ] 🔵 12. User & Group Configuration Files
- [ ] 🔵 13. Sudo & Privilege Management
- [ ] 🔴 14. Advanced User & Group Security

---

# 🛣️ RECOMMENDED LEARNING ORDER

```text
1. User Identification
        |
2. User Creation
        |
3. User Modification
        |
4. User Deletion
        |
5. Password Management
        |
6. Group Identification
        |
7. Group Creation
        |
8. Group Modification
        |
9. Group Deletion
        |
10. Membership Management
        |
11. Session Management
        |
12. Configuration Files
        |
13. Sudo & Privileges
        |
14. Advanced Security
```

---

# ⭐ TOP 10 COMMANDS FOR LINUX INTERVIEWS

Master these commands first:

```bash
whoami
id
useradd
usermod
userdel
passwd
groupadd
groupdel
groups
usermod -aG
```

### ⚠️ IMPORTANT SAFETY NOTES

1. Always verify usernames before deleting accounts.
2. Never expose passwords or password hashes in GitHub.
3. Use `usermod -aG` instead of `usermod -G` when adding supplementary groups.
4. Use `visudo` to safely modify sudo privileges.
5. Verify user and group memberships using `id` and `groups`.
6. Check account expiration using `chage -l`.
7. Be careful when terminating user sessions or processes.
8. Follow the principle of least privilege when assigning sudo access.

---

## 🏆 FINAL REVISION

**Goal:** Become confident in Linux User Administration, Group Management, Authentication, and Access Control.

⭐ Learn every command.

⭐ Practice in a Linux virtual machine.

⭐ Understand UID, GID, and group membership.

⭐ Practice user creation and modification.

⭐ Understand sudo and authentication.

⭐ Prepare real-time troubleshooting scenarios.

---

### 🌟 LEARN • PRACTICE • TROUBLESHOOT • MASTER LINUX

**Repository:** Linux Administration & DevOps Notes  
**Topic:** Users & Groups Management  
**Level:** Basic to Advanced  
**Status:** Learning & Practice
