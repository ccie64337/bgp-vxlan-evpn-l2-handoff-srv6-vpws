# Lab Credentials

> Private lab credentials. Do not publish this repository or share this file.

## EVE-NG

| Item | Username | Password |
|---|---|---|
| EVE-NG web UI / API | `admin` | `eve` |
| EVE-NG lab owner | `pkazemian` | Use your assigned EVE-NG password |

## Nexus 9000v — SPN01, LF01, LF02, BL01

| Item | Username | Password |
|---|---|---|
| Console / SSH | `admin` | `Adm!n123` |

NX-OS uses the `network-admin` role for this account; there is no separate enable password.

## XRd — P01, P02

| Item | Username | Password |
|---|---|---|
| Console / SSH | `lab` | `cisco` |

## C8000v — PE01, PE02

| Item | Username | Password |
|---|---|---|
| Console login | — | No console username configured |
| Privileged EXEC (`enable`) | — | `Cisco12345!` |

The console starts at `PE01>` / `PE02>`. Enter `enable` and use the enable password above.

## Linux endpoints — EP101, EP102, EP201, EP202

| Item | Username | Password |
|---|---|---|
| Console / SSH | `root` | `lab` |

## Notes

- The EVE-NG host SSH root credential is intentionally not stored here.
- Passwords are stored in plain text only because this is a private training lab.
- Rotate the EVE-NG and device passwords before exposing the lab to shared or untrusted networks.
