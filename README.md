# BGP VXLAN EVPN L2 Handoff — SRv6 VPWS

EVE-NG lab stretching VLAN 100 and VLAN 200 across a Nexus EVPN/VXLAN
fabric and an EVPN VPWS over SRv6 WAN.

## Devices

| Role | Devices | Platform |
|---|---|---|
| EVPN/VXLAN fabric | SPN01, LF01, LF02, BL01 | Nexus 9000v |
| SRv6 transit | P01, P02 | XRd |
| EVPN VPWS PEs | PE01, PE02 | C8000v |
| Endpoints | EP101, EP102, EP201, EP202 | Linux |

## Services

```text
VLAN 100  10.100.100.0/24  VNI 10000  gateway 10.100.100.254
VLAN 200  10.200.200.0/24  VNI 20000  gateway 10.200.200.254
VRF       prod             L3 VNI 50000
```

- EVPN VPWS VC 100 and VC 200 over SRv6
- EFP attachment circuits on PE01/PE02
- No direct PE01-PE02 link
- P01/P02 provide IS-IS ECMP transit

## Configuration

```text
configs/nxos/   SPN01, LF01, LF02, BL01
configs/iosxr/  P01, P02
configs/iosxe/  PE01, PE02
```

Secrets are redacted in the configuration files.

## Credentials

See [CREDENTIALS.md](CREDENTIALS.md).

## Topology

- `topology/topology.unl` — EVE-NG lab
- `topology/topology.drawio` — editable topology source

## Validation

```text
EP101 ↔ EP102 : 0% loss
EP201 ↔ EP202 : 0% loss
```
