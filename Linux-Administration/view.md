# Linux File Viewing – Types, Commands & Hands-on Practice

## 1. Introduction

Linux File Viewing is the process of displaying, reading, monitoring and analyzing file contents using Linux commands.

Linux administrators and DevOps engineers frequently use file viewing commands to read configuration files, check application logs, troubleshoot errors and monitor production systems.

### Why do we use File Viewing Commands?

- To read file contents.
- To view large files.
- To check application logs.
- To monitor live log updates.
- To search specific words or errors.
- To display specific lines.
- To analyze application and system information.
- To troubleshoot production issues.

---

# 2. Linux File Viewing – Command Reference

## A. Basic File Viewing Commands

| No. | Command | Purpose |
|---|---|---|
| 1 | `cat file.txt` | Display complete file |
| 2 | `tac file.txt` | Display file in reverse line order |
| 3 | `less file.txt` | View file page by page |
| 4 | `more file.txt` | View file one screen at a time |
| 5 | `nl file.txt` | Display file with line numbers |
| 6 | `cat -n file.txt` | Show line numbers including blank lines |
| 7 | `cat -b file.txt` | Number non-empty lines |
| 8 | `rev file.txt` | Reverse characters in each line |

## B. View Beginning and Ending of Files

| No. | Command | Purpose |
|---|---|---|
| 9 | `head file.txt` | Display first 10 lines |
| 10 | `head -n 5 file.txt` | Display first 5 lines |
| 11 | `head -c 20 file.txt` | Display first 20 bytes |
| 12 | `tail file.txt` | Display last 10 lines |
| 13 | `tail -n 5 file.txt` | Display last 5 lines |
| 14 | `tail -c 20 file.txt` | Display last 20 bytes |
| 15 | `tail -f app.log` | Monitor live log updates |
| 16 | `tail -F app.log` | Follow log through rotation and recreation |

## C. Search and Display Specific Content

| No. | Command | Purpose |
|---|---|---|
| 17 | `grep "error" file.txt` | Search a word |
| 18 | `grep -i "error" file.txt` | Case-insensitive search |
| 19 | `grep -n "error" file.txt` | Show matching line numbers |
| 20 | `grep -v "error" file.txt` | Display lines without matching word |
| 21 | `grep -c "error" file.txt` | Count matching lines |
| 22 | `sed -n '5p' file.txt` | Display line 5 |
| 23 | `sed -n '5,10p' file.txt` | Display lines 5–10 |
| 24 | `awk 'NR==5' file.txt` | Display line 5 |
| 25 | `awk 'NR>=5 && NR<=10' file.txt` | Display lines 5–10 |

## D. Advanced File Viewing Commands

| No. | Command | Purpose |
|---|---|---|
| 26 | `cut -d':' -f1 /etc/passwd` | Extract first field |
| 27 | `sort file.txt` | Display sorted content |
| 28 | `uniq file.txt` | Remove adjacent duplicate lines |
| 29 | `wc -l file.txt` | Count lines |
| 30 | `wc -w file.txt` | Count words |
| 31 | `wc -c file.txt` | Count bytes |
| 32 | `od -c file.txt` | Display character representation |
| 33 | `xxd file.txt` | Display hexadecimal representation |
| 34 | `strings file.txt` | Extract readable strings |
| 35 | `file file.txt` | Identify file type |

---

# 3. Detailed Explanation – File Viewing Commands

## A. Basic File Viewing

### 1. cat – Display Complete File

Displays the complete file content.

```bash
cat file.txt
```

### 2. tac – Reverse Line Order

Displays the file content from the last line to the first line.

```bash
tac file.txt
```

### 3. less – View Large Files

Opens a file page by page. Useful for large log files.

```bash
less file.txt
```

Press `q` to quit.

### 4. more – View One Screen at a Time

Displays file content one screen at a time.

```bash
more file.txt
```

### 5. nl – Display Line Numbers

Displays file content with line numbers.

```bash
nl file.txt
```

### 6. cat -n – Number All Lines

Displays line numbers including blank lines.

```bash
cat -n file.txt
```

### 7. cat -b – Number Non-empty Lines

Displays line numbers only for non-empty lines.

```bash
cat -b file.txt
```

### 8. rev – Reverse Characters

Reverses characters in each line.

```bash
rev file.txt
```

---

## B. View Beginning and Ending of Files

### 9. head – First 10 Lines

Displays the first 10 lines by default.

