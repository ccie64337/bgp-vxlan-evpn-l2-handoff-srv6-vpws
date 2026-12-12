# BGP VXLAN EVPN L2 Handoff — SRv6 VPWS Lab

A BGP VXLAN EVPN Layer 2 handoff lab built in EVE-NG. Two VLANs are stretched between a
Nexus 9000v EVPN/VXLAN fabric and remote endpoints through EVPN VPWS
services carried over an SRv6 WAN.

The design demonstrates:

- EVPN/VXLAN in the DC fabric
- OSPF underlay on the Nexus 9000v fabric
- EVPN VPWS over SRv6 between two C8000v PEs
- EFP attachment circuits with VLAN 100 and VLAN 200 services
- IS-IS transit with ECMP across two XRd P routers
- Direct P01 ↔ P02 connectivity, with no PE-to-PE link
- Endpoint-to-endpoint Layer 2 reachability

![BGP VXLAN EVPN L2 handoff topology](topology/topology.png)

## About

This lab demonstrates a BGP EVPN/VXLAN data center fabric that hands off
Layer 2 VLANs to two C8000v EVPN VPWS provider edges. The PEs are connected
over an IPv6 IS-IS/SRv6 WAN built on two XRd P routers, with no direct
PE-to-PE link.

EVPN VPWS over SRv6 provides point-to-point Layer 2 services for VLAN 100 and
VLAN 200. The PE attachment circuits are Ethernet Flow Points (EFP). PE01 uses
802.1Q EFPs for `dot1q 100`/`dot1q 200` with ingress tag-pop and egress
tag-push rewrite; PE02 uses untagged EFPs toward EP102 and EP202. BGP EVPN
signals VC 100 and VC 200, and the Ethernet data plane (EDP) is carried as
Ethernet over SRv6.



Topology GIF view: [topology.gif](topology/topology.gif)

> The editable source of truth is [`topology/topology.drawio`](topology/topology.drawio);
> the PNG/SVG/GIF exports are generated from the drawio source.
> The editable drawio source remains authoritative.

## Lab summary

| Area | Role | Devices |
|---|---|---|
| DC fabric | EVPN/VXLAN | SPN01, LF01, LF02, BL01 |
| SP / WAN | IS-IS + SRv6 transit | P01, P02 |
| VPWS edge | EVPN VPWS PEs | PE01, PE02 |
| Endpoints | Linux hosts | EP101, EP102, EP201, EP202 |

- **DC AS:** `65000`
- **WAN AS:** `65100`
- **DC underlay:** OSPF process `UNDERLAY`, area `0.0.0.0`
- **WAN underlay:** IS-IS `CORE`
- **VPWS:** EVPN VPWS, VC `100` and VC `200`
- **Endpoint subnets:** `10.100.100.0/24` and `10.200.200.0/24`
- **Anycast gateways:** `10.100.100.254` for VLAN 100, `10.200.200.254` for VLAN 200
- **VLANs:** `100`, `200`, plus L3 transit VLAN `2000`
- **VXLAN VNIs:** `10000` (VLAN 100), `20000` (VLAN 200)
- **VRF:** `prod`
- **L3 VNI:** `50000`
- **L3 transit VLAN:** `2000`, SVI `10.200.0.1/24`, no access ports

## Design

```text
EP101   10.100.100.11/24        EP201   10.200.200.11/24
   │  LF01 E1/6, VLAN 100           │  LF02 E1/2, VLAN 200
LF01 ── EVPN/VXLAN VTEP          LF02 ── EVPN/VXLAN VTEP
   │                                  │
SPN01 ────── OSPF underlay spine ──────┘
   │
BL01 ── EVPN/VXLAN border VTEP
   │  BL01 E1/4 trunk: VLAN 100 + 200
PE01 ── EVPN VPWS PE, SRv6, EFP
   │
P01 / P02 ── IS-IS transit, ECMP, direct Gi0/0/0/4
   │
PE02 ── EVPN VPWS PE, SRv6, EFP
   │  Gi4 VLAN 100          Gi3 VLAN 200
EP102 10.100.100.12/24   EP202 10.200.200.12/24
```

### DC fabric

- **SPN01** is the OSPF underlay spine.
- **LF01** is the local VTEP and the anycast gateway for VLAN 100.
- **LF02** is a second leaf in the EVPN/VXLAN fabric.
- **BL01** is the border VTEP and the Layer 2 handoff point toward PE01.
- VLAN 100 uses VNI `10000`; VLAN 200 uses VNI `20000`.
- The tenant VRF is `prod`, using L3 VNI `50000`.
- VLAN 2000 is the L3 VNI transit VLAN for `prod`; its SVI is
  `10.200.0.1/24`. It has no access ports and does not carry endpoint traffic.
  It provides the EVPN Layer 3 path for the VLAN 100/200 anycast gateways.
