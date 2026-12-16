# 07 — Final Flag and Lessons Learned

## 1. Introduction

This section summarizes the final checkpoint and the cybersecurity concepts explored throughout TryHackMe Advent of Cyber 2026 Side Quest: Peak 404.

The challenge combines network enumeration, web application security, cryptography, Linux privilege escalation, and memory-management vulnerabilities.

## 2. All Seven Checkpoint Flags

The following flags are listed from the challenge reference information:

| Checkpoint | Flag |
|---|---|
| Base RED | `THM{peak404_base_red_9de94c726419}` |
| Base BLUE | `THM{peak404_base_blue_c1d196d682ce}` |
| Camp RED | `THM{peak404_camp_red_6cdb09b25060}` |
| Camp BLUE | `THM{peak404_camp_blue_3485b9722120}` |
| Engineer RED | `THM{peak404_red_rope_engineer_cb5df9b32072}` |
| Engineer BLUE | `THM{peak404_blue_rope_engineer_e30359c97d46}` |
| Summit | `THM{peak404_twin_anchor_released_82f673c3aa20}` |

## 3. Cybersecurity Concepts Practiced

### Network Enumeration

Identifying open ports, available services, and application entry points.

### Web Application Security

Understanding how web applications process user input and manage access controls.

### SQL Injection

Learning how unsafe database queries can expose application data.

### Cryptography

Understanding HMAC-SHA256 and the importance of protecting secret keys.

### Linux Privilege Escalation

Investigating permissions, privileged programs, and insecure system configurations.

### Symlink Vulnerabilities

Understanding how unsafe symbolic-link handling can expose protected files.

### Race Conditions

Learning how timing-dependent operations can create unexpected security weaknesses.

### Use-After-Free

Understanding the risks of accessing memory after it has been released.

## 4. Tools and Technologies

- Nmap
- cURL
- Python
- Linux Terminal
- SSH
- Netcat
- HMAC-SHA256

## 5. Important Lessons Learned

Throughout this challenge, several important lessons stood out:

1. Network enumeration helps identify available services.
2. Applications should validate and safely process user input.
3. Cryptographic secrets must