```bash
head file.txt
```

### 10. head -n – First 5 Lines

Displays the first 5 lines.

```bash
head -n 5 file.txt
```

### 11. head -c – First 20 Bytes

Displays the first 20 bytes.

```bash
head -c 20 file.txt
```

### 12. tail – Last 10 Lines

Displays the last 10 lines by default.

```bash
tail file.txt
```

### 13. tail -n – Last 5 Lines

Displays the last 5 lines.

```bash
tail -n 5 file.txt
```

### 14. tail -c – Last 20 Bytes

Displays the last 20 bytes.

```bash
tail -c 20 file.txt
```

### 15. tail -f – Monitor Live Logs

Continuously monitors new lines added to a log file.

```bash
tail -f app.log
```

Press `Ctrl + C` to stop monitoring.

### 16. tail -F – Follow Log Rotation

Continues following a log file even when it is rotated or recreated.

```bash
tail -F app.log
```

**Difference between tail -f and tail -F:**

| Feature | tail -f | tail -F |
|---|---|---|
| Follow new content | Yes | Yes |
| Follow recreated file | Not reliably | Yes |
| Retry if file is missing | No | Yes |
| Log rotation handling | Limited | Better |

---

## C. Search and Display Specific Content

### 17. grep – Search a Word

Searches for a specific word.

```bash
grep "error" file.txt
```

### 18. grep -i – Ignore Case

Searches without considering uppercase or lowercase.

```bash
grep -i "error" file.txt
```

### 19. grep -n – Show Line Numbers

Displays matching lines with their line numbers.

```bash
grep -n "error" file.txt
```

### 20. grep -v – Invert Search

Displays lines that do not contain the specified word.

```bash
grep -v "error" file.txt
```

### 21. grep -c – Count Matching Lines

Counts the number of matching lines.

```bash
grep -c "error" file.txt
```

### 22. sed – Display Specific Line

Displays only line number 5.

```bash
sed -n '5p' file.txt
```

### 23. sed – Display Line Range

Displays lines 5 to 10.

```bash
sed -n '5,10p' file.txt
```

### 24. awk – Display Specific Line

Displays line number 5.

```bash
awk 'NR==5' file.txt
```

### 25. awk – Display Line Range

Displays lines 5 to 10.

```bash
awk 'NR>=5 && NR<=10' file.txt
```

---

## D. Advanced File Viewing Commands

### 26. cut – Extract Specific Fields

Extracts usernames from `/etc/passwd`.

```bash
cut -d':' -f1 /etc/passwd
```

Explanation:
- `-d` specifies the delimiter.
- `:` is the delimiter.
- `-f1` selects the first field.

### 27. sort – Sort File Content

Displays content in sorted order.

```bash
sort file.txt
```

### 28. uniq – Remove Adjacent Duplicate Lines

Removes consecutive duplicate lines.

```bash
uniq file.txt
```

To remove duplicates regardless of their original positions:

```bash
sort file.txt | uniq
```

### 29. wc -l – Count Lines

```bash
wc -l file.txt
```

### 30. wc -w – Count Words

```bash
wc -w file.txt
```

### 31. wc -c – Count Bytes

```bash
wc -c file.txt
```

### 32. od – Display Character Representation

Displays file content in different representations.

```bash
od -c file.txt
```

### 33. xxd – Hexadecimal Representation

Displays file content in hexadecimal format.

```bash
xxd file.txt
```

### 34. strings – Extract Readable Strings

Extracts printable text from binary files.

```bash
strings file.txt
```

### 35. file – Identify File Type

Identifies the type of a file.

```bash
file file.txt
```

---

# 4. Important Differences – File Viewing Commands

## cat vs tac

| cat | tac |
|---|---|
| Displays lines in normal order | Displays lines in reverse order |
| First line appears first | Last line appears first |
| `cat file.txt` | `tac file.txt` |

## less vs more

| less | more |
|---|---|
| Supports forward and backward navigation | Primarily forward navigation |
| Suitable for large files | Suitable for simple page-by-page viewing |
| Supports searching | Supports basic searching |

## head vs tail

| head | tail |
|---|---|
| Displays beginning of file | Displays end of file |
| Default 10 lines | Default 10 lines |
| `head file.txt` | `tail file.txt` |

## tail -f vs tail -F

| tail -f | tail -F |
|---|---|
| Follows the opened file | Follows the filename |
| Limited rotation handling | Handles rotation and recreation |
| Does not retry missing files | Retries missing files |

