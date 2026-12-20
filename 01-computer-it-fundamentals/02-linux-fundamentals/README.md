
# 02 — Linux Fundamentals

Linux is one of the most important operating systems to understand in cybersecurity. Security professionals use Linux for system administration, penetration testing, digital forensics, automation, and security analysis.

This module introduces Linux from the command line, starting with basic navigation and progressing to permissions, processes, and package management.

## Learning Objectives

By completing this phase, you should be able to:

- Explain what Linux is and understand Linux distributions.
- Navigate the Linux filesystem.
- Create, read, edit, copy, move, and delete files.
- Understand users, groups, and permissions.
- Manage processes and system services.
- Install and update software using a package manager.
- Use basic Linux commands confidently.
- Connect to a remote Linux machine using SSH.

## 1. Linux Fundamentals

Study these concepts:

- What is Linux?
- Linux kernel vs. Linux distribution.
- Popular distributions: Ubuntu, Debian, Kali Linux, Fedora.
- Terminal vs. shell.
- Bash fundamentals.
- Root user and standard users.
- Linux filesystem hierarchy.

## 2. Essential Linux Commands

Learn and practice:

| Command | Purpose |
|---|---|
| `pwd` | Display the current directory |
| `ls` | List files and directories |
| `cd` | Change directory |
| `mkdir` | Create a directory |
| `touch` | Create an empty file |
| `cat` | Display file contents |
| `less` | Read files page by page |
| `cp` | Copy files |
| `mv` | Move or rename files |
| `rm` | Remove files |
| `find` | Search for files |
| `grep` | Search text patterns |
| `whoami` | Display the current username |
| `id` | Display user and group IDs |
| `man` | Read command manuals |

## 3. Users and Permissions

Topics:

- Users and groups.
- File ownership.
- Read, write, and execute permissions.
- `chmod`
- `chown`
- `sudo`
- `/etc/passwd`
- `/etc/shadow`

Understand why permissions matter for system security.

## 4. Processes and System Management

Topics:

- What is a process?
- Process IDs (PID).
- Foreground and background processes.
- `ps`
- `top`
- `htop`
- `kill`
- `systemctl`
- Linux services.

## 5. Package Management

Learn how Debian-based distributions manage software:

- `apt update`
- `apt upgrade`
- `apt install`
- `apt remove`
- `dpkg`

Understand the difference between updating package information and upgrading installed packages.

## 6. SSH and Remote Access

Topics:

- What is SSH?
- SSH client and server.
- SSH authentication.
- Connecting to a remote Linux machine.
- Basic SSH configuration.

Practice only with your own machines or authorized lab environments.

## Practical Exercises

### Exercise 1 — Filesystem Navigation

- [ ] Display your current directory using `pwd`.
- [ ] List files using `ls`.
- [ ] Navigate to `/home`.
- [ ] Return to your home directory.
- [ ] Explore `/etc`, `/var`, and `/tmp`.

### Exercise 2 — File Management

- [ ] Create a directory named `linux-practice`.
- [ ] Create three text files inside it.
- [ ] Write text into one file.
- [ ] Display its contents.
- [ ] Copy one file.
- [ ] Rename another file.
- [ ] Remove a test file.

### Exercise 3 — Permissions

- [ ] Create a file named `permissions.txt`.
- [ ] Inspect its permissions using `ls -l`.
- [ ] Change its permissions using `chmod`.
- [ ] Explain the difference between read, write, and execute.
- [ ] Restore sensible permissions.

### Exercise 4 — Users and Processes

- [ ] Run `whoami`.
- [ ] Run `id`.
- [ ] List running processes using `ps`.
- [ ] Monitor processes using `top`.
- [ ] Explain what a PID is.

### Exercise 5 — Linux Package Management

- [ ] Inspect your distribution.
- [ ] Learn how `apt update` works.
- [ ] Search for a package using `apt search`.
- [ ] Read the manual for `apt`.

Do not run commands you do not understand, especially commands involving `sudo`, `rm`, or system configuration.

## Free Learning Resources

### 1. Linux Journey
https://labex.io/linuxjourney

- Linux fundamentals.
- Command-line navigation.
- Text manipulation.
- Users and permissions.
- Processes and package management.
- Interactive terminal practice.

### 2. Ubuntu — Linux Command Line for Beginners
https://ubuntu.com/os/docs/latest/tutorial/learn-the-command-line/the-linux-command-line-for-beginners/

- Terminal fundamentals.
- Filesystem navigation.
- Creating and manipulating files.
- Command chaining.
- Administrator privileges.

### 3. OverTheWire — Bandit
https://overthewire.org/wargames/bandit/

- Hands-on Linux command-line challenges.
- File and directory operations.
- SSH connections.
- Searching and reading files.
- Permissions and basic shell skills.

Start at Level 0 and progress independently.

### 4. Linux Manual Pages
https://man7.org/linux/man-pages/

- Official-style reference documentation for Linux commands and system interfaces.
- Learn to use manual pages to understand command options.

## Completion Checklist

- [ ] I understand Linux distributions and the Linux filesystem.
- [ ] I can navigate directories using the terminal.
- [ ] I can create and manipulate files.
- [ ] I understand Linux users and permissions.
- [ ] I can inspect and manage processes.
- [ ] I understand basic package management.
- [ ] I understand SSH fundamentals.
- [ ] I completed the practical exercises.
- [ ] I completed OverTheWire Bandit Level 0–5.

## Next Phase

**03 — Networking Fundamentals**

Learn IP addressing, TCP/IP, DNS, ports, protocols, routing, and network troubleshooting.
