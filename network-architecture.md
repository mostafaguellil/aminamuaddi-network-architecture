# Amina Muaddi — Boutique Network Architecture

## Logical network overview

This page provides a portfolio-friendly view of the network deployed across the boutique's three levels. It complements the existing visual diagram in `docs/network-topology.svg`.

![Three-level retail network topology](docs/network-topology.svg)

## Logical topology

```mermaid
flowchart TB
    Internet["Internet / ISP uplink"]
    Router["Router<br/>WAN gateway"]
    Switch["LAN switch<br/>Network distribution"]
    Main["Mesh 01<br/>Main node · Level 0"]
    Sat02["Mesh 02<br/>Satellite · Level -1"]
    Sat03["Mesh 03<br/>Satellite · Level -2"]
    Sat04["Mesh 04<br/>Satellite · Level -2"]

    Internet --> Router
    Router --> Switch
    Switch --> Main
    Main -. "Wireless mesh extension" .- Sat02
    Sat02 -. "Wireless mesh extension" .- Sat03
    Sat03 -. "Wireless mesh extension" .- Sat04
```

> The dashed links represent a simplified logical mesh relationship, not verified individual parent-child associations or measured backhaul paths. Refer to the SVG diagram for the same deployment overview.

## Equipment by level

| Level | Area | Equipment |
| --- | --- | --- |
| 0 | Boutique / sales floor | Router, switch and main mesh node |
| -1 | Stock | One mesh satellite |
| -2 | Stock | Two mesh satellites |

## Deployment scope

- Deployed routing and switching infrastructure for the boutique.
- Integrated four mesh Wi-Fi nodes across three levels.
- Extended wireless connectivity from the sales floor into both stock levels.
- Documented the network using a simplified logical topology.

## Documentation and confidentiality

This is a high-level architecture overview. It intentionally excludes credentials, wireless network names, IP addressing, device identifiers, exact cable routes, detailed security settings and unverified coverage measurements.

**Author:** Mostafa GUELLIL