- All Nexus 9000v underlay links use point-to-point OSPF and MTU `9216`.

### WAN / SP

- **P01** and **P02** are XRd routers running IS-IS `CORE`.
- **P01 ↔ P02** is a direct link on `Gi0/0/0/4`.
- **PE01** is dual-homed to P01 (`Gi1`) and P02 (`Gi2`).
- **PE02** is dual-homed to P01 (`Gi1`) and P02 (`Gi2`).
- There is **no PE01 ↔ PE02 direct link**.
- IS-IS installs equal-cost paths between the PE loopbacks, so SRv6 traffic is
  ECMP-hashed across P01 and P02.

### VPWS

- PE01 Gi4 is the local AC toward BL01, using two EFP service instances:
  - `service instance 100` — `encapsulation dot1q 100`
  - `service instance 200` — `encapsulation dot1q 200`
- Both PE01 EFPs use `rewrite ingress tag pop 1 symmetric` so the tag is
  removed on ingress and restored on egress.
- PE02 Gi4 is the remote AC toward EP102 (untagged EFP 100).
- PE02 Gi3 is the remote AC toward EP202 (untagged EFP 200).
- EVPN VPWS instances `100` and `200` are configured on both PEs.
- The services are point-to-point and use SRv6 encapsulation.
- PE loopbacks:
  - PE01: `FC00:11::1/128`
  - PE02: `FC00:12::2/128`
- SRv6 locators:
  - PE01: `FC00:100:1::/48`
  - PE02: `FC00:100:2::/48`

### Logical pseudowire

The dashed purple line is drawn **directly between PE01 and PE02** as a
**logical EVPN VPWS pseudowire**, not a physical link. It represents VC 100
and VC 200 signaled between the two PEs and carried over SRv6. The physical
underlay remains:

```text
PE01 ── P01 / P02 ── PE02
```

### Traffic path

```text
EP101
  → LF01 E1/6 (VLAN 100)
  → LF01 VXLAN VNI 10000
  → SPN01
  → BL01 VXLAN decapsulation
  → BL01 E1/4 trunk (VLAN 100)
  → PE01 Gi4 EFP 100
  → PE01 EVPN VPWS VC 100 / SRv6
  → P01 or P02 (ECMP)
  → PE02
  → PE02 Gi4 EFP 100 (untagged)
  → EP102

EP201
  → LF02 E1/2 (VLAN 200)
  → LF02 VXLAN VNI 20000
  → SPN01
  → BL01 VXLAN decapsulation
  → BL01 E1/4 trunk (VLAN 200)
  → PE01 Gi4 EFP 200
  → PE01 EVPN VPWS VC 200 / SRv6
  → P01 or P02 (ECMP)
  → PE02
  → PE02 Gi3 EFP 200 (untagged)
  → EP202
```

## Platforms and versions

| Platform | Devices | OS / version |
|---|---|---|
| Cisco Nexus 9000v | SPN01, LF01 | NX-OS 10.6(4) |
| Cisco Nexus 9000v | LF02, BL01 | NX-OS 10.6(3) |
| Cisco XRd vRouter | P01, P02 | IOS XR 26.2.2 |
| Cisco Catalyst 8000V | PE01, PE02 | IOS XE 26.02.01 |
| Linux host | EP101, EP102, EP201, EP202 | Debian GNU/Linux 12 (bookworm), kernel 6.1.0-54-cloud-amd64 |
| EVE-NG | Lab server | 7.4.0-2-PRO |

## IP plan

### Loopbacks and SRv6

| Device | IPv4 loopback | IPv6 loopback | SRv6 locator |
|---|---|---|---|
| SPN01 | `10.255.0.1/32` | — | — |
| LF01 | `10.255.0.2/32` | — | — |
| LF02 | `10.255.0.3/32` | — | — |
| BL01 | `10.255.0.4/32` | — | — |
| P01 | — | `fc00:21::1/128` | `fc00:100:11::/48` |
| P02 | — | `fc00:22::2/128` | `fc00:100:12::/48` |
| PE01 | — | `FC00:11::1/128` | `FC00:100:1::/48` |
| PE02 | — | `FC00:12::2/128` | `FC00:100:2::/48` |

### DC underlay links

| Link | Subnet |
|---|---|
| SPN01 E1/1 ↔ LF01 E1/1 | `10.0.1.0/30` |
| SPN01 E1/2 ↔ LF02 E1/1 | `10.0.1.4/30` |
| SPN01 E1/3 ↔ BL01 E1/1 | `10.0.1.8/30` |

