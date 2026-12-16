
# 01 — Base Permits (RED & BLUE)

## 1. Introduction

The first stage of TryHackMe SQ7: Peak 404 focuses on obtaining the initial RED and BLUE base permits.

The challenge provides an intranet service and a Permit Office. The objective is to investigate the available information, locate the permit tokens, and redeem them to unlock the base paths.

## 2. Initial Access

The intranet service is available on port 8080.

The shared guest credentials provided by the challenge are:

- Username: `guest`
- Password: `summit-guest`

These credentials provide limited access to the intranet.

## 3. Understanding the Permit System

The challenge uses a Permit Office service on port 8443.

A valid permit token must be submitted to the redemption endpoint:

```bash
curl --get --data-urlencode "token=YOUR_TOKEN" http://TARGET_IP:8443/redeem
```

Replace `TARGET_IP` with the active target machine IP.

The `--get` option sends the token as a URL query parameter, while `--data-urlencode` safely encodes its value.

## 4. Finding the Permit Tokens

The permit information is hidden in PNG files available through the challenge environment.

After obtaining the relevant PNG files, inspect them for embedded flag-like strings:

```bash
grep -a -o 'THM{[^}]*}' *.png
```

Explanation:

- `grep` searches for matching text.
- `-a` treats binary files as text.
- `-o` prints only the matching text.
- `THM{[^}]*}` matches strings beginning with `THM{` and ending with `}`.

The discovered tokens correspond to the RED and BLUE base permits.

## 5. Redeeming the RED Permit

Submit the RED token to the Permit Office:

```bash
curl --get --data-urlencode "token=THM{peak404_base_red_9de94c726419}" http://TARGET_IP:8443/redeem
```

The expected result is that the RED base path becomes available.

## 6. Redeeming the BLUE Permit

Submit the BLUE token:

```bash
curl --get --data-urlencode "token=THM{peak404_base_blue_c1d196d682ce}" http://TARGET_IP:8443/redeem
```

The expected result is that the BLUE base path becomes available.

## 7. Verification

After redeeming both permits, check the relevant service status endpoints:

```bash
curl http://TARGET_IP:9100/status
curl http://TARGET_IP:9200/status
```

The expected checkpoint is that both base paths report as available.

## 8. Flags

**RED Base Permit**

```text
THM{peak404_base_red_9de94c726419}
```

**BLUE Base Permit**

```text
THM{peak404_base_blue_c1d196d682ce}
```

## 9. Key Learning Points

- Understanding web services and their ports.
- Using cURL to interact with HTTP endpoints.
- Inspecting binary files for embedded information.
- Understanding URL encoding.
- Learning how permit-based access systems work.

## 10. Conclusion

This stage introduces the challenge's permit system and demonstrates how information hidden inside files can be used to access additional parts of an environment.

The RED and BLUE base permits provide the starting point for the next stages of Peak 404.
