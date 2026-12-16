Sure ra! 😄 Linux lo Searching anedi chala important topic, especially Linux Administration and DevOps troubleshooting interviews lo.

Linux lo files, directories, text, processes, packages, users, logs, ports, network information ila different types of data search cheyochu.
Linux Searching – Complete Command List
1. File Searching
No.	Command	Purpose
1	find . -type f	Find all files
2	find / -type f	Search files from root
3	"find . -name ""test.txt"""	Search exact filename
4	"find . -iname ""TEST.txt"""	Case-insensitive search
5	"find . -name ""*.txt"""	Find all TXT files
6	"find . -name ""app*"""	Names starting with app
7	"find . -name ""*log"""	Names ending with log
8	"find . -name ""*config*"""	Names containing config
9	find . -type f -empty	Find empty files
10	find . -type f -size +100M	Files larger than 100 MB
2. Directory Searching
No.	Command	Purpose
1	find . -type d	Find all directories
2	"find . -type d -name ""dev"""	Find directory by name
3	"find . -type d -iname ""DEV"""	Case-insensitive search
4	"find . -type d -name ""*log*"""	Find directories containing log
5	find . -type d -empty	Find empty directories
6	find . -type d -user root	Find root-owned directories
7	find . -maxdepth 2 -type d	Search within two levels
3. Content Searching
No.	Command	Purpose
1	"grep ""error"" app.log"	Search a word
2	"grep -i ""error"" app.log"	Ignore case
3	"grep -n ""error"" app.log"	Show line numbers
4	"grep -v ""error"" app.log"	Exclude matching lines
5	"grep -c ""error"" app.log"	Count matching lines
6	"grep -w ""failed"" app.log"	Match whole word
7	"grep -r ""error"" /var/log/"	Recursive search
8	"grep -rn ""error"" /var/log/"	Recursive search with line numbers
9	"grep -l ""error"" *.log"	Show matching filenames
10	"grep -o ""error"" app.log"	Print only matching text
11	"grep -E ""error\|failed"" app.log"	Search multiple patterns (extended regex)
12	"grep -A 3 ""error"" app.log"	Show 3 lines after match
13	"grep -B 3 ""error"" app.log"	Show 3 lines before match
14	"grep -C 3 ""error"" app.log"	Show 3 lines around match
4. Search Files Using Different Commands
No.	Command	Purpose
1	find	Search files and directories
2	locate	Search using indexed database
3	whereis	Find binary, source and manual files
4	which	Find executable path
5	type	Identify command type
6	command -v	Locate a command
7	fd	User-friendly alternative to find (if installed)
8	tree	Explore directory hierarchy
5. Search by Date and Time
No.	Command	Purpose
1	find . -mtime -1	Modified within 1 day
2	find . -mtime +7	Modified more than 7 days ago
3	find . -mmin -30	Modified within 30 minutes
4	find . -atime -1	Accessed within 1 day
5	find . -ctime -1	Metadata changed within 1 day
6	find . -newer reference.txt	Newer than reference file
7	find . -type f -daystart -mtime 0	Modified today since midnight
6. Search by File Size
No.	Command	Purpose
1	find . -size +10M	Larger than 10 MB
2	find . -size -1M	Smaller than 1 MB
3	find . -size 100k	Approximately 100 KB
4	find . -type f -size +500M	Files larger than 500 MB
5	du -ah . \| sort -rh \| head -10	Find 10 largest entries
7. User and Group Searching
No.	Command	Purpose
1	"grep ""root"" /etc/passwd"	Search user entry
2	"grep ""root"" /etc/group"	Search group entry
3	getent passwd username	Find user details
4	getent group groupname	Find group details
5	id username	Display user and group IDs
6	who	Find logged-in users
7	w	Show logged-in users and activity
8	last	Search login history
8. Process Searching
No.	Command	Purpose
1	ps aux	List processes
2	ps aux \| grep nginx	Search nginx process
3	pgrep nginx	Find process ID
4	pgrep -a nginx	Show PID and command
5	pidof nginx	Find process ID by name
6	top	Monitor processes
7	htop	Interactive process monitoring
8	pstree	Display process tree
9. Network and Port Searching
No.	Command	Purpose
1	ss -tulnp	Find listening ports
2	ss -tulnp \| grep 8080	Search port 8080
3	lsof -i :8080	Find process using port 8080
4	netstat -tulnp	Network connections (if installed)
5	ip addr	View IP addresses
6	ip route	View routing table
7	getent hosts google.com	Resolve hostname
8	nslookup google.com	DNS lookup
9	dig google.com	Detailed DNS query
10. Log Searching – DevOps Real-Time
No.	Command	Purpose
1	grep -i error app.log	Find errors
2	grep -i warning app.log	Find warnings
3	grep -i failed app.log	Find failures
4	grep -i timeout app.log	Find timeout errors
5	"grep -n ""500"" access.log"	Find HTTP 500 entries
6	"grep -n ""404"" access.log"	Find HTTP 404 entries
7	tail -f app.log	Monitor live logs
8	journalctl -p err	Find system errors
9	journalctl -u nginx	Search Nginx service logs
10	journalctl --since today	Search today's system logs
11. Package and Software Searching
No.	Command	Purpose
1	apt list --installed	List installed packages
2	apt search nginx	Search packages
3	dpkg -l	List installed Debian packages
4	dpkg -l \| grep nginx	Search installed Nginx package
5	rpm -qa	List installed RPM packages
6	rpm -qa \| grep nginx	Search installed RPM package
12. Search commands – Quick revision
{item.name}

Find files and directories


{item.name}

Search inside file content


{item.name}

Find paths using an index


{item.name}

Find executable path


{item.name}

Find binary and manual locations


{item.name}

Search processes by name


{item.name}

Search network sockets and ports


{item.name}

Search systemd logs


{item.name}

Search system account and name databases


{item.name}

Search and process structured text


{item.name}

Select and manipulate text


{item.name}

Sort search results



13. Your Linux Search Practice Challenge
Try these 15 tasks without looking at the answers.
Search practice progress
0/15

[ ] 1. Find all .log files inside /var/log.

[ ] 2. Find all directories named backup inside the current directory.

[ ] 3. Search the word error inside app.log.

[ ] 4. Search ERROR ignoring uppercase/lowercase.

[ ] 5. Find files larger than 100 MB.

[ ] 6. Find files modified within the last 24 hours.

[ ] 7. Find empty files in the current directory.

[ ] 8. Search for nginx process and display its PID.

[ ] 9. Find which process is using port 8080.

[ ] 10. Find all lines containing HTTP 500 in access.log.

[ ] 11. Find all occurrences of timeout recursively inside /var/log.

[ ] 12. Find the username ravi in /etc/passwd.

[ ] 13. Find all directories owned by root under /tmp.

[ ] 14. Find the 10 largest files under a directory.

[ ] 15. Search today's errors in the Nginx systemd logs.


My suggestion: Linux searching ni 5 major categories ga gurthupettuko:
1. File & Directory Search – find, locate
2. Content Search – grep, awk, sed
3. System Search – ps, pgrep, top
4. Network Search – ss, lsof, netstat
5. Log Search – grep, journalctl, tail
Ee categories strong ga practice chesthe Linux Administration interviews and real-time DevOps troubleshooting ki useful ga untundi.
