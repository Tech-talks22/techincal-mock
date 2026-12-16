# Linux Directory Viewing & Searching – Commands, Examples & Hands-on Practice

## 1. Introduction

Linux Directory Viewing and Searching are important parts of Linux Administration.

Directory viewing is used to list files and directories, explore directory structures and check directory details.

Directory searching is used to find directories based on names, permissions, ownership, modification time and other conditions.

### Why Do We Use Directory Viewing & Searching?

- To list files and directories.
- To view hidden directories.
- To explore nested directory structures.
- To find specific directories.
- To identify empty directories.
- To check directory ownership and permissions.
- To check directory disk usage.
- To troubleshoot Linux servers.

---

# 2. Directory Viewing – Different Methods

| No. | Command | Purpose |
|---|---|---|
| 1 | `ls` | List files and directories |
| 2 | `ls -l` | Detailed listing |
| 3 | `ls -a` | Show hidden files and directories |
| 4 | `ls -la` | Detailed listing including hidden entries |
| 5 | `ls -lh` | Human-readable sizes |
| 6 | `ls -lt` | Sort by modification time |
| 7 | `ls -ltr` | Oldest modified entries first |
| 8 | `ls -R` | List recursively |
| 9 | `ls -d */` | Show directories only |
| 10 | `ls -1` | One entry per line |
| 11 | `pwd` | Show current directory |
| 12 | `tree` | Display directory hierarchy |
| 13 | `tree -L 2` | Display two directory levels |
| 14 | `tree -d` | Show only directories |
| 15 | `du -sh */` | Show size of each subdirectory |

## 2.1 Detailed Explanation – Directory Viewing

### 1. ls – List Files and Directories

Displays files and directories in the current location.

```bash
ls
```

### 2. ls -l – Detailed Listing

Displays permissions, ownership, size and modification time.

```bash
ls -l
```

### 3. ls -a – Show Hidden Directories

Displays hidden files and directories starting with a dot.

```bash
ls -a
```

### 4. ls -la – Detailed Hidden Listing

Displays detailed information including hidden entries.

```bash
ls -la
```

### 5. ls -lh – Human-Readable Sizes

Displays file sizes in KB, MB and GB where applicable.

```bash
ls -lh
```

### 6. ls -lt – Sort by Modification Time

Displays recently modified entries first.

```bash
ls -lt
```

### 7. ls -ltr – Oldest First

Displays entries in reverse modification-time order.

```bash
ls -ltr
```

### 8. ls -R – Recursive Listing

Lists contents of directories and their subdirectories.

```bash
ls -R
```

### 9. ls -d */ – Show Only Directories

Displays directories in the current location.

```bash
ls -d */
```

### 10. ls -1 – One Entry Per Line

Displays one entry on each line.

```bash
ls -1
```

### 11. pwd – Present Working Directory

Displays the current working directory.

```bash
pwd
```

### 12. tree – Display Directory Hierarchy

Displays directories and files in a tree structure.

```bash
tree
```

### 13. tree -L 2 – Limit Directory Levels

Displays the directory structure up to two levels.

```bash
tree -L 2
```

### 14. tree -d – Show Only Directories

Displays only directory names in a tree structure.

```bash
tree -d
```

### 15. du -sh */ – Check Subdirectory Sizes

Displays the total disk usage of each immediate subdirectory.

```bash
du -sh */
```

---

# 3. Directory Searching – Different Methods

| No. | Command | Purpose |
|---|---|---|
| 1 | `find . -type d` | Find all directories |
| 2 | `find / -type d` | Search directories from root |
| 3 | `find . -type d -name "dev"` | Search exact directory name |
| 4 | `find . -type d -iname "dev"` | Case-insensitive search |
| 5 | `find . -type d -name "dev*"` | Names starting with dev |
| 6 | `find . -type d -name "*dev"` | Names ending with dev |
| 7 | `find . -type d -name "*dev*"` | Names containing dev |
| 8 | `find . -maxdepth 2 -type d` | Search up to two levels |
| 9 | `find . -mindepth 2 -type d` | Search from level two |
| 10 | `find . -empty -type d` | Find empty directories |
| 11 | `find . -type d -mmin -60` | Modified within last 60 minutes |
| 12 | `find . -type d -mtime -7` | Modified within last 7 days |
| 13 | `find . -type d -user root` | Find directories owned by root |
| 14 | `find . -type d -perm 755` | Find directories with exact permissions 755 |
| 15 | `find . -type d -size +10M` | Find directories by reported metadata size |

