# 03 — Camp BLUE: SQL Injection and Signed Bulletin

## 1. Introduction

Camp BLUE is an important stage of TryHackMe SQ7: Peak 404. This stage introduces web application security, SQL injection, and cryptographic signature verification.

The objective is to investigate the Camp BLUE application, understand how its bulletin system works, and identify weaknesses in the application's access controls.

## 2. Service Enumeration

The Camp BLUE web application is available on port `9200`.

Start by identifying the available HTTP endpoints and application functionality.

Example:

```bash
curl -i http://TARGET_IP:9200/
```

The `-i` option displays HTTP response headers along with the response body.

Inspect the application pages and identify parameters that may interact with the backend database.

## 3. Understanding SQL Injection

SQL Injection occurs when an application inserts untrusted user input into a database query without properly validating or parameterizing it.

An attacker may manipulate the query's logic by supplying specially crafted input.

Common warning signs include:

- Unexpected database errors.
- Changes in application responses.
- Inconsistent authentication behavior.
- Database information appearing in responses.

Only test injection points within the authorized TryHackMe environment.

## 4. Investigating the Bulletin System

The Camp BLUE application includes a signed bulletin feature.

A signed bulletin uses cryptographic information to help verify that its contents have not been modified.

During the investigation, examine:

- Bulletin identifiers.
- Request parameters.
- Server responses.
- Signature-related metadata.
- Access-control behavior.

Record the exact requests and responses observed in the challenge.

## 5. HMAC and Signature Verification

HMAC stands for Hash-based Message Authentication Code.

It combines a secret key with a message and a cryptographic hash function to produce an authentication code.

A simplified Python example using SHA-256 is:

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

The output depends on the exact secret, message, and encoding used by the application.

A valid HMAC can help verify message integrity and authenticity.

## 6. Understanding the Security Weakness

The important lesson in this stage is that database access controls and cryptographic signature checks serve different purposes.

- SQL injection can undermine database query integrity.
- Weak authorization can expose restricted application data.
- Improper signature verification can allow modified data to be trusted.

Each weakness must be investigated separately.

## 7. Flag

```text
Add your verified Camp BLUE flag here.
```

## 8. Evidence and Screenshots

Add screenshots showing:

- The Camp BLUE application.
- Relevant HTTP requests and responses.
- SQL injection investigation.
- Bulletin signature analysis.
- Verified flag result.

## 9. Key Learning Points

- Web application enumeration.
- SQL injection fundamentals.
- Database query security.
- HMAC-SHA256.
- Digital signature verification.
- Authentication versus authorization.

## 10. Conclusion

Camp BLUE demonstrates why secure database queries, strong access controls, and correct cryptographic verification are important in web application security.
