# Linux Directory Creation – Types, Commands & Hands-on Practice

## 1. Introduction

In Linux, directories are created using the `mkdir` command.

**Syntax:**
```bash
mkdir [options] directory_name
```

**Why do we use mkdir?**
- To create directories.
- To organize files and folders.
- To create nested directory structures.
- To organize application environments.
- To manage project structures.

---

## 2. Different Types of Directory Creation Methods

| No. | Type | Command |
|---|---|---|
| 1 | Single Directory | `mkdir devops` |
| 2 | Multiple Directories | `mkdir dev test prod` |
| 3 | Parent Directory | `mkdir -p company` |
| 4 | Nested Directories | `mkdir -p company/dev/backup` |
| 5 | Brace Expansion | `mkdir -p project/{dev,qa,prod}` |
| 6 | Nested Brace Expansion | `mkdir -p project/{dev,qa,prod}/{logs,config,backup}` |
| 7 | Numbered Directories | `mkdir project{1..10}` |
| 8 | Alphabetical Directories | `mkdir folder_{a..e}` |
| 9 | Directories with Spaces | `mkdir "my project"` |
| 10 | Hidden Directory | `mkdir .secret` |
| 11 | Absolute Path | `mkdir /tmp/testing` |
| 12 | Relative Path | `mkdir backup` |

---

## 3. Understanding Important mkdir Options

### mkdir
Creates a single directory.

```bash
mkdir devops
```

### mkdir -p
Creates parent and nested directories. It does not report an error if the target directory already exists.

```bash
mkdir -p company/devops/linux
```

### Brace Expansion {}
Creates multiple directories using a single command.

```bash
mkdir -p project/{dev,test,prod}
```

### Number Range
Creates numbered directories.

```bash
mkdir server{1..10}
```

### Alphabetical Range
Creates directories using alphabetical order.

```bash
mkdir folder_{a..z}
```

---

## 4. Different Directory Structures – Practical Examples

### Task 1 – Basic Directories

```bash
mkdir dev
mkdir test
mkdir prod
mkdir backup
```

### Task 2 – Multiple Directories

```bash
mkdir dev test prod qa staging
```

### Task 3 – Nested Directories

```bash
mkdir -p company/dev
mkdir -p company/test
mkdir -p company/prod
```

### Task 4 – Brace Expansion

```bash
mkdir -p project/{dev,test,prod,qa}
```

### Task 5 – Nested Brace Expansion

```bash
mkdir -p project/{dev,test,prod}/{logs,config,backup}
```

### Task 6 – Numbered Directories

```bash
mkdir -p server{1..10}
```

### Task 7 – Hidden Directories

```bash
mkdir .config
mkdir .ssh
mkdir .backup
```

### Task 8 – Complex Company Structure

```bash
mkdir -p company/{development,testing,production}/{app,logs,config,backup}
```

---

## 5. Linux Directory Creation – 20 Hands-on Practice Tasks

**Level: Basic to Advanced**

Try to complete these tasks without looking at the commands.

### Basic Level

**Task 1:** Create a single directory named `devops`.

**Task 2:** Create `dev`, `test`, `prod` and `qa` directories in one command.

**Task 3:** Create a parent directory named `company`.

**Task 4:** Create `company/devops/linux` nested directories.

**Task 5:** Create 5 directories using brace expansion.

### Intermediate Level

**Task 6:** Create `server1` to `server10` directories.

**Task 7:** Create `folder_a` to `folder_z` directories.

**Task 8:** Create a hidden directory named `.backup`.

**Task 9:** Create a directory with spaces in its name.

**Task 10:** Create `dev`, `qa` and `prod`, each containing `logs` and `config`.

### Advanced Level

**Task 11:** Create a project structure with `src`, `bin`, `logs` and `backup`.

**Task 12:** Create `company/development`, `company/testing` and `company/production`.

**Task 13:** Create year directories from 2022 to 2026.

**Task 14:** Create `app1` to `app5`, each with `logs` and `config`.

**Task 15:** Create a nested directory structure without manually creating parent directories.

### Real-Time DevOps Scenarios

**Task 16:** Create a directory inside `/tmp` using an absolute path.

**Task 17:** Create `frontend`, `backend` and `database` directories under `project`.

