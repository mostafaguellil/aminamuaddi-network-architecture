# Amina Muaddi — Boutique Network Architecture

**Author:** Mostafa GUELLIL

Network infrastructure deployment for the Amina Muaddi boutique opening on Avenue Montaigne, Paris. The project provided multi-floor Wi-Fi connectivity for the sales floor and two stock levels, integrating a mesh network into a luxury retail environment.

## Project overview

<p align="center">
  <img src="docs/images/boutique-storefront.webp" alt="Amina Muaddi Avenue Montaigne boutique storefront" width="34%" />
  <img src="docs/images/boutique-interior.avif" alt="Amina Muaddi boutique interior and retail displays" width="64%" />
</p>

*Storefront and sales-floor interior — supplied project reference photographs.*

## Network architecture

![Three-level retail network topology](docs/network-topology.svg)

| Level | Area | Network equipment |
| --- | --- | --- |
| 0 | Boutique / sales floor | Router, switch and main mesh node |
| −1 | Stock | One mesh satellite |
| −2 | Stock | Two mesh satellites |

The network was deployed across three levels using a router, a central switch and four mesh Wi-Fi nodes. The main node serves the boutique, with satellite nodes extending wireless connectivity into the stock areas.

The diagram is a simplified representation of the deployed infrastructure. The connecting lines show the logical relationship between equipment, not exact cable routes or verified individual mesh parent links.

## Project scope

- Network infrastructure deployment for the boutique opening.
- Installation and integration of routing, switching and mesh Wi-Fi equipment.
- Wireless coverage across the sales floor and both stock levels.
- Discreet infrastructure integration suited to the luxury retail environment.
- Connectivity for daily retail and stock operations.

## Skills demonstrated

Network infrastructure · Wi-Fi mesh · Multi-floor wireless coverage · Routing and switching · Retail connectivity · Technical documentation

## Repository structure

- `README.md` — project overview and infrastructure summary
- `docs/network-topology.svg` — simplified network diagram
- `docs/images/` — boutique storefront and interior photographs