**Important:** `find -size` on a directory measures its own directory entry metadata, not the total size of its contents. Use `du` to check total directory disk usage.

## 3.1 Detailed Explanation – Directory Searching

### 1. Find All Directories

```bash
find . -type d
```

Searches for all directories recursively from the current location.

### 2. Search from Root Directory

```bash
find / -type d
```

Searches the filesystem starting from `/`. Permission errors may appear.

To suppress permission errors:

```bash
find / -type d 2>/dev/null
```

### 3. Search Exact Directory Name

```bash
find . -type d -name "dev"
```

Finds directories named exactly `dev`.

### 4. Case-Insensitive Search

```bash
find . -type d -iname "dev"
```

Finds `dev`, `DEV`, `Dev` and similar names.

### 5. Search Names Starting with a Word

```bash
find . -type d -name "dev*"
```

Finds directory names starting with `dev`.

### 6. Search Names Ending with a Word

```bash
find . -type d -name "*dev"
```

Finds directory names ending with `dev`.

### 7. Search Names Containing a Word

```bash
find . -type d -name "*dev*"
```

Finds directory names containing `dev`.

### 8. Search Up to Specific Levels

```bash
find . -maxdepth 2 -type d
```

Searches only up to two levels, including the starting directory.

### 9. Search from a Minimum Depth

```bash
find . -mindepth 2 -type d
```

Excludes the starting directory and searches from level two.

### 10. Find Empty Directories

```bash
find . -empty -type d
```

Finds directories containing no files or subdirectories.

### 11. Find Directories Modified Within 60 Minutes

```bash
find . -type d -mmin -60
```

Finds directories whose modification time is within the last 60 minutes.

### 12. Find Directories Modified Within 7 Days

```bash
find . -type d -mtime -7
```

Finds directories modified within the last 7 periods of 24 hours.

### 13. Find Directories Owned by Root

```bash
find . -type d -user root
```

Finds directories owned by the root user.

### 14. Find Directories with Permission 755

```bash
find . -type d -perm 755
```

Finds directories with exact permission bits 755.

### 15. Find Directories by Reported Metadata Size

```bash
find . -type d -size +10M
```

Finds directories whose own metadata size is greater than 10 MiB. This does not calculate the size of their contents.

---

# 4. Advanced Directory Searching

| No. | Command | Purpose |
|---|---|---|
| 1 | `locate devops` | Quickly find paths by name |
| 2 | `whereis bash` | Find binary, source and manual locations |
| 3 | `which python3` | Find executable location |
| 4 | `realpath company/dev` | Get absolute path |
| 5 | `readlink -f company/dev` | Resolve absolute path |
| 6 | `find . -type d -empty` | Find empty directories |
| 7 | `find . -type d -not -empty` | Find non-empty directories |
| 8 | `find . -type d -name "*.bak"` | Find directory names matching a pattern |
| 9 | `find . -type d -prune` | Match directories without descending into them |
| 10 | `find . -type d -exec ls -ld {} \;` | Display details of each directory |

## 4.1 Detailed Explanation – Advanced Commands

### 1. locate – Search Using an Index

```bash
locate devops
```

Searches an indexed database of file paths.

If locate is not installed:

```bash
sudo apt install plocate
```

Update the database:

```bash
sudo updatedb
```

**Note:** Locate results depend on the database update time and may not include recently created paths.

### 2. whereis – Find Binary and Manual Locations

```bash
whereis bash
```

Displays available binary, source and manual file locations.

### 3. which – Find Executable Location

```bash
which python3
```

Displays the executable found through the PATH environment variable.

### 4. realpath – Get Absolute Path

```bash
realpath company/dev
```

Displays the resolved absolute path.

### 5. readlink -f – Resolve Path

```bash
readlink -f company/dev
```

Displays the canonical absolute path, resolving symbolic links where possible.

### 6. Find Empty Directories

```bash
find . -type d -empty
```

### 7. Find Non-Empty Directories

```bash
find . -type d -not -empty
```

### 8. Find Directories Matching a Pattern

```bash
find . -type d -name "*.bak"
```

Matches directory names ending in `.bak`.

### 9. find -prune – Control Directory Traversal

```bash
find . -type d -prune
```

Matches directories without descending into their contents.

Example: Exclude the backup directory while searching.

