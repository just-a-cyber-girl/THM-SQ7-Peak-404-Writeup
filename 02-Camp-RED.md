# 02 — Camp RED: Enrollment and Diagnostics

## 1. Introduction

Camp RED is the next stage of TryHackMe SQ7: Peak 404.

This stage introduces a custom sensor service and an administrative interface. Access to the administrative functionality requires a valid enrollment token.

The investigation focuses on understanding the service protocol, generating an authentication token, and retrieving diagnostic information.

## 2. Identifying the Services

Camp RED uses two services:

| Port | Service | Purpose |
|---|---|---|
| 9100 | Sensor service | Custom binary protocol |
| 9101 | Admin service | Line-based administrative commands |

The sensor service provides protocol information, while the administrative service handles enrollment and diagnostic requests.

## 3. Understanding the Sensor Protocol

The sensor service supports a `SHARE` operation.

A request using operation code `0x04` with an empty payload can return the protocol documentation.

The documentation is important because it explains how the service communicates and what information is required for enrollment.

The service also supports a payload beginning with `p`, which can return a sample packet capture.

## 4. Enrollment Requirements

The administrative interface requires enrollment before accepting administrative commands.

The enrollment information includes:

- Station serial number: `4291`
- An enrollment secret obtained from the challenge's station information.
- An authentication token generated using HMAC-SHA256.

The HMAC calculation uses the enrollment secret as ASCII text and the station label specified in the protocol documentation as the message.

## 5. Generating the HMAC-SHA256 Token

Python can be used to calculate the authentication token.

Example:

```python
import hmac
import hashlib

secret = "YOUR_ENROLLMENT_SECRET"
station_label = "YOUR_STATION_LABEL"

token = hmac.new(
    secret.encode(),
    station_label.encode(),
    hashlib.sha256
).hexdigest()

print(token)
```

Replace the placeholders with the exact values obtained from the challenge.

The generated hexadecimal digest is used in the enrollment command.

## 6. Enrolling at Camp RED

The administrative interface uses the following command format:

```text
ENROLL <serial> <token>
```

The serial number must be `4291`, and the token must be the correctly calculated HMAC-SHA256 value.

A successful enrollment allows access to additional administrative functionality.

## 7. Retrieving Diagnostic Information

After enrollment, the `DIAG` command can be used to request diagnostic information.

The response contains Base64-encoded PNG data.

Base64 is an encoding format that represents binary data as readable text. It is not encryption.

The returned data can be decoded into an image file:

```bash
base64 -d diagnostic.txt > diagnostic.png
```

The resulting PNG can then be inspected for embedded information.

## 8. Extracting the Diagnostic Flag

The diagnostic PNG contains information that can be inspected using command-line tools.

For example:

```bash
strings diagnostic.png
```

This displays readable strings found inside the image file.

The challenge's Camp RED checkpoint flag is:

```text
THM{peak404_camp_red_6cdb09b25060}
```

**Verification note:** Confirm the flag against your own active challenge instance before marking this checkpoint as personally completed.

## 9. Access After Enrollment

The Camp RED permit process provides access to the next environment.

The associated SSH service is available on port `2201`, with the challenge account `elf-red`.

This provides the transition from the initial Camp RED investigation to the next stage.

## 10. Key Learning Points

- Custom binary network protocols.
- Understanding protocol documentation.
- HMAC-SHA256 authentication.
- The difference between encoding and encryption.
- Base64 decoding.
- Inspecting PNG files for embedded information.
- Understanding enrollment-based access control.

## 11. Conclusion

Camp RED demonstrates how custom protocols and cryptographic authentication can control access to administrative services.

It also shows how diagnostic information can contain useful data that requires further inspection.
