# Architecture

## Overview

This lab provides a BGP VXLAN EVPN Layer 2 handoff between a local fabric and
remote Linux endpoints. Two Layer 2 domains are extended with EVPN VPWS over
an SRv6 WAN.

```text
Local DC                                              Remote
EP101 / EP201                                        EP102 / EP202
  │                                                     │
LF01 / LF02 ── VXLAN ── SPN01 ── BL01   PE02 ── Gi4/Gi3 ─┘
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
- Anycast gateways: `10.100.100.254` for VLAN 100 and `10.200.200.254` for VLAN 200
- VLAN 100 VNI: `10000`
- VLAN 200: `10.200.200.0/24` with anycast gateway `10.200.200.254`
- VLAN 200 VNI: `20000`
- Tenant VRF: `prod`
- L3 VNI: `50000`
- L3 transit VLAN: `2000`
- L3 transit SVI: `10.200.0.1/24` in VRF `prod`

The Nexus 9000v underlay links are point-to-point and use MTU `9216`.

### EVPN/VXLAN behavior

- LF01, LF02, and BL01 are VTEPs.
- LF01 originates the local VLAN 100 MAC/IP state.
- LF02 originates the local VLAN 200 MAC/IP state and provides the distributed
  anycast gateway along with BL01.
- BL01 is the border VTEP that hands VLAN 100 and VLAN 200 to PE01.
- SPN01 provides underlay reachability between the leaves.
- The EVPN/VXLAN fabric does not extend across the WAN.
- VLAN 2000 is the L3 VNI transit VLAN. Its SVI is not an endpoint gateway and
  has no access ports; it maps VRF `prod` to VNI `50000` for inter-VLAN EVPN
  routing.

## WAN / SP

### Devices

| Device | Role |
|---|---|
| P01 | XRd IS-IS transit router |
| P02 | XRd IS-IS transit router |
| PE01 | C8000v EVPN VPWS PE, local AC toward BL01 |
| PE02 | C8000v EVPN VPWS PE, remote AC toward EP102 |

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

- EVPN VPWS instances: `100` and `200`
- Encapsulation: SRv6
- PE01 AC: `Gi4`, EFP 100 (`dot1q 100`) and EFP 200 (`dot1q 200`), toward
  BL01 E1/4 trunk
- PE02 AC: `Gi4` EFP 100 toward EP102; `Gi3` EFP 200 toward EP202
- Both PE01 EFPs use `rewrite ingress tag pop 1 symmetric`
- PE01 and PE02 are BGP EVPN neighbors over the SRv6 WAN.

The service is point-to-point. There is no ESI multihoming and no all-active
access.

## Logical pseudowire

The topology shows a dashed purple line between PE01 and PE02. This is the
logical EVPN VPWS pseudowire for VC 100 and VC 200, not a physical PE-to-PE
link. The services are carried over SRv6 with P01/P02 providing transit. The physical
paths remain PE01 ↔ P01/P02 and PE02 ↔ P01/P02.

## Traffic path

### EP101 → EP102 (VLAN 100)

1. EP101 sends an Ethernet frame to LF01 E1/6 on VLAN 100.
2. LF01 encapsulates the frame in VXLAN (VNI 10000) over the OSPF underlay.
3. The underlay path is LF01 → SPN01 → BL01.
4. BL01 decapsulates the VXLAN frame and sends it out E1/4 tagged VLAN 100.
5. PE01 receives the frame on Gi4 EFP 100 and maps it to EVPN VPWS VC 100.
6. PE01 encapsulates the frame for SRv6 and sends it toward PE02.
7. IS-IS ECMP selects P01 or P02.
8. PE02 receives the SRv6 packet, decapsulates it, and sends it out Gi4 EFP 100.
9. EP102 receives the frame untagged.

### EP201 → EP202 (VLAN 200)

1. EP201 sends an Ethernet frame to LF02 E1/2 on VLAN 200.
2. LF02 encapsulates the frame in VXLAN (VNI 20000) over the OSPF underlay.
3. The underlay path is LF02 → SPN01 → BL01.
4. BL01 decapsulates the VXLAN frame and sends it out E1/4 tagged VLAN 200.
5. PE01 receives the frame on Gi4 EFP 200 and maps it to EVPN VPWS VC 200.
6. PE01 encapsulates the frame for SRv6 and sends it toward PE02.
7. IS-IS ECMP selects P01 or P02.
8. PE02 receives the SRv6 packet, decapsulates it, and sends it out Gi3 EFP 200.
9. EP202 receives the frame untagged.

The reverse paths are symmetric.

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
