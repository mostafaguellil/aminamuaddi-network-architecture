# Amina Muaddi — Boutique Network Architecture

Network architecture for the Amina Muaddi boutique opening on Avenue Montaigne, Paris, designed around consistent in-store connectivity, a discreet wireless infrastructure and reliable access for retail operations.

> **Documentation status:** Physical device placement and quantity are transcribed from the supplied three-level sketch. Link paths, VLANs, addressing and validation criteria are reference designs, not verified production configuration or completed test results. Live network details are intentionally omitted; this named case study is intended for private use.

## Project overview

<p align="center">
  <img src="docs/images/boutique-storefront.webp" alt="Amina Muaddi Avenue Montaigne boutique storefront" width="34%" />
  <img src="docs/images/boutique-interior.avif" alt="Amina Muaddi boutique interior and retail displays" width="64%" />
</p>

*Storefront and sales-floor interior — supplied project reference photographs.*

## Architecture

![Three-level retail network topology](docs/network-topology.svg)

| Level | Area | Equipment shown in the sketch |
| --- | --- | --- |
| 0 | Boutique / sales floor | Router, switch, main mesh node (Mesh 01) |
| −1 | Stock | One mesh satellite (Mesh 02) |
| −2 | Stock | Two mesh satellites (Mesh 03 and Mesh 04) |

The diagram illustrates an Internet uplink through the router and switch to Mesh 01. The suggested mesh parent paths connect one node on the first storage level and two on the lower storage level; actual parent relationships and backhaul medium must be verified against the equipment administration interface.

## Design objectives

- Consistent Wi-Fi access across the boutique and both stock levels.
- Discreet infrastructure placement that respects the retail interior and remains serviceable.
- Separate staff, retail, guest and equipment-management traffic where the installed hardware supports VLANs.
- Reliable stock operations and checkout connectivity, with documented monitoring and recovery procedures.

## Proposed logical design

| VLAN | Purpose | Example subnet | Gateway | Example access policy |
| ---: | --- | --- | --- | --- |
| 10 | Staff | 10.77.10.0/24 | 10.77.10.1 | Internet and approved business services |
| 20 | Retail / POS | 10.77.20.0/24 | 10.77.20.1 | Required retail/payment services only |
| 30 | Guest | 10.77.30.0/24 | 10.77.30.1 | Internet only; isolate guest clients |
| 99 | Management | 10.77.99.0/24 | 10.77.99.1 | Authorized administration only |

These are synthetic example addresses and VLAN IDs. They are not verified client settings. Check for address overlap with upstream, VPN and corporate networks before deployment. Guest access and a dedicated POS segment are design options, not confirmed existing services. Use a single authorized DHCP service per segment, and enforce routing policy at a capable gateway.

## Mesh and switching

- Confirm router, switch and mesh models, operating modes, Ethernet backhaul capability and VLAN/SSID support end to end.
- Prefer Ethernet backhaul wherever cabling and equipment allow, especially between storage levels. If cabling is unavailable, validate wireless parent links and hop performance on location.
- Use bridge/AP mode on the mesh system if the upstream gateway supplies routing, DHCP and NAT.
- Map each supported SSID to its intended VLAN; permit only required tagged VLANs on compatible trunk links and use access ports for untagged endpoints. If the equipment cannot preserve segmentation over mesh, redesign with VLAN-aware APs or physically separate equipment.
- Confirm roaming behavior with real stock and staff devices. Mesh does not by itself guarantee seamless roaming or redundancy.

## Operational readiness

See [deployment and acceptance checklist](docs/validation.md) for site survey, isolation tests, application validation, monitoring and recovery checks.

## Repository structure

- `docs/images/` — boutique storefront and interior photographs
- `docs/network-topology.svg` — editable vector architecture diagram
- `docs/validation.md` — deployment and acceptance checklist
- `README.md` — architecture summary and example segmentation

## Skills demonstrated

Network architecture · Wi-Fi mesh · VLAN/subnet planning · Layer 2 switching · Layer 3 routing · Retail connectivity design · Network validation · Technical documentation

## Confidentiality

Do not publish this repository or its physical diagram without the client's approval. Actual IPs, SSIDs, configuration exports, serial numbers, credentials, site plans and measured coverage are excluded.
