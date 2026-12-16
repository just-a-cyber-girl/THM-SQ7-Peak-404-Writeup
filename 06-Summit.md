# 06 — Summit: Keylock Vulnerability

## 1. Introduction

The Summit is the final technical stage of TryHackMe Advent of Cyber 2026 Side Quest: Peak 404.

This stage focuses on the keylock mechanism and memory-management vulnerabilities.

The investigation introduces the importance of secure programming, memory safety, and process synchronization.

## 2. Objectives

- Investigate the Summit environment.
- Understand the keylock service.
- Examine memory-management weaknesses.
- Learn about Use-After-Free vulnerabilities.
- Obtain the final checkpoint flag.

## 3. Understanding the Keylock Service

The challenge includes a keylock mechanism that controls access to the final stage.

When investigating a service, useful information includes:

- Service availability.
- Listening ports.
- Request and response behavior.
- Authentication requirements.
- Error messages.

A service can be checked with:

```bash
ss -lntp
```

This displays listening TCP sockets and associated process information where permissions allow.

## 4. Understanding Use-After-Free (UAF)

A Use-After-Free vulnerability occurs when a program continues using a memory location after the memory has already been released.

This can result in:

- Unexpected program behavior.
- Memory corruption.
- Crashes.
- Potential security compromise.

## 5. Memory Management and Race Conditions

Memory-management bugs can become more complicated when multiple operations happen close together.

If memory is released and reused unexpectedly, a program may operate on an object that is no longer valid.

Secure programming practices include:

- Correct memory ownership.
- Safe allocation and deallocation.
- Pointer validation.
- Proper synchronization.
- Avoiding unsafe concurrent operations.

## 6. Final Investigation

The Summit investigation brings together concepts from earlier stages, including:

- Network services.
- Authentication.
- Access controls.
- Linux security.
- Memory safety.

Document the exact keylock requests, responses, and verification steps from the active challenge environment.

## 7. Summit Checkpoint Flag

```text
TH
