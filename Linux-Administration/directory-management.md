
# Linux Hands-on Practice – Directory Management

## Task 01: Create a Single Directory

**Question:** Create a directory named `devops`.

**Command:**
```bash
mkdir devops
```

**Explanation:** Creates a directory named devops.

---

## Task 02: Create Multiple Directories at a Time

**Question:** Create `linux`, `aws`, `docker` directories in one command.

**Command:**
```bash
mkdir linux aws docker
```

**Explanation:** Creates three directories at the same time.

---

## Task 03: Create Multiple Directories Using Brace Expansion

**Question:** Create directories from 1 to 10.

**Command:**
```bash
mkdir -p {1..10}
```

**Explanation:** Brace expansion generates numbers from 1 to 10.

---

## Task 04: Create Nested Directories

**Question:** Create `project/frontend/src`.

**Command:**
```bash
mkdir -p project/frontend/src
```

**Explanation:** Creates parent and child directories automatically.

---

## Task 05: Create Multiple Child Directories Under One Parent

**Question:** Inside `company/development`, create `frontend` and `backend`.

**Command:**
```bash
mkdir -p company/development/{frontend,backend}
```

**Explanation:** Creates two directories under the same parent directory.

---

## Task 06: Create Different Nested Directory Structures in One Command

**Question:** Create the following structure:

```text
company/
├── development/
│   ├── frontend/
│   └── backend/
├── testing/
│   └── automation/
└── production/
    └── deployment/
```

**Command:**
```bash
mkdir -p company/development/{frontend,backend} company/testing/automation company/production/deployment
```

**Explanation:** Creates multiple nested directory structures in one command.

---

## Task 07: Display Directories Recursively

**Question:** Display all subdirectories and files inside company.

**Command:**
```bash
ls -R company
```

**Explanation:** Displays directory contents recursively.

---

## Task 08: Display Only Directory Name

**Question:** Display only the company directory name.

**Command:**
```bash
ls -d company
```

**Explanation:** Displays the directory itself, not its contents.

---

## Task 09: Delete Multiple Empty Directories

**Question:** Delete aws, azure and docker directories at the same time.

**Command:**
```bash
rmdir aws azure docker
```

**Explanation:** Deletes multiple empty directories.

---

## Task 10: Delete a Directory with All Its Contents

**Question:** Delete company and all its subdirectories.

**Command:**
```bash
rm -r company
```

**Explanation:** Recursively removes the directory and its contents.

**Warning:** Be careful. This permanently deletes the specified directory and its contents.

```bash
mkdir -p company/dev/{frontend,backend} company/prod company/qa
```

**Linux Directory Creation – Types & Commands**
**Linux lo directories create cheyadaniki mainly ee methods use chestham.**

  **1. Directory creation methods**
  **No.	Type	Command**

|---|---:|---:|---:|
| 1	| Single directory	| mkdir devops |
| 2	| Multiple directories | mkdir dev test prod |
| 3	| Parent directory |	mkdir -p company |
| 4 |	Nested directories |	mkdir -p company/dev/backup |
| 5	| Brace expansion	| mkdir -p project/{dev,qa,prod} |
| 6	| Nested brace expansion |	mkdir -p project/{dev,qa,prod}/{logs,config,backup} |
| 7	| Numbered directories	| mkdir project{1..10} |
| 8 | Alphabetical directories |	mkdir folder_{a..e} |
| 9 |	Directories with spaces	| "mkdir ""my project""" |
| 10 |	Hidden directory	| mkdir .secret |
| 11 |	Absolute path	| mkdir /tmp/testing |
| 12 |	Relative path	| mkdir backup |

2. Different directory structures to practice
Task 1 – Basic directories
mkdir dev
mkdir test
mkdir prod
mkdir backup


Task 2 – Multiple directories
mkdir dev test prod qa staging


Task 3 – Nested directories
mkdir -p company/dev
mkdir -p company/test
mkdir -p company/prod


Task 4 – Brace expansion
mkdir -p project/{dev,test,prod,qa}


Task 5 – Nested brace expansion
mkdir -p project/{dev,test,prod}/{logs,config,backup}


Task 6 – Numbered directories
mkdir -p server{1..10}


Task 7 – Hidden directories
mkdir .config
mkdir .ssh
mkdir .backup


Task 8 – Complex company structure
mkdir -p company/{development,testing,production}/{app,logs,config,backup}


3. Linux directory creation – 20 practical tasks
Hands-on Practice
Your practice tracker
0/20

[ ] Task 1. Create a single directory named devops.

[ ] Task 2. Create dev, test, prod and qa directories in one command.

[ ] Task 3. Create a parent directory named company.

[ ] Task 4. Create company/devops/linux nested directories.

[ ] Task 5. Create 5 directories using brace expansion.

[ ] Task 6. Create server1 to server10 directories.

[ ] Task 7. Create folder_a to folder_z directories.

[ ] Task 8. Create a hidden directory named .backup.

[ ] Task 9. Create a directory with spaces in its name.

[ ] Task 10. Create dev, qa and prod, each containing logs and config.

[ ] Task 11. Create a project structure with src, bin, logs and backup.

[ ] Task 12. Create company/development, company/testing and company/production.

[ ] Task 13. Create year directories from 2022 to 2026.

[ ] Task 14. Create app1 to app5, each with logs and config.

[ ] Task 15. Create a nested directory structure without manually creating parents.

[ ] Task 16. Create a directory inside /tmp using an absolute path.

[ ] Task 17. Create frontend, backend and database directories under project.

[ ] Task 18. Create a Kubernetes directory structure with pods, services, deployments and configmaps.

[ ] Task 19. Create a DevOps project structure with Linux, Git, Docker, Kubernetes and AWS directories.

[ ] Task 20. Create a complete company structure with dev, qa, staging and prod, each having app, logs, config and backup.

Reset progress
4. How to verify your directory structure
Practice these commands:
pwd
ls
ls -a
ls -l
tree
find company -type d


- ls – List directories and files.
- ls -a – Show hidden directories too.
- tree – Display directory hierarchy.
- find – Find directories.
My suggestion: First complete these 20 tasks without copying commands. Try to understand how mkdir, -p, and {} work.

Next, we can practice Linux File Creation – 20 different methods, including touch, cat, echo, printf, >, >> and Here Documents.
