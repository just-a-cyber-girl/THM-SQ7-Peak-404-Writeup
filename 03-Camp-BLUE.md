# 03 — Camp BLUE: SQL Injection and Signed Bulletin

## 1. Introduction

Camp BLUE is an important stage of TryHackMe Advent of Cyber 2026 Side Quest: Peak 404.

This stage focuses on web application security, SQL injection, and cryptographic signature verification.

The objective is to investigate the Camp BLUE application, understand its bulletin system, and explore weaknesses in its access-control mechanisms.

## 2. Service Enumeration

The Camp BLUE web application runs on port `9200`.

We can begin by checking the HTTP service:

```bash
curl -i http://TARGET_IP:9200/
```

The `-i` option displays HTTP response headers along with the response body.

During enumeration, inspect the available pages, application functionality, and request parameters.

## 3. Understanding SQL Injection

SQL Injection is a web application vulnerability that occurs when user-controlled input is inserted into a database query without proper validation or parameterization.

An attacker may manipulate the original SQL query and change how the database processes it.

Common signs of SQL injection include:

- Unexpected database errors.
- Unusual application responses.
- Changes in query behavior.
- Unauthorized access to database information.

The Camp BLUE investigation demonstrates why applications should use parameterized SQL queries instead of directly inserting user input into database statements.

## 4. Investigating the Signed Bulletin

The Camp BLUE application includes a signed bulletin mechanism.

A signed bulletin uses cryptographic verification to establish whether information has been modified.

During the investigation, the important areas include:

- Bulletin information.
- Application request parameters.
- Server responses.
- Signature metadata.
- Access-control restrictions.

The signature mechanism is an important part of understanding the security design of the application.

## 5. HMAC and Cryptographic Verification

HMAC stands for Hash-based Message Authentication Code.

It uses a secret key and a cryptographic hash function to generate an authentication code.

For example, Python can generate an HMAC-SHA256 digest:

```python
import hmac
import hashlib

secret = "YOUR_SECRET"
message = "YOUR_MESSAGE"

signature = hmac.new(
    secret.encode(),
    message.encode(),
    hashlib.sha256
).hexdigest()

print(signature)
```

The resulting digest depends on the exact secret and message.

HMAC is commonly used to verify message integrity and authenticity.

## 6. Security Findings

This stage highlights several important web application security concepts:

- SQL injection can compromise database query integrity.
- Weak authorization can expose restricted information.
- Incorrect signature verification can allow untrusted data to be accepted.
- Cryptographic keys must be protected.

Database security and cryptographic verification are separate security requirements, and both must be implemented correctly.

## 7. Camp BLUE Flag

The Camp BLUE checkpoint flag is:

```text
THM{peak404_camp_blue_3485b9722120}
```

## 8
