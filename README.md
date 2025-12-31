# OVER_THE_WIRE_BANDIT

## LEVEL 0

**Objective**

Connect to the Bandit server using SSH.

**Commands Used**

ssh bandit0@bandit.labs.overthewire.org -p 2220

**Detailed Explanation**

SSH (Secure Shell) is a protocol used to securely access remote systems over a network.  
`bandit0` is the username provided for the first level.  
`bandit.labs.overthewire.org` is the remote Bandit server.  
Port `2220` is used instead of the default SSH port `22` for security isolation.  
This level introduces basic remote authentication and SSH usage.

**Outcome (Flag)**

bandit0
## LEVEL 0 --> LEVEL 1
**Objective**

Read the password stored in a file named `readme`.

**Commands Used**

ls  
cat readme

**Detailed Explanation**

The `ls` command lists the files in the current directory.  
A file named `readme` exists and contains the password for the next level.  
The `cat` command is used to display the contents of the file.

**Outcome (Flag)**

ZjLjTmM6FvvyRnrb2rfNWOZOTa6ip5If

## LEVEL 1 --> LEVEL 2

**Objective**

Read a file named `-`.

**Commands Used**

ls  
cat ./-

**Detailed Explanation**

Files starting with `-` are treated as command options.  
Using `./` specifies the current directory and forces the shell to treat `-` as a filename.

**Outcome (Flag)**

263JGJPfgU6LtdEvgfWU1XP5yac29mFx

## LEVEL 2 --> LEVEL 3

**Objective**

Read a file that contains spaces in its name.

**Commands Used**

ls  
cat ./--spaces\ in\ this\ filename--

**Detailed Explanation**

