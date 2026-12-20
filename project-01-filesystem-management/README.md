# Project 01: Linux File System Management

## Overview

This project involved building and organizing a Linux network operations workspace on a CentOS virtual machine using command-line tools.

The objective was to practice Linux file system management, directory navigation, file creation, file manipulation, and input/output redirection.

## Environment

- Operating System: CentOS Linux
- Virtualization: Oracle VirtualBox
- Interface: Linux command-line terminal

## Project Objectives

- Create a structured directory hierarchy.
- Create and populate documentation files.
- Navigate using absolute and relative paths.
- Copy, move, and rename files.
- Use output redirection to create and append file contents.
- Verify directory structures and file contents.

## Directory Structure

```text
network-operations/
├── backups/
│   ├── routers/
│   │   └── router-backup.txt
│   └── switches/
│       └── switch-backup.txt
├── documentation/
│   ├── network/
│   │   └── network-topology.txt
│   └── servers/
│       └── server-inventory.txt
├── logs/
│   └── system.log
└── reports/
    ├── network-topology-backup.txt
    └── weekly-report.txt
```

## Commands and Skills Practiced

| Command | Purpose |
|---|---|
| pwd | Display current working directory |
| mkdir -p | Create directories and parent directories |
| touch | Create empty files |
| cd | Navigate between directories |
| echo | Write text to files |
| cat | Display file contents |
| cp | Copy files |
| mv | Move and rename files |
| ls -l | List files and directory details |
| tree | Display directory hierarchy |

### Example Commands

Create the directory structure:

```bash
mkdir -p network-operations/{documentation/{network,servers},backups/{switches,routers},logs,reports}
```

Create documentation files:

```bash
touch network-operations/documentation/network/network-topology.txt
```

Copy and rename a file:

```bash
cp network-operations/documentation/network/network-topology.txt network-operations/reports/

mv network-operations/reports/network-topology.txt network-operations/reports/network-topology-backup.txt
```

Append information to an existing file:

```bash
echo "Network documentation reviewed and updated." >> network-operations/reports/weekly-report.txt
```

## Key Learning Outcomes

- Understanding absolute and relative paths.
- Using Bash brace expansion to create multiple directories efficiently.
- Understanding the difference between overwriting (>) and appending (>>) file contents.
- Understanding how cp and mv are used in Linux file management.
- Verifying file existence, directory structure, and file contents.

## Challenges and Troubleshooting

One challenge involved writing multiple lines of text into files using echo.

I initially encountered Bash's continuation prompt when entering multiline commands. I investigated the issue and learned that output redirection can be placed before the command.

I also refreshed my understanding of the mv command for renaming files.

## Additional Learning

Identified further topics for Linux administration practice:

- Exploring the /var/log directory.
- Using journalctl to inspect system logs.
- Filtering logs by service, priority, and boot session.

Note: Sample log entries in the lab documentation were illustrative examples, not logs collected from a production server.

## Project Status

Completed.

This project established the foundation for further Linux administration exercises involving users, groups, permissions, processes, services, and networking.