### Endpoints

| Host | IP | Gateway | Attachment |
|---|---|---|---|
| EP101 | `10.100.100.11/24` | `10.100.100.254` | LF01 E1/6, VLAN 100 |
| EP102 | `10.100.100.12/24` | `10.100.100.254` | PE02 Gi4, EFP 100 |
| EP201 | `10.200.200.11/24` | `10.200.200.254` | LF02 E1/2, VLAN 200 |
| EP202 | `10.200.200.12/24` | `10.200.200.254` | PE02 Gi3, EFP 200 |

## Link plan

| Device A | Interface | Device B | Interface | Role |
|---|---|---|---|---|
| SPN01 | E1/1 | LF01 | E1/1 | OSPF underlay |
| SPN01 | E1/2 | LF02 | E1/1 | OSPF underlay |
| SPN01 | E1/3 | BL01 | E1/1 | OSPF underlay |
| LF01 | E1/6 | EP101 | e0 | Access VLAN 100 |
| BL01 | E1/4 | PE01 | Gi4 | L2 trunk, VLAN 100 + 200 |
| P01 | Gi0/0/0/0 | PE01 | Gi1 | IS-IS |
| P02 | Gi0/0/0/0 | PE01 | Gi2 | IS-IS |
| P01 | Gi0/0/0/1 | PE02 | Gi1 | IS-IS |
| P02 | Gi0/0/0/1 | PE02 | Gi2 | IS-IS |
| P01 | Gi0/0/0/4 | P02 | Gi0/0/0/4 | Direct P core link |
| PE02 | Gi4 | EP102 | e0 | L2 AC, EFP 100 |
| LF02 | E1/2 | EP201 | e0 | Access VLAN 200 |
| PE02 | Gi3 | EP202 | e0 | L2 AC, EFP 200 |

## Validation

```text
OSPF on SPN01:
  LF01  FULL
  LF02  FULL
  BL01  FULL

IS-IS on PE01:
  P01   UP
  P02   UP

EVPN VPWS:
  PE01 VC 100  up
  PE02 VC 100  up
  PE01 VC 200  up
  PE02 VC 200  up

Endpoint test:
  EP101 10.100.100.11 → EP102 10.100.100.12 : 0% loss
  EP102 10.100.100.12 → EP101 10.100.100.11 : 0% loss
  EP201 10.200.200.11 → EP202 10.200.200.12 : 0% loss
  EP202 10.200.200.12 → EP201 10.200.200.11 : 0% loss
```

More detail: [docs/validation.md](docs/validation.md)

## EVE-NG import

The lab topology is included as:

- [`topology/topology.unl`](topology/topology.unl)

Import it into EVE-NG and start the nodes. The `.unl` uses the node names
shown in the topology diagram. Console ports are assigned by EVE-NG.

## Configuration files

Captured running configurations are in:

- [`configs/nxos/`](configs/nxos) — SPN01, LF01, LF02, BL01
- [`configs/iosxr/`](configs/iosxr) — P01, P02
- [`configs/iosxe/`](configs/iosxe) — PE01, PE02
- [`configs/hosts/`](configs/hosts) — EP101, EP102, EP201, EP202

Passwords, secrets, SNMP communities, and keys have been redacted. Some
captured configurations may contain residual test stanzas from earlier lab
iterations; the active topology and service are described above.

## Repository layout

```text
.
├── README.md
├── topology/
│   ├── topology.drawio
│   ├── topology.svg
│   ├── topology.png
│   ├── topology.gif
│   └── topology.unl
├── configs/
│   ├── nxos/
│   ├── iosxr/
│   ├── iosxe/
│   └── hosts/
└── docs/
    ├── architecture.md
    ├── ip-plan.md
    └── validation.md
```

## Documentation

- [Architecture](docs/architecture.md)
- [IP plan](docs/ip-plan.md)
- [Validation](docs/validation.md)

## Related lab

The NX-OS EVPN/VXLAN and SRv6 patterns in this lab follow the style of:

- [bgp-vxlan-evpn-srv6-l3vpn-lab](https://github.com/ccie64337/bgp-vxlan-evpn-srv6-l3vpn-lab)

That lab is an EVPN/VXLAN-to-SRv6 L3VPN design; this lab is an EVPN VPWS
Layer 2 handoff, so the service configuration is different.

## Credentials

Device usernames and passwords are documented in
[`CREDENTIALS.md`](CREDENTIALS.md). This repository is private; do not publish
the credentials file or the lab configuration files. Rotate the credentials
before exposing the lab to a shared or untrusted network.