```bash
find . -path "./backup" -prune -o -type d -print
```

### 10. find -exec – Execute Commands on Results

```bash
find . -type d -exec ls -ld {} \;
```

Displays detailed information for each matching directory.

---

# 5. Practical Examples

## Step 1 – Create a Sample Directory Structure

```bash
mkdir -p company/{dev,qa,prod}/{logs,config,backup}
```

## Step 2 – View Directory Structure

```bash
ls
ls -la
ls -d */
tree
tree -d
tree -L 2
```

## Step 3 – Search Directories

```bash
find . -type d
find . -type d -name "dev"
find . -type d -name "*log*"
find . -type d -empty
```

## Step 4 – Check Directory Sizes

```bash
du -sh company/
du -sh company/*/
du -sh */
```

## Step 5 – Check Directory Permissions

```bash
ls -ld company
stat company
```

---

# 6. Important Differences – Directory Commands

## ls vs tree

| ls | tree |
|---|---|
| Lists directory contents | Displays hierarchy |
| Simple listing | Tree structure |
| `ls -l` | `tree` |

## find vs locate

| find | locate |
|---|---|
| Searches filesystem directly | Searches indexed database |
| Can filter by permissions, size and time | Primarily searches paths by name |
| Reflects current filesystem state | Database may be outdated |
| Can be slower for broad searches | Usually faster |

## which vs whereis

| which | whereis |
|---|---|
| Finds executable in PATH | Finds binary, source and manual locations |
| Useful for commands | Useful for locating related files |

## ls -d */ vs find . -type d

| ls -d */ | find . -type d |
|---|---|
| Lists immediate subdirectories | Searches recursively |
| Does not show hidden directories by default | Includes hidden directories |
| Simple directory listing | Advanced searching |

## tree vs tree -d

| tree | tree -d |
|---|---|
| Displays files and directories | Displays only directories |
| Complete hierarchy | Directory hierarchy only |

---

# 7. Linux Directory Viewing & Searching – 20 Hands-on Tasks

**Level: Basic to Advanced**

Practice these tasks in your Ubuntu terminal.

## Basic Level

**Task 1:** List all directories in the current location.

**Task 2:** Display hidden directories.

**Task 3:** Display only directories using ls.

**Task 4:** Display all directories with detailed information.

**Task 5:** Display directory hierarchy using tree.

**Task 6:** Display only directory hierarchy using tree -d.

**Task 7:** Display directory structure up to 2 levels.

## Intermediate Level

**Task 8:** Find all directories recursively.

**Task 9:** Find a directory named dev.

**Task 10:** Find directories whose names start with prod.

**Task 11:** Find directories whose names end with logs.

**Task 12:** Find directories containing the word backup.

**Task 13:** Find directories ignoring uppercase and lowercase.

**Task 14:** Find all empty directories.

**Task 15:** Find all non-empty directories.

## Advanced Level

**Task 16:** Find directories modified in the last 24 hours.

**Task 17:** Find directories owned by root.

**Task 18:** Find directories with permission 755.

**Task 19:** Find directories under /tmp.

**Task 20:** Display the disk usage of all subdirectories.

---

# 8. Real-Time DevOps Directory Troubleshooting Scenarios

| No. | Scenario | Command |
|---|---|---|
| 1 | Find all directories named logs under /var | `find /var -type d -name "logs" 2>/dev/null` |
| 2 | Find all backup directories | `find / -type d -name "backup" 2>/dev/null` |
| 3 | Find empty application directories | `find /opt -type d -empty 2>/dev/null` |
| 4 | Check application directory size | `du -sh /opt/app` |
| 5 | Find directories owned by root | `find /var -type d -user root` |
| 6 | Find directories modified within 24 hours | `find /opt -type d -mtime -1` |
| 7 | Find directories with 777 permissions | `find /opt -type d -perm 0777` |
| 8 | Display directory hierarchy | `tree /opt/app` |
| 9 | Find directories containing logs in their names | `find /var -type d -name "*log*" 2>/dev/null` |
| 10 | Check directory permissions | `ls -ld /opt/app` |
| 11 | Find directories excluding backup | `find /opt -path "/opt/backup" -prune -o -type d -print` |
| 12 | Check sizes of application subdirectories | `du -sh /opt/app/*/` |

---

# 9. Important Directory Permission Commands

### Check Directory Permissions

```bash
ls -ld company
```

### Check Detailed Directory Information