## grep vs sed vs awk

| Command | Main Purpose |
|---|---|
| grep | Search matching content |
| sed | Select or transform text |
| awk | Process text using fields and conditions |

---

# 5. Linux File Viewing – 30 Hands-on Practical Tasks

**Level: Basic to Advanced**

Practice these tasks in your Ubuntu terminal.

## Basic Level

**Task 1:** Display the complete content of test.txt using cat.

**Task 2:** Display file content in reverse line order using tac.

**Task 3:** View a large file using less.

**Task 4:** View a file using more.

**Task 5:** Display file content with line numbers using nl.

**Task 6:** Display file content with line numbers using cat -n.

**Task 7:** Display only non-empty line numbers using cat -b.

**Task 8:** Reverse characters in every line using rev.

## Intermediate Level

**Task 9:** Display the first 10 lines using head.

**Task 10:** Display the first 5 lines using head.

**Task 11:** Display the first 20 bytes of a file.

**Task 12:** Display the last 10 lines using tail.

**Task 13:** Display the last 5 lines using tail.

**Task 14:** Display the last 20 bytes of a file.

**Task 15:** Monitor a log file continuously using tail -f.

**Task 16:** Monitor a log file using tail -F.

## Advanced Level

**Task 17:** Search for the word error using grep.

**Task 18:** Search for ERROR ignoring case.

**Task 19:** Display matching lines with line numbers.

**Task 20:** Display lines that do not contain error.

**Task 21:** Count lines containing error.

**Task 22:** Display only line number 5 using sed.

**Task 23:** Display lines 5 to 10 using sed.

**Task 24:** Display line number 5 using awk.

**Task 25:** Display lines 5 to 10 using awk.

## Real-Time Linux Administration Tasks

**Task 26:** Extract usernames from `/etc/passwd` using cut.

**Task 27:** Sort the contents of a file.

**Task 28:** Remove adjacent duplicate lines using uniq.

**Task 29:** Count total lines, words and bytes using wc.

**Task 30:** Identify file type using file.

---

# 6. Real-Time DevOps Production Troubleshooting Scenarios

These commands are especially useful for production Linux troubleshooting.

| No. | Scenario | Command |
|---|---|---|
| 1 | Check live application logs | `tail -f app.log` |
| 2 | Find application errors | `grep -i "error" app.log` |
| 3 | Check latest 50 log lines | `tail -n 50 app.log` |
| 4 | Check first 20 log lines | `head -n 20 app.log` |
| 5 | Find HTTP 500 errors | `grep "500" access.log` |
| 6 | Search timeout errors | `grep -i "timeout" app.log` |
| 7 | Monitor multiple log files | `tail -f app.log error.log` |
| 8 | Check log line count | `wc -l app.log` |
| 9 | Find authentication failures | `grep -i "failed" /var/log/auth.log` |
| 10 | Follow logs after rotation | `tail -F app.log` |
| 11 | Find errors with line numbers | `grep -in "error" app.log` |
| 12 | View last 100 application logs | `tail -n 100 app.log` |

**Note:** Log file paths vary by Linux distribution and application. For example, some systems use `/var/log/secure` instead of `/var/log/auth.log`.

---

# 7. Important less Command Shortcuts

When using `less file.txt`, these shortcuts are useful.

| Shortcut | Purpose |
|---|---|
| `Space` | Next page |
| `b` | Previous page |
| `/error` | Search for error |
| `n` | Next match |
| `N` | Previous match |
| `g` | Beginning of file |
| `G` | End of file |
| `q` | Exit |

### Practical Example

```bash
less app.log
```

Inside less:

```text
/error
n
N
G
g
q
```

---

# 8. Important grep Options – Quick Reference

| Option | Purpose | Example |
|---|---|---|
| `-i` | Ignore case | `grep -i error app.log` |
| `-n` | Show line numbers | `grep -n error app.log` |
| `-v` | Invert matching | `grep -v error app.log` |
| `-c` | Count matching lines | `grep -c error app.log` |
| `-r` | Recursive search | `grep -r error /var/log/` |
| `-w` | Match whole words | `grep -w error app.log` |
| `-l` | Show matching filenames | `grep -l error *.log` |
| `-A 3` | Show 3 lines after match | `grep -A 3 error app.log` |
| `-B 3` | Show 3 lines before match | `grep -B 3 error app.log` |
| `-C 3` | Show 3 lines around match | `grep -C 3 error app.log` |