Spaces separate arguments in shell commands.  
The backslash (`\`) escapes spaces so the shell treats the entire string as one filename.

**Outcome (Flag)**

MNk8KNH3Usiio41PRUEoDFPqfxLPlSmx

## LEVEL 3 --> LEVEL 4

**Objective**

Find the password stored in a hidden file inside the `inhere` directory.

**Commands Used**

ls  
cd inhere  
ls -la  
cat .hidden

**Detailed Explanation**

Hidden files start with a dot (`.`).  
The `-a` option in `ls` displays hidden files.  
The hidden file contains the password.

**Outcome (Flag)**

2WmrDFRmJIq3IPxneAaMGhap0pFhF3NJ

## LEVEL 4 --> LEVEL 5
**Objective**

Find the only human-readable file in the directory.

**Commands Used**

cd inhere  
file ./*  
cat ./-file07

**Detailed Explanation**

The `file` command checks file types.  
Only one file is ASCII text, meaning it is human-readable.

**Outcome (Flag)**

4oQYVPkxZOOEOO5pTW81FB8j8lxXGUQw

## LEVEL 5 --> LEVEL 6
**Objective**

Find a file that is readable, exactly 1033 bytes, and not executable.

**Commands Used**

find . -type f -size 1033c -readable ! -executable  
cat ./maybehere07/.file2

**Detailed Explanation**

The `find` command searches files using size and permission filters.  
Only one file matches all conditions.

**Outcome (Flag)**

HWasnPhtq9AVKe0dmk45nxy20cvUa6EG


## LEVEL 6 --> LEVEL 7
### **LEVEL 7**

**Objective**

Locate a file owned by user bandit7 and group bandit6.

**Commands Used**

find / -type f -size 33c -user bandit7 -group bandit6 2>/dev/null  
cat /var/lib/dpkg/info/bandit7.password

**Detailed Explanation**

Searching from root finds files across the system.  
Permission errors are suppressed using redirection to `/dev/null`.

**Outcome (Flag)**

morbNTDkSW6jIlUc0ymOdMaLnOlFVAaj

## LEVEL 7 --> LEVEL 8

**Objective**

Find the password located next to the word `millionth`.

**Commands Used**

grep millionth data.txt

**Detailed Explanation**

The `grep` command searches text files for matching patterns.

**Outcome (Flag)**

dfwvzFQi4mU0wfNbFOe9RoWskMLg7eEc

## LEVEL 8 --> LEVEL 9
**Objective**

Find the only unique line in the file.

**Commands Used**

sort data.txt | uniq -u

**Detailed Explanation**

`sort` groups identical lines together.  
`uniq -u` outputs only lines that appear once.

**Outcome (Flag)**

4CKMh1JI91bUIZZPXDqGanal4xvAg0JM

## LEVEL 9 --> LEVEL 10
**Objective**

Extract the readable string preceded by `=`.

**Commands Used**

strings data.txt | grep "="

**Detailed Explanation**

Binary files may contain readable strings.  
The `strings` command extracts printable characters.

**Outcome (Flag)**

FGUW5ilLVJrxX9kMYMmlN4MgbpfMiqey

## LEVEL 10 --> LEVEL 11
**Objective**

Decode Base64 encoded data.

**Commands Used**

base64 -d data.txt

**Detailed Explanation**

Base64 encoding converts binary data into ASCII text.  
The `-d` option decodes it back to readable form.

**Outcome (Flag)**

dtR173fZKb0RRsDFSGsg2RWnpNVj3qRr


## LEVEL 11 --> LEVEL 12
**Objective**

Decode ROT13 encrypted text.

**Commands Used**

tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt

**Detailed Explanation**

ROT13 shifts letters by 13 positions.  
The `tr` command performs character substitution.

**Outcome (Flag)**

7x16WNeHIi5YkIhWsfFIqoognUTyj9Q4

## LEVEL 12 --> LEVEL 13
**Objective**

Extract a repeatedly compressed file.

**Commands Used**

xxd -r data.txt > data.bin  
file data.bin

**Detailed Explanation**

The file is a hex dump of compressed data.  
It must be converted back to binary and extracted repeatedly.

**Outcome (Flag)**

FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn

## LEVEL 13 --> LEVEL 14
**Objective**

Login using an SSH private key.

**Commands Used**

ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220  
cat /etc/bandit_pass/bandit14

**Detailed Explanation**

SSH key authentication replaces passwords.  
Only users with the private key can log in.

**Outcome (Flag)**

MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS

## LEVEL 14 --> LEVEL 15
**Objective**

Send the password to a service using Telnet.

**Commands Used**

telnet localhost 30000

**Detailed Explanation**

Telnet connects to TCP services and sends data in plaintext.

**Outcome (Flag)**

8xCjnmgoKbGLhHFAZlGE5Tmu4M2tKJQo

## LEVEL 15 --> LEVEL 16
**Objective**

Send the password securely using SSL/TLS.

**Commands Used**

openssl s_client -connect localhost:30001 -ign_eof

**Detailed Explanation**

This command establishes an encrypted SSL connection to the service.

**Outcome (Flag)**

kSkvUpMQ7lBYyCM4GBPvCvT1BfWRy0Dx

## LEVEL 16 --> LEVEL 17
**Objective**

Scan ports to retrieve an SSH private key.

**Commands Used**

nmap -p 31000-32000 localhost  
openssl s_client -connect localhost:31790 -ign_eof

**Detailed Explanation**

Only one service uses SSL and returns a private key.

**Outcome (Flag)**

SSH PRIVATE KEY OBTAINED

## LEVEL 17 --> LEVEL 18
**Objective**

Find the changed password between two files.

**Commands Used**

diff passwords.old passwords.new

**Detailed Explanation**

The password is the only modified line between the files.

**Outcome (Flag)**

x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO

## LEVEL 18 --> LEVEL 19
**Objective**

Bypass automatic logout.

**Commands Used**

ssh -T bandit18@bandit.labs.overthewire.org -p 2220  
cat readme

**Detailed Explanation**

Disabling the interactive shell prevents `.bashrc` execution.

**Outcome (Flag)**

cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8

## LEVEL 19 --> LEVEL 20
**Objective**

Use a SUID binary to read a protected file.

**Commands Used**

./bandit20-do cat /etc/bandit_pass/bandit20

**Detailed Explanation**

SUID binaries run with the file owner’s privileges.

**Outcome (Flag)**

0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO

## LEVEL 20 --> LEVEL 21
**Objective**

Send the correct password through a TCP listener.

**Commands Used**

nc -lvnp 12345  
./suconnect 12345

**Detailed Explanation**

Netcat listens for connections while the binary verifies the password.

**Outcome (Flag)**

EeoULMCra2q0dSkYj561DX7s1CpBuOBt

## LEVEL 21 --> LEVEL 22
**Objective**

Extract the password from a cron job output.

**Commands Used**

cat /etc/cron.d/cronjob_bandit22  
cat /tmp/t7O6lds9S0RqQh9aMcz6ShpAoZKF7fgv

**Detailed Explanation**

The cron job copies the password to a readable file in `/tmp`.

**Outcome (Flag)**

tRae0UfB9v0UzbCdn9cY0gQnds9GF58Q

## LEVEL 22 --> LEVEL 23
**Objective**

Reverse engineer a cron script using hashing.

**Commands Used**

cat /usr/bin/cronjob_bandit23.sh

**Detailed Explanation**

The script hashes the username to generate the password filename.

**Outcome (Flag)**

OZf11i0IjMVN551jX3CmStKLYqjk54Ga

## LEVEL 23 --> LEVEL 24
**Objective**

Exploit a cron job that executes user scripts.

**Commands Used**

echo "cat /etc/bandit_pass/bandit24 > /tmp/pass24" > script.sh  
chmod 777 script.sh

**Detailed Explanation**

The cron job executes and deletes all scripts in a directory.

**Outcome (Flag)**

gb8KRRCsshuZXI0tUuR6ypOFjiZbf3G8

## LEVEL 24 --> LEVEL 25
**Objective**

Brute-force a 4-digit PIN.

**Commands Used**

python3 brute.py | nc localhost 30002

**Detailed Explanation**

The service allows multiple attempts over one connection.

**Outcome (Flag)**

iCi86ttT4KSNe1armKiwbQNmB3YJP3q4

## LEVEL 25 --> LEVEL 26
**Objective**

Escape a restricted shell.

**Commands Used**

ssh -i bandit26.sshkey bandit26@localhost -p 2220

**Detailed Explanation**

The shell uses `more`, which allows escaping into `vi` and spawning bash.

**Outcome (Flag)**

s0773xxkk0MXfdqOfPRVr9L3jJBUOgCZ

## LEVEL 26 --> LEVEL 27
**Objective**

Use another SUID binary.

**Commands Used**

./bandit27-do cat /etc/bandit_pass/bandit27

**Detailed Explanation**

The SUID binary executes commands as the next user.

**Outcome (Flag)**

upsNCc7vzaRDx6oZC6GiR6ERwe1MowGB

## LEVEL 27 --> LEVEL 28
**Objective**

Extract credentials from a Git repository.

**Commands Used**

git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo  
cat README

**Detailed Explanation**

Sensitive information is stored in the repository.

**Outcome (Flag)**

Yz9IpL0sBcCeuG7m9uQFt8ZNpS4HZRcN

## LEVEL 28 --> LEVEL 29
**Objective**

Recover credentials from Git history.

**Commands Used**

git log  
git checkout <commit>  
cat README.md

**Detailed Explanation**

Deleted secrets remain accessible in Git history.

**Outcome (Flag)**

4pT1t5DENaYuqnqvadYs1oE4QLCdjmJ7

## LEVEL 29 --> LEVEL 30
**Objective**

Find credentials in a different Git branch.

**Commands Used**

git branch -r  
git checkout dev  
cat README.md

**Detailed Explanation**

Credentials were hidden in a non-default branch.

**Outcome (Flag)**

qp30ex3VLz5MDG1n91YowTv4Q8l7CDZL

## LEVEL 30 --> LEVEL 31
### **LEVEL 31**

**Objective**

Inspect Git tags for secrets.

**Commands Used**

git tag  
git show secret

**Detailed Explanation**

Tags can store snapshots containing sensitive data.

**Outcome (Flag)**

OoffzGDlzhAlerFJ2cAiz1D41JW1Mhmt

## LEVEL 31 --> LEVEL 32
### **LEVEL 32**

**Objective**

Push a specific file to a Git repository.

**Commands Used**

echo "May I come in?" > key.txt  
git add key.txt  
git commit -m "add key"  
git push

**Detailed Explanation**

The server validates the pushed content before revealing the password.

**Outcome (Flag)**

rmCBvG56y58BXzv98yZGd07ATVL5dW8y

## LEVEL 32 --> LEVEL 33
### **LEVEL 33**

**Objective**

Escape an uppercase-only shell.

**Commands Used**

$0  
cat /etc/bandit_pass/bandit33

**Detailed Explanation**

`$0` spawns a new shell, bypassing uppercase restrictions.

**Outcome (Flag)**

odHo63fHiFqcWWJG9rLiLDtPm45KzUKy

## LEVEL 33 --> LEVEL 34
**Objective**

Complete the Bandit wargame.

**Outcome**

All available Bandit levels successfully completed.  
Level 34 does not exist.

