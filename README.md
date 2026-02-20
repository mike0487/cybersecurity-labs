# Cybersecurity Labs — Michael Walker

## SQL Injection
**Tools used:** DVWA, Mutillidae, SQLmap, Kali Linux

Performed SQL injection attacks against intentionally vulnerable web 
applications to understand how unsanitized inputs can be exploited. 
Tested both DVWA and Mutillidae at varying security levels, observed 
how SQL errors expose backend query structure, and used SQLmap to 
automate injection testing.

---

## Task Automation
**Tools used:** Bash, Kali Linux, Cron

Built two shell scripts to automate system administration tasks.
The first script backs up a user's home directory into a compressed 
tar archive with a timestamp. The second script checks the backup 
folder and automatically deletes the oldest files when the count 
exceeds a set limit. Scheduled both scripts to run automatically 
using cron.
