# 05 — High Camp RED: Symlink Vulnerability

## 1. Introduction

High Camp RED is another important stage of TryHackMe Advent of Cyber 2026 Side Quest: Peak 404.

This stage focuses on Linux privilege escalation and symbolic link (symlink) vulnerabilities.

The investigation demonstrates how insecure file handling and privileged processes can create security weaknesses.

## 2. Objectives

- Investigate the High Camp RED environment.
- Understand symbolic links.
- Examine insecure file-handling behavior.
- Learn about race conditions.
- Identify the engineer RED checkpoint.

## 3. Understanding Symbolic Links

A symbolic link is a special file that points to another file or directory.

Linux users can create symbolic links using:

```bash
ln -s /path/to/target link_name
```

Symbolic links are useful for organizing files, but programs that follow them without proper validation can introduce security risks.

## 4. Understanding the Symlink Vulnerability

A symlink vulnerability can occur when a privileged program trusts a file path without checking where that path actually points.

Potential security problems include:

- Unauthorized file access.
- Modification of protected files.
- Information disclosure.
- Privilege escalation.

## 5. Understanding Race Conditions

A race condition occurs when a program's behavior depends on the timing or order of multiple operations.

In file-handling scenarios, a program might check a file and then access it later. If the file changes between those operations, the program may act on an unexpected target.

This is commonly associated with time-of-check to time-of-use (TOCTOU) vulnerabilities.

## 6. Security Investigation

During the investigation, examine:

- File ownership.
- File permissions.
- Symbolic link targets.
- Privileged processes.
- Temporary files.
- File validation behavior.

Useful Linux commands include:

```bash
ls -la
```

```bash
readlink -f FILE_NAME
```

```bash
stat FILE_NAME
```

These commands help inspect file permissions, link destinations, and file metadata.

## 7. Engineer RED Checkpoint

The
