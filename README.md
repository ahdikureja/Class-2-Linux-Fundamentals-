The txt file shows all the commands I used to do the assignment and practice my linux skills, I downloaded it right from the ubuntu terminal
# Linux Fundamentals – Class 2

This repository contains my practical work from Class 2, where I explored Linux fundamentals using an Ubuntu server hosted on AWS EC2.

The main goal was to become more comfortable working with the Linux terminal and understand how to manage a server without relying on a graphical interface.

## Environment

- Ubuntu Server 22.04 LTS
- AWS EC2
- Bash
- SSH and SCP
- Nano and Vim

## What I Worked On

### 1. Understanding the Linux System

I explored the operating system, kernel, hardware specifications and different layers of Linux architecture.

Some of the commands covered were:

```bash
cat /etc/os-release
uname -r
lscpu
free -h
lsblk
echo $SHELL
```

### 2. Exploring the File System

I learned how the Linux file system is organized and became familiar with important directories such as `/etc`, `/home`, `/var/log`, `/usr` and `/root`.

Understanding these directories is particularly useful when working with remote servers and locating configuration files or system logs.

### 3. Working with the Terminal

I practised using Bash and learned how Linux commands are structured using commands, options and arguments.

```bash
ls -la
whoami
pwd
whoami && pwd && date
```

### 4. Navigating Directories

I worked with absolute and relative paths and practised moving between directories using commands such as:

```bash
cd ~
cd ..
cd /
cd -
pwd
ls -lh
```

### 5. Managing Files and Directories

I created, copied, renamed, moved and deleted files and directories within a practice environment.

```bash
mkdir linux_lab
touch file1.txt
mkdir -p projects/linux/week1
cp file1.txt backup/
mv file2.txt renamed.txt
```

I also learned why it is important to verify file paths before using recursive deletion commands.

### 6. Editing and Searching Files

I explored different ways to view and edit files directly from the terminal using Nano and Vim.

I also worked with file searching and log monitoring commands:

```bash
cat file1.txt
less logfile.txt
head -n 5 logfile.txt
tail -f /var/log/syslog
find /home -name "*.txt"
```

One useful distinction was understanding that `find` searches the file system directly, while `locate` searches an indexed database.

### 7. Understanding Linux Users

I explored the differences between root, standard and system users, along with how Linux stores user and group information.

This included understanding `/etc/passwd`, `/etc/shadow` and `/etc/group`, as well as the differences between `sudo` and `su`.

### 8. Managing User Accounts

I practised creating and modifying user accounts, configuring login shells, managing passwords and setting password expiration policies.

```bash
sudo useradd -m hamza
sudo passwd hamza
sudo usermod -s /bin/bash hamza
sudo chage -M 90 hamza
```

### 9. Managing Groups

I explored how groups can be used to manage permissions across multiple users instead of configuring access individually.

```bash
sudo groupadd developers
sudo usermod -aG developers hamza
getent group developers
```

I also learned why the `-a` option is important when adding users to supplementary groups.

### 10. File Permissions and Ownership

I worked with symbolic and numeric permissions and explored how file ownership affects access to shared resources.

```bash
chmod 755 script.sh
chmod 644 notes.txt
sudo chown hamza notes.txt
sudo chgrp developers notes.txt
```

The final exercise involved setting up a shared project directory and testing access for users with different group memberships.

## Repository Contents

- `README.md` – Overview of my practical work.
- `class2_commands.txt` – Exported Linux terminal command history.

## Key Takeaways

This lab helped me better understand what happens behind the scenes when working with a Linux server. I found file permissions, user management and administrative privileges particularly relevant because they directly affect how applications and services are managed securely.

Working through these exercises on AWS EC2 also helped connect Linux fundamentals with cloud computing and gave me a stronger foundation for future work involving server administration, DevOps and application deployment.
