# Deployment & acceptance checklist

This is a proposed validation plan, not an execution record.

## 1. Discovery

- [ ] Inventory router, switch and four mesh nodes; record models and software versions in private operational documentation.
- [ ] Verify WAN handoff, router mode, Ethernet connections, mesh mode, node parent relationships and management access.
- [ ] Assess cabling and power availability, including vertical runs. Obtain approval before intrusive work.

## 2. Wi-Fi coverage and backhaul

- [ ] Survey the sales floor and both stock levels with representative staff/stock devices; include stock shelving, stairs and normal occupied conditions.
- [ ] Record RSSI, SNR, packet loss, latency and throughput at agreed test locations.
- [ ] Verify each satellite's uplink quality and the end-to-end performance of the longest path.
- [ ] As an initial target for business-device coverage, consider −67 dBm RSSI and 25 dB SNR; validate against device/application requirements and measured conditions.
- [ ] Test movement between floors using actual devices and retail applications; record roaming interruptions.
- [ ] If performance is inadequate, adjust placement or deploy Ethernet backhaul where feasible. Retest.

## 3. Logical segmentation (if deployed)

- [ ] Validate unique DHCP ranges, default gateway and DNS for each configured VLAN.
- [ ] Confirm intended SSID-to-VLAN mapping and tagged/untagged port behavior for each uplink.
- [ ] Verify authorized staff and retail flows, including printers/stock services where required.
- [ ] Verify that guest clients cannot reach internal networks or other guests where client isolation is intended.
- [ ] Verify that unauthorized clients cannot reach the management interfaces.
- [ ] Review inter-VLAN rules with explicit business approvals and use deny-by-default where appropriate.

## 4. Retail application acceptance

- [ ] Test retail/POS workflows using approved test transactions only.
- [ ] Test staff logins, stock lookups, inventory synchronization and printing where applicable.
- [ ] Test expected peak concurrent device load and agree application-specific thresholds.
- [ ] Record date, device, level, measured result, expected threshold, pass/fail and corrective action.

## 5. Resilience and operation

- [ ] Confirm alert delivery for WAN failure, mesh node offline and excessive link degradation, if the platform supports those metrics.
- [ ] Assess UPS sizing and WAN failover as optional improvements; test recovery under an approved maintenance window if deployed.
- [ ] Save encrypted configuration backups and document restoration steps.
- [ ] Document ownership, escalation path and authorized support access.
- [ ] Review all failures, retest after changes and obtain operational acceptance.

No survey measurements, failover timing, segmentation tests or opening-day results were provided, so all checks remain pending.
