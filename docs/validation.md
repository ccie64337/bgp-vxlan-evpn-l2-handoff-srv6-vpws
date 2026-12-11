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
BGP EVPN PE01 ↔ PE02: up
```

## Data plane

```text
EP-DC 10.100.100.11 → EP-REMOTE 10.100.100.12
4 packets transmitted, 4 received, 0% packet loss

EP-REMOTE 10.100.100.12 → EP-DC 10.100.100.11
4 packets transmitted, 4 received, 0% packet loss
```

## Expected path

```text
EP-DC
  → LF01
  → SPN01
  → BL01
  → PE01
  → P01 or P02 (ECMP)
  → PE02
  → EP-REMOTE
```

## Notes

- The P01/P02 direct link is part of the P core; it is not a PE-to-PE link.
- PE01 and PE02 are dual-homed to both P routers.
- The VPWS service is single-active at the ACs; there is no ESI multihoming.
- The remote endpoint is in the same `10.100.100.0/24` subnet as EP-DC.
