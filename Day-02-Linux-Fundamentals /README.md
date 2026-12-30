# Day 02 – Kali Linux Setup and Linux Fundamentals

## Objective
Set up and access Kali Linux in Oracle VirtualBox and develop practical Linux command-line skills.

## Environment
- Host OS: Windows 11
- Virtualisation software: Oracle VirtualBox
- Guest OS: Kali Linux
- Virtual machine: Kali Linux 2026.4
- User account: kali

## 1. Kali Linux Setup
- Downloaded and extracted the official Kali Linux VirtualBox image.
- Added the virtual machine using its `.vbox` configuration file.
- Resolved a virtual disk permission issue.
- Successfully booted Kali Linux and logged in.

## 2. Linux Basic Commands

| Command |                         | Purpose |
|---|---|
| `whoami` |                    Identify the current user |
| `pwd` |                      Display the current directory |
| `ls` |                        List files and directories |
| `ls -la` |                  Show hidden files and detailed information |
| `ls -l` |                      Display file permissions and ownership |
| `cd` |                       Change directory |
| `cd ..` |                     Move to the parent directory |
| `mkdir` |                           Create directories |
| `touch` |                        Create empty files |
| `echo` |                      Display or write text |
| `cat` |                      Display file contents |
| `cp` |                       Copy files |
| `mv` |                    Move or rename files |
| `rm` |                      Remove files |
| `chmod` |                  Change file permissions |

## 3. File Management Practical
- Created a `CyberLab` directory.
- Created Linux, Networking, Scanning, Logs and Reports subdirectories.
- Created `lab-notes.txt`.
- Wrote and appended text using `echo`, `>` and `>>`.
- Read file contents using `cat`.
- Copied and moved a backup file.
- Renamed the backup report.
- Created and deleted a temporary practice file.

## 4. Linux File Permissions

Learned the three basic permissions:
- Read (`r`) = 4
- Write (`w`) = 2
- Execute (`x`) = 1

Practised numeric permission notation and applied:

```bash
chmod 600 lab-notes.txt
```

This gives the owner read and write permissions, while group and others have no permissions.

## 5. Lab Directory Structure

```text
CyberLab/
├── Linux/
│   └── lab-notes.txt
├── Networking/
├── Scanning/
├── Logs/
└── Reports/
    └── linux-practice-report.txt
```

## Learning Outcomes
- Successfully accessed Kali Linux.
- Used basic Linux terminal commands.
- Navigated the Linux filesystem.
- Created and managed files and directories.
- Understood file permissions and access control.
- Organised a cybersecurity practice workspace.

## Next Steps
Study networking fundamentals, including IP addressing, MAC addresses, DNS, TCP/UDP, ports and practical network commands.