**Task 18:** Create a Kubernetes directory structure with `pods`, `services`, `deployments` and `configmaps`.

**Task 19:** Create a DevOps project structure with `Linux`, `Git`, `Docker`, `Kubernetes` and `AWS` directories.

**Task 20:** Create a complete company structure with `dev`, `qa`, `staging` and `prod`, each having `app`, `logs`, `config` and `backup`.

---

## 6. How to Verify Directory Structures

### 1. pwd – Present Working Directory

```bash
pwd
```
Displays the current working directory.

### 2. ls – List Directories and Files

```bash
ls
```
Displays files and directories.

### 3. ls -a – Show Hidden Files

```bash
ls -a
```
Displays hidden files and directories.

### 4. ls -l – Detailed Listing

```bash
ls -l
```
Displays permissions, ownership, size and modification time.

### 5. tree – Display Directory Hierarchy

```bash
tree
```
Displays directories in a tree structure.

### 6. find – Find Directories

```bash
find company -type d
```
Finds all directories under company.

---

## 7. Important Linux Interview Questions

**Q1. Which command is used to create a directory in Linux?**

Answer: `mkdir`

**Q2. What is the purpose of mkdir -p?**

Answer: It creates parent directories automatically and avoids errors when the target directory already exists.

**Q3. How do you create multiple directories in one command?**

Answer:
```bash
mkdir dev test prod
```

**Q4. How do you create hidden directories?**

Answer:
```bash
mkdir .backup
```

**Q5. How do you create nested directories?**

Answer:
```bash
mkdir -p company/devops/linux
```

**Q6. How do you create 10 directories in one command?**

Answer:
```bash
mkdir server{1..10}
```

**Q7. How do you verify directory creation?**

Answer:
```bash
ls -l
tree
find . -type d
```

**Q8. What is the difference between absolute and relative paths?**

Answer:
- Absolute path starts from `/`.
- Relative path starts from the current working directory.

---

## 8. Important Commands – Quick Revision

| Command | Purpose |
|---|---|
| `mkdir devops` | Create one directory |
| `mkdir dev test prod` | Create multiple directories |
| `mkdir -p company/dev` | Create nested directories |
| `mkdir -p project/{dev,qa,prod}` | Create directories using brace expansion |
| `mkdir server{1..10}` | Create numbered directories |
| `mkdir folder_{a..z}` | Create alphabetical directories |
| `mkdir .backup` | Create hidden directory |
| `mkdir "my project"` | Create directory with spaces |
| `pwd` | Show current location |
| `ls -a` | Show hidden files |
| `tree` | Show directory hierarchy |
| `find . -type d` | Find directories |

---

## 9. Practice Checklist

- [ ] Task 1 – Single directory
- [ ] Task 2 – Multiple directories
- [ ] Task 3 – Parent directory
- [ ] Task 4 – Nested directories
- [ ] Task 5 – Brace expansion
- [ ] Task 6 – Numbered directories
- [ ] Task 7 – Alphabetical directories
- [ ] Task 8 – Hidden directory
- [ ] Task 9 – Directory with spaces
- [ ] Task 10 – Multiple nested directories
- [ ] Task 11 – Project structure
- [ ] Task 12 – Company structure
- [ ] Task 13 – Year directories
- [ ] Task 14 – Application structure
- [ ] Task 15 – Nested parent creation
- [ ] Task 16 – Absolute path
- [ ] Task 17 – Frontend/backend/database
- [ ] Task 18 – Kubernetes structure
- [ ] Task 19 – DevOps structure
- [ ] Task 20 – Complete company structure

---

## 10. Key Takeaways

1. `mkdir` is used to create directories.
2. `-p` creates parent directories automatically.
3. `{}` is used for brace expansion.
4. `{1..10}` creates numbered directories.
5. `{a..z}` creates alphabetical directories.
6. A directory starting with `.` is hidden.
7. `tree` helps visualize directory structures.
8. `find` helps locate directories.

**Next Topic:** Linux File Creation – Types, Commands & 20 Hands-on Practice Tasks.

Topics include:
- touch
- cat
- echo
- printf
- `>`
- `>>`
- Here Documents (`<<EOF`)
- File creation using text editors