```bash
stat company
```

### Find Directories with 755 Permissions

```bash
find . -type d -perm 755
```

### Find Directories with 777 Permissions

```bash
find . -type d -perm 777
```

### Find Directories Owned by a Particular User

```bash
find . -type d -user root
```

### Find Directories Owned by a Particular Group

```bash
find . -type d -group root
```

---

# 10. Important Directory Size Commands

| Command | Purpose |
|---|---|
| `du -sh company` | Total directory size |
| `du -sh company/*` | Size of immediate contents |
| `du -sh */` | Size of immediate subdirectories |
| `du -h --max-depth=1 company` | Size of each immediate level |
| `du -ah company` | Show sizes of files and directories |
| `du -sh .` | Current directory total size |
| `df -h` | Filesystem disk space usage |

**Important Difference:**

- `du` measures disk usage of files and directories.
- `df` displays filesystem space usage.

---

# 11. Important Interview Questions

**Q1. Which command is used to list directories in Linux?**

Answer:

```bash
ls
```

**Q2. How do you display only directories?**

Answer:

```bash
ls -d */
```

**Q3. How do you display hidden directories?**

Answer:

```bash
ls -la
```

**Q4. Which command displays directory hierarchy?**

Answer:

```bash
tree
```

**Q5. How do you find all directories recursively?**

Answer:

```bash
find . -type d
```

**Q6. How do you find a directory named dev?**

Answer:

```bash
find . -type d -name "dev"
```

**Q7. How do you search without considering uppercase and lowercase?**

Answer:

```bash
find . -type d -iname "dev"
```

**Q8. How do you find empty directories?**

Answer:

```bash
find . -type d -empty
```

**Q9. What is the difference between find and locate?**

Answer:
- `find` searches the filesystem directly.
- `locate` searches an indexed database.

**Q10. How do you check directory disk usage?**

Answer:

```bash
du -sh company/
```

**Q11. How do you find directories owned by root?**

Answer:

```bash
find . -type d -user root
```

**Q12. How do you find directories with 755 permissions?**

Answer:

```bash
find . -type d -perm 755
```

**Q13. How do you get the absolute path of a directory?**

Answer:

```bash
realpath company/dev
```

**Q14. How do you find all directories named logs under /var?**

Answer:

```bash
find /var -type d -name "logs" 2>/dev/null
```

**Q15. What is the difference between du and df?**

Answer:
- `du` reports disk usage of files and directories.
- `df` reports filesystem space usage.

---

# 12. Practice Checklist – 20 Tasks

- [ ] Task 1 – List directories
- [ ] Task 2 – View hidden directories
- [ ] Task 3 – Show only directories
- [ ] Task 4 – Detailed directory listing
- [ ] Task 5 – tree
- [ ] Task 6 – tree -d
- [ ] Task 7 – tree -L 2
- [ ] Task 8 – Find all directories
- [ ] Task 9 – Search exact directory name
- [ ] Task 10 – Search prefix
- [ ] Task 11 – Search suffix
- [ ] Task 12 – Search partial name
- [ ] Task 13 – Case-insensitive search
- [ ] Task 14 – Find empty directories
- [ ] Task 15 – Find non-empty directories
- [ ] Task 16 – Search by modification time
- [ ] Task 17 – Search by owner
- [ ] Task 18 – Search by permissions
- [ ] Task 19 – Search under /tmp
- [ ] Task 20 – Check subdirectory disk usage

---

# 13. Key Takeaways

1. `ls` lists files and directories.
2. `ls -a` displays hidden entries.
3. `ls -d */` displays immediate subdirectories.
4. `tree` displays directory hierarchy.
5. `find` searches directories recursively.
6. `-name` searches exact or pattern-based names.
7. `-iname` performs case-insensitive searching.
8. `-empty` finds empty directories.
9. `-user` searches by owner.
10. `-perm` searches by permissions.
11. `locate` searches indexed paths.
12. `du` checks directory disk usage.
13. `df` checks filesystem disk usage.
14. `realpath` displays resolved absolute paths.

---

# Next Topic

## Linux File Searching – Types, Commands & Hands-on Practice

Topics:

- find
- locate
- grep
- grep -r
- grep -rn
- grep -rl
- which
- whereis
- type
- command -v
- Search by filename
- Search by extension
- Search by file size
- Search by permissions
- Search by owner
- Search by modification time
- Real-time DevOps troubleshooting scenarios