---

# 9. Important Verification Commands – Quick Revision

| Command | Purpose |
|---|---|
| `cat file.txt` | Display complete content |
| `less file.txt` | Read large files |
| `head file.txt` | View beginning |
| `tail file.txt` | View ending |
| `tail -f app.log` | Monitor live logs |
| `grep "error" app.log` | Search errors |
| `sed -n '5p' file.txt` | Display a specific line |
| `awk 'NR==5' file.txt` | Display a specific line |
| `cut -d':' -f1 /etc/passwd` | Extract first field |
| `sort file.txt` | Sort content |
| `uniq file.txt` | Remove adjacent duplicates |
| `wc -l file.txt` | Count lines |
| `file file.txt` | Identify file type |

---

# 10. Linux File Viewing – Interview Questions

**Q1. Which command is used to display complete file content?**

Answer: `cat`

**Q2. What is the difference between cat and tac?**

Answer:
- `cat` displays content in normal line order.
- `tac` displays content in reverse line order.

**Q3. Which command is useful for viewing large files?**

Answer: `less`

**Q4. What is the difference between head and tail?**

Answer:
- `head` displays the beginning of a file.
- `tail` displays the ending of a file.

**Q5. How do you monitor live application logs?**

Answer:

```bash
tail -f app.log
```

**Q6. What is the difference between tail -f and tail -F?**

Answer: `tail -F` retries when a file is missing and follows the filename across log rotation and recreation.

**Q7. How do you search for errors without considering uppercase or lowercase?**

Answer:

```bash
grep -i "error" app.log
```

**Q8. How do you display matching lines with line numbers?**

Answer:

```bash
grep -n "error" app.log
```

**Q9. How do you display a specific line using sed?**

Answer:

```bash
sed -n '5p' file.txt
```

**Q10. How do you display a specific line using awk?**

Answer:

```bash
awk 'NR==5' file.txt
```

**Q11. What is the purpose of wc?**

Answer: It counts lines, words and bytes.

**Q12. What is the purpose of cut?**

Answer: It extracts selected fields or columns from text.

**Q13. What is the difference between sort and uniq?**

Answer:
- `sort` sorts lines.
- `uniq` removes adjacent duplicate lines.

**Q14. Which command identifies file types?**

Answer:

```bash
file file.txt
```

**Q15. How do you find HTTP 500 errors in application logs?**

Answer:

```bash
grep "500" access.log
```

---

# 11. Practice Checklist – 30 Tasks

- [ ] Task 1 – cat
- [ ] Task 2 – tac
- [ ] Task 3 – less
- [ ] Task 4 – more
- [ ] Task 5 – nl
- [ ] Task 6 – cat -n
- [ ] Task 7 – cat -b
- [ ] Task 8 – rev
- [ ] Task 9 – head
- [ ] Task 10 – head -n
- [ ] Task 11 – head -c
- [ ] Task 12 – tail
- [ ] Task 13 – tail -n
- [ ] Task 14 – tail -c
- [ ] Task 15 – tail -f
- [ ] Task 16 – tail -F
- [ ] Task 17 – grep
- [ ] Task 18 – grep -i
- [ ] Task 19 – grep -n
- [ ] Task 20 – grep -v
- [ ] Task 21 – grep -c
- [ ] Task 22 – sed
- [ ] Task 23 – sed range
- [ ] Task 24 – awk
- [ ] Task 25 – awk range
- [ ] Task 26 – cut
- [ ] Task 27 – sort
- [ ] Task 28 – uniq
- [ ] Task 29 – wc
- [ ] Task 30 – file

---

# 12. Key Takeaways

1. `cat` displays complete file content.
2. `tac` displays lines in reverse order.
3. `less` is useful for reading large files.
4. `head` displays the beginning of a file.
5. `tail` displays the ending of a file.
6. `tail -f` monitors live log updates.
7. `grep` searches for specific content.
8. `sed` displays or transforms selected text.
9. `awk` processes text using patterns and conditions.
10. `cut` extracts selected fields.
11. `sort` sorts file content.
12. `uniq` removes adjacent duplicate lines.
13. `wc` counts lines, words and bytes.
14. `file` identifies file types.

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
- find by filename
- find by extension
- find by size
- find by permissions
- find by owner
- find by modification time
- Real-time DevOps troubleshooting scenarios
