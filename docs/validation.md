# Validation

## Control plane

### OSPF — Nexus 9000v underlay

```text
SPN01:
  LF01  FULL  Eth1/1
  LF02  FULL  Eth1/2
  BL01  FULL  Eth1/3

LF01:
  SPN01 FULL  Eth1/1

LF02:
  SPN01 FULL  Eth1/1

BL01:
  SPN01 FULL  Eth1/1
```

All underlay interfaces use point-to-point OSPF and MTU `9216`.

### IS-IS — WAN / SP

```text
PE01:
  P01  UP  Gi1
  P02  UP  Gi2

PE02:
  P01  UP  Gi1
  P02  UP  Gi2
```

P01 and P02 have a direct adjacency on `Gi0/0/0/4`.

### EVPN VPWS

```text
PE01 VC 100: up
PE02 VC 100: up
PE01 VC 200: up
PE02 VC 200: up
BGP EVPN PE01 ↔ PE02: up
```

## Anycast gateway

```text
VLAN 100 gateway: 10.100.100.254
VLAN 200 gateway: 10.200.200.254

EP201 → 10.200.200.254: 0% loss
EP202 → 10.200.200.254: 0% loss
EP201 → 10.100.100.11: 0% loss (inter-VLAN)
EP202 → 10.100.100.12: 0% loss (inter-VLAN)
```

## Data plane

```text
EP101 10.100.100.11 → EP102 10.100.100.12
4 packets transmitted, 4 received, 0% packet loss

EP102 10.100.100.12 → EP101 10.100.100.11
4 packets transmitted, 4 received, 0% packet loss

EP201 10.200.200.11 → EP202 10.200.200.12
10 packets transmitted, 10 received, 0% packet loss

EP202 10.200.200.12 → EP201 10.200.200.11
10 packets transmitted, 10 received, 0% packet loss
```

## Expected path

```text
EP101
  → LF01
  → SPN01
  → BL01
  → PE01 EFP 100
  → P01 or P02 (ECMP)
  → PE02 EFP 100
  → EP102

EP201
  → LF02
  → SPN01
  → BL01
  → PE01 EFP 200
  → P01 or P02 (ECMP)
  → PE02 EFP 200
  → EP202
```

## Notes

- The P01/P02 direct link is part of the P core; it is not a PE-to-PE link.
- PE01 and PE02 are dual-homed to both P routers.
- The VPWS service is single-active at the ACs; there is no ESI multihoming.
- The remote endpoint is in the same `10.100.100.0/24` subnet as EP101.
- EP201 and EP202 are in the same `10.200.200.0/24` subnet and are
  tested as a same-subnet Layer 2 service.
