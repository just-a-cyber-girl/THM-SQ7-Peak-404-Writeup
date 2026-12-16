# 04 — High Camp BLUE: Privilege Escalation

## 1. Introduction

High Camp BLUE is the next stage of TryHackMe Advent of Cyber 2026 Side Quest: Peak 404.

This stage focuses on Linux privilege escalation and understanding how weaknesses in privileged programs can affect system security.

## 2. Objectives

- Investigate the High Camp BLUE environment.
- Explore the available Linux services.
- Identify privilege escalation opportunities.
- Understand insecure program behavior.
- Obtain the engineer checkpoint flag.

## 3. Environment Enumeration

The challenge provides an SSH service on port `2202`.

The engineer account is:

```text
elf-blue
```

The service can be investigated using SSH:

```bash
ssh -p 2202 elf-blue@TARGET_IP
```

Replace `TARGET_IP` with the active challenge machine address.

## 4. Linux Enumeration

After obtaining authorized access, inspect the current user and system information.

```bash
whoami
id
hostname
pwd
```

These commands help identify:

- Current username.
- User and group memberships.
- Hostname.
- Current working directory.

Additional system information can be collected using:

```bash
uname -a
```

## 5. Investigating Privileged Programs

Linux privilege escalation investigations often involve checking programs that execute with elevated permissions.

Important areas to inspect include:

- SUID executables.
- File permissions.
- Scheduled tasks.
- Running processes.
- Writable scripts and directories.
- Programs that process untrusted input.

A general SUID enumeration command is:

```bash
find / -perm -4000

