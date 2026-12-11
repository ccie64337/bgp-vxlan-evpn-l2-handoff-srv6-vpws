# Architecture

## Overview

This lab provides a Layer 2 DCI handoff between a local EVPN/VXLAN fabric and
a remote Linux endpoint. The Layer 2 domain is extended with EVPN VPWS over an
SRv6 WAN.

```text
Local DC                                              Remote
EP-DC                                                 EP-REMOTE
  │                                                     │
LF01 ── VXLAN ── SPN01 ── BL01          PE02 ── Gi4 ────┘
                              │            │
                              └── PE01 ── P01/P02
```

The DC and WAN use separate control planes:

| Domain | Control plane | Data plane |
|---|---|---|
| DC fabric | OSPF underlay + MP-BGP EVPN | VXLAN |
| WAN / SP | IS-IS + BGP EVPN | SRv6 |
| Service | EVPN VPWS | Ethernet over SRv6 |

## DC fabric

### Devices

| Device | Role |
|---|---|
| SPN01 | OSPF underlay spine |
| LF01 | EVPN/VXLAN leaf and local anycast gateway |
| LF02 | EVPN/VXLAN leaf |
| BL01 | EVPN/VXLAN border leaf and L2 handoff |

### Addressing and VNIs

- DC AS: `65000`
- OSPF process: `UNDERLAY`
- OSPF area: `0.0.0.0`
- VLAN 100: `10.100.100.0/24`
- Anycast gateway: `10.100.100.1`
- VLAN 100 VNI: `10000`
- Tenant VRF: `gpo`
- L3 VNI: `50000`

The Nexus 9000v underlay links are point-to-point and use MTU `9216`.

### EVPN/VXLAN behavior

- LF01 and BL01 are VTEPs.
- LF01 originates the local VLAN 100 MAC/IP state.
- BL01 is the border VTEP that hands VLAN 100 to PE01.
- SPN01 provides underlay reachability between the leaves.
- The EVPN/VXLAN fabric does not extend across the WAN.

## WAN / SP

### Devices

| Device | Role |
|---|---|
| P01 | XRd IS-IS transit router |
| P02 | XRd IS-IS transit router |
| PE01 | C8000v EVPN VPWS PE, local AC toward BL01 |
| PE02 | C8000v EVPN VPWS PE, remote AC toward EP-REMOTE |

### Topology properties

- P01 and P02 are directly connected on `Gi0/0/0/4`.
- PE01 connects to P01 (`Gi1`) and P02 (`Gi2`).
- PE02 connects to P01 (`Gi1`) and P02 (`Gi2`).
- There is no direct PE01 ↔ PE02 link.
- IS-IS provides loopback reachability.
- IS-IS installs equal-cost paths to the remote PE loopback, so SRv6 traffic
  is ECMP-hashed across P01 and P02.

### SRv6

| Device | Loopback | Locator |
|---|---|---|
| P01 | `fc00:21::1/128` | `fc00:100:11::/48` |
| P02 | `fc00:22::2/128` | `fc00:100:12::/48` |
| PE01 | `FC00:11::1/128` | `FC00:100:1::/48` |
| PE02 | `FC00:12::2/128` | `FC00:100:2::/48` |

## EVPN VPWS service

- EVPN VPWS instance: `100`
- Encapsulation: SRv6
- PE01 AC: `Gi4`, VLAN 100, toward BL01 E1/4
- PE02 AC: `Gi4`, VLAN 100, toward EP-REMOTE
- PE01 and PE02 are BGP EVPN neighbors over the SRv6 WAN.

The service is point-to-point. There is no ESI multihoming and no all-active
access.

## Logical pseudowire

The topology shows a dashed purple line between PE01 and PE02. This is the
logical EVPN VPWS pseudowire for VC 100, not a physical PE-to-PE link. The
service is carried over SRv6 with P01/P02 providing transit. The physical
paths remain PE01 ↔ P01/P02 and PE02 ↔ P01/P02.

## Traffic path

### EP-DC → EP-REMOTE

1. EP-DC sends an Ethernet frame to LF01 E1/6 on VLAN 100.
2. LF01 encapsulates the frame in VXLAN and sends it over the OSPF underlay.
3. The underlay path is LF01 → SPN01 → BL01.
4. BL01 decapsulates the VXLAN frame and sends it out E1/4.
5. PE01 receives the frame on Gi4 and maps it to EVPN VPWS instance 100.
6. PE01 encapsulates the frame for SRv6 and sends it toward PE02.
7. IS-IS ECMP selects P01 or P02.
8. PE02 receives the SRv6 packet, decapsulates it, and sends it out Gi4.
9. EP-REMOTE receives the frame on VLAN 100.

The reverse path is symmetric.

## Why the PEs use both P routers

PE01 and PE02 are dual-homed to the P core by design:

```text
PE01 Gi1 ── P01
PE01 Gi2 ── P02
PE02 Gi1 ── P01
PE02 Gi2 ── P02
```

IS-IS sees two equal-cost next hops for the remote PE loopback. The animated
topology shows both branches as ECMP; a real flow uses one branch based on the
router's hash.

## Design boundaries

- No PE-to-PE link.
- No EVPN/VXLAN extension over the WAN.
- No VXLAN encapsulation over SRv6.
- No ESI multihoming.
- No DCI gateway or MSD layer.
- The remote endpoint remains in the same Layer 2 subnet.
