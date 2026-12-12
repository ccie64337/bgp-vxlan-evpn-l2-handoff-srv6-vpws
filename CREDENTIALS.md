# Lab Credentials

> Private lab credentials. Do not publish this repository or share this file.

All in-lab devices use the same login:

```text
Username: admin
Password: admin
```

## Nexus 9000v — SPN01, LF01, LF02, BL01

| Item | Username | Password |
|---|---|---|
| Console / SSH | `admin` | `admin` |

NX-OS uses the `network-admin` role for this account.

## XRd — P01, P02

| Item | Username | Password |
|---|---|---|
| Console / SSH | `admin` | `admin` |

The XRd account is in the `root-lr` and `cisco-support` groups.

## C8000v — PE01, PE02

| Item | Username | Password |
|---|---|---|
| Console login | `admin` | `admin` |
| Privileged EXEC / enable | — | `admin` |

The console uses local login. The `admin` account is privilege 15.

## Linux endpoints — EP101, EP102, EP201, EP202

| Item | Username | Password |
|---|---|---|
| Console / SSH | `admin` | `admin` |

The `admin` account has sudo access. The `root` password is also set to
`admin` for recovery.

## Notes

- EVE-NG management/UI/API and host SSH credentials are intentionally not stored here.
- Passwords are intentionally weak because this is a private training lab.
- Rotate the credentials before exposing the lab to shared or untrusted networks.
