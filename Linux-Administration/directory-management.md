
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

different methods, including touch, cat, echo, printf, >, >> and Here Documents.
