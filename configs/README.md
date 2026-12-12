# Configuration files

These are captured running configurations from the EVE-NG lab.

| Directory | Devices |
|---|---|
| `nxos/` | SPN01, LF01, LF02, BL01 |
| `iosxr/` | P01, P02 |
| `iosxe/` | PE01, PE02 |
| `hosts/` | EP101, EP102, EP201, EP202 |

## Redaction

The following were redacted before publishing:

- user passwords and secrets
- enable secrets
- SNMP communities and hosts
- authentication keys
- TACACS/RADIUS keys
- NTP authentication keys

## Notes

- Configurations were captured on 2026-12-11.
- Some files may contain residual test stanzas from earlier lab iterations.
  The active design is documented in the top-level `README.md` and
  `docs/architecture.md`.
- Interface names and IP addresses match the topology diagram.
- Console ports and EVE-NG node UUIDs are not part of the device configs.
