# IP plan

## ASNs

| Domain | AS |
|---|---|
| DC EVPN/VXLAN fabric | `65000` |
| WAN / SRv6 | `65100` |

## Loopbacks

| Device | IPv4 loopback | IPv6 loopback |
|---|---|---|
| SPN01 | `10.255.0.1/32` | — |
| LF01 | `10.255.0.2/32` | — |
| LF02 | `10.255.0.3/32` | — |
| BL01 | `10.255.0.4/32` | — |
| P01 | — | `fc00:21::1/128` |
| P02 | — | `fc00:22::2/128` |
| PE01 | — | `FC00:11::1/128` |
| PE02 | — | `FC00:12::2/128` |

## SRv6 locators

| Device | Locator |
|---|---|
| P01 | `fc00:100:11::/48` |
| P02 | `fc00:100:12::/48` |
| PE01 | `FC00:100:1::/48` |
| PE02 | `FC00:100:2::/48` |

## DC underlay

| Link | Subnet | Device A address | Device B address |
|---|---|---|---|
| SPN01 E1/1 ↔ LF01 E1/1 | `10.0.1.0/30` | `10.0.1.1` | `10.0.1.2` |
| SPN01 E1/2 ↔ LF02 E1/1 | `10.0.1.4/30` | `10.0.1.5` | `10.0.1.6` |
| SPN01 E1/3 ↔ BL01 E1/1 | `10.0.1.8/30` | `10.0.1.9` | `10.0.1.10` |

## DC tenant

| Item | Value |
|---|---|
| VLAN | `100` |
| Subnet | `10.100.100.0/24` |
| Anycast gateway | `10.100.100.254` |
| VXLAN VNI | `10000` |
| VLAN | `200` |
| Subnet | `10.200.200.0/24` |
| Anycast gateway | `10.200.200.254` |
| VXLAN VNI | `20000` |
| Tenant VRF | `prod` |
| L3 VNI | `50000` |
| L3 transit VLAN | `2000` |
| L3 transit SVI | `10.200.0.1/24` |

## Endpoints

| Host | IP | Gateway | Attachment |
|---|---|---|---|
| EP101 | `10.100.100.11/24` | `10.100.100.254` | LF01 E1/6, VLAN 100 |
| EP102 | `10.100.100.12/24` | `10.100.100.254` | PE02 Gi4, EFP 100 |
| EP201 | `10.200.200.11/24` | `10.200.200.254` | LF02 E1/2, VLAN 200 |
| EP202 | `10.200.200.12/24` | `10.200.200.254` | PE02 Gi3, EFP 200 |

## WAN links

| Link | Address family | Notes |
|---|---|---|
| P01 Gi0/0/0/0 ↔ PE01 Gi1 | IPv6 | IS-IS `CORE` |
| P02 Gi0/0/0/0 ↔ PE01 Gi2 | IPv6 | IS-IS `CORE` |
| P01 Gi0/0/0/1 ↔ PE02 Gi1 | IPv6 | IS-IS `CORE` |
| P02 Gi0/0/0/1 ↔ PE02 Gi2 | IPv6 | IS-IS `CORE` |
| P01 Gi0/0/0/4 ↔ P02 Gi0/0/0/4 | IPv6 | Direct P core link |

The PE-to-P links are point-to-point IPv6 links. The P01/P02 direct link is
also point-to-point IPv6.

## VPWS

| Item | Value |
|---|---|
| Service | EVPN VPWS |
| Instances | `100`, `200` |
| Encapsulation | SRv6 |
| PE01 AC | `Gi4` EFP 100 / EFP 200 |
| PE02 AC | `Gi4` EFP 100 / `Gi3` EFP 200 |
| PE01 loopback | `FC00:11::1` |
| PE02 loopback | `FC00:12::2` |
